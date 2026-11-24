---
name: watchfor-status-pages
description: Reads and manages WatchFor (watchfor.io) public status pages - what customers see right now, components and the monitors behind them, and incident announcements with their update timeline (investigating, identified, monitoring, resolved). Use when the user asks what their status page says, wants to create a status page for a set of services, or needs to post, update or close a public incident notice.
---

# Status pages

A status page lives at `https://watchfor.io/stats/<slug>` (or the
customer's own subdomain). **Components** group monitors (by id or tag)
into the services visitors see; **announcements** are incident notices
with a public timeline. Confirmed incidents on component monitors can be
published automatically (`autoPublishIncidents`).

## Read (MCP)

- `list_status_pages` - every page: slug, public URL, visibility, what it
  says now (`overall_status`: `operational`, `degraded`, `major_outage`,
  `maintenance`).
- `get_status_page` - one page as visitors see it: each component's
  status and the monitors and hosts behind it (tag rules resolved).
- `list_announcements` - published incidents and maintenance notices with
  their update timeline.

## Change (REST only, write scope)

Creating and editing pages and announcements isn't in the MCP tools; call
the REST API (`Authorization: Bearer …`, base `https://watchfor.io/api/v1`).

**Create a page** - `POST /status-pages`:

```json
{
  "slug": "acme",
  "name": "Acme Cloud Status",
  "components": [
    { "name": "Website", "monitorTags": ["prod-web"] },
    { "name": "API", "monitorIds": ["<monitor id>"] }
  ]
}
```

`slug`: 3–50 lowercase letters, digits, dashes, globally unique (taken or
reserved → 409). Up to 50 components of `{ name, description?, monitorIds?,
monitorTags? }` in display order; a server goes on a component through its
host's `monitor_id`. Optional `isPublic`, `autoPublishIncidents`,
`dimUntrackedDays`, `theme` (`light` / `dark` / `auto`). The plan's page
limit is a 403.

`PATCH /status-pages/{id}` changes `slug`, `name`, `description`,
`isPublic`, `autoPublishIncidents`, `dimUntrackedDays`, `theme`; a slug
change retires the old URL at once. `DELETE /status-pages/{id}` removes the
page - confirm first. Components after creation, password, logo and
custom subdomain are dashboard-only.

**Announce an incident** - `POST /status-pages/{id}/announcements`:
`title` (≤200), `body` (≤5000, becomes the first update), `status`
(`investigating` default, `identified`, `monitoring`, `resolved`),
`severity` (`minor` default, `major`, `critical`),
`affectedComponentIds` (components of this page).

**Post an update** - `PATCH /status-pages/{id}/announcements/{announcementId}`
with both `body` and `status`; `status: "resolved"` closes it.
`DELETE …/announcements/{announcementId}` removes it from the public page.
Title and severity can't be edited after posting; maintenance notices come
from maintenance windows (dashboard publishing).

## Writing for customers

- Draft the text and show it to the user before publishing - it is public.
- Plain words: what is affected, since when, what customers can do, when
  the next update comes. No internal hostnames, IPs, error dumps or blame.
- Keep the timeline moving: investigating → identified → monitoring →
  resolved, each with a short update.
- Use `Idempotency-Key` on POSTs from scripts so a retry doesn't post twice.

Docs: <https://watchfor.io/docs/status-pages> · <https://watchfor.io/docs/api/status-pages>
