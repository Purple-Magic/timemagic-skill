# Collaborative projects

A project has exactly one **owner** and any number of **members**. A project with only its owner is
personal; it becomes collaborative when the first invited person accepts. Never assume the token's
user owns every project they can see: `GET /api/projects` returns owned **and** shared projects, and
each project carries `role` (`owner` | `member`), `owner_uuid` and `collaborative`.

## Who can do what

| Action | Owner | Member |
|---|---|---|
| Read the project and all its content (tasks, time, reports, estimates) | yes | yes |
| Create/edit/move/delete tasks, track time, create reports and estimations | yes | yes |
| Change who a task is assigned to | yes | yes |
| Edit project settings (name, description, prefix, type, rate), goals, payments, estimation coefficients | yes | **no** (`403`) |
| Delete the project | yes | **no** (`403`) |
| Change a report/estimation's sharing (visibility, recipients) | yes | no |
| Invite, resend, revoke invitations; remove members; transfer ownership | yes | no (`403`) |
| See member email addresses and pending invitations | yes | no |
| Leave the project | no (transfer ownership first) | yes |

A pending invitation grants no access. Telemagic content follows the user's own Telemagic access,
never project membership alone.

## Sharing a project is a decision for the user

Joining gives a person access to **everything** in the project, now and in the future: tasks and
descriptions, tracked time, reports, estimates. **Never invite anyone on your own initiative.** Tell
the user exactly that, name the email address and the project, get an explicit "yes", and only then
send `acknowledged_sharing_consequences: true`. The same applies to `confirm: true` on an ownership
transfer: describe the consequences (the owner becomes a regular member and loses settings,
deletion, member management and ownership) and wait for an explicit "yes".

## Endpoints

All under `/api/projects/:uuid` (the three-letter prefix also works).

- `GET members` → `{ project_uuid, role, owner: {uuid, name[, email]}, members: [...][, invitations: [...]] }`.
  `email` and `invitations` only for the owner.
- `POST invitations` body `{"email": "...", "acknowledged_sharing_consequences": true}` → `201` with the
  invitation (`uuid`, `email`, `state`, `expires_at`). Without the acknowledgement: `422`. Non-owner: `403`.
  Duplicate pending invitation or already a participant: `422`.
- `POST invitations/:invitation_uuid/resend` — new link, old link stops working.
- `DELETE invitations/:invitation_uuid` — revoke.
- `DELETE members/:member_uuid` — owner removes a member → `204`. Their tasks return to the owner; their
  tracked time stays attributed to them.
- `DELETE membership` — the caller leaves → `204` (`422` for the owner).
- `POST ownership_transfer` body `{"member_uuid": "...", "confirm": true}` — only an existing member.
  Tasks and assignments are not changed.

The invitee accepts by email link (signing in or registering first); the API cannot accept on their
behalf.

## Task assignees

In a collaborative project every task has an assignee. Responses carry `assignee_uuid` and
`assignee_name`. Send `assignee_uuid` (a participant's user uuid from `members`) on create/update;
inside the REST body it goes in the `task` object like the other task fields:
`{"task": {"name": "...", "assignee_uuid": "..."}}`. Omit it to default to the person acting through the
token (a member creating a task is its assignee; if the token user is not a participant, the owner).
A non-participant is rejected with `422`. When collaboration starts, tasks without an assignee are
assigned to the owner; when a member leaves, their tasks go to the owner. Transferring ownership
does not reassign tasks.

## MCP tools

`list_project_members`, `invite_project_member`, `resend_project_invitation`, `revoke_project_invitation`,
`remove_project_member`, `leave_project`, `transfer_project_ownership`; `create_task` / `update_task` accept
`assignee_uuid`. They enforce the same owner-only rules as REST.

## Limits to know about

- Task identifier prefixes are unique per owner. If you belong to projects of different owners with
  the same prefix, a prefix lookup may be ambiguous: use the project/task `uuid`.
- Task status (`in_progress`, ...) is shared by everyone in the project; time entries keep their author.
