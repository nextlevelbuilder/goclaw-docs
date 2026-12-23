> 翻译自 [English version](/teams-delegation)

# 委派与交接（Delegation & Handoff）

委派（Delegation）允许 lead 通过任务板向成员 agent 分配工作。通过 agent link 相连的 agent 还可以使用 `delegate` 工具直接互相发送工作。

## Agent 委派流程

委派通过 `team_tasks` 工具进行——lead 创建带有 assignee 的任务，系统自动将其分派给指定成员：

```mermaid
flowchart TD
    LEAD["Lead 接收用户请求"] --> CREATE["1. 在任务板上创建任务<br/>team_tasks(action=create,<br/>assignee=member)"]
    CREATE --> DISPATCH["2. 系统自动分派<br/>给指定成员"]
    DISPATCH --> MEMBER["Member agent 在<br/>独立会话中执行"]
    MEMBER --> COMPLETE["3. 任务自动完成<br/>附带结果"]
    COMPLETE --> ANNOUNCE["4. 结果通报<br/>给 lead"]

    subgraph "并行委派"
        CREATE2["create task → member_A"] --> RUNA["Member A 工作"]
        CREATE3["create task → member_B"] --> RUNB["Member B 工作"]
        RUNA --> COLLECT["结果累积"]
        RUNB --> COLLECT
        COLLECT --> ANNOUNCE2["单条合并通报<br/>发给 lead"]
    end
```

> **注意**：`spawn` 工具**仅用于自克隆子 agent**——它不接受 `agent` 参数。委派给团队成员时，使用 `team_tasks(action="create", assignee=...)`。

### `delegate` 工具

通过 agent link 连接的 agent 无需任务板即可委派：

```json
{
  "agent_key": "analyst_agent",
  "task": "Summarize the Q1 revenue figures",
  "mode": "sync",
  "timeout": 300
}
```

| 参数 | 必填 | 说明 |
|------|------|------|
| `agent_key` | 是 | 目标 agent 的 key；必须存在允许该方向的有效链接 |
| `task` | 是 | 目标 agent 应完成的工作 |
| `mode` | 否 | `async`（默认）：立即返回，稍后通报结果。`sync`：等待并直接返回结果 |
| `timeout` | 否 | `sync` 模式下的等待秒数（默认 300，最大 600） |

链接通过 `agents.links.create` WebSocket 方法或在 dashboard 中创建。创建团队不会创建链接。

## 创建委派任务

使用 `team_tasks` 工具，`action: "create"`，并填写必填的 `assignee`：

```json
{
  "action": "create",
  "subject": "分析 Q1 报告中的市场趋势",
  "description": "重点关注 Q1 营收数据和竞争对手分析",
  "assignee": "analyst_agent"
}
```

系统验证并自动分派：
- **`assignee` 必填** — 每个任务必须分配给一个团队成员
- **Assignee 必须是团队成员** — 非成员会被拒绝
- **Lead 不能自我分配** — 防止双会话执行循环
- **自动分派**：lead 的回合结束后，待处理任务自动分派给其指定的 agent

**已执行的保护措施**：
- 每个任务最多 **3 次分派** — 超过 3 次自动失败，防止无限循环
- 分派给 lead agent 的任务被阻塞并自动失败
- 成员请求（非 lead）可选择在分派前要求 lead 审批

> **先检查**：Lead 在一个回合中首次 `create` 之前，必须先 `search` 或 `list` 现有任务。否则 `create` 会返回错误，要求先检查类似任务。

## 并行委派

在同一个回合中创建多个任务——它们在回合结束后同时分派：

```json
// Lead 在一个回合中创建 2 个任务
{"action": "create", "subject": "提取事实", "assignee": "analyst1"}
{"action": "create", "subject": "提取观点", "assignee": "analyst2"}
```

结果通过**生产者-消费者通告队列**（`BatchQueue[T]`）收集，将零散完成的结果合并为单次 LLM 通告运行。Lead 收到一条合并消息，而非每个成员分别打断——显著降低 token 开销。

## 并行子 Agent 增强（#600）

除了向团队成员委派外，lead 还可以使用 `spawn` 工具为不需要特定团队成员的并行工作负载生成**自克隆子 agent**：

```json
{"action": "spawn", "task": "总结 PDF 报告", "label": "pdf-summarizer"}
```

并行子 agent 增强引入的关键行为：

### 智能 Leader 委派

leader 委派提示是**条件性的**——仅在情况真正需要委派时激活，而非强制应用于每次 spawn。这避免了在直接回复更合适时浪费 LLM 回合。

### `spawn(action=wait)` — WaitAll 编排

阻塞父 agent，直到所有已 spawn 的子 agent 完成：

```json
{"action": "wait", "timeout": 300}
```

- 父 agent 回合暂停，直到所有活跃子 agent 完成（或超时）
- 支持需要 lead 先获取所有结果再继续的协调式多步骤工作流
- 默认超时：300 秒

### 线性退避自动重试

子 agent LLM 失败时触发自动重试。通过 `SubagentConfig` 配置：

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `MaxRetries` | `2` | 每个子 agent 最大重试次数 |
| 退避 | 线性 | 每次重试等待 `attempt × 2s` 后再运行 |

