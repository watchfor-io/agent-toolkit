---
name: watchfor-alert-routing
description: Explains and changes who gets alerted by WatchFor (watchfor.io) - notification channels (email, Slack, Discord, Telegram, Microsoft Teams, PagerDuty, Opsgenie, webhooks and more), contacts and contact groups, the on-call schedule and whether the person on call can be paged, and the delivery history of every notification. Use when the user asks who gets paged, why an alert didn't arrive, wants to add or remove a person from alerts, route a monitor to a team, or check who is on call.
---

# Alert routing and on-call

How an alert travels: a monitor's alert rule fires → the incident goes to
the monitor's **contact groups** (`config.notificationGroupIds`, default:
the organization's default group) → every **notification channel** routed
to one of those groups delivers it, if its severity filter takes that
severity → **escalation policies** page the person **on call** until
someone acknowledges.

## Answer "who gets alerted for X?"

1. `get_monitor` → `config.notificationGroupIds` and
   `has_notification_route`. `false` = an incident would reach nobody (no
   group, an empty group, no enabled channel, or channels that take
   warnings only; an escalation policy counts as a route).
2. `get_contact_group` for each group - its members.
3. `list_notification_channels` - type, enabled, severity filter and the
   contact groups routed to each (secrets redacted).
4. `get_on_call` - who is on call now and until when, who is next,
   overrides, and `reachable`: whether that person has a personal paging
   method. Being on the schedule isn't enough.

## "Why didn't the alert arrive?"

1. `list_notifications` with `monitor_id` or `incident_id` - each attempt
   with channel and status: `sent`, `failed` (the channel answered with an
   error - wrong webhook, revoked token), `silenced` (the monitor was muted
   or inside a maintenance window, so nothing was sent).
2. No attempt at all → step 1 above (no route), or the incident never
   opened (Degraded only - see `watchfor-monitoring`'s alert-rules reference).
3. `list_activity` for recent changes to channels, groups or the monitor.

## Change routing (write scope)

- People: `create_contact` (`name`, `email`, optional `phone`,
  `group_ids`), `update_contact`, `delete_contact`; `list_contacts`,
  `get_contact`.
- Groups: `create_contact_group` (`name`, optional `contact_ids`),
  `update_contact_group`, `delete_contact_group`; `list_contact_groups`.
  `contact_ids` / `group_ids` **replace the whole list** (`[]` empties it,
  omitted keeps it). The default group can't be deleted; a group still used
  by monitors, rules or channels is a conflict - move them first.
- A monitor's groups: `update_monitor` with `config.notificationGroupIds`
  (applies to all its rules; `[]` = nobody is notified - confirm with the
  user). An id that isn't one of the organization's groups is refused by
  name and nothing is saved.
- Deleting a contact or group is irreversible - confirm first.

## Not available as tools

There is no tool for these; say where they are done.

- **REST API or dashboard:** creating, editing, deleting or test-sending
  notification channels (`/docs/api/notification-channels`); on-call
  schedules, overrides and escalation policies, and linking a policy to
  a contact group (`/docs/api/on-call`). In the dashboard: Alerting →
  Channels & contacts, Alerting → On-call.
- **Dashboard only:** muting a monitor's alerts; personal paging methods
  (each person under My notifications).

Sixteen channel types are available: email, Slack, Discord, Telegram,
Microsoft Teams, Google Chat, Mattermost, Rocket.Chat, ntfy, Gotify,
Pushover, Pushbullet, PagerDuty, Opsgenie, webhooks and Zapier.

Docs: <https://watchfor.io/docs/notifications> ·
<https://watchfor.io/docs/alerting/on-call> · <https://watchfor.io/docs/api/contacts>
