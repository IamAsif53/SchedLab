# 12 — Testing & Quality Assurance Plan

## 1. Automated Test Matrix (Vitest)

### A. `tests/engine/prng.test.ts`
- Same seed produces identical sequence of numbers across two instances.
- Different seeds diverge immediately.
- `intRange(min, max)` stays strictly within `[min, max]` inclusive across `1000` iterations.
- `floatRange(min, max)` stays within `[min, max)`.

### B. `tests/engine/simulation.test.ts` (Core Engine Invariants)
- **Initial state:** `usedMemoryMb === 128` (`KERNEL_RESERVED_MB`), 4 cores `IDLE`, `tempC === 38.0`, `events` empty, `readyQueue` empty.
- **Spawn:** Processes admit at exact `spawnTick`, increment `usedMemoryMb` by `baseMemoryMb`, emit `SPAWN`.
- **Dispatch & Context Switch:** Dispatching to `IDLE` core sets `CONTEXT_SWITCH` for `6` ticks, increments `contextSwitches`, bumps `tempC` by `+1.5°C`, then transitions cleanly to `RUNNING` and emits `EXEC`.
- **Preemption:** Dispatching a new process to a `RUNNING` core moves the old process back to `READY` (`preemptions += 1`), resets its `assignedCoreId = null`, emits `PREEMPT`, and restarts `CONTEXT_SWITCH` for the new process.
- **I/O Blocking Lifecycle:** An `io` process completes Phase 1 CPU burst, enters `BLOCKED`, frees core to `IDLE`, **retains** its RAM while blocked, then returns to `READY` after `ioDurationTicks`, emits `IO_DONE`, and completes Phase 2 normally.
- **Thermal Throttling:** Prolonged `heavy` execution drives `tempC >= 82°C`, sets `isThrottled = true`, emits `THROTTLE_ON`, reduces work speed to `0.6x`, and cools down with hysteresis (`<= 78°C` emits `THROTTLE_OFF`).
- **Memory Leak, Benign Grower & Early Kill:** `leak` grows RAM at `100%` rate while `RUNNING` and `8%` while non-running; benign growers (`isBenignGrower = true`) grow **only** while `RUNNING`, cap cleanly at `maxMemoryGrowthMb <= 60 MB`, and emit `actualDeltaMbPerSec === 0` once capped. `SIGKILL` on a leak frees full `currentMemoryMb` and awards `+400` if `<= 112 MB` growth or `+300` otherwise.
- **Benign Grower Kill Penalty:** `SIGKILL` on a normal process (including a benign grower!) deducts `250`, increments `healthyKilled`, frees RAM & core.
- **Post-Hoc Kill Feedback Only:** No field on a *live* process (`kind`, `isBenignGrower`, `maxMemoryGrowthMb`) is ever surfaced to the UI or an `aria-label` before termination. Only the emitted `SIGKILL` event (after the fact) carries the leak-vs-healthy verdict.
- **OOM Grace Recovery & Panic:** Crossing `1024 MB` starts `oomPressureTicks`; killing a leak at tick `15` resets `oomPressureTicks = 0` and emits `OOM_RECOVER`; ignoring it for `30` ticks ends with `finishReason === 'oom_panic'` and valid `crashOffenderPid`.
- **SLA Breach Panic:** Reaching `maxMissedDeadlines` terminates run with `finishReason === 'sla_breach'`.
- **Normal Survival:** Stepping cleanly to `durationTicks` without crashing yields `finishReason === 'survived'` and adds survival bonus.
- **Ring Buffer Cap:** `events.length` never exceeds `150` even in long/high-churn runs.
- **Invalid Command Safety:** Double-killing a PID, dispatching a `TERMINATED` PID, or using `coreId = 99` never throws or corrupts RAM accounting.
- **Memory Conservation Invariant:** At the end of every tick, `usedMemoryMb` equals `KERNEL_RESERVED_MB + sum(live process currentMemoryMb)` within `1e-6` floating-point tolerance.

