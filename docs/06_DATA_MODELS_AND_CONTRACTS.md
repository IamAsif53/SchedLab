# 06 — Data Models & TypeScript Contracts

All shared types live in `src/engine/types.ts` and constants in `src/engine/constants.ts`. **Do not redefine duplicate types across UI components.**

---

## 1. Core Identifiers & Enums (`src/engine/types.ts`)

```ts
export type ScenarioId = 'warmup' | 'rush' | 'incident';

export type AlgorithmId = 'manual' | 'fifo' | 'sjf' | 'round_robin' | 'priority_aging';

export type NormalProcessKind = 'short' | 'heavy' | 'urgent' | 'io';

export type ProcessKind = NormalProcessKind | 'leak';

export type LeakPolicy = 'manual' | 'watchdog_120mb_72pct';

export type ProcessState =
  | 'READY'
  | 'CONTEXT_SWITCH'
  | 'RUNNING'
  | 'BLOCKED'
  | 'TERMINATED'
  | 'KILLED'
  | 'TIMED_OUT';

export type CoreState = 'IDLE' | 'CONTEXT_SWITCH' | 'RUNNING';

export type FinishReason = 'survived' | 'oom_panic' | 'sla_breach';

export type QueueSortMode = 'urgency' | 'arrival' | 'burst' | 'ram';

export type AppScreen = 'launch' | 'playing' | 'replaying' | 'postmortem';

export type KernelEventType =
  | 'SPAWN'
  | 'DISPATCH'
  | 'EXEC'
  | 'PREEMPT'
  | 'IO_WAIT'
  | 'IO_DONE'
  | 'THROTTLE_ON'
  | 'THROTTLE_OFF'
  | 'EXIT'
  | 'SIGKILL'
  | 'TIMEOUT'
  | 'OOM_WARN'
  | 'OOM_RECOVER'
  | 'PANIC'
  | 'SHIFT_COMPLETE';
```

---

## 2. Configuration & Scenario Specs

```ts
export interface HardwareConfig {
  coreCount: number;                // 4
  totalRamMb: number;               // 1024
  kernelReservedMb: number;         // 128
  fixedDtSec: number;               // 0.05
  ticksPerSec: number;              // 20
  contextSwitchTicks: number;       // 6 (0.30s)
  oomGraceTicks: number;            // 30 (1.50s)
  ambientTempC: number;             // 38.0
  throttleTempC: number;            // 82.0
  maxTempC: number;                 // 98.0
  throttleSpeedMult: number;        // 0.60
  heatCoolRatePerSec: number;       // 10.5
  ctxSwitchHeatBumpC: number;       // 1.5
  roundRobinQuantumTicks: number;   // 40 (2.0s)
  oomWatchdogMinGrowthMb: number;   // 120
  oomWatchdogRamRatio: number;      // 0.72
  maxEventLogEntries: number;       // 150
  sampleIntervalTicks: number;      // 10 (0.50s)
}

export interface ProcessSpawnSpec {
  pid: number;                      // Deterministic sequential PID starting at 101
  name: string;                     // Realistic service name (e.g., "checkout-tx")
  kind: ProcessKind;
  spawnTick: number;
  basePriority: 1 | 2 | 3;          // 1 = Low, 2 = Normal, 3 = High
  totalCpuWork: number;             // Work units (= nominal unthrottled ticks; 999*20 for leaks)
  estimatedBurstWork: number;       // Disguised burst estimate visible to SJF (honest for leaks)
  baseMemoryMb: number;
  growthRateMbPerSec: number;       // 0 normally; 12–18 for benign growers; 22–32 for leaks (no oracle naming!)
  isBenignGrower: boolean;          // True for legitimate bounded warm-cache/JIT/buffer processes
  maxMemoryGrowthMb: number | null; // 36–60 for benign growers; null for unbounded leaks (JSON-safe!); 0 otherwise
  deadlineOffsetTicks: number;      // Relative to spawnTick
  cpuHeatRatePerSec: number;
  ioTriggerRemainingWork: number | null; // For 'io' processes: pause when remaining <= this
  ioDurationTicks: number;          // 0 for non-io processes
}

export interface ScenarioDefinition {
  id: ScenarioId;
  title: string;                    // e.g., "Flash Sale Spike"
  subtitle: string;                 // Crisp 1-line summary
  difficulty: 'Intro' | 'Standard' | 'Critical';
  durationTicks: number;            // 1200 (60s) or 1800 (90s)
  durationSec: number;              // 60 or 90
  maxMissedDeadlines: number;       // 8 (warmup), 12 (rush), 14 (incident)
  defaultSeed: number;              // 1042 / 2048 / 4096
  recommended: boolean;
  targetUtilBandPct: [number, number]; // e.g., [60, 78] verified by balance test
  waveMarkers: Array<{
    tick: number;
    label: string;                  // Neutral labels ONLY — never spoil hidden leaks! e.g., "Convoy Trap", "I/O Storm", "Peak Surge"
  }>;
}
```

