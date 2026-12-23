# 11 — Phased Build Plan (48-Hour Serial Execution)

Follow these **7 phases strictly in order** (Phase 0 → Phase 6). Do not skip ahead or batch UI before the headless engine passes every test. Each phase ends with a concrete **Verification Gate**.

---

## Descope Ladder (If Time Gets Tight Inside 48 Hours)

Never ship a half-finished mess. Cut strictly from the bottom up:

| Priority | Scope Included | When to Stop |
| :--- | :--- | :--- |
| **Must-Have (Ship Floor)** | Pure engine + `Flash Sale Spike` (`rush`) + click/keyboard scheduling + `FIFO`/`SJF`/`RR`/`Priority+Aging` comparison table with unbiased OS metrics & per-class breakdown | Minimum impressive live demo |
| **Should-Have (Target v1)** | All 3 balanced scenarios + benign cache growers vs. leaks + inline SVG charts + visual replay (`1×/2×/4×`, incl. `You` transcript) + `?scenario=&seed=` URL param | Full intended submission |
| **Could-Have (Cut First)** | Drag-and-drop refinement, procedural Web Audio synthesizer, `ConceptsDrawer` SVG polish, extra CSS micro-transitions | Skip if Phase 4 slips > 3 h |

## Key Risk Register

| Risk | Mitigation Built Into Plan |
| :--- | :--- |
| Scenario load too easy or too brutal | Dedicated **Phase 2 Balance Checkpoint** (`tests/engine/balance.test.ts`) verifies utilization bands (`40–55%`, `60–78%`, `74–92%`) BEFORE any UI coding begins |
| Phase 4 UI overruns schedule | Follow Descope Ladder — build click + keyboard (`1–4`, `K`) first, drag-and-drop last |
| Automated build "passes" with broken `1280×720` layout | Phase 6 runs a required headless browser check (via Chrome DevTools MCP or zero-install `npx playwright`) asserting zero overflow, zero console errors, and `< 350` DOM nodes |
| `eslint-plugin-react-hooks` / TS vitest config breakage | Fixed upfront in `templates/config-reference.md` |

---

## Timeline Overview

```text
Day 1 (Hours 0–16)
  Phase 0 (H 0–2)   → Scaffold, Configs, CI, Tokens & Test Harness
  Phase 1 (H 2–8)   → Pure Headless OS Simulation Engine + Unit Tests
  Phase 2 (H 8–14)  → 4 Schedulers, Watchdog, Balance Tuning & Fuzz Tests (Dedicated 2 h tuning!)
  Phase 3 (H 14–18) → Design System, Launch Screen & Persistent Storage

Day 2 (Hours 18–36 + 12 h Buffer)
  Phase 4 (H 18–26) → Full Interactive Cockpit (Click/Keys first, DnD second)
  Phase 5 (H 26–32) → Post-Mortem Benchmarks, Per-Class Table, SVG Charts & Replay (incl. You)
  Phase 6 (H 32–36) → Smoke + Automated Layout/Console Check, Build Polish & Deployment
  Buffer  (H 36–48) → Live rehearsal, visual fine-tuning, mentor Q&A prep
```

---

## Phase 0 — Scaffold, Configs & Design Tokens (Hours 0–2)

**Goal:** Clean compilable Vite + React 19 + TS strict + Tailwind v4 + Vitest + ESLint project alongside existing `docs/`, `prompts/`, and `templates/`.

**Files to create:**
- `package.json` (from `templates/config-reference.md`)
- `index.html` (obsidian `#090A0D` initial background, crisp title `"Kernel Panic — OS Scheduler Simulator"`)
- `vite.config.ts` (`base: './'`), `vitest.config.ts`, `eslint.config.js` (explicit `react-hooks` rules), `.prettierrc`, `.gitignore`, `.github/workflows/ci.yml`
- `src/styles/tokens.css`, `src/styles/animations.css`
- `src/main.tsx` (imports `@fontsource-variable/inter` and `@fontsource-variable/jetbrains-mono`, mounts `<App />`)
- `src/App.tsx` (minimal clean obsidian placeholder confirming fonts & tokens load)
- `src/engine/types.ts`, `src/engine/constants.ts` (exact copy from `docs/06_DATA_MODELS_AND_CONTRACTS.md`)

