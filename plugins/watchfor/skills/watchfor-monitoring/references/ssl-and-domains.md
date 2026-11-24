# Certificates and domains

## `ssl` - certificate and TLS

Target: `example.com` or `host:port` (`config.port` sets the port too). Checks expiry, chain validity, hostname match and TLS version;
`trackTlsGrade` adds an hourly A+ to F TLS grade on plans that include it.

- `serverName` - SNI name when it differs from the target host.
- `insecure` - accept an invalid chain (only for internal hosts the user
  knows are self-signed).
- `expiryReminderDays` - e.g. `[14, 7, 1]` re-sends an open expiry
  notification at those days left.

Default rules: Availability, SSL Expiry Warning
(`metrics['ssl.days_until_expiry'] < 14`, warning). Other metrics:
`ssl.hostname_match`, `ssl.chain_valid`, `ssl.tls_version`,
`tlsgrade.grade_score`.

Read the state from `get_monitor` → `latest`: days left, issuer, validity.
Report certificates in days left and validity, not response time.

## `rdap` - domain registration expiry

Target: the registered domain (`example.com`, not a subdomain). Reads the
registry over RDAP. Default rule: Domain Expiry
(`metrics['rdap.days_until_expiry'] < 30`, warning), which fires on one
check (no multi-location confirmation needed - it is one global fact).
`latest` carries days left, registrar and registry status.

Plans cap the number of domain-expiry monitors separately - check
`get_plan` before creating many.

## One-off checks

A certificate or domain question that doesn't need monitoring: use
`run_diagnostic` with `ssl-check`, `tls-grade` or `whois`
(`watchfor-diagnostics`).
