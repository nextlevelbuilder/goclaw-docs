> 翻译自 [English version](/teams-creating)

# 创建与管理团队

通过 Dashboard 或 WebSocket API 创建团队。系统记录 lead 和成员，将 `TEAM.md` 注入 lead 的 system prompt，并为所有成员开启任务板访问权限。

## 快速开始

**创建团队**，指定 lead agent 和成员：

**通过 WebSocket RPC**（`teams.create`）：

```json
{
  "name": "Research Team",
  "lead": "researcher_agent",
  "members": ["analyst_agent", "writer_agent"],
  "description": "Parallel research and writing"
}
```

**Dashboard**：Teams → Create Team → 选择 Lead → 添加成员 → Save

Teams 列表页支持**卡片/列表切换**，可在可视卡片布局与紧凑列表视图之间切换。

## 创建时发生了什么

创建团队时，系统会：

1. **验证** lead 和 member agent 是否存在
2. **创建团队记录**，`status=active`
3. **将 lead 添加为成员**，`role=lead`
4. **添加每个成员**，`role=member`
5. **注入 TEAM.md** 到 lead 的 system prompt，包含完整编排指令
6. **为所有团队成员启用任务板**

创建团队不会创建 agent link。Lead 通过 `team_tasks` 分配工作，无需链接。如果还希望 lead 能对某个成员调用 `delegate` 工具，请自行通过 `agents.links.create` 添加链接：

```json
{
  "sourceAgent": "researcher_agent",
  "targetAgent": "analyst_agent",
  "direction": "outbound"
}
```

## 团队生命周期

```mermaid
flowchart TD
    CREATE["管理员创建团队<br/>(name, lead, members)"] --> INJECT["TEAM.md 自动注入<br/>到 lead 的 system prompt"]
    INJECT --> READY["团队就绪"]

    READY --> MANAGE["管理员管理团队"]
    MANAGE --> ADD["添加成员<br/>→ 刷新 TEAM.md"]
    MANAGE --> REMOVE["移除成员<br/>→ 刷新 TEAM.md"]
    MANAGE --> DELETE["删除团队<br/>→ 从 DB 硬删除记录"]
```

## 管理团队成员

在 Dashboard 的团队页面管理成员，或使用以下 WebSocket RPC 方法。

**添加成员**（`teams.members.add`；`role` 默认为 `member`，也可为 `reviewer`）：

```json
{
  "teamId": "550e8400-e29b-41d4-a716-446655440000",
  "agent": "analyst_agent",
  "role": "member"
}
```

**移除成员**（`teams.members.remove`；`agentId` 接受 agent key 或 UUID）：

```json
{
  "teamId": "550e8400-e29b-41d4-a716-446655440000",
  "agentId": "analyst_agent"
}
```

添加或移除成员时，你手动创建的 agent link 不会改变。

**列出团队成员**（`teams.get` 返回团队及其 `members`）：

```json
{
  "teamId": "550e8400-e29b-41d4-a716-446655440000"
}
```

API 返回的成员信息包含完整的 **agent 元数据**（display name、emoji、描述、模型），便于 dashboard 渲染丰富的成员卡片。

## Lead 与 Member 角色对比

| 能力 | Lead | Member |
|------|------|--------|
| 接收 TEAM.md | 是（完整编排指令） | 较短版本，仅在分派任务的会话中 |
| 在任务板上创建任务 | 是 | 否 |
| 委派任务给成员 | 是 | 否 |
| 执行委派的任务 | 否 | 是 |
| 通过任务板报告进度 | 否 | 是 |
| 在任务上评论 | 是 | 是 |
| Spawn / 委派权限 | 是 | 否 |
| 自我分配任务 | 否 | 不适用 |

> **注意**：Lead agent 不能自我分配任务。尝试这样做会被拒绝，以防止 lead 同时充当协调者和执行者的双会话循环。

成员在团队结构内工作。他们没有 spawn 或委派能力——其职责是执行分配的任务并报告结果。

## 团队设置与访问控制

团队通过设置 JSON 支持细粒度的访问控制和行为配置：

```json
{
  "version": 2,
  "allow_user_ids": ["user_123", "user_456"],
  "deny_user_ids": [],
  "allow_channels": ["telegram", "slack"],
  "deny_channels": [],
  "followup_interval_minutes": 30,
  "followup_max_reminders": 3,
  "escalation_mode": "notify_lead",
  "escalation_actions": [],
  "workspace_scope": "isolated",
  "workspace_quota_mb": 500,
  "blocker_escalation": {
    "enabled": true
  }
}
```

**访问控制字段**：
- `allow_user_ids`：仅这些用户可触发团队工作（空 = 开放访问）
- `deny_user_ids`：屏蔽这些用户（deny 优先于 allow）
- `allow_channels`：仅来自这些 channel 的消息触发团队工作（空 = 开放）
- `deny_channels`：屏蔽来自这些 channel 的消息

