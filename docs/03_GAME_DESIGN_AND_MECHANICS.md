# 03 — Game Design & Mechanics Specification

This document defines **every single rule, constant, formula, process behavior, control, and win/loss condition**. No magic numbers may be invented during implementation — all values live in `src/engine/constants.ts`.

---

## 1. Core Loop

1. Processes spawn according to a deterministic `ProcessSpawnSpec[]` generated from `(scenarioId, seed)`.
2. Every newly spawned process enters the **`READY`** queue (memory is allocated immediately when admitted).
3. The player (or an auto-scheduler algorithm during replay/benchmark) assigns `READY` processes to any of the **4 CPU cores** (`core-0` … `core-3`).
4. While `RUNNING`, a process executes CPU ticks, consumes power/generates heat, and (if it is a `leak`) steadily allocates extra RAM.
5. Processes can:
   - **Complete normally (`TERMINATED`)** once `remainingCpuTicks === 0` — freeing their CPU core and RAM immediately.
   - **Block on I/O (`BLOCKED`)** (for `io` processes only) after completing their first CPU burst — freeing the CPU core automatically while **retaining RAM** until I/O finishes, then returning to `READY`.
   - **Be preempted (`RUNNING → READY`)** when the player or scheduler assigns another process onto that occupied core or clicks `PREEMPT`.
   - **Be force-killed (`KILLED`)** via `SIGKILL` — freeing CPU (if running) and ALL allocated RAM immediately.
   - **Expire (`TIMED_OUT`)** when `tick >= deadlineTick` — removing the process from queue/core/I/O, freeing its resources, incrementing `missedDeadlines`, and logging a `TIMEOUT` SLA breach.
6. The simulation ends when:
   - **WIN (`SURVIVED`):** `tick >= durationTicks` and neither crash condition occurred.
   - **LOSS (`KERNEL_PANIC_OOM`):** `usedMemoryMb >= TOTAL_RAM_MB` continuously for `OOM_GRACE_TICKS` (`30` ticks = `1.50s`).
   - **LOSS (`KERNEL_PANIC_SLA`):** `missedDeadlines >= scenario.maxMissedDeadlines`.

---

## 2. System Hardware Constants

| Constant | Value | Meaning |
| :--- | :--- | :--- |
| `FIXED_DT_SEC` | `0.05` | Simulation step size (`50 ms` = `20 ticks/sec`) |
| `TICKS_PER_SEC` | `20` | Exact integer ticks per simulated second |
| `CORE_COUNT` | `4` | Cores indexed `0, 1, 2, 3` (labeled `Core 0`–`Core 3`, hotkey `1`–`4` maps to Core `0`–`3`) |
| `TOTAL_RAM_MB` | `1024` | Physical memory ceiling (`MB`) |
| `KERNEL_RESERVED_MB` | `128` | Static OS kernel resident footprint (`896 MB` usable for processes) |
| `CONTEXT_SWITCH_TICKS` | `6` | `0.30s` stall when a core switches into a process or preempts |
| `OOM_GRACE_TICKS` | `30` | `1.50s` grace countdown at 100% RAM before `KERNEL_PANIC_OOM` |
| `AMBIENT_TEMP_C` | `38.0` | Baseline idle core temperature (`°C`) |
| `THROTTLE_TEMP_C` | `82.0` | Core begins DVFS thermal throttling (`°C`) |
| `MAX_TEMP_C` | `98.0` | Hard thermal ceiling cap (`°C`) |
| `THROTTLE_SPEED_MULT` | `0.60` | Execution speed multiplier while throttled (`40%` slowdown) |
| `HEAT_COOL_RATE_PER_SEC` | `10.5` | Passive cooling rate toward `38°C` when idle or ctx-switching (`°C/s`, scaled by delta ratio) |
| `CTX_SWITCH_HEAT_BUMP_C` | `1.5` | Instant thermal spike per context switch event (`°C`) |
| `MAX_EVENT_LOG_ENTRIES` | `150` | Ring buffer cap for live kernel event log (prevents memory growth) |
| `SAMPLE_INTERVAL_TICKS` | `10` | Telemetry snapshot every `0.50s` for real SVG time-series charts |

