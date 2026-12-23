> 翻译自 [English version](/teams-task-board)

# 任务板

任务板是所有团队成员均可访问的共享工作跟踪器。任务可设置优先级、依赖关系和阻塞约束。Lead 创建带 assignee 的任务，系统在 lead 的回合结束后自动分派，成员独立工作，标记完成并附上结果。

Dashboard 以 **Kanban 布局**渲染任务板，每个状态对应一列。任务板工具栏包含 workspace 按钮和 agent emoji 显示，便于快速识别每个任务的负责人。

## 任务生命周期

```mermaid
flowchart TD
    PENDING["Pending<br/>（刚创建）"] -->|分派或 claim| IN_PROGRESS["In Progress<br/>（agent 工作中）"]
    PENDING -->|设置 blocked_by| BLOCKED["Blocked<br/>（等待依赖任务）"]
    BLOCKED -->|所有阻塞任务已结束| PENDING
    IN_PROGRESS -->|complete| COMPLETED["Completed<br/>（附结果）"]
    IN_PROGRESS -->|review| IN_REVIEW["In Review<br/>（待审批）"]
    IN_REVIEW -->|approve| COMPLETED
    IN_REVIEW -->|lead reject| IN_PROGRESS
    IN_REVIEW -->|在 dashboard 中 reject| CANCELLED["Cancelled"]
    PENDING -->|cancel| CANCELLED
    IN_PROGRESS -->|cancel| CANCELLED
    IN_PROGRESS -->|agent 报错| FAILED["Failed<br/>（错误）"]
    IN_PROGRESS -->|锁过期| PENDING
    PENDING -->|超过 2 小时| STALE["Stale<br/>（超时）"]
    IN_REVIEW -->|超过 4 小时| STALE
    FAILED -->|retry| IN_PROGRESS
    STALE -->|retry| IN_PROGRESS
```

