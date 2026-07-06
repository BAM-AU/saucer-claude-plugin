---
name: saucer-quickstart
description: >-
  Guided first run for Saucer: verify the MCP connection, complete WorkOS login, send a first
  data request, track it to completion, and understand the cost-approval gate. Use this once,
  right after installing the Saucer plugin, or whenever the user asks to "get started with
  Saucer", "set up Saucer", "try Saucer", or "run the Saucer quickstart".
license: Proprietary (BAM Labs)
metadata:
  author: BAM Labs
  version: "0.1.0"
---

# Saucer quickstart

A short guided first run. Walk the user through it step by step; do not skip the approval-gate
explanation, since that is the part people find surprising the first time.

**Running in Claude Cowork?** Cowork drives Saucer with the `saucer` CLI inside the sandbox, not
the remote MCP server. Use the `saucer-cowork-setup` skill instead of this one, then come back to
step 3 below (send a first request) using the CLI commands it hands off to. The rest of this file
covers Claude Code and claude.ai, which connect the remote MCP server directly.

## 1. Confirm the MCP connection

This plugin should have already registered the Saucer remote MCP server
(`https://saucer.bamlabs.ai/mcp`) when it was installed. Confirm the `saucer` tools are available
(for example `request`, `tasks_get`, `capabilities_list`). If they are not connected, add the
server manually:

```
claude mcp add --transport http saucer https://saucer.bamlabs.ai/mcp
```

## 2. Complete the WorkOS login

The first call to any Saucer tool triggers an OAuth prompt (WorkOS AuthKit). Tell the user a
browser window will open, ask them to sign in or create an account, and confirm back here once
it completes. There is nothing to configure manually: the org you act for is fixed by the signed-in
account, and you never pass an `orgId`.

## 3. Send a first request

Use the built-in example so the user sees a full job end to end without having to think of their
own ask first:

- Call `request` with `{ "text": "build me a list of 5 vets in Australia with a decision-maker email" }`.
- This returns `{ jobId }`. Tell the user the job has started and is running headless in Saucer's
  cloud (source selection, scraping/pulling, per-lead enrichment, cleanup, ranking).

## 4. Poll the job

- Call `tasks_get({ id: jobId })` every so often and relay the status in plain language.
- Jobs are asynchronous: do not claim the list is ready until the job actually completes, and never
  fabricate rows in the meantime.

## 5. Explain the cost-approval gate

Enrichment sweeps that cost real money pause for a human before they run. If `tasks_get` (or the
original `request`/`tools_run` call) shows the job waiting in `awaiting_cost_approval` (or
`awaiting_plan_approval` / `awaiting_final_review`):

- Tell the user the job is paused and show the cost estimate, do not retry and do not try to work
  around it.
- Call `approvals_list` to show what is pending (`jobId`, `kind`, `costEstimate`, `resolvable`).
- Only call `approvals_set({ jobId, decision: "approve" | "deny" })` yourself if `resolvable` is
  true, the org has an approvers list, and the current user is on it. Otherwise tell the user the
  org approves this in Slack, and wait.
- An external model can never self-approve its own spend; this is enforced server-side, not a
  client-side courtesy.

## 6. Fetch the delivered CSV

Once `tasks_get` shows the job completed, relay the finished CSV link/summary attached to the job.
Report exactly what Saucer produced (row count, fields, any rows it could not fill), never a
rounded-up or invented count.

## Beyond the quickstart

For anything past this first run (discovering other capabilities, automations, sessions, agents,
routing, memory, webhooks), use the main `saucer` skill installed alongside this one. It documents
the full "How to do anything in Saucer" tool map and the CLI equivalents.
