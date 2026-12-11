---
name: watchfor-browser-checks
description: Writes, test-runs and schedules WatchFor (watchfor.io) browser checks - Playwright Test scripts for a login, search, signup or checkout that run in a sandboxed Chromium from WatchFor's locations - and explains failed runs from the failed step, its error and screenshots. Also covers Core Web Vitals (Lighthouse) page monitors. Use when the user wants synthetic or end-to-end monitoring of a user journey, asks to turn a Playwright test into a monitor, or asks why a browser check failed.
---

# Browser checks (Playwright)

A browser check is one `@playwright/test` file that runs on a schedule in a
sandboxed Chromium. Test it before saving it - a test run costs nothing but
a slot in the plan's test runs per hour.

## Write, test, save

1. Write the script: [references/playwright-scripts.md](references/playwright-scripts.md)
   (structure, what can be imported, secrets, a full example). The site
   comes from `process.env.TARGET_URL`; credentials from
   `process.env.NAME` - never inline a password.
2. `test_playwright_script` (write scope; REST `POST /api/v1/playwright/test-runs`)
   with `script` and `target` (optional `location_id`: a location with
   `browser: true`; omitted = the nearest) - runs it once without saving.
   A script error (bad import, no test) comes back at once as a 400 naming
   the line.
3. Still running? Poll `get_playwright_run` with `test_run_id`.
4. Failed? Read the failed step, its error and code frame, console errors
   and failed requests, fix the script and test again (at most about five
   rounds). If the site itself is broken, say so instead of weakening the
   test until it passes.
5. `missing_variables` not empty → stop and ask the user to add them under
   Settings → Variables & secrets (passwords as secrets). Don't rewrite the
   script around them.
6. Once a run passes and the user agrees: `list_locations` (pick locations
   with `browser: true`; with `whole_regions_only: true`, all of a region's
   browser locations), then `create_monitor` with `type: "playwright"`,
   the site as `target`, `interval` (the plan sets the minimum - check
   `get_plan`) and `config.script`. Optional: `timeoutSeconds` (default 60,
   plan maximum), `retry` (default true, one retry in a fresh browser),
   `trace` (default true).

Default rule: Journey failed (`metrics['playwright.failed_tests'] > 0`,
critical, after 2 failed runs in a row). Other metrics:
`metrics['playwright.duration_ms']`, `metrics['playwright.console_errors']`,
`metrics['playwright.failed_requests']`, `metrics['playwright.lcp_ms_max']`,
`metrics['playwright.flaky']`, `metrics['playwright.script_error']`.

## Resume a paused check

A paused check's script can fall behind the site, and a failing first check
after the resume opens an incident. Before `set_monitor_paused` with
`paused: false`, call `test_playwright_script` with only `monitor_id` (REST
`POST /api/v1/playwright/test-runs` with `{"monitor_id": "…"}`): the saved
script runs once against its target, with its timeout and retry, from its
own location; nothing is saved. Tell the user the result - passed, or the
failed step and its error - and resume if it passed or they still want it.
The resume is never refused; when the last run failed or is more than a
week old, its answer carries a `hint`.

## Explain a failure

1. `list_playwright_runs` with the monitor id and `status=failed` - runs
   newest first: `passed`, `flaky` (passed on retry), `failed`, `timed_out`,
   `script_error`, `infra_error` (couldn't run on WatchFor's side - not the
   site's fault).
2. `get_playwright_run` with `monitor_id` + `run_id` - steps, the failed
   step with its error and code frame, screenshots (presigned links), Web
   Vitals, console errors, failed requests.
3. Report: which step, what the page did, whether it is the site (5xx,
   missing element after a release) or the script (selector, timing), and
   the fix. Script versions are REST-only:
   `GET /api/v1/monitors/{id}/script/versions`.

## Plans

Browser checks, runs per month, the minimum interval, the run timeout and
test runs per hour are plan limits - read them from `get_plan` before
promising a schedule. An organization runs at most 3 test runs at once.

## Core Web Vitals monitors (`browser` type)

A different thing: a Lighthouse audit of one page on a schedule (LCP, CLS,
performance and SEO scores; `config.preset` `desktop` or `mobile`, fixed
after creation). Default rules: LCP Poor (> 4000 ms), CLS Poor (> 0.25).
One-off audit: `run_diagnostic` with `cwv-check` (`watchfor-diagnostics`).

Docs: <https://watchfor.io/docs/monitors/browser-checks> ·
<https://watchfor.io/docs/monitors/browser-checks/agents>
