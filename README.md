# HookTrack skills

Six ready-made flows for app founders who market on TikTok, Instagram and YouTube. Each one tells your AI agent which [HookTrack](https://hooktrack.app) tools to call, in what order, and what to do with the answer.

| Skill | Ask your agent |
|---|---|
| `morning-pulse` | "How did my accounts do? What do I do today?" |
| `find-winning-formats` | "What should we post next?" |
| `competitor-farm-teardown` | "How does Rival App get its views?" |
| `kill-or-scale-review` | "Weekly review: what works, what do we stop?" |
| `comment-intent-miner` | "What do viewers say under this post?" |
| `video-hook-teardown` | "Why does this video work? Make a brief to copy it." |

The skills use the HookTrack MCP server (`https://hooktrack.app/api/mcp`). The library of app promo posts works without an account; your own accounts, installs and live research need you to connect HookTrack.

## Install

**Claude Code**

```
/plugin marketplace add hooktrack-app/skills
/plugin install hooktrack@hooktrack
```

This adds the six skills and the HookTrack MCP server. Run `/mcp` to sign in.

**Claude (web and desktop)**

Customize › Plugins › Add › Add marketplace, then type `hooktrack-app/skills`. Or add one skill: download its folder from `plugins/hooktrack/skills/` as a zip and upload it under Customize › Skills. Connect HookTrack under Connectors with `https://hooktrack.app/api/mcp`.

**Codex, Cursor and other agents that read `SKILL.md`**

Copy the folders from `plugins/hooktrack/skills/` into your agent's skills folder (Codex: `.agents/skills/`), and add `https://hooktrack.app/api/mcp` as a remote MCP server.

## Docs

How each HookTrack tool works: [hooktrack.app/docs](https://hooktrack.app/docs).
