# Copy-Paste Build Prompts for Pukus / Desktop Coding Models

> **How to use:** Open `f:\PlanningGame` in your desktop coding tool. Run **one prompt at a time**, wait until all verification commands pass cleanly, inspect the output, and only then paste the next phase prompt.

---

## Prompt 0 — Phase 0 (Scaffold, Configs & Design Tokens)

```text
You are building "Kernel Panic" inside f:\PlanningGame strictly from the planning files in this folder.

First, read:
- AGENTS.md
- templates/config-reference.md
- docs/06_DATA_MODELS_AND_CONTRACTS.md
- docs/07_TECH_STACK_AND_SETUP.md
- docs/08_UI_UX_DESIGN_SYSTEM.md (sections 1-3)
- docs/09_PROJECT_FOLDER_STRUCTURE.md
- docs/11_PHASED_BUILD_PLAN.md (Phase 0)

Execute Phase 0 ONLY:
1. Keep docs/, prompts/, and templates/ untouched.
2. Create package.json, index.html (with inline SVG favicon), tsconfig.json (with vitest/globals types), vite.config.ts (with base: './'), vitest.config.ts, eslint.config.js (explicit react-hooks rules), .prettierrc, .gitignore, and .github/workflows/ci.yml from templates/config-reference.md.
3. Install dependencies using Windows PowerShell 5.1 syntax (do NOT use &&).
4. Create src/styles/tokens.css, src/styles/animations.css, src/main.tsx, a minimal obsidian src/App.tsx verifying fonts/tokens, src/engine/types.ts, and src/engine/constants.ts.
5. Verify with: npm run typecheck; if ($LASTEXITCODE -eq 0) { npm run build }; if ($LASTEXITCODE -eq 0) { npm run lint }
6. Stop after Phase 0 and summarize created files and command results.
```

---

## Prompt 1 — Phase 1 (Pure Headless OS Simulation Engine)

```text
Continue building "Kernel Panic" — execute Phase 1 ONLY.

First, read:
- AGENTS.md
- docs/03_GAME_DESIGN_AND_MECHANICS.md
- docs/05_SYSTEM_ARCHITECTURE.md (section 4 exact tick order)
- docs/06_DATA_MODELS_AND_CONTRACTS.md
- docs/11_PHASED_BUILD_PLAN.md (Phase 1)
- docs/12_TESTING_AND_QA_PLAN.md (sections A and B)
- docs/14_SCENARIO_DATASETS.md

Build:
1. src/engine/prng.ts (Mulberry32 + intRange, floatRange, pick)
2. src/engine/scenarios.ts (exact verified warmup=39+1, rush=75+2, incident=89+3 wave compilers + benign warm-cache growers)
3. src/engine/simulation.ts (createInitialState, applyCommand that appends to commandLog ONLY when state.recording === true, stepTick with actualDeltaMbPerSec & benign cap, getSortedReadyQueue, findBestIdleCore)
4. src/engine/metrics.ts (computeRunSummary with effectiveAvgLatencySec, maxWaitSec, perClassMetrics, pausesUsed, leakPolicy)
5. src/engine/index.ts (barrel exports)
6. tests/engine/prng.test.ts and tests/engine/simulation.test.ts covering every invariant listed in docs/12 (including: TIMED_OUT and unfinished-at-end tasks use deadlineOffsetSec for effective latency; no live process exposes kind/isBenignGrower to the UI).

Hard rules:
- Zero React, DOM, window, document, Math.random, or Date.now imports inside src/engine/.
- maxMemoryGrowthMb uses null for unbounded leaks, NEVER Infinity (RunSummary must stay JSON-safe).
- Do not leave TODOs or fake data.
- Run verification:
  Select-String -Path "src\engine\*.ts" -Pattern "from 'react'|window\.|document\.|Math\.random|Date\.now"
  npm run typecheck; if ($LASTEXITCODE -eq 0) { npm test }
- Stop after Phase 1 passes completely.
```

