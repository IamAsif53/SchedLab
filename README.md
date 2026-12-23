# Kernel Panic — Complete Project Blueprint

> **An interactive, browser-based OS scheduler simulator & benchmark observatory built as a clean, production-grade 48-hour startup internship project.**

You are the operating system scheduler for a 4-core server (`1024 MB RAM`). Assign incoming processes to CPU cores, preempt slow jobs for urgent requests, manage thermal throttling and I/O waits, and distinguish **benign warm-cache growers** from **unbounded runaway memory leaks** before an Out-of-Memory **Kernel Panic** crashes the machine. When the shift ends (or crashes), replay the **exact same deterministic workload** against four classic OS scheduling algorithms — **FIFO**, **SJF**, **Round-Robin**, and **Priority + Aging** — and compare real OS latency, starvation, and throughput metrics side by side.

---

## Purpose of This Folder

This repository folder (`f:\PlanningGame`) is a **100% self-contained engineering specification and build plan**. A developer or desktop AI coding model (such as Pukus desktop models, Claude, Gemini, Cursor, or Copilot) can build the entire production-quality application solely from the files in this folder without needing any external brainstorming or missing details.

### Core Standards Locked In This Blueprint
- **Zero fake data:** Every metric, RAM bar, temperature reading, chart point, and event log line comes from the real deterministic discrete-event simulation engine.
- **Top-notch, calm UI:** Single-viewport (`100dvh`) industrial observability aesthetic inspired by Linear, Vercel Observability, and macOS Activity Monitor. Neutral obsidian surfaces, crisp hairlines, semantic color only, tabular numerals everywhere, zero clutter.
- **Real computer science:** Implements the classic OS process lifecycle (`NEW → READY → RUNNING → BLOCKED → TERMINATED / KILLED`), context-switch overhead, thermal DVFS throttling, bounded warm-cache growth vs. unbounded RSS leaks, I/O blocking, OOM killer grace window, priority aging, per-class latency/starvation metrics, and four benchmarkable scheduling algorithms — with every intentional simplification documented in `docs/03 §3B`.
- **48-hour shippable scope:** Pure frontend SPA (React 19 + TypeScript strict + Vite 6 + Tailwind CSS v4 + Vitest). Zero backend, zero databases, zero API keys, zero external image/audio files required.

---

## Methodology & System Architecture

### End-to-End Simulation & Benchmark Methodology

```mermaid
flowchart LR
    A["1. Validate Input<br/>?scenario= & ?seed=<br/>(url.ts, 1..999999)"] --> B["2. Compile Workload<br/>Mulberry32 PRNG<br/>Deterministic Spawn Schedule"]
    B --> C["3. Execute Live Shift<br/>Fixed 20 Hz Ticks (50 ms)<br/>Record commandLog"]
    C --> D["4. Headless Replay Suite<br/>FIFO · SJF · RR · Priority+Aging<br/>Same Seed & OOM Watchdog (< 25 ms)"]
    D --> E["5. Fair Benchmark Observatory<br/>Unbiased Latency · Max Wait<br/>Per-Class Table · Live Replay (1x/2x/4x)"]
```

1. **Validate & seed:** Query parameters (`?scenario=`, `?seed=`) are strictly validated and clamped before entering the `Mulberry32` PRNG — guaranteeing bit-for-bit reproducible runs.
2. **Generate deterministic schedule:** Compiles `ProcessSpawnSpec[]` with realistic bursts, deadlines, I/O blocks, benign warm-cache growers (capped `36–60 MB`), and unbounded RSS leaks (`DAEMON`).
3. **Step fixed-timestep physics:** `stepTick()` advances integer `50 ms` ticks through a strict 10-phase order (spawn → I/O resume → deadlines → CPU/context-switch/thermals → RAM/growth → OOM grace → SLA check → wait/samples → completion) while logging user commands into `commandLog` when `recording === true`.
4. **Benchmark fairly:** On shift end or crash, the exact same workload runs headlessly through **FIFO**, **SJF**, **Round-Robin (`q = 2.0s`)**, and **Priority + Aging** under an identical disclosed `earlyoom`-style watchdog (`≥ 120 MB` growth & `≥ 72%` RAM).
5. **Analyze & replay visually:** Computes survivorship-bias-free metrics (`effectiveAvgLatencySec`, `p95LatencySec`, `maxWaitSec`, `perClassMetrics`) ranked by OS metrics first — and lets users visually replay **any** of the 5 runs (including `You`) at `1× / 2× / 4×`.

### 3-Layer System Architecture