### 按 Edition 的速率限制

Edition 结构上的租户范围并发限制：

| 限制 | 字段 | 说明 |
|------|------|------|
| 并发子 agent | `MaxSubagentConcurrent` | 每个租户最大同时子 agent 数 |
| Spawn 深度 | `MaxSubagentDepth` | 最大嵌套深度（子 agent spawn 子 agent） |

达到限制时，spawn 被拒绝并返回明确错误，便于 LLM 调整策略。

### `subagent_tasks` 表（Migration 34）

子 agent 任务状态持久化到 `subagent_tasks` 数据库表（migration 000034）。带 PostgreSQL 实现的 `SubagentTaskStore` 接口提供：
- 跨重启的持久任务跟踪
- 来自 `SubagentManager` 的写透持久化
- 每个任务的 token 成本存储

### Token 成本追踪

每个子 agent 的输入和输出 token 数量被累计并包含在：
- 发送给 lead 的通告消息中
- `subagent_tasks` DB 记录中（用于计费和可观测性）

### Compaction 提示持久化

当 lead agent 的 context 被压缩（摘要化）时，待处理的子 agent 和团队任务状态会保留在压缩提示中。工作连续性得以维持——lead 在摘要化后不会丢失对进行中任务的跟踪。

### Telegram 命令

两个 Telegram bot 命令可用于监控子 agent 工作：

| 命令 | 说明 |
|------|------|
| `/subagents` | 列出所有活跃子 agent 任务及状态 |
| `/subagent <id>` | 从 DB 显示特定子 agent 任务的详情 |

### 子 Agent 工具限制

`team_tasks` 通过 `SubagentDenyAlways` 在子 agent 内部被阻止。子 agent 不能创建团队任务或执行团队编排——只有 lead 才能协调团队任务板。

## 自动完成与产出物

委派完成时：

1. 关联任务标记为 `completed`，附带委派结果
2. 结果摘要持久化
3. 媒体文件（图片、文档）转发
4. 委派产出物与团队 context 关联存储
5. 会话清理

**通报内容包括**：
- 每个 member agent 的结果
- 可交付成果和媒体文件
- 耗时统计
- 引导：向用户呈现结果、委派后续任务或请求修改

## 委派搜索

没有用于查找委派目标的搜索工具。GoClaw 会在当前 agent 的 system prompt 的 `## Delegation Targets` 部分列出它链接到的每个 agent，包含 agent key、display name 和链接描述。请为每个链接编写清晰的 `description`，以便 agent 选择正确的目标。

对于团队成员，lead 则使用 `TEAM.md` 中的成员列表和 `## Team Members` 部分。

## 访问控制：Agent Link

每个委派链接（lead → member）可有独立的访问控制：

```json
{
  "user_allow": ["user_123", "user_456"],
  "user_deny": []
}
```

**并发限制**：
- 每链接：通过 agent link 上的 `max_concurrent` 配置
- 每 agent：默认最多 5 个并发委派指向任意单个成员（通过 agent 的 `max_delegation_load` 配置）

达到限制时，错误消息：`"Agent at capacity. Try a different agent or handle it yourself."`

## Handoff：对话转移

Agent 无法将对话转移给另一个 agent：没有 handoff 工具。你有两种替代方案：

- **咨询另一个 agent**：当前 agent 使用 `delegate`（或在团队中使用 `team_tasks`），并用得到的结果回复用户。对话仍由当前 agent 负责。
- **将聊天路由到另一个 agent**：在 gateway 配置的 `bindings` 中添加条目，使来自该聊天的新消息转到你选择的 agent。参见 [Agent 路由](/agents-explained#agent-路由)。

## 评估循环（Generator-Evaluator 模式）

对于迭代工作，使用带任务创建的评估模式：

```json
{"action": "create", "subject": "生成初始提案", "assignee": "generator_agent"}

// 等待结果，然后：

{"action": "create", "subject": "审阅提案并提供反馈", "assignee": "evaluator_agent"}

// Generator 根据反馈进行优化...
```

**注意**：系统不对此模式强制设置最大迭代次数。在 lead 的指令中设置自己的限制，避免无限循环。

## 进度通知

团队可以将任务更新发布到创建任务的聊天中。消息在任务发生变化时发送（已分派、报告进度、完成、失败），而不是定时发送：

```
📋 Task #3 "Analyze Q1 report" → dispatched to analyst_agent
⏳ Task #3 "Analyze Q1 report": 50% — comparing competitors
✅ Task #3 "Analyze Q1 report" completed
```

团队设置中的 `notifications` 对象控制发送哪些事件。进度和失败消息默认关闭。参见[团队通知设置](./team-messaging.md#团队通知设置)。

## 最佳实践

1. **用 `team_tasks` 委派**：创建带 `assignee` 的任务——系统自动分派
2. **不要用 `spawn` 进行委派**：`spawn` 仅用于自克隆，不用于团队成员
3. **一个回合中创建多个任务**：它们在回合结束后并行分派
4. **使用 `blocked_by`**：通过依赖关系协调任务顺序
5. **使用 `spawn(action=wait)`**：当 lead 需要所有子 agent 结果后再继续时
6. **在指令中设置迭代限制**：防止无限评估循环

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
