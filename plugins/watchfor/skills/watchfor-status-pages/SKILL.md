---
name: watchfor-status-pages
description: Reads and manages WatchFor (watchfor.io) public status pages - what customers see right now, creating and editing pages, their components (monitors by id or tag, or a mirrored third-party service such as GitHub or Stripe), and incident announcements with their update timeline (investigating, identified, monitoring, resolved). Use when the user asks what their status page says, wants a status page for a set of services, wants to change what a page shows, or needs to post, update or close a public incident notice.
---

# Status pages

A status page lives at `https://<slug>.watchfor.io` (and at
`https://watchfor.io/stats/<slug>`). **Components** are the services
visitors see: monitors grouped by id or tag, or an external service whose
public status the component mirrors. **Announcements** are incident notices
with a public timeline. Confirmed incidents on component monitors can be
published automatically (`auto_publish_incidents`).

## Read

- `list_status_pages` - every page: slug, public URL, visibility, what it
  says now (`overall_status`: `operational`, `degraded`, `major_outage`,
  `maintenance`).
- `get_status_page` - one page as visitors see it: each component's id,
  position, status and the monitors and hosts behind it (tag rules
  resolved), plus its third-party mirror.
- `list_announcements` - published incidents and maintenance notices with
  their update timeline.
- `list_third_party_services` (search by name or category) and
  `get_third_party_service` (the component names a service lists) - for a
  component that mirrors GitHub, Cloudflare, Stripe, OpenAI and the like.

## Change (write scope)

Every change here is public the moment it runs. Say what will change and
get the user's go-ahead first; for a delete, name the page or component.

**Create a page** - `create_status_page` with `slug` (3-50 lowercase
letters, digits, dashes; unique across WatchFor - taken or reserved words
are refused) and `name`; optional `description`, `public`, `password`
(6+ characters, visitors must enter it; never shown back),
`auto_publish_incidents`, `dim_untracked_days`, `theme`, `logo_position`.
The plan caps how many pages an organization has. The logo itself is
uploaded in the dashboard.

**Add components** - `create_status_page_component` per component, in the
order they should appear (each goes last): `monitor_ids` and/or
`monitor_tags` (tags also pick up monitors added later; a server joins
through its host's `monitor_id`), or `third_party_service` with optional
`third_party_components` (empty = the service's overall status). Optional
`display_mode` (`rolled_up` one line, `expanded` every monitor,
`collapsible_group`), `public_cause` (`hidden` by default - auto-published
notices say "service disruption"; `cause` names a category; `full` adds
the measured value, for internal pages only), `game_details` for game
servers.

**Edit** - `update_status_page` (settings; a new slug retires the old
address at once; `password: null` removes the password),
`update_status_page_component` (lists replace the stored ones),
`reorder_status_page_components` (every component id once, top first),
`delete_status_page_component`, `delete_status_page` (the page with all its
components and announcements - cannot be undone).

**Announce an incident** - `create_announcement`: `title` (≤200), `body`
(≤5000, becomes the first update), `status` (`investigating` default,
`identified`, `monitoring`, `resolved`), `severity` (`minor` default,
`major`, `critical`), `affected_component_ids` (components of this page),
optional `affected_monitor_ids` (a subset of their monitors).

**Keep it moving** - `post_announcement_update` adds a timeline entry with
`body` and the new `status`; `resolved` closes it. Each call adds an entry,
so send one per real update. `update_announcement` fixes the title,
severity or affected components without a new entry.
`delete_announcement` takes the notice off the public page. Planned work
is announced through maintenance windows, not announcements.

## Writing for customers

- Draft the text and show it to the user before publishing - it is public.
- Plain words: what is affected, since when, what customers can do, when
  the next update comes. No internal hostnames, IPs, error dumps or blame.
- Keep the timeline moving: investigating → identified → monitoring →
  resolved, each with a short update.

## Without MCP (REST)

The same operations are in the REST API (`Authorization: Bearer …`, base
`https://watchfor.io/api/v1`): `POST /status-pages` (components can be sent
inline), `PATCH` / `DELETE /status-pages/{id}`,
`/status-pages/{id}/components` (+ `/{componentId}`, `/reorder`),
`/third-party-services` (+ `/{slug}`), `/status-pages/{id}/announcements`
(+ `/{announcementId}`; `PATCH` with `body` + `status` posts an update).
Use `Idempotency-Key` on POSTs from scripts so a retry doesn't post twice.

Docs: <https://watchfor.io/docs/status-pages> · <https://watchfor.io/docs/api/status-pages>
