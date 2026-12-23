# AGENTS.md — Builder Instructions & Non-Negotiable Rules

Read this file **completely** before writing or modifying a single line of code in this repository.

You are building **Kernel Panic**, an interactive OS scheduler & systems simulator web app, solely from the specifications inside `f:\PlanningGame`.

---

## 1. Mandatory Reading Order Before Coding

1. `README.md` — High-level map and verified environment (`node v22.22.1`, `npm 11.1.0`, Windows PowerShell 5.1).
2. `docs/03_GAME_DESIGN_AND_MECHANICS.md` — Exact game rules and physics formulas.
3. `docs/04_OS_SCHEDULING_ALGORITHMS.md` — Exact scheduling algorithms and fair benchmark rules.
4. `docs/05_SYSTEM_ARCHITECTURE.md` — Layer boundaries (`src/engine/` MUST remain 100% pure TypeScript with zero React/DOM imports).
5. `docs/06_DATA_MODELS_AND_CONTRACTS.md` — Canonical types, interfaces, and constants.
6. `docs/07_TECH_STACK_AND_SETUP.md` + `templates/config-reference.md` — Exact dependencies and config files.
7. `docs/08_UI_UX_DESIGN_SYSTEM.md` — Exact palette, typography, layout, anti-clutter rules, and component specs.
8. `docs/09_PROJECT_FOLDER_STRUCTURE.md` — Exact target file tree.
9. `docs/11_PHASED_BUILD_PLAN.md` — Execute strictly Phase 0 → Phase 6 in order.
10. `docs/14_SCENARIO_DATASETS.md` — Exact balanced workload wave definitions.

---

## 2. Hard Engineering Rules (Never Violate)

### Rule A — Zero Fake Data (Absolute)
- **NEVER** hardcode fake telemetry values, mock sparkline arrays, fake rolling logs, placeholder percentages, fake CPU temperatures, or fabricated leaderboard entries.
- On the Launch screen and idle state, display real static scenario specifications (`60s`, `4 Cores`, `1024 MB`) and real `localStorage` best scores (or `No runs recorded yet` when empty).
- Every chart point, KPI counter, bar width, temperature value, RAM MB figure, and log line during play or post-mortem **must be derived mathematically from the real `EngineState`, `SamplePoint[]`, and `KernelEvent[]` emitted by `src/engine/`**.

### Rule B — Pure, Deterministic Headless Engine
- Files under `src/engine/` **MUST NOT** import `react`, `react-dom`, `window`, `document`, `localStorage`, `AudioContext`, or `Math.random()`.
- All randomness **MUST** flow through `src/engine/prng.ts` (`createMulberry32(seed)`).
- Time **MUST** advance strictly via integer `tick` increments (`FIXED_DT_SEC = 0.05`, `20 ticks/sec`). Never use wall-clock `Date.now()` or `performance.now()` inside simulation physics or scoring math.
- Identical inputs `(scenarioId, seed, algorithm)` **MUST** produce bit-for-bit identical `RunSummary` metrics across repeated runs and across Node (Vitest) vs. browser.
- **Single Source of Truth:** If any prose document conflicts with `docs/06_DATA_MODELS_AND_CONTRACTS.md` or `src/engine/constants.ts`, treat `docs/06` + `constants.ts` as canonical and flag the drift.

### Rule C — Top-Notch, Clean, Uncrowded UI
- Follow `docs/08_UI_UX_DESIGN_SYSTEM.md` strictly.
- Single cohesive obsidian dark observability theme (`#090A0D` canvas, `#101217` surface, `#151820` card, crisp `rgba(255,255,255,0.06)` subtle hairlines — canonical source: `docs/08_UI_UX_DESIGN_SYSTEM.md`).
- **NO** neon purple-pink gradients, **NO** glowing cyan sci-fi borders, **NO** noisy CRT scanlines, **NO** bouncing emoji icons, **NO** crowded dashboard bloat.
- Apply `font-variant-numeric: tabular-nums` (`tabular-nums`) to **every** changing numeric readout (clock, PID, burst, wait, RAM, temperature, score, percentages).
- Keep the active simulation view locked inside `100dvh` with no page-level vertical scrolling on `1280×720` or larger desktop viewports (internal list scroll only for overflowing queue/log lists).

### Rule D — Respect Shell & Platform
- The host OS is **Windows** with **PowerShell 5.1**.
- When giving or running shell commands, do **not** use `&&` or `||` (use `;` and check `$LASTEXITCODE`) and do **not** assume POSIX utilities (`rm -rf`, `grep`, `cat <<EOF`).
- Always use UTF-8 forward-slash imports inside TypeScript files.

### Rule E — Do Not Modify Planning Docs Unnecessarily
- Leave `docs/`, `prompts/`, and `templates/` intact as the project specification record.
- Scaffold the web application directly in `f:\PlanningGame\` (`package.json`, `tsconfig.json`, `vite.config.ts`, `index.html`, `src/`, `tests/`).

### Rule F — Verify Every Phase Before Advancing
- Do **not** skip ahead across phases. Complete a phase cleanly, then run:
  ```powershell
  npm run typecheck; if ($LASTEXITCODE -eq 0) { npm test }; if ($LASTEXITCODE -eq 0) { npm run build }
  ```
- Fix every TypeScript error, lint warning, and failing test before moving to the next phase.
- Never disable strict TypeScript (`strict: true`, `noUncheckedIndexedAccess: true`), never sprinkle `any`, and never suppress failing tests with `.skip`.

### Rule G — Zero External Asset Dependencies
- Do **not** rely on external `.png`, `.mp3`, `.wav`, or CDN-hosted images that can break offline during a live demo.
- Icons come from `lucide-react`.
- Charts and deadline rings are lightweight inline React `<svg>` components driven by real data.
- Fonts use `@fontsource-variable/inter` and `@fontsource-variable/jetbrains-mono` bundled locally (with clean system fallbacks) so typography renders identically offline.
- Optional sound effects use procedural Web Audio API oscillators (`src/audio/soundEngine.ts`).

### Rule H — Explicit Source Control Discipline
- Keep modules small, focused, and faithful to `docs/09_PROJECT_FOLDER_STRUCTURE.md`.
- Prefer clean, self-documenting TypeScript functions over clever abstractions.
- Never invent extra backend servers, databases, telemetry SDKs, analytics, or user accounts.
