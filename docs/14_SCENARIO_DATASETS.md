# 14 — Deterministic Scenario Datasets & Wave Blueprints

Every scenario is compiled by `src/engine/scenarios.ts` from a declarative wave template + `createMulberry32(seed)`. Zero randomness escapes the seed. **All `tick` values assume `TICKS_PER_SEC = 20` (`FIXED_DT_SEC = 0.05`).**

All wave counts, normal core-seconds, and offered CPU utilization percentages below were **mathematically verified** against the midpoint burst ranges (`short = 1.70s`, `heavy = 6.75s`, `urgent = 2.05s`, `io = 2.50s` CPU).

---

## 1. Realistic Service Name Pools

```ts
export const NAME_POOLS: Record<ProcessKind, readonly string[]> = {
  short:  ['auth-check', 'cache-hit', 'dns-lookup', 'rate-limit', 'jwt-verify', 'ping-probe', 'flag-eval', 'cors-pref'],
  heavy:  ['img-resize', 'ml-infer', 'db-index', 'video-enc', 'report-gen', 'hash-batch', 'pdf-render', 'tar-backup'],
  urgent: ['checkout-tx', 'tls-hs', 'ws-beat', 'fraud-scan', 'pay-hook', 'otp-send', 'order-lock', 'id-verify'],
  io:     ['pg-query', 'disk-flush', 's3-upload', 'redis-sync', 'wal-commit', 'blob-fetch', 'log-ship', 'sqs-drain'],
  leak:   ['cache-sync', 'log-buffer', 'worker-pool', 'session-gc', 'event-bus', 'metric-agg'],
};
```
Sequential PIDs start at **`101`** sorted ascending by `(spawnTick, waveIndex)`.

---

## 2. Canonical Per-Kind Deterministic Parameter Ranges

Identical to `docs/03_GAME_DESIGN_AND_MECHANICS.md` §3 (**single canonical source**):

| Kind | Priority | CPU Burst (sec) | Midpoint (s) | Base RAM (MB) | Deadline Offset (sec) | Heat (°C/s) | I/O Details | Memory Growth Details |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| `short` | `2` | `1.2 – 2.2` | `1.70` | `14 – 22` | `9.0 – 13.0` | `5.5` | None | `0 MB/s` |
| `heavy` | `1` | `5.0 – 8.5` | `6.75` | `44 – 64` | `21.0 – 28.0` | `12.0` | None | Normally `0 MB/s`; if `isBenignGrower`: `12–18 MB/s` running only, capped `36–60 MB` |
| `urgent` | `3` | `1.5 – 2.6` | `2.05` | `18 – 28` | `5.5 – 7.5` | `7.5` | None | `0 MB/s` |
| `io` | `2` | `2.0 – 3.0` total (50/50 split) | `2.50` | `22 – 36` | `14.5 – 19.0` | `4.5` | Blocks `1.6 – 2.6s` halfway | Normally `0 MB/s`; if `isBenignGrower`: `12–18 MB/s` running only, capped `36–60 MB` |
| `leak` | `1` | `999.0` (`estimatedBurst`: `2.0 – 3.4s`) | — | `44 – 60` | `999.0` | `9.0` | None | Unbounded (`maxMemoryGrowthMb: null`): `22–32 MB/s` running (`8%` idle = `~1.8–2.6 MB/s`) |

