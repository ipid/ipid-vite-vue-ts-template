# AGENTS.md

## Cursor Cloud specific instructions

This is a **Vue 3 SPA** (single-page application) with no backend services. All commands are documented in `README.md` and `package.json`.

### Key gotchas

- **Node.js 24.3.0 is required** — `.npmrc` has `engine-strict=true`, so `pnpm install` will fail on any other version. Use `nvm use 24.3.0`.
- **pnpm 10.12.4 is the only allowed package manager** — npm and yarn are explicitly forbidden.
- **Build scripts need approval** — `esbuild`, `@parcel/watcher`, and `vue-demi` postinstall scripts must be allowed. `package.json` has `pnpm.onlyBuiltDependencies` configured for this.
- **Chinese npm mirror** — `.npmrc` points to `https://registry.npmmirror.com`.

### Quick reference

| Action                    | Command           |
| ------------------------- | ----------------- |
| Install deps              | `pnpm install`    |
| Dev server (port 5173)    | `pnpm dev`        |
| Lint (ESLint + Stylelint) | `pnpm lint`       |
| Unit tests                | `pnpm test --run` |
| Build                     | `pnpm build`      |
| Type check                | `pnpm type-check` |

### Services

Only one service: the **Vite dev server** on port 5173 (`pnpm dev`). No databases, no backend APIs.
