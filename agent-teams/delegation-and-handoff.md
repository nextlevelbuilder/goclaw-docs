# Delegation & Handoff

Delegation allows the lead to assign work to member agents via the task board. Agents joined by an agent link can also send work to each other directly with the `delegate` tool.

## Agent Delegation Flow

Delegation works through the `team_tasks` tool — the lead creates a task with an assignee, and the system auto-dispatches it to the assigned member:

```mermaid
flowchart TD
    LEAD["Lead receives user request"] --> CREATE["1. Create task on board<br/>team_tasks(action=create,<br/>assignee=member)"]
    CREATE --> DISPATCH["2. System auto-dispatches<br/>to assigned member"]
    DISPATCH --> MEMBER["Member agent executes<br/>in isolated session"]
    MEMBER --> COMPLETE["3. Task auto-completed<br/>with result"]
    COMPLETE --> ANNOUNCE["4. Result announced<br/>back to lead"]

    subgraph "Parallel Delegation"
        CREATE2["create task → member_A"] --> RUNA["Member A works"]
        CREATE3["create task → member_B"] --> RUNB["Member B works"]
        RUNA --> COLLECT["Results accumulate"]
        RUNB --> COLLECT
        COLLECT --> ANNOUNCE2["Single combined<br/>announcement to lead"]
    end
```

> **Note**: The `spawn` tool is for **self-clone subagents only** — it does not accept an `agent` parameter. To delegate to a team member, use `team_tasks(action="create", assignee=...)`.

### The `delegate` Tool

Agents connected by an agent link can delegate without the task board:

```json
{
  "agent_key": "analyst_agent",
  "task": "Summarize the Q1 revenue figures",
  "mode": "sync",
  "timeout": 300
}
```

| Parameter | Required | Description |
|-----------|----------|-------------|
| `agent_key` | Yes | Key of the target agent; there must be an active link that allows this direction |
| `task` | Yes | What the target agent should do |
| `mode` | No | `async` (default): returns at once, and the result is announced back later. `sync`: waits and returns the result inline |
| `timeout` | No | Seconds to wait in `sync` mode (default 300, max 600) |

Links are created with the `agents.links.create` WebSocket method or in the dashboard. Creating a team does not create them.

## Creating a Delegation Task

Use the `team_tasks` tool with `action: "create"` and a required `assignee`:

```json
{
  "action": "create",
  "subject": "Analyze the market trends in the Q1 report",
  "description": "Focus on Q1 revenue data and competitor analysis",
  "assignee": "analyst_agent"
}
```

The system validates and auto-dispatches:
- **`assignee` is required** — every task must be assigned to a team member
- **Assignee must be a team member** — non-members are rejected
- **Lead cannot self-assign** — prevents dual-session execution loops
- **Auto-dispatch**: after the lead's turn ends, pending tasks are dispatched to their assigned agents

**Guards enforced**:
- Max **3 dispatches** per task — auto-fails after 3 attempts to prevent infinite loops
- Task dispatched to lead agent is blocked and auto-failed
- Member requests (non-lead) can optionally require leader approval before dispatch

> **Check first**: The lead must `search` or `list` existing tasks before its first `create` in a turn. Otherwise `create` returns an error asking it to check for similar tasks.

## Parallel Delegation

Create multiple tasks in the same turn — they dispatch simultaneously after the turn:

```json
// Lead creates 2 tasks in one turn
{"action": "create", "subject": "Extract facts", "assignee": "analyst1"}
{"action": "create", "subject": "Extract opinions", "assignee": "analyst2"}
```

Results are collected via a **producer-consumer announce queue** (`BatchQueue[T]`) that merges staggered completions into a single LLM announcement run. This means the lead receives one combined message rather than separate interruptions per member — reducing token overhead significantly.

## Parallel Sub-Agent Enhancement (#600)

Beyond team member delegation, the lead can spawn **self-clone subagents** using the `spawn` tool for parallel workloads that don't require a specific team member:

```json
{"action": "spawn", "task": "Summarize the PDF report", "label": "pdf-summarizer"}
```

Key behaviors introduced in the parallel sub-agent enhancement:

### Smart Leader Delegation

The leader delegation prompt is **conditional** — it only activates when the situation genuinely requires delegation, rather than being forced on every spawn. This avoids wasted LLM turns when a direct response is more appropriate.

### `spawn(action=wait)` — WaitAll Orchestration

Block the parent until all spawned children complete:

```json
{"action": "wait", "timeout": 300}
```

- Parent turn pauses until all active subagents finish (or timeout expires)
- Enables coordinated multi-step workflows where the lead needs results before proceeding
- Default timeout: 300 seconds

### Auto-Retry with Linear Backoff

Subagent LLM failures trigger automatic retry. Configuration via `SubagentConfig`:

| Field | Default | Description |
|-------|---------|-------------|
| `MaxRetries` | `2` | Maximum retry attempts per subagent |
| Backoff | linear | Each retry waits `attempt × 2s` before re-running |

