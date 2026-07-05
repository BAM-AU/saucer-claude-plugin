# Saucer Claude plugin

Saucer is a headless GTM (go-to-market) orchestration engine. Ask for a list in plain language
("build me a list of vets in Australia with a decision-maker email") and Saucer runs the whole job
in the cloud: picks sources, scrapes/pulls, enriches per lead, cleans, dedupes, ranks, and delivers
a finished CSV. Expensive sweeps pause for a human cost approval.

This plugin gives Claude Code and Claude Cowork a one-command on-ramp to Saucer: it wires the
Saucer remote MCP server and adds two skills, a guided first-run quickstart and the full Saucer
consumer skill.

## Install

### Claude Code

```
/plugin marketplace add BAM-AU/saucer-claude-plugin
/plugin install saucer@saucer
```

### Claude Cowork

In Settings, add the marketplace `BAM-AU/saucer-claude-plugin`, then enable the `saucer` plugin.

## Get started

After installing, run:

```
/saucer-quickstart
```

It walks through: confirming the MCP connection, completing the WorkOS login, sending a first
request (the vets-in-Australia example), tracking the job, understanding the cost-approval gate,
and fetching the delivered CSV.

## What's included

- **MCP server**: `https://saucer.bamlabs.ai/mcp`, wired automatically on install. Auth is WorkOS
  OAuth on first use, no manual token setup.
- **`saucer-quickstart` skill**: the guided first run described above.
- **`saucer` skill**: the full consumer skill for driving Saucer day to day (discovering
  capabilities, running jobs, automations, sessions, agents, routing, memory, webhooks).

## Links

- Docs: https://saucer.bamlabs.ai/docs
- Org: BAM Labs
