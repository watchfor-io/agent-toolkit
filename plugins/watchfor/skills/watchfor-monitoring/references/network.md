# Network monitors

All take `ipVersion` (`any` = IPv4 first, IPv6 fallback; `ip4`; `ip6`) and,
except `ports` and `grpc`, `timeoutSeconds`. Metrics marked network-distance below can have
per-region rules ([alert-rules.md](alert-rules.md)).

## `tcp` - is a port open

Target `host:port`. Optional `tls` (handshake after connect), `query` (text
sent after connecting; escapes `\r \n \t \\ \xHH`) or `queryBase64`, and
`expectMatchRegexp` (the reply must match; drives Response Must Match).
Default rules: Availability, Slow TCP Connect
(`metrics['tcp.connect_time_ms'] > 1000`, warning). Network-distance:
`tcp_connect`, `metrics['tcp.tls_handshake_time_ms']`.

## `ports` - a host's port policy

One host, many TCP ports, expected state per port. Use it when the question
is "which ports does this host expose", and `tcp` when one service's connect
time or reply matters.

Target: domain or IP **without a port** (`host:port` or a URL is refused
with the host to send). Config:

- `open` - ports that must be open; `closed` - ports that must be closed.
  Text (`"22, 80, 443"`, `"8000-8100"`) or a list. At least one port in
  one of them. A port in both lists must be open: `closed: "1-100"` with
  `open: "22, 80"` means only 22 and 80 may answer in 1-100.
- `banners` (default `true`) - read the first line an open port sends;
  nothing is sent to the port.
- `timeout_s` 1-5 (default 3) - per connection. This type has no
  `timeoutSeconds`.
- `authorized: true` - **required**. It states that the user owns the host
  or has permission to check its ports. Never set it on your own
  initiative: ask the user in plain words, and send `true` only after they
  confirm. Ask again when `target` changes (the update needs it in the same
  request); a clone does not inherit it. The confirmation is recorded in
  the Activity Log.

Leave `locations` out: WatchFor places the check on its own network, and
ids that are sent are replaced. Interval: 300 seconds at the fastest.
Plans: `get_plan` `limits.max_ports_per_monitor` is the distinct ports of
both lists together (every port of a range counts); `0` = no Port monitors
in the plan; over the limit the create is refused with both numbers. One
Port monitor counts as one monitor.

Per port the check reports open, closed (refused) or filtered (no answer).
A must-be-closed port passes when closed or filtered; a must-be-open port
is tried twice within a check. Default rules: Availability (the check could
not run, e.g. the hostname did not resolve), Required port not open
(`metrics['ports.missing_open'] >= 1`, critical, three checks in a row),
Forbidden port open (`metrics['ports.unexpected_open'] >= 1`, critical,
fires on one check). Optional: Host not responding
(`metrics['ports.host_responded'] == 0`, warning) - suggest it when the
policy has no must-be-open port, because a host that is down passes a
closed-only policy. `latest`: `checked`, `open`, `missing_open[]`,
`unexpected_open[]` (all `null` when the check did not run - never report
that as "nothing differs"). TCP only: a UDP service needs `udp`. It checks
the listed ports and nothing else: it does not discover ports, identify
software or test for vulnerabilities. For one port once, without a
monitor, use `run_diagnostic` `port-checker`.

## `grpc` - a gRPC endpoint: health check or one unary call

Target `host:port` **without a scheme** (`grpc.example.com:443`; IPv6 as
`[2001:db8::1]:443`). A scheme or a path is refused with what to send. TLS
is `tls` (default `true`; `false` = plaintext HTTP/2). Runs from the
locations you pick, on every plan, as one monitor.

Pick the mode by what the user can tell you:

- `mode: "health"` (default) - `grpc.health.v1.Health/Check`. Use it
  whenever the server registers the standard health service, and when you
  know nothing about its methods. `service` = the service name to ask about
  (`""` or left out = the server as a whole; exact match). `expect_health`
  `SERVING` (default), `NOT_SERVING` or `any`. Needs no reflection.
- `mode: "call"` - one unary call to `method` (`package.Service/Method`,
  required) with `request_json` (one JSON object, default `"{}"`) and
  `assertions` (`[{ path, op, value }]`, at most 50; ops `eq`, `ne`,
  `contains`, `exists`, `gt`, `lt`, `regex`; no `value` for `exists`). Use
  it when the user wants a real answer checked ("GetStatus returns ok").
  **Needs server reflection** (`grpc.reflection.v1` or `v1alpha`): without
  it the check fails with `reflection_unavailable`; there is no `.proto`
  upload. Unary only - streaming methods are refused.