---

## 3. Live Simulation Entities

```ts
export interface ProcessControlBlock {
  pid: number;
  name: string;
  kind: ProcessKind;
  state: ProcessState;
  basePriority: 1 | 2 | 3;
  spawnTick: number;
  readyEnteredTick: number;
  deadlineTick: number;
  totalCpuWork: number;
  estimatedBurstWork: number;
  remainingCpuWork: number;
  cpuTicksExecuted: number;
  waitTicks: number;
  preemptions: number;
  baseMemoryMb: number;
  memoryGrowthMb: number;
  currentMemoryMb: number;
  actualDeltaMbPerSec: number;      // Last measured live RSS growth rate (MB/s); 0 when capped/idle, retains last tick while paused
  growthRateMbPerSec: number;
  isBenignGrower: boolean;
  maxMemoryGrowthMb: number | null;
  cpuHeatRatePerSec: number;
  ioTriggerRemainingWork: number | null;
  ioDurationTicks: number;
  ioRemainingTicks: number;
  ioCompleted: boolean;
  assignedCoreId: number | null;
  completedTick: number | null;
  terminatedBy: 'none' | 'user' | 'watchdog' | 'timeout';
}

export interface CpuCore {
  id: number;                       // 0, 1, 2, 3
  state: CoreState;
  processId: number | null;
  contextSwitchRemainingTicks: number;
  quantumElapsedTicks: number;
  sliceElapsedTicks: number;
  tempC: number;
  isThrottled: boolean;
  activeRunningTicks: number;       // Cumulative ticks spent RUNNING
  throttledTicks: number;           // Cumulative ticks spent THROTTLED while RUNNING
}

export interface KernelEvent {
  seq: number;                      // Strictly increasing per run
  tick: number;
  type: KernelEventType;
  pid?: number;
  processName?: string;
  coreId?: number;
  detail: string;                   // Concise factual message (e.g., "PID 104 → Core 1 (ctx 0.30s)")
}

export interface SamplePoint {
  tick: number;
  timeSec: number;
  usedMemoryMb: number;
  readyCount: number;
  blockedCount: number;
  activeCores: number;              // 0..4
  peakTempC: number;
  completedCount: number;
  missedCount: number;
}
```

---

## 4. Engine Commands & Top-Level State

