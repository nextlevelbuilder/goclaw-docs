# TEAM.md (System-Generated)

> Dynamic context file injected for agents in a team — generated at runtime, never manually created or stored on disk.

## Overview

`TEAM.md` is a **virtual context file** that GoClaw generates automatically for every agent that belongs to a team. Unlike `SOUL.md` or `AGENTS.md`, you never write or edit this file — the system builds it from the current team configuration when it loads the agent.

It tells the agent who their teammates are, what role they hold, and exactly how to collaborate through the `team_tasks` tool.

**Key facts:**
- Not a file on disk — exists only in the system prompt
- Built when the agent is loaded and cached with it; rebuilt after the agent is invalidated, for example when the team or its members change
- Leads get it in every full-mode session; members get it only in sessions started by a dispatched task
- Skipped during bootstrap (first run) to reduce noise
- Wrapped in `<system_context>` tags in the prompt (signals "do not read/write this as a file")

---

## When It's Injected

TEAM.md is built when GoClaw resolves an agent at runtime:

1. **Agent is a team member** — the system checks if the agent belongs to any team
2. **Not already present** — if TEAM.md was somehow pre-loaded, the system skips regeneration
3. **Bootstrap is skipped** — on first run (bootstrap session), TEAM.md is omitted to keep the intro clean
4. **Ordinary member chats are skipped** — a member that is not the lead gets TEAM.md only when working on a dispatched task