### C. `tests/engine/schedulers.test.ts`
- **Determinism:** Every algorithm run twice with `(rush, 2048)` returns deeply identical `RunSummary` (`toEqual`).
- **Round-Robin Quantum Verification:** On `rush (2048)`, `round_robin` produces strictly more `contextSwitches` than `fifo` and `sjf`.
- **FIFO Convoy vs Priority + Aging:** On `rush (2048)`, `priority_aging` achieves better or equal `rankByOsMetrics`, fewer `urgentMissedDeadlines`, and lower `perClassMetrics.urgent.avgWaitSec` compared to `fifo`.
- **Fair Watchdog Integrity:** `checkOomWatchdog` never emits `SIGKILL` for any non-`leak` process (including benign growers capped at `<= 60 MB`) and triggers on a leak with `growth >= 120` when total RAM `>= 72%`.
- **SJF Honesty:** Verify SJF sorts a disguised `leak` by `estimatedBurstWork`, not `999 * 20`.

### C2. `tests/engine/balance.test.ts` (Scenario CPU & Leak-Free RAM Gate)
- Computes true offered normal CPU utilization (`sum(totalCpuWork for non-leaks) / (durationTicks * 4) * 100`) and asserts it falls inside `SCENARIOS[id].targetUtilBandPct` (read straight from `SCENARIOS`, never hardcoded!) across all 3 scenarios.
- **Leak-free RAM residency gate (critical A1 guard!):** Compiles each scenario with `{ includeLeaks: false }`, runs `priority_aging`, and asserts **`finishReason === 'survived'`** AND **`peakMemoryMb < 900`** — guaranteeing baseline normal-task residency never causes an unpreventable OOM panic! The residency estimate in `docs/14 §2` is a design target only; this gate is the binding check.
- **Benign-grower residency bound:** With leaks disabled, asserts `peakMemoryMb` never exceeds `900` even with all benign growers at their cap — so the `36–60 MB` grower caps can be tuned without silently reintroducing OOM pressure.
- Prints a clean console table of all 4 algorithms' real metrics (`completionRatePct`, `effectiveAvgLatencySec`, `avgWaitCompletedSec`, `maxWaitSec`, `contextSwitches`, `missedDeadlines`, `peakMemoryMb`) so tuning is measured directly!

### C3. `tests/engine/fuzz.test.ts` (Property / Fuzz Suite)
- Sweeps **20 seeds (`1001..1020`) × 3 scenarios × 4 algorithms = 240 runs**:
  - Zero uncaught errors, zero `NaN` or `Infinity` in `JSON.stringify(summary)` (also checks `maxMemoryGrowthMb === null` for leaks!)
  - `usedMemoryMb` strictly equals `KERNEL_RESERVED_MB + sum(live.currentMemoryMb)` (±`1e-6`)
  - `events.length <= 150`
  - `0 <= completionRatePct <= 100`, `maxWaitSec >= avgWaitCompletedSec` (when `completedTasks > 0`)

### D. `tests/engine/benchmark.test.ts`
- `runBenchmarkSuite` returns exactly 5 entries ordered `[manual, fifo, sjf, round_robin, priority_aging]`, each carrying a valid `commandLog` array (enabling `Watch` replay on all 5 rows including `You`).
- Execution time of all 4 headless algorithms combined meets the **CI hard bound `< 50 ms`** (target `< 15 ms`, UX budget `< 25 ms`).
- Every entry's `samples` array starts at `tick > 0` and ends at `survivedTicks` with strictly non-decreasing ticks.
- `effectiveAvgLatencySec` penalizes `TIMED_OUT` and unfinished tasks at `deadlineOffsetTicks * FIXED_DT_SEC` (monotone & survivorship-bias-free: surviving a late-wave task never penalizes worse than timing out, and crashing at tick `200` has higher `effectiveAvgLatencySec` than completing all tasks!).
- `computeHighlights` ranks strictly by OS metrics (`survived` → `completionRatePct` → `effectiveAvgLatencySec` → `missedDeadlines` → `score`).

### E. `tests/runtime/storage.test.ts`
- Corrupt JSON in `localStorage` falls back cleanly to default empty state (`bestByRunKey: {}`).
- Wrong `version` resets safely without crashing.
- Records are keyed by `"${scenarioId}:${seed}"` (so seed `2048` and seed `9999` never overwrite each other).
- A worse run (by OS-metric ranking: `survived` → `completionRatePct` → `effectiveAvgLatencySec` → `missedDeadlines` → `score`) does **not** overwrite a better real best record for that key.
- A `version: 1` payload is discarded (not migrated) and the state resets to empty defaults.

