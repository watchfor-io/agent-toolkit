# Network monitors

All take `timeoutSeconds` and `ipVersion` (`any` = IPv4 first, IPv6
fallback; `ip4`; `ip6`). Metrics marked network-distance below can have
per-region rules ([alert-rules.md](alert-rules.md)).

## `tcp` - is a port open

Target `host:port`. Optional `tls` (handshake after connect), `query` (text
sent after connecting; escapes `\r \n \t \\ \xHH`) or `queryBase64`, and
`expectMatchRegexp` (the reply must match; drives Response Must Match).
Default rules: Availability, Slow TCP Connect
(`metrics['tcp.connect_time_ms'] > 1000`, warning). Network-distance:
`tcp_connect`, `metrics['tcp.tls_handshake_time_ms']`.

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
