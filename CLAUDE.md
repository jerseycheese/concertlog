# CLAUDE.md — concertlog

Repository guidelines.

## Project Layout
- `src/main.jsx` boots the React 19 app via Vite; `src/App.jsx` is the root view and renders `Header` and `ShowList` from `src/components/`.
- Styles live in `src/App.css` and `src/index.css`; place component-specific styles alongside components or migrate to CSS modules if scoping is needed.
- Shared assets (images, fonts) belong under `src/assets/`. Static files that must bypass the bundler go in `public/`.
- Build tooling lives in `vite.config.js`; lint rules are defined in `eslint.config.js`.

## Setup, Build, and Dev Commands
- Install deps with `npm install` (project uses the committed `package-lock.json`).
- Run locally with `npm run dev` (Vite dev server with HMR).
- Production build with `npm run build` (emits to `dist/`).
- Preview the production build via `npm run preview`.
- Lint all source with `npm run lint`; fix issues before opening a PR.

## Coding Style & Naming
- JavaScript is ESM; prefer function components and React Hooks. Use PascalCase for React components/files (`ConcertList.jsx`), camelCase for variables/props, SCREAMING_SNAKE_CASE for env keys.
- Two-space indentation; keep lines focused—prefer small, single-purpose components.
- Favor declarative state and derived data over manual DOM manipulation; avoid mixing side effects into renders.
- ESLint (with `@eslint/js`, `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh`) enforces import ordering, hooks rules, and refresh safety; adhere to its feedback instead of disabling rules.

## Testing Guidelines
- No test runner is configured yet; when adding one, prefer Vitest + React Testing Library to mirror Vite’s stack.
- Place specs next to code (`Component.test.jsx`) or under `src/__tests__/`. Mock fetches/services; keep UI snapshots small and meaningful.
- Target meaningful coverage for new code; document any intentional gaps in the PR description.

## Commit & Pull Request Practices
- Current history is minimal—use clear, imperative messages (e.g., `Add concert list view`). Conventional Commits are welcome for grouping (`feat:`, `fix:`) but not required.
- Before opening a PR: run `npm run lint` and, if added, tests/build. Describe the change, list notable decisions/tradeoffs, and link issues.
- For UI updates, add before/after screenshots or brief screen-recordings. Mention any new dependencies or env vars and why they’re needed.

## Environment & Safety
- Do not commit secrets. Use `.env.local` for private values; Vite exposes vars prefixed with `VITE_`.
- Keep third-party data sanitized before rendering. Validate any user input on both client and future server layers.