### E2. `tests/runtime/url.test.ts`
- `parseSeedParam("2048", 1042)` → `2048`; `parseSeedParam("0", 1042)` → `1`; `parseSeedParam("99999999", 1042)` → `999999`; `parseSeedParam("-5", 1042)` → `1`.
- Non-integer and malformed inputs fall back: `"abc"`, `"12.5"`, `"1e3"`, `"  "`, `""`, `null` → `fallback`. `"2048abc"` and `"0x10"` → `fallback` (never partially parsed).
- `parseScenarioParam` returns the matching `ScenarioId` for `"warmup" | "rush" | "incident"` and `null` for anything else (including `"__proto__"`, `"constructor"`, and case variants).

### F. `tests/ui/smoke.test.tsx` (jsdom environment)
- `<App />` renders Launch screen with exactly 3 scenario cards showing `"No runs yet"` on fresh storage.
- `?scenario=warmup&seed=777` preselects `Boot Sequence` with seed `777` (and invalid `?seed=xyz` safely falls back to default seed).
- Clicking `Start Simulation` transitions into `CockpitView` displaying 4 Core Blades (`CORE 0`–`CORE 3`), RAM indicator, and `READY QUEUE`.
- Pressing `Space` pauses/resumes cleanly.
- Transcript replay of a recorded `You` `commandLog` runs cleanly with `recording = false` (command log length unchanged across chained replays).
- `Copy Shareable Seed Link` writes `?scenario=<id>&seed=<seed>` derived from validated params, and shows the `Copied` confirmation; a rejected clipboard promise does not throw.
- Opening `OS Concepts` drawer displays process state diagram and closes on `Escape`.

### G. Required Phase 6 Headless Browser Check
Run once against `npm run preview -- --port 4173` using Chrome DevTools MCP or zero-install `npx playwright` (no extra `package.json` dependency required):
- At `1280×720`, assert `document.documentElement.scrollWidth <= window.innerWidth` on Launch, Cockpit, and Post-Mortem.
- Assert `document.documentElement.scrollHeight <= window.innerHeight` on Cockpit (`100dvh` zero-scroll check!).
- Assert `consoleErrors.length === 0` and `pageErrors.length === 0` (catches missing favicon `404`!).
- Assert `document.querySelectorAll('*').length < 350` in active Cockpit (matches §3 budget).

---

## 2. Manual Browser QA Checklist (Run in Chrome/Edge at `1280×720` & `1440×900`)

- [ ] No horizontal scrollbar or clipped controls at `1280×720` on Launch, Cockpit, or Post-Mortem.
- [ ] No page-level vertical scrollbar during active Cockpit play (`100dvh`).
- [ ] Zero console errors and zero React key/hydration warnings across full session.
- [ ] Fonts loaded properly (`Inter Variable` + `JetBrains Mono Variable` visible in DevTools Computed styles).
- [ ] Changing timers/RAM/temps do NOT jitter horizontally (`tabular-nums` verified).
- [ ] Click-to-assign works cleanly; Drag-and-drop works cleanly; Preempt hint appears over busy core during drag/select.
- [ ] Keyboard shortcuts (`1`–`4`, `P`, `K`, `Space`, `Enter`, `M`, `Escape`) all work reliably.
- [ ] Tab-switching away for 5 seconds and returning does NOT freeze or instant-crash the game.
- [ ] Post-Mortem SVG charts render crisply with working hover tooltip and non-overlapping text labels.
- [ ] Clicking `Watch` replays the selected algorithm live at `1×`, `2×`, and `4×` speed and transitions cleanly to results.
- [ ] Audio mute toggle persists after browser refresh.
- [ ] Fresh `localStorage` shows zero fake data everywhere.

---

## 3. Performance Budgets

| Budget | Limit |
| :--- | :--- |
| Headless `runBenchmarkSuite` (4 algorithms, 90s each) | Target `< 15 ms` · UX `< 25 ms` · CI hard bound `< 50 ms` |
| Single simulation tick (`stepTick`) | `< 0.1 ms` |
| Initial JS bundle (gzipped, excluding font binaries) | `< 150 KB` |
| Active DOM node count inside Cockpit | `< 350` elements |
| First Load to interactive Launch View | `< 1.0 s` local / `< 1.5 s` deployed |
