# WatchFor

Uptime & infrastructure monitoring for AI agents. [WatchFor](https://watchfor.io)
watches websites, APIs, SSL certificates, DNS, mail servers, cron jobs, MCP
servers, game servers and Playwright browser journeys from 20 locations, and
only calls something down once several locations agree.

This plugin connects the hosted WatchFor MCP server and adds eleven skills
that teach the agent how to use it well. With it, the agent can tell you what
is down and why, create and tune monitors and alert rules, run live diagnostics
(DNS, TLS, HTTP, ping, traceroute, ports, mail, CDN) against any public
target, schedule maintenance, post status-page updates and build uptime and
SLA reports.

## Install and sign in

In Claude Code (2.1.275 or later):

```text
/plugin install watchfor --marketplace watchfor-io/agent-toolkit
```

Then run `/mcp`, pick **watchfor** and sign in. The browser opens WatchFor's
consent screen, where you choose read or read-and-write access. You need a
WatchFor account; features and limits follow your organization's plan.

Sessions that can't open a browser (`claude -p`, CI) can sign in once with
`claude mcp login plugin:watchfor:watchfor`, or add the server with an API
key instead of the plugin's sign-in. Create the key in the WatchFor
dashboard under Settings → API keys and put it in place of `YOUR_API_KEY`:

```text
claude mcp add --transport http watchfor https://watchfor.io/api/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

## Hermes Agent

This folder is also a portable [Agent Plugins](https://agent-plugins.org)
package (`plugin.json`, `mcp.json`, `skills/`) for
[Hermes Agent](https://hermes-agent.nousresearch.com) 0.22.0 or later. It is
in the reviewed Hermes plugin catalog
([listing](https://hermes-agent.nousresearch.com/marketplace/watchfor)), so it
installs by name:

```bash
hermes plugins install watchfor
```

The catalog installs the commit its maintainers reviewed. For the current
version from this repository instead:

```bash
hermes plugins install watchfor-io/agent-toolkit/plugins/watchfor --enable
```

Hermes loads the eleven skills (as `watchfor:watchfor-setup` and so on) and
the `watchfor` MCP server, marked `trust: untrusted`: Hermes asks you before
every WatchFor tool call, reads included, because it ignores read-only
annotations from an untrusted server. Agent Plugins has no auth field, so turn
on sign-in once in `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  watchfor:
    url: "https://watchfor.io/api/mcp"
    auth: oauth
    trust: untrusted
```

Then run `hermes mcp login watchfor`. The browser opens WatchFor's consent
screen. Without a browser, use an API key instead: replace `auth: oauth`
with `headers: { Authorization: "Bearer ${WATCHFOR_API_KEY}" }` and put
`WATCHFOR_API_KEY=wf_live_...` in `~/.hermes/.env`.

## Google Antigravity

This folder is also an Antigravity plugin: the manifest is
[`.antigravity-plugin/plugin.json`](.antigravity-plugin/plugin.json) and the
server is in [`mcp_config.json`](mcp_config.json). Install it from a clone:

```bash
git clone https://github.com/watchfor-io/agent-toolkit
agy plugin install ./agent-toolkit/plugins/watchfor
```

Antigravity loads the eleven skills and the `watchfor_watchfor` MCP server.
When the server connects, the browser opens WatchFor's consent screen (OAuth
with PKCE; Antigravity registers its own client). MCP server only, in
`~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "watchfor": {
      "serverUrl": "https://watchfor.io/api/mcp"
    }
  }
}
```

## Skills

| Skill | Use it when |
| --- | --- |
| [`watchfor-setup`](skills/watchfor-setup/SKILL.md) | Connecting a client, fixing 401/403, picking an organization, checking plan limits |
| [`watchfor-monitoring`](skills/watchfor-monitoring/SKILL.md) | Creating and changing monitors and alert rules for all 35 monitor types, and hosts |
| [`watchfor-incident-response`](skills/watchfor-incident-response/SKILL.md) | Something is down: triage, root cause, acknowledge/resolve, false positives, post-mortems |
| [`watchfor-diagnostics`](skills/watchfor-diagnostics/SKILL.md) | Measuring a target live from 20 locations: 30 checks, graded A+ to F where it applies |
| [`watchfor-maintenance`](skills/watchfor-maintenance/SKILL.md) | Deploys and planned work: maintenance windows, pausing, MCP release markers, page-integrity baselines |
| [`watchfor-status-pages`](skills/watchfor-status-pages/SKILL.md) | What customers see: creating pages, posting and updating incident announcements |
| [`watchfor-reliability-reports`](skills/watchfor-reliability-reports/SKILL.md) | Uptime and SLA reports, MTTR/MTBF, flakiest services, report emails |
| [`watchfor-bulk-operations`](skills/watchfor-bulk-operations/SKILL.md) | Pausing, resuming or deleting many monitors, batch calls, cleanup audits |
| [`watchfor-alert-routing`](skills/watchfor-alert-routing/SKILL.md) | Who gets paged, why an alert didn't arrive, contacts, groups and on-call |
| [`watchfor-game-servers`](skills/watchfor-game-servers/SKILL.md) | Game server monitors: query ports, players, latency, packet loss and jitter per region |
| [`watchfor-browser-checks`](skills/watchfor-browser-checks/SKILL.md) | Writing, test-running and scheduling Playwright browser checks; Core Web Vitals |

Each skill is a short `SKILL.md` with the workflow; details load from its
`references/` folder only when needed.

## What the plugin runs, sends and stores

- **One remote MCP server**, `https://watchfor.io/api/mcp`, over HTTPS with
  OAuth. Every tool call goes to WatchFor with your sign-in and acts only on
  the WatchFor organizations you belong to, with your role's permissions.
  Read-only access is enough for everything except changes, live
  diagnostics and Playwright test runs.
- **Nothing runs on your machine**: no hooks, no scripts, no local server,
  no package installs. The skills are Markdown instructions.
- **Nothing is sent anywhere else**, and the plugin stores nothing itself.
  Live diagnostics make WatchFor's probe fleet send real traffic to the
  target you name; MCP clients ask before running them.
- Deleting monitors, contacts or history is irreversible; the skills tell
  the agent to show what would go and wait for your confirmation.

Privacy: <https://watchfor.io/legal/privacy> · Terms:
<https://watchfor.io/legal/terms> · Security:
<https://watchfor.io/docs/security> · Support: <https://watchfor.io/contact>

## More

- MCP server docs: <https://watchfor.io/docs/api/mcp>
- API docs: <https://watchfor.io/docs/api>
- Source, and the same plugin for Cursor, Codex and ChatGPT:
  <https://github.com/watchfor-io/agent-toolkit>

## License

MIT, see [LICENSE](LICENSE).