系统 channel（`teammate`、`system`）无论设置如何始终通过访问检查。

**版本**：
- `version`：设为 `2` 可开启跟进提醒，以及对卡住和过期任务的自动恢复。缺失或更低时，这些后台检查会跳过该团队

**跟进与升级字段**：
- `followup_interval_minutes`：进行中任务自动跟进提醒的间隔（分钟）
- `followup_max_reminders`：每个任务最大跟进提醒次数
- `escalation_mode`：处理过期任务的方式——`"notify_lead"`（发送通知）或 `"fail_task"`（自动使任务失败）
- `escalation_actions`：升级时的额外操作

**阻塞升级**：
- `blocker_escalation.enabled`：blocker 评论使任务失败时，lead 是否收到升级消息（默认：`true`）

成员在进行中的任务上发布 blocker 评论时，任务始终会自动失败。启用 `blocker_escalation`（默认）时，lead 还会收到包含阻塞原因和重试指令的升级消息。设置 `enabled: false` 只会关闭该消息：任务仍会失败。

**Workspace 字段**：
- `workspace_scope`：`"isolated"`（默认，每次对话独立文件夹）或 `"shared"`（所有成员共享一个文件夹）
- `workspace_quota_mb`：团队 workspace 的磁盘配额（MB）

**其他字段**：
- `notifications`：哪些任务事件会发送到聊天 channel，以及发送方式。参见[团队通知设置](./team-messaging.md#团队通知设置)

**设置团队配置**（`teams.update`；你发送的 `settings` 对象会替换已存储的对象，因此请包含所有要保留的字段，包括 `version`）：

```json
{
  "teamId": "550e8400-e29b-41d4-a716-446655440000",
  "settings": {
    "version": 2,
    "allow_user_ids": ["user_123"],
    "allow_channels": ["telegram"],
    "blocker_escalation": {"enabled": true}
  }
}
```

## 团队状态

团队有一个 `status` 字段。新团队创建时为 `active`，没有任何操作会更改该状态，因此团队无法归档或禁用。

要移除团队，使用删除操作——从数据库中硬删除记录。没有 `deleted` 状态。

**删除团队**（`teams.delete`）：

```json
{
  "teamId": "550e8400-e29b-41d4-a716-446655440000"
}
```

## System Prompt 中的团队成员

团队激活时，GoClaw 会在 lead agent 的 system prompt 中注入 `## Team Members` 部分，列出团队中的所有人。每条记录显示 agent key、display name、角色和专业能力摘要（截断为 80 个字符）：

```
## Team Members

Your team (use agent_key as assignee in team_tasks):
- researcher_agent (Research Expert) [lead] — Research planning and synthesis
- analyst_agent (Data Analyst) [member] — Data analysis and visualization
- writer_agent (Content Writer) [member] — Technical writing
```

这让 lead 可以通过 key 正确分配任务，无需猜测。成员添加或移除时，该部分自动更新。

## Lead Workspace 解析

分派团队任务时，lead agent 会为 lead 和成员解析各自的团队 workspace 目录。此解析过程完全透明——agent 使用普通文件路径，**WorkspaceInterceptor** 会自动将请求重写到正确的团队 workspace context。

isolated 模式（`workspace_scope: "isolated"`）下，每次对话拥有独立文件夹；shared 模式下，所有成员读写同一个团队目录。

## 媒体自动复制

从包含媒体文件（图片、文档）的对话中创建任务时，GoClaw 会自动将这些文件复制到团队 workspace 的 `{team_workspace}/attachments/` 目录。尽可能使用硬链接以提高效率，无法硬链接时回退为复制。文件经过验证并以严格权限（0640）保存。

## TEAM.md 注入

`TEAM.md` 是在 agent 解析时动态生成的虚拟文件——不存储在磁盘上。注入到 system prompt 时用 `<system_context>` 标签包裹。

**Lead 的 TEAM.md** 包含：
- 团队名称和描述
- 队友列表（含角色和专业能力）
- **工作流**：先检查任务板，再创建带 `assignee` 的任务——由系统分派
- **任务规划**：在一个批次中创建整个任务图，用 `blocked_by` 表示依赖关系
- 跟进提醒指引

**成员的 TEAM.md**（仅在由分派任务启动的会话中）包含：
- 团队名称和队友列表
- 专注于委派工作的指令
- 如何通过 `team_tasks(action="progress", percent=50, text="...")` 报告进度
- 如何在任务上评论并报告阻塞（如果启用了成员请求，还可向队友请求帮助）

当团队配置变更（成员添加/移除、设置更新）时，context 自动刷新。

## 下一步

- [Task Board](./task-board.md) — 创建和管理任务
- [Team Messaging](./team-messaging.md) — 成员间通信
- [Delegation & Handoff](./delegation-and-handoff.md) — 编排工作

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
