# Connect a client to the WatchFor MCP server

Server: `https://watchfor.io/api/mcp` (Streamable HTTP). `initialize` and
`tools/list` work without credentials, so a client can connect before
signing in; the first tool call without credentials answers HTTP 401 with
`WWW-Authenticate: Bearer resource_metadata=".../.well-known/oauth-protected-resource"`,
which is what starts the OAuth flow in clients that support it.

OAuth facts: discovery at `/.well-known/oauth-protected-resource` and
`/.well-known/oauth-authorization-server`; dynamic client registration;
PKCE with S256 only; scopes `read`, `write` (plus `offline_access` for a
refresh token); access tokens last 1 hour, refresh tokens 14 days, rotated
on every use. Approved apps are listed (and revocable) under Account
settings → Security → Connected apps.

## Claude Code

Plugin (MCP server + skills):

```bash
claude plugin marketplace add watchfor-io/agent-toolkit
claude plugin install watchfor@watchfor
```

Then `/mcp` → watchfor → Authenticate, or `claude mcp login watchfor` from
the shell. Server only, without the plugin:

```bash
claude mcp add --transport http watchfor https://watchfor.io/api/mcp
```

Headless (`claude -p`, CI) cannot open a browser: sign in once
interactively, or use an API key (replace `YOUR_API_KEY` with a key from
Settings → API keys):

```bash
claude mcp add --transport http watchfor https://watchfor.io/api/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

## Cursor

Plugin (server + skills + rule): clone
`https://github.com/watchfor-io/agent-toolkit` into
`~/.cursor/plugins/local/watchfor` and reload the window. Server only: add
to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{ "mcpServers": { "watchfor": { "url": "https://watchfor.io/api/mcp" } } }
```

Cursor signs in with OAuth from its MCP settings. With a key instead, add
`"headers": { "Authorization": "Bearer wf_live_..." }`.

## Codex

```bash
codex mcp add watchfor --url https://watchfor.io/api/mcp
codex mcp login watchfor --scopes read,write,offline_access
```

`offline_access` asks for a refresh token, so the sign-in survives the
1-hour access token. With a key instead, add
`http_headers = { Authorization = "Bearer YOUR_API_KEY" }` under
`[mcp_servers.watchfor]` in `~/.codex/config.toml`.

## OpenClaw

```bash
openclaw mcp set watchfor '{"url":"https://watchfor.io/api/mcp","transport":"streamable-http","auth":"oauth","oauth":{"scope":"read write offline_access"}}'
openclaw mcp login watchfor
```

With a key instead, put `WATCHFOR_API_KEY=wf_live_...` in the Gateway's
`~/.openclaw/.env` and replace `"auth"` and `"oauth"` with
`"headers":{"Authorization":"Bearer ${WATCHFOR_API_KEY}"}`. OpenClaw names
the tools `watchfor__<tool>`; the `minimal` tool profile hides them.

## claude.ai and Claude Desktop

Settings → Connectors → Add custom connector → `https://watchfor.io/api/mcp`,
then approve the consent screen.

## VS Code and other JSON-config clients

```json
{ "servers": { "watchfor": { "type": "http", "url": "https://watchfor.io/api/mcp" } } }
```

Clients without remote OAuth take the key as a header:
`Authorization: Bearer wf_live_...`.

## Documentation server (optional)

`https://watchfor.io/api/docs-mcp` - read-only, no authentication:
`list_docs`, `search_docs`, `search_blog`, `read_doc`. Add it next to the
product server when the agent should look up how WatchFor works.
`search_docs` returns sections with a `url` (`/docs/<page>#<anchor>`): pass
it to `read_doc` to read just that section (a bare page path reads the
whole page). `search_blog` finds posts for deeper reading, read the same
way; posts are dated, so for product facts and limits the docs win.

## No MCP at all

- REST: `https://watchfor.io/api/v1` with `Authorization: Bearer wf_live_...`
  (OpenAPI: `https://watchfor.io/openapi.json`).
- SDKs for TypeScript, Python and Ruby, each with a `watchfor` CLI:
  install steps at <https://watchfor.io/docs/api#sdks--cli>.
- A2A agent: `https://watchfor.io/api/a2a`, Agent Card at
  `https://watchfor.io/.well-known/agent-card.json`.
