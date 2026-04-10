# xmove

Product data migration tool — one-click migration between AI assistant platforms.

## Supported Migration Paths

- **OpenClaw → Hermes Agent**: Full data migration including memory, skills, config, API keys, channels, cron jobs, TTS assets, and workspace instructions.

## Usage

Use the `/migrate-product` skill in Claude Code to start migration.

## What Gets Migrated

| Data Type | Description |
|-----------|-------------|
| Memory Files | SOUL.md, MEMORY.md, USER.md |
| Skills | All SKILL.md files and associated assets |
| Configuration | config.yml, gateway.yml, .env |
| Channels | Telegram, WhatsApp, Slack, Discord, Signal, etc. |
| API Keys | OpenAI, Anthropic, OpenRouter, ElevenLabs, etc. |
| Cron Jobs | Scheduled tasks |
| TTS Assets | Voice synthesis resources |
| Workspace | Workspace instructions |
| Command Allowlist | Approval patterns |

## Safety

- Auto-backup before migration
- Copy, never move — source data preserved
- Conflict resolution with user prompts
- API keys masked in logs
- Binary files copied as-is (no text replacement)
