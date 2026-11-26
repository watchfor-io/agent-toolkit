# Servers (hosts)

A host is a Linux server running the open-source watchfor-agent. Adding a
host, rotating its token and removing it are REST calls (no MCP tools):
`POST /api/v1/hosts` returns the agent token once - the installer takes it
from `WATCHFOR_TOKEN` - `POST /api/v1/hosts/{id}/rotate-token` and
`DELETE /api/v1/hosts/{id}`; owners and admins, write scope. Renaming is
dashboard-only. Everything about a host is readable.

- `list_hosts` (REST `GET /api/v1/hosts?status=offline`) - each host's
  liveness: `online`; `stale` = no batch for three push intervals (at
  least 90 s); `offline` = none for 10 minutes; with current CPU, memory and
  disk gauges.
- `list_hosts` with `status` (`offline`, `stale`, `never`) finds the silent
  machines.
- `get_host` - OS, kernel, agent version, hardware, addresses and the
  host's `monitor_id`. Use that id wherever a monitor id is expected:
  incidents, status-page components, maintenance windows, uptime
  (`get_monitor_uptime`) and its alert rules (`list_alert_rules`,
  `create_alert_rule`, `update_alert_rule`). `get_monitor`,
  `update_monitor`, `set_monitor_paused` and `delete_monitor` answer not
  found for it.
- `get_host_metrics` - time series over 1h–30d, bucketed like the host
  page: `cpu.usage_pct`, `cpu.iowait_pct`, `mem.used_pct`, `disk.used_pct`
  (per mount), `load.1`, `net.rx_bytes_per_s` and more. Answer "was CPU
  high last night" from the series, not from guesses.
- A2A: the `check-hosts` skill summarises the fleet in one call.

Plans cap the number of hosts (`get_plan`). The agent is open source:
<https://github.com/watchfor-io/agent>.
