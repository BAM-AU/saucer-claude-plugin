---
name: saucer
description: >-
  Drive the Saucer GTM engine to build, enrich, dedupe, and rank lead/company lists and deliver a
  finished CSV, plus track jobs, resolve cost-approval gates, and read org usage. Use whenever the
  user wants a lead list, prospect or company data, contact enrichment (emails, phones, firmographics),
  a GTM / outbound data job, a "build me a list of X" request, a delivered CSV of accounts or people,
  or mentions Saucer, a Saucer job, a cost approval, or org usage. Works against the Saucer remote MCP
  server or the `saucer` CLI; every effectful step runs in Saucer's cloud on brokered credentials.
license: Proprietary (BAM Labs)
compatibility: >-
  Requires a Saucer org access token (WorkOS AuthKit user token or M2M client credentials). Use with
  the Saucer remote MCP server (https://saucer.bamlabs.ai/mcp) or the `saucer` CLI (npm @bamlabs/saucer-cli).
metadata:
  author: BAM Labs
  version: "0.1.0"
---

# Saucer

Saucer is a headless GTM (go-to-market) orchestration engine. You give it a plain-language data
request ("build me a list of vets in Australia with a decision-maker email") and it runs the whole
job in the cloud: decides which sources to hit, scrapes/pulls, enriches per lead, cleans and dedupes,
ranks, and delivers a finished CSV. Expensive sweeps pause for a human cost approval before they run.

You are driving Saucer on behalf of a user. Saucer does the data work; you orchestrate it and relay
results. Every effectful step runs in Saucer's own cloud on credentials Saucer brokers per org, so
you never handle API keys and never see another org's data.

## The two ways to drive it

- **Remote MCP** (Claude Code, claude.ai, Cursor): the Saucer MCP server exposes a curated tool set
  (not the full ~1,286-integration catalog). Call them directly. The org you act for is fixed by
  your token; you cannot pass an `orgId`.
- **`saucer` CLI** (Claude Cowork, or any terminal): the same surface from a terminal (`saucer
  request`, `saucer run`, `saucer tasks`, `saucer sessions`, `saucer approvals`, `saucer usage`,
  ...). Use `--json` for machine-readable output.

**Claude Cowork always uses the CLI**, not the remote MCP server: Cowork's sandbox has no
persistent MCP connection, so the on-ramp is `npm i -g @bamlabs/saucer-cli` plus a `SAUCER_API_KEY`
env var (see the `saucer-cowork-setup` skill for the one-time setup). Claude Code, claude.ai, and
Cursor keep using the remote MCP connector.

This skill uses the MCP tool names throughout; the CLI subcommands mirror them 1:1 (see each
section below for the CLI equivalent where it isn't a direct name match, e.g. `request` ->
`saucer request`, `tasks_list` -> `saucer tasks ls` / `saucer tasks get <id>`, `approvals_set` ->
`saucer approvals approve|deny <id>`).

<!-- saucer-map:start -->
## How to do anything in Saucer
Every operation below has a DIRECT tool; `request` is always the high-level shortcut alongside it.
Several single-item reads fold into their sibling list tool as an optional id/filter arg (no args
lists, an id/filter narrows to one item) to keep the MCP surface curated -- read each tool's own
description for its exact args.
- Build/enrich/deliver a whole list -> `request` (the shortcut), or drive it yourself:
  `tools_find` (no args: domain menu; `query`: search; `id`: describe one) -> `tools_run`
  for one capability.
- Recurring or event-triggered work -> `automations_upsert` ({ name, budgetUsd, request or
  summary/deliverable, schedule or cron, timezone? }; omit `id` to create, pass it to edit a
  partial patch). Timezone is optional -- name one, or omit it to default to the caller's own
  location (DST-correct). Pause/cancel/resume -> `automations_set_status` ({ id, status:
  "active" | "paused" | "cancelled" }). Inspect -> `automations_list` (no args: list; `id`: get
  one; `id, runs: true`: that automation's run history). Or just `request` it in plain language.
- Refine across turns -> `sessions_message` (no `id` starts a session and sends the first
  message; pass `id` to continue it).
- Create or edit an agent -> `agents_upsert`. Delete -> `agents_delete`. Roll back ->
  `agents_rollback` (`agents_versions` lists history). Or `request`.
- Route a channel to an agent -> `routing_set`. Remove -> `routing_delete`. Inspect ->
  `routing_list` (no args: list, optionally filtered by `surface`; both `surface` + `scope`:
  get one rule).
- Create/edit/rotate a webhook -> `webhooks_upsert` (no `id` creates; `id` updates config;
  `id` + `rotate: true` mints a fresh URL/token). Auth secret -> `webhooks_auth_link`.
  Registering the URL inside a provider: ask via `request`.
- Brief -> `brief_get` / `brief_set`. Skills -> `skills_list` (no args: list; `slug`: get
  one) / `skills_upsert`/`skills_delete`. Memory -> `memory_get` / `memory_set` /
  `memory_delete` ({ store, path? } addressing: no args lists stores, store lists entries,
  store+path is one entry).
- Secrets / API keys -> `secrets_set_link` / `api_keys_create_link` (claim URLs; values never
  cross the wire). Connections -> `connections_list` / `connections_authorize_link`.
- Gates -> `approvals_list` / `approvals_set`, else Slack.
- Inspect anything else -> `tasks_list` (no args: list; `id`: get one task; `id, events: true`:
  its audit trail), `sessions_list` (no args: list; `id`: get one plus its transcript),
  `usage_get`, `scores_list`, `workspaces_list`/`workspaces_create`. Platform audit trail (who
  did what, admin-tier) -> `audit_list`.
- How does Saucer itself work / how do I do X -> `docs_search` (no `page`: search by query;
  `page`: get that page's markdown; Saucer's own public docs, read-only, no org data touched).
- RULE: every operation has a direct tool. `request` is the high-level shortcut, never the
  only path.
<!-- saucer-map:end -->

## Retrieval-first: never assume the catalog

Saucer's capability catalog is large (~1,286 integrations) and changes often. **Do not guess tool
ids or input shapes from memory.** Always discover them live:

1. `tools_find({})` (no args): the domain menu (what kinds of jobs exist).
2. `tools_find({ query, domain? })`: search capabilities/integrations by intent.
3. `tools_find({ id })`: the exact contract (inputs/outputs) for one tool before you run it.
4. `tools_run({ tool, input, leadCount? })`: execute it on the org's brokered credentials (gated).

Or hand Saucer the whole ask and let it drive: `request({ text, agent? })` opens a real job from a
plain-language request and runs it headless, exactly like a Slack message (it picks the tools, enriches,
gates spend, and delivers). It returns `{ jobId }` to poll with `tasks_list({ id: jobId })`. Use
`request` for an outcome ("build me a list of 5 vet clinics in Melbourne"); use `tools_run` to invoke
one specific tool yourself.

For a **multi-turn** conversation, `sessions_message({ text, agent?, title? })` (no `id`) opens a
headless session and sends the first message (returns `{ jobId, sessionId }`); then
`sessions_message({ id, text })` continues that same conversation on later turns, so you can refine
the ask across turns. `request` is the one-shot shorthand: it starts a session with one message
under the hood.

If you connected only the MCP server (no skill installed), read the `saucer://guide` resource first:
it carries this same guidance in-band.

## The core workflow (build → enrich → deliver)

1. **Clarify the ask** if it is ambiguous (geography, titles, company size, how many leads, what
   fields). A vague request produces a vague list.
2. **Start the job.** Either `request({ text })` to hand Saucer the whole ask, or **discover** the
   right capability with `tools_find` (search, then `{ id }` to describe it) and run it yourself.
   Prefer a single high-level capability over stitching many low-level tools.
3. **Run it** with `tools_run` (when you drive a specific tool). Pass `leadCount` when the user wants a
   bounded list: it drives the cost estimate and the approval gate.
4. **Handle the gate** (see below). An expensive run returns `pending_approval` instead of running.
5. **Track the job** with `tasks_list({ id })` / `tasks_list()` until it completes. Jobs are asynchronous.
6. **Deliver** the result. The finished CSV is attached to the completed job; relay the link/summary
   the job returns. Never fabricate rows: report exactly what Saucer produced.

## Cost-approval gates (this is the important part)

Saucer gates expensive work behind human approval so a large sweep cannot spend money silently. A
job can pause in one of these states:

- `awaiting_cost_approval`: the enrichment/sweep spend needs sign-off (the common one).
- `awaiting_plan_approval`: the plan itself needs sign-off before work starts.
- `awaiting_final_review`: the finished output needs a human check before delivery.

When `tools_run` returns `pending_approval`, **tell the user the job is waiting and why (show the cost
estimate). Do not retry, do not try to bypass it, and never claim the work is done.** Then:

- List what is pending: `approvals_list` (returns `jobId`, `kind`, `costEstimate`, `resolvable`).
- Resolve it: `approvals_set({ jobId, decision: "approve" | "deny" })` only if
  `resolvable` is true AND the org has an approvers list AND the caller is on it. Otherwise the org
  resolves approvals in Slack only; tell the user to approve there. An external model can never
  self-approve its own spend (this is enforced server-side).

## Reading state

Several reads below fold a single-item lookup into their sibling list tool as an optional id/filter
arg: no args lists, an id/filter narrows to one item.

- `tasks_list({ status?, limit? })`: newest first. `tasks_list({ id })`: get one task.
  `tasks_list({ id, events: true })`: that task's audit trail.
- `sessions_list({ surface?, limit? })`: conversation sessions (the container that holds tasks).
  `sessions_list({ id })`: one session plus its message transcript.
  (Write side: `sessions_message` opens + drives a multi-turn session, see Intake above.)
- `brief_get`: the org's standing brief (its ICP, defaults, preferences). Returns `{}` when no
  brief has been seeded yet (that is normal, nothing is blocked; the brief improves planning but
  is not required). Write it with `brief_set` (see "Managing the org" below).
- `agents_list`, `routing_list({ surface? })` (list; both `surface`+`scope` gets one rule),
  `automations_list` (list; `id` gets one; `id, runs: true` gets its run history),
  `workspaces_list`, `agents_versions({ slug })`.
- `usage_get({ by? })`: metered spend totals for the org, or a per-dimension breakdown.
- `scores_list`: quality scores for the org's delivered tasks.
- `audit_list`: the org's platform-wide audit trail (who did what, from which surface, as whom).
  Admin-tier; reading it writes an `audit.read` row.
- `webhooks_list`: the org's webhook sources (config + health; never the URL token or a secret
  value). `webhooks_list({ id })`: one source. See "Event triggers" below.
- `skills_list`: the org's skills (the set an agent def's `skillRefs` points at).
  `skills_list({ slug })`: one skill's SKILL.md text. Write one with `skills_upsert`; remove with
  `skills_delete`.
