# Page integrity monitors (`integrity`)

Defacement and tampering detection: every check compares the watched pages
with an accepted **baseline** - scripts and their sources, forms and where
they post, redirects, security headers, embedded frames, links and visible
text.

## Create

- `target`: the site URL; `pages`: 1–50 absolute URLs on the same
  registrable domain (defaults to the target). Plans cap pages per monitor.
- Sensitivity: `textChangeThreshold` (% of visible text that may change,
  default 25), `pageThresholds` per page, `ignoreSelectors` for rotating
  blocks (never scripts).
- `trustedOrigins` - script/frame/form sources that are never "new".
- `checkHeaders`, `checkScriptContent` (hash third-party code), `render`
  (real browser, catches injected scripts; plan-gated, at most 10 pages).
- `autoAcceptAfterHours` (0 = never) and `autoAcceptSecurity` (default
  false) - leave security findings to a person.

The first check records the baseline. Default rules: critical for an
unknown script source, a form posting elsewhere, tamper keywords, a changed
redirect, a weakened security header, changed third-party script; warning
for page text, first-party script and other header changes, new data
destinations, frames and links, unreachable pages.

## After a deploy

An intended release changes the pages, so accept the new state:
`accept_integrity_baseline` with `fresh: true` right after a release (the
pages are checked first and that check becomes the baseline; without it the
pre-release state is accepted). `status: "pending"` means the check is
still running and the accept finishes on its own. `get_integrity_baseline`
shows when each page was last accepted. Open integrity incidents resolve
once nothing else differs. Details: `watchfor-maintenance`.

**Never accept unreviewed security findings** - a new script source,
changed third-party code, a new form target - without the user's explicit
confirmation. Accepting makes an injected script "normal".
