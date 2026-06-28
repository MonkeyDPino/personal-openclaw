# Design: Personal OpenClaw Repo Structure

## Technical Approach

Migrate the parent repo from flat personal notes into a public-safe documentation control repo. Keep executable skills in `.opencode/skills/`, keep `openclaw-template/` as a submodule pointer only, and split `claw.md`/`job-hunter-routine.md` into sanitized docs that match the `public-repo-structure` spec. No runtime/config behavior changes are introduced.

Target tree:

```text
README.md
docs/index.md
docs/operations/{railway-deployment,configuration,cron-jobs,channels,troubleshooting,security}.md
docs/routines/job-hunter.md
.opencode/skills/{openclaw-config,openclaw-secure-linux-cloud,use-railway}/
.atl/skill-registry.md
openspec/
openclaw-template/ # git submodule pointer only
```

## Architecture Decisions

| Decision | Choice | Alternatives considered | Rationale |
|---|---|---|---|
| Docs taxonomy | Domain runbooks under `docs/operations/` plus reusable routines under `docs/routines/` | Minimal file moves; one large operations doc | Smaller files reduce review load and make public-safety scanning easier. |
| Skill boundary | Preserve `.opencode/skills/` as canonical executable skill source | Top-level `skills/` mirror | Mirroring creates sync drift and is outside scope; current registry and discovery expect `.opencode/skills/`. |
| Job Hunter handling | Create sanitized reusable routine only if all identifiers/private prompt content are replaced | Move raw file as-is; delete it entirely | Spec allows omission if unsafe, but a reusable template preserves value without exposing personal data. |
| Submodule handling | Parent docs may reference `openclaw-template/`; implementation must not edit internals | Copy template docs into parent | The parent owns documentation and the submodule pointer, not template source. |

## Data Flow

```text
claw.md ─┬─> docs/operations/railway-deployment.md
         ├─> docs/operations/configuration.md
         ├─> docs/operations/cron-jobs.md
         ├─> docs/operations/channels.md
         ├─> docs/operations/troubleshooting.md
         └─> docs/operations/security.md

job-hunter-routine.md ──sanitize──> docs/routines/job-hunter.md

README.md ──> docs/index.md ──> operations/routines docs
```

## File Changes

| File | Action | Description |
|---|---|---|
| `README.md` | Modify | Public landing page with repo purpose, safe tracked content, docs index link, skill location, OpenSpec location, and submodule note. |
| `docs/index.md` | Create | Navigation hub for operations, routines, safety policy, and submodule boundary. |
| `docs/operations/railway-deployment.md` | Create | Sanitized image/deploy/update, Railway SSH, local image testing notes from `claw.md`. |
| `docs/operations/configuration.md` | Create | Runtime file map, `openclaw.json` guidance, and safe edit patterns using placeholders. |
| `docs/operations/cron-jobs.md` | Create | Cron config, stuck-run recovery, CLI operations, and known session-target gotchas. |
| `docs/operations/channels.md` | Create | Telegram/model/channel notes with account emails and tokens removed. |
| `docs/operations/troubleshooting.md` | Create | Gateway, SSH, cron, and health troubleshooting from `claw.md`. |
| `docs/operations/security.md` | Create | Public-safety policy, ignored-state rules, secret placeholder rules, and submodule rules. |
| `docs/routines/job-hunter.md` | Create or defer | Sanitized routine template from `job-hunter-routine.md`; omit if private prompt cannot be generalized. |
| `claw.md` | Delete | Replaced by domain runbooks after content migration. |
| `job-hunter-routine.md` | Delete or untrack | Raw private routine must not remain tracked in public repo. |
| `.gitignore` | Modify | Add `.opencode/node_modules/`, `.opencode/package*.json`, `.opencode/bun.lock`, runtime dirs, logs, DBs, browser profiles, sessions, private notes, and cache patterns while preserving `.opencode/skills/` and `.atl/skill-registry.md`. |

## Interfaces / Contracts

- Public docs MUST use placeholders such as `<BOT_TOKEN>`, `<RAILWAY_SERVICE>`, `<NOTION_PAGE_ID>`, `<CHAT_ID>`, `<ACCOUNT_EMAIL>`, `<CRON_ID>`.
- Public docs MUST NOT include raw personal names, personal profile prompts, page IDs, chat IDs, account emails, live service IDs, or environment-specific secrets.
- `.opencode/skills/*/SKILL.md` remains executable source; docs link to skills instead of duplicating them.

## Testing Strategy

| Layer | What to Test | Approach |
|---|---|---|
| Unit | Not applicable | No parent test runner or code units. |
| Integration | Repo boundaries | `git status --short`, `git submodule status`, confirm no `openclaw-template/*` modified. |
| E2E | Public reader path | Follow every README/docs link manually. Run public-safety grep over tracked Markdown. |

Verification commands/checks:

```bash
git status --short
git submodule status
git diff --name-only -- openclaw-template
git grep -nE '<redacted-private-id>|<redacted-email>|<redacted-token>|<redacted-chat-id>|<redacted-notion-page>|<redacted-railway-ref>' -- '*.md'
git check-ignore -v .opencode/node_modules .opencode/package-lock.json .env data/.openclaw/openclaw.json
```

## Migration / Rollout

Sequence: create `docs/`; split `claw.md`; sanitize or defer Job Hunter; update README/index; refine `.gitignore`; check skill registry; run verification; delete/untrack raw top-level notes. Rollback by reverting the restructure commit and restoring `claw.md`/`job-hunter-routine.md` from git history, then re-running status/safety checks.

## Open Questions

- [ ] None blocking. Job Hunter may be deferred during apply if sanitization would preserve too much private prompt content.