### Per-Edition Rate Limiting

Tenant-scoped concurrency limits on the Edition struct:

| Limit | Field | Description |
|-------|-------|-------------|
| Concurrent subagents | `MaxSubagentConcurrent` | Max simultaneous subagents per tenant |
| Spawn depth | `MaxSubagentDepth` | Max nesting depth (subagent spawning subagents) |

When limits are hit, the spawn is rejected with a clear error so the LLM can adjust.

### `subagent_tasks` Table (Migration 34)

Subagent task state is persisted to the `subagent_tasks` database table (migration 000034). The `SubagentTaskStore` interface with PostgreSQL implementation provides:
- Durable task tracking across restarts
- Write-through persistence from `SubagentManager`
- Token cost storage per task

### Token Cost Tracking

Per-subagent input and output token counts are accumulated and included in:
- The announce message delivered to the lead
- The `subagent_tasks` DB record for billing and observability

### Compaction Prompt Persistence

When the lead agent's context is compacted (summarized), pending subagent and team task state is preserved in the compaction prompt. Work continuity is maintained — the lead does not lose track of in-flight tasks after summarization.

### Telegram Commands

Two Telegram bot commands are available for monitoring subagent work:

| Command | Description |
|---------|-------------|
| `/subagents` | Lists all active subagent tasks with status |
| `/subagent <id>` | Shows detailed view of a specific subagent task from DB |

### Subagent Tool Restrictions

`team_tasks` is blocked inside subagents via `SubagentDenyAlways`. Subagents cannot create team tasks or perform team orchestration — only the lead can coordinate the team board.

## Auto-Completion & Artifacts

When a delegation finishes:

1. Linked task is marked `completed` with delegation result
2. Result summary is persisted
3. Media files (images, documents) are forwarded
4. Delegation artifacts stored with team context
5. Session cleaned up

**Announcement includes**:
- Results from each member agent
- Deliverables and media files
- Elapsed time statistics
- Guidance: present results to user, delegate follow-ups, or ask for revisions

## Delegation Search

There is no search tool for delegation targets. GoClaw lists every agent the current agent is linked to in a `## Delegation Targets` section of its system prompt, with the agent key, display name, and link description. Write a clear `description` on each link so the agent can pick the right target.

For team members, the lead uses the member list in `TEAM.md` and the `## Team Members` section instead.

## Access Control: Agent Links

Each delegation link (lead → member) can have its own access control:

```json
{
  "user_allow": ["user_123", "user_456"],
  "user_deny": []
}
```

**Concurrency limits**:
- Per-link: configurable via `max_concurrent` on the agent link
- Per-agent: default 5 total concurrent delegations targeting any single member (configurable via agent's `max_delegation_load`)

When limits hit, error message: `"Agent at capacity. Try a different agent or handle it yourself."`

## Handoff: Conversation Transfer

Agents cannot transfer a conversation to another agent: there is no handoff tool. You have two alternatives:

- **Consult another agent**: the current agent uses `delegate` (or `team_tasks` in a team) and replies to the user with the result. The conversation stays with the current agent.
- **Route the chat to another agent**: add an entry to `bindings` in the gateway config, so that new messages from that chat go to the agent you choose. See [Agent Routing](/agents-explained#agent-routing).

## Evaluate Loop (Generator-Evaluator)

For iterative work, use the evaluate pattern with task creation:

```json
{"action": "create", "subject": "Generate initial proposal", "assignee": "generator_agent"}

// Wait for result, then:

{"action": "create", "subject": "Review proposal and provide feedback", "assignee": "evaluator_agent"}

// Generator refines based on feedback...
```

**Note**: The system does not enforce a maximum number of iterations for this pattern. Set your own limit in the lead's instructions to avoid infinite loops.

## Progress Notifications

Teams can post task updates to the chat where the task was created. Messages are sent when something happens to a task (dispatched, progress reported, completed, failed), not on a timer:

```
📋 Task #3 "Analyze Q1 report" → dispatched to analyst_agent
⏳ Task #3 "Analyze Q1 report": 50% — comparing competitors
✅ Task #3 "Analyze Q1 report" completed
```

The `notifications` object in the team settings controls which events are sent. Progress and failure messages are off by default. See [Team Notification Settings](./team-messaging.md#team-notification-settings).

## Best Practices

1. **Use `team_tasks` to delegate**: create tasks with `assignee` — system auto-dispatches
2. **Don't use `spawn` for delegation**: `spawn` is self-clone only, not for team members
3. **Create multiple tasks in one turn**: they dispatch in parallel after the turn ends
4. **Use `blocked_by`**: coordinate task ordering with dependencies
5. **Use `spawn(action=wait)`**: when lead needs all subagent results before continuing
6. **Set iteration limits in instructions**: Prevent infinite evaluate loops

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
