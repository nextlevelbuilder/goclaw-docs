> 翻译自 [English version](/troubleshoot-agent-teams)

# Agent Team 问题

> 团队创建、委派、任务路由和 agent 间通信的故障排除。

## 概览

Agent team 让 lead agent 通过共享任务板、任务评论和共享工作区目录协调多个 member agent 的工作。大多数问题分为四类：团队设置、任务生命周期、派发失败和评论错误。

## 团队创建

| 问题 | 原因 | 解决方案 |
|---------|-------|----------|
| Member agent 未加入团队 | 团队创建时未找到 agent key | 创建团队前在仪表盘确认 agent key 存在 |
| 日志中出现 `failed to add member` | `teams.create` 时添加成员的 DB 错误 | 检查 PostgreSQL 连接；重试团队创建 |
| Agent 显示错误角色 | 创建时角色分配错误 | 通过仪表盘移除并以正确角色重新添加该成员 |

## 委派与子 Agent

| 问题 | 原因 | 解决方案 |
|---------|-------|----------|
| 任务自动失败并显示 "auto-failed after N dispatch attempts" | Agent 连续 3 次未完成任务（触发熔断）| 检查 member agent 的日志中是否有重复错误；修复根本问题后重新创建任务 |
| 日志中出现 `team_tasks.dispatch: cannot resolve agent` | 派发时数据库中未找到分配的 agent ID | 确认 member agent 未被删除；将任务重新分配给活跃成员 |
| 日志中出现 `team_tasks.dispatch: inbound buffer full` | 消息总线入站队列已满 | 短暂性——派发器在下一个 ticker tick 时重试（最多 5 分钟）；持续发生时减少并发团队任务量 |
| 使用了 `spawn` 而非委派 | Agent 克隆了自身而非委派给 team member | 指示 lead agent："不要使用 `spawn` 进行团队委派——请改用 `team_tasks`" |
| 子 Agent 工作区未创建 | 运行开始时工作区目录创建失败 | 检查 `data_dir` 权限；确保配置的数据目录可写 |

## 任务路由

| 问题 | 原因 | 解决方案 |
|---------|-------|----------|
| 任务卡在 `pending` 或 `blocked` 状态 | 未分配 owner（`pending`），或阻塞任务尚未结束（`blocked`） | 通过仪表盘分配 owner，或等待阻塞任务结束——当成员在阻塞任务上的运行结束时，解除阻塞的任务会被派发 |
| `only the team lead can perform this action` | Member agent 尝试了仅 lead 可执行的操作（cancel、update、approve、reject 或 retry） | 只有 lead agent 的会话可以执行此操作；检查哪个 agent 在调用 `team_tasks` |
| `only the assigned task owner can update progress` | Lead 尝试更新 member 任务的进度 | 进度更新必须来自分配的 member agent；任务完成时 lead 会自动收到结果 |
| `blocked_by contains invalid task ID` | `blocked_by` 列表引用了不存在或不属于本团队的任务 UUID | 先创建依赖任务；在 `blocked_by` 中使用其返回的 UUID |
| `assignee not found` 或 `agent is not a member of this team` | 受托人 key 有误或 agent 已从团队中移除 | 在仪表盘团队页面的成员列表中验证 agent key（agent 也会在 `team_tasks(action="list")` 的 `hint` 字段中获得它）；如需要重新添加 agent |
| `You must check existing tasks first` | Agent 未先搜索重复任务就调用了 `create` | 创建新任务前先调用 `team_tasks(action="search", query="<keywords>")` |
| `task is not in a deletable state` | 在仪表盘中或通过 `teams.tasks.delete` 尝试删除仍处于活跃状态的任务 | 只有 `completed`、`failed` 或 `cancelled` 的任务才能删除；先取消任务 |

## 团队消息

| 问题 | 原因 | 解决方案 |
|---------|-------|----------|
| `task does not belong to your team` | 在其他团队的任务上评论 | 使用 `team_tasks(action="list")` 返回的任务 ID |
| `text is required for comment action` | 缺少评论正文 | 在工具参数中包含 `text` 字段 |
| `comment text too long (max 10000 chars)` | 评论超出限制 | 缩短评论，或用 `team_tasks(action="attach")` 附加工作区文件 |
| `failed to add comment` | 持久化评论时 DB 错误 | 检查 PostgreSQL 日志；通常是短暂性错误 |
| Agent 寻找向队友发消息的工具 | Agent 没有直接消息工具 | 使用 `team_tasks(action="comment")`——参见[团队消息](/teams-messaging) |

## 子 Agent 编排（v3）

GoClaw v3 新增结构化子 Agent 管理。使用 `spawn` 配合 `action=wait` 或自动重试/并发系统时可能出现以下问题。

| 问题 | 原因 | 解决方案 |
|---------|-------|----------|
| `spawn` 配合 `action=wait` 永不返回 | 所有子 agent 均失败或超时 | 检查子 agent 日志；所有子节点完成或 `timeout` 到期后父节点才解除阻塞 |
| context 压缩后子 agent 结果丢失 | 进行中的任务不在压缩 prompt 中 | 任务已持久化到 `subagent_tasks` DB 表（migration 000034）——结果在摘要化后仍保留 |
| `max concurrent subagents reached` | 租户达到 edition `MaxSubagentConcurrent` 限制 | 减少并行 spawn 数量或升级 edition；限制按租户划分范围 |
| `spawn depth limit reached (x/y)` | 嵌套 spawn 超过 `maxSpawnDepth`（默认 1）或 edition 的 `MaxSubagentDepth` | 扁平化委派链；子 agent 不能超过配置深度进行 spawn |
| 子 Agent 自动重试但输出有误 | LLM 失败时默认 `MaxRetries=2` 线性退避触发 | 正常——重试提高可靠性；如输出错误，检查 agent 指令 |
| Telegram `/subagents` 命令显示空 | `subagent_tasks` 表未迁移 | 运行待处理的 DB migration；migration 000034 创建该表 |
| `BatchQueue` 结果乱序 | BatchQueue 按 tenant:agent 批次处理，不按插入顺序 | 正常——如需排序，使用 `blocked_by` 任务依赖 |

**检查子 Agent 状态：**
- Telegram：`/subagents` 列出所有活跃任务；`/subagent <id>` 显示 DB 详情
- 仪表盘：Teams → 任务板实时显示子 agent 任务状态

## 诊断

使用仪表盘的 **Teams** 视图检查任务状态、事件和成员状态。服务器端事件实时流式传输——按 `team_id` 过滤以缩小排查范围。

如需低级调试，查询任务本身：

```
team_tasks(action="get", task_id="<uuid>")
```

响应中的 `events` 字段包含任务的状态变更历史。你也可以通过 `GET /v1/teams/{id}/events` 读取团队的事件日志。

## 下一步

- [Agent Teams 指南](/teams-what-are-teams) — 团队设置、角色和任务板
- [常见问题](/troubleshoot-common) — 通用 gateway 和 agent 故障排除

<!-- goclaw-source: 050aafc9 | 更新: 2026-04-09 -->