**Commands:**
```powershell
npm install react@^19 react-dom@^19 lucide-react@latest @fontsource-variable/inter @fontsource-variable/jetbrains-mono
npm install -D vite@^6 @vitejs/plugin-react@^4 typescript@^5 @types/react@^19 @types/react-dom@^19 @types/node@^22 tailwindcss@^4 @tailwindcss/vite@^4 vitest@^3 @testing-library/react@^16 @testing-library/jest-dom@^6 jsdom@^26 eslint@^9 @eslint/js@^9 typescript-eslint@^8 eslint-plugin-react-hooks@^5 eslint-plugin-react-refresh@^0.4 prettier@^3
```

**Verification Gate:**
```powershell
npm run typecheck; if ($LASTEXITCODE -eq 0) { npm run build }; if ($LASTEXITCODE -eq 0) { npm run lint }
```
- `dist/` builds cleanly with zero errors.
- `docs/`, `prompts/`, `templates/` remain untouched.

---

## Phase 1 — Pure Headless OS Simulation Engine (Hours 2–8)

**Goal:** Complete deterministic simulation kernel (`src/engine/`) with **zero** React/DOM imports and comprehensive unit tests.

**Files to create:**
- `src/engine/prng.ts` (`createMulberry32`, `intRange`, `floatRange`, `pick`)
- `src/engine/scenarios.ts` (exact wave specs from `docs/14_SCENARIO_DATASETS.md`)
- `src/engine/simulation.ts`:
  - `createInitialState(scenarioId, seed, algorithmId)`
  - `applyCommand(state, command)` (`DISPATCH`, `PREEMPT`, `SIGKILL`)
  - `stepTick(state)` (exact 10-step order from `docs/05_SYSTEM_ARCHITECTURE.md`)
  - `getSortedReadyQueue(state, sortMode)`
  - `findBestIdleCore(state)`
- `src/engine/metrics.ts` (`computeRunSummary`, `computeScoreDelta`)
- `src/engine/index.ts` (barrel export)
- `tests/engine/prng.test.ts`
- `tests/engine/simulation.test.ts`

**Critical Edge Cases to Handle Here:**
- Preempting a process already inside `CONTEXT_SWITCH` swaps target cleanly without double-counting leaks/memory.
- I/O process entering `BLOCKED` frees core immediately (`IDLE`) while keeping its `currentMemoryMb` counted!
- `TIMED_OUT` cleans up process regardless of whether it was in `READY`, `RUNNING`, `CONTEXT_SWITCH`, or `BLOCKED`.
- `OOM_GRACE_TICKS` resets to `0` if player kills a leak before tick `30`, emitting `OOM_RECOVER`.
- Every `leak` uses realistic name (`DAEMON` badge) and grows unbounded (`8%` idle); benign growers (`isBenignGrower`) grow only while `RUNNING` and cap strictly at `36–60 MB` (`maxMemoryGrowthMb: 36..60`; leaks use `null`, JSON-safe; `actualDeltaMbPerSec === 0` once capped).
- `recording: boolean` controls `commandLog` capture (`true` live, `false` during transcript replay so chained Watch → Watch never double-logs).
- Event ring buffer stays strictly `<= 150` entries.

**Verification Gate:**
```powershell
npm run typecheck; if ($LASTEXITCODE -eq 0) { npm test }
```
- All PRNG and simulation invariant tests pass.
- Grep check verifies zero `react`, `window`, `document`, `Math.random`, or `Date.now` inside `src/engine/`.

---

## Phase 2 — Scheduling Algorithms, Balance Tuning & Fuzz Suite (Hours 8–14)

**Goal:** Implement all 4 classic OS schedulers + shared fair OOM watchdog + headless benchmark comparator + **verified scenario balance** + 20-seed fuzz tests.

**Files to create:**
- `src/engine/schedulers/watchdog.ts` (`checkOomWatchdog`)
- `src/engine/schedulers/fifo.ts`
- `src/engine/schedulers/sjf.ts`
- `src/engine/schedulers/roundRobin.ts`
- `src/engine/schedulers/priorityAging.ts`
- `src/engine/schedulers/index.ts` (registry)
- `src/engine/benchmark.ts` (`runHeadlessAlgorithm`, `runBenchmarkSuite`, `computeHighlights`)
- Update `src/engine/index.ts` exports
- `tests/engine/schedulers.test.ts`
- `tests/engine/balance.test.ts` (**dedicated balance gate!**)
- `tests/engine/fuzz.test.ts` (**20 seeds × 3 scenarios × 4 algorithms!**)
- `tests/engine/benchmark.test.ts`

