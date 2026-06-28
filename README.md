# OpenClaw Control Repo

Public-safe control repo for OpenClaw documentation, project skills, and OpenSpec change tracking.

## What is tracked

- `docs/` — public runbooks, safety policy, and reusable routines
- `.opencode/skills/` — canonical executable project skills
- `.atl/skill-registry.md` — generated skill index
- `openspec/` — change specs, tasks, and review artifacts
- `openclaw-template/` — Git submodule pointer only

## Start here

1. Read `docs/index.md`
2. Review `docs/operations/security.md`
3. Check the current OpenSpec change under `openspec/changes/`

## Boundary rules

- Do not commit runtime state, credentials, logs, databases, browser profiles, session transcripts, or `.env` files.
- Keep executable project skills in `.opencode/skills/`; do not mirror them elsewhere.
- Treat `openclaw-template/` as an external submodule; do not edit its internals from this repo.
