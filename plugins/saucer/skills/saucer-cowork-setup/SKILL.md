---
name: saucer-cowork-setup
description: >-
  One-time Cowork setup for Saucer: install the `saucer` CLI inside the Cowork sandbox, set
  SAUCER_API_KEY, and confirm network egress is enabled, then hand off to driving jobs with the
  CLI. Use this in a Claude Cowork session (not Claude Code or claude.ai) the first time a user
  asks to "set up Saucer", "connect Saucer", "get started with Saucer", or sends a Saucer data
  request before the CLI is installed or authenticated.
license: Proprietary (BAM Labs)
metadata:
  author: BAM Labs
  version: "0.1.0"
---

# Saucer Cowork setup

Cowork runs in a sandboxed environment without a persistent MCP connection, so Saucer is driven
from inside the sandbox with the `saucer` CLI instead of the remote MCP server. This is a one-time
setup; once it is done, drive every job with the CLI (see the `saucer` skill for the full command
reference).

## 1. Enable network egress

The sandbox needs outbound network access to install the CLI and reach Saucer's API. Before
running anything, confirm with the user that Cowork's network settings allow egress to all
domains (Settings -> sandbox network -> allow all domains). If it is not enabled, tell the user to
turn it on and pause here; nothing below works without it.

## 2. Install the CLI

Run this once per sandbox:

```bash
npm i -g @bamlabs/saucer-cli
```

Confirm it installed with `saucer --version` (or `saucer whoami` once authenticated, in the next
step).

## 3. Authenticate with SAUCER_API_KEY

The CLI needs an org API credential. Check whether `SAUCER_API_KEY` is already set in the sandbox
environment:

```bash
echo "${SAUCER_API_KEY:+set}"
```

If it prints nothing (unset), the user needs to create one:

1. Tell the user to open the Saucer dashboard and create an API key (Settings -> API keys ->
   Create), or call `POST /api/v1/api-keys` themselves if they already have a token. Either way
   the response includes a field named `apiKey` in the form `<clientId>:<clientSecret>`, which is
   the single value to use, shown once.
2. Ask them to set it as an environment variable in this Cowork sandbox:
   `SAUCER_API_KEY=<the value>`.
3. Never ask the user to paste the raw value into chat; have them set it directly as an
   environment variable so it never enters the conversation transcript.

Once it is set, confirm authentication:

```bash
saucer whoami
```

This should print the org and effective permissions. If it errors, the value is likely malformed
(it must be exactly `<clientId>:<clientSecret>`, one colon) or the key was revoked; ask the user to
re-check it.

## 4. Hand off

Setup is done. From here, drive every Saucer job with the CLI:

```bash
saucer request "build me a list of vets in Australia with a decision-maker email"
```

This prints `{ jobId }`. Poll it, handle the cost-approval gate, and fetch the result exactly as
described in the `saucer` skill's core workflow, using the CLI equivalents:

- `saucer tasks ls` / `saucer tasks get <id>` to track the job.
- `saucer approvals ls` / `saucer approvals approve <id>` / `saucer approvals deny <id>` for a
  paused gate (only when the current user is a resolvable approver; otherwise tell them to
  approve in Slack).
- `saucer tasks result <id> --link` to fetch a short-lived signed download URL for the finished
  CSV once the job completes (or `saucer tasks result <id>` to print the file contents directly).

Do not reconnect the remote MCP server in Cowork: the CLI is the on-ramp here. The MCP connector
stays for Claude Code and claude.ai (see the `saucer` skill).
