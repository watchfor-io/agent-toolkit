# Reading the evidence

## What the failing checks say

| Pattern in `get_monitor_checks` / `get_check_details` | Usually means |
| --- | --- |
| Every location fails the same way (5xx, connection refused) | The service itself is down or erroring - look at the app, its last deploy (`list_activity`) |
| Timeouts from every location | Overloaded or hung service, firewall dropping traffic, or an upstream dependency |
| One region fails, others pass | Network path, regional CDN edge, geo-blocking or a regional DNS answer - not an outage for everyone |
| DNS errors (NXDOMAIN, SERVFAIL) | Expired domain, broken delegation, a DNS change - check `run_diagnostic` `dns-propagation` / `dns-health` / `whois` |
| TLS errors (expired, hostname mismatch, bad chain) | Certificate renewal failed or the wrong certificate is served - `ssl-check` / `tls-grade` |
| 4xx after a release (404, 401, 403) | Changed route, auth or WAF rule - not an infrastructure outage |
| Status OK but keyword/assertion failed | The page renders an error or different content - read `get_check_details` |
| Latency rule fired, checks succeed | Slow, not down: compare regions; a far-away location may need its own per-region rule |

## Is it us or the network?

1. Compare locations in the failing checks: all regions → the target;
   one region → the path.
2. `diagnose_target` on the target: DNS, propagation, TLS, headers and
   ping from up to 3 regions in one call.
3. `run_diagnostic` `traceroute` from a failing location vs a passing one
   shows where loss or latency starts.
4. WatchFor's own platform status: <https://status.watchfor.io>
   (`/status.json`) - tells "WatchFor is down" apart from "the target is
   down".

## Lining up with changes

- `list_activity` (`since` / `until` around the start) - monitor, rule,
  channel and maintenance changes, by person or API key.
- MCP monitors: a Tool Inventory Changed incident carries the tool diff.
- Page integrity incidents name the new script source, form target or
  header that changed - a security event until the user says it was theirs.

## Wording

Say how sure you are ("every location returns 503 since 14:02 UTC - the
service is failing" vs "two of eight locations time out - likely a network
path issue near Singapore"). Don't report a Degraded monitor as an outage.