**Verification Gate:**
```powershell
npm run typecheck; if ($LASTEXITCODE -eq 0) { npm test }
```
- Confirm identical results across repeated runs (strict determinism).
- Confirm `balance.test.ts` passes offered CPU utilization bands read from `SCENARIOS[id].targetUtilBandPct`, passes **leak-free RAM residency** (`finishReason === 'survived'` and `peakMemoryMb < 900` with leaks disabled!), and prints the full 4-algorithm diagnostic matrix.
- Confirm `fuzz.test.ts` passes all `240` randomized runs (`20 × 3 × 4`) with zero NaNs, zero `Infinity` values in `RunSummary`, and exact memory conservation.
- Confirm `Round-Robin` generates strictly more context switches than `FIFO` on `rush` (`seed 2048`).
- Confirm full 4-algorithm suite runs under `50 ms` CI hard bound (target `< 15 ms`, UX `< 25 ms`).

---

## Phase 3 — Runtime Bridge, Storage & Launch View (Hours 14–18)

**Goal:** Build the browser adapter (`SimulationController` + `useSimulation`), safe `localStorage`, shared formatters, common UI primitives, and the polished **Launch Screen**.

**Files to create:**
- `src/runtime/formatters.ts`
- `src/runtime/storage.ts`
- `src/runtime/simulationController.ts`
- `src/runtime/useSimulation.ts`
- `src/audio/soundEngine.ts` (safe no-op fallback if unavailable)
- `src/components/common/ErrorBoundary.tsx`
- `src/components/common/Keycap.tsx`
- `src/components/common/StatusBadge.tsx`
- `src/components/launch/ScenarioCard.tsx`
- `src/components/launch/LaunchView.tsx`
- `src/components/drawer/ConceptsDrawer.tsx` (clean OS state SVG diagram + algorithm reference + keyboard guide)
- `src/runtime/url.ts` (`parseSeedParam` + `parseScenarioParam` — validated `?scenario=&seed=` parsing, never raw text into the PRNG)
- `tests/runtime/storage.test.ts`
- `tests/runtime/url.test.ts`

**Verification Gate:**
```powershell
npm run typecheck; if ($LASTEXITCODE -eq 0) { npm test }; if ($LASTEXITCODE -eq 0) { npm run build }
```
- Launch screen renders cleanly at `1280×720` with zero scroll, zero fake stats (`Best: No runs yet`), crisp scenario selection, working `OS Concepts` drawer, and working mute toggle.

---

## Phase 4 — Full Interactive Simulation Cockpit (Hours 18–26)

**Goal:** Build the centerpiece single-viewport (`100dvh`) 3-column cockpit with rock-solid mouse, drag-and-drop, and keyboard controls.

**Files to create:**
- `src/components/cockpit/TopTelemetryBar.tsx`
- `src/components/cockpit/OomAlertBanner.tsx`
- `src/components/cockpit/ProcessRow.tsx`
- `src/components/cockpit/ReadyQueuePanel.tsx`
- `src/components/cockpit/CoreBlade.tsx`
- `src/components/cockpit/IoWaitStrip.tsx`
- `src/components/cockpit/ReplayControlBar.tsx`
- `src/components/cockpit/CpuClusterPanel.tsx`
- `src/components/cockpit/InspectorPanel.tsx`
- `src/components/cockpit/KernelLogPanel.tsx`
- `src/components/cockpit/CockpitView.tsx`
- Wire `App.tsx` global hotkeys (`1–4`, `P`, `K`, `Space`, `Enter`, `S`, `M`, `Escape`, `ArrowUp/Down`) — ignoring hotkeys safely when focused inside an input/button where conflicting.

**Visual & Functional Verification (Do NOT Skip):**
- Play `Boot Sequence` end-to-end manually!
- Verify Click Process → Click Core, Drag Process → Core, Preempt busy core, Double-click auto-dispatch, Keys `1–4` / `P` / `K` / `Space`.
- Verify `I/O` process enters `BLOCKED`, frees core, and returns to `READY`.
- Verify RSS growth tints amber at `>= 24 MB` / crimson at `>= 76 MB`, that a benign grower plateaus cleanly at `0 MB/s`, triggers `OOM_WARN` banner if a real leak is ignored, and killing it immediately drops RAM & cancels panic.
- Verify a `SIGKILL` on a healthy process applies the `-250` penalty **and** shows the crimson post-hoc tag (never an amber/crimson live hint that leaks identity).
- Verify thermal throttling triggers on prolonged `heavy` execution at `82°C`.
- Verify zero layout shift or numeric jitter (`tabular-nums`).

