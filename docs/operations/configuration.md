# Configuration

This runbook covers the runtime file layout and safe editing patterns for OpenClaw configuration.

## Runtime file map

| Path | Purpose |
|---|---|
| `/data/.openclaw/openclaw.json` | Main gateway configuration |
| `/data/.openclaw/cron/jobs.json` | Cron definitions |
| `/data/.openclaw/cron/runs/` | Cron execution history |
| `/data/.openclaw/agents/main/sessions/` | Agent session transcripts |
| `/data/.openclaw/logs/` | Startup and runtime logs |

## Safe edit pattern

1. Open an SSH session on Railway.
2. Inspect the current file before editing.
3. Replace only the minimum required fields.
4. Redeploy if the runtime caches configuration in memory.

## Example config fragments

```json
{
  "channels": {
    "telegram": {
      "botToken": "<BOT_TOKEN>"
    }
  }
}
```

```json
{
  "OPENCLAW_WORKSPACE_DIR": "/data/workspace",
  "OPENCLAW_STATE_DIR": "/data/.openclaw"
}
```

## Guardrails

- Keep live tokens out of git.
- Do not commit runtime JSON files from `/data`.
- Prefer placeholders in docs and examples.
- If a setting is hard to describe safely, document the pattern instead of the live value.