锁过期和 stale 状态转换与跟进提醒一样，仅对设置中包含 `"version": 2` 的团队运行（参见[团队设置](./creating-managing-teams.md#团队设置与访问控制)）。

## 核心工具：`team_tasks`

所有团队成员通过 `team_tasks` 工具访问任务板。可用操作：

| 操作 | 必填参数 | 说明 |
|------|----------|------|
| `list` | `action` | 显示任务（默认：所有状态；每页 30 条） |
| `get` | `action`, `task_id` | 获取完整任务详情（含评论、事件、附件；结果限 8000 字符） |
| `create` | `action`, `subject`, `assignee` | 创建新任务（仅 lead）；`assignee` **必填**；可选：`description`、`priority`、`blocked_by`、`require_approval` |
| `claim` | `action`, `task_id` | 原子性认领没有 owner 的待处理任务（通过此工具创建的任务始终有 owner） |
| `complete` | `action`, `task_id`, `result` | 标记任务完成并附结果摘要 |
| `cancel` | `action`, `task_id` | 取消任务（仅 lead）；可选：`text`（原因） |
| `search` | `action`, `query` | 混合搜索（全文搜索，配置了 embedding provider 时还包括 embedding）；最多返回 5 个任务（创建前检查以避免重复） |
| `review` | `action`, `task_id` | 提交进行中任务进行审阅；转为 `in_review`（仅 owner） |
| `approve` | `action`, `task_id` | 审批 review 中的任务 → `completed`（仅 lead/admin） |
| `reject` | `action`, `task_id` | 拒绝 review 中的任务（仅 lead）：任务会重新分派给其 assignee，仅当没有 assignee 或无法重置时才变为 `cancelled`；可选：`text`（原因，保存为评论） |
| `comment` | `action`, `task_id`, `text` | 添加评论；用 `type="blocker"` 标记阻塞（任务自动失败 + 升级给 lead） |
| `progress` | `action`, `task_id`, `percent` | 更新进度 0-100（仅 owner）；可选：`text`（步骤描述） |
| `update` | `action`, `task_id` | 更新任务 subject 或 description（仅 lead） |
| `attach` | `action`, `task_id`, `path` | 将 workspace 文件附加到任务；`path` 相对于团队 workspace |
| `ask_user` | `action`, `task_id`, `text` | 设置定期发给用户的跟进提醒（仅 owner） |
| `clear_ask_user` | `action`, `task_id` | 清除 ask_user 提醒（owner 或 lead） |
| `retry` | `action`, `task_id` | 立即将 `stale` 或 `failed` 任务重新分派给其 assignee；状态变为 `in_progress`（仅 lead） |

分配和删除任务不是 `team_tasks` 的操作。请在 dashboard 中进行，或使用 WebSocket 方法 `teams.tasks.assign` 和 `teams.tasks.delete`。

## 创建任务

**Lead 创建任务**供成员完成：

> **注意**：创建任务时 `assignee` 字段**必填**。缺省将返回错误：`"assignee is required — specify which team member should handle this task"`。

> **注意**：Agent 在 `create` 前必须调用 `search` 或 `list` 以避免重复创建。未先检查直接创建会返回错误，提示先搜索。

```json
{
  "action": "create",
  "subject": "从研究论文中提取关键点",
  "description": "阅读 PDF 并以要点形式总结主要发现",
  "priority": 10,
  "assignee": "researcher",
  "blocked_by": []
}
```

**响应**：
```
Task created: 从研究论文中提取关键点 (id=<uuid>, task_number=1, status=pending, assignee=Researcher)
```

每个任务还有一个 `identifier`（如 `T-001-ab12`），是由任务序号和任务 ID 的最后 4 个字符组成的简短可读引用。它出现在 `list`、`search` 和 `get` 的结果中。

**带依赖**（blocked_by）：

```json
{
  "action": "create",
  "subject": "撰写摘要",
  "priority": 5,
  "assignee": "writer_agent",
  "blocked_by": ["<first-task-uuid>"]
}
```

此任务保持 `blocked` 状态，直到第一个任务结束。阻塞任务完成、失败或取消后，此任务自动转换为 `pending` 并分派给其 assignee。

**需要审批**（require_approval）：

```json
{
  "action": "create",
  "subject": "部署到生产环境",
  "assignee": "devops_agent",
  "require_approval": true
}
```

任务直接以 `in_review` 状态创建，不会分派给 assignee。审批后直接转为 `completed`，因此成员不会对其执行任何工作。若要让成员完成工作后再等待审批，请不要设置 `require_approval`，并让成员调用 `review`——参见[审阅工作流](#审阅工作流)。

## 认领与完成任务

**已分派的任务无需认领**：它们已处于 `in_progress` 状态，并归接收它们的成员所有。认领仅适用于没有 owner 的待处理任务，例如在 dashboard 中创建的未分配任务。

**Member 认领未分配的待处理任务**：

```json
{
  "action": "claim",
  "task_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

**原子性认领**：数据库确保只有一个 agent 成功。若两个 agent 同时认领同一任务，一个得到 `claimed successfully`；另一个得到 `failed to claim task`（被人抢先了）。

**Member 完成任务**：

```json
{
  "action": "complete",
  "task_id": "550e8400-e29b-41d4-a716-446655440000",
  "result": "提取了 12 项关键发现：\n1. 主要假设得到确认\n2. 数据显示..."
}
```

**自动认领**：可跳过 claim 步骤。对未分配的待处理任务调用 `complete` 会自动先认领（一次 API 调用而非两次）。

> **注意**：成员会被告知在完成已分派的任务时调用 `complete`。如果成员的运行正常结束但未调用 `complete` 或 `review`，系统会以成员的最终回复完成任务。如果运行因错误结束，任务变为 `failed`。

## 删除任务

终态任务（completed、cancelled、failed）可从任务板硬删除。使用 dashboard 任务详情页中的删除按钮，或 WebSocket 方法 `teams.tasks.delete`：

```json
{
  "teamId": "123e4567-e89b-12d3-a456-426614174000",
  "taskId": "550e8400-e29b-41d4-a716-446655440000"
}
```

Agent 不能删除任务：`team_tasks` 没有 `delete` 操作。删除仅在任务处于终态时允许。尝试删除活跃任务会返回错误。成功时发出 `team.task.deleted` WebSocket 事件。

## 任务依赖与自动解除阻塞

创建带 `blocked_by: [task_A, task_B]` 的任务时：
- 任务状态设为 `blocked`
- 任务不可认领
- 当**所有**阻塞任务均已结束后，任务自动转换为 `pending` 并分派给其 assignee
- `failed` 和 `cancelled` 的阻塞任务也算已结束，因此依赖任务可能在没有前置任务结果的情况下运行

```mermaid
flowchart LR
    A["任务 A<br/>研究"] -->|complete、fail 或 cancel| A_DONE["任务 A：已结束"]
    B["任务 B<br/>分析"] -->|complete、fail 或 cancel| B_DONE["任务 B：已结束"]

    C["任务 C：blocked<br/>blockers=[A,B]"]

    A_DONE --> UNBLOCK["检查阻塞"]
    B_DONE --> UNBLOCK
    UNBLOCK -->|全部完成| C_READY["任务 C：pending<br/>（随后分派）"]
```

**blocked_by 验证**：系统验证 `blocked_by` 引用不会产生循环依赖，也不会引用处于终态（导致无法解除阻塞）的任务。

## Blocker 升级

成员遇到阻塞时，发布 blocker 评论：

```json
{
  "action": "comment",
  "task_id": "550e8400-...",
  "text": "找不到 API 文档",
  "type": "blocker"
}
```

自动触发：
1. 评论以 `comment_type='blocker'` 保存
2. 任务**自动失败**（`in_progress` → `failed`）
3. 成员会话取消；UI dashboard 实时更新
4. **Lead 收到来自 `system:escalation` 的升级消息**，包含被阻塞成员名称、任务编号、阻塞原因和 `retry` 指令

Lead 修复问题后可重新分派：

```json
{
  "action": "retry",
  "task_id": "550e8400-..."
}
```

升级消息默认启用。可通过设置按团队关闭：`{"blocker_escalation": {"enabled": false}}`。这只会关闭第 4 步：任务仍会自动失败。

## 审阅工作流

当成员的工作需要审批时，请在任务描述中说明，让成员调用 `review` 而不是 `complete`：

1. **成员提交审阅**：`action="review"` → 任务转为 `in_review`
2. **Lead 或人工审批**（`action="approve"`，或 dashboard）→ 任务转为 `completed`
3. **拒绝**的结果取决于由谁拒绝：
   - **Lead**（`action="reject"`）→ 原因保存为评论，任务重新分派给其 assignee
   - **人工**（dashboard）→ 任务转为 `cancelled` 并附原因；不会再次分派

如果成员改为调用 `complete`，任务直接转为 `completed`（无 in_review 阶段）。

**筛选**：Dashboard 支持按所有任务状态筛选，包括 `in_review`、`cancelled` 和 `failed`。默认状态筛选显示**所有**任务（每页 30 条）。

## 列表与搜索

**列出任务**（默认显示所有状态，每页 30 条）：

```json
{
  "action": "list"
}
```

**按状态筛选**：

```json
{
  "action": "list",
  "status": "in_review"
}
```

有效的 `status` 筛选值：

| 值 | 返回内容 |
|----|---------|
| `""` 或 `"all"`（默认） | 所有状态的任务 |
| `"active"` | 除 completed 和 cancelled 外的所有任务：pending、in_progress、blocked、in_review、failed、stale |
| `"completed"` | 已完成和已取消的任务 |
| `"in_review"` | 待审批的任务 |

**搜索**特定任务：

```json
{
  "action": "search",
  "query": "研究论文"
}
```

最多返回 5 个匹配的任务，不含结果文本。使用 `action=get` 查看结果。

## 优先级与排序

任务按优先级（最高优先）排序，然后按创建时间排序。优先级越高 = 排在列表越靠前：

```json
{
  "action": "create",
  "subject": "紧急修复",
  "assignee": "fixer_agent",
  "priority": 100
}
```

## 用户范围

不同 channel 的访问权限不同：

- **委派/系统 channel**：查看团队所有任务
- **终端用户**：只能查看自己触发的任务（按用户 ID 筛选）

结果截断：
- `action=list`：结果不显示（使用 `get` 获取完整内容）
- `action=get`：最多 8000 字符
- `action=search`：最多 5 个任务，结果不显示（使用 `get` 获取完整内容）

## 获取完整任务详情

```json
{
  "action": "get",
  "task_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

**响应**包含：
- 完整任务元数据（含 `identifier`、`status`、`priority`、`progress_percent`）
- 完整结果文本（超过 8000 字符时截断）
- 负责 agent 的 key 和带 emoji 的 display name
- 时间戳
- 评论、审计事件和附件（如有）

## 取消任务

**Lead 取消任务**：

```json
{
  "action": "cancel",
  "task_id": "550e8400-e29b-41d4-a716-446655440000",
  "text": "用户需求已变更，不再需要"
}
```

注意：取消原因通过 `text` 参数传递（不是 `reason`）。

**发生的事情**：
- 任务状态 → `cancelled`
- 若该任务正在运行委派，立即停止
- 依赖该任务的后续任务（通过 `blocked_by` 指向此任务）自动解除阻塞

## 改进的任务分派并发

任务分派使用回合后队列以避免竞争条件：lead 在一个回合中创建的任务被入队，在回合结束后统一分派。这意味着：

- 通过 `blocked_by` 设置的依赖关系在任何分派触发前已完全解析
- 每个 assignee 每轮只分派一个任务（按优先级排序）以防止取消冲突
- 已结束阻塞任务的结果自动追加到解除阻塞任务的分派内容中

## 最佳实践

1. **一起创建任务**：在一个回合中创建所有相关任务（仅 lead）
2. **始终设置 assignee**：`assignee` 字段必填——创建时指定团队成员
3. **创建前先搜索**：使用 `action=search` 检查类似任务，避免重复创建
4. **使用优先级**：根据紧急程度设置优先级（100 = 紧急，10 = 高，0 = 普通）
5. **添加依赖**：用 `blocked_by` 关联相关任务以确保执行顺序
6. **提供 context**：写清晰的描述，让成员知道需要做什么
7. **使用 blocker 评论**：遇到阻塞时，发布 `type="blocker"` 评论——lead 会自动收到通知
8. **清理已完成任务**：在 dashboard 中删除终态任务，保持任务板整洁

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