---

## Prompt 2 — Phase 2 (OS Scheduling Algorithms & Benchmark Suite)

```text
Continue building "Kernel Panic" — execute Phase 2 ONLY.

First, read:
- docs/04_OS_SCHEDULING_ALGORITHMS.md
- docs/06_DATA_MODELS_AND_CONTRACTS.md
- docs/11_PHASED_BUILD_PLAN.md (Phase 2)
- docs/12_TESTING_AND_QA_PLAN.md (sections C and D)

Build:
1. src/engine/schedulers/watchdog.ts (shared fair earlyoom-style checkOomWatchdog)
2. src/engine/schedulers/fifo.ts
3. src/engine/schedulers/sjf.ts (must use estimatedBurstWork for disguised leaks)
4. src/engine/schedulers/roundRobin.ts (quantum = 40 ticks / 2.0s)
5. src/engine/schedulers/priorityAging.ts (effective priority + aging + urgency + hysteresis)
6. src/engine/schedulers/index.ts (policy registry)
7. src/engine/benchmark.ts (runHeadlessAlgorithm, runBenchmarkSuite, computeHighlights)
8. Update src/engine/index.ts exports.
9. tests/engine/schedulers.test.ts, tests/engine/balance.test.ts, tests/engine/fuzz.test.ts (20 seeds x 3 scenarios x 4 algorithms), and tests/engine/benchmark.test.ts.

Verify:
- Strict determinism across repeated runs.
- balance.test.ts passes offered CPU utilization bands (from SCENARIOS.targetUtilBandPct) AND leak-free RAM residency (survived + peakMemoryMb < 900 with { includeLeaks: false }).
- fuzz.test.ts passes all 240 randomized runs with zero NaNs, zero Infinity in RunSummary, and exact memory conservation.
- Round-Robin produces strictly more context switches than FIFO on rush (seed 2048).
- Priority + Aging outperforms FIFO on urgent SLA misses on rush (seed 2048).
- Priority + Aging ranks at or above FIFO by the OS-metric ordering (survived -> completionRatePct -> effectiveAvgLatencySec -> missedDeadlines), NOT by score alone.
- Full 4-algorithm suite runs under 50 ms CI hard bound (target < 15 ms).
- Run: npm run typecheck; if ($LASTEXITCODE -eq 0) { npm test }
- If you tune spawn spacing, deadlines, or base RAM in scenarios.ts, you MUST re-run schedulers.test.ts, balance.test.ts AND fuzz.test.ts before continuing.
- Stop and print the actual benchmark table numbers (incl. per-class breakdown & eff. latency) for warmup (1042), rush (2048), and incident (4096) so we can verify balance!
```

---

## Prompt 3 — Phase 3 (Runtime Adapter, Storage, Audio & Launch View)

```text
Continue building "Kernel Panic" — execute Phase 3 ONLY.

First, read:
- docs/05_SYSTEM_ARCHITECTURE.md (sections 2, 3, 5)
- docs/08_UI_UX_DESIGN_SYSTEM.md (sections 1-4 and 7)
- docs/09_PROJECT_FOLDER_STRUCTURE.md
- docs/10_SOUND_AND_JUICE_SPEC.md
- docs/11_PHASED_BUILD_PLAN.md (Phase 3)

Build:
1. src/runtime/formatters.ts
2. src/runtime/storage.ts (versioned safe localStorage — schema version 2, bests keyed by "${scenarioId}:${seed}", empty defaults, zero fake scores)
3. src/runtime/url.ts (parseSeedParam clamping [1, 999999] and rejecting non-integers; parseScenarioParam whitelisting ScenarioId)
4. src/runtime/simulationController.ts (requestAnimationFrame fixed-timestep accumulator, screen state, play/replay/pause/speed/selection/sort/commands/events; transcript replay sets state.recording = false)
5. src/runtime/useSimulation.ts (useSyncExternalStore)
6. src/audio/soundEngine.ts (procedural Web Audio cues, cooldown, mute, safe no-op fallback)
7. src/components/common/ErrorBoundary.tsx, Keycap.tsx, StatusBadge.tsx
8. src/components/launch/ScenarioCard.tsx and LaunchView.tsx (calm obsidian layout, 3 real scenario cards with NEUTRAL copy that never reveals leak counts, Start Simulation, Watch Algorithm dropdown, seed note)
9. src/components/drawer/ConceptsDrawer.tsx (clean inline SVG process state diagram + algorithm explanations + keyboard shortcuts)
10. Update src/App.tsx and src/main.tsx (wrap with ErrorBoundary).
11. tests/runtime/storage.test.ts and tests/runtime/url.test.ts.

Hard UI rule: Zero fake data, zero neon gradients, zero emojis, tabular-nums on all numeric readouts, clean Linear x Vercel observability aesthetic.
Run: npm run typecheck; if ($LASTEXITCODE -eq 0) { npm test }; if ($LASTEXITCODE -eq 0) { npm run build }
```

