---
name: watchfor-setup
description: Connects an agent to WatchFor (watchfor.io) uptime and infrastructure monitoring and checks what it can do there - the MCP server with OAuth or an API key, the REST API, SDKs and CLI, the no-account sandbox, organizations and plan limits. Use when WatchFor tools are missing or answer 401/403, when the user wants to start monitoring with WatchFor, pick or switch an organization, or asks what their plan allows.
---

# Set up WatchFor

WatchFor checks websites, APIs, certificates, DNS, mail, cron jobs, MCP
servers, game servers, browser journeys and Linux servers from 20 locations,
and only calls a monitor **Down** once several locations agree.

## 1. Is it connected?

Call `get_summary`. An answer means the MCP server is connected and
authorized: continue with step 3.

- **No WatchFor tools at all** → the server isn't configured in this client.
  Follow [references/connect-clients.md](references/connect-clients.md).
- **401 "Authentication required"** → the client hasn't signed in yet. OAuth
  clients: run the client's sign-in (Claude Code `/mcp`, Codex
  `codex mcp login watchfor`, Cursor's MCP settings) and approve the consent
  screen in the browser. No OAuth: use an API key.
- **401 "Invalid or revoked API key"** → the key is wrong, expired or revoked.
  A human creates a new one in the dashboard (Settings → API keys).
- **403 needing the write scope** → reads work, changes don't. The key is
  `read`, or the OAuth grant had only `read`. Ask the user before asking
  for more access.
- **403 for an owner/admin action** → OAuth acts as the approving user; a
  member can read, acknowledge incidents, run diagnostics and write
  post-mortems, but not create, change, pause, resolve or delete.

## 2. Credentials

| | Use it for | How |
| --- | --- | --- |
| OAuth 2.1 | Interactive agents (Claude Code, Cursor, Codex, claude.ai) | Add the server URL; the client registers itself, opens a consent screen, refreshes tokens. No key to copy |
| API key `wf_live_…` | CI, scripts, headless agents, SDKs, CLI | `Authorization: Bearer wf_live_…`. `read` or `write` scope, bound to one organization, shown once |

Never ask the user to paste a key into the chat; ask them to put it in the
client's configuration or an environment variable.

**Organizations.** An API key belongs to one organization. An OAuth token
acts as the user and reaches every organization they belong to: without a
choice it uses their oldest owned one. `GET /api/v1/organizations` lists the
ids; send `X-WatchFor-Organization: <id>` (SDKs: `organization`, CLI:
`--organization` or `WATCHFOR_ORGANIZATION`). When numbers look wrong, check
which organization you are looking at first.

## 3. Learn the account

1. `get_summary` - monitors by status, open incidents, hosts, expiring
   certificates and domains, monitors that would notify nobody.
2. `get_plan` - limits (`-1` = unlimited, `0` = feature off) next to live
   usage: monitors per type, minimum interval, regions, status pages,
   browser checks, maintenance windows. Check it before promising a feature.
3. `get_monitor_types` with `type` (e.g. `{"type": "http"}`) before creating
   anything - target format, config fields, exact alert metric strings.
4. `list_locations` - location ids and regions for `create_monitor`.

Then hand over to the skill for the job: `watchfor-monitoring` (create and
change monitors), `watchfor-incident-response` (something is down),
`watchfor-diagnostics` (measure a target live), `watchfor-reliability-reports`
(uptime and SLA).

## No account yet

- Free plan, no credit card: <https://watchfor.io>. REST API, MCP and A2A
  work on every plan; `get_plan` shows what the free plan includes.
- Sandbox, no key: `GET https://watchfor.io/api/v1/sandbox/summary` returns
  sample data in the real response shapes.
- A shell is enough for one-off checks: the free checks answer plain HTTPS
  requests without a key; the commands and their output are listed at
  <https://watchfor.io/terminal>.

## Conventions every call follows

- Errors are JSON `{"error": {"code", "message"}}`; the message names the
  allowed values. Fix the field it names and retry - don't guess enums.
- An unknown field is a 400 naming it, never silently dropped. A few
  settings are dashboard-only (muting alerts, inviting members, renaming
  a host); a field for one is a 400 that says so - tell the user where to
  change it. Notification channels, on-call schedules and escalation
  policies are created and changed over the REST API or in the
  dashboard, not with an MCP tool.
- A per-plan request budget per credential (`get_plan` →
  `api_requests_per_minute`), shared by REST, MCP and A2A. On 429 wait
  `Retry-After` seconds. Send `Idempotency-Key` on REST POSTs you may
  retry.
- REST: `https://watchfor.io/api/v1`, OpenAPI at
  `https://watchfor.io/openapi.json`. SDKs for TypeScript, Python and Ruby
  (each ships a `watchfor` CLI): <https://watchfor.io/docs/api#sdks--cli>.

Docs: <https://watchfor.io/docs/api/authentication> ·
<https://watchfor.io/docs/api/mcp> · <https://watchfor.io/agents.md>
