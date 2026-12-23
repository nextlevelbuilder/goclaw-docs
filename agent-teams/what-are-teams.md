# What Are Agent Teams?

Agent teams enable multiple agents to collaborate on shared tasks. A **lead** agent orchestrates work, while **members** execute tasks independently and report results back.

## The Team Model

Teams consist of:
- **Lead Agent**: Orchestrates work, creates and assigns tasks via `team_tasks`, delegates to members, synthesizes results
- **Member Agents**: Receive dispatched tasks, execute independently, complete with results, can report progress and comment on tasks
- **Shared Task Board**: Track work, dependencies, priority, status
- **Task Comments**: Notes and blocker reports on a task via `team_tasks(action="comment")`

```mermaid
flowchart TD
    subgraph Team["Agent Team"]
        LEAD["Lead Agent<br/>Orchestrates work, creates tasks,<br/>delegates to members, synthesizes results"]
        M1["Member A<br/>Executes assigned tasks"]
        M2["Member B<br/>Executes assigned tasks"]
        M3["Member C<br/>Executes assigned tasks"]
    end

    subgraph Shared["Shared Resources"]
        TB["Task Board<br/>Create, track, complete tasks"]
        MB["Task Comments<br/>Notes, blocker reports"]
    end

    USER["User"] -->|message| LEAD
    LEAD -->|create task + assign| M1 & M2 & M3
    M1 & M2 & M3 -->|results auto-announced| LEAD
    LEAD -->|synthesized response| USER

    LEAD & M1 & M2 & M3 <--> TB
    LEAD & M1 & M2 & M3 <--> MB
```

## Key Design Principles

**Lead-centric TEAM.md**: The lead receives `TEAM.md` with full orchestration instructions — workflow, task planning, follow-up reminders. Members receive a shorter `TEAM.md` with execution guidance, and only in sessions started by a dispatched task; it is left out of their ordinary chats, so no tokens are wasted on idle agents.

**Task tracking**: Work the lead assigns through `team_tasks` is a task on the board, so its status, owner, and result stay visible. Before creating a task in a turn, the lead must first `search` or `list` existing tasks; otherwise `create` returns an error.

**Auto-completion**: When a delegation finishes, the linked task is automatically marked as complete. Files created during execution are auto-linked to the task. No manual bookkeeping.

**Blocker escalation**: Members can flag themselves as blocked by posting a blocker comment on a task. This auto-fails the task and delivers an escalation message to the lead with the blocked member name, task subject, blocker reason, and retry instructions.

**Parallel batching**: When multiple members work simultaneously, results are collected and delivered to the lead in a single combined announcement.

**Member scope**: Members do not have spawn or delegate access. They work within the team structure — executing tasks, reporting progress, and communicating through task comments.

## Team Workspace

Each team has a shared workspace for files produced during task execution. Workspace scoping is configurable:

| Mode | Directory | Use Case |
|------|-----------|----------|
| **Isolated** (default) | `{dataDir}/teams/{teamID}/{chatID}/` | Per-conversation isolation |
| **Shared** | `{dataDir}/teams/{teamID}/` | All members access same folder |

Configure via `workspace_scope: "shared"` in team settings. Files written during task execution are automatically stored in the workspace and linked to the active task.

## v3 Orchestration Changes

In v3, teams use a **task-board-driven dispatch model** instead of the old `spawn(agent=...)` flow.

### Post-Turn Dispatch (BatchQueue)

Tasks created during a lead's turn are queued (`PendingTeamDispatchFromCtx`) and dispatched **after the turn ends** — not inline. This ensures `blocked_by` dependencies are fully wired before any member receives work.

```
Lead turn ends
  → BatchQueue flushes pending dispatches
  → Each assignee receives inbound message via bus
  → Member agents execute in isolated sessions
```

### Domain Event Bus

Task state changes are broadcast as `team.task.*` events (`team.task.created`, `team.task.assigned`, `team.task.completed`, etc.) on the message bus and over WebSocket, so the dashboard updates in real time without polling. The domain event bus carries `delegate.*` events, but no team task events.

### Circuit Breaker

Tasks auto-fail after **3 dispatch attempts** (`maxTaskDispatches`). This prevents infinite loops when a member agent repeatedly fails or rejects a task. The dispatch count is tracked in `metadata.dispatch_count`.

### WaitAll Pattern

The lead can create multiple tasks in parallel and they dispatch concurrently. When all member tasks complete, `DispatchUnblockedTasks` auto-dispatches any waiting dependent tasks (ordered by priority). The lead synthesizes results only after all branches resolve.

> **Spawn tool change**: `spawn(agent="member")` is no longer valid in v3. Leads must use `team_tasks(action="create", assignee="member")` instead. The system will reject direct spawn-to-agent calls with an instructive error.

## Real-World Example

**Scenario**: User asks the lead to analyze a research paper and write a summary.

1. Lead receives request
2. Lead calls `team_tasks(action="create", subject="Extract key points from paper", assignee="researcher")` — system dispatches to researcher with a linked `team_task_id`
3. In the same turn, lead calls `team_tasks(action="create", subject="Write summary", assignee="writer", description="Use the researcher's findings", blocked_by=["<researcher-task-id>"])` — this task starts as `blocked`
4. Researcher receives task, works independently, calls `team_tasks(action="complete", result="<findings>")` — task is completed, lead is notified
5. Writer's task unblocks automatically when researcher finishes, writer completes with result
6. Lead synthesizes and sends final response to user

## Teams vs Other Delegation Models

| Aspect | Agent Team | Simple Delegation | Agent Link |
|--------|-----------|-------------------|-----------|
| **Coordination** | Lead orchestrates with task board | Parent waits for result | Direct peer-to-peer |
| **Task Tracking** | Shared task board, dependencies, priorities | No tracking | No tracking |
| **Messaging** | Task comments | Parent-only | Parent-only |
| **Scalability** | Designed for 3-10 members | Simple parent-child | One-to-one links |
| **TEAM.md Context** | Lead gets full instructions; members get execution guidance | Not applicable | Not applicable |
| **Use Case** | Parallel research, content review, analysis | Quick delegate & wait | One agent consulting another with `delegate` |

**Use Teams When**:
- 3+ agents need to work together
- Tasks have dependencies or priorities
- Members need to communicate
- Results need parallel batching

**Use Simple Delegation When**:
- One parent delegates to one child
- Need quick synchronous result
- No inter-team communication required

**Use Agent Links When**:
- An agent needs to send a task to one specific agent with `delegate`
- No task board or orchestration needed

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
