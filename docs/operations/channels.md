# Channels

This runbook covers channel and model configuration for public-safe documentation. Keep all live identifiers as placeholders.

## Telegram channel example

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "botToken": "<BOT_TOKEN>",
      "chatId": "<CHAT_ID>"
    }
  }
}
```

## Model configuration

- Keep the default model explicit in docs and runbooks.
- Refer to providers by name, not by personal account details.
- Change the default model from SSH when the deployment must update live state.

```bash
openclaw models set <MODEL_ID>
openclaw models fallbacks clear
openclaw models fallbacks add <MODEL_ID>
```

## Channel guardrails

- Never commit real chat IDs or bot tokens.
- Use placeholders when documenting Telegram, Notion, or other channel integrations.
- If a channel setting is unclear, document the workflow and leave the secret value out of git.
