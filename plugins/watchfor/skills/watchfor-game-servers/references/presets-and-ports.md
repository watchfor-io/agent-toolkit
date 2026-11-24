# Game presets and query ports

The query port answers the status query; it is often not the join port.

| Protocol | Games (preset) | Default query port |
| --- | --- | --- |
| Steam server query (A2S, UDP) | Counter-Strike 2, CS:GO, Team Fortress 2, Garry's Mod, Left 4 Dead 2 | 27015 |
| | Rust | 28017 (`+server.queryport`; hosts use 28015–28018 or their own) |
| | ARK: Survival Evolved | 27015 (`QueryPort`; hosted servers often game port + 1) |
| | DayZ, Arma 3 | 2303 (game port + 1; DayZ may set `steamQueryPort`, often 27016) |
| | Valheim | 2457 (game port + 1, only with `-public 1`) |
| | 7 Days to Die | 26900 (the game port) |
| | Project Zomboid | 16261 |
| | V Rising | 9877 |
| | Enshrouded | 15637 |
| | Conan Exiles, Killing Floor 2, Mordhau, Soulmask, Unturned | 27015 |
| | Space Engineers | 27016 |
| | Insurgency: Sandstorm | 27131 |
| | Other Steam game (`a2s_generic`) | enter it |
| Minecraft server list ping (TCP) | Minecraft: Java Edition | 25565, or the SRV record |
| Bedrock unconnected ping (UDP) | Minecraft: Bedrock Edition | 19132 (19133 on IPv6) |
| Cfx.re HTTP endpoints (TCP) | FiveM (GTA V), RedM | 30120 |
| SA-MP query (UDP) | SA-MP and open.mp | 7777 (the game port) |
| MTA All-Seeing Eye (UDP) | MTA: San Andreas | 22126 (game port + 123, only with `ase=1`) |

Preset ids come from `get_monitor_types` (`{"type": "game"}`) →
`config.preset`.

Games without a public status query - ARK: Survival Ascended, Palworld,
Squad, vanilla Terraria - aren't presets: watch their port with a `udp` or
`tcp` monitor instead.

Packet loss and jitter exist only on the UDP protocols; Minecraft Java,
FiveM and RedM report latency without loss. Steam servers are queried at
least 220 ms apart whatever the spacing setting. At most 20 UDP and game
monitors per organization may point at the same `host:port`.

Wrong port? `run_diagnostic` `game-server-check` tries the game's usual
query ports and reports which one answered and which join port the server
reports.
