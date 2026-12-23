# 04 — OS Scheduling Algorithms & Fair Benchmark Specification

All four auto-schedulers live under `src/engine/schedulers/` and implement the exact same pure interface:

```ts
export interface SchedulerDecision {
  commands: EngineCommand[];
}

export interface SchedulingPolicy {
  id: Exclude<AlgorithmId, 'manual'>;
  name: string;
  shortName: string;
  description: string;
  preemptive: boolean;
  timeQuantumTicks: number | null;
  decide(state: Readonly<EngineState>): SchedulerDecision;
}
```

They emit the **exact same `EngineCommand` objects** (`DISPATCH`, `PREEMPT`, `SIGKILL`) that the human player triggers via mouse/keyboard! Nothing cheats, nothing bypasses context switches, nothing skips thermal throttling, nothing ignores memory.

---

## 1. Fair OOM Watchdog Rule (Shared by ALL Auto-Schedulers)

In real Linux systems, daemons such as `systemd-oomd` or `earlyoom` monitor runaway memory growth independently of CPU scheduling. To ensure fair human-vs-algorithm comparison:

```text
OOM_WATCHDOG_MIN_GROWTH_MB = 120
OOM_WATCHDOG_RAM_RATIO     = 0.72  // 737 MB out of 1024 MB

function checkOomWatchdog(state): EngineCommand[]
  commands = []
  ramRatio = state.usedMemoryMb / state.config.totalRamMb
  if ramRatio < OOM_WATCHDOG_RAM_RATIO:
      return commands

  // Find live process with largest memoryGrowthMb >= 120
  suspect = argmax(
      liveProcesses where p.memoryGrowthMb >= OOM_WATCHDOG_MIN_GROWTH_MB,
      key = p.memoryGrowthMb
  )
  if suspect exists:
      commands.push({ type: 'SIGKILL', processId: suspect.id, source: 'watchdog' })
  return commands
```

### Why This Rule Is Scientifically Honest
- **Never false-positives on benign growers:** Benign warm-cache growers cap at `maxMemoryGrowthMb <= 60 MB`, strictly below the `120 MB` watchdog trigger!
- **Separates scheduling from leak policy:** Because leaks affect Peak RAM and OOM risk, `RunSummary` explicitly records `leakPolicy` (`'manual'` vs `'watchdog_120mb_72pct'`) and displays scheduling metrics strictly over the **non-leak normal task set** (`completedNormal / totalNormal`, `perClassMetrics`, `maxWaitSec`, `effectiveAvgLatencySec`).
- **Doesn't make algorithms invincible:** A leak still grows `120+ MB` and spikes total RAM past `72%` before the watchdog fires — so a vigilant human who distinguishes an unbounded leak early can still **beat** the algorithms on Peak RAM and completion!
- **Explicitly disclosed in UI:** The Post-Mortem benchmark table shows a dedicated `Leak Policy` badge and footnote: *"Auto-schedulers share a fair earlyoom-style watchdog (kills RSS growth ≥ 120 MB above 72% total RAM)."*

---

## 2. Algorithm 1 — FIFO (First-In, First-Out)

- **File:** `src/engine/schedulers/fifo.ts`
- **ID:** `'fifo'` | **Display:** `FIFO` | **Preemptive:** `false` | **Quantum:** `null`
- **Educational Highlight:** Clearly demonstrates the **Convoy Effect** — a queue of slow `heavy` jobs clogs all 4 cores while tiny `short`/`urgent` requests starve and time out behind them.
- **Exact Rule:**
  1. Run `checkOomWatchdog(state)`.
  2. Collect all `IDLE` cores (sorted ascending by `core.id`).
  3. Collect all `READY` processes sorted ascending by `(readyEnteredTick, id)`.
     - *Note:* I/O-returning processes use their updated `readyEnteredTick` (standard ready queue tail behavior).
  4. Pair each idle core with the next ready process (`DISPATCH`). Never preempt a running process.

---

## 3. Algorithm 2 — SJF (Shortest Job First, Non-Preemptive)

- **File:** `src/engine/schedulers/sjf.ts`
- **ID:** `'sjf'` | **Display:** `SJF` | **Preemptive:** `false` | **Quantum:** `null`
- **Educational Highlight:** Achieves very low **Average Wait Time** for micro tasks, but demonstrates **Starvation** of long `heavy` compute jobs under sustained traffic bursts (causing SLA timeouts on heavy workloads).
- **Exact Rule:**
  1. Run `checkOomWatchdog(state)`.
  2. Collect all `IDLE` cores (ascending by `core.id`).
  3. Collect all `READY` processes sorted ascending by `(remainingCpuWork, spawnTick, id)`.
     - *Leak Realism:* Because a real OS cannot know a runaway daemon's true infinite burst time beforehand, `sjf` estimates a `leak`'s remaining work using its **initial disguised burst estimate** (`estimatedBurstWork`), NOT `999.0` — so SJF can realistically get fooled by a leak just like a human scheduler!
  4. Pair each idle core with the next shortest process (`DISPATCH`). Never preempt a running process.

---

## 4. Algorithm 3 — Round-Robin (`q = 2.0s`)

