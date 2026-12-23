# Task Board

The task board is a shared work tracker accessible to all team members. Tasks can be created with priorities, dependencies, and blocking constraints. The lead creates tasks with an assignee, the system dispatches them automatically after the lead's turn, and members work independently and mark them complete with results.

The dashboard renders the board as a **Kanban layout** with columns per status. The board toolbar includes a workspace button and agent emoji display for quick identification of who owns each task.

## Task Lifecycle

```mermaid
flowchart TD
    PENDING["Pending<br/>(just created)"] -->|dispatch or claim| IN_PROGRESS["In Progress<br/>(agent working)"]
    PENDING -->|blocked_by set| BLOCKED["Blocked<br/>(waiting for dependencies)"]
    BLOCKED -->|all blockers finished| PENDING
    IN_PROGRESS -->|complete| COMPLETED["Completed<br/>(with result)"]
    IN_PROGRESS -->|review| IN_REVIEW["In Review<br/>(awaiting approval)"]
    IN_REVIEW -->|approve| COMPLETED
    IN_REVIEW -->|reject by lead| IN_PROGRESS
    IN_REVIEW -->|reject in dashboard| CANCELLED["Cancelled"]
    PENDING -->|cancel| CANCELLED
    IN_PROGRESS -->|cancel| CANCELLED
    IN_PROGRESS -->|agent error| FAILED["Failed<br/>(error)"]
    IN_PROGRESS -->|lock expired| PENDING
    PENDING -->|over 2 hours| STALE["Stale<br/>(timed out)"]
    IN_REVIEW -->|over 4 hours| STALE
    FAILED -->|retry| IN_PROGRESS
    STALE -->|retry| IN_PROGRESS
```

