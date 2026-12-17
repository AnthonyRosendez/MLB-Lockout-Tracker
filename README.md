# MLB Lockout Tracker – scheduled agents

The two Claude cloud scheduled tasks that keep the MLB Lockout Tracker page up to date.

| Agent | File | Schedule (cron, UTC) | Model | Tools |
|---|---|---|---|---|
| MLB Lockout Tracker - updates | [agents/updates.md](agents/updates.md) | `0 13,18,23 * * *` (8 AM, 1 PM, 6 PM ET) | claude-sonnet-5-5 | ArtifactData, WebSearch, WebFetch, ToolSearch, Read, Write, Bash |
| MLB Lockout Tracker - Landscape | [agents/landscape.md](agents/landscape.md) | `0 13,18,23 * * *` (8 AM, 1 PM, 6 PM ET) | claude-sonnet-5-5 | ArtifactData, WebSearch, ToolSearch, Read, Write, Bash |

- **updates** writes the tracker document (`tracker/state`): news, top stories, industry impact, Deal Outlook Index, history and headline.
- **Landscape** writes the Landscape section (`tracker/buzz`): social posts and quotes carousel, past highlights and fan pulse. It reads `tracker/state` but never writes it.

Exported from Claude on 2026-12-15. 
