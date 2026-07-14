# AGENTS.md

## Package manager

Use **pnpm**, not yarn. The README says `yarn` but the lockfile is `pnpm-lock.yaml` and scripts use `pnpm run`.

## Commands

```bash
pnpm install          # install deps
pnpm start            # local dev server (hot reload)
pnpm build            # production build → ./build
pnpm serve            # serve the build output locally
pnpm typecheck        # TypeScript check (editor DX only)
pnpm deploy           # build + wrangler pages deploy to Cloudflare Pages
pnpm preview          # build + wrangler pages dev (local Cloudflare Pages preview)
```

No lint, test, or format scripts exist.

## Architecture

- **Docusaurus 3.8.1** static site with the classic preset.
- Docs are served at **root** (`/`), not under `/docs/` (see `routeBasePath: '/'` in `docusaurus.config.ts`).
- **`docs/`** contains all MDX documentation pages (the main content).
- **`src/pages/`** contains standalone React/MD pages (currently just one markdown page).
- **`sidebars.ts`** defines the doc sidebar structure.
- **`static/assets/`** holds contract ABIs (JSON) and images used in docs.

## Link validation

**`onBrokenLinks: 'throw'`** — any broken internal link will fail the build. Verify links after editing docs.

## Styling

- Default color mode is **dark** (`colorMode.defaultMode: 'dark'`).
- Custom fonts (Supreme-Regular, Screener-Regular) are loaded from `static/fonts/` via `@font-face` in `src/css/custom.css`.
- Brand primary color: `#00FFE0` (teal). Dark background: `#111111`.

## Plugins

- `docusaurus-lunr-search` — local search index.
- Prism supports `solidity` syntax highlighting (configured in `docusaurus.config.ts`).

## Deployment

Deployed via **Cloudflare Pages** using `wrangler pages deploy ./build`. No GitHub Actions workflows exist. The `CF_PAGES_URL` env var overrides the production URL.

## TypeScript

TypeScript is configured only for editor IntelliSense, not for compilation. The tsconfig extends `@docusaurus/tsconfig`. Files under `.docusaurus` and `build` are excluded.