```ts
export type EngineCommand =
  | { type: 'DISPATCH'; coreId: number; processId: number; source: 'user' | 'scheduler' }
  | { type: 'PREEMPT'; coreId: number; source: 'user' | 'scheduler' }
  | { type: 'SIGKILL'; processId: number; source: 'user' | 'watchdog' };

export interface TimestampedCommand {
  tick: number;
  command: EngineCommand;
}

export interface EngineState {
  config: HardwareConfig;
  scenario: ScenarioDefinition;
  seed: number;
  algorithmId: AlgorithmId;
  leakPolicy: LeakPolicy;
  tick: number;
  spawnIndex: number;
  spawnSchedule: ProcessSpawnSpec[];
  cores: CpuCore[];
  processes: Record<number, ProcessControlBlock>;
  readyQueue: number[];             // PIDs currently in READY state
  blockedList: number[];            // PIDs currently in BLOCKED state
  usedMemoryMb: number;
  peakMemoryMb: number;
  oomPressureTicks: number;
  contextSwitches: number;
  completedNormalCount: number;
  spawnedNormalCount: number;       // Total non-leak tasks spawned in entire scenario
  spawnedLeakCount: number;         // Total leaks spawned in entire scenario
  missedDeadlines: number;
  urgentMissedDeadlines: number;
  leaksKilled: number;
  leaksKilledEarly: number;
  healthyKilled: number;
  score: number;
  pausesUsed: number;
  isFinished: boolean;
  finishReason: FinishReason | null;
  crashOffenderPid: number | null;
  eventSeq: number;
  events: KernelEvent[];            // Ring buffer capped at 150
  samples: SamplePoint[];
  recording: boolean;               // true during live run; false during transcript replay (prevents double-logging!)
  commandLog: TimestampedCommand[]; // Recorded transcript so ANY run (incl. You!) replays visually
}
```

> **`recording` contract:** `applyCommand()` appends to `commandLog` **only when
> `state.recording === true`**. Transcript replay sets `recording = false` before
> tick `0`, so a chained `Watch → Watch` never re-logs or grows the array.

---

## 5. Post-Mortem Metrics & Benchmark Contracts

```ts
export interface ClassMetricSummary {
  completed: number;
  total: number;                    // Full scenario count for this class (matches totalNormalTasks across all 4 classes)
  avgWaitSec: number;               // 0 if no task of this class completed
  maxWaitSec: number;               // 0 if no task of this class ever spawned/waited
  missed: number;
}

export interface RunSummary {
  algorithmId: AlgorithmId;
  label: string;                    // "You" | "FIFO" | "SJF" | "Round-Robin" | "Priority + Aging"
  leakPolicy: LeakPolicy;
  scenarioId: ScenarioId;
  seed: number;
  finishReason: FinishReason;
  survivedTicks: number;
  durationTicks: number;
  completedTasks: number;
  totalNormalTasks: number;
  completionRatePct: number;        // 0..100
  avgWaitCompletedSec: number;      // Completed normal tasks only (always shown with completionRatePct)
  effectiveAvgLatencySec: number;   // Unbiased & monotone: timeouts AND unfinished-at-end/crash = deadlineOffsetSec
  p95LatencySec: number;            // 95th percentile of effective latency across ALL normal tasks
  maxWaitSec: number;               // Worst single wait in READY across spawned normal tasks (0 if none)
  perClassMetrics: Record<NormalProcessKind, ClassMetricSummary>;
  cpuUtilizationPct: number;        // 0..100
  contextSwitches: number;
  missedDeadlines: number;
  urgentMissedDeadlines: number;
  peakMemoryMb: number;
  leaksKilled: number;
  totalLeaksSpawned: number;
  healthyKilled: number;
  throttleCoreSec: number;          // sum(core.throttledTicks) * FIXED_DT_SEC
  pausesUsed: number;               // Transparently surfaced on the player row
  score: number;                    // Secondary fun metric (never primary OS rank)
  crashOffenderPid: number | null;
}

export interface BenchmarkSeries {
  summary: RunSummary;
  samples: SamplePoint[];
  commandLog: TimestampedCommand[]; // Enables Watch replay on ALL 5 rows including You!
}

export interface BenchmarkHighlights {
  beatAlgoCount: number;            // How many of the 4 auto-schedulers the player beat on OS rank
  rankByOsMetrics: number;          // 1..5 (survived -> completionRate -> effectiveAvgLatency -> missed -> score)
  lowestLatencyAlgo: string;
  highestThroughputAlgo: string;
  fewestSwitchesAlgo: string;
}

export interface BenchmarkComparison {
  scenarioId: ScenarioId;
  seed: number;
  entries: BenchmarkSeries[];       // Always ordered: [manual, fifo, sjf, round_robin, priority_aging]
  highlights: BenchmarkHighlights;
}
```

