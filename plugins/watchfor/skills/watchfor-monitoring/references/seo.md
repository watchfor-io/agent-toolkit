# SEO monitors (`seo`)

Is each key page of a site indexable as the user expects, for Googlebot
and/or Bingbot, and which tracked SEO elements changed since the accepted
baseline. It checks the pages listed in `config.pages` - it is not a site
crawler - and it reads the live pages: it cannot say whether Google has a
page in its index (no Search Console connection).

## Create

- `target`: the site URL (`https://example.com`); it is the page checked
  when `pages` is empty.
- `pages`: absolute http(s) URLs on the same registrable domain, up to the
  plan's `limits.max_seo_pages_per_monitor` (`get_plan`; at most 50).
- `bots`: `["googlebot"]` (default), `["bingbot"]` or both.
- `defaults`: `{ "indexable": true, "canonical": "self", "status": 200 }`
  unless set; `canonical` is `"self"`, `"any"` or an absolute URL.
- `expect`: per page, only for pages in `pages` (another URL is a 400):
  `{ "https://example.com/cart": { "indexable": false } }`.
- `track`: subset of `title`, `description`, `h1`, `canonical`, `robots`,
  `hreflang`, `structured_data`, `status`, `redirect`, `robots_txt`
  (default all; `[]` compares nothing, indexability is still judged).
- `fetch_as`: `watchfor` (default), `googlebot-smartphone`,
  `googlebot-desktop`, `bingbot`. Requests always come from WatchFor's
  addresses - say so if the user expects "real Googlebot".
- `check_sitemap` (default false), `render` (default false; real browser,
  at most 10 pages, plan-gated by `max_integrity_browser_monitors`),
  `timeout_s` (per request, 1-30, default 15).
- No `locations` needed. Interval defaults to 3600 s; 300 s is the floor.

Server-owned: `seoBaseline` and `seoBaselineMeta` are never accepted from a
create or update and never returned. Do not send them.

## Rules it applies

noindex in the robots meta tag or `X-Robots-Tag` (`none` counts; rules for
all crawlers and for one add up, most restrictive wins); one robots.txt
user-agent group per crawler, longest match, tie to Allow; robots.txt 4xx =
no restrictions, 5xx/429/no answer = unavailable; blocked by robots.txt
hides a noindex (`noindex_hidden_by_robots`, its own alert); a passed
`unavailable_after`; a redirect or a 4xx makes the URL not indexable. A 5xx
page is `seo.pages_failed`, not a verdict.

Default rules: Page not indexable (critical), Canonical points elsewhere,
robots.txt unavailable (critical), robots.txt changed, SEO elements changed,
noindex hidden by robots.txt. Optional: Pages failing to load, Page missing
from sitemap (needs `check_sitemap`), Rendered page differs (needs
`render`), Check Status.

## Baseline

The first check that reads a page is its baseline (with its origin's
robots.txt). `get_integrity_baseline` (REST `GET
/v1/monitors/{id}/baseline`) returns `object: "seo_baseline"` with each page
and robots.txt and when/how it was accepted. `accept_integrity_baseline`
(REST `POST /v1/monitors/{id}/baseline`, write scope) accepts the newest
check for all pages or `pages: [...]`; `fresh: true` checks the pages first
(after a deploy), `elements: ["title","description","h1"]` accepts only
those kinds of change and returns the rest in `held` (still alerting), and
`dry_run: true` shows what would happen without writing. Accept only when
the user confirms the change was intended - an
accepted `noindex` or robots.txt edit stops alerting. Accepts are logged in
the Activity Log, and the change incidents resolve when nothing else
differs.

One page once, without a monitor: the `indexability-check` diagnostic
(`watchfor-diagnostics`).
