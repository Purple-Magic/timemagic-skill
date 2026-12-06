# Collections (dashboard lists)

Collections return the **same objects in the same order** as the TimeMagic dashboard widgets of the same name. Use them when the user asks "what can I start tracking?", "what did I work on recently?", "what's due soon / overdue?" - the answer is exactly what they see on their dashboard, with no filtering or sorting on your side.

Both endpoints are read-only `GET` requests, need an active subscription and follow the usual rate limit (5 requests/minute). Do not re-sort or re-filter the result: the order is the point.

## `GET /api/collections/start_tracking` (Start Tracking widget)

Tasks and activities tracking **right now** come first, then the most recently tracked ones (up to 5 recent; completed and archived tasks are skipped).

```json
[
  { "type": "task", "tracking": true, "tracking_started_at": "2026-12-06T09:00:00.000Z",
    "resource": { "uuid": "...", "name": "Fix login", "identifier": "DEV-42", "project_uuid": "..." } },
  { "type": "activity", "tracking": false, "tracking_started_at": null,
    "resource": { "uuid": "...", "name": "Reading" } }
]
```

- `type`: `task` or `activity`. `resource` has the same fields as `GET /api/tasks/:id` or `GET /api/activities/:id`.
- To start tracking an item from the list, use the events in `tasks.md` / `activities.md` with `resource.uuid` (or the task `identifier`). Only do it when the user asked to start.

## `GET /api/collections/upcoming_tasks` (Upcoming Tasks widget)

Unfinished tasks of active projects whose deadline is overdue or coming up soon, ordered by deadline (earliest first).

```json
[
  { "date_label": "Today", "time_label": "5:00 PM", "status": "today",
    "project_name": "Acme Invoice Portal",
    "task": { "uuid": "...", "name": "Send invoice", "identifier": "ACME-7", "deadline": "..." } }
]
```

- `status`: `overdue`, `today` or `upcoming` (the widget's red, yellow and green dot). `date_label` / `time_label` are display strings in the widget's format.
- `task` has the same fields as `GET /api/tasks/:id`; use `task.uuid` or `task.identifier` for follow-up calls.

## Example

```bash
curl -s -H "Authorization: Bearer $TIMEMAGIC_API_TOKEN" -H "X-TimeMagic-API-Version: 1" \
  https://time-app.purple-magic.com/api/collections/upcoming_tasks
```

If a list is empty the widget is empty too: say so, do not fall back to another endpoint to invent results.
