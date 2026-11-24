---
name: watchfor-reliability-reports
description: Builds uptime, SLA and reliability reports from WatchFor (watchfor.io) monitoring data - uptime percentages, incident counts, MTTR and MTBF, downtime, response-time trends, the least reliable monitors and plain-language summaries for a period, plus the weekly and monthly report emails. Use when the user asks how reliable something was, wants an SLA or uptime report for a client or a period, a weekly ops summary, their flakiest services, or to change who receives report emails.
---

# Reliability reports

Turn monitoring history into answers: how reliable were we, what broke
most, what to fix first. Everything here is read-only except the report
email settings, so a `read` key is enough.

## How WatchFor counts

- **Uptime = confirmed critical incidents only.** A failed check that never
  became an incident doesn't count against uptime; the check success ratio
  is reported separately (reachability, not health).
- Maintenance windows are excluded; incidents marked as false positives or
  as maintenance are excluded from uptime, SLA, reports and status pages.
- Uptime `null` = nothing observed (new, reset or paused all period) - no
  data, not 100 %.

## Build the report

1. `get_report` with `period` (`7d`, `30d`) - the dashboard's report and
   the weekly email's engine: uptime, incidents, MTTR/MTBF, downtime,
   response-time trend, per-monitor rows (worst first), type-aware sections
   (certificate and domain expiry, Core Web Vitals, heartbeats, blocklists,
   MCP tool drift, hosts) and plain-language insights, always compared with
   the previous equal-length period.
   - Advanced reports (higher plans, `get_plan`): a custom `from` / `to`
     (up to 92 days) and a scope (`monitor_ids`, `tags` - e.g. one client's
     tag). On other plans those options are refused; `period` always works.
2. `get_incident_stats` with `period` (`24h`, `7d`, `30d`, `90d`) - totals
   by severity, MTTR, MTBF, the five most unstable monitors, and `counts[]`
   for charts: sort and plot by `bucket_start` (ISO); `bucket` is only a
   label without a year.
3. `get_monitor_uptime` with `monitor_id` and `period` (`1h`, `24h`, `7d`,
   `30d`, `90d`) for key monitors - uptime, check success ratio, response
   times.
4. `list_incidents` with `since` / `until` - durations and the rules that
   fired; group by monitor to find repeat offenders.
5. `get_summary` for the headline "right now" state.

## Structure the output

- **Headline:** overall uptime, incident count, longest incident - with
  the period.
- **Trend:** vs the previous period (the report already compares).
- **Offenders:** top monitors by downtime or incident count, each with its
  dominant failure mode (the rules that fired).
- **One recommendation:** the highest-leverage fix.

For a client SLA report, scope by the client's tag and state the SLA
target next to the measured uptime; don't round 99.94 % up to 99.95 %.

## History limits

Uptime and incidents are kept forever on every plan; charts and reports
cover 3 months (Free) up to 5 years; individual check results 30–180
days. A longer window is cut to what the plan keeps and the answer says
so (`meta.history` in `get_report`, `X-History-Limit-Days` /
`X-History-Earliest` over REST) - mention it instead of reporting a shorter
period as if it were the one asked for.

## Report emails

`get_report_schedules` / `set_report_schedule` (`frequency` `weekly` or
`monthly`, `enabled`, `recipients` up to 5). Enabling needs a recipient;
clearing the recipients disables the cadence. Recipients who unsubscribed
themselves are listed - don't re-add them without asking.

## Rules

- State the period with every number.
- Don't extrapolate SLA compliance beyond the window asked for.
- Prometheus/Grafana users (higher plans) can scrape
  `https://watchfor.io/api/v1/metrics` - that is for their dashboards, not
  for an agent to poll.

Docs: <https://watchfor.io/docs/reports> · <https://watchfor.io/docs/api/reports> ·
<https://watchfor.io/docs/organization/data-retention>
