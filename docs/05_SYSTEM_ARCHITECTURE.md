# 05 — System Architecture

## 1. Architectural Principle: Strict Decoupling

**Kernel Panic** separates **simulation truth** from **browser presentation** into three clean, one-way layers:

```mermaid
flowchart TD
    subgraph UI["Layer 3: React Presentation Shell (src/components/, src/App.tsx)"]
        L1["LaunchView"]
        L2["CockpitView (TopBar, ReadyQueue, CpuCluster, IoWaitStrip, Inspector, EventLog)"]
        L3["PostMortemView (BenchmarkTable, SvgCharts, Highlights)"]
    end

    subgraph Controller["Layer 2: Browser Runtime Adapter (src/runtime/)"]
        RC["SimulationController (requestAnimationFrame + fixed accumulator + input dispatch)"]
        RS["useSimulation() via useSyncExternalStore"]
        ST["StorageAdapter (localStorage records + prefs)"]
        AU["SoundEngine (optional Web Audio synth)"]
    end

    subgraph Engine["Layer 1: Pure Headless OS Engine (src/engine/) — ZERO React/DOM imports"]
        PRNG["prng.ts (Mulberry32)"]
        SC["scenarios.ts (deterministic wave compiler)"]
        SIM["simulation.ts (stepTick, applyCommand)"]
        SCH["schedulers/ (FIFO, SJF, RR, Priority+Aging)"]
        MET["metrics.ts (RunSummary, SamplePoint, insights)"]
        BM["benchmark.ts (batch headless replay)"]
    end

    UI -->|"commands (DISPATCH, PREEMPT, SIGKILL)"| RC
    RC -->|"read-only UI snapshot"| RS
    RS --> UI
    RC --> SIM
    RC --> SCH
    RC --> AU
    UI --> ST
    SIM --> PRNG
    SC --> PRNG
    BM --> SIM
    BM --> SCH
    BM --> MET
```

### Why This Architecture Is Production-Grade
1. **Testable in milliseconds:** Run thousands of simulated ticks inside Vitest without jsdom, React, or browser timers.
2. **Zero drift between Play & Replay:** Human play and auto-scheduler visual replay drive the exact same `SimulationController` and `stepTick()`.
3. **Instantaneous post-mortem benchmarks:** `benchmark.ts` runs all 4 algorithms synchronously without rendering a single DOM node.
4. **Re-render efficiency:** React only receives an immutable view snapshot when a discrete tick commits (`20 Hz` max during play) or a user command executes (`DISPATCH`, `SELECT`, `SORT`, `PAUSE`), NOT at 60–144 Hz blindly.

---

## 2. Screen & View State Machine

The entire application has exactly **3 top-level screens** (plus 1 lightweight slide-over `ConceptsDrawer` accessible anywhere):

```mermaid
stateDiagram-v2
    [*] --> launch
    launch --> playing : "Start Simulation" (manual)
    launch --> replaying : "Watch Algorithm" (fifo|sjf|rr|priority)
    playing --> postmortem : tick >= duration OR OOM Panic OR SLA Breach
    playing --> launch : "Exit to Menu" (confirmed)
    replaying --> postmortem : replay finishes
    replaying --> launch : "Exit to Menu"
    postmortem --> playing : "Retry Same Seed" / "Next Scenario"
    postmortem --> replaying : "Watch Algorithm" (any algo, same seed)
    postmortem --> launch : "All Scenarios"
```

---

## 3. Fixed-Timestep Simulation Loop (`src/runtime/simulationController.ts`)

