# Creating & Managing Teams

Create teams via the Dashboard or the WebSocket API. The system records the lead and members, injects `TEAM.md` into the lead's system prompt, and wires up task board access for all members.

## Quick Start

**Create a team** with lead agent and members:

**Via WebSocket RPC** (`teams.create`):

```json
{
  "name": "Research Team",
  "lead": "researcher_agent",
  "members": ["analyst_agent", "writer_agent"],
  "description": "Parallel research and writing"
}
```

**Dashboard**: Teams → Create Team → Select Lead → Add Members → Save

The Teams list page supports a **card/list toggle** for switching between visual card layout and a compact list view.

## What Happens on Creation

When you create a team, the system:

1. **Validates** lead and member agents exist
2. **Creates team record** with `status=active`
3. **Adds lead as a member** with `role=lead`
4. **Adds each member** with `role=member`
5. **Injects TEAM.md** into the lead's system prompt with full orchestration instructions
6. **Enables task board** for all team members

Creating a team does not create agent links. The lead assigns work with `team_tasks`, which needs no link. If the lead should also be able to call the `delegate` tool on a member, add a link yourself with `agents.links.create`:

```json
{
  "sourceAgent": "researcher_agent",
  "targetAgent": "analyst_agent",
  "direction": "outbound"
}
```

## Team Lifecycle

```mermaid
flowchart TD
    CREATE["Admin creates team<br/>(name, lead, members)"] --> INJECT["TEAM.md auto-injected<br/>into lead's system prompt"]
    INJECT --> READY["Team ready for use"]

    READY --> MANAGE["Admin manages team"]
    MANAGE --> ADD["Add member<br/>→ TEAM.md refreshed"]
    MANAGE --> REMOVE["Remove member<br/>→ TEAM.md refreshed"]
    MANAGE --> DELETE["Delete team<br/>→ record hard-deleted from DB"]
```

## Managing Team Membership

Manage members on the team's page in the Dashboard, or with these WebSocket RPC methods.

**Add a member** (`teams.members.add`; `role` is `member` by default, or `reviewer`):

```json
{
  "teamId": "550e8400-e29b-41d4-a716-446655440000",
  "agent": "analyst_agent",
  "role": "member"
}
```

**Remove a member** (`teams.members.remove`; `agentId` accepts an agent key or UUID):

```json
{
  "teamId": "550e8400-e29b-41d4-a716-446655440000",
  "agentId": "analyst_agent"
}
```

Agent links you created by hand are not changed when members are added or removed.

**List team members** (`teams.get` returns the team and its `members`):

```json
{
  "teamId": "550e8400-e29b-41d4-a716-446655440000"
}
```

Member info returned by the API is enriched with full **agent metadata** (display name, emoji, description, model) so the dashboard can render rich member cards.

## Lead vs Member Roles

| Capability | Lead | Member |
|-----------|------|--------|
| Receives TEAM.md | Yes (full orchestration instructions) | Shorter version, in dispatched task sessions only |
| Creates tasks on board | Yes | No |
| Delegates tasks to members | Yes | No |
| Executes delegated tasks | No | Yes |
| Reports progress via task board | No | Yes |
| Comments on tasks | Yes | Yes |
| Spawn / delegate access | Yes | No |
| Self-assign tasks | No | N/A |

> **Note**: The lead agent cannot self-assign tasks. Attempting to do so is rejected to prevent a dual-session loop where the lead acts as both coordinator and executor.

Members work within the team structure. They do not have spawn or delegate capabilities — their role is to execute assigned tasks and report results.

## Team Settings & Access Control

Teams support fine-grained access control and behavior configuration via settings JSON:

```json
{
  "version": 2,
  "allow_user_ids": ["user_123", "user_456"],
  "deny_user_ids": [],
  "allow_channels": ["telegram", "slack"],
  "deny_channels": [],
  "followup_interval_minutes": 30,
  "followup_max_reminders": 3,
  "escalation_mode": "notify_lead",
  "escalation_actions": [],
  "workspace_scope": "isolated",
  "workspace_quota_mb": 500,
  "blocker_escalation": {
    "enabled": true
  }
}
```

**Access control fields**:
- `allow_user_ids`: Only these users can trigger team work (empty = open access)
- `deny_user_ids`: Block these users (deny takes priority over allow)
- `allow_channels`: Only messages from these channels trigger team work (empty = open)
- `deny_channels`: Block messages from these channels

