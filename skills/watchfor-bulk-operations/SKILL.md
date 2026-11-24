---
name: watchfor-bulk-operations
description: Performs bulk changes and cleanup across many WatchFor (watchfor.io) monitors - find monitors by type, status, tag or name, pause, resume or delete up to 100 at once, batch up to 20 API calls in one request, reset a monitor's history, and audit for duplicates, paused monitors, monitors nobody is alerted for and plan limits. Use when the user wants to change, tag-target, pause or remove many monitors, clean up or audit their monitoring, or prepare for a plan change.
---

# Bulk operations and cleanup

Bulk changes are where agents do damage fastest. Always: find → show the
exact list → get an explicit yes → act → report what happened (including
what was skipped).

## Find the set

`list_monitors` (cursor-paginated, `limit` up to 100; follow
`next_cursor` while `has_more`) with filters:

- `type` (e.g. `http`), `status` (`up`, `down`, `degraded`, `paused`,
  `unknown`), `tag`, `q` (case-insensitive substring of name or target).
- `get_monitor` for details a slim row doesn't carry (`config`,
  `has_notification_route`, `alerts_muted`).

## Act on many

- **Pause / resume / delete up to 100** - REST
  `POST /api/v1/monitors/bulk` with `{ "action": "pause" | "resume" |
  "delete", "ids": [...] }`. Unknown or other organizations' ids come back
  in `skipped`. A resume queues an immediate check for the first 20 per
  minute (`checks_queued`); the rest wait for their next scheduled check.
  Send an `Idempotency-Key`.
- **One by one over MCP** - `set_monitor_paused`, `update_monitor`,
  `delete_monitor`. Fine for a handful; mind the per-plan request budget
  (429 → wait `Retry-After`).
- **Mixed changes in one round trip** - REST `POST /api/v1/batch` with up
  to 20 `{ method, path, body }` operations against `/api/v1`; each runs
  with the same credential and counts against the request budget; the
  answer is a parallel array of `{ status, body }`. Check every status -
  one failure doesn't roll back the others.
- **Maintenance for a group** - a window on a tag covers every tagged
  monitor, including ones tagged later (`watchfor-maintenance`). Bulk tag
  edits are dashboard-only.

## Destructive actions

- `delete_monitor` / bulk `delete` is **irreversible**: alert rules,
  incident history and check results go with it. Confirm the list with the
  user unless they explicitly asked for exactly these deletions.
- `reset_monitor_history` is irreversible too: every check, incident,
  post-mortem and delivery record is deleted, the monitor and its rules
  stay, uptime starts over. Use it only when the user wants a clean slate
  (e.g. after a long misconfiguration) and has confirmed.
- Prefer pausing over deleting when the user is unsure.

## Cleanup audit

Report findings, then let the user choose what to change:

| Look for | How |
| --- | --- |
| Duplicates (same type and target) | `list_monitors`, group by `type` + `target` |
| Paused for a long time | `list_monitors` `status=paused` |
| Nobody would be alerted | `get_monitor` → `has_notification_route: false`; `get_summary` lists these as attention items |
| Never-firing or always-firing rules | `list_alert_rules`, `get_incident_stats` most unstable monitors |
| Near plan limits | `get_plan` usage vs limits (`-1` = unlimited, `0` = off) |
| Expiring certificates and domains | `get_summary` (ten soonest) |

Before a downgrade, compare usage with the target plan's limits and list
what would no longer fit (monitors per type, browser checks, regions,
status pages); the user decides what to remove.

Docs: <https://watchfor.io/docs/api/monitors> · <https://watchfor.io/docs/api/errors>
