# Proposal: Personal OpenClaw Repo Structure

## Intent
Make the parent OpenClaw repo safe to share publicly by replacing flat, mixed-purpose notes with a clear docs taxonomy, explicit secret-handling boundaries, and stable executable project-skill locations.

## Goals
- Provide a public entry point and docs map for readers and future agents.
- Split operational guidance into focused runbooks under `docs/operations/`.
- Keep executable project skills in `.opencode/skills/`.
- Preserve `openclaw-template/` as a submodule boundary.

## Non-Goals
- No live OpenClaw config, credentials, logs, databases, transcripts, or runtime state in git.
- No edits inside `openclaw-template/` internals.
- No skill mirror/sync system outside `.opencode/skills/`.

## Scope

### First Slice
- Restructure docs and README only; do not implement runtime/config changes.
- Sanitize `job-hunter-routine.md` before moving it to `docs/routines/job-hunter.md`, or defer it if not safely generalizable.

### In Scope
- `README.md` as concise public landing page.
- `docs/index.md` plus `docs/operations/*` runbooks.
- Expanded `.gitignore` for local OpenClaw state and generated tooling artifacts.
- Public-safety review criteria for docs and examples.

## Public-Safety Constraints
- Use placeholders for tokens, page IDs, personal contacts, account emails, Railway variables, and environment-specific secrets.
- Track sanitized docs, project skills, OpenSpec artifacts, generated reviewable metadata, and submodule pointers only.
- Exclude `.opencode/node_modules/`, package lock/runtime caches, credentials, logs, SQLite DBs, browser profiles, session transcripts, `.env`, and private notes.

## Capabilities

### New Capabilities
- `public-repo-structure`: Public-safe repository layout, documentation taxonomy, ignored local state, and submodule boundary requirements.

### Modified Capabilities
- None — no existing main specs are present.

## Approach
Use the exploration-recommended domain taxonomy: move durable public knowledge into `docs/`, keep active skills in `.opencode/skills/`, and verify the parent repo never owns template internals or private runtime state.

## Expected Target Structure
```text
README.md
docs/index.md
docs/operations/{railway-deployment,configuration,cron-jobs,channels,troubleshooting,security}.md
docs/routines/job-hunter.md
.opencode/skills/{openclaw-config,openclaw-secure-linux-cloud,use-railway}/
.atl/skill-registry.md
openspec/
openclaw-template/ # submodule only
```

## Affected Areas
| Area | Impact | Description |
|---|---|---|
| `README.md`, `docs/` | Modified/New | Public docs entry and runbook taxonomy |
| `.opencode/skills/` | Preserved | Executable project-skill home |
| `.gitignore` | Modified | Protect local/private/generated state |
| `openclaw-template/` | Preserved | Submodule boundary only |

## Risks
| Risk | Likelihood | Mitigation |
|---|---|---|
| Sensitive details leak during migration | Med | Public-safety grep and manual review |
| Runbooks lose operational usefulness | Med | Replace secrets with placeholders, keep procedures |
| Broken references after split | Med | Update README/docs index links |

## Rollback Plan
Revert the docs restructure commit, restore top-level markdown files from git history, and verify no submodule pointer or private files remain staged.

## Dependencies
- Exploration artifact: `openspec/changes/personal-openclaw-repo-structure/exploration.md`.
- Existing project skills remain in `.opencode/skills/`.

## Success Criteria
- [ ] Top-level repo is public-readable and documents what is safe to track.
- [ ] Operational docs are split by domain under `docs/operations/`.
- [ ] Sensitive/runtime artifacts are ignored and absent from staged changes.
- [ ] `openclaw-template/` internals are untouched.