Uses the industry-standard **accumulator pattern** (Glenn Fiedler's *Fix Your Timestep*):

```text
Constants:
  FIXED_DT_MS   = 50     // 20 simulation ticks per second
  MAX_FRAME_MS  = 250    // clamp delta after browser tab switch so game never teleports!

On each requestAnimationFrame(nowMs):
  if mode === 'idle' or paused or state.isFinished:
      lastFrameMs = nowMs
      return

  rawDelta = min(MAX_FRAME_MS, max(0, nowMs - lastFrameMs))
  lastFrameMs = nowMs
  accumulatorMs += rawDelta * (mode === 'replaying' ? speedMultiplier : 1)   // Strictly 1x in manual play; 1x/2x/4x in replay

  didStep = false
  while accumulatorMs >= FIXED_DT_MS and not state.isFinished:
      if activePolicy !== null:
          decision = activePolicy.decide(state)
          for cmd of decision.commands:
              applyCommand(state, cmd)
      else if replayTranscript !== null:
          // state.recording is false during transcript replay so applyCommand never double-logs!
          for entry of replayTranscript at state.tick:
              applyCommand(state, entry.command)
      stepTick(state)
      accumulatorMs -= FIXED_DT_MS
      didStep = true

  if didStep:
      emit audio cues for new critical events (since lastAudioEventSeq)
      if state.isFinished:
          finalizeRun()   // yield 1 frame so outcome paints instantly, then run benchmark suite + persist best real run if manual
      snapshot = buildUiSnapshot(state)   // lightweight shallow immutable view copy (never structuredClone!)
      notifySubscribers()
```

### Snapshot Immutability Strategy (Zero-GC Hot Path)
- `stepTick(state)` mutates `EngineState` **in place** so headless benchmarks (`7,200` ticks) stay `< 15 ms` with minimal GC churn.
- React **never** reads mutable `EngineState` directly. Instead, `SimulationController` builds a lightweight shallow immutable `UiSnapshot` (`cores: cores.map(c => ({ ...c }))`, `readyQueue: [...readyQueue]`, active `processes` shallow copies, scalar telemetry, `events.slice(0, 60)`).
- `useSyncExternalStore(controller.subscribe, controller.getSnapshot)` compares snapshot object reference cleanly with zero tearing and zero deep cloning of `spawnSchedule` or history arrays.
- **Benchmark Threading:** The 4-algorithm suite runs synchronously after a single `requestAnimationFrame` / `setTimeout(0)` yield (so the outcome header renders instantaneously); a Web Worker wrapper is documented as an optional escape hatch only if runtime ever exceeds `50 ms` on low-end devices.

### Key Safety Guarantees
- **Tab-switch safe:** Switching browser tabs and returning 5 minutes later clamps `rawDelta` to `250 ms` (max 5 ticks, no unfair instant wipe).
- **Zero memory leaks:** `requestAnimationFrame` is cleanly canceled on unmount / exit; `EventLog` is capped at `150` entries.
- **No React state tearing:** Uses React 19's `useSyncExternalStore(controller.subscribe, controller.getSnapshot)`.

---

## 4. Exact Tick Execution Order Inside `stepTick(state)`

Maintaining a strict, fixed phase order inside every single tick guarantees 100% deterministic outcomes and prevents edge-case race conditions:

1. **Advance tick counter:** `state.tick += 1`.
2. **Spawn arrivals:** Admit every `ProcessSpawnSpec` with `spawnTick === state.tick` into `READY` (`NEW → READY`, allocate `baseMemoryMb`, emit `SPAWN`).
3. **Update I/O blocked processes:** Decrement `ioRemainingTicks`. When `0`, move `BLOCKED → READY`, set `readyEnteredTick = state.tick`, emit `IO_DONE`.
4. **Check deadlines (`TIMED_OUT`):** For every live non-`leak` process (`READY`, `RUNNING`, `CONTEXT_SWITCH`, `BLOCKED`) where `state.tick >= process.deadlineTick`:
   - Remove from core (set core `IDLE` if running/switching) or I/O or ready queue.
   - Mark `TIMED_OUT`, increment `missedDeadlines` (and `urgentMissedDeadlines` if urgent), update score penalty, emit `TIMEOUT`.
5. **Step CPU cores (`core-0` … `core-3`):**
   - If `CONTEXT_SWITCH`: decrement `contextSwitchRemainingTicks`; on `0`, transition core to `RUNNING` (if process attached, emit `EXEC`) or `IDLE`.
   - If `RUNNING`:
     - Increment `core.activeRunningTicks`, `process.cpuTicksExecuted`, `core.sliceElapsedTicks`, `core.quantumElapsedTicks`.
     - Subtract `speed` (`0.6` if throttled else `1.0`) from `process.remainingCpuWork`.
     - If `process.kind === 'io'` and `!process.ioCompleted` and `process.remainingCpuWork <= process.ioTriggerRemainingWork`:
       - Move process `RUNNING → BLOCKED`, free core (`IDLE`), set `ioRemainingTicks = process.ioDurationTicks`, emit `IO_WAIT`.
     - Else if `process.remainingCpuWork <= 0` and `process.kind !== 'leak'`:
       - Mark `TERMINATED`, record `completedTick = state.tick`, free core (`IDLE`), update completion metrics & score, emit `EXIT`.
   - Update core thermal state (`tempC`, `isThrottled`, emit `THROTTLE_ON` / `THROTTLE_OFF` on edges).
6. **Update RAM, Benign Cache Growth & Leak Growth:**
   - For every live `leak`: grow `100%` of `growthRateMbPerSec` if `RUNNING`, `8%` (`LEAK_IDLE_GROWTH_FACTOR`) otherwise.
   - For every live `isBenignGrower`: grow `100%` of `growthRateMbPerSec` **only while `RUNNING`**, capped strictly at `maxMemoryGrowthMb` (`36–60 MB`); once capped, `actualDeltaMbPerSec = 0`.
   - Record `process.actualDeltaMbPerSec = (currentMemoryMb - prevMem) / FIXED_DT_SEC` for every live process (last measured rate; `0` when idle/capped; retains last tick's rate while paused).
   - Recompute `state.usedMemoryMb = KERNEL_RESERVED_MB + sum(live.currentMemoryMb)`.
   - Update `state.peakMemoryMb = max(state.peakMemoryMb, state.usedMemoryMb)`.
7. **Evaluate OOM Grace Window:**
   - If `state.usedMemoryMb >= TOTAL_RAM_MB`:
     - Increment `state.oomPressureTicks`.
     - If `oomPressureTicks === 1`: emit `OOM_WARN`.
     - If `oomPressureTicks >= OOM_GRACE_TICKS`: trigger `KERNEL_PANIC_OOM` (`finishReason = 'oom_panic'`, record largest leak/process PID as `crashOffenderPid`, emit `PANIC`).
   - Else:
     - Reset `state.oomPressureTicks = 0` (if it had been > 0, emit `OOM_RECOVER`).
8. **Evaluate SLA Breach:**
   - If `!state.isFinished` and `state.missedDeadlines >= state.scenario.maxMissedDeadlines`:
     - Trigger `KERNEL_PANIC_SLA` (`finishReason = 'sla_breach'`, emit `PANIC`).
9. **Record Wait Ticks & Telemetry Sample:**
   - For every process currently in `READY`, increment `process.waitTicks`.
   - Every `SAMPLE_INTERVAL_TICKS` (`10` ticks = `0.5s`) OR on finish tick, append a real `SamplePoint` to `state.samples`.
10. **Evaluate Normal Shift Completion:**
    - If `!state.isFinished` and `state.tick >= state.scenario.durationTicks`:
      - Mark `state.isFinished = true`, `state.finishReason = 'survived'`, add survival bonus to score, emit `SHIFT_COMPLETE`.

---

## 5. Error Handling & Resilience

- **React Error Boundary (`src/components/common/ErrorBoundary.tsx`):** Catches unexpected UI errors gracefully with a clean recovery card (`Reset Session`).
- **Safe `localStorage` Adapter (`src/runtime/storage.ts`):** Wraps `JSON.parse` / `setItem` in `try/catch`, validates schema version (`version === 2`), ignores corrupted or older-version data silently without crashing. Best records are keyed by `"${scenarioId}:${seed}"` so a custom `?seed=` run never overwrites a default-seed best.
- **Drag-and-Drop Fallback:** Even if a user uses a trackpad or touch device where HTML5 DnD feels awkward, **Click Process → Click Core** and **Keyboard `1–4`** always work identically.
- **Invalid Command & URL Seed Guards:** `applyCommand()` validates preconditions safely (ignoring `SIGKILL` on an already `TERMINATED` PID or out-of-range core IDs). `parseSeedParam(raw, fallback)` strictly validates `?seed=` as a finite integer clamped to `[1, 999999]` before passing to `createMulberry32`.

---

## 6. Performance Strategy

- **CPU Simulation Cost:** `< 0.05 ms` per tick (4 cores, typically 4–25 active processes). Full 90s benchmark suite (`7,200` ticks across 4 algorithms) targets **`< 15 ms`** (`< 25 ms` UX budget, `< 50 ms` CI hard bound).
- **DOM Render Cost:** At most ~35 interactive process/core cards in the DOM at once. Zero canvas redraw loop when paused.
- **Chart Cost:** Lightweight inline `<svg>` polylines with at most `181` data points (`90s / 0.5s + 1`).
- **Bundle Target:** Zero heavy libraries (no Chart.js, no Recharts, no D3, no Three.js, no Redux, no Framer Motion bloat). Pure CSS transitions + targeted React + `lucide-react`.
