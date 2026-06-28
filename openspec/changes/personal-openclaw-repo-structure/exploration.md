## Exploration: Personal OpenClaw Repo Structure

### Current State
The parent repository is a documentation, project-skill, and OpenSpec control repo. It has no application runtime or parent-level test runner; `openclaw-template/` is a Git submodule pointing to the Railway deployment template and should remain an external boundary. Current top-level content is flat: `README.md`, `claw.md`, `job-hunter-routine.md`, `.opencode/skills/`, `.atl/skill-registry.md`, `openspec/`, and the `openclaw-template/` submodule.

The current docs mix different concerns: `claw.md` combines Railway deployment notes, server file maps, config gotchas, cron operations, model configuration, troubleshooting, local Docker testing, and service metadata. `job-hunter-routine.md` is a personal routine with live-ish operational identifiers and a full prompt. `.opencode/skills/` contains project-scoped skills that should stay executable by OpenCode/OpenClaw, while `.opencode/package.json`, `.opencode/package-lock.json`, `.opencode/node_modules/`, and generated caches are local tooling artifacts and should not be tracked.

### Affected Areas
- `README.md` — Should become the public entry point with a concise repo map, safety policy, and submodule note.
- `claw.md` — Should be split into domain runbooks instead of remaining a monolithic top-level reference.
- `job-hunter-routine.md` — Should move out of top level and be sanitized or excluded because it contains personal routine details, Notion identifiers, and a full agent prompt.
- `.opencode/skills/` — Should remain the canonical location for project-scoped skills because it is the active OpenCode/OpenClaw discovery path.
- `.opencode/package.json`, `.opencode/package-lock.json`, `.opencode/node_modules/` — Should remain untracked local dependency artifacts, not repo content.
- `.atl/skill-registry.md` — Can remain tracked as a generated index if the repo treats it as reviewable agent metadata; `.atl/*.cache.json` should stay ignored.
- `openspec/` — Should remain the SDD source of truth for change artifacts and future repo-structure specs.
- `.gitmodules` and `openclaw-template/` — Should document and preserve the submodule boundary without copying template internals into parent docs.
- `.gitignore` — Should be expanded to protect local OpenClaw state, credentials, logs, databases, dependency folders, generated caches, and future private notes.

### Approaches
1. **Minimal cleanup** — Move only the two top-level markdown files into `docs/` and update `README.md`.
   - Pros: Small diff, low risk, fast to review.
   - Cons: Keeps mixed concerns inside large docs; weaker public-safety boundary; likely needs another refactor soon.
   - Effort: Low

2. **Domain-based docs taxonomy with executable skills in place** — Use `docs/` for public documentation, keep `.opencode/skills/` as executable project skills, and split runbooks by operational domain.
   - Pros: Clear information architecture, matches cognitive-doc-design principles, preserves active skill discovery, keeps the submodule separate, and makes public-safety review easier.
   - Cons: Requires careful content extraction and sanitization from existing files.
   - Effort: Medium

3. **Canonical `skills/` plus generated `.opencode/skills/` mirror** — Store skills in a visible top-level `skills/` directory and mirror them into `.opencode/skills/`.
   - Pros: Public readers see skills immediately; separates docs from tool config.
   - Cons: Introduces duplication or sync tooling, risks drift, and conflicts with the current project-scoped skill loading path.
   - Effort: High

### Recommendation
Use Approach 2. The target layout should keep the repository public-friendly while preserving the active OpenCode/OpenClaw skill boundary:

```text
README.md
docs/
  index.md
  operations/
    railway-deployment.md
    configuration.md
    cron-jobs.md
    channels.md
    troubleshooting.md
    security.md
  routines/
    job-hunter.md              # sanitized public version, or omitted if not safely generalizable
  templates/
    openclaw-config.example.json # only if justified later; sanitized placeholders only
.opencode/
  skills/
    openclaw-config/
    openclaw-secure-linux-cloud/
    use-railway/
.atl/
  skill-registry.md
openspec/
openclaw-template/             # submodule only
```

Public-safe content rules should be explicit: track docs, skills, OpenSpec artifacts, sanitized examples, and submodule pointers; do not track live config, credentials, runtime state, logs, databases, browser profiles, session transcripts, personal contacts, private prompts, raw Notion page IDs, bot tokens, Railway variables, or local dependency folders. Operational docs should use placeholders for service names, tokens, page IDs, personal contact IDs, account emails, and environment-specific commands unless the value is intentionally public and harmless.

Content movement should be domain-based:
- From `claw.md`, move Railway image/deploy/update notes to `docs/operations/railway-deployment.md`.
- Move `/data/.openclaw/` file-map and `openclaw.json` guidance to `docs/operations/configuration.md`.
- Move cron behavior, stuck-run recovery, and cron CLI usage to `docs/operations/cron-jobs.md`.
- Move model/channel notes to `docs/operations/channels.md` or a focused `models.md` later if it grows.
- Move gateway, SSH, cron, and health troubleshooting to `docs/operations/troubleshooting.md`.
- Move public safety boundaries, private-state rules, and submodule rules to `docs/operations/security.md`.
- Move `job-hunter-routine.md` to `docs/routines/job-hunter.md` only after replacing personal identifiers and private prompt sections with a reusable template; otherwise leave it untracked/private.

Submodule boundary rules should be strict: parent docs may reference `openclaw-template/` as a deployment-template dependency and document how to update the pointer, but must not edit template internals or duplicate template source. Parent changes should only stage the submodule pointer when intentionally updating the referenced template commit.

Verification for this docs/skills repo should be lightweight but explicit:
- Review `git status --short` to ensure only intended docs, skills, OpenSpec artifacts, and submodule pointer changes are tracked.
- Run a public-safety grep for tokens, personal IDs, emails, Notion page IDs, Railway variables, local paths with secrets, SQLite DBs, logs, and `.env` files.
- Confirm `.gitignore` excludes runtime state, local OpenCode dependency artifacts, generated caches, logs, credentials, and databases.
- Confirm no files inside `openclaw-template/` are modified unless the change explicitly targets the submodule.
- Validate Markdown links/headings manually or with a markdown linter only if one is introduced later.
- Refresh/check `.atl/skill-registry.md` after skill moves or additions.

### Risks
- Current top-level docs include personal and operational identifiers that are not ideal for a public/shareable repository.
- Over-sanitizing runbooks may remove details needed for actual operations; keep private values in local runtime config or private notes, and public docs in reusable form.
- Moving project skills away from `.opencode/skills/` would break current discovery unless a sync/mirror mechanism is added.
- Splitting `claw.md` can create broken cross-references unless the migration includes a README/docs index update.
- `.opencode` contains ignored local dependency files today; future contributors may accidentally reintroduce them unless `.gitignore` rules remain clear.

### Ready for Proposal
Yes — propose a domain-based documentation restructure that keeps `.opencode/skills/` as the executable project-skill home, treats `openclaw-template/` as a read-only submodule boundary for parent changes, moves `job-hunter-routine.md` out of the top level only after sanitization, and adds explicit public-safety and verification rules.