Assertion paths are gjson-style dot paths on the reply as JSON:
`$.status`, `$.items.0.name` (an index is `.0`, never `[0]`). The reply uses
**camelCase** field names (`orderId`, not `order_id`) and includes default
values. A failed assertion raises `metrics['grpc.assertions_failed']`; it
does not fail the check.

`accept_codes` - the status code names that count as fine; default
`["OK"]`. `["UNAUTHENTICATED"]` monitors an endpoint that must refuse an
anonymous call (proves it is up and still asks for credentials, without
a token). Only a status the gRPC server sent can be accepted: one
synthesised from a proxy's HTTP answer (`latest.status_source: "http"`,
`http_status` set) or the check's own deadline (`"client"`) never is. Never
widen `accept_codes` to make a failing monitor green - report the code and
where it came from.

Secrets - ask with `ask_choice` text kind `"secret"` and send the
`{{secret:…}}` placeholder, never the value:

- `client_key` (PEM, no passphrase) - with `client_cert_pem` for mutual
  TLS; one without the other is refused.
- `metadata` rows `{ key, value, secret: true }` - a token goes here, e.g.
  `{ "key": "authorization", "value": "{{secret:…}}", "secret": true }`.
  Keys lower case; `grpc-*` and `content-type` are reserved; at most 32.
  `secret` left out follows the key's name.

Both are stored encrypted and read back as `"[redacted]"`; leave them out of
an update to keep them. A changed target, TLS turned off or
`tls_skip_verify` turned on needs them again in the same request.

Other options: `timeout_s` 1-30 (default 10; this type has no
`timeoutSeconds`), `server_name` (SNI / certificate name), `authority`
(`:authority`), `ca_pem` (private CA, not a secret), `tls_skip_verify`
(expiry is still read). TLS-only options with `tls: false` are refused.
`track_services: true` lists services through reflection on every check;
the first successful check records `services_baseline` (read-only - never
send it), and a changed list raises Service list changed until an owner or
admin accepts the new list on the monitor page.

Default rules follow the settings: Availability (`success == false`:
DNS, connect, TLS, no HTTP/2, not gRPC, deadline, or a code not accepted),
Service not serving (`metrics['grpc.health_ok'] == 0`, health mode),
Assertion failed (`metrics['grpc.assertions_failed'] >= 1`, call mode),
Certificate expiring (`metrics['grpc.ssl_days_until_expiry'] < 14`, with
TLS), Service list changed (`metrics['grpc.services_changed'] >= 1`, with
`track_services`). Optional: Slow response
(`metrics['grpc.rpc_time_ms'] > 1000`). `latest`: `status_code`,
`status_name`, `status_source`, `status_accepted`, `http_status`,
`health_status`, `assertions_failed`, `services_changed`, `rpc_time_ms`,
`cert_days_left`. gRPC-Web and Connect endpoints are not checked (a
Connect unary call is a plain HTTP POST with a JSON body, which an `api`
monitor can send). For one endpoint once, without
a monitor, use `run_diagnostic` `grpc-health-check`.

## `udp` - does a UDP service answer

Target `host:port`. Needs `query` (sent as-is, no escapes) or
`queryBase64`; `expectMatchRegexp` checks the reply. `packetLoss` (on for
new monitors) sends a short train per check - `packetCount` 3–10
(default 5), `packetSpacingMs` - and reports packet loss, round trip and
jitter; the check is up when any packet is answered. Network-distance:
`metrics['udp.first_byte_time_ms']`, `metrics['udp.packet_loss_percent']`,
`metrics['udp.jitter_ms']`. Packet loss moves in steps of one packet
(5 packets = 20 % steps): never set a loss threshold below one packet's
worth.

## `icmp` - ping

Target domain or IP. `count` 1–10 pings per check, `packetSize` 0–1472.
Metrics: `success`, `packet_loss`, `ping_avg` (both network-distance).
Many hosts drop ICMP; if every location fails, try `tcp` on a known port
before calling it down.

## `mtr` - path analysis

Target domain or IP. `protocol` `icmp` (default) / `udp` / `tcp` (+ `port`),
`maxHops` (default 30). Default rules: Availability, Destination
Unreachable (`metrics['mtr.destination_reached'] == 0`, fires on one
check). Useful for "where does the loss start" questions over time; for a
one-off path use `run_diagnostic` `traceroute`.

## `ntp` - time servers

Target domain, IP or `host:port`. Default rules: Clock Offset Too High
(`metrics['ntp.offset_abs_ms'] > 100`), Server Not Synchronized. Optional
`maxAbsOffsetMs` / `requireSynced` fail the check itself.
