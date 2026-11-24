# DNS monitors (`dns`)

Target: a domain or IP. Resolves one record type every check and can
assert the answer.

- `queryType`: `A` (default), `AAAA`, `CNAME`, `MX`, `NS`, `TXT`, `SOA`,
  `SRV`, `PTR`, `CAA`.
- `resolver`: a public IP, optionally with port (`1.1.1.1:53`,
  `[2606:4700:4700::1111]:53`). Hostnames and private addresses are refused;
  empty = the prober's resolver.
- `expectedValues` + `matchMode` (`any_exact` default, `any_regex`,
  `any_contains`, `none_contains`) drive the Expected DNS Records rule
  (`metrics['dns.expected_match']`). Values are addresses for A/AAAA, hosts
  for NS/MX, the value for TXT/CNAME/PTR/CAA, the target host for SRV.
- `captureRecords` stores the answers with each check.

Default rules: Availability, Slow DNS Lookup
(`metrics['dns.check_time_ms'] > 1000`, warning). `dns_time` is a
network-distance metric (per-region rules allowed, see
[alert-rules.md](alert-rules.md)).

Hijack / unexpected change alert, e.g. the apex must point at one IP:

```json
{
  "type": "dns",
  "name": "example.com A record",
  "target": "example.com",
  "config": { "queryType": "A", "expectedValues": ["203.0.113.10"], "matchMode": "any_exact" }
}
```

"Has my DNS change propagated?" is a one-off question: `run_diagnostic`
with `dns-propagation`; "is my DNS set up well?" is `dns-health`
(`watchfor-diagnostics`).
