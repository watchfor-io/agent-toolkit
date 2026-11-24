# Blacklist (RBL) monitors (`blacklist`)

Checks an IP or domain against DNS blocklists (RBLs) that mail servers
consult. Target: the sending IP (best) or a domain / hostname.

- `rblsText`: newline-separated RBL zones (`zen.spamhaus.org`; `#` starts
  a comment) to replace the default list.
- `resolver`: a custom public resolver for the lookups (`8.8.8.8:53`).
  Leave it empty normally: Spamhaus only answers WatchFor's own resolvers,
  so with any custom resolver its lists read refused (use a Spamhaus DQS
  key instead). A refused lookup is not a listing.

Default rules: Availability and Listed on Any RBL
(`metrics['blacklist.listed_count'] > 0`, warning). Also
`metrics['blacklist.failed_count']` - lookups that failed (not listings).

`get_monitor` → `latest` names the lists the target is on. When reporting,
separate "listed" from "lookup failed", and tell the user that delisting
is done with each list's operator, not in WatchFor.

One-off: `run_diagnostic` with `blacklist` (`watchfor-diagnostics`).
