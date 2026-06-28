# Public Safety Policy

This repo is intended to be shareable. Track only sanitized documentation, project skills, OpenSpec artifacts, and the submodule pointer. Everything else stays local.

## Allowed tracked content

- Public docs with placeholders instead of live values
- Reusable templates that do not expose personal identifiers or prompts
- `.opencode/skills/` executable project skills
- `.atl/skill-registry.md`
- `openspec/` change artifacts
- `openclaw-template/` submodule metadata only

## Forbidden tracked content

| Category | Do not track | Use instead |
|---|---|---|
| Secrets | Tokens, passwords, API keys, cookies | `<BOT_TOKEN>`, `<SETUP_PASSWORD>`, `<OPENCLAW_GATEWAY_TOKEN>` |
| Personal identifiers | Email addresses, chat IDs, names, account handles | `<ACCOUNT_EMAIL>`, `<CHAT_ID>`, `<USER_NAME>` |
| External IDs | Notion page IDs, cron IDs, resource IDs, service IDs | `<NOTION_PAGE_ID>`, `<CRON_ID>`, `<RESOURCE_ID>`, `<RAILWAY_SERVICE>` |
| Runtime state | Logs, SQLite DBs, session transcripts, browser profiles | Ignore the files and keep them local |
| Local tooling | Dependency folders, package managers, caches, build output | Ignore generated artifacts and lockfiles that belong to local tooling |
| Private notes | Raw prompts, personal routines, ad-hoc scratch notes | Rewrite as a generalized template or keep untracked |

## Public-safety review criteria

- Replace live values with placeholders before committing.
- Avoid copying raw prompts, message transcripts, or personal workflow notes into tracked docs.
- Verify that any example command is safe to run on a public machine.
- Treat `openclaw-template/` as a submodule boundary; never change its internals from the parent repo.

## Review checklist

- [ ] No live secrets or credentials appear in tracked Markdown.
- [ ] No personal emails, chat IDs, or page IDs remain in examples.
- [ ] No runtime directories or generated state are staged.
- [ ] `openclaw-template/` shows no parent-owned file edits.
