# Instatus plugin for coding agents

[Status pages](https://instatus.com/status-pages), [uptime monitoring](https://instatus.com/uptime-monitoring) and [observability](https://instatus.com/observability) for the app you are building, from your coding agent. It bundles the [Instatus MCP server](https://instatus.com/help/mcp) with three skills:

| Skill | What it does |
| --- | --- |
| `instatus-status-pages` | Checks what is broken, drafts and posts incident updates, schedules maintenance |
| `instatus-monitoring` | Adds uptime monitors for your URLs and health checks, and cron monitors for scheduled jobs such as Vercel Cron Jobs |
| `instatus-observability` | Sends logs, traces, metrics and errors to Instatus with OpenTelemetry and `@instatus/otel`, adds a Vercel log drain, uploads source maps and marks deploys |

## Install

```bash
npx plugins add instatushq/instatus-plugin
```

This installs into every agent it finds: Claude Code, Grok Build, Codex, GitHub Copilot CLI, VS Code and others. Add `--target <agent>` to pick one.

In Claude Code you can also add it as a marketplace:

```
/plugin marketplace add instatushq/instatus-plugin
/plugin install instatus@instatus
```

The first time the agent uses Instatus, it opens Instatus in your browser to sign in. Choose **View and change** if it should post incidents or create monitors.

## Try it

- "Is anything broken on our status page?"
- "Add uptime monitors for this app's production URLs and its health check."
- "Monitor the cron jobs in vercel.json."
- "Send this app's errors and logs to Instatus."

## Format

The plugin follows the [Agent Plugins](https://agent-plugins.org) 1.0.0 format (`plugin.json`, `mcp.json`, `skills/`), with `.claude-plugin/` and `.mcp.json` for clients that read their own format.

## Privacy

The plugin talks only to Instatus, and only when your agent asks. See the [privacy policy](https://instatus.com/policies/privacy).

## Contributing

Issues are welcome here. This repository is published from Instatus's monorepo, so changes are made there and synced here.