---

## Prompt 4 — Phase 4 (Full Interactive Simulation Cockpit)

```text
Continue building "Kernel Panic" — execute Phase 4 ONLY.

First, read:
- docs/03_GAME_DESIGN_AND_MECHANICS.md (controls & fairness rules)
- docs/08_UI_UX_DESIGN_SYSTEM.md (sections 5, 8, 9, 10)
- docs/09_PROJECT_FOLDER_STRUCTURE.md
- docs/11_PHASED_BUILD_PLAN.md (Phase 4)

Build all Cockpit components cleanly (keep each file under ~220 lines):
1. src/components/cockpit/TopTelemetryBar.tsx
2. src/components/cockpit/OomAlertBanner.tsx (visible strictly when oomPressureTicks > 0)
3. src/components/cockpit/ProcessRow.tsx (max 3 compact lines, draggable + selectable + live deadline bar)
4. src/components/cockpit/ReadyQueuePanel.tsx (sort segmented control: Urgency, Arrival, Burst, RAM + honest empty state)
5. src/components/cockpit/CoreBlade.tsx (IDLE / CONTEXT_SWITCH / RUNNING / THROTTLED + drag/click preempt target hints + Preempt & SIGKILL buttons)
6. src/components/cockpit/IoWaitStrip.tsx (honest empty state + compact violet blocked chips)
7. src/components/cockpit/ReplayControlBar.tsx (shown only during replay mode)
8. src/components/cockpit/InspectorPanel.tsx (real PCB fields + live cluster summary empty state)
9. src/components/cockpit/KernelLogPanel.tsx (real ring buffer newest-first)
10. src/components/cockpit/CockpitView.tsx (locked 100dvh 3-column grid on >= 1024px, stacks cleanly below)
11. Wire global keyboard shortcuts in src/App.tsx (1-4, P, K/Delete, Enter, Space, S, M, Escape, ArrowUp/ArrowDown).

Also include the quiet 1-line inline contextual hint ONLY in Boot Sequence (warmup) scenario (never blocking popups).
Run: npm run typecheck; if ($LASTEXITCODE -eq 0) { npm test }; if ($LASTEXITCODE -eq 0) { npm run build }
```

---

## Prompt 5 — Phase 5 (Post-Mortem Benchmarks, SVG Charts & Live Replay)