**Verification Gate:**
```powershell
npm run typecheck; if ($LASTEXITCODE -eq 0) { npm test }; if ($LASTEXITCODE -eq 0) { npm run build }
```

---

## Phase 5 — Post-Mortem Benchmarks, Inline SVG Charts & Live Replay (Hours 26–32)

**Goal:** Deliver the signature "WOW" moment — instant side-by-side comparison against FIFO, SJF, Round-Robin, and Priority + Aging, crisp inline SVG charts, and interactive visual replay (`1×/2×/4×`).

**Files to create:**
- `src/components/postmortem/BenchmarkTable.tsx` (with `Leak Policy`, `Eff. Latency`, `Max Wait`, `pausesUsed` tooltip, `Watch` on ALL 5 rows incl. `You`)
- `src/components/postmortem/PerClassTable.tsx` (`MICRO` / `COMPUTE` / `VIP` / `I/O` avg wait & misses)
- `src/components/postmortem/WaitCompletionChart.tsx`
- `src/components/postmortem/RamTimelineChart.tsx`
- `src/components/postmortem/InsightCards.tsx`
- `src/components/postmortem/PostMortemView.tsx` (outcome header with real-data root-cause line, `Retry Same Seed`, `Copy Shareable Seed Link`, `Next Scenario`, `All Scenarios`)
- Wire `Watch` action inside `BenchmarkTable` (including `You` via `commandLog` with `recording = false`!) and Launch screen's `Watch Algorithm` dropdown + validated `?scenario=&seed=` URL query param parsing (`parseSeedParam` clamping `[1, 999999]`) to `SimulationController`.
- Wire subtle `soundEngine` audio triggers inside `SimulationController` (gated by mute + cooldown).
- Wire `persisted best` save when a real manual run finishes (`!replayMode`).

**Verification Gate:**
- Finish a manual run → Post-Mortem renders instantly with real `You` vs `FIFO` / `SJF` / `RR` / `Priority + Aging`.
- Hover over `RamTimelineChart` → real tooltip snaps to exact recorded sample point (`timeSec`, MB per scheduler).
- Click `Watch` on `FIFO` → watch FIFO visually hit the convoy trap live on the 4 CPU cores at `1× / 2× / 4×`, then click `Jump to Results`.
- Click `Retry Same Seed` → exact same PID sequence spawns again.
- Reload browser → real best run persists cleanly on the Launch card.
- Run:
```powershell
npm run typecheck; if ($LASTEXITCODE -eq 0) { npm test }; if ($LASTEXITCODE -eq 0) { npm run build }
```

---

## Phase 6 — QA Hardening, UI Smoke Tests & Demo Readiness (Hours 32–36)

**Goal:** Final polish, automated UI smoke tests, accessibility/overflow checks, zero console errors, production build, and deployment prep.

**Files to create / polish:**
- `tests/ui/smoke.test.tsx` (Launch renders cleanly, starts simulation, keyboard shortcut works, zero fake scores)
- Required browser verification check (via Chrome DevTools MCP or zero-install `npx playwright` — see `docs/12_TESTING_AND_QA_PLAN.md` §1G): verify zero horizontal/vertical overflow at `1280×720`, `0` console errors (incl. favicon), `0` page errors, and DOM node count `< 350`.
- Double-check responsive stacking below `1024px` and zero overflow at `1280×720`, `1440×900`, `1920×1080`.
- Audit every component against `docs/13_SECURITY_AND_QUALITY_STANDARDS.md` (zero `any`, zero unused imports, zero fake data).
- Run final production check:
```powershell
npm run typecheck; if ($LASTEXITCODE -eq 0) { npm run lint }; if ($LASTEXITCODE -eq 0) { npm test }; if ($LASTEXITCODE -eq 0) { npm run build }
```
- Test `npm run preview` on a fresh browser tab.
- Deploy `dist/` to Vercel / Netlify / GitHub Pages (optional, instructions in `docs/13_SECURITY_AND_QUALITY_STANDARDS.md`).
- Rehearse the 60-second presentation using `templates/demo-cheat-sheet.md`!
