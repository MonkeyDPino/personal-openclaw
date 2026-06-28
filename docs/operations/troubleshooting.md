# Troubleshooting

Use this runbook for the most common OpenClaw failures: gateway startup issues, SSH access problems, cron stalls, and deploy regressions.

## Gateway does not start

1. Check the startup logs.
2. Look for malformed JSON in the main config.
3. Remove the invalid field and redeploy.

```bash
grep -i "error\|invalid\|config" /data/.openclaw/logs/*.log
```

## SSH host key mismatch

This is expected after some redeploys. Re-scan the host key and reconnect.

```bash
ssh-keyscan -H ssh.railway.com >> ~/.ssh/known_hosts
```

## Cron job is stuck

1. Inspect the cron entry and runtime state.
2. Clear any stale lock field.
3. Redeploy and re-run the job.

## Health check is offline

- Confirm the gateway process is still running.
- Verify the volume mounted correctly.
- Check whether the channel/session setup is incomplete.

## Deployment regressions

- Confirm the new image tag was pushed before redeploying.
- Verify the service still has the persistent volume mounted.
- If a redeploy introduced a config error, roll back to the previous known-good image and fix the config offline first.