```text
Continue building "Kernel Panic" — execute Phase 5 ONLY.

First, read:
- docs/04_OS_SCHEDULING_ALGORITHMS.md (section 6)
- docs/08_UI_UX_DESIGN_SYSTEM.md (section 6)
- docs/10_SOUND_AND_JUICE_SPEC.md
- docs/11_PHASED_BUILD_PLAN.md (Phase 5)

Build:
1. src/components/postmortem/BenchmarkTable.tsx (5 rows: You, FIFO, SJF, Round-Robin, Priority + Aging with Leak Policy, Eff. Latency, Max Wait, pausesUsed tooltip, Watch buttons on ALL 5 rows incl. You + honest watchdog footnote)
2. src/components/postmortem/PerClassTable.tsx (MICRO/COMPUTE/VIP/I/O avg wait & misses exposing FIFO convoy & SJF starvation)
3. src/components/postmortem/WaitCompletionChart.tsx (clean inline SVG comparison bars: eff. latency & completion rate)
4. src/components/postmortem/RamTimelineChart.tsx (clean inline SVG multi-series real RAM MB over time with 128 MB Kernel & 1024 MB OOM reference lines + interactive hover tooltip showing exact sample values)
5. src/components/postmortem/InsightCards.tsx (3 concise factual callouts ranked strictly by OS metrics)
6. src/components/postmortem/PostMortemView.tsx (outcome header, Retry Same Seed, Next Scenario, All Scenarios, Copy Shareable Seed Link)
7. Wire audio cues inside SimulationController (only real event transitions, respecting mute & 4x replay throttling), URL ?scenario=&seed= parsing via src/runtime/url.ts, and real best-run persistence keyed by scenarioId+seed (only for manual runs).
8. Wire full visual replay (Watch button on ALL 5 rows incl. You transcript with recording = false + Launch dropdown) supporting 1x / 2x / 4x speed and Jump to Results.

Run: npm run typecheck; if ($LASTEXITCODE -eq 0) { npm test }; if ($LASTEXITCODE -eq 0) { npm run build }
```

---

## Prompt 6 — Phase 6 (QA Hardening, Smoke Tests & Final Audit)

```text
Continue building "Kernel Panic" — execute Phase 6 (Final Polish & QA).

First, read:
- docs/11_PHASED_BUILD_PLAN.md (Phase 6)
- docs/12_TESTING_AND_QA_PLAN.md
- docs/13_SECURITY_AND_QUALITY_STANDARDS.md

Do:
1. Write tests/ui/smoke.test.tsx (jsdom) covering Launch screen (3 cards, "No runs yet"), starting simulation (4 Core Blades + Ready Queue), Space pause/resume, OS Concepts drawer open/close, ?scenario=&seed= parsing, and Watch replay of the "You" transcript (command log length unchanged).
2. Audit src/ for:
   - zero React/DOM/Math.random/Date.now imports in src/engine/
   - zero fake/hardcoded telemetry arrays anywhere in src/
   - zero `any`, unused vars, or missing ARIA labels on icon buttons
   - tabular-nums applied on all changing numeric metrics
   - clean layout with no overflow at 1280x720
3. Run required browser verification check (Chrome DevTools MCP or zero-install npx playwright) confirming zero horizontal/vertical overflow at 1280x720, zero console/page errors (incl. favicon), and DOM node count < 350 (matching docs/12 sections 1G and 3).
4. Run the complete gate:
   Select-String -Path "src\engine\*.ts","src\engine\schedulers\*.ts" -Pattern "from 'react'|window\.|document\.|Math\.random|Date\.now"
   npm run typecheck; if ($LASTEXITCODE -eq 0) { npm run lint }; if ($LASTEXITCODE -eq 0) { npm test }; if ($LASTEXITCODE -eq 0) { npm run build }
5. Fix every error or warning, then report final build bundle sizes and test summary.
```

---

## Bonus Prompt — Targeted UI Polish Pass (Optional After Playing!)

```text
Review the live Kernel Panic UI critically against docs/08_UI_UX_DESIGN_SYSTEM.md.
Check for: cramped padding, visual clutter, low contrast muted labels, misaligned baselines, jittery numbers, unclear hover/drag states, or awkward chart tooltips at 1280x720 and 1440x900.
Apply ONLY targeted, high-impact visual polish edits without changing any simulation math or adding fake data.
Re-run: npm run typecheck; if ($LASTEXITCODE -eq 0) { npm test }; if ($LASTEXITCODE -eq 0) { npm run build }
```
