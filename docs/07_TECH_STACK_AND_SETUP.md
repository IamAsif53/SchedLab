# 07 — Tech Stack, Dependencies & Setup Guide

Everything here is verified against your local machine (`Windows`, `PowerShell 5.1`, `Node v22.22.1`, `npm 11.1.0`, `Git 2.53.0.windows.2`).

---

## 1. Selected Tech Stack & Rationale

| Layer | Technology | Why This Choice |
| :--- | :--- | :--- |
| **UI Runtime** | **React 19** | Modern concurrent rendering, built-in `useSyncExternalStore`, zero extra state library required |
| **Language** | **TypeScript 5.x (strict)** | Catches state-machine and contract bugs before runtime; enables pure typed headless engine |
| **Bundler / Dev Server** | **Vite 6** | Sub-second HMR, clean static `dist/` output, native Vitest integration |
| **Styling** | **Tailwind CSS v4** (`@tailwindcss/vite`) | Zero config bloat, native CSS `@theme` tokens, ultra-fast builds |
| **Icons** | **`lucide-react`** | Clean `1.5px` geometric outline icons matching Linear/Vercel aesthetic |
| **Typography** | **`@fontsource-variable/inter`** + **`@fontsource-variable/jetbrains-mono`** | Bundled locally inside `dist/` — crisp variable fonts with zero offline CDN failures during live demos! |
| **Data Visualization** | **Inline React `<svg>`** | Zero charting-library bundle bloat, pixel-sharp hairlines, exact semantic styling, handles `181` sample points trivially |
| **State Bridge** | **Custom `SimulationController` + `useSyncExternalStore`** | ~80 lines of rock-solid TypeScript, zero third-party store dependency, zero tearing |
| **Audio (Optional)** | **Native Web Audio API** | Procedural oscillator cues, zero `.mp3`/`.wav` assets, instant mute toggle |
| **Testing** | **Vitest** + **`@testing-library/react`** + **`jsdom`** | Fast headless engine tests (Node environment) + lightweight UI smoke checks |
| **Lint / Format** | **ESLint 9** (flat config) + **`typescript-eslint`** + **Prettier** | Consistent clean code quality across AI-generated phases |

### Deliberately Excluded Packages (Do NOT Install)
- **No Redux / Zustand / Jotai / MobX** — unnecessary for a single headless `SimulationController`.
- **No Recharts / Chart.js / D3 / ECharts** — bloated bundles and harder to make match custom obsidian styling.
- **No Framer Motion** — pure CSS transitions handle 60 FPS hover/progress/drawer motion cleanly with zero JS animation overhead.
- **No Backend / Express / SQLite / Firebase / Supabase** — 100% static browser app.
- **No Three.js / PixiJS** — DOM + SVG gives far crisper typography, accessibility, and Linear-grade precision UI than Canvas.

---

## 2. Exact Windows PowerShell 5.1 Setup Commands

Run inside `f:\PlanningGame` during **Phase 0**. (Remember: PowerShell 5.1 does **not** support `&&` — use `;` or separate lines and check `$LASTEXITCODE`.)

### Step 1 — Initialize `package.json` (or copy from `templates/config-reference.md`)
Do **not** run `npm create vite@latest .` blindly over existing `docs/` without confirming non-overwrite — instead, write `package.json` and config files directly from `templates/config-reference.md`, then install packages cleanly:

```powershell
# Core runtime dependencies (pin major versions cleanly; lucide-react uses latest verified icons)
npm install react@^19 react-dom@^19 lucide-react@latest @fontsource-variable/inter @fontsource-variable/jetbrains-mono

# Dev & build dependencies
npm install -D vite@^6 @vitejs/plugin-react@^4 typescript@^5 @types/react@^19 @types/react-dom@^19 @types/node@^22 tailwindcss@^4 @tailwindcss/vite@^4 vitest@^3 @testing-library/react@^16 @testing-library/jest-dom@^6 jsdom@^26 eslint@^9 @eslint/js@^9 typescript-eslint@^8 eslint-plugin-react-hooks@^5 eslint-plugin-react-refresh@^0.4 prettier@^3
```

### Step 2 — Verify Installations
```powershell
npm run typecheck; if ($LASTEXITCODE -eq 0) { npm test }; if ($LASTEXITCODE -eq 0) { npm run build }
```

### Step 3 — Run Development Server
```powershell
npm run dev
# Opens at http://localhost:5173 (press q + Enter in terminal to stop)
```

---

## 3. Version Compatibility Notes

- **Node `v22.22.1`** supports Vite 6, Vitest 3, ESLint 9, and Tailwind v4 natively with zero flags.
- **`vitest` & Vite types:** `tsconfig.json` includes `"types": ["vitest/globals", "node", "vite/client"]` so `describe`, `it`, `expect`, and `import.meta.env` typecheck cleanly under `tsc --noEmit`.
- **`eslint-plugin-react-hooks` compatibility:** Config uses explicit `rules` (`react-hooks/rules-of-hooks: 'error'`, `react-hooks/exhaustive-deps: 'warn'`) so it never breaks across plugin v5/v6 flat-config shape changes.
- **Subpath-safe deploys:** `vite.config.ts` sets `base: './'` so GitHub Pages subpath hosting works alongside Vercel/Netlify root deploys.
- **Zero favicon 404:** `index.html` embeds a tiny inline SVG data-URI favicon so browsers never log a `404 /favicon.ico` console error.
- **Tailwind CSS v4** uses `@import "tailwindcss";` and `@theme { ... }` inside `src/styles/tokens.css` (do **not** create legacy `tailwind.config.js` or `postcss.config.js` — `@tailwindcss/vite` handles compilation directly inside `vite.config.ts`).
- **Fontsource variable imports** (place at top of `src/main.tsx`):
  ```ts
  import '@fontsource-variable/inter';
  import '@fontsource-variable/jetbrains-mono';
  ```
  CSS font-family names:
  - `'Inter Variable', 'Inter', system-ui, -apple-system, sans-serif`
  - `'JetBrains Mono Variable', 'JetBrains Mono', ui-monospace, SFMono-Regular, monospace`
- **Fallback Safety:** If installing `@fontsource-variable/*` ever fails in an offline environment, fall back to the clean system UI and monospace stacks — the layout and spacing are already designed to stay aligned with system fonts.

---

## 4. Browser Compatibility Target

- Primary: Latest **Chromium** (Chrome / Edge / Arc / Brave) on Windows & macOS at `1280×720`, `1440×900`, `1920×1080`
- Secondary: Latest **Firefox** and **Safari**
- Responsive degradation: Clean vertical stacked layout below `1024px` (tablet / narrow split-screen window still usable, though desktop `1280×720`+ is the primary zero-scroll experience).

---

## 5. Common Windows / PowerShell Troubleshooting

| Issue | Fix |
| :--- | :--- |
| `npm` execution policy error (`running scripts is disabled`) | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` or invoke `npm.cmd` |
| `&&` syntax error in PowerShell 5.1 | Replace `&&` with `; if ($LASTEXITCODE -eq 0) { ... }` |
| Port `5173` already in use | Vite auto-switches to `5174`, or pass `npm run dev -- --port 5180` |
| TypeScript `noUncheckedIndexedAccess` errors on array index | Guard properly (`const item = arr[i]; if (!item) continue;`) instead of using `!` blindly |
| `drag` ghost looks blurry in Chrome | Set clean drag styling & always support Click-to-Assign + Keys `1`–`4` as primary fast controls |
| Audio won't play on page load | Browsers require a user gesture before resuming `AudioContext` — resume lazily on first click/keypress! |