- `memory_get({ store?, path? })`: the org's durable memory. No args lists stores, `store` lists
  that store's entries, `store`+`path` reads one entry.
- `connections_list`: per-provider connection status (never an access token).
- `docs_search({ query, limit? })`: search Saucer's own public docs (saucer.bamlabs.ai/docs).
  `docs_search({ page })`: fetch one page's markdown. Use to ground a "how does Saucer do X"
  question in the live docs instead of guessing. Org-agnostic, no org data touched.

Over MCP these reads are also available as **resources** you can pull as context without a tool call:
`saucer://brief`, `saucer://usage`, `saucer://job/{jobId}`, `saucer://agent/{slug}`.

## Durable preferences (memory)

Ask via `request` in plain language ("remember our ICP excludes hospitals") and the agent writes
it to durable memory, or write it directly: `memory_set({ store, path?, content? })` (`path`
present writes an entry, absent upserts the store's registry). `memory_delete({ store, path? })`
deletes one entry, or the whole store when `path` is omitted.

## Managing the org (writes)

`agents_upsert({ slug, name, persona, model?, allowedTools?, skillRefs? })`, `agents_delete({ slug })`,
`agents_rollback({ slug, version })`, `routing_set({ surface, scope, agentSlug })`,
`routing_delete({ surface, scope })`, `automations_upsert` (create/edit), `automations_set_status`
(pause/cancel/resume), `webhooks_upsert` (create/update, and rotate via `{ id, rotate: true }`),
`webhooks_delete`, `brief_set({ brief })`, `skills_upsert({ slug, content })`,
`skills_delete({ slug })`, `memory_set`, `memory_delete`, `workspaces_create`, `approvals_set`,
`connections_authorize_link`.
Routing is surface-generic: **email** is `surface=email`, `scope=<the inbound address>`: a registered
user emails their workspace address, Saucer authenticates the sender (SPF/DKIM/DMARC + org membership),
runs the request headless, and replies with the finished CSV. Same engine and gates as Slack, one
surface over; approvals still resolve in Slack/CLI/MCP/API (email gates are not in v1).
Writes require a `write`-tier token; reads require `read`. If a call returns a `forbidden` error, the
token lacks the tier: tell the user rather than retrying.

## Automations: standing schedules ("every Wednesday, ...")

`automations_upsert({ name?, budgetUsd?, request?, summary?, deliverable?, schedule?, cron?,
timezone?, targetChannel?, enabled? })` both creates (omit `id`) and edits (pass `id`, partial
patch: only supplied fields change) a standing automation ("Every Wednesday 09:00, find AU
companies hiring GTM engineers, enrich, push to Attio; budget $5/run"). Timezone is optional: name
one to be explicit, or omit it and Saucer defaults to the caller's own location (DST-correct,
self-re-arming) rather than UTC. Use `sessions_message` instead if you want to refine the schedule
interactively before committing, or just ask via `request` in plain language.
Inspect with `automations_list` (no args: list; `id`: get one; `id, runs: true`: run history);
pause, cancel, or resume with `automations_set_status({ id, status: "active" | "paused" |
"cancelled" })` (`"active"` on a paused automation resumes it and re-arms the schedule).

## Event triggers ("tell me in Slack when X changes in my CRM")

A **webhook source** is a per-org inbound event URL (Clay-style): anything can POST JSON at it, and
each POST can fire a standing automation. Two ways a source gets wired up:

1. **You register it in the provider.** `webhooks_upsert({ name, provider?, authMode? })` (no `id`)
   mints a source and returns `{ id, url, authSecret? }` **once**: the URL embeds a one-time
   capability token, and (for the default `authMode: "secret"`) a bearer value is minted too. To
   register that URL inside the provider's own webhook/workflow API, ask via `request` (the agent
   runs bash on the org's connected token), then `webhooks_upsert({ id, providerSubscriptionId })`
   to record the provider's subscription id for teardown later. If the provider signs its own
   payload (e.g. Attio), prefer `authMode: "hmac"` and pipe its minted secret straight into `saucer
   webhooks auth <id> --stdin` (never echo it into chat).
2. **The user points a manual sender at it** (Zapier, curl, another SaaS): same `webhooks_upsert`
   call; hand them the URL (and the auth secret, once) instead of registering anything yourself.

Either way, finish by asking via `request`: "when an event arrives at webhook source whk_..., do Y;
budget $Z" (the agent calls its internal event-automation tool with `provider`/`account` set to this
source's provider label / id so the matched event runs the requested action; there is no
`create_event_automation` MCP tool). `webhooks_upsert({ id, rotate: true })` mints a new URL/secret
if one leaks; `webhooks_delete({ id })` revokes a source. Auth secret VALUES never appear as a tool
argument: the admin tool `webhooks_auth_link({ id })` mints a short-lived claim URL instead (mirrors
`secrets_set_link`), and direct value writes are CLI/REST-only (stdin).

Whether a provider supports webhooks at all, and its exact subscription/signing shape, is never a
hardcoded table here: fetch that provider's OWN live docs before registering anything (docs-first
applies to your own reasoning, not just Cloudflare). `automations_set_status`'s pause/cancel action
tears down the SOURCE side automatically (revokes the webhook source once no other active event
automation depends on it); when the source recorded a `providerSubscriptionId` the reply names it:
follow up with a bash DELETE against the provider's own API so no orphaned subscription is left
behind in the customer's tool.

## Rules

- Org comes from the token. Never send an `orgId`; a tool that seems to accept one ignores it.
- Discover before you run. Do not invent tool ids or input fields.
- Respect the gate. Pending means pending. Surface the cost; let a human decide.
- Report faithfully. Relay Saucer's actual results, counts, and errors: no fabricated rows or
  premature "done".
- For deeper detail on any surface, see `references/` or call `tools_find({ id })`.