### Exact Thermal Update Formula (Per Core, Per Tick)
```text
if core.state === 'RUNNING' and core.processId !== null:
    deltaTemp = process.cpuHeatRatePerSec * FIXED_DT_SEC
    core.tempC = min(MAX_TEMP_C, core.tempC + deltaTemp)
else:
    // Passive cooling proportional to temperature above ambient (Newton's law feel)
    excess = max(0, core.tempC - AMBIENT_TEMP_C)
    coolStep = (HEAT_COOL_RATE_PER_SEC * (0.25 + 0.75 * (excess / 60))) * FIXED_DT_SEC
    core.tempC = max(AMBIENT_TEMP_C, core.tempC - coolStep)

// Hysteresis prevents rapid flicker right at 82°C
if not core.isThrottled and core.tempC >= THROTTLE_TEMP_C:
    core.isThrottled = true   // emit THROTTLE_ON event
if core.isThrottled and core.tempC <= THROTTLE_TEMP_C - 4.0:
    core.isThrottled = false  // emit THROTTLE_OFF event
```

### Exact Execution Progress Formula (Per Core, Per Tick)
Each process tracks `remainingCpuWork: number` in **work units** where `1.0` work unit = `1` nominal unthrottled tick (`0.05s`).
```text
if core.state === 'CONTEXT_SWITCH':
    core.contextSwitchRemainingTicks -= 1
    if core.contextSwitchRemainingTicks === 0:
        if core.processId !== null:
            core.state = 'RUNNING'
            emit EXEC event
        else:
            core.state = 'IDLE'
else if core.state === 'RUNNING':
    speed = core.isThrottled ? THROTTLE_SPEED_MULT : 1.0
    process.remainingCpuWork -= speed
    process.cpuTicksExecuted += 1
```
Using fractional `remainingCpuWork` with integer `tick` keeps thermal throttling smooth and completely deterministic!

### Exact Memory, Benign Growth & Leak Formula (Per Tick)
```text
for each process NOT in ('TERMINATED', 'KILLED', 'TIMED_OUT'):
    prevMem = process.currentMemoryMb
    if process.kind === 'leak':
        // Unbounded heap leak: aggressive while running, slow resident creep while parked (8%)
        rateMbPerSec = (process.state === 'RUNNING')
            ? process.growthRateMbPerSec
            : process.growthRateMbPerSec * LEAK_IDLE_GROWTH_FACTOR   // 0.08
        growth = rateMbPerSec * FIXED_DT_SEC
        process.memoryGrowthMb += growth
    else if process.isBenignGrower and process.state === 'RUNNING' and process.maxMemoryGrowthMb !== null:
        // Realistic bounded cache/JIT/buffer warming: grows ONLY while running, then plateaus!
        headroom = max(0, process.maxMemoryGrowthMb - process.memoryGrowthMb)
        if headroom > 0:
            growth = min(headroom, process.growthRateMbPerSec * FIXED_DT_SEC)
            process.memoryGrowthMb += growth

    process.currentMemoryMb = process.baseMemoryMb + process.memoryGrowthMb
    process.actualDeltaMbPerSec = (currentMemoryMb - prevMem) / FIXED_DT_SEC

usedMemoryMb = KERNEL_RESERVED_MB + sum(p.currentMemoryMb for all live processes)
```

> **Gameplay Fairness & Decision Depth (NO Perfect Oracle!):**
> - Every `leak` spawns disguised as a **`DAEMON`** with a normal service name (`cache-sync`, `log-buffer`, etc.).
> - Legitimate **benign growers** (`heavy` or `io` jobs marked `isBenignGrower = true`) also warm up memory at `12–18 MB/s` while running, **then plateau permanently at `36–60 MB` growth** (`actualDeltaMbPerSec === 0.0 MB/s`).
> - UI coloring depends **solely on observed `memoryGrowthMb`**, never on hidden `kind === 'leak'`:
>   - `memoryGrowthMb >= 24 MB` → subtle **amber** RSS indicator (could be a benign warm cache OR a leak — check `Δ MB/s`, progress bar, and whether it plateaus!)
>   - `memoryGrowthMb >= 76 MB` → **crimson** runaway alert (exceeds the `60 MB` benign warm-cache cap — safe signal to triage for `SIGKILL`!)
> - Killing a benign grower incurs the full **`-250` healthy-kill penalty**, turning memory triage into genuine engineering judgment instead of "click anything amber."

