# Cohort Data Tracker: notes for Claude Code sessions

Read `README.md` first (what the tracker does, the dashboard tabs, paths, getting data in). This file covers the
layout and the rules for keeping it organized.

## Layout

| Path | What lives there |
|---|---|
| `shared/` | Types, config resolution and plan logic used by both sides (`types.ts`, `config.ts`, `plan.ts`, `catalog.ts`), plus the seed files `studies.yaml` and `plan.yaml` |
| `server/src` | Express + Postgres API and the scripts behind `npm run import`, `scan`, `config:load`, `plan:load`, `seed`, `simulate`, `worker` |
| `server/sql` | Database schema |
| `client/src` | React + TypeScript (Vite) dashboard: `components/`, `lib/`, `data/` |
| `*.command`, `install-mac.sh` | Mac install, start and update launchers |

Anything both sides need goes in `shared/`, not copied into `server` and `client`. Do not add top-level folders
without asking.

## Dependencies

- Three packages (`shared`, `server`, `client`); `server` and `client` each have their own `package-lock.json`.
  Install with `npm ci` in each, never `npm install`, unless a dependency is being added or changed on purpose.
- A dependency change is its own commit, with `package.json` and its `package-lock.json` together.

## Commands

    (cd server && npm ci && npm run typecheck)
    (cd client && npm ci && npm run typecheck && npm run build)

## Rules

- The tracker tracks work; it does not launch jobs.
- `.env.local` and `logs/` stay out of git.

## Plugins

`.claude/settings.json` enables `typescript-lsp`, `code-simplifier` and `pr-review-toolkit` from the official
marketplace. `typescript-lsp` needs `typescript-language-server` on the PATH
(`npm install -g typescript-language-server typescript`).
