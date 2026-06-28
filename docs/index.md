# Documentation Index

This repo keeps the public-safe control plane for OpenClaw. Use this page as the entry point for operations, safety rules, and reusable routines.

## Quick path

1. Read the safety rules in [`docs/operations/security.md`](operations/security.md)
2. Open the operational runbooks under [`docs/operations/`](operations/)
3. Review reusable routines under [`docs/routines/`](routines/)

## Docs map

| Area | Link | Purpose |
|---|---|---|
| Deployment | [`docs/operations/railway-deployment.md`](operations/railway-deployment.md) | Railway image, SSH, volume, and local test notes |
| Configuration | [`docs/operations/configuration.md`](operations/configuration.md) | Runtime file map and safe edit patterns |
| Cron jobs | [`docs/operations/cron-jobs.md`](operations/cron-jobs.md) | Scheduling, recovery, and cron CLI operations |
| Channels | [`docs/operations/channels.md`](operations/channels.md) | Channel and model configuration guidance |
| Troubleshooting | [`docs/operations/troubleshooting.md`](operations/troubleshooting.md) | Gateway, SSH, cron, and deploy triage |
| Safety | [`docs/operations/security.md`](operations/security.md) | What can and cannot be tracked publicly |
| Routine templates | [`docs/routines/job-hunter.md`](routines/job-hunter.md) | Reusable job-hunter template |

## Project boundaries

- Skills live in `.opencode/skills/`.
- The skill registry is `.atl/skill-registry.md`.
- `openclaw-template/` is a submodule pointer, not parent-owned source.