> **Memory Admission Safety:**
> If spawning a new process would immediately exceed `TOTAL_RAM_MB`, it STILL enters `READY` and pushes `usedMemoryMb` past `1024 MB` (clamped visually to `100%` bar width while showing exact MB overflow like `1056 / 1024 MB`), triggering the **1.50s OOM Grace Countdown** banner so the player can desperately `SIGKILL` a leak or heavy job to survive!

---

## 3. Process Classes (5 Authentic Types)

| Kind (`ProcessKind`) | Display Label | Realistic Names Pool | Base Priority | CPU Burst (sec) | Base RAM (MB) | Deadline Window (sec) | Heat Rate (°C/s) | Special Behavior |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `short` | `MICRO` | `auth-check`, `cache-hit`, `dns-lookup`, `rate-limit`, `jwt-verify`, `ping-probe` | `2` (Normal) | `1.2 – 2.2` | `14 – 22` | `9.0 – 13.0` | `5.5` | Fast turnaround; clears queue quickly |
| `heavy` | `COMPUTE` | `img-resize`, `ml-infer`, `db-index`, `video-enc`, `report-gen`, `hash-batch` | `1` (Low) | `5.0 – 8.5` | `44 – 64` | `21.0 – 28.0` | `12.0` | High heat (can trigger throttling); causes FIFO convoy; selected instances may be **benign cache growers** (`+36–60 MB` capped) |
| `urgent` | `VIP` | `checkout-tx`, `tls-hs`, `ws-beat`, `fraud-scan`, `pay-hook`, `otp-send` | `3` (High) | `1.5 – 2.6` | `18 – 28` | `5.5 – 7.5` | `7.5` | Tight SLA deadline; large penalty if missed |
| `io` | `I/O` | `pg-query`, `disk-flush`, `s3-upload`, `redis-sync`, `wal-commit`, `blob-fetch` | `2` (Normal) | `2.0 – 3.0` total (50/50 split) | `22 – 36` | `14.5 – 19.0` | `4.5` | Blocks on I/O (`1.6 – 2.6s`, frees core, retains RAM), returns to `READY`; selected instances may be **benign cache growers** |
| `leak` | `DAEMON` | `cache-sync`, `log-buffer`, `worker-pool`, `session-gc`, `event-bus`, `metric-agg` | `1` (Low) | `999.0` (never exits; est. `2.0–3.4s`) | `44 – 60` | `999.0` (no deadline) | `9.0` | Unbounded RSS leak (`22 – 32 MB/s` running, `8%` idle); disguised as `DAEMON` — never carries a hidden oracle label |

---

## 3B. Modeled vs. Intentionally Simplified OS Mechanics

For engineering honesty (and crisp CTO Q&A), here is exactly what v1 models faithfully vs. simplifies:

| Real OS Concept | Status in v1 | Rationale |
| :--- | :--- | :--- |
| Process Control Block & lifecycle (`READY`/`RUNNING`/`BLOCKED`/`EXIT`/`KILL`) | **Faithful** | Core educational centerpiece |
| Context-switch latency & thermal bump | **Faithful** | Teaches thrashing vs. preemption cost |
| DVFS thermal throttling with `4°C` hysteresis | **Faithful** | Prevents noisy boundary oscillation |
| I/O blocking freeing CPU while retaining RSS | **Faithful** | Classic memory-vs-CPU distinction |
| Benign bounded cache growth vs. unbounded heap leaks | **Faithful** | Introduces realistic false-positive triage |
| NUMA / L1–L2 cache affinity & migration penalty | **Simplified** (not modeled) | Out of 48h scope; listed in roadmap |
| Per-core frequency variance / SMT hyperthreading | **Simplified** (4 symmetric cores) | Keeps visual core comparison readable |
| Request timeout cleanup (`TIMED_OUT` auto-frees RAM/core) | **Simplified** (no zombie/reaper state) | Models RPC/context cancellation cleanly without zombie clutter |