```mermaid
flowchart TD
    subgraph UI["Layer 3: React Presentation Shell (src/components/)"]
        LV["LaunchView<br/>(3 Scenario Cards)"]
        CV["CockpitView · 100dvh<br/>(TopBar · Queue · 4 Cores · I/O · Inspector · Log)"]
        PM["PostMortemView<br/>(Table · Per-Class · SVG Charts)"]
        DR["ConceptsDrawer<br/>(State Diagram & Shortcuts)"]
    end

    subgraph RT["Layer 2: Browser Runtime Adapter (src/runtime/ & src/audio/)"]
        SC["SimulationController<br/>(rAF Accumulator · UiSnapshot · Replay)"]
        HK["useSimulation()<br/>(useSyncExternalStore)"]
        URL["url.ts<br/>(parseScenarioParam / parseSeedParam)"]
        ST["storage.ts<br/>(localStorage v2 · keyed by scenario:seed)"]
        AU["soundEngine.ts<br/>(Procedural Web Audio · Optional)"]
    end

    subgraph ENG["Layer 1: Pure Headless Engine (src/engine/) — Zero React/DOM Imports"]
        PRNG["prng.ts<br/>(Mulberry32)"]
        SCH["scenarios.ts<br/>(warmup · rush · incident)"]
        SIM["simulation.ts<br/>(stepTick · applyCommand)"]
        ALG["schedulers/<br/>(FIFO · SJF · RR · Priority+Aging · Watchdog)"]
        MET["metrics.ts<br/>(Unbiased RunSummary & Per-Class Stats)"]
        BM["benchmark.ts<br/>(Batch Headless Comparator)"]
    end

    LV -->|"start / watch"| SC
    CV -->|"DISPATCH · PREEMPT · SIGKILL"| SC
    PM -->|"retry / watch transcript / copy link"| SC
    UI --> URL
    UI --> ST
    SC -->|"shallow immutable UiSnapshot"| HK
    HK --> UI
    SC --> SIM
    SC --> ALG
    SC --> AU
    SIM --> PRNG
    SCH --> PRNG
    BM --> SIM
    BM --> ALG
    BM --> MET
```

> **Architectural Guarantee:** `src/engine/` has **zero** imports of React, DOM, `window`, `document`, `Math.random()`, or `Date.now()`. Identical inputs `(scenarioId, seed, algorithm)` always produce deeply equal results in both Node (Vitest) and the browser. Full details live in [docs/05_SYSTEM_ARCHITECTURE.md](./docs/05_SYSTEM_ARCHITECTURE.md).

---

## Verified Local Environment

| Tool | Version Detected | Status |
| :--- | :--- | :--- |
| Operating System | Windows (PowerShell 5.1) | Ready |
| Node.js | `v22.22.1` | Ready |
| npm | `11.1.0` | Ready |
| Git | `2.53.0.windows.2` | Ready |

---

## Complete Documentation Map (Read in Order)

### Root Entry Files
| File | Purpose |
| :--- | :--- |
| [README.md](./README.md) | This master overview, navigation map, and quick-start guide |
| [AGENTS.md](./AGENTS.md) | Non-negotiable engineering rules and build workflow for AI coding models |

### Core Specifications (`docs/`)
| # | File | What It Defines |
| :--- | :--- | :--- |
| 01 | [docs/01_PRODUCT_VISION.md](./docs/01_PRODUCT_VISION.md) | Problem hook, product pillars, user journeys, non-goals, 60-second demo hook |
| 02 | [docs/02_INTERNSHIP_PROPOSAL.md](./docs/02_INTERNSHIP_PROPOSAL.md) | Ready-to-submit internship proposal and 2-day executive plan for your mentor/CTO |
| 03 | [docs/03_GAME_DESIGN_AND_MECHANICS.md](./docs/03_GAME_DESIGN_AND_MECHANICS.md) | Exact rules, 5 process classes, CPU/RAM/thermal/context-switch physics, controls, win/loss |
| 04 | [docs/04_OS_SCHEDULING_ALGORITHMS.md](./docs/04_OS_SCHEDULING_ALGORITHMS.md) | Exact logic for FIFO, SJF, Round-Robin, Priority + Aging, fair OOM watchdog, metrics math |
| 05 | [docs/05_SYSTEM_ARCHITECTURE.md](./docs/05_SYSTEM_ARCHITECTURE.md) | Headless engine vs. React UI separation, fixed-timestep loop, Mermaid diagrams, state machines |
| 06 | [docs/06_DATA_MODELS_AND_CONTRACTS.md](./docs/06_DATA_MODELS_AND_CONTRACTS.md) | Every TypeScript interface, enum, type, constant, event union, and `localStorage` schema |
| 07 | [docs/07_TECH_STACK_AND_SETUP.md](./docs/07_TECH_STACK_AND_SETUP.md) | Exact stack, npm install commands, PowerShell commands, fonts, troubleshooting |
| 08 | [docs/08_UI_UX_DESIGN_SYSTEM.md](./docs/08_UI_UX_DESIGN_SYSTEM.md) | Design tokens, colors, typography, layout grids, wireframes, component specs, motion, a11y |
| 09 | [docs/09_PROJECT_FOLDER_STRUCTURE.md](./docs/09_PROJECT_FOLDER_STRUCTURE.md) | Exact source tree to scaffold (`src/`, `tests/`, configs) with responsibility per file |
| 10 | [docs/10_SOUND_AND_JUICE_SPEC.md](./docs/10_SOUND_AND_JUICE_SPEC.md) | Optional zero-asset Web Audio API synthesizer & restrained tactile visual feedback |
| 11 | [docs/11_PHASED_BUILD_PLAN.md](./docs/11_PHASED_BUILD_PLAN.md) | 7 serial implementation phases (Phase 0 → Phase 6) mapped to 48 hours with exit gates |
| 12 | [docs/12_TESTING_AND_QA_PLAN.md](./docs/12_TESTING_AND_QA_PLAN.md) | Engine invariants, Vitest test matrix, performance budgets, manual QA checklist |
| 13 | [docs/13_SECURITY_AND_QUALITY_STANDARDS.md](./docs/13_SECURITY_AND_QUALITY_STANDARDS.md) | Zero-fake-data policy, determinism rules, code standards, deployment guide |
| 14 | [docs/14_SCENARIO_DATASETS.md](./docs/14_SCENARIO_DATASETS.md) | Balanced deterministic scenario blueprints (`warmup`, `rush`, `incident`), utilization bands, and seed spec |

