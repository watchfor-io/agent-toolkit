# Post-mortems

A plan feature (`get_plan`); any member may write one.

- `get_postmortem` - the incident's post-mortem: title, status (`draft` /
  `completed`), `is_public`, severity (`minor` / `major` / `critical`),
  `root_cause_category`, `sections`, timeline and action items.
  `postmortem: null` when none exists yet.
- `update_postmortem` - creates the draft from the dashboard template on
  first use, then updates it: `title`, `severity`, `root_cause_category`,
  `status`, `sections` (only the named ones are replaced),
  `add_timeline` and `add_action_items` (appended, repeats skipped).

## Writing one

1. Collect facts: `get_incident` (timeline, root cause, duration),
   `get_monitor_checks` around the window, `list_notifications` (who was
   told when), `list_activity` (changes before it started).
2. Draft with `update_postmortem`: summary, impact (duration, which
   monitors, which status-page components), timeline, root cause, what went
   well, what didn't, action items. `add_timeline` is for what the incident
   doesn't already record - its own events (started, acknowledged,
   resolved) show in the post-mortem without being copied. `severity` is
   your assessment of the impact (`minor` / `major` / `critical`).
3. Only facts from the tools. Mark unknowns as "not known yet" and label
   follow-ups as suggestions; the user completes and publishes it.
4. Leave `status: "draft"` unless the user says it is final.

A2A: the `manage-postmortem` skill does the same.