---

## 4. Process Lifecycle State Machine (Real OS Diagram)

```text
  NEW ──(admit)──► READY ◄──(preempt / ctx-out)──┐
                    │                             │
                (dispatch)                        │
                    ▼                             │
             CONTEXT_SWITCH ──(6 ticks)──► RUNNING├──(I/O burst done)──► BLOCKED (I/O)
                    │                         │   │                           │
                    └──────(SIGKILL)──────────┼───┼──────(I/O complete)───────┘
                                              │   │             (re-enters READY)
                                              ▼   ▼
                                        TERMINATED / KILLED / TIMED_OUT
```

Every transition emits a real typed `KernelEvent` recorded into the simulation event ring buffer (`MAX_EVENT_LOG_ENTRIES = 150`).

---

## 5. Scoring & Transparent Metrics

### Arcade / Shift Score Formula
Calculated deterministically at the end of every tick (derived live from event counters, never hardcoded):

| Event | Points |
| :--- | :---: |
| Complete `short` (`MICRO`) | `+100` |
| Complete `heavy` (`COMPUTE`) | `+200` |
| Complete `urgent` (`VIP`) | `+250` |
| Complete `io` (`I/O`) | `+150` |
| `SIGKILL` a true `leak` | `+300` (`+100` early bonus if `memoryGrowthMb <= 112`) |
| Missed deadline (`TIMED_OUT`, non-urgent) | `-150` |
| Missed deadline (`TIMED_OUT`, `urgent`) | `-250` |
| Unintended `SIGKILL` of a healthy process | `-250` |
| Survived scenario end | `+500` + `Math.round(completionRatio * 500)` |

Minimum displayed score is clamped at `0` (raw penalty details stay visible in Post-Mortem breakdown).

### Real OS Engineering Metrics (Primary Ranking & Comparison Criteria!)
These are **ALWAYS prioritized above arcade score** in ranking and in the Post-Mortem table:
1. **Outcome:** `SURVIVED` | `OOM PANIC` | `SLA BREACH`
2. **Completed / Total Normal Tasks (`completionRatePct`)** — strictly non-leak jobs
3. **Effective Avg Latency (`effectiveAvgLatencySec`)** — **survivorship-bias-free and monotone**:
   - Completed task: `(completedTick - spawnTick) * FIXED_DT_SEC`
   - `TIMED_OUT` task: `deadlineOffsetTicks * FIXED_DT_SEC`
   - Unfinished at shift end or early crash (including tasks never spawned before crash): **`deadlineOffsetTicks * FIXED_DT_SEC`** *(never `durationSec`, so surviving a late-wave task never penalizes worse than timing out!)*
4. **P95 Effective Latency (`p95LatencySec`)** — 95th percentile of the same unbiased distribution
5. **Avg Wait (Completed) (`avgWaitCompletedSec`)** — always displayed alongside `completionRatePct`
6. **Max Wait (`maxWaitSec`)** — worst single wait in `READY` across all spawned normal tasks (`0` if no task ever spawned)
7. **Per-Class Breakdown (`perClassMetrics`)** — `short`, `heavy`, `urgent`, `io` (`total` = **full scenario count** for that class matching `totalNormalTasks`; `maxWaitSec = 0` if none spawned; shows completed, avg wait, max wait, misses) so the **FIFO convoy effect** and **SJF heavy starvation** are visibly unmistakable
8. **CPU Utilization (`%`)** — `(activeRunningCoreTicks / (elapsedTicks * CORE_COUNT)) * 100`
9. **Context Switches** — total core dispatch/preempt transitions
10. **SLA Misses & Urgent Misses**
11. **Peak RAM (`MB`)** & **Leak Policy** (`Manual` vs `Watchdog ≥120 MB / 72%`)
12. **Leaks Neutralized** (`leaksKilled / leaksSpawned`), **Healthy Kills**, **Throttle Time (`core-s`)**, **`pausesUsed`** (human transparency)

