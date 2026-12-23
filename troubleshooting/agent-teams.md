# Agent Team Issues

> Troubleshooting team creation, delegation, task routing, and inter-agent communication.

## Overview

Agent teams let a lead agent coordinate work across multiple member agents using a shared task board, task comments, and a shared workspace directory. Most issues fall into four categories: team setup, task lifecycle, dispatch failures, and comment errors.

## Team Creation

| Problem | Cause | Solution |
|---------|-------|----------|
| Member agent not added to team | Agent key not found during team creation | Verify the agent key exists in the dashboard before creating the team |
| `failed to add member` (in logs) | DB error while adding a member during `teams.create` | Check PostgreSQL connectivity; retry team creation |
| Agent shows wrong role | Role assigned incorrectly at creation | Remove and re-add the member via the dashboard with the correct role |

## Delegation & Subagents

| Problem | Cause | Solution |
|---------|-------|----------|
| Task auto-fails with "auto-failed after N dispatch attempts" | Agent failed to complete the task 3 times in a row (circuit breaker hit) | Check the member agent's logs for repeated errors; fix the underlying issue then re-create the task |
| `team_tasks.dispatch: cannot resolve agent` (log) | Assigned agent ID not found in DB at dispatch time | Confirm the member agent was not deleted; re-assign the task to an active member |
| `team_tasks.dispatch: inbound buffer full` (log) | Message bus inbound queue is saturated | Transient — the dispatcher retries on the next ticker tick (up to 5 min); reduce concurrent team task volume if persistent |
| `spawn` used instead of delegation | Agent cloned itself instead of delegating to a team member | Instruct the lead agent: "Do NOT use `spawn` for team delegation — use `team_tasks` instead" |
| Subagent workspace not created | Workspace directory creation failed at run start | Check `data_dir` permissions; ensure the configured data directory is writable |

## Task Routing

| Problem | Cause | Solution |
|---------|-------|----------|
| Task stuck in `pending` or `blocked` | No owner assigned (`pending`), or blocker tasks not yet finished (`blocked`) | Assign an owner via the dashboard, or wait for blocker tasks to finish — unblocked tasks are dispatched when the member's run on the blocker ends |
| `only the team lead can perform this action` | A member agent tried a lead-only operation (cancel, update, approve, reject, or retry) | Only the lead agent's session can do this; check which agent is calling `team_tasks` |
| `only the assigned task owner can update progress` | Lead tried to update progress on a member's task | Progress updates must come from the assigned member agent; the lead receives results automatically on completion |
| `blocked_by contains invalid task ID` | `blocked_by` list references a non-existent or wrong-team task UUID | Create dependency tasks first; use their returned UUIDs in `blocked_by` |
| `assignee not found` or `agent is not a member of this team` | Assignee key typo or agent removed from team | Verify the agent key in the member list on the team's dashboard page (agents also get it in the `hint` field of `team_tasks(action="list")`); re-add the agent if needed |
| `You must check existing tasks first` | Agent called `create` without first searching for duplicates | Call `team_tasks(action="search", query="<keywords>")` before creating a new task |
| `task is not in a deletable state` | Tried to delete a task that is still active, in the dashboard or with `teams.tasks.delete` | Only `completed`, `failed`, or `cancelled` tasks can be deleted; cancel the task first |

## Team Messaging

| Problem | Cause | Solution |
|---------|-------|----------|
| `task does not belong to your team` | Commenting on a task from another team | Use a task ID from `team_tasks(action="list")` |
| `text is required for comment action` | Comment body missing | Include `text` in the tool arguments |
| `comment text too long (max 10000 chars)` | Comment exceeds the limit | Shorten the comment, or attach a workspace file with `team_tasks(action="attach")` |
| `failed to add comment` | DB error persisting the comment | Check PostgreSQL logs; usually transient |
| Agent looks for a tool to message a teammate | Agents have no direct-message tool | Use `team_tasks(action="comment")` — see [Team Messaging](/teams-messaging) |

## Subagent Orchestration (v3)

GoClaw v3 adds structured subagent management. These issues appear when using `spawn` with `action=wait` or the automatic retry/concurrency system.

| Problem | Cause | Solution |
|---------|-------|----------|
| `spawn` with `action=wait` never returns | All spawned children failed or timed out | Check subagent logs; the parent unblocks when all children complete or when `timeout` elapses |
| Subagent results lost after context compaction | In-flight tasks not in compaction prompt | Tasks are now persisted in `subagent_tasks` DB table (migration 000034) — results survive summarization |
| `max concurrent subagents reached` | Tenant hit `MaxSubagentConcurrent` edition limit | Reduce parallel spawns or upgrade edition; limit is scoped per tenant to prevent resource exhaustion |
| `spawn depth limit reached (x/y)` | Nested spawn exceeded `maxSpawnDepth` (default 1) or the edition's `MaxSubagentDepth` | Flatten delegation chain; subagents cannot spawn deeper than the configured depth |
| Subagent auto-retried but produced wrong output | Default `MaxRetries=2` with linear backoff ran on LLM failure | Expected — retries improve reliability; if output is wrong, check agent instructions |
| `/subagents` Telegram command shows empty | `subagent_tasks` table not migrated | Run pending DB migrations; migration 000034 creates the table |
| `BatchQueue` results out of order | BatchQueue processes by tenant:agent batch, not insertion order | Expected — use task `blocked_by` dependencies if ordering is required |

**Checking subagent status:**
- Telegram: `/subagents` lists all active tasks; `/subagent <id>` shows detail from DB
- Dashboard: Teams → task board shows subagent task state in real time

## Diagnostics

Use the Dashboard **Teams** view to inspect task status, events, and member state. Server-side events stream in real time — filter by `team_id` to narrow down issues.

For low-level debugging, query the task itself:

```
team_tasks(action="get", task_id="<uuid>")
```

The `events` field in the response holds the state-change history for the task. You can also read a team's event log with `GET /v1/teams/{id}/events`.

## What's Next

- [Agent Teams guide](/teams-what-are-teams) — team setup, roles, and task board
- [Common Issues](/troubleshoot-common) — general gateway and agent troubleshooting

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