- **File:** `src/engine/schedulers/roundRobin.ts`
- **ID:** `'round_robin'` | **Display:** `Round-Robin` | **Preemptive:** `true` | **Quantum:** `40` ticks (`2.0s`)
- **Educational Highlight:** Guarantees fair response times and prevents convoy lockups, but visibly incurs **Context-Switch Overhead** (`6 ticks = 0.30s` per swap) and extra thermal bumps under heavy saturation.
- **Exact Rule:**
  1. Run `checkOomWatchdog(state)`.
  2. Maintain FIFO ordering of `READY` queue (`readyEnteredTick`, `id`).
  3. For each core currently `RUNNING` a process `p`:
     - Check `core.quantumElapsedTicks >= 40`.
     - If true **and** `readyQueue.length > 0`:
       - Pop the oldest ready process `next` (excluding processes already scheduled this tick).
       - Emit `DISPATCH(core.id, next.id)` (which atomically preempts `p` back to the tail of `READY` with updated `readyEnteredTick = state.tick`, triggers `CONTEXT_SWITCH`, and starts `next`).
  4. For each `IDLE` core, dispatch the next remaining process in FIFO order.
  5. Do **not** preempt a core already in `CONTEXT_SWITCH`.

---

## 5. Algorithm 4 — Priority + Aging (Dynamic Preemptive)

- **File:** `src/engine/schedulers/priorityAging.ts`
- **ID:** `'priority_aging'` | **Display:** `Priority + Aging` | **Preemptive:** `true` | **Quantum:** `null`
- **Educational Highlight:** The strongest classical baseline — closely rivals a skilled human by prioritizing urgent VIPs, boosting waiting tasks with aging to prevent starvation, and avoiding unnecessary thrashing via hysteresis!
- **Effective Priority Formula:**
  ```text
  waitSec = (state.tick - p.readyEnteredTick) * FIXED_DT_SEC
  urgencyBonus = 0
  if p.kind !== 'leak':
      slackSec = max(0, (p.deadlineTick - state.tick) * FIXED_DT_SEC)
      if slackSec < 3.5:
          urgencyBonus = 2.2
      else if slackSec < 6.0:
          urgencyBonus = 1.0

  // +0.25 priority per second spent waiting in READY prevents starvation
  agingBonus = min(3.0, waitSec * 0.25)

  effectivePriority(p) = p.basePriority + agingBonus + urgencyBonus
  ```
- **Exact Rule:**
  1. Run `checkOomWatchdog(state)`.
  2. Sort `READY` processes descending by `(effectivePriority, -deadlineTick, -spawnTick, id)`.
  3. Dispatch to all `IDLE` cores first.
  4. Preemption check (with anti-thrash hysteresis threshold `PREEMPT_MARGIN = 1.4` and minimum run guard `MIN_SLICE_TICKS = 12` = `0.60s`):
     - Find remaining highest-priority `READY` process `candidate`.
     - Find `RUNNING` core with lowest `effectivePriority(running)` where `core.sliceElapsedTicks >= 12`.
     - If `effectivePriority(candidate) >= effectivePriority(running) + 1.4`, emit `DISPATCH(core.id, candidate.id)`.
     - Repeat while eligible pairs exist (at most once per core per tick).

---

## 6. Headless Benchmark Runner (`src/engine/benchmark.ts`)

When a player finishes (or crashes) a scenario:

```ts
export function runBenchmarkSuite(
  scenarioId: ScenarioId,
  seed: number,
  playerSummary: RunSummary,
  playerSamples: SamplePoint[],
  playerCommandLog: TimestampedCommand[],
): BenchmarkComparison
```

1. Generates the **exact** `ScenarioDefinition` and `ProcessSpawnSpec[]` using `(scenarioId, seed)`.
2. Runs each of `['fifo', 'sjf', 'round_robin', 'priority_aging']` from `tick = 0` to completion/crash inside a tight synchronous `while (!state.isFinished)` loop with **zero rendering, zero `setTimeout`, zero `requestAnimationFrame`**.
3. Total ticks across all 4 runs = max `4 × 1800 = 7200` simple ticks → **target `< 15 ms`**, UX budget `< 25 ms`, hard CI test bound `< 50 ms`! (If ever slow on low-end mobile devices, Phase 5 allows wrapping in a Web Worker; desktop runs cleanly after a 1-frame yield so the outcome banner paints instantly.)
4. Computes **identical** unbiased `RunSummary` metrics using `src/engine/metrics.ts` (including `effectiveAvgLatencySec`, `maxWaitSec`, `perClassMetrics`, `pausesUsed`, and `leakPolicy`).
5. Also preserves `playerCommandLog` inside the `manual` entry so **all 5 rows** (including **`You`**) support visual `Watch` replay!
6. Returns:
   - `entries`: ordered array `[manual, fifo, sjf, round_robin, priority_aging]` (each with `RunSummary`, `SamplePoint[]`, and `commandLog`).
   - `highlights`: computed real insights ranked by **real OS metrics first** (`survived` → `completionRatePct` → `effectiveAvgLatencySec` → `missedDeadlines` → `score` tie-breaker), plus `beatAlgoCount`, `lowestLatencyAlgo`, `highestThroughputAlgo`, and `fewestSwitchesAlgo`.

---

## 7. Expected Behavioral Signatures (Sanity Check Tests!)

Your Vitest test suite (`tests/engine/schedulers.test.ts`) should assert realistic OS trade-offs on `rush` (seed `2048`):

| Algorithm | Expected OS Signature |
| :--- | :--- |
| `FIFO` | Lower context switches than Round-Robin; worse urgent/short wait time than Priority + Aging due to convoy blocking behind `heavy` jobs |
| `SJF` | Lower average wait time than FIFO on completed short tasks |
| `Round-Robin` | Higher context-switch count than FIFO and SJF (strictly verifies quantum preemption works!) |
| `Priority + Aging` | Fewer urgent SLA misses than FIFO; survives or clearly outperforms FIFO overall |
| **Determinism** | Running any algorithm twice with `(rush, 2048)` returns **deeply equal** `RunSummary` (`toEqual`) |