### Builder Prompts & References
| File | Purpose |
| :--- | :--- |
| [prompts/BUILD_PROMPTS_BY_PHASE.md](./prompts/BUILD_PROMPTS_BY_PHASE.md) | Ready-to-paste prompts for building Phase 0 → Phase 6 with Pukus / desktop coding models |
| [templates/config-reference.md](./templates/config-reference.md) | Drop-in config file contents (`package.json` scripts, `tsconfig`, `vite`, `vitest`, `eslint`, `index.html`, `.github/workflows/ci.yml`) |
| [templates/demo-cheat-sheet.md](./templates/demo-cheat-sheet.md) | 60-second live demo script, CTO Q&A technical defense answers, fallback checklist |

---

## How to Build This Project Using This Folder

1. **Submit your proposal first:** Copy or export [docs/02_INTERNSHIP_PROPOSAL.md](./docs/02_INTERNSHIP_PROPOSAL.md) to send to your mentor/lead.
2. **Point your coding model to `f:\PlanningGame`:** Instruct it to read `AGENTS.md` first, then execute `docs/11_PHASED_BUILD_PLAN.md` one phase at a time.
3. **Use the ready-made prompts:** Open [prompts/BUILD_PROMPTS_BY_PHASE.md](./prompts/BUILD_PROMPTS_BY_PHASE.md) and paste **Phase 0**, verify tests/build pass, then continue serially through **Phase 6**.
4. **Never skip verification:** Every phase in `docs/11_PHASED_BUILD_PLAN.md` ends with exact PowerShell verification commands (`npm run typecheck`, `npm test`, `npm run build`).

---

## Target Runtime Commands (After Phase 0 Is Built)

```powershell
# Install dependencies
npm install

# Start local dev server
npm run dev

# Type-check strictly
npm run typecheck

# Run unit & determinism test suite
npm test

# Lint code
npm run lint

# Build production bundle (dist/)
npm run build

# Preview production build locally
npm run preview
```

---

## Final Deliverable Checklist
- [ ] All 3 scenarios (`Boot Sequence`, `Flash Sale Spike`, `Production Outage`) playable start-to-finish
- [ ] Real 4-core CPU simulation with context switching, thermal throttling, I/O blocking, and memory leaks
- [ ] Smooth click-to-assign, drag-and-drop, keyboard (`1`-`4`, `K`, `Space`), preempt, and `SIGKILL` controls
- [ ] Benign warm-cache growers vs. unbounded leaks: ambiguous triage with **post-hoc-only** kill feedback (no live identity oracle)
- [ ] Instant deterministic replay comparator (`YOU` vs `FIFO`, `SJF`, `Round-Robin`, `Priority + Aging`) with per-class breakdown, `maxWaitSec`, penalized `effectiveAvgLatencySec`, and fair OS-metric ranking
- [ ] Live visual algorithm replay (`1×` / `2×` / `4×`) **including replaying your own recorded command transcript**
- [ ] Validated shareable seed URL support (`?scenario=rush&seed=2048`) with `Copy Shareable Seed Link` in Post-Mortem
- [ ] Zero fake telemetry, zero console errors (including favicon), zero horizontal overflow on `1280×720`+, DOM node count under the `docs/12` budget
- [ ] Strict TypeScript passes, Vitest unit + fuzz + balance + runtime tests pass, CI workflow green, production build passes
- [ ] Deployed static URL (Vercel / Netlify / GitHub Pages) or tested local `dist/` preview ready for demo