### Primary Ranking Order (Used by `rankByOsMetrics`)
1. `finishReason === 'survived'` beats crashes
2. Higher `completionRatePct`
3. Lower `effectiveAvgLatencySec`
4. Lower `missedDeadlines`
5. Higher `score` (secondary tie-breaker only)

---

## 6. Controls & Ergonomics (Fast, Clean, Intuitive)

Every critical action works with **both** mouse and keyboard:

| Action | Mouse | Keyboard |
| :--- | :--- | :--- |
| Select a process | Click any process row / core / I/O chip | `Tab` / `ArrowUp` / `ArrowDown` (inside Ready Queue) |
| Dispatch selected process to Core `0–3` | Click the Core Blade, OR drag process row onto Core Blade | Press `1`, `2`, `3`, or `4` |
| Auto-dispatch selected process to best idle core (or prompt preempt) | Double-click process row in Ready Queue | `Enter` |
| Preempt running process off a core back to `READY` | Click `Preempt` icon button on Core Blade | `P` (when inspecting a running process) |
| Force-kill selected process (`SIGKILL`) | Click `SIGKILL` button in Inspector or Core Blade | `K` or `Delete` |
| Pause / Resume | Click Pause icon in Top Bar | `Space` |
| Toggle Speed (`1×` locked in play; `1×`/`2×`/`4×` in replay only) | Click Speed chip (Replay bar) | `S` (Replay mode only) |
| Toggle Mute Audio | Click Audio icon in Top Bar | `M` |
| Clear selection / close drawer | Click empty space | `Escape` |

### Queue Sorting Options (Client-Side View Only — Never Changes Physics)
Player can sort their view of the Ready Queue with one crisp segmented control:
- **Urgency** (default — ascending remaining deadline time)
- **Arrival** (FIFO order)
- **Burst** (shortest remaining work)
- **RAM** (largest `currentMemoryMb` first — huge help for spotting leaks!)

### Anti-Frustration UX Details
- **Intentional `SIGKILL`:** Real OS `kill -9` terminates immediately on click/key (`K`) — hovering `SIGKILL` outlines the target row/core in crisp crimson so you confirm visually before firing.
- **Post-hoc kill feedback (not an oracle):** Only **after** termination does the game reveal whether the target was a true leak (emerald tag + `playKillLeak()`) or a healthy process (crimson tag + `playKillFault()`, `-250`). Nothing about a *live* process's hidden identity is ever exposed.
- **Preemption clarity:** When dragging a task over a busy core, the target core shows a crisp amber `PREEMPT PID #<x>` hint before drop.
- **Graceful onboarding inside the cockpit:** In `Boot Sequence` (`warmup`) only, subtle 1-line inline context tips appear strictly from observable facts (e.g., first time ANY process exceeds `+24 MB` growth, a quiet pill hints `Growing RSS — check live Δ MB/s before killing; benign caches plateau`). Zero modal popups blocking the game!

---

## 7. Win / Loss / Replay Parity

- **Pause transparency:** Pausing is allowed so players can inspect real PCB state like an incident commander, **and** `pausesUsed` is explicitly recorded in `RunSummary` and displayed transparently in the `You` row tooltip/metadata in Post-Mortem.
- **Fair manual speed:** Manual play is **locked strictly to `1×` real time** (`1× / 2× / 4×` speed control is available **only** in Replay mode).
- **Exact command transcript:** Every user command (`DISPATCH`, `PREEMPT`, `SIGKILL`) is recorded into `state.commandLog` (`{ tick, command }`) so the **`You` row is also visually replayable**!
- **Auto-start & Exact Seed Lock:** Opening a scenario starts immediately at `tick = 0` with tasks arriving within `0.5s`. Clicking `Retry Same Seed` passes the exact same `seed` (`?scenario=rush&seed=2048` URL-shareable).
- **Validated URL params:** `?scenario=` must be a valid `ScenarioId` and `?seed=` must be a base-10 integer clamped to `[1, 999999]` (see `docs/06 §6`). Invalid values silently fall back to the scenario's `defaultSeed` — never an error screen, never raw text into the PRNG.
