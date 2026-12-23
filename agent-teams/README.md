# Agent Teams Documentation

Agent teams enable multi-agent collaboration with a shared task board, task comments, and coordinated delegation.

## Quick Navigation

1. **[What Are Agent Teams?](/teams-what-are-teams)** (82 lines)
   - Team model overview
   - Key design principles
   - Real-world example
   - Comparison with other delegation models

2. **[Creating & Managing Teams](/teams-creating)** (169 lines)
   - Create teams via the dashboard or WebSocket API
   - Optional agent links for `delegate`
   - Manage membership
   - Team settings and access control
   - TEAM.md injection

3. **[Task Board](/teams-task-board)** (218 lines)
   - Task lifecycle and states
   - Core `team_tasks` tool actions
   - Create, claim, complete, cancel
   - Task dependencies and auto-unblock
   - Pagination and user scoping

4. **[Team Messaging](/teams-messaging)** (156 lines)
   - Task comments and blocker escalation
   - Member requests
   - Domain and WebSocket events
   - Notification settings
   - Best practices

5. **[Delegation & Handoff](/teams-delegation)** (297 lines)
   - Task-based delegation
   - The `delegate` tool (sync and async)
   - Parallel batching
   - Delegation targets in the system prompt
   - Routing a chat to another agent
   - Evaluate loop pattern
   - Access control and concurrency limits

## Key Concepts

**Lead Agent**: Orchestrates work, creates tasks, delegates to members, synthesizes results. Receives `TEAM.md` with full instructions.

**Member Agents**: Execute dispatched tasks, report progress and results. Access context via tools.

**Task Board**: Shared work tracker with priorities, dependencies, and lifecycle tracking.

**Task comments**: Notes and blocker reports that members and the lead leave on a task.

**Delegation**: The lead assigns tasks to members with `team_tasks`; agents joined by an agent link can also use `delegate`.

## Tool Reference

| Tool | Actions | Users |
|------|---------|-------|
| `team_tasks` | list, get, create, claim, complete, cancel, search, comment, progress, and more | All team members |
| `spawn` | (action implicit) | Lead only |
| `delegate` | (action implicit) | Agents with an agent link to the target |

## Implementation Files

GoClaw source files (read-only reference):

- `internal/tools/team_tool_manager.go` - Shared backend
- `internal/tools/team_tasks_tool.go` - Task board tool
- `internal/tools/team_tasks_mutations.go` - Task comments, progress, attachments
- `internal/tools/delegate_tool.go` - `delegate` tool
- `internal/store/pg/teams.go` - PostgreSQL implementation

## Getting Started

1. Start with [What Are Agent Teams?](/teams-what-are-teams) for conceptual overview
2. Read [Creating & Managing Teams](/teams-creating) to set up your first team
3. Learn [Task Board](/teams-task-board) to create and manage work
4. Read [Team Messaging](/teams-messaging) for communication patterns
5. Master [Delegation & Handoff](/teams-delegation) for work distribution

## Common Workflows

### Parallel Research (3 agents)
1. Lead creates 3 tasks
2. Delegates to analyst, researcher, writer in parallel
3. Results auto-announced together
4. Lead synthesizes and responds

### Iterative Review (2 agents)
1. Lead creates task for generator
2. Waits for result
3. Creates second task for reviewer with generator's output
4. Reviews feedback
5. Loops back if needed

### Specialist Question (linked agents)
1. User asks specialist question
2. Current agent recognizes expertise gap
3. Uses `delegate` to send the question to a linked specialist
4. Specialist's answer comes back to the current agent
5. Current agent replies to the user

## Design Philosophy

- **Lead-centric**: Lead gets the full TEAM.md; members get a shorter version in their task sessions
- **Task tracking**: Work assigned through `team_tasks` is tracked on the board
- **Auto-completion**: No manual state management
- **Parallel batching**: Efficient result aggregation
- **Fail-open**: Access control defaults to open if malformed
