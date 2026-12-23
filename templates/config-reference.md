# Drop-In Configuration File References

Copy these exact files during **Phase 0** so there is zero syntax ambiguity for Vite 6, React 19, TypeScript 5, Tailwind CSS v4, Vitest, and ESLint 9.

---

## 1. `package.json`

> Leave exact resolved versions to `npm install` (run the install commands from `docs/07_TECH_STACK_AND_SETUP.md` right after writing this file).

```json
{
  "name": "kernel-panic",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc --noEmit && vite build",
    "preview": "vite preview",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest",
    "lint": "eslint .",
    "format": "prettier --write \"src/**/*.{ts,tsx,css}\" \"tests/**/*.{ts,tsx}\""
  }
}
```
*(Note: `npm run build` runs inside npm's cross-platform shell; PowerShell 5.1 only restricts `&&` when typed directly at the PowerShell prompt.)*

---

## 2. `index.html`

```html
<!doctype html>
<html lang="en" class="dark">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="Interactive 4-core OS scheduler simulator and benchmark observatory — compare your decisions against FIFO, SJF, Round-Robin, and Priority + Aging." />
    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect width='32' height='32' rx='8' fill='%23090A0D'/%3E%3Crect x='7' y='7' width='8' height='8' rx='2' fill='%233B82F6'/%3E%3Crect x='17' y='7' width='8' height='8' rx='2' fill='%2310B981'/%3E%3Crect x='7' y='17' width='8' height='8' rx='2' fill='%23F59E0B'/%3E%3Crect x='17' y='17' width='8' height='8' rx='2' fill='%23202533'/%3E%3C/svg%3E" />
    <title>Kernel Panic — OS Scheduler Simulator</title>
  </head>
  <body class="bg-[#090A0D] text-[#F3F4F6] antialiased selection:bg-[#3B82F6]/30 selection:text-white">
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

---

## 3. `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "useDefineForClassFields": true,
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "types": ["vitest/globals", "node", "vite/client"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "isolatedModules": true,
    "moduleDetection": "force",
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "verbatimModuleSyntax": true
  },
  "include": ["src", "tests"]
}
```

---

## 4. `vite.config.ts`

```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  base: './',
  plugins: [react(), tailwindcss()],
  server: {
    port: 5173,
    strictPort: false,
  },
  build: {
    target: 'es2022',
    sourcemap: false,
  },
});
```

---

## 5. `vitest.config.ts`

```ts
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'node',
    include: ['tests/**/*.test.{ts,tsx}'],
    setupFiles: [],
  },
});
```
*For `tests/ui/smoke.test.tsx`, add the docblock `// @vitest-environment jsdom` at line 1 so pure engine tests stay ultra-fast in Node!*

---

## 6. `eslint.config.js`

```js
import js from '@eslint/js';
import tseslint from 'typescript-eslint';
import reactHooks from 'eslint-plugin-react-hooks';
import reactRefresh from 'eslint-plugin-react-refresh';

export default tseslint.config(
  { ignores: ['dist', 'node_modules', 'coverage'] },
  {
    extends: [js.configs.recommended, ...tseslint.configs.recommended],
    files: ['**/*.{ts,tsx}'],
    plugins: {
      'react-hooks': reactHooks,
      'react-refresh': reactRefresh,
    },
    rules: {
      // Explicit rules avoid flat-config shape mismatch between eslint-plugin-react-hooks v5 and v6
      'react-hooks/rules-of-hooks': 'error',
      'react-hooks/exhaustive-deps': 'warn',
      'react-refresh/only-export-components': ['warn', { allowConstantExport: true }],
      '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
    },
  },
);
```

---

## 7. `.prettierrc`

```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 100
}
```

---

## 8. `.gitignore`

```gitignore
node_modules
dist
coverage
.env
.env.*
*.log
.DS_Store
Thumbs.db
```

---

## 9. `src/styles/tokens.css` (Starter Reference)

```css
@import "tailwindcss";

@theme {
  --font-sans: 'Inter Variable', 'Inter', system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
  --font-mono: 'JetBrains Mono Variable', 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, monospace;

  --color-canvas: #090a0d;
  --color-surface: #101217;
  --color-card: #151820;
  --color-card-hover: #1b1f2a;
  --color-elevated: #202533;

  --color-compute: #3b82f6;
  --color-healthy: #10b981;
  --color-urgent: #f59e0b;
  --color-critical: #ef4444;
  --color-io: #8b5cf6;
}

:root {
  color-scheme: dark;
  --bg-canvas: #090a0d;
  --bg-surface: #101217;
  --bg-card: #151820;
  --bg-card-hover: #1b1f2a;
  --bg-elevated: #202533;
  --border-subtle: rgba(255, 255, 255, 0.06);
  --border-default: rgba(255, 255, 255, 0.11);
  --border-strong: rgba(255, 255, 255, 0.22);
  --text-primary: #f3f4f6;
  --text-secondary: #9ca3af;
  --text-muted: #64748b;
}

html,
body,
#root {
  height: 100%;
  background-color: var(--bg-canvas);
  color: var(--text-primary);
  font-family: var(--font-sans);
}

.tabular-nums {
  font-variant-numeric: tabular-nums;
}

/* Restrained custom scrollbars for internal Queue & Log lists */
::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}
::-webkit-scrollbar-track {
  background: transparent;
}
::-webkit-scrollbar-thumb {
  background: rgba(255, 255, 255, 0.12);
  border-radius: 9999px;
}
::-webkit-scrollbar-thumb:hover {
  background: rgba(255, 255, 255, 0.22);
}
```

---

## 10. `.github/workflows/ci.yml` (Automated CI Gate)

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run typecheck
      - run: npm run lint
      - run: npm test
      - run: npm run build
```
