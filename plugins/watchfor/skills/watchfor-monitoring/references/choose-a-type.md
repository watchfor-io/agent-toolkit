# Choose a monitor type

35 types. Pick by what the user wants to know, then read the type with
`get_monitor_types` (`{"type": "<type>"}`). Which types a plan includes,
and how many of each, is in `get_plan` (`limits.max_monitors_by_type`;
`0` = not in the plan).

| The user wants to know… | Type | Target |
| --- | --- | --- |
| Is the website up, right status code, page contains a word | `http` | `https://…` URL |
| Does the API answer correctly (JSON fields, headers, values) | `api` | `https://…` URL |
| Will the certificate expire, is the chain/hostname valid, TLS grade | `ssl` | `domain` or `host:port` |
| When does the domain registration expire | `rdap` | domain |
| Does DNS return the right records | `dns` | domain or IP |
| Is a TCP port open (database, SSH, custom service) | `tcp` | `host:port` |
| Are a host's ports as they should be: these open, those closed | `ports` | domain or IP, no port (ports in `config.open` / `config.closed`) |
| Is a gRPC service serving; does a unary method answer correctly | `grpc` | `host:port`, no scheme (`config.mode` `health` or `call`) |
| Does a UDP service answer; packet loss and jitter | `udp` | `host:port` |
| Is the host reachable, loss and round trip | `icmp` | domain or IP |
| Where on the path does latency or loss appear | `mtr` | domain or IP |
| Is a time server healthy | `ntp` | domain, IP or `host:port` |
| Did the cron job / backup / worker run | `heartbeat` | none (server-assigned ping URL) |
| Is an MCP server up, did its tools change | `mcp` | `https://…` MCP endpoint |
| Does the mail server accept connections, relay, STARTTLS | `smtp` | mail hostname (port in `config.port`) |
| Can a mailbox log in, how full is it | `imap`, `pop3` | mail hostname |
| Does a sent message arrive, inbox or spam, how fast | `email_roundtrip` | sending (SMTP submission) hostname |
| Are SPF, DMARC and DKIM in place | `email_policy` | domain |
| Is the IP or domain on a blocklist (RBL) | `blacklist` | domain or IP |
| Was the site defaced, a script injected, a form redirected | `integrity` | `https://…` URL (+ `config.pages`) |
| Does a user journey work in a real browser (login, checkout) | `playwright` | site URL - see `watchfor-browser-checks` |
| Core Web Vitals / Lighthouse score of one page | `browser` | `https://…` URL |
| Is a game server online, players, ping, packet loss | `game` | query `host:port` - see `watchfor-game-servers` |
| Which CDN serves it, is the edge caching | `cdn` | `https://…` URL |
| Does the sitemap have broken URLs | `sitemap` | sitemap URL |
| Are key pages still indexable (noindex, robots.txt, canonical), what changed | `seo` | site URL (+ `config.pages`) |
| Is the favicon served | `favicon` | `https://…` URL |
| Is Brotli compression on | `brotli` | `https://…` URL |
| Which CMS runs the site, did it change | `cms` | `https://…` URL |
| Is a WebSocket endpoint healthy | `websocket` | `ws://` or `wss://` URL |
| Can we log in, list and write over FTP / SFTP | `ftp`, `sftp` | domain, IP or `host:port` |
| Was the domain in a newly reported data breach | `breach` | domain |
| Is the site on Google's lists of unsafe sites (browser warning) | `safe_browsing` | `https://…` URL |

A Linux server's CPU, memory and disk are not a monitor type: they come
from hosts running watchfor-agent (see [hosts.md](hosts.md)).

## Common combinations

- A public website: `http` (status + keyword), `ssl` (certificate expiry
  and chain) and `rdap` (domain expiry); add `integrity` if the
  site takes payments or logins.
- An API: `api` with assertions on the health endpoint, `ssl` for the
  certificate.
- A mail domain: `email_policy`, `blacklist` (RBL) on the sending IP,
  `smtp` on the MX; `email_roundtrip` when delivery itself matters.
- A scheduled job: `heartbeat` in cron mode with the job's own schedule.
