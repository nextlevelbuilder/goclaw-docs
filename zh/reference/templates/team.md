> 翻译自 [English version](/template-team)

# TEAM.md（系统生成）

> 为团队中的 agent 注入的动态上下文文件——在运行时生成，永远不会手动创建或存储在磁盘上。

## 概览

`TEAM.md` 是 GoClaw 为每个属于团队的 agent 自动生成的**虚拟上下文文件**。与 `SOUL.md` 或 `AGENTS.md` 不同，你永远不需要编写或编辑此文件——系统在加载 agent 时根据当前团队配置构建它。

它告诉 agent 他们的队友是谁、他们担任什么角色，以及如何通过 `team_tasks` 工具进行协作。

**关键事实：**
- 不是磁盘上的文件——仅存在于系统提示中
- 在加载 agent 时构建并随其缓存；agent 失效后重新构建，例如团队或其成员变更时
- Lead 在每次完整模式会话中都会获得它；成员仅在由分派任务启动的会话中获得它
- 在 bootstrap（首次运行）期间跳过以减少噪音
- 在提示中用 `<system_context>` 标签包裹（标示"不要将此读写为文件"）

---

## 何时注入

TEAM.md 在 GoClaw 运行时解析 agent 时构建：

1. **Agent 是团队成员** — 系统检查 agent 是否属于任何团队
2. **尚未存在** — 如果 TEAM.md 以某种方式已预加载，系统跳过重新生成
3. **Bootstrap 时跳过** — 在首次运行（bootstrap 会话）时，省略 TEAM.md 以保持介绍简洁
4. **普通成员聊天时跳过** — 非 lead 的成员仅在执行已分派任务时获得 TEAM.md

当 agent **不**属于任何团队时，会注入另一个虚拟文件（`AVAILABILITY.md`）——参见下方 [AVAILABILITY.md 说明](#availabilitymd-说明)。

---

## 按角色生成的内容

TEAM.md 的内容因 agent 在团队中的角色而不同。

### 所有 Agent（公共标头）

每个 agent 都能看到团队名称、描述、自己的角色和完整成员列表：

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

每个成员行包括：
- 非自身成员的显示名称（加粗）和 agent key（反引号）
- 括号中的角色
- 冒号后的可选 frontmatter 描述

### Lead

Lead 看到完整的编排指南：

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

如果团队有 reviewer 角色成员，lead 还会看到 **Reviewers** 部分：

```
## Reviewers
Reviewers evaluate quality-critical task results.

- **Bob** `bob`: Reviews final outputs
```

### Member（成员）

成员看到专注、精简的指南：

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

### Reviewer（审查员）

审查员看到成员指南加顶部的一行说明：

```
You are a **reviewer**. When evaluating, respond with **APPROVED** or **REJECTED: <feedback>**.
```

---

## 完整示例（Lead）

以下是 lead agent 在系统提示中看到的真实示例：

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

## AVAILABILITY.md 说明

当 agent **不**属于任何团队时，GoClaw 注入一个名为 `AVAILABILITY.md` 的小型虚拟文件，而不是 TEAM.md。其全部内容为：

```
You are NOT part of any team. Do not use team_tasks tool.
```

这防止 agent 浪费工具调用去探测不存在的团队功能。

---

## 下一步

- [Agent 团队概述](/teams-what-are-teams) — 如何创建和管理团队
- [委托与移交](/teams-delegation) — lead 如何向成员委托任务

<!-- goclaw-source: 1296cdbf | 更新: 2026-04-11 -->
