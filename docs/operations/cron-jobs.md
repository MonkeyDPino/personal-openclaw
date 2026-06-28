# Cron Jobs

Cron jobs are the scheduled automation layer for OpenClaw. Keep the schedule, session target, and prompt content explicit so recovery is predictable.

## Quick path

1. Inspect the cron definition
2. Run the job manually when debugging
3. Clear stuck run state if `runningAtMs` is left behind

## Canonical shape

```json
{
  "sessionTarget": "main",
  "payload": {
    "kind": "systemEvent",
    "text": "<PROMPT>"
  },
  "delivery": {
    "mode": "none"
  },
  "schedule": "0 7 * * * America/Bogota"
}
```

## Session target guidance

- Use `main` for jobs that should continue the shared state.
- Use `isolated` when the job needs a clean context.
- If an isolated cron becomes stuck, clear the runtime lock state and redeploy.

## CLI operations

```bash
openclaw cron list
openclaw cron show <CRON_ID>
openclaw cron run <CRON_ID>
openclaw cron enable <CRON_ID>
openclaw cron disable <CRON_ID>
openclaw cron edit <CRON_ID> --no-deliver --token <TOKEN>
```

## Recovery steps for a stuck run

1. Open Railway SSH.
2. Remove the stale `runningAtMs` field from the affected cron entry.
3. Redeploy so in-memory state resets cleanly.
4. Re-run the cron manually and confirm a fresh execution record appears.
