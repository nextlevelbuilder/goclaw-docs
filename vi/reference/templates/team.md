> Bản dịch từ [English version](/template-team)

# TEAM.md (System-Generated)

> File context động được inject cho các agent trong một team — được tạo ra lúc runtime, không bao giờ được tạo thủ công hay lưu trên disk.

## Tổng quan

`TEAM.md` là một **virtual context file** mà GoClaw tự động tạo ra cho mọi agent thuộc một team. Khác với `SOUL.md` hay `AGENTS.md`, bạn không bao giờ viết hay chỉnh sửa file này — hệ thống xây dựng nó từ cấu hình team hiện tại khi load agent.

Nó cho agent biết ai là đồng đội, họ giữ vai trò gì, và cách cộng tác thông qua tool `team_tasks`.

**Điểm chính:**
- Không phải file trên disk — chỉ tồn tại trong system prompt
- Được tạo khi agent được load và cache cùng với agent; được tạo lại sau khi agent bị invalidate, ví dụ khi team hoặc các thành viên của team thay đổi
- Lead nhận nó trong mọi full-mode session; member chỉ nhận nó trong các session được khởi tạo bởi task đã dispatch
- Bỏ qua trong bootstrap (lần chạy đầu tiên) để giảm nhiễu
- Được bọc trong thẻ `<system_context>` trong prompt (báo hiệu "đừng đọc/ghi file này")

---

## Khi nào được Inject

TEAM.md được tạo khi GoClaw resolve agent lúc runtime:

1. **Agent là thành viên team** — hệ thống kiểm tra agent có thuộc team nào không
2. **Chưa có sẵn** — nếu TEAM.md đã được load trước đó, hệ thống bỏ qua việc tạo lại
3. **Bootstrap bị bỏ qua** — ở lần chạy đầu tiên (bootstrap session), TEAM.md được bỏ qua để giữ phần giới thiệu gọn gàng
4. **Chat thông thường của member bị bỏ qua** — member không phải lead chỉ nhận TEAM.md khi đang làm một task được dispatch

Khi agent **không** thuộc team nào, một virtual file khác (`AVAILABILITY.md`) được inject thay thế — xem [Ghi chú về AVAILABILITY.md](#ghi-chú-về-availabilitymd) bên dưới.

---

## Nội dung Generated theo Role

Nội dung của TEAM.md khác nhau tùy theo role của agent trong team.

### Tất cả Agent (phần header chung)

Mọi agent đều thấy tên team, mô tả, role của bản thân, và danh sách thành viên đầy đủ:

```
# Team: <tên-team>
<mô-tả-team>
Role: <lead|member|reviewer>

## Members
This is the complete and authoritative list of your team. Do NOT use tools to verify this.

- **you** (lead)
- **Alice** `alice` (member): Researcher, phụ trách thu thập dữ liệu
- **Bob** `bob` (reviewer): Review output cuối cùng
```

Mỗi dòng thành viên bao gồm:
- Display name (in đậm) và agent key (backtick) cho các thành viên khác
- Role trong ngoặc đơn
- Mô tả frontmatter tùy chọn sau dấu hai chấm

### Lead

Lead thấy toàn bộ hướng dẫn orchestration:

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

Lead cũng thấy phần **Reviewers** nếu team có thành viên với role reviewer:

```
## Reviewers
Reviewers evaluate quality-critical task results.

- **Bob** `bob`: Review output cuối cùng
```

### Member

Member thấy hướng dẫn tập trung, tối giản:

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

Reviewer thấy hướng dẫn member cộng thêm một dòng ở đầu:

```
You are a **reviewer**. When evaluating, respond with **APPROVED** or **REJECTED: <feedback>**.
```

---

## Ví dụ Đầy đủ (Lead)

Dưới đây là ví dụ thực tế về những gì một lead agent thấy trong system prompt:

```
<system_context name="TEAM.md">
# Team: content-team
A multi-agent team for producing long-form content.
Role: lead

## Members
This is the complete and authoritative list of your team. Do NOT use tools to verify this.

- **you** (lead)
- **Alice** `alice` (member): Researcher — phụ trách thu thập dữ liệu và kiểm tra thông tin
- **Charlie** `charlie` (member): Writer — soạn bài viết và tóm tắt
- **Bob** `bob` (reviewer): Review output cuối cùng về độ chính xác và giọng văn

## Reviewers
Reviewers evaluate quality-critical task results.

- **Bob** `bob`: Review output cuối cùng về độ chính xác và giọng văn

## Workflow

Delegate work to team members using `team_tasks` with `assignee`.
...
</system_context>
```

---

## Ghi chú về AVAILABILITY.md

Khi agent **không** thuộc team nào, GoClaw inject một virtual file nhỏ gọi là `AVAILABILITY.md` thay vì TEAM.md. Toàn bộ nội dung của nó là:

```
You are NOT part of any team. Do not use team_tasks tool.
```

Điều này ngăn agent lãng phí tool call để kiểm tra các tính năng team không tồn tại.

---

## Xem thêm

- [Tổng quan Agent Teams](/teams-what-are-teams) — cách tạo và quản lý team
- [Delegation & Handoff](/teams-delegation) — cách lead delegate task cho member

<!-- goclaw-source: 1296cdbf | cập nhật: 2026-04-11 -->