*Leak-Free Residency Check (Little's Law, `TOTAL_RAM_MB = 1024`, `KERNEL_RESERVED_MB = 128`):*
Weighted avg base RAM ≈ `28–31 MB` per normal task — so even at `8–14s` turnaround with 2 active benign growers (`+54 MB` avg), leak-free residency stays **`349–475 MB`** (`warmup`), **`461–629 MB`** (`rush`), and **`513–721 MB`** (`incident`) — leaving ample headroom below `900 MB` so OOM panic is driven by **unbounded leaks**, never baseline normal load!

*Conversion:* `workUnits = Math.round(burstSec * 20)`. For `io`, `ioTriggerRemainingWork = Math.round(totalCpuWork * 0.5)` and `ioDurationTicks = Math.round(ioSec * 20)`.

---

## 3. Scenario 1 — `warmup` (`Boot Sequence`)

- **Difficulty:** `Intro` | **Duration:** `60s` (`1200 ticks`, `240 core-s`) | **Max Missed:** `8` | **Default Seed:** `1042` | **Recommended:** `false`
- **Target Offered Utilization Band:** **`40% – 55%`** | **Computed Midpoint:** **`46.3%`** (`111.2 / 240 core-s`)
- **Purpose:** Smooth first-time learning curve covering dispatch, preemption, I/O blocking, **1 benign cache grower** (teaches not to blind-kill amber!), and **1 unbounded leak**.

| Wave | Window (sec) | Normal Tasks (`short`/`heavy`/`urgent`/`io`) | Normal Count | Normal Core-s | Wave Load % | Leaks | Benign Growers* |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| 1. Cold Boot | `0.5 – 15.0` | `4` / `2` / `2` / `2` | `10` | `29.4` | `51%` | `0` | `1` (`heavy` or `io`) |
| 2. Second Wave | `17.0 – 35.0` | `5` / `2` / `3` / `3` | `13` | `35.6` | `50%` | `1` (`20.0s`, `24 MB/s`) | `0` |
| 3. Login Burst | `37.0 – 52.0` | `6` / `3` / `4` / `3` | `16` | `46.1` | `77%` | `0` | `0` |
| **Total** | — | **`15` / `7` / `9` / `8`** | **`39`** | **`111.2`** | **`46.3%` overall** | **`1`** | **`1`** |

*\*Benign growers are counted inside the Normal Tasks (they are legitimate `heavy`/`io` jobs with `isBenignGrower = true`, NOT extra PIDs).*
**Total PIDs:** `39 + 1 = 40`. Avg spawn rate: `0.78 normal/s`.
**Wave Markers (neutral — no leak spoilers!):** `[{ tick: 340, label: 'Second Wave' }, { tick: 740, label: 'Login Burst' }]`

---

## 4. Scenario 2 — `rush` (`Flash Sale Spike`) — Flagship Default Demo

- **Difficulty:** `Standard` | **Duration:** `90s` (`1800 ticks`, `360 core-s`) | **Max Missed:** `12` | **Default Seed:** `2048` | **Recommended:** `true`
- **Target Offered Utilization Band:** **`60% – 78%`** | **Computed Midpoint:** **`63.1%`** (`227.3 / 360 core-s`; Wave 2 spikes **`107%`**!)
- **Purpose:** Flagship benchmark scenario engineered to create **real queue buildup**, exposing FIFO's convoy effect (`urgent` wait spike), SJF's heavy-job lag, Round-Robin's context-switch overhead, and Priority + Aging's balance — plus **2 benign cache growers** vs **2 unbounded leaks**.

| Wave | Window (sec) | Normal Tasks (`short`/`heavy`/`urgent`/`io`) | Normal Count | Normal Core-s | Wave Load % | Leaks | Benign Growers* |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| 1. Warm Traffic | `0.5 – 17.0` | `5` / `2` / `3` / `2` | `12` | `33.1` | `50%` | `0` | `1` |
| 2. Convoy Trap | `18.0 – 36.0` | `6` / `7` / `6` / `3` | `22` | `77.3` | **`107%`** | `0` | `0` |
| 3. I/O Storm | `38.0 – 57.0` | `6` / `3` / `5` / `6` | `20` | `55.7` | `73%` | `1` (`38.0s`, `26 MB/s`) | `1` |
| 4. Peak Surge | `59.0 – 78.0` | `7` / `4` / `6` / `4` | `21` | `61.2` | `81%` | `1` (`63.0s`, `28 MB/s`) | `0` |
| **Total** | — | **`24` / `16` / `20` / `15`** | **`75`** | **`227.3`** | **`63.1%` overall** | **`2`** | **`2`** |

**Total PIDs:** `75 + 2 = 77`. Avg spawn rate: `0.94 normal/s`.
**Wave Markers (neutral):** `[{ tick: 360, label: 'Convoy Trap' }, { tick: 760, label: 'I/O Storm' }, { tick: 1180, label: 'Peak Surge' }]`

---

## 5. Scenario 3 — `incident` (`Production Outage`)

- **Difficulty:** `Critical` | **Duration:** `90s` (`1800 ticks`, `360 core-s`) | **Max Missed:** `14` | **Default Seed:** `4096` | **Recommended:** `false`
- **Target Offered Utilization Band:** **`74% – 92%`** | **Computed Midpoint:** **`80.4%`** (`289.4 / 360 core-s`; sustained `94–104%`!)
- **Purpose:** High-saturation stress test combining DVFS thermal throttling, **3 unbounded leaks**, **3 benign warm-cache growers**, and sustained VIP pressure.

| Wave | Window (sec) | Normal Tasks (`short`/`heavy`/`urgent`/`io`) | Normal Count | Normal Core-s | Wave Load % | Leaks | Benign Growers* |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| 1. Alert Cascade | `0.5 – 19.0` | `6` / `6` / `6` / `4` | `22` | `73.0` | `99%` | `0` | `1` |
| 2. Retry Wave | `20.0 – 40.0` | `7` / `7` / `7` / `4` | `25` | `83.5` | **`104%`** | `1` (`22.0s`, `28 MB/s`) | `1` |
| 3. Memory Crunch | `42.0 – 62.0` | `6` / `6` / `6` / `5` | `23` | `75.5` | `94%` | `2` (`46.0s` `30 MB/s`, `60.0s` `32 MB/s`) | `1` |
| 4. Stabilization | `64.0 – 79.0` | `6` / `4` / `5` / `4` | `19` | `57.5` | `96%` | `0` | `0` |
| **Total** | — | **`25` / `23` / `24` / `17`** | **`89`** | **`289.4`** | **`80.4%` overall** | **`3`** | **`3`** |

**Total PIDs:** `89 + 3 = 92`. Avg spawn rate: `1.11 normal/s`.
**Wave Markers (neutral):** `[{ tick: 400, label: 'Retry Wave' }, { tick: 840, label: 'Memory Crunch' }, { tick: 1280, label: 'Stabilization' }]`

---

## 6. Wave Spacing Rule (Guaranteed Convoy Effect)

Inside each wave window `[startTick, endTick]`, space processes evenly with deterministic jitter (`±0.45s`, clamped inside window):
- For **`rush` Wave 2 (`Convoy Trap`)**, explicitly place the first **`5` `heavy` jobs** in the opening `25%` (`18.0s–22.5s`) to lock all 4 cores immediately, the remaining **`2` `heavy` jobs** across `25.0s–31.0s` to sustain tail convoy pressure, and the `urgent` & `short` burst across `22.5s–34.5s`!
- For **`leak` spawns**, place them at their exact target ticks listed above.
- Sort the final compiled schedule ascending by `spawnTick`, then assign sequential `pid = 101 + index`.

---

## 7. Automated Balance Tuning Gate (`tests/engine/balance.test.ts`)

During **Phase 2**, `balance.test.ts` measures both **CPU utilization** (against `SCENARIOS[id].targetUtilBandPct`) and **leak-free RAM residency** (`includeLeaks: false`, asserting `survived` and `peakMemoryMb < 900`), then prints real benchmark results across all 4 algorithms. If any behavioral signature in `docs/04_OS_SCHEDULING_ALGORITHMS.md` §7 fails to appear clearly, tune **only** spawn spacing or deadline offsets (or base RAM) inside `src/engine/scenarios.ts` (never rig scheduler code!), **re-run `balance.test.ts`, `fuzz.test.ts`, and `schedulers.test.ts`**, and document the tweak in a comment in `scenarios.ts`.
