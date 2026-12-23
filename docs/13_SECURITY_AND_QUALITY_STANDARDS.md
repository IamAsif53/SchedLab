# 13 — Security, Quality Standards & Deployment Guide

## 1. Zero-Fake-Data Audit Rules

Before shipping, search the codebase and confirm:
- **No** hardcoded telemetry arrays (`const chartData = [42, 55, 71...]`).
- **No** fake `Math.random()` CPU percentages, flickering temps, or dummy log strings.
- **No** pre-seeded mock leaderboard records in `storage.ts`.
- **No** placeholder `"Lorem ipsum"` or `"TODO"` strings visible in UI.
- All scenario cards show real static parameters straight from `SCENARIOS` (`src/engine/scenarios.ts`).

---

## 2. Static Safety & Security Checklist

Although this is a 100% client-side static simulator with no backend or auth:
- **Zero `dangerouslySetInnerHTML`:** Render all logs, names, tooltips, and SVG elements declaratively via React JSX.
- **Zero `eval` / `new Function`:** All algorithms are static pure TypeScript modules.
- **Safe `localStorage` parsing:** Validate shape and `version === 2` defensively; never trust parsed JSON blindly. Older (`version: 1`) payloads are discarded, not migrated.
- **Untrusted URL input:** `?scenario=` and `?seed=` are user-controlled. `parseScenarioParam` must whitelist against `ScenarioId`, and `parseSeedParam` must require a base-10 integer string and clamp it to `[1, 999999]` before any PRNG call. Raw query text must never reach `createMulberry32`.
- **Clipboard use:** The `Copy Shareable Seed Link` action may call `navigator.clipboard.writeText` only on an explicit user click, must wrap it in `try/catch`, and must build the URL from the validated `scenarioId`/`seed` — never from `window.location.href`.
- **Strict TypeScript compiler flags:**
  - `strict: true`
  - `noUncheckedIndexedAccess: true`
  - `noUnusedLocals: true`
  - `noUnusedParameters: true`
  - `noImplicitReturns: true`
- **No secrets / `.env` files required:** App requires zero API keys or environment variables.
- **Offline resilience:** Fonts bundled via `@fontsource-variable/*`, icons via `lucide-react`, audio via Web Audio API, charts via inline SVG — works with Wi-Fi completely turned off!

---

## 3. Accessibility Baseline

- **Keyboard completeness:** Every primary gameplay action (assign, preempt, kill, pause, mute, open drawer) is reachable via keyboard.
- **Visible focus rings:** Crisp `2px` `--signal-compute` outline on `:focus-visible` (never remove outlines without replacement).
- **Semantic ARIA labels:** Every icon-only button (`Pause`, `Mute`, `OS Concepts`, `Exit`, `Preempt`, `Kill`) has an explicit `aria-label` and `title` tooltip with its shortcut key.
- **Live announcements:** `OomAlertBanner` uses `role="alert"`.
- **Color is never the sole indicator:** Every process type has both color AND explicit text badge (`MICRO`, `COMPUTE`, `VIP`, `I/O`, `DAEMON`); RSS growth displays factual `Δ +X MB/s` / `+X MB` numbers; core states have text pills (`IDLE`, `RUN`, `CTX SW`, `THROT`).
- **Reduced motion:** All transitions/animations respect `prefers-reduced-motion: reduce`.

---

## 4. Clean Code & Maintainability Standards

- Keep `src/engine/` completely free of UI imports (quick PowerShell audit):
  ```powershell
  Select-String -Path "src\engine\**\*.ts","src\engine\*.ts" -Pattern "from 'react'|window\.|document\.|Math\.random|Date\.now"
  ```
  This command **must return zero matches**.
- Zero `any` annotations outside justified test mocks (prefer `unknown` + narrowing).
- Prefer explicit named constants from `src/engine/constants.ts` over inline magic numbers.
- Keep components single-purpose and readable (`< 220` lines).

---

## 5. Deployment Guide (Static `dist/` — Zero Backend)

First build cleanly locally:
```powershell
npm run typecheck; if ($LASTEXITCODE -eq 0) { npm test }; if ($LASTEXITCODE -eq 0) { npm run build }
```

### Option A — Vercel (Recommended, Fastest Preview URL)
1. Push repository to GitHub (or use Vercel CLI).
2. Import repo in Vercel → framework auto-detected as **Vite**:
   - Build command: `npm run build`
   - Output directory: `dist`
   - Environment variables: *none*
3. Deploy — live HTTPS URL ready in ~30 seconds.

### Option B — Netlify Drop (Zero CLI, 15 Seconds)
1. Drag the built `f:\PlanningGame\dist` folder onto Netlify Drop.
2. Instant live URL ready for your demo!

### Option C — Local Offline Demo Backup (Always Test This!)
```powershell
npm run preview -- --port 4173
# Open http://localhost:4173 in Chrome/Edge
```
Always keep Option C ready in case conference/office Wi-Fi drops during your presentation.
