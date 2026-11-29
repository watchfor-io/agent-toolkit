# Other monitor types

Read each with `get_monitor_types` before creating; all take
`timeoutSeconds` and most take `ipVersion`.

| Type | Target | Key `config` | Default rules |
| --- | --- | --- | --- |
| `cdn` | URL of a cached asset or page | `expectedProvider` (e.g. `cloudflare`), `trackCache` (two requests per check → `metrics['cdn.cache_hit_ratio']`) | Availability; CDN Not Detected (warning). `metrics['cdn.ttfb_ms']` is network-distance |
| `sitemap` | the sitemap URL | `checkUrlCount` (default 50 URLs from the top), `captureBrokenUrls` | Availability; Sitemap Missing; Broken URL Ratio > 20 % (warning) |
| `favicon` | site URL | - | Availability; Favicon Missing (warning) |
| `brotli` | site URL | - | Availability; Brotli Not Supported (warning) |
| `cms` | site URL | `expectedCms` (e.g. `wordpress`) | Availability |
| `websocket` | `ws://` / `wss://` URL | `checkPing`, `sendMessage`, `expectPattern` (regexp the reply must match) | Availability |
| `ftp` | host or `host:port` | `username`, `password`, `secure`, `check_list`, `check_write`, `check_speed` | Availability; Connection Failed; Authentication Failed; List Failed |
| `sftp` | host or `host:port` | `username`, `password` or `privateKey` (PEM/OpenSSH, no passphrase), `check_*` as FTP | as FTP |
| `breach` | domain | - | New Breach Within Window (`metrics['breach.last_added_age_hours'] < 48`, fires on one check) |
| `safe_browsing` | page or site URL | - (leave `locations` out: WatchFor places the check; 6 hours is the fastest interval; paid plans, a few monitors per plan) | Listed by Google Safe Browsing (`metrics['safe_browsing.listed'] >= 1`, critical, fires on one check). A failed lookup is never "not listed" |
| `browser` | page URL | `preset` `desktop` (default) / `mobile` - fixed after creation | Availability; LCP Poor (> 4000 ms); CLS Poor (> 0.25) |

Notes:

- FTP/SFTP `check_list`, `check_write`, `check_speed` switch their alert
  rules with them: `false` turns the rule off (an open incident resolves),
  `true` turns it back on. `check_write` uploads and deletes a small test
  file each check - ask before enabling it on a production server.
- `browser` is a Lighthouse audit of one page (Core Web Vitals, performance
  and SEO scores). A scripted multi-step journey is a `playwright` browser
  check - see `watchfor-browser-checks`. Mobile and desktop scores are not
  comparable; create one monitor per device.
