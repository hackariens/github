# AGENTS.md

## Project

Template repository whose real payload is a reusable Taskfile collection
delivered through the `taskfiles/` git submodule (`koromerzhin/taskfiles`).
Root `Taskfile.yml` cherry-picks namespaces: docker, utils, env, nodejs,
download, lint.

## Commands

- Install: `npm install`
- Lint all (root): `task lint:all`
  (runs yml + md + action; excludes `taskfiles/` and `apps/`)
- Lint submodule: `cd taskfiles && task lint:all`
- Activate git hooks: `task hooks:install`
- Release: `npm run release`
  (release-it; requires `main` branch; runs `git pull` + `task lint:all`
  before init)
- Node version: `.nvmrc` = 24

## Gotchas

- `taskfiles/` is a git submodule. Edits there need a commit inside the
  submodule and a pointer bump in the parent; do not treat as normal files.
- Root `.env.example` is intentionally empty; CI does `cp .env.example .env`.
  The populated example lives in `taskfiles/.env.example`.
- `README.md`'s `npm run exec` does not exist; `package.json` only defines
  `release`.
- No test suite exists (cypress config present but no specs). Do not look
  for tests.
- CI runs on ubuntu-26.04 with Node 24 and installs `actionlint` via Go
  if missing.
- Branches: `develop` (default), `main` (release target). PRs target both.
- Pre-commit hook runs `task lint:all`; activate with `task hooks:install`.
