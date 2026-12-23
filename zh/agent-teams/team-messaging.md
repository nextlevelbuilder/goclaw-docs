> 翻译自 [English version](/teams-messaging)

# 团队消息

团队成员通过任务评论进行沟通。Lead 和成员使用 `team_tasks` 工具的 `comment` 操作，GoClaw 会将成员的评论与任务结果一起发送给 lead。没有单独的 mailbox 或直接消息工具。

## 任务评论

| 参数 | 必填 | 说明 |
|------|------|------|
| `action` | 是 | `comment` |
| `task_id` | lead 必填 | 任务 UUID。正在执行已分派任务的成员可以省略——使用当前任务 |
| `text` | 是 | 评论文本，最多 10,000 个字符 |
| `type` | 否 | `note`（默认）或 `blocker` |

## 发布评论

**Member 在当前任务上评论**：

```json
{
  "action": "comment",
  "text": "五个来源中有两个需要付费，因此我使用了公开摘要。"
}
```

**发生的事情**：
1. 评论保存到任务上
2. 向 UI 广播 `team.task.commented` 事件
3. 成员的运行结束时，最近 5 条评论会附加到通报给 lead 的结果中

**响应**：
```
Comment added to task #3 "Extract key points" (id: <uuid>). Your comment will be included in the task report sent to the leader. Continue working on the task.
```

正在运行的成员看不到 lead 的新评论。若要调整工作方向，请等待结果后创建后续任务，或取消该任务并创建新任务。

**跨团队保护**：只能在自己团队的任务上评论。其他任务 ID 会失败，错误为 `"task does not belong to your team"`。

## 报告阻塞

带 `type="blocker"` 的评论会使任务失败，并告知 lead 缺少什么：

```json
{
  "action": "comment",
  "type": "blocker",
  "text": "第 2 步需要原始数据集。"
}
```

完整流程参见 [Blocker 升级](./task-board.md#blocker-升级)。

## 向队友求助

成员之间不能直接发消息。如果团队允许成员请求，成员可以为队友创建 `request` 任务：

```json
{
  "action": "create",
  "task_type": "request",
  "subject": "审阅方法论部分",
  "assignee": "analyst_agent"
}
```

成员请求默认关闭。在团队设置中开启：

```json
{
  "member_requests": {
    "enabled": true,
    "auto_dispatch": true
  }
}
```

当 `auto_dispatch: false`（默认）时，请求以 `pending` 状态创建，而不是立即分派给队友。

## 读取评论

`team_tasks(action="get", task_id="<uuid>")` 返回任务及其评论、事件和附件。

## Domain Event Bus

除任务事件外，GoClaw 还使用类型化的 **Domain Event Bus**（`eventbus.DomainEventBus`）在 v3 pipeline 内部传播事件。这与用于路由的 channel 消息总线相互独立。

Domain event bus 定义于 `internal/eventbus/domain_event_bus.go`：

```go
type DomainEventBus interface {
    Publish(event DomainEvent)                                    // 非阻塞入队
    Subscribe(eventType EventType, handler DomainEventHandler) func() // 返回取消订阅函数
    Start(ctx context.Context)
    Drain(timeout time.Duration) error
}
```

**关键特性**：
- 异步 worker 池（默认 2 个 worker，队列深度 1000）
- 基于 `SourceID` 的去重窗口（默认 5 分钟）——防止重复处理
- 可配置重试（默认 3 次，指数退避）
- 关闭时优雅 drain

**事件类型目录**（定义于 `eventbus/event_types.go`）：

| 事件类型 | 触发时机 |
|---------|---------|
| `session.completed` | 一次 agent 运行结束 |
| `episodic.created` | 情节记忆摘要已存储 |
| `entity.upserted` | 知识图谱实体已更新 |
| `run.completed` | Agent pipeline 运行完成 |
| `tool.executed` | 工具调用完成（用于指标采集） |
| `vault.doc_upserted` | Vault 文档已注册或更新 |
| `delegate.sent` | 委派已分派给成员 |
| `delegate.completed` | 被委派方成功完成 |
| `delegate.failed` | 委派失败 |

这些事件驱动 v3 enrichment pipeline（情节记忆、知识图谱、vault 索引），与 UI 使用的 WebSocket 团队事件相互独立。

## WebSocket 团队事件

为实现 UI 实时更新，团队活动通过 `msgBus.Broadcast` 发出 WebSocket 事件。这些事件与 domain event bus 相互独立，针对已连接的 dashboard 客户端。

发布评论时，向 UI 广播 `team.task.commented` 事件：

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

### 任务生命周期事件 API

任务生命周期事件（创建、分配、完成、审批、拒绝、评论、失败等）也可通过 REST 端点获取：

```
GET /v1/teams/{id}/events
```

该端点返回团队所有任务状态变更的分页审计日志，适用于合规审查或构建自定义 dashboard。

## 使用场景

**成员备注**（`comment`）："数据仅涵盖 2024 年。我没有包含 2023 年。"

**成员阻塞**（`comment`、`type="blocker"`）："我在第 2 步被阻塞——我需要原始数据集。"

**成员请求**（`create`、`task_type="request"`）："审阅方法论部分。"

> **注意**：使用 `team_tasks(action="progress")` 报告状态更新，而非使用评论。

## Loop Kill 时自动失败

若成员 agent 的运行被循环检测器终止（卡死或无限循环），任务自动转换为 `failed`：

- 循环检测器识别卡死模式——相同参数和结果的相同工具调用重复出现，或没有进展的只读操作连续出现
- 触发 critical 级别时，运行被终止，团队任务管理器将任务标记为 `failed`
- Lead agent 收到通知，可重新分配或用更新的指令重试

这可防止无限循环阻塞团队进度——agent 可以安全地尝试探索性任务，而不必担心永久卡死。

## 团队通知设置

团队任务事件可转发到聊天 channel。默认配置较为保守——仅开启高信噪比事件，以减少噪音。

| 事件 | 默认 | 说明 |
|------|------|------|
| `dispatched` | 开启 | 任务分派给成员 |
| `new_task` | 开启 | 新任务创建（用户触发） |
| `completed` | 开启 | 任务完成 |
| `progress` | 关闭 | 成员更新进度 |
| `failed` | 关闭 | 任务失败 |
| `commented` | 关闭 | 任务添加评论 |
| `slow_tool` | 关闭 | 工具调用超过自适应阈值时的系统告警 |

默认投递模式为 `direct`（出站 channel）。设置 `mode: "leader"` 可将所有通知路由经由 lead agent。

在团队设置中配置通知：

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

## 最佳实践

1. **保持简洁**：评论聚焦且可操作
2. **将 context 写入任务**：成员开始时会看到任务描述，因此请在其中包含他们需要的一切
3. **仅在卡住时使用 blocker**：`blocker` 评论会结束成员的运行并使任务失败
4. **引用任务**：提及任务编号以建立 context（"任务 #3 中有来源列表"）
5. **将反馈写入任务**：要更改 `failed` 或 `stale` 任务，先 `update` 其描述，再 `retry`。对于已完成的任务，创建后续任务

## 消息持久化

评论随任务一起持久化到数据库：
- 每条评论记录其作者、类型（`note` 或 `blocker`）和时间戳
- 通过 `team_tasks` 进行的审批和拒绝也会记录为评论
- 完整评论历史可用于审计/审阅

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
