# Tasks: Personal OpenClaw Repo Structure

## Review Workload Forecast

| Field | Value |
|-------|-------|
| Estimated changed lines | 300-500 |
| Review budget | 800 changed lines |
| 400-line budget risk | Medium |
| Chained PRs recommended | No |
| Suggested split | Single PR with work-unit commits |
| Delivery strategy | single-pr-default |
| Chain strategy | pending |

Decision needed before apply: No
Chained PRs recommended: No
Chain strategy: pending
400-line budget risk: Medium

### Suggested Work Units

| Unit | Goal | Likely PR | Notes |
|------|------|-----------|-------|
| 1 | Public docs skeleton and navigation | PR 1 | README, docs index, links |
| 2 | Operations runbook split | PR 1 | Domain docs from `claw.md` |
| 3 | Safety cleanup and verification | PR 1 | `.gitignore`, routine decision, checks |

## Phase 1: Public Documentation Foundation

- [x] 1.1 Rewrite `README.md` as the public landing page with repo purpose, safe tracked content, docs entry, skill location, OpenSpec location, and `openclaw-template/` submodule note.
- [x] 1.2 Create `docs/index.md` with links to operations runbooks, routines, public-safety policy, skills, OpenSpec, and submodule boundary guidance.
- [x] 1.3 Create `docs/operations/security.md` defining placeholders, forbidden tracked artifacts, submodule rules, and public-safety review criteria.

## Phase 2: Operations Runbook Split

- [x] 2.1 Create `docs/operations/railway-deployment.md` from sanitized `claw.md` deployment, image, SSH, and local image testing notes.
- [x] 2.2 Create `docs/operations/configuration.md` with runtime file map, `openclaw.json` guidance, and placeholder-based safe edit patterns.
- [x] 2.3 Create `docs/operations/cron-jobs.md` with cron config, stuck-run recovery, CLI operations, and known session-target gotchas.
- [x] 2.4 Create `docs/operations/channels.md` with Telegram/model/channel guidance using `<CHAT_ID>`, `<ACCOUNT_EMAIL>`, and token placeholders only.
- [x] 2.5 Create `docs/operations/troubleshooting.md` with gateway, SSH, cron, health, and deployment troubleshooting references.

## Phase 3: Routine and Ignore Boundary Cleanup

- [x] 3.1 Sanitize `job-hunter-routine.md` into `docs/routines/job-hunter.md`, or defer it if private prompts/identifiers cannot be generalized.
- [x] 3.2 Delete or untrack raw `claw.md` and `job-hunter-routine.md` after migrated content is represented safely.
- [x] 3.3 Update `.gitignore` for `.opencode/node_modules/`, `.opencode/package*.json`, `.opencode/bun.lock`, runtime dirs, logs, DBs, browser profiles, sessions, private notes, caches, and `.env`.
- [x] 3.4 Confirm `.gitignore` still allows `.opencode/skills/**`, `.atl/skill-registry.md`, `openspec/**`, docs, and submodule pointer metadata.

## Phase 4: Verification and Review Evidence

- [x] 4.1 Follow all links from `README.md` and `docs/index.md`; remove or fix any missing public document link.
- [x] 4.2 Run public-safety grep over tracked Markdown for personal IDs, emails, tokens, Notion page IDs, Railway values, and raw service names from the design.
- [x] 4.3 Run `git status --short`, `git submodule status`, and `git diff --name-only -- openclaw-template` to prove only parent-owned files changed.
- [x] 4.4 Run `git check-ignore -v` for ignored runtime examples and record results; manually verify no test runner/linter is available.
- [x] 4.5 If any `.opencode/skills/**` file changed, check or refresh `.atl/skill-registry.md`; otherwise record registry unchanged.
