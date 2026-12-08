---
name: watchfor-maintenance
description: Plans downtime and releases in WatchFor (watchfor.io) so nobody is paged and uptime stays honest - maintenance windows (one-off or recurring, by monitor or tag), pausing and resuming monitors, release markers for MCP server deploys, and accepting a page-integrity baseline after a website deploy. Use when the user is about to deploy, migrate or reboot something, asks to silence or snooze alerts, wants to know whether maintenance is running now, or needs to accept an intended change after a release.
---

# Maintenance and releases

Prefer a maintenance window over pausing: checks keep running (you still
see what happened), alerts are suppressed and the time is excluded from
uptime and SLA. Pausing stops checking altogether.

## Maintenance windows

- `create_maintenance_window` (write scope): `name`, `starts_at` (ISO 8601),
  `duration_minutes` (5–43200), and `monitor_ids` and/or `monitor_tags`
  (tags also cover monitors tagged later). Optional `timezone` (IANA, used
  for recurring starts), `recurrence` (`once`, `daily`, `weekly`,
  `monthly`) with `recurrence_until`, `suppress_alerts`,
  `mark_maintenance`, `exclude_from_sla` (all default true).
- `list_maintenance_windows` with `state=active` ("is anything muted right
  now?") or `state=upcoming`; rows carry `state` and `next_run_at`.
- `complete_maintenance_window` (write scope) - ends a RUNNING window now,
  once the work is done: alerts resume at once and the uptime exclusion
  stops now instead of at the planned end; the window stays on record.
  A recurring window ends only the current run. A window that is not
  running (planned for later, switched off, already over) is refused and
  nothing changes. REST: `POST /api/v1/maintenance-windows/{id}/complete`.
- `delete_maintenance_window` - cancels it: future occurrences are removed
  and active silences lifted. Use it for a window created with the wrong
  time, not to end one that ran (that loses the record).
- Editing an existing window (time, duration, monitors, `enabled: false`)
  is REST-only: `PATCH /api/v1/maintenance-windows/{id}`. Time zone,
  recurrence and the maintenance badge can't be changed after creation -
  delete and recreate. Start now, extend and publishing the window to
  status pages are dashboard-only.
- Plans cap upcoming + active windows (`get_plan`); ended windows don't
  count. A monitor still down when the window ends notifies within about a
  minute.

Deploy pipelines: create the window right before the deploy with an
`Idempotency-Key` (REST) so a retried CI job doesn't open two, and end it
with `complete_maintenance_window` when the deploy finishes - otherwise
alerts stay muted until the planned end.

```json
{ "name": "Deploy v2.14", "starts_at": "2026-12-01T22:00:00Z", "duration_minutes": 30, "monitor_tags": ["prod"] }
```

## Pause and resume

`set_monitor_paused` with `paused: true` / `false` - idempotent. Pausing
closes open incidents; resuming queues one immediate check (at most one per
monitor per 10 minutes). A browser check: test its saved script first
(`watchfor-browser-checks`, "Resume a paused check"). Many monitors at once:
`watchfor-bulk-operations`.
Use pause for monitors being decommissioned or reworked, not for a
30-minute deploy.

## MCP server releases (release marker)

Before deploying a release that adds, removes or rewords tools on a
monitored MCP server: `set_expected_change_window` with `monitor_id` and
`window_minutes` (1–60, default 15; owner/admin; REST
`POST /api/v1/monitors/{id}/expected-change?window=30`). Pick a window
longer than the rollout plus one check from each location. Drift inside it
opens no incident and is recorded as "Expected - release marker"; downtime
still pages. At most 12 markers per hour per monitor. Forgot the marker?
`accept_expected_change` on the drift incident after the user confirms
(`watchfor-incident-response`).

## Website releases (page integrity)

After an intended deploy, the integrity monitor will see changed scripts or
content. `accept_integrity_baseline` with `fresh: true` checks the pages
first and accepts that check (without `fresh` the pre-release state would
become the baseline); `pages` limits it to some pages. `status: "pending"`
= still checking, it finishes on its own. `get_integrity_baseline` shows
when each page was last accepted and, in `fresh_accept`, how the latest
fresh accept ended (`pending`, `accepted`, `expired`, `failed`). Open
integrity incidents resolve once nothing else differs.

Never accept unreviewed security findings (new script source, changed
third-party code, new form target) without the user's explicit
confirmation - that would make an injected script the new normal.

## After the fact

An incident caused by planned work that had no window: once resolved,
REST `POST /api/v1/incidents/{id}/mark-maintenance` excludes it from
uptime/SLA; a false alarm is `set_incident_uptime_exclusion`
(`watchfor-incident-response`).

Docs: <https://watchfor.io/docs/monitors/maintenance> ·
<https://watchfor.io/docs/api/maintenance-windows>
