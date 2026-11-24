---
name: watchfor-game-servers
description: Monitors game servers with WatchFor (watchfor.io) over each game's own status query - CS2, Rust, Minecraft Java and Bedrock, FiveM, DayZ, ARK, Valheim, 7 Days to Die, SA-MP/open.mp, MTA and other Steam (A2S) games - with players, map, version, latency, packet loss and jitter per location and per-region alert thresholds. Use when the user wants to monitor a game server, find its query port, check whether a server is online right now, or set latency/packet-loss alerts for players in a region.
---

# Game servers

A `game` monitor asks the server what its game's server browser asks:
online, players and slots, map, version, password/VAC and how long the
reply took - from every chosen location, confirmed from several before
anyone is alerted.

## Is it up right now? (no monitor needed)

`run_diagnostic` with `game-server-check` and the address (`host` or
`host:port`) - name, players, map, version, player list and latency from
three regions. When the given port is silent it tries the game's usual
query ports and says which answered. See `watchfor-diagnostics`.

## Create a monitor

1. Target = the **query port** `host:port` (IPv6 `[2001:db8::1]:27015`).
   It is often not the port players join on - see
   [references/presets-and-ports.md](references/presets-and-ports.md).
   Minecraft Java may leave the port out to follow its SRV record.
2. `get_monitor_types` with `{"type": "game"}` for the current presets and
   fields. `config.preset` picks the protocol (e.g. `cs2`, `rust`,
   `minecraft_java`, `fivem`, `a2s_generic` for other Steam games).
3. `get_plan`: game servers aren't on every plan; check the limit and
   regions. `list_locations` for locations near the players.
4. `create_monitor` with `type: "game"`. `packetLoss` (UDP games: Steam
   A2S, Minecraft Bedrock, SA-MP/open.mp, MTA) is on for new monitors:
   each check sends a short train of queries (`packetCount` 3–10, default
   5) and reports packet loss, median round trip and jitter. `players`
   (default true) reads the player list where the server shares it.

```json
{
  "type": "game",
  "name": "EU Rust main",
  "target": "203.0.113.7:28017",
  "config": { "preset": "rust" }
}
```

## Alerts

- **Game Server Offline** (`success == false`, critical) is on and can't
  be removed - the server stopped answering status queries.
- Latency (`metrics['game.query_rtt_ms']`), packet loss
  (`metrics['game.packet_loss_percent']`) and jitter
  (`metrics['game.jitter_ms']`) are network-distance metrics: judge them
  per region so a far-away probe doesn't page for players who never
  connect from there. Get values from `get_suggested_thresholds` (per
  region, from the server's own history) before creating rules; packet
  loss moves one packet at a time (5 packets = 20 % steps). Rule details:
  the `watchfor-monitoring` skill's alert-rules reference.
- Player-count alerts: `metrics['game.players']`,
  `metrics['game.players_pct']` (e.g. "server full").

## Reading results

`get_monitor` → `latest`: players/slots, map, version, latency;
`packet_loss_pct` and `jitter_ms` with packet loss on. Rate-limited checks
(a host answering only the first packets of a burst) are left out of loss
figures - lower `packetCount` or widen `packetSpacingMs` if a host limits
queries. Player names are sampled about every 10 minutes and never appear
on status pages, incidents or notifications.

Docs: <https://watchfor.io/docs/monitors/game>
