# Saucer Claude plugin

Saucer is a headless GTM (go-to-market) orchestration engine. Ask for a list in plain language
("build me a list of vets in Australia with a decision-maker email") and Saucer runs the whole job
in the cloud: picks sources, scrapes/pulls, enriches per lead, cleans, dedupes, ranks, and delivers
a finished CSV. Expensive sweeps pause for a human cost approval.

This plugin gives Claude Code, claude.ai, Cursor, and Claude Cowork a one-command on-ramp to
Saucer. Claude Code and claude.ai connect the Saucer remote MCP server directly; Claude Cowork
installs and drives the `saucer` CLI inside its sandbox instead, since Cowork has no persistent MCP
connection. Either way you get the same guided first run and the full Saucer consumer skill.

## Install

### Claude Code

```
/plugin marketplace add BAM-AU/saucer-claude-plugin
/plugin install saucer@saucer
```

This wires the Saucer remote MCP server automatically. Auth is WorkOS OAuth on first use, no
manual token setup.

### Claude Cowork

In Settings, add the marketplace `BAM-AU/saucer-claude-plugin`, then enable the `saucer` plugin.
Also enable network egress (all domains) for the sandbox in Cowork's settings; the CLI needs it
to install and to reach Saucer's API.

Cowork drives Saucer with the `saucer` CLI (`npm i -g @bamlabs/saucer-cli`) inside its sandbox,
authenticated with a `SAUCER_API_KEY` environment variable (a single `<clientId>:<clientSecret>`
value from an org API key, created in the Saucer dashboard or `POST /api/v1/api-keys`). The
`saucer-cowork-setup` skill (below) walks through this the first time.

## Get started

After installing, run:

```
/saucer-quickstart
```

In Claude Code or claude.ai, it walks through: confirming the MCP connection, completing the
WorkOS login, sending a first request (the vets-in-Australia example), tracking the job,
understanding the cost-approval gate, and fetching the delivered CSV.

In Claude Cowork, it hands off to `/saucer-cowork-setup` first: installing the CLI, confirming
network egress, and setting `SAUCER_API_KEY`, then continues with the same first request, job
tracking, cost-approval gate, and delivered CSV, using the CLI instead of MCP tool calls.

## What's included

- **MCP server**: `https://saucer.bamlabs.ai/mcp`, wired automatically on install for Claude Code
  and claude.ai. Auth is WorkOS OAuth on first use, no manual token setup. Not used by Cowork.
- **`saucer-quickstart` skill**: the guided first run described above.
- **`saucer-cowork-setup` skill**: one-time Cowork setup (CLI install, network egress,
  `SAUCER_API_KEY`), used automatically the first time a Cowork session drives Saucer.
- **`saucer` skill**: the full consumer skill for driving Saucer day to day (discovering
  capabilities, running jobs, automations, sessions, agents, routing, memory, webhooks). Covers
  both the MCP tool names and the CLI subcommands that mirror them.

## Links

- Docs: https://saucer.bamlabs.ai/docs
- Org: BAM Labs
