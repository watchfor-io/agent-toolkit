---
name: watchfor-monitoring
description: Monitor websites, APIs, SSL certificates, DNS, cron jobs, MCP servers, game servers, Playwright browser journeys and Linux servers (hosts running watchfor-agent) with WatchFor (watchfor.io). Use when the user wants to check whether something is up, diagnose an outage or incident, create/manage uptime monitors or alert rules, schedule maintenance windows, or get uptime/reliability reports. Works via the WatchFor REST API or MCP server with an API key or OAuth.
---

# WatchFor monitoring

WatchFor is an uptime & infrastructure monitoring platform with 31 check
types and multi-location **confirmed** alerting (Down = verified from
several regions; one failed check = Degraded, not an outage).

## Setup

Preferred: connect the MCP server — `https://watchfor.io/api/mcp`
(Streamable HTTP). OAuth-capable clients authenticate with **no manual
key** (browser consent flow). Otherwise pass an org API key:
`Authorization: Bearer wf_live_…` (created in dashboard → Settings → API
keys; `read` or `read+write` scope).

REST alternative: `https://watchfor.io/api/v1` — same auth, OpenAPI 3.1 at
`https://watchfor.io/openapi.json`. Try without any account:
`https://watchfor.io/api/v1/sandbox` (read-only sample data).

## Core workflows

**Is everything up?**
1. `get_summary` (MCP) or `GET /api/v1/summary` — monitor counts by status,
   active incidents, health score. One call answers the question.

**What does this monitor say right now?**
1. `get_monitor` (MCP) or `GET /api/v1/monitors/{id}` — the `latest` block
   reports the newest result in the type's own terms (`kind` = the monitor
   type): days until a domain or certificate expires with registrar and
   registry status, HTTP status and TTFB, blacklist listings, SPF / DMARC /
   DKIM, Core Web Vitals, the failing Playwright step, NTP offset and more.
   Unmeasured fields are `null`. For domain and certificate monitors talk
   about days left and validity, not response time.

**Diagnose what's broken**
1. `get_summary` → if incidents are active:
2. `list_incidents` with `status=firing` — each incident includes the exact
   rule that fired (metric, operator, threshold) and its duration.
3. `get_monitor_checks` with `success=false` for the affected monitor — the
   failing probes with per-location detail. `get_check_details` with a
   failing check's `run_id` returns everything the probe saw on that run
   (HTTP headers and timings, TLS chain, DNS answers, assertion outcomes, the
   error), secrets redacted.
4. Report: affected monitor, rule, duration, likely cause, next step.

**Create a monitor**
1. ALWAYS call `get_monitor_types` first — it lists every type's target
   format, config fields and the EXACT alert-metric strings. Pass
   `type` (e.g. `{"type": "ssl"}`) to get just that type — much smaller
   than the full catalog of all types.
2. `list_locations` for location ids. `get_plan` shows the plan's limits
   (`-1` = unlimited, `0` = feature off) next to live usage.
3. `create_monitor` (write scope) — interval is seconds (at most 86400),
   validated against the plan minimum (omitted: the dashboard's default
   for the type); settings left out of `config` get the dashboard's
   defaults, like a monitor made there; `config` is checked with the
   dashboard's rules (a bad value is a 400 naming `config.<field>` — fix that
   field and retry). Credentials (mailbox/FTP passwords, HTTP auth
   passwords, bearer tokens, `Authorization` / `Cookie` / `X-API-Key`
   header values) are write-only: reads return `"[redacted]"`; omit them
   (or send the mask back) to keep the stored value, and never save the
   mask as a value. To share a token across checks, ask the user to add it
   as an org secret (Settings → Variables) and reference it as `{{NAME}}`
   in the auth field, header value or request body. Never put a login in
   the target (`https://user:pass@host`) — it is a 400; use `authUsername`
   / `authPassword` (or the bearer token / headers for MCP). Moving a check
   to another host needs the credential again. The response lists any config
   keys it did not recognise in `ignored_config_keys` — fix them and update,
   don't assume they were applied (unknown top-level fields are a 400).
   A new heartbeat (cron) monitor waits for its first ping before missed-ping
   alerts start — give the user its ping URL. Afterwards `get_monitor`'s
   `latest.next_expected_at` says when the next ping is due (cron: the next
   slot in its time zone), and `get_monitor_checks` marks each heartbeat
   row with `event` — a `start` means a run began, not that it finished.
4. Suggest alert rules using metric strings from step 1; create with
   `create_alert_rule` after the user confirms. A non-empty `warnings` in
   the answer means the rule was saved but can't fire yet (a region the
   monitor isn't checked from, a setting that is off) — tell the user.
   `list_alert_rules` shows a
   monitor's rules (system defaults + custom); `delete_alert_rule` removes a
   custom one — a system default can't be deleted (403), disable it with
   `update_alert_rule` `enabled: false`.
