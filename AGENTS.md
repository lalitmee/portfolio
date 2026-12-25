# Repository Guidelines

## Project Overview

Personal portfolio website hosted at https://lalitmee.com (Next.js + TypeScript, deployed on Vercel).

## Structure

- `pages/` — Next.js routes
- `components/` — UI components
- `data/` — portfolio content and data
- `config.ts`, `next.config.js`, `biome.json` — site and tooling config
- `tests/` — Node test runner tests (`*.test.cjs`)
- `docs/` — supporting documentation

## Development & Checks

Use `pnpm`:
- `pnpm dev` — start Next.js dev server
- `pnpm build` / `pnpm start` — build and run production server
- `pnpm lint` / `pnpm lint:fix` — run Biome check
- `pnpm format` / `pnpm format:check` — format or check with Biome
- `pnpm type-check` — run `tsc --noEmit`
- `pnpm test` — run `node --require ./tests/register.cjs --test tests/*.test.cjs`
- `pnpm check` — run `lint`, `type-check`, and `test`

## Commit Guidelines

Follow strict Conventional Commits (enforced via `.githooks/commit-msg`):
- Header max 52 chars: `type(optional-scope): lowercase imperative subject` (no trailing period)
- Optional body separated by one blank line, wrapped at 72 chars (URLs exempt)
- No `Co-authored-by` or AI attribution trailers
- Do not commit or push unless explicitly asked.