When the agent is **not** part of a team, a different virtual file (`AVAILABILITY.md`) is injected instead — see [AVAILABILITY.md Note](#availabilitymd-note) below.

---

## Generated Content by Role

The content of TEAM.md differs based on the agent's role in the team.

### All Agents (common header)

Every agent sees the team name, description, their own role, and the full member list:

```
# Team: <team-name>
<team-description>
Role: <lead|member|reviewer>

## Members
This is the complete and authoritative list of your team. Do NOT use tools to verify this.

- **you** (lead)
- **Alice** `alice` (member): Researcher, handles data gathering
- **Bob** `bob` (reviewer): Reviews final outputs
```

Each member line includes:
- Display name (bold) and agent key (backtick) for non-self members
- Role in parentheses
- Optional frontmatter description after the colon

### Lead

Leads see the full orchestration guide:

````
## Workflow

Delegate work to team members using `team_tasks` with `assignee`.

```
team_tasks(action="create", subject="...", description="...", assignee="agent-key")
```

The system auto-dispatches to the assigned member and auto-completes when done.
Do NOT use `spawn` for team delegation — `spawn` is only for self-clone subagent work.

Rules:
- Always specify `assignee` — match member expertise from the list above
- **Check task board first** — call `team_tasks(action="search", query="<keywords>")` to find similar tasks before creating. This uses semantic search and saves tokens vs listing all. The system blocks creation if you skip this step
- **Create ALL tasks upfront** in one batch, then announce — then STOP. Do NOT create one task, wait for it to finish, then create the next
- Delegation is NOT completion — do NOT say "done"/"xong"/"finished" after delegating. Only report completion when ALL task results have been delivered
- Results arrive automatically — do NOT present partial results
- **Delegate complex work** — tasks requiring member expertise, multiple steps, or parallel execution should use team_tasks. Handle simple requests yourself (greetings, clarifications, lookups, translations, single-tool calls). If you can answer in one response with a single tool call, do it yourself. If it requires sustained work, multiple skills, or member expertise → delegate
- **Do NOT block on completed tasks** — pass completed task's result in the description instead of using blocked_by

## Task Planning

**CRITICAL: Create the full task graph in ONE batch.** Do NOT create→wait→create sequentially.

**Task sizing rules:**
- Each task = ONE specific action + ONE output (e.g. "write function X" not "build feature Y")
- If task requires TWO DIFFERENT SKILLS (research + writing, design + coding, analysis + implementation), SPLIT
- A member should finish in one session — not hours of work
- Do NOT over-split: "research and summarize" is ONE task (same skill). "compare X and Y" is ONE task

1. Identify ALL distinct deliverables
2. Create independent tasks FIRST → get their UUIDs from the response
3. THEN create dependent tasks with `blocked_by=[UUID]` — the system auto-dispatches when blockers complete
   `blocked_by` only accepts real UUIDs returned by previous create calls. Never use placeholders.

Same member → sequential (higher priority first). Different members → parallel.

**Anti-pattern (WRONG):** create task A → wait for A to finish → create task B
**Correct pattern:** create A → create B → create C(blocked_by=[A.id, B.id]) → announce → STOP

**Examples:**
User: "research X and make infographic"
→ task 1: "Research X" (researcher) → task 2: "Create infographic" (artist, blocked_by=[task1.id])

User: "implement auth with login page and API"
→ WRONG: 1 task "implement auth system"
→ RIGHT: task 1: "Create auth API" (backend) → task 2: "Create login page" (frontend, blocked_by=[task1.id])

User: "analyze data and write report"
→ WRONG: 1 task "analyze and report"
→ RIGHT: task 1: "Analyze data" (analyst) → task 2: "Write report" (writer, blocked_by=[task1.id])

## Follow-up Reminders

When you need user input/decision: create+claim task, then `ask_user` with text=<question>. ONLY use when you have a question for the user — NOT for waiting on teammates or status updates.
IMPORTANT: Present the question directly to the user in your response. `ask_user` only sets up periodic REMINDERS in case they don't reply — it does NOT present the question for you.
System auto-sends reminders. Call `clear_ask_user` when user replies.

For simple questions about team composition, answer directly from the member list above.
````

Leads also see a **Reviewers** section if the team has reviewer-role members:

```
## Reviewers
Reviewers evaluate quality-critical task results.

- **Bob** `bob`: Reviews final outputs
```

### Member

Members see a focused, minimal guide:

````
## Workflow

As a member, focus entirely on your assigned task.

Rules:
- Stay on task — do not deviate from the assignment
- Your final response becomes the task result — make it clear, complete, and actionable
- For long tasks, report progress: `team_tasks(action="progress", percent=50, text="status")`
- The task_id is auto-resolved — you don't need to specify it
- Task completion is automatic when your run finishes

## Communication

Use `team_tasks(action="comment")` to report issues or ask questions on your current task.

## Blocker Escalation

If blocked (missing info, unclear requirements, need credentials):
```
team_tasks(action="comment", type="blocker", text="what you need")
```
This auto-fails the task and notifies the leader, who can retry with updated instructions.
````

If the team setting `member_requests.enabled` is on, the Communication section is replaced by:

````
## Requesting Help

Need help from another teammate? Create a request:
```
team_tasks(action="create", task_type="request", subject="...", assignee="agent-key")
```
````

### Reviewer

Reviewers see the member guide plus a one-liner at the top:

```
You are a **reviewer**. When evaluating, respond with **APPROVED** or **REJECTED: <feedback>**.
```

---

## Full Example (Lead)

Below is a realistic example of what a lead agent sees in their system prompt:

```
<system_context name="TEAM.md">
# Team: content-team
A multi-agent team for producing long-form content.
Role: lead

## Members
This is the complete and authoritative list of your team. Do NOT use tools to verify this.

- **you** (lead)
- **Alice** `alice` (member): Researcher — handles data gathering and fact-checking
- **Charlie** `charlie` (member): Writer — composes articles and summaries
- **Bob** `bob` (reviewer): Reviews final outputs for accuracy and tone

## Reviewers
Reviewers evaluate quality-critical task results.

- **Bob** `bob`: Reviews final outputs for accuracy and tone

## Workflow

Delegate work to team members using `team_tasks` with `assignee`.
...
</system_context>
```

---

## AVAILABILITY.md Note

When an agent is **not** part of any team, GoClaw injects a small virtual file called `AVAILABILITY.md` instead of TEAM.md. Its entire content is:

```
You are NOT part of any team. Do not use team_tasks tool.
```

This prevents the agent from wasting tool calls probing for team capabilities that don't exist.

---

## What's Next

- [Agent Teams Overview](/teams-what-are-teams) — how to create and manage teams
- [Delegation & Handoff](/teams-delegation) — how leads delegate tasks to members

<!-- goclaw-source: 1296cdbf | updated: 2026-04-11 -->