5. Check `has_notification_route` on the monitor: `false` means an incident
   would notify nobody — no contact group, an empty one, no enabled channel,
   or channels that take warnings only (an escalation policy counts). Tell
   the user instead of assuming alerts go out.

**Change an existing monitor**
- `list_monitors` — slim, cursor-paginated list; filter by `type`,
  `status`, `tag` or search name/target with `q`. `get_monitor` for detail.
- `update_monitor` (write scope) — send only what changes. `config` is
  merged: an omitted key is kept, `null` removes it. The credential rules
  above apply: a new host, port, TLS mode or login needs the credential
  again in the same call.
- HTTP body match: send `config.keywordValue` (with `keywordMode`
  `contains` / `not_contains`, `keywordPatternType`, `keywordCaseInsensitive`)
  OR the regexp `failIfBodyNotMatchesRegexp` / `failIfBodyMatchesRegexp` —
  a keyword is compiled into the regexp the check evaluates; both with
  different meanings is a 400. `confirmationThreshold`, `durationWindow`
  and `notificationGroupIds` in `config` apply to every rule of the monitor,
  rules created later included (`null` resets each rule to its own default; `notificationGroupIds: []` = nobody is
  notified — confirm with the user; an id that is not one of the organization's
  contact groups is refused by name, nothing is saved). Setting a body match / expected value
  creates or switches on its alert rule; removing it switches the rule off.
- `set_monitor_paused` — pause or resume (idempotent; resuming queues one
  check). For planned work prefer a maintenance window. To start one
  paused, `create_monitor` with `is_paused: true`; `scheduling_strategy`
  (roundrobin / random / parallel) on create or `update_monitor`.
- `run_check_now` — one immediate check (plan-limited per hour); the result
  lands in `get_monitor_checks` within about a minute.

**Who gets alerted**
- `list_notification_channels` — Slack, PagerDuty, email, webhook… with
  enabled flag, severity filter and the contact groups routed to each
  (secrets redacted). `list_contact_groups` / `get_contact_group` (members:
  who exactly gets paged) and `list_contacts` / `get_contact` for people.
- Write scope: `create_contact` / `update_contact` / `delete_contact` and
  `create_contact_group` / `update_contact_group` / `delete_contact_group`.
  `group_ids` and `contact_ids` replace the whole list (`[]` empties it,
  omitted keeps it). The organization's default group can't be deleted;
  confirm deletes with the user.

**Alerts per region (network-distance metrics), packet loss**
- Network-distance rules — latency, packet loss and jitter metrics, marked
  `region_scoped: true` in `get_monitor_types` / `get_monitor`
  `available_metrics` (e.g. HTTP `response_time`, game
  `metrics['game.query_rtt_ms']`) — take `regions` in `create_alert_rule` /
  `update_alert_rule` (`europe`, `north-america`, `south-america`, `asia`,
  `middle-east`, `africa`, `oceania`). The rule judges only checks from
  those regions and its confirmation re-checks run only from the monitor's
  locations there, so each region is judged on its own. A region rule
  takes over from the all-regions rule of the same metric and severity,
  e.g. "Europe > 100 ms" next to "all other regions > 300 ms"; a region no
  enabled rule of a severity covers is never alerted at that severity
  (checks still recorded). Omit for all regions; on update `null` or `[]`
  resets. Every other rule — Offline first — is judged from every region:
  `regions` there is refused with 400. Without `failure_threshold` a rule
  takes the monitor's `confirmationThreshold`; with none set, the count the
  Alerting tab gives it: a network-distance rule 3 (both levels), a card
  with its own count that count (Domain Expiry, certificate expiry, RBL
  listing: 1), any other rule the type's default (3 on most types).
