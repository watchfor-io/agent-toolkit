---
name: watchfor-diagnostics
description: Runs WatchFor (watchfor.io) live diagnostics against any public host or URL from real machines in 20 locations - DNS lookup and propagation, DNS health, TLS grade and certificate, HTTP headers and redirects, ping, traceroute, open ports, blocklists (RBL), SPF/DKIM/DMARC, mail server grades, Core Web Vitals, CDN analysis, MCP server checks, PHP and software-version exposure, game server status - or all common ones at once with diagnose_target. Use when the user asks whether something works right now or from another country, wants to verify a DNS or certificate change, debug an outage on a target that isn't monitored, or get a security grade for a site or mail server.
---

# Live diagnostics

An agent can reason about a website; it has no machine in Singapore.
Diagnostics measure **right now** from WatchFor's probe fleet and return the
raw answer - the target doesn't have to be a monitor, or the user's.
30 checks (the same engine as the dashboard Toolbox and the free tools).

## Pick the call

- **"What's wrong with X?"** → `diagnose_target` with the host or URL: DNS,
  propagation across every location, TLS grade, HTTP headers and ping from
  up to 3 regions, with one verdict. Start here when unsure. It needs a
  plan with location selection; on other plans run the single checks with
  `run_diagnostic`.
- **One question** → `run_diagnostic` with `tool` = a slug and `target`
  (+ `options`, optional `location_id`). Slugs, what each answers and its
  options: [references/catalog.md](references/catalog.md). Short aliases
  (`dns`, `tls-check`, `php`, `game`, `redirects`, …) work and the answer
  names the canonical slug.
- **What can I run, how much is left?** → `list_diagnostics`: every check,
  its options and this organization's remaining allowance.

REST: `GET /api/v1/diagnostics`, `POST /api/v1/diagnostics/{slug}`,
`POST /api/v1/diagnostics/diagnose-target`. A2A: the `diagnose` skill.

## Before running

- Write scope: a run sends real traffic from WatchFor's IPs to a third
  party and spends a metered allowance, so it isn't a read. MCP clients
  ask before running it.
- Allowance: per check, per organization, per hour, by plan - the same
  bucket the dashboard spends; plus at most 50 distinct targets per
  organization per hour. Over it: 429 with `Retry-After`. Don't loop;
  every answer carries `remaining` - pace a long investigation by it.
- What a monitor already recorded comes from `get_monitor` and
  `get_monitor_checks`; a diagnostic measures now.
- Location: `location_id` (from `list_locations`) pins where it runs on
  plans that allow picking; otherwise it runs from the location nearest the
  caller and says so. Fan-out checks (`dns-propagation`, `cdn-check`) use
  every location anyway.
- Only public targets: a name that resolves to a private address is
  refused by the probe.

## Reading the answer

- `success: false` with an `error` is a **finding**, not a failure of the
  call: NXDOMAIN, closed port, expired certificate, no reply. Don't retry;
  report it. HTTP errors (400/403/429) mean the check couldn't run.
- `timed_out: true` - the probe went out and the target didn't answer in
  time; it still used a slot.
- Graded checks (`tls-grade`, `http-headers`, `cwv-check`, `mcp-check`,
  `email-health`, `mail-server-check`, `cdn-check`, `smart-audit`,
  `dns-health`, `php-version-checker`, `software-exposure-checker`) return
  `grade`: `letter` A+…F, `capped_by` (worst finding first, each with the
  exact `fix`). `letter: null` = not graded (couldn't measure), never a
  verdict.
- `location` names where it ran - quote it ("from Frankfurt, TLS 1.3, A").
- Diagnostics measure from WatchFor's network: they can't see inside a home
  or LAN. For a Home Assistant monitor (tag `home-assistant`) the evidence
  is the report its `/fail` ping carried (`get_incident` → `report`) - don't
  run diagnostics against Home Assistant devices, and never ask for its
  credentials.

## Typical uses

| Question | Check |
| --- | --- |
| Did my DNS change propagate? | `dns-propagation` (`recordType`) |
| Is my DNS set up well (delegation, DNSSEC, CAA)? | `dns-health` |
| Certificate details / TLS grade | `ssl-check`, `tls-grade` |
| Is it down for everyone or just me? | `diagnose_target`, or `http-headers` with `location_id` in two regions |
| Where does latency/loss start? | `traceroute` from a failing and a passing location |
| Is the port open from outside? | `port-checker` (`port` required) |
| Will my mail be accepted? | `email-health`, `blacklist`, `mail-server-check` |
| Is my site leaking old software versions? | `software-exposure-checker`, `php-version-checker` |
| Which CDN edge serves each region, is it caching? | `cdn-check` |
| Is this MCP server alive and compliant? | `mcp-check` |
| Is the game server up, what port? | `game-server-check` |
| Does this gRPC server answer its health check, with which TLS? | `grpc-health-check` |
| Is this site / its mail / SSH quantum safe (hybrid ML-KEM key exchange)? | `post-quantum-check` |
| Can Google / Bing index this page, why not (robots.txt, noindex, canonical)? | `indexability-check` |

Something that should be watched continuously belongs in a monitor
(`watchfor-monitoring`), not in repeated diagnostics.

## No key: the terminal

The same free checks (TLS, DNS, traceroute, e-mail, a whole-site audit)
also answer plain HTTPS requests from a shell without a key, with honest
status codes (200 passed, 422 found a problem, 429 limit with
`Retry-After`) and a JSON form. The commands and their output are listed at
<https://watchfor.io/terminal>. Anonymous free-tool limits apply.

Docs: <https://watchfor.io/docs/api/diagnostics> · <https://watchfor.io/terminal>
