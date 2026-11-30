# Tags

Tags are short, reusable, **project-scoped** labels on tasks: topic, priority, initiative, or product version (`v3.5.0`). A task has zero or more tags; a tag belongs to exactly one project (names are unique per project, ignoring case; the same name may exist in other projects). Names are free text up to 50 characters. They are not translated.

## Endpoints (MCP tool in brackets)

| Action | Request |
|---|---|
| List / search project tags with task counts [`list_project_tags`] | `GET /api/projects/:project_id/tags?query=` |
| Find or create (idempotent) [`create_project_tag`] | `POST /api/projects/:project_id/tags` `{"name": "v3.5.0"}` |
| Rename, owner only [`rename_project_tag`] | `PATCH /api/projects/:project_id/tags/:uuid_or_name` `{"name": "..."}` |
| Delete, owner only; tasks are kept [`delete_project_tag`] | `DELETE /api/projects/:project_id/tags/:uuid_or_name` |
| Add tags, keeps existing [`set_task_tags` mode `add`] | `POST /api/tasks/:task/tags` `{"tags": ["v3.5.0"]}` |
| Remove some tags [mode `remove`] | `DELETE /api/tasks/:task/tags` `{"tags": ["v3.5.0"]}` |
| Replace the whole collection [mode `replace`] | `PUT /api/tasks/:task/tags` `{"tags": [...]}` |
| Create a task with tags [`create_task` `tags`] | `POST /api/projects/:project_id/tasks` `{"task": {"name": "...", "tags": ["v3.5.0"]}}` |
| Filter tasks [`list_tasks` `tags`, `tag_match`, `untagged`] | `GET /api/projects/:project_id/tasks?tags=v3.5.0,Security&tag_match=any\|all` or `?untagged=true` |

Tags are referenced by uuid or by name (case-insensitive). Unknown names are created on add. Task responses carry `tags: [{uuid, name}]` (MCP: names). Updating other task fields never touches tags. Tags of another project are never attached (names are resolved inside the task's project). Moving a task to another project drops its tags.

## Behavioural rules (mandatory)

1. **Discover first.** Before tagging or creating a tag, call `list_project_tags` for that project (one call per project, reuse the result across all tasks in the request).
2. **Reuse naming conventions.** If the project uses `v3.5.0`, never create `Release 3.5.0`, `Version 3.5.0` or `3.5` for the same version; use the existing tag. Keep genuinely different versions separate (`v3.5.0` is not `v3.6.0`).
3. **Explicit version context: tag without asking.** "Create tasks for notifications in version 3.5" means: find the project's tag for 3.5 (or create one in the project's existing style, e.g. `v3.5.0` only if the style and the full number are clear; otherwise use what the user said, e.g. `v3.5`) and put it on every task created for that version, in the same `create_task` call.
4. **Implicit release context: suggest, don't invent.** If the user talks about a coming release or features meant to ship together but names no version, ask once: "Would you like me to group these tasks under a release tag so you can track everything planned for this release?" Never invent version numbers or release names.
5. **Never silently drop tags.** To add a tag use `add` (or `add_tags`), never `replace`/`tags` on an existing task. `replace` only when the user asks for exactly that collection. Remove only the tags the user named.
6. **Keep the set small.** Tag by version, initiative, technical debt, security, performance, localization, accessibility, customer feedback or a clearly related group. Do not tag every task or every keyword; prefer existing tags over new ones.
7. **Find a release's scope** with `tags=<version>`; `tag_match=all` for "v3.5.0 and Security"; `untagged=true` for tasks nobody grouped.
8. **Owner-only.** Renaming and deleting tags is for the project owner (members get `403`); any participant can assign tags. Confirm with the user before deleting a tag (the response says how many tasks lost it).

## Example

User: "Add tasks for push notifications and dark mode fixes to the 3.5 release in Acme."
1. `list_project_tags` -> project already has `v3.5.0`, `v3.4.0`, `Security`.
2. `create_task` twice with `tags: ["v3.5.0"]` (reuse, do not create `3.5`).
3. Report: "Created ACM-41 and ACM-42, both tagged `v3.5.0`."
