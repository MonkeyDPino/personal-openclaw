# Job Hunter Routine Template

Reusable template for a scheduled job-search automation flow. Replace every placeholder with your own criteria, destinations, and schedule.

## Quick path

1. Define the target role, salary floor, and location rules
2. Configure the schedule and session target
3. Collect results from your chosen public sources
4. Rank the matches and write a summary to your destination

## Template fields

| Field | Placeholder |
|---|---|
| Cron ID | `<CRON_ID>` |
| Schedule | `<CRON_SCHEDULE>` |
| Session target | `<SESSION_TARGET>` |
| Model | `<MODEL_ID>` |
| Notes page | `<NOTION_PAGE_ID>` |
| Notification target | `<CHAT_ID>` |

## Suggested flow

```text
1. Check whether the job has already run today.
2. Search public sources that match the role.
3. Filter out duplicates and mismatches.
4. Score the remaining results.
5. Write a daily summary and notify the destination channel.
```

## Prompt skeleton

```text
You are a job-search automation agent.

Profile:
- Target role: <ROLE>
- Skills: <SKILLS>
- Location rule: <LOCATION_RULE>
- Salary floor: <SALARY_FLOOR>

Workflow:
1. Check whether a result page already exists for today.
2. Search the configured sources.
3. Remove duplicates and low-fit results.
4. Rank the remaining items.
5. Publish the summary and notify <CHAT_ID>.
```

## Guardrails

- Do not hard-code real emails, page IDs, chat IDs, or personal prompts.
- Keep source selection generic unless a private integration is intentionally out of scope.
- If the routine cannot be generalized safely, do not track it publicly.