---

## 6. Persistent Storage Schema (`src/runtime/storage.ts`)

Single key in `localStorage`: `'kernel_panic_v2_state'`

```ts
export interface BestRecord {
  scenarioId: ScenarioId;
  seed: number;
  finishReason: FinishReason;
  completionRatePct: number;
  effectiveAvgLatencySec: number;
  missedDeadlines: number;
  score: number;
  recordedAtIso: string;            // Real timestamp of the player's actual run
}

export interface PersistedAppState {
  version: 2;                       // v2: bests keyed by scenarioId + seed (v1 payloads are discarded on load)
  soundMuted: boolean;              // Default: false (subtle Web Audio cues)
  reducedMotion: boolean;           // Default: respects prefers-reduced-motion
  bestByRunKey: Record<string, BestRecord>; // Keyed by "${scenarioId}:${seed}" so different seeds never mix!
}
```

> **Why keyed by `(scenarioId, seed)`:** `?seed=` is player-supplied, so a "best" for
> `rush` on seed `2048` and seed `7` are different workloads and must never overwrite
> each other. Launch cards show the best for that scenario's `defaultSeed`; a custom-seed
> run is stored under its own key and shown only in Post-Mortem.

> **Rule Reminder:** `bestByRunKey` starts completely **empty** (`{}`). Never seed it with fake scores. When empty, UI displays `"No runs yet"`.

> **Seed input validation (mandatory — `?seed=` is untrusted user input):**
> `parseSeedParam(raw, fallback)` in `src/runtime/url.ts` must:
> 1. Reject anything that is not a base-10 integer string (`/^\d+$/`) → return `fallback`.
> 2. Clamp the parsed value into `[1, 999999]`.
> 3. Never pass raw query text into `createMulberry32`.
>
> `?scenario=` must be a member of `ScenarioId`; anything else falls back to the Launch
> screen. Invalid params are silently corrected, never surfaced as an error.

---

## 7. Canonical Constants (`src/engine/constants.ts`)

```ts
import type { HardwareConfig } from './types';

export const DEFAULT_HARDWARE_CONFIG: HardwareConfig = {
  coreCount: 4,
  totalRamMb: 1024,
  kernelReservedMb: 128,
  fixedDtSec: 0.05,
  ticksPerSec: 20,
  contextSwitchTicks: 6,
  oomGraceTicks: 30,
  ambientTempC: 38.0,
  throttleTempC: 82.0,
  maxTempC: 98.0,
  throttleSpeedMult: 0.6,
  heatCoolRatePerSec: 10.5,
  ctxSwitchHeatBumpC: 1.5,
  roundRobinQuantumTicks: 40,
  oomWatchdogMinGrowthMb: 120,
  oomWatchdogRamRatio: 0.72,
  maxEventLogEntries: 150,
  sampleIntervalTicks: 10,
};

export const RSS_AMBER_THRESHOLD_MB = 24;       // Observed growth warning (may still be benign cache!)
export const RSS_CRITICAL_THRESHOLD_MB = 76;    // Exceeds benign grower cap (60 MB) — runaway signal
export const BENIGN_GROWER_MAX_CAP_MB = 60;     // Hard upper cap for legitimate warm-cache growth
export const LEAK_IDLE_GROWTH_FACTOR = 0.08;    // Slow resident leak while queued/blocked (~1.8-2.6 MB/s)
export const LEAK_EARLY_KILL_MAX_GROWTH_MB = 112;

export const SCORE_VALUES = {
  completeShort: 100,
  completeHeavy: 200,
  completeUrgent: 250,
  completeIo: 150,
  killLeak: 300,
  killLeakEarlyBonus: 100,
  missNormal: -150,
  missUrgent: -250,
  killHealthy: -250,
  survivalBase: 500,
  survivalCompletionBonusMax: 500,
} as const;
```
