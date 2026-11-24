# Credentials and secrets

## Write-only fields

Passwords (`authPassword`, `password`, `smtpPassword`, `receivePassword`),
`bearerToken`, `privateKey` and credential headers (`Authorization`,
`Proxy-Authorization`, `Cookie`, `X-API-Key`, anything like `*token*`,
`*secret*`, `*-Key`) are stored encrypted and read back as `"[redacted]"`.
HTTP/API request bodies also read back redacted.

- To keep a stored value on `update_monitor`, omit it or send `"[redacted]"`
  / `""`. `null` removes it. Never save the mask as a real value.
- Moving a check to another host, port, scheme or TLS mode (or changing the
  login it belongs to), or setting `verifyTls: false`, needs the credential
  again in the same call (else 400 "Re-enter the …"). Ask the user which
  organization secret holds it (below) - never guess it or reuse another
  value.
- Never put a login in the target URL (`https://user:pass@host` is a 400);
  use `authUsername` / `authPassword`, `bearerToken` or headers.

## Organization variables and secrets

Shared values live in organization variables (Settings → Variables &
secrets). HTTP, API and MCP checks read them as `{{NAME}}` in auth fields,
header values and request bodies; Playwright browser checks read them as
`process.env.NAME`. A value with `{{NAME}}` is stored as written.

- REST only: `GET /api/v1/variables`, `PUT /api/v1/variables/{name}` with
  `{ "value": "...", "secret": true }`, `DELETE /api/v1/variables/{name}`.
  Checks that read a variable are re-synced when it changes.
- Don't ask the user to paste a secret into the conversation. Ask them to
  add it in the dashboard (or run the `PUT` from their own shell) and then
  reference it by name.
