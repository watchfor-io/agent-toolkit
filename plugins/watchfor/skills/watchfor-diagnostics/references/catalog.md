# The 30 live checks

Always confirm options with `list_diagnostics` - it carries the exact JSON
Schema per check and the remaining allowance. Graded checks return an
A+…F `grade`.

| Slug | Answers | Target | Options | Graded |
| --- | --- | --- | --- | --- |
| `smart-audit` | Everything at once for a site: domain expiry, HTTPS/TLS, DNS records and email anti-spoofing, as one scored report. | URL or domain (e.g. https://example.com) | - | yes |
| `cwv-check` | How fast does this page feel to a real browser — LCP, CLS, TBT and the Lighthouse performance score? | Page URL to audit (e.g. https://example.com) | `preset` (`desktop` / `mobile`) | yes |
| `dns-lookup` | What does DNS return for this name right now — A/AAAA/MX/TXT/NS/CNAME/SOA/CAA/SRV and more, optionally from a specific resolver? | Domain, IPv4 or IPv6 to resolve | `recordType`, `resolver` |  |
| `dns-propagation` | Has a DNS change propagated yet — what does every one of our probe locations see for this record? | Domain, IPv4 or IPv6 to resolve everywhere | `recordType`, `resolver`, `resolverMode` |  |
| `dns-health` | Is this domain's DNS set up well — at least two nameservers on separate networks, no lame delegation, parent and zone agreeing, SOA serials in sync, DNSSEC valid, CAA published — as an A+…F grade? Add propagation:true to also grade whether every probe location sees the same answer. | Domain name (e.g. example.com) | `propagation`, `recordType` | yes |
| `whois` | Who owns this domain, when does it expire, which registrar and nameservers does the registry list (live RDAP, cache bypassed)? | Domain name (e.g. example.com) | - |  |
| `ping` | Is this host reachable by ICMP from a given location, and what is the round-trip time and packet loss? | Hostname, IPv4 or IPv6 | `count` (1–20) |  |
| `traceroute` | Which network path do packets take to this host from a given location, and where do latency or loss appear? | Hostname, IPv4 or IPv6 | `count` (1–10) |  |
| `port-checker` | Is this TCP port open from a given location, and what banner does the service send? | Hostname, IPv4 or IPv6 (the port is a separate field) | `port` (required), `readBanner` |  |
| `blacklist` | Is this IP or host listed on the major DNS blocklists (RBLs) that mail servers consult? | IP address, or a hostname the prober resolves first | `resolver` |  |
| `ssl-check` | What certificate does this host serve — issuer, subject/SAN names, validity dates and days until expiry? | Hostname, IPv4 or IPv6 | `port`, `serverName` |  |
| `tls-grade` | How good is this host's TLS configuration — an A+…F grade with the protocol versions, cipher suites and weaknesses behind it? | Hostname, IPv4 or IPv6 | `port`, `serverName` | yes |
| `mcp-check` | Is this Model Context Protocol endpoint alive and spec-compliant — protocol version, capabilities and the tools it advertises? | MCP endpoint URL (e.g. https://mcp.example.com/mcp) | - | yes |
| `http-headers` | What does this URL actually return right now — status code, redirect chain, response headers and timing? | http(s) URL (e.g. https://example.com) | `method` (`GET` / `HEAD`), `followRedirects` | yes |
| `php-version-checker` | Which PHP version does this site announce (X-Powered-By, Server), is it vulnerable to php2shell (CVE-2026-109618/109619) or other known CVEs, and is its branch past end of life — graded A+…F? | http(s) URL or bare domain (bare domains become https://) | - | yes |
| `software-exposure-checker` | Which software versions does this page reveal in its headers and HTML — web server, PHP, CMS, JavaScript libraries — and which are outdated, past end of life or have known CVEs, graded A+…F? | http(s) URL or bare domain (bare domains become https://) | - | yes |
| `api-tester` | What does this API endpoint answer to a full request (method, headers, body) — status, headers and the complete response body? | http(s) endpoint URL (e.g. https://api.example.com/health) | `method`, `headers`, `body` |  |
| `cdn-check` | Which CDN serves this URL, which edge answers in each region, is it actually being cached, and where is delivery going wrong? | URL to analyse (e.g. example.com or https://example.com/static/app.js) | - | yes |
| `sitemap-check` | Does this domain publish a valid sitemap, is it reachable from robots.txt, and do its URLs resolve? | Domain name (e.g. example.com) | - |  |
| `indexability-check` | Can Googlebot and Bingbot index this page, and if not, why — the robots.txt rule that matched (line and user-agent group) and robots.txt's HTTP status, noindex in the robots meta tag or the X-Robots-Tag header (bot-specific ones too), the status code and redirect chain, where the canonical points (HTML and Link header), title, meta description, H1, hreflang, structured-data types and whether the sitemap lists the page? | http(s) page URL or bare domain (bare domains become https://) | - |  |
| `brotli-check` | Does this domain serve Brotli, gzip and zstd, how many bytes does each save on the page and its own CSS/JS, and is a compression sent to a client that never asked? | Domain name (e.g. example.com) | - |  |
| `redirect-chain` | Where does this URL end up — every redirect hop with its status code and Location, the final URL, and whether the chain is longer, slower or less secure than it should be? | http(s) URL (e.g. http://example.com) | `maxHops` (1–10) |  |
| `websocket-test` | Can a WebSocket be opened to this URL — handshake time, the server's IP, a ping/pong round-trip, and does it answer a message with the expected reply? | ws:// or wss:// URL (http(s):// is upgraded to the socket scheme) | `sendMessage`, `expectPattern` |  |
| `smtp-test` | Does this mail server accept connections — its banner, whether STARTTLS is offered, whether reverse DNS matches, and whether it relays mail for strangers? | Mail server hostname or IP (the port is a separate field) | `port` (25/465/587), `checkOpenRelay`, `checkPtr` |  |
| `mail-server-check` | How secure are this domain's mail servers — an A+…F grade per service (inbound MX, SMTP submission, IMAP, POP3) for TLS, certificates, STARTTLS, plain-text login, open relay, MTA-STS, TLS-RPT and DANE, checked from three regions? | Domain (example.com), mail host, or host:port with a mail port (25, 465, 587, 143, 993, 110, 995) | `services` (`smtp`, `imap`, `pop3`) | yes |
| `ntp-test` | Does this NTP server answer, and what stratum, clock offset, round-trip delay and leap indicator does it report per sample? | NTP server hostname or IP (e.g. pool.ntp.org) | `port`, `count` (1–5) |  |
| `game-server-check` | Is this game server online, and what does it report — name, players and slots, map, version, password and VAC, the player list, and the latency (status query round trip) from three regions? Finds the query port when the given one is silent. | Game server address, host or host:port (the query port; e.g. play.example.com or 203.0.113.7:27015) | - |  |
| `grpc-health-check` | Does this gRPC server answer a health check (grpc.health.v1) for the server or one service — the health status, the status code and whether a gRPC server or a proxy's plain HTTP answer produced it, TLS version, negotiated ALPN and certificate expiry, the services listed through reflection, and connect / TLS / RPC timing, from three regions? | host:port without a scheme (e.g. grpc.example.com:443; IPv6 as [2001:db8::1]:443) | `tls` (default true), `service` (default "" = the server) |  |
| `post-quantum-check` | Is this host quantum safe: do its website, mail servers and SSH use a hybrid post-quantum key exchange (X25519MLKEM768)? | Domain, IP or https:// URL | `scope` (`website`, `ssh`, `email`, `all`) or `services`, `httpsPort`, `sshPort`, `mailHosts` |  |
| `email-health` | Is this domain protected against email spoofing — are SPF, DKIM and DMARC present and correctly configured? | Domain name (e.g. example.com) | `variant`, `dkimSelector` | yes |

Fan-out checks run from every location: `dns-propagation`, `cdn-check`;
`dns-health` with `propagation: true` too. `mail-server-check`,
`game-server-check` and `grpc-health-check` check from three regions. `smart-audit` bundles RDAP,
HTTP, TLS, DNS records and email policy into one scored report.

Notes:

- `post-quantum-check`: `success` is true when any service answered; the
  answer is `result.verdict` (ready / partial / not_yet / unknown) and each
  `result.results[].verdict`. A TLS server that accepts X25519MLKEM768 alone
  but picks X25519 for a browser offer (`tls.prefers_classical`) is not ready.
  Certificates and DNSSEC are classical everywhere and never change the
  verdict — do not report them as failures. Mail is split in
  `result.mailCoverage` (`inbound` = MX, `apps` = IMAP/POP3/submission):
  when `apps` is `not_found`, say mail apps were not checked (also in
  `result.notChecked`) rather than calling all of the domain's mail ready, and
  offer to re-run with `mailHosts: ["<server from the user's mail app>"]`.
  `scope: "email"` makes that gap an `incomplete` verdict.
- `grpc-health-check`: `success` is true only for SERVING in a status the
  gRPC server sent itself. UNIMPLEMENTED means the server does not register
  the gRPC health service; a location whose `response.status.source` is
  `http` was answered by a proxy (quote its `response.http.status`), not by
  a gRPC server. Quote `response.explanation` as given.

- `indexability-check`: `success` means the page could be judged; read
  `result.page.verdicts.<bot>.indexable` and `reasons` for the answer - a
  noindex may be intended. `blocked_by_robots` means the crawler cannot see
  a noindex on the page; `noindex_hidden_by_robots` means it carries one
  that robots.txt hides. It reads the live page, not Google's index, and
  fetches with WatchFor's own user agent from WatchFor's addresses.

- `mail-server-check`: no login, no message sent; the open-relay test stops
  after `RCPT TO`. Inbound MX is graded from a location that can reach
  port 25. Expect up to about a minute.
- `php-version-checker` and `software-exposure-checker` are passive: an
  ordinary GET of the page, versions read from headers and HTML, graded
  against release, end-of-life and CVE data.
- `cdn-check` and `smart-audit` return their own report under `result`
  with camelCase keys (`result.summary.cacheHitRatio`).
- `dns-health` spends the `dns-propagation` allowance.