- Don't guess network-distance thresholds: `get_suggested_thresholds` (REST
  `GET /v1/monitors/{id}/suggested-thresholds`, read-only; `metric` = a
  `region_scoped` metric of the monitor, or `latency` / `packet_loss` /
  `jitter` for the type's first of that family) returns warning and
  critical per region from the monitor's own checks (p95 and p99 over the
  region's history up to 7 days; `method` spells out the formula). Packet
  loss (%, rule operator `>=`) moves one packet at a time (5 packets per
  check = steps of 20 %), so never set a loss threshold under one packet's
  worth (`packets_per_check` in the answer). It also says which region the
  all-regions values come from and which regions need their own.
  `ready: false` until a region has enough checks; a metric the monitor
  doesn't measure (packet loss off) is a 400. Show the values to the user,
  then apply them with `create_alert_rule` / `update_alert_rule` (`regions`
  for a region's own rule).
- UDP monitors and UDP games (Steam A2S, Minecraft Bedrock, SA-MP / open.mp,
  MTA) measure packet loss, round trip and jitter per check with
  `config.packetLoss` (on for new monitors; `config.packetCount` 3–10).
  The `latest` block carries `packet_loss_pct` and `jitter_ms`.

**Accept a deploy (page integrity monitors)**
- Page integrity monitors compare every check with an accepted baseline
  (scripts, forms, security headers, redirects, visible text). After an
  intended release, `accept_integrity_baseline` (REST
  `POST /v1/monitors/{id}/baseline`, write scope) makes what the newest
  check saw the new baseline; when nothing else differs the open integrity
  incidents resolve at once, otherwise a check starts and they close on it.
  Right after a release pass `fresh: true` (REST `?fresh=true`): the pages
  are checked first and that check is accepted — otherwise the pre-release
  state becomes the baseline. `status: "pending"` means the check is still
  running; the accept finishes on its own (see `fresh_accept` in
  `get_integrity_baseline`).
  `get_integrity_baseline` shows when each page was last accepted. Never accept unreviewed security findings (a new
  script source, changed third-party code, a new form target) without the
  user's confirmation — accepting makes an injected script "normal".

**Expected change (MCP server releases)**
- MCP monitors open a Tool Inventory Changed (drift) incident when tools are
  added, removed or reworded. Before a planned deploy, set a release marker:
  `set_expected_change_window` with `window_minutes` (REST
  `POST /v1/monitors/{id}/expected-change?window=30`, write scope; 1–60
  minutes, default 15). During the window, tool-inventory drift doesn't
  open an incident; the change is recorded in the drift timeline as
  "Expected — release marker". Only the drift rules are covered — downtime
  still pages. Pick a window longer than the rollout plus one check from
  each of the monitor's locations; 12 markers per hour per monitor. Page integrity monitors use
  `accept_integrity_baseline` with `fresh: true` instead (400 here).
- A drift incident that was the user's own release: `accept_expected_change`
  (REST `POST /v1/incidents/{id}/expected-change`, optional `note`) resolves
  it and records "Accepted as expected" on the drift timeline. Ask the user
  first — an unexpected description change can be an MCP rug-pull. Other
  incidents → 400; use `resolve_incident`. A2A: `manage-incident` with
  `action: "expected-change"`.

**Test a Playwright script before saving it (browser checks)**
1. Write a normal `@playwright/test` file: `test.step(...)` per user-visible
   step, web-first `expect`s, `process.env.TARGET_URL` for the site and
   `process.env.NAME` for organization variables and secrets (never inline
   a password).
2. `test_playwright_script` (write scope; REST `POST /v1/playwright/test-runs`)
   with `script` and `target` — runs it once in a sandboxed browser without
   saving. A script error comes back as `400` naming the line. If the answer
   lists `missing_variables`, ask the user to add them (Settings → Variables,
   secrets for passwords) — do not rewrite the script around them.
3. If it is still running, poll `get_playwright_run` with `test_run_id`. On a
   failure, read the failed step, its error and code frame, then fix and
   test again.
4. Once it passes, `create_monitor` with `type: "playwright"`, the site as
   `target` and `config.script`. Later failures: `list_playwright_runs`
   (`status=failed`) → `get_playwright_run` with `monitor_id` + `run_id`.

**Silence planned downtime**
- `create_maintenance_window` — alerts suppressed and uptime excluded for
  the window; checks keep running.
- `list_maintenance_windows` with `state=active` ("is maintenance running
  now?") or `state=upcoming`; `delete_maintenance_window` cancels one —
  future occurrences removed, active silences lifted.

**Report emails**
- `get_report_schedules` / `set_report_schedule` — the weekly and monthly
  report emails: enabled state and up to 5 recipients. Enabling needs a
  recipient; clearing the recipients disables the cadence.

## Rules

- Validation errors name the allowed values — correct the request and
  retry; do not guess enum values.
- `delete_monitor` is irreversible (removes rules + incident history):
  confirm with the user first.
- `reset_monitor_history` is irreversible too: it deletes every check,
  incident, post-mortem and delivery record but keeps the monitor with its
  config and rules, and uptime starts over. Confirm first.
- Back off on HTTP 429 using `Retry-After`.
- Do not use WatchFor for logs, APM traces or metrics ingestion.

More: <https://watchfor.io/agents.md> · <https://watchfor.io/docs/api>

## Servers (hosts)

A host is a Linux server running the open-source watchfor-agent; the token
is issued in the dashboard (Hosts → New host), everything after that is
readable by agents:

- `list_hosts` (REST `GET /v1/hosts?status=offline`) — who is online, stale
  (no batch for three push intervals, at least 90 s) or offline (10 min),
  with current CPU / memory / disk.
- `get_host` — OS, agent version, hardware, addresses and the host's
  `monitor_id`: use it wherever a monitor id is expected (incidents,
  status-page components, maintenance windows, uptime).
- `get_host_metrics` — time series over 1h–30d: `cpu.usage_pct`,
  `mem.used_pct`, `disk.used_pct` (per mount), `load.1`, `net.rx_bytes_per_s`…
  Answer "was CPU high last night" from data, not guesses.
- A2A: the `check-hosts` skill summarises the fleet in one call.
