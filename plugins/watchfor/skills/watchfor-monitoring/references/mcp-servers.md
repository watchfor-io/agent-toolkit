# MCP server monitors (`mcp`)

Protocol-level checks of a remote MCP server on either protocol
generation - `server/discover` on the stateless `2026-07-28` revision, or
the `initialize` handshake on `2025-11-25` and older (negotiated, no
setting) - then the full `tools/list` inventory and drift. Read-only - it
never calls a tool.

## Create

- `target`: the MCP endpoint URL (e.g. `https://mcp.example.com/mcp`).
- Protected servers: `config.bearerToken` (sent as
  `Authorization: Bearer …`) or `config.requestHeaders`; both write-only
  (see [credentials.md](credentials.md)); `{{NAME}}` reads an org secret.
- `expectedProtocolVersion` (e.g. `2025-11-25` or `2026-07-28`) pins the
  version the server must speak; the check then speaks only that version
  (Protocol Version Mismatch rule).
- `trackInventory` (default true) fingerprints tool names, descriptions
  and input schemas every check.

Default rules: Availability, Tool Inventory Changed
(`metrics['mcp.inventory_changed'] == 1`, warning), No Tools Exposed
(`metrics['mcp.tools_count'] == 0`, critical), Rate Limited
(`metrics['mcp.rate_limited'] == 1`, warning). Also
`metrics['mcp.handshake_time_ms']` (network-distance),
`metrics['mcp.version_match']`, `metrics['mcp.ssl_days_until_expiry']`.

## Rate limits (HTTP 429)

A server that answers the check with HTTP 429 is up, not down: the check
counts as reachable (no Availability incident, no downtime), the Rate
Limited warning opens after 3 such checks in a row (monitor Degraded), and
no tool count or drift is reported from it. Suggest a longer check
interval, a bearer token / API key, or allowlisting WatchFor's probes.

## Drift

A tool added, removed or reworded opens a Tool Inventory Changed incident
with the diff. An unexpected description change on a server the user
connects agents to is the MCP rug-pull pattern - treat it as a security
signal, not noise.

- Planned release: set a release marker before deploying -
  `set_expected_change_window` (1–60 minutes, default 15; see
  `watchfor-maintenance`). Drift inside the window opens no incident and is
  recorded as "Expected - release marker". Downtime still pages.
- Drift incident that was the user's own release: `accept_expected_change`
  after the user confirms (see `watchfor-incident-response`).

A one-off "is this MCP server alive and compliant" check:
`run_diagnostic` with `mcp-check` (`watchfor-diagnostics`).