System channels (`teammate`, `system`) always pass access checks regardless of settings.

**Version**:
- `version`: Set it to `2` to turn on follow-up reminders and the automatic recovery of stuck and stale tasks. When it is missing or lower, these background checks skip the team

**Follow-up & escalation fields**:
- `followup_interval_minutes`: Minutes between auto follow-up reminders on in-progress tasks
- `followup_max_reminders`: Maximum number of follow-up reminders per task
- `escalation_mode`: How to handle stale tasks — `"notify_lead"` (send notification) or `"fail_task"` (auto-fail the task)
- `escalation_actions`: Additional actions to take on escalation

**Blocker escalation**:
- `blocker_escalation.enabled`: Whether the lead receives an escalation message when a blocker comment fails a task (default: `true`)

When a member posts a blocker comment on an in-progress task, the task is always auto-failed. With `blocker_escalation` enabled (default), the lead also receives an escalation message with the blocker reason and retry instructions. Setting `enabled: false` turns off only that message: the task still fails.

**Workspace fields**:
- `workspace_scope`: `"isolated"` (default, per-conversation folders) or `"shared"` (all members share one folder)
- `workspace_quota_mb`: Disk quota for team workspace in megabytes

**Other fields**:
- `notifications`: Which task events are sent to the chat channel, and how. See [Team Notification Settings](./team-messaging.md#team-notification-settings)

**Set team settings** (`teams.update`; the `settings` object you send replaces the stored one, so include every field you want to keep, `version` too):

```json
{
  "teamId": "550e8400-e29b-41d4-a716-446655440000",
  "settings": {
    "version": 2,
    "allow_user_ids": ["user_123"],
    "allow_channels": ["telegram"],
    "blocker_escalation": {"enabled": true}
  }
}
```

## Team Status

Teams have a `status` field. New teams are created as `active`, and no operation changes the status, so a team cannot be archived or disabled.

To remove a team, use the delete operation — it hard-deletes the record from the database. There is no `deleted` status.

**Delete a team** (`teams.delete`):

```json
{
  "teamId": "550e8400-e29b-41d4-a716-446655440000"
}
```

## Team Members in System Prompt

When a team is active, GoClaw injects a `## Team Members` section into the lead agent's system prompt listing everyone on the team. Each entry shows the agent key, display name, role, and expertise summary (cut to 80 characters):

```
## Team Members

Your team (use agent_key as assignee in team_tasks):
- researcher_agent (Research Expert) [lead] — Research planning and synthesis
- analyst_agent (Data Analyst) [member] — Data analysis and visualization
- writer_agent (Content Writer) [member] — Technical writing
```

This lets the lead assign tasks to the correct agent by key without guessing. The section updates automatically when members are added or removed.

## Lead Workspace Resolution

When a team task is dispatched, the lead agent resolves the per-team workspace directory for both lead and member agents. This resolution is transparent — agents use normal file paths and the **WorkspaceInterceptor** rewrites requests to the correct team workspace context automatically.

For isolated scope (`workspace_scope: "isolated"`), each conversation gets its own folder. For shared scope, all members read and write to the same team directory.

## Media Auto-Copy

When a task is created from a conversation that includes media files (images, documents), GoClaw automatically copies those files to the team workspace at `{team_workspace}/attachments/`. Hard links are used when possible for efficiency, with a copy fallback. Files are validated and saved with restrictive permissions (0640).

## TEAM.md Injection

`TEAM.md` is a virtual file generated dynamically at agent resolution time — not stored on disk. It is injected into the system prompt wrapped in `<system_context>` tags.

**Lead's TEAM.md** includes:
- Team name and description
- Teammate list with roles and expertise
- **Workflow**: check the board first, then create tasks with an `assignee` — the system dispatches them
- **Task planning**: create the whole task graph in one batch, using `blocked_by` for dependencies
- Follow-up reminder guidance

**Members' TEAM.md** (only in sessions started by a dispatched task) includes:
- Team name and teammate list
- Instructions to focus on delegated work
- How to report progress via `team_tasks(action="progress", percent=50, text="...")`
- How to comment on the task and report a blocker (or request help from a teammate, if member requests are enabled)

The context refreshes automatically when team configuration changes (members added/removed, settings updated).

## Next Steps

- [Task Board](./task-board.md) - Create and manage tasks
- [Team Messaging](./team-messaging.md) - Communicate between members
- [Delegation & Handoff](./delegation-and-handoff.md) - Orchestrate work

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
