<p align="center">
  <a href="https://hooktrack.app">
    <img src="assets/icon.png" alt="HookTrack" width="96" />
  </a>
</p>

<h3 align="center">HookTrack Skills</h3>

<p align="center">
  <a href="https://agentskills.io"><img src="https://img.shields.io/badge/Agent_Skills-compatible-brightgreen" alt="Agent Skills compatible" /></a>
  <a href="https://code.claude.com/docs/en/plugins"><img src="https://img.shields.io/badge/Claude_Code-plugin-D97757" alt="Claude Code plugin" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license" /></a>
</p>

<p align="center">
  Agent skills for app founders who grow on TikTok, Instagram and YouTube:<br />
  a morning check, what to post next, rivals taken apart, and a weekly kill-or-scale.
</p>

## How it works

Each skill is a short playbook your AI agent follows. It says which [HookTrack](https://hooktrack.app) tools to call, in what order, and how to turn the answer into a plan you can act on today.

The tools come from the HookTrack MCP server, `https://hooktrack.app/api/mcp`. The library of other apps' promo posts works without an account. Your own accounts, installs and live research need you to sign in.

## Skills

| Skill | Use it when | Ask your agent |
| --- | --- | --- |
| [morning-pulse](plugins/hooktrack/skills/morning-pulse/) | You start the day | "How did my accounts do? What do I do today?" |
| [find-winning-formats](plugins/hooktrack/skills/find-winning-formats/) | You need the next thing to post | "What should we post next?" |
| [competitor-farm-teardown](plugins/hooktrack/skills/competitor-farm-teardown/) | A rival app grows faster than you | "How does Rival App get its views?" |
| [kill-or-scale-review](plugins/hooktrack/skills/kill-or-scale-review/) | It is the end of the week | "Weekly review: what works, what do we stop?" |
| [comment-intent-miner](plugins/hooktrack/skills/comment-intent-miner/) | A post got views but no installs | "What do viewers say under this post?" |
| [video-hook-teardown](plugins/hooktrack/skills/video-hook-teardown/) | You found a video worth copying | "Why does this video work? Make a brief to copy it." |

## Installation

| Path | Best for |
| --- | --- |
| [Claude Code plugin](#claude-code) | Claude Code. Adds the skills and the MCP server in one step, with updates. |
| [Claude apps](#claude-web-and-desktop) | Claude on the web and on desktop. |
| [Skills CLI](#skills-cli) | Cursor, Codex, GitHub Copilot, Windsurf, Gemini CLI and other agents. |

### Claude Code

```text
/plugin marketplace add hooktrack-app/skills
/plugin install hooktrack@hooktrack
```

Then run `/mcp`, pick `hooktrack`, and sign in.

### Claude web and desktop

1. Open **Customize › Plugins › Add › Add marketplace** and type `hooktrack-app/skills`.
2. Open **Connectors › Add custom connector** and paste `https://hooktrack.app/api/mcp`.

To add one skill only: download its folder as a zip and upload it under **Customize › Skills**.

### Skills CLI

Install every skill with the [skills CLI](https://skills.sh/docs/cli):

```bash
npx skills@latest add hooktrack-app/skills --skill '*'
```

Then add `https://hooktrack.app/api/mcp` to your agent as a remote MCP server. [Setup for each agent](https://hooktrack.app/docs).

## Try it

Once installed, ask in your own words. The agent picks the skill from what you ask.

```text
How did my accounts do overnight? What should I post today?
```

```text
Take this video apart and write a brief a creator can film: https://www.tiktok.com/@...
```

```text
Find formats that work for meditation apps right now.
```

## Links

- [Docs](https://hooktrack.app/docs): setup for each agent
- [Tools](https://hooktrack.app/docs/tools): every HookTrack tool, what it returns and what it costs
- [HookTrack](https://hooktrack.app): track your accounts, test hooks, tie posts to installs
- Questions: support@hooktrack.app

## License

[MIT](LICENSE)
