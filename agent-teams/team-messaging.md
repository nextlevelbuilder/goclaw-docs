# Team Messaging

Team members communicate through comments on tasks. The lead and the members use the `comment` action of the `team_tasks` tool, and GoClaw delivers a member's comments to the lead together with the task result. There is no separate mailbox or direct-message tool.

## Task Comments

| Param | Required | Description |
|-------|----------|-------------|
| `action` | Yes | `comment` |
| `task_id` | For the lead | Task UUID. A member working on a dispatched task can leave it out — the current task is used |
| `text` | Yes | Comment text, up to 10,000 characters |
| `type` | No | `note` (default) or `blocker` |

## Post a Comment

**Member comments on the current task**:

```json
{
  "action": "comment",
  "text": "Two of the five sources are paywalled, so I used the public summaries."
}
```

**What happens**:
1. Comment is saved on the task
2. A `team.task.commented` event is broadcast to the UI
3. When the member's run ends, the 5 most recent comments are added to the result announced to the lead

**Response**:
```
Comment added to task #3 "Extract key points" (id: <uuid>). Your comment will be included in the task report sent to the leader. Continue working on the task.
```

A member that is already running does not see new comments from the lead. To redirect the work, wait for the result and then create a follow-up task, or cancel the task and create a new one.

**Cross-team protection**: You can only comment on tasks of your own team. Other task IDs fail with `"task does not belong to your team"`.

## Report a Blocker

A comment with `type="blocker"` fails the task and tells the lead what is missing:

```json
{
  "action": "comment",
  "type": "blocker",
  "text": "I need the raw dataset for step 2."
}
```

See [Blocker Escalation](./task-board.md#blocker-escalation) for the full flow.

## Ask a Teammate for Help

Members cannot message each other directly. If the team allows member requests, a member can create a `request` task for a teammate:

```json
{
  "action": "create",
  "task_type": "request",
  "subject": "Review the methodology section",
  "assignee": "analyst_agent"
}
```

Member requests are off by default. Turn them on in the team settings:

```json
{
  "member_requests": {
    "enabled": true,
    "auto_dispatch": true
  }
}
```

With `auto_dispatch: false` (default), the request is created as `pending` instead of being dispatched to the teammate right away.

## Read Comments

`team_tasks(action="get", task_id="<uuid>")` returns the task with its comments, events, and attachments.

## Domain Event Bus

In addition to task events, GoClaw uses a typed **Domain Event Bus** (`eventbus.DomainEventBus`) for internal event propagation across the v3 pipeline. This is separate from the channel message bus used for routing.

The domain event bus is defined in `internal/eventbus/domain_event_bus.go`:

```go
type DomainEventBus interface {
    Publish(event DomainEvent)                                    // non-blocking enqueue
    Subscribe(eventType EventType, handler DomainEventHandler) func() // returns unsubscribe fn
    Start(ctx context.Context)
    Drain(timeout time.Duration) error
}
```

**Key properties**:
- Async worker pool (default 2 workers, queue depth 1000)
- Per-`SourceID` dedup window (default 5 minutes) — prevents duplicate processing
- Configurable retry (default 3 attempts with exponential backoff)
- Graceful drain on shutdown

**Event types catalog** (defined in `eventbus/event_types.go`):

| Event Type | Trigger |
|-----------|---------|
| `session.completed` | An agent run finishes |
| `episodic.created` | Episodic memory summary stored |
| `entity.upserted` | Knowledge graph entity updated |
| `run.completed` | Agent pipeline run finishes |
| `tool.executed` | Tool call completes (for metrics) |
| `vault.doc_upserted` | Vault document registered or updated |
| `delegate.sent` | Delegation dispatched to member |
| `delegate.completed` | Delegatee finishes successfully |
| `delegate.failed` | Delegation fails |

These events power the v3 enrichment pipeline (episodic memory, knowledge graph, vault indexing) independently from the WebSocket team events used by the UI.

## WebSocket Team Events

For UI real-time updates, team activity emits WebSocket events via `msgBus.Broadcast`. These are separate from the domain event bus and target connected dashboard clients.

When a comment is posted, a `team.task.commented` event is broadcast to the UI:

```json
{
  "event": "team.task.commented",
  "payload": {
    "team_id": "550e8400-e29b-41d4-a716-446655440000",
    "task_id": "123e4567-e89b-12d3-a456-426614174000",
    "task_number": 3,
    "subject": "Extract key points",
    "status": "",
    "user_id": "...",
    "channel": "telegram",
    "chat_id": "...",
    "timestamp": "2026-03-16T12:34:56Z",
    "comment_text": "Two of the five sources are paywalled...",
    "actor_type": "agent",
    "actor_id": "researcher_agent"
  }
}
```

### Task Lifecycle Events API

Task lifecycle events (create, assign, complete, approve, reject, comment, fail, etc.) are also available via the REST endpoint:

```
GET /v1/teams/{id}/events
```

This returns a paginated audit log of all task state changes for the team, useful for compliance review or building custom dashboards.

## Use Cases

**Member note** (`comment`): "The data covers 2024 only. I left 2023 out."

**Member blocker** (`comment`, `type="blocker"`): "I'm blocked on step 2 — I need the raw dataset."

**Member request** (`create`, `task_type="request"`): "Review the methodology section."

> **Note**: Use `team_tasks(action="progress")` to report status updates instead of comments.

## Auto-Fail on Loop Kill

If a member agent's run is terminated by the loop detector (stuck or infinite loop), the task automatically transitions to `failed`:

- The loop detector identifies stuck patterns — same tool calls with same args and results repeated, or read-only streaks without progress
- When critical level triggers, the run is killed and the team task manager marks the task as `failed`
- The lead agent is notified and can reassign or retry with updated instructions

This prevents infinite loops from blocking team progress — agents can safely attempt exploratory tasks without risk of permanent stall.

## Team Notification Settings

Team task events can be forwarded to chat channels. The default configuration is conservative — only high-signal events are on by default to reduce noise.

| Event | Default | Description |
|-------|---------|-------------|
| `dispatched` | ON | Task dispatched to a member |
| `new_task` | ON | New task created (human-initiated) |
| `completed` | ON | Task completed |
| `progress` | OFF | Member updates progress |
| `failed` | OFF | Task failed |
| `commented` | OFF | Task comment added |
| `slow_tool` | OFF | System alert when a tool call exceeds the adaptive threshold |

Delivery mode is `direct` by default (outbound channel). Set `mode: "leader"` to route all notifications through the lead agent.

Configure notifications in team settings:

```json
{
  "notifications": {
    "dispatched": true,
    "new_task": true,
    "completed": true,
    "progress": false,
    "failed": false,
    "commented": false,
    "slow_tool": false,
    "mode": "direct"
  }
}
```

## Best Practices

1. **Be concise**: Keep comments focused and actionable
2. **Put context in the task**: Members see the task description when they start, so include everything they need there
3. **Use blockers only when stuck**: A `blocker` comment ends the member's run and fails the task
4. **Reference tasks**: Mention task numbers for context ("Task #3 has the source list")
5. **Put feedback in a task**: To change a `failed` or `stale` task, `update` its description and then `retry` it. For a completed task, create a follow-up task

## Message Persistence

Comments are persisted to the database with the task:
- Each comment records its author, type (`note` or `blocker`), and timestamp
- Approvals and rejections made with `team_tasks` are recorded as comments too
- Full comment history available for audit/review

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