The lock-expired and stale transitions, like follow-up reminders, run only for teams whose settings contain `"version": 2` (see [Team Settings](./creating-managing-teams.md#team-settings--access-control)).

## Core Tool: `team_tasks`

All team members access the task board via the `team_tasks` tool. Available actions:

| Action | Required Params | Description |
|--------|-----------------|-------------|
| `list` | `action` | Show tasks (default filter: all statuses; page size: 30) |
| `get` | `action`, `task_id` | Get full task detail with comments, events, attachments (result: 8,000 char limit) |
| `create` | `action`, `subject`, `assignee` | Create new task (lead only); `assignee` is **mandatory**; optional: `description`, `priority`, `blocked_by`, `require_approval` |
| `claim` | `action`, `task_id` | Atomically claim a pending task that has no owner (tasks created through this tool always have one) |
| `complete` | `action`, `task_id`, `result` | Mark task done with result summary |
| `cancel` | `action`, `task_id` | Cancel task (lead only); optional: `text` (reason) |
| `search` | `action`, `query` | Hybrid search (full-text, plus embeddings when an embedding provider is configured); returns up to 5 tasks (check before creating to avoid duplicates) |
| `review` | `action`, `task_id` | Submit in-progress task for review; transitions to `in_review` (owner only) |
| `approve` | `action`, `task_id` | Approve a task in review → `completed` (lead/admin only) |
| `reject` | `action`, `task_id` | Reject a task in review (lead only): the task is dispatched again to its assignee, and becomes `cancelled` only if it has no assignee or cannot be reset; optional: `text` (reason, saved as a comment) |
| `comment` | `action`, `task_id`, `text` | Add a comment; use `type="blocker"` to flag a blocker (auto-fails the task + escalates to the lead) |
| `progress` | `action`, `task_id`, `percent` | Update progress 0-100 (owner only); optional: `text` (step description) |
| `update` | `action`, `task_id` | Update task subject or description (lead only) |
| `attach` | `action`, `task_id`, `path` | Attach a workspace file to a task; `path` is relative to the team workspace |
| `ask_user` | `action`, `task_id`, `text` | Set a periodic follow-up reminder sent to user (owner only) |
| `clear_ask_user` | `action`, `task_id` | Clear ask_user reminders (owner or lead) |
| `retry` | `action`, `task_id` | Re-dispatch a `stale` or `failed` task to its assignee right away; status becomes `in_progress` (lead only) |

Assigning and deleting tasks are not `team_tasks` actions. Do them in the dashboard, or with the WebSocket methods `teams.tasks.assign` and `teams.tasks.delete`.

## Create a Task

**Lead creates a task** for members to work on:

> **Note**: The `assignee` field is **mandatory** at task creation. Omitting it returns an error: `"assignee is required — specify which team member should handle this task"`.

> **Note**: Agents must call `search` or `list` before `create` to avoid duplicate tasks. Creating without checking first returns an error prompting the search.

```json
{
  "action": "create",
  "subject": "Extract key points from research paper",
  "description": "Read the PDF and summarize main findings in bullet points",
  "priority": 10,
  "assignee": "researcher",
  "blocked_by": []
}
```

**Response**:
```
Task created: Extract key points from research paper (id=<uuid>, task_number=1, status=pending, assignee=Researcher)
```

Each task also gets an `identifier` (e.g. `T-001-ab12`), a short human-readable reference built from the task number and the last 4 characters of the task ID. It appears in `list`, `search`, and `get` results.

**With dependencies** (blocked_by):

```json
{
  "action": "create",
  "subject": "Write summary",
  "priority": 5,
  "assignee": "writer_agent",
  "blocked_by": ["<first-task-uuid>"]
}
```

This task stays `blocked` until the first task finishes. When the blocker is completed, failed, or cancelled, this task automatically transitions to `pending` and is dispatched to its assignee.

**With approval required** (require_approval):

```json
{
  "action": "create",
  "subject": "Deploy to production",
  "assignee": "devops_agent",
  "require_approval": true
}
```

The task is created directly in `in_review` and is not dispatched to the assignee. Approving it moves it straight to `completed`, so the member does no work on it. To have a member do the work and then wait for approval, leave `require_approval` out and tell the member to call `review` — see [Review Workflow](#review-workflow).

## Claim & Complete a Task

**Dispatched tasks need no claim**: they are already `in_progress` and owned by the member who receives them. Claiming applies only to pending tasks with no owner, such as unassigned tasks created in the dashboard.

**Member claims an unassigned pending task**:

```json
{
  "action": "claim",
  "task_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Atomic claiming**: Database ensures only one agent succeeds. If two agents try to claim the same task, one gets `claimed successfully`; the other gets `failed to claim task` (someone else beat you).

**Member completes the task**:

```json
{
  "action": "complete",
  "task_id": "550e8400-e29b-41d4-a716-446655440000",
  "result": "Extracted 12 key findings:\n1. Main hypothesis confirmed\n2. Data suggests..."
}
```

**Auto-claim**: You can skip the claim step. Calling `complete` on an unassigned pending task auto-claims it (one API call instead of two).

> **Note**: Members are told to call `complete` when they finish a dispatched task. If a member's run ends normally without calling `complete` or `review`, the system completes the task with the member's final response. If the run ends with an error, the task becomes `failed`.

## Task Delete

Terminal-status tasks (completed, cancelled, failed) can be hard-deleted from the board. Use the delete button in the dashboard's task detail view, or the WebSocket method `teams.tasks.delete`:

```json
{
  "teamId": "123e4567-e89b-12d3-a456-426614174000",
  "taskId": "550e8400-e29b-41d4-a716-446655440000"
}
```

Agents cannot delete tasks: `team_tasks` has no `delete` action. Delete is only permitted when the task is in a terminal state. Attempting to delete an active task returns an error. A `team.task.deleted` WebSocket event is emitted on success.

## Task Dependencies & Auto-Unblock

When you create a task with `blocked_by: [task_A, task_B]`:
- Task status is set to `blocked`
- Task remains unclaimable
- When **all** blockers have finished, task automatically transitions to `pending` and is dispatched to its assignee
- `failed` and `cancelled` blockers count as finished too, so a dependent task can run without its prerequisite's result

```mermaid
flowchart LR
    A["Task A<br/>Research"] -->|complete, fail, or cancel| A_DONE["Task A: finished"]
    B["Task B<br/>Analysis"] -->|complete, fail, or cancel| B_DONE["Task B: finished"]

    C["Task C: blocked<br/>blockers=[A,B]"]

    A_DONE --> UNBLOCK["Check blockers"]
    B_DONE --> UNBLOCK
    UNBLOCK -->|all done| C_READY["Task C: pending<br/>(then dispatched)"]
```

**Blocked_by validation**: The system validates that `blocked_by` references do not create circular dependencies or reference tasks in terminal states that would make the block unresolvable.

## Blocker Escalation

When a member is stuck, they post a blocker comment:

```json
{
  "action": "comment",
  "task_id": "550e8400-...",
  "text": "Cannot find API documentation",
  "type": "blocker"
}
```

What happens automatically:
1. Comment saved with `comment_type='blocker'`
2. Task **auto-fails** (`in_progress` → `failed`)
3. Member's session is cancelled; UI dashboard updates in real-time
4. **Lead receives an escalation message** from `system:escalation` with the blocked member name, task number, blocker reason, and a `retry` instruction

The lead can then fix the issue and re-dispatch:

```json
{
  "action": "retry",
  "task_id": "550e8400-..."
}
```

The escalation message is enabled by default. Turn it off per team via settings: `{"blocker_escalation": {"enabled": false}}`. This disables only step 4: the task still auto-fails.

## Review Workflow

When a member's work needs approval, ask for it in the task description so that the member calls `review` instead of `complete`:

1. **Member submits**: `action="review"` → task moves to `in_review`
2. **Lead or human approves** (`action="approve"`, or the dashboard) → task moves to `completed`
3. **Rejection** depends on who rejects:
   - **Lead** (`action="reject"`) → the reason is saved as a comment and the task is dispatched again to its assignee
   - **Human** (dashboard) → task moves to `cancelled` with the reason; it is not dispatched again

If the member calls `complete` instead, the task moves directly to `completed` (no in_review stage).

**Filtering**: The dashboard supports filtering by all task statuses including `in_review`, `cancelled`, and `failed`. The default status filter shows **all** tasks (page size: 30).

## List & Search

**List tasks** (default shows all statuses, 30 per page):

```json
{
  "action": "list"
}
```

**Filter by status**:

```json
{
  "action": "list",
  "status": "in_review"
}
```

Valid `status` filter values:

| Value | Returns |
|-------|---------|
| `""` or `"all"` (default) | All tasks regardless of status |
| `"active"` | Everything except completed and cancelled: pending, in_progress, blocked, in_review, failed, stale |
| `"completed"` | Completed and cancelled tasks |
| `"in_review"` | Tasks awaiting approval |

**Search** for specific tasks:

```json
{
  "action": "search",
  "query": "research paper"
}
```

Returns at most 5 matching tasks, without their result text. Use `action=get` for the result.

## Priority & Ordering

Tasks are ordered by priority (highest first), then by creation time. Higher priority = gets sorted to top of list:

```json
{
  "action": "create",
  "subject": "Urgent fix needed",
  "assignee": "fixer_agent",
  "priority": 100
}
```

## User Scoping

Access differs by channel:

- **Delegate/system channels**: See all team tasks
- **End users**: See only tasks they triggered (filtered by user ID)

Results are truncated:
- `action=list`: Results not shown (use `get` for full)
- `action=get`: 8,000 characters max
- `action=search`: Up to 5 tasks, results not shown (use `get` for full)

## Get Full Task Details

```json
{
  "action": "get",
  "task_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Response** includes:
- Full task metadata (including `identifier`, `status`, `priority`, `progress_percent`)
- Complete result text (truncated at 8,000 chars if needed)
- Owner agent key and display name with emoji
- Timestamps
- Comments, audit events, and attachments (if any)

## Cancel a Task

**Lead cancels a task**:

```json
{
  "action": "cancel",
  "task_id": "550e8400-e29b-41d4-a716-446655440000",
  "text": "User request changed, no longer needed"
}
```

Note: the cancel reason is passed via the `text` parameter (not `reason`).

**What happens**:
- Task status → `cancelled`
- If delegation is running for this task, it's stopped immediately
- Any dependent tasks (with `blocked_by` pointing here) become unblocked

## Improved Task Dispatch Concurrency

Task dispatch uses a post-turn queue to avoid race conditions: tasks created by the lead during a turn are queued and dispatched together after the turn ends. This means:

- Dependencies set via `blocked_by` are fully resolved before any dispatch fires
- Only one task per assignee is dispatched per round (priority-ordered) to prevent cancellation conflicts
- Results of finished blockers are automatically appended to the dispatch content for unblocked tasks

## Best Practices

1. **Create tasks together**: Create all related tasks in one turn (lead only)
2. **Always set assignee**: The `assignee` field is mandatory — specify the team member at creation
3. **Search before creating**: Use `action=search` to check for similar tasks before creating to avoid duplicates
4. **Use priority**: Set priority based on urgency (100 = urgent, 10 = high, 0 = normal)
5. **Add dependencies**: Link related tasks with `blocked_by` to enforce order
6. **Include context**: Write clear descriptions so members know what to do
7. **Use blocker comments**: If stuck, post a `type="blocker"` comment — the lead is automatically notified
8. **Delete completed clutter**: Delete terminal tasks in the dashboard to keep the board clean

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
