# HTTP and API monitors

Confirm field names with `get_monitor_types` (`{"type": "http"}` /
`{"type": "api"}`) before sending them.

## `http` - pages and endpoints

Target: a full `https://…` URL. Default rules: Availability Check
(`success == false`, critical), Unexpected Status Code
(`status_code not_in_groups ["2xx","3xx"]`, critical), Certificate chain
incomplete (`metrics['tls.chain_incomplete'] == 1`, warning) and, with
`botProtectionAsWarning` on (new monitors), Blocked by bot protection
(`metrics['http.bot_blocked'] == 1`, warning).

Useful `config`:

- `method` (`GET` default), `followRedirects` (default true),
  `requestHeaders` (`[{key, value}]`), `requestBody`, `timeoutSeconds` (1–120),
  `transportMode` (`auto` / `tcp` / `http3`), `ipVersion` (`any` / `ip4` / `ip6`).
- Auth: `authType` (`none` / `basic` / `digest` / `bearer`), `authUsername`,
  `authPassword`, `bearerToken` - write-only, see [credentials.md](credentials.md).
- **Body match (keyword monitoring):** either the dashboard keyword -
  `keywordValue` with `keywordMode` (`contains` / `not_contains`),
  `keywordPatternType` (`text` / `wildcard` / `regex`),
  `keywordCaseInsensitive` - or a raw regexp in `failIfBodyNotMatchesRegexp`
  / `failIfBodyMatchesRegexp`. A keyword is compiled into the regexp the
  check evaluates; sending both with different meanings is a 400. Setting a
  body match creates or switches on its alert rule
  (`http.body_regexp_match == 0`); removing it (`""` or `null`) switches
  the rule off.
- `expiryReminderDays` (e.g. `[14, 3]`): re-send an open certificate-expiry
  notification at those days left.
- `tlsBrowserMode` (default **true** on `http`, **false** on `api`, `mcp`,
  `websocket`, `grpc`): when the server leaves out its intermediate
  certificate, fetch it like a browser and pass the check; the gap is
  reported as `tls.chain_incomplete = 1` (a warning). `false` fails the check
  instead, as an API client would. Nothing else about trust is relaxed.
- `botProtectionAsWarning` (`http` only; **true** on new monitors unless
  `acceptedStatusCodes` accepts 403, 405 or 429; absent = false on monitors
  made before this setting existed): a check the site's bot protection answers with a
  proven challenge or block page (status below 500) opens the warning
  "Blocked by bot protection" (Degraded, no downtime) instead of a critical
  status incident; the status and body-match rules skip that check. A 5xx,
  a timeout or a 403 without the protection's marker stay outages. That
  warning rule can't be switched off while the setting is on - set the
  setting to `false` instead. Tell the user that allowlisting the probes is
  what lets the monitor see the site itself.

Metrics for extra rules: `response_time` (ms, network-distance - can be
judged per region, see [alert-rules.md](alert-rules.md)), `status_code`,
`ssl_expiry` (days), `http.body_regexp_match`, `metrics['http.bot_blocked']`
and `metrics['http.bot_status_code']`.

Example:

```json
{
  "type": "http",
  "name": "Shop homepage",
  "target": "https://shop.example.com",
  "interval": 60,
  "config": { "keywordValue": "Add to cart", "keywordMode": "contains" }
}
```

## `api` - JSON APIs with assertions

Target: the endpoint URL. Same request fields as `http`, plus:

- `assertions` - up to 50 of `{ source, property, operator, value }`.
  `source`: `status_code`, `response_time_ms`, `header`, `json_body`,
  `body_text`; `property` is the header name or a JSONPath (else `""`);
  `operator`: `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `contains`,
  `not_contains`, `in`, `not_in`, `exists`, `not_exists`, `regex`; `value`
  is a string.
- `extractions` - up to 20 `{ name, path }` JSONPath values recorded with
  each check.

Default rules: Availability, HTTP Status Evaluation, Assertions Failed
(`metrics['api.assertions_failed'] > 0`), SSL Expiry Warning (< 30 days).

```json
{
  "type": "api",
  "name": "Orders API health",
  "target": "https://api.example.com/health",
  "config": {
    "assertions": [
      { "source": "status_code", "property": "", "operator": "eq", "value": "200" },
      { "source": "json_body", "property": "$.status", "operator": "eq", "value": "ok" }
    ]
  }
}
```

## Choosing between them

`http` for "is the page up and does it contain X"; `api` when the response
must be checked field by field. For a multi-step user flow in a browser use
a Playwright browser check (`watchfor-browser-checks`).

Before saving, `run_diagnostic` with `api-tester` or `http-headers` shows
what the endpoint answers right now from the probe fleet
(`watchfor-diagnostics`).
