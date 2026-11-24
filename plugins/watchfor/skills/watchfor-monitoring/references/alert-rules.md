# Alert rules

## Contents

- Rule shape
- Confirmation: how many failures before an incident
- Severity and notifications
- Per-region rules for network-distance metrics
- Suggested thresholds
- Why didn't it alert / why so noisy

## Rule shape

A rule is one condition on one monitor: `metric`, `operator`, `value`,
`severity` (`critical` default, or `warning`), plus optional
`failure_threshold`, `min_failed_probes`, `durationWindow` and a contact
group. Take `metric` strings only from `get_monitor_types` (by type) or
`get_monitor` → `available_metrics`; operators must fit the value type
(`>`, `<`, `>=`, `<=`, `==`, `!=`; `in_groups` / `not_in_groups` for status
codes). One rule per metric per severity per region scope - a duplicate is
409; change the existing one with `update_alert_rule`.

Every new monitor gets the type's default rules (system rules). They can be
tuned and disabled (`update_alert_rule` `enabled: false`) but not deleted
(403), and what they watch is fixed (the Up/Down rule's condition, a
default's metric: 400) - for another metric, create a custom rule. Custom
rules can be deleted with `delete_alert_rule`. `list_alert_rules` gives the
rule ids.

`create_alert_rule` and `update_alert_rule` answer with `warnings` when a
saved rule can't fire as the monitor is set up today (a region the monitor
isn't checked from, a setting that is off). Relay them.

## Confirmation

- `failure_threshold` - consecutive failing checks before the rule fires
  (1–100). Without one, a rule follows the monitor's
  `config.confirmationThreshold`; with none set, the count the Alerting tab
  gives it: a network-distance rule 3, a card with its own count that count
  (Domain Expiry, certificate expiry, RBL listing: 1), any other rule the
  type's default (3 on most types; heartbeat 1; browser checks and page
  integrity 2).
- Failures also trigger accelerated re-checks from other locations, which
  is what makes a **Down** confirmed rather than one bad network path.
- `min_failed_probes` - locations that must fail in the same evaluation
  (default 1, never more than the monitor's locations).
- `config.confirmationThreshold`, `durationWindow` and
  `notificationGroupIds` on the monitor apply to every rule of the monitor,
  rules created later included; `null` resets each rule to its own default.

## Severity and notifications

Each notification channel has a severity filter: a warning reaches only
the channels that take warnings.
`config.repeatIntervalSeconds` (3600–86400) re-sends while an incident
stays open. Where alerts go is the monitor's contact groups - see
`watchfor-alert-routing`, and check `has_notification_route` on the
monitor.

## Per-region rules (network-distance metrics only)

Network-distance metrics - latency, packet loss and jitter, marked
`region_scoped: true` in `get_monitor_types` and `available_metrics`
(e.g. HTTP `response_time`, DNS `dns_time`, game
`metrics['game.query_rtt_ms']`) - accept `regions` on
`create_alert_rule` / `update_alert_rule`: `europe`, `north-america`,
`south-america`, `asia`, `middle-east`, `africa`, `oceania`.

- A network-distance rule with `regions` (a region_scoped metric) is
  judged only from checks made in those regions, and its confirmation
  re-checks run only from the monitor's locations there.
- A region rule takes over from the all-regions rule of the same metric and
  severity: "Europe > 100 ms" next to "all other regions > 300 ms". A region
  no enabled rule of a severity covers is never alerted at that severity.
- On update, `null` or `[]` for `regions` resets a network-distance
  (region_scoped) rule to all regions.
- Every rule that is not network-distance (not region_scoped) - Offline
  (`success`) first - is judged from every region; sending `regions` there
  is a 400.

## Suggested thresholds

Don't invent latency, loss or jitter numbers: `get_suggested_thresholds`
(REST `GET /api/v1/monitors/{id}/suggested-thresholds`, read-only) with
`metric` = a region_scoped metric of the monitor, or `latency` /
`packet_loss` / `jitter`. It returns warning and critical per region from
the monitor's own history (p95 / p99 over up to 7 days; `method` spells
out the formula), which region the all-regions values come from, and which
regions need their own. `ready: false` until a region has enough checks.
Packet loss moves one packet at a time (`packets_per_check`; 5 packets =
20 % steps) - never set a loss threshold below one packet. Show the values,
then create the rules the user accepts (`create_alert_rule`, or
`update_alert_rule` for a rule that exists; a region's own network-distance
rule takes `regions`).

## Why didn't it alert / why so noisy

1. `get_monitor`: is it paused, muted (`alerts_muted`), in maintenance, or
   with `has_notification_route: false`?
2. `list_alert_rules`: is the rule enabled, what are its threshold,
   `failure_threshold` and regions; did a `warnings` say it can't fire?
3. `get_monitor_checks` with `success=false`: did failures come from one
   location only (Degraded, no incident by design)?
4. `list_notifications`: was a notification sent, failed or silenced?

Noisy: raise `failure_threshold` or `durationWindow`, use per-region rules
for far-away locations, or apply suggested thresholds - don't just disable
the rule.
