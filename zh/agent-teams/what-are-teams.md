> 翻译自 [English version](/teams-what-are-teams)

# 什么是 Agent 团队？

Agent 团队让多个 agent 协作完成共享任务。**Lead** agent 负责编排工作，**member** agent 独立执行任务并将结果汇报回来。

## 团队模型

团队由以下部分组成：
- **Lead Agent**：编排工作，通过 `team_tasks` 创建和分配任务，委派给成员，汇总结果
- **Member Agent**：接收分派的任务，独立执行，完成后提交结果，可报告进度并在任务上发表评论
- **共享任务板**：跟踪工作、依赖关系、优先级和状态
- **任务评论**：通过 `team_tasks(action="comment")` 在任务上留下备注和阻塞报告

```mermaid
flowchart TD
    subgraph Team["Agent 团队"]
        LEAD["Lead Agent<br/>编排工作，创建任务，<br/>委派给成员，汇总结果"]
        M1["Member A<br/>执行分配的任务"]
        M2["Member B<br/>执行分配的任务"]
        M3["Member C<br/>执行分配的任务"]
    end

    subgraph Shared["共享资源"]
        TB["任务板<br/>创建、跟踪、完成任务"]
        MB["任务评论<br/>备注、阻塞报告"]
    end

    USER["用户"] -->|消息| LEAD
    LEAD -->|创建任务 + 分配| M1 & M2 & M3
    M1 & M2 & M3 -->|结果自动通报| LEAD
    LEAD -->|汇总响应| USER

    LEAD & M1 & M2 & M3 <--> TB
    LEAD & M1 & M2 & M3 <--> MB
```

## 关键设计原则

**以 Lead 为中心的 TEAM.md**：lead 收到包含完整编排指令的 `TEAM.md`——工作流、任务规划、跟进提醒。成员收到较短的 `TEAM.md`，包含执行引导，且仅出现在由分派任务启动的会话中；普通聊天中不包含该文件，因此空闲 agent 不浪费 token。

**任务跟踪**：lead 通过 `team_tasks` 分配的工作就是任务板上的任务，因此其状态、负责人和结果始终可见。在一个轮次中创建任务之前，lead 必须先 `search` 或 `list` 现有任务；否则 `create` 会返回错误。

**自动完成**：委派完成后，关联任务自动标记为完成。执行期间创建的文件自动关联到任务。无需手动记录。

**阻塞升级**：成员可以在任务上发布 blocker 评论标记自己被阻塞。这会自动使任务失败，并向 lead 发送升级消息，包含被阻塞的成员名称、任务主题、阻塞原因和重试指令。

**并行批处理**：当多个成员同时工作时，结果会被收集并以单条合并通报发送给 lead。

**成员范围**：成员没有 spawn 或委派权限。他们在团队结构内工作——执行任务、报告进度、通过任务评论沟通。

## 团队 Workspace

每个团队有一个共享 workspace 用于存放任务执行期间生成的文件。Workspace 范围可配置：

| 模式 | 目录 | 使用场景 |
|------|------|----------|
| **Isolated**（默认） | `{dataDir}/teams/{teamID}/{chatID}/` | 每次对话独立隔离 |
| **Shared** | `{dataDir}/teams/{teamID}/` | 所有成员访问同一文件夹 |

通过团队设置中的 `workspace_scope: "shared"` 配置。任务执行期间写入的文件自动存储在 workspace 中并关联到当前任务。

## V3 编排变更

在 v3 中，团队采用**基于任务板的分派模型**，取代旧的 `spawn(agent=...)` 流程。

### 轮次后分派（BatchQueue）

Lead 轮次期间创建的任务会被排队（`PendingTeamDispatchFromCtx`），并在**轮次结束后**分派——而非内联分派。这确保 `blocked_by` 依赖关系在任何成员收到任务前已完全设置好。

```
Lead 轮次结束
  → BatchQueue 刷新待分派任务
  → 每个 assignee 通过 bus 收到入站消息
  → Member agent 在独立 session 中执行
```

### 领域事件总线

任务状态变更以 `team.task.*` 事件（`team.task.created`、`team.task.assigned`、`team.task.completed` 等）的形式在消息总线和 WebSocket 上广播，因此 dashboard 可实时更新，无需轮询。领域事件总线承载 `delegate.*` 事件，但不包含团队任务事件。

### 断路器

任务在 **3 次分派尝试**（`maxTaskDispatches`）后自动失败。这防止了成员 agent 反复失败或拒绝任务时的无限循环。分派次数记录在 `metadata.dispatch_count` 中。

### WaitAll 模式

Lead 可以并行创建多个任务，它们同时分派。当所有成员任务完成后，`DispatchUnblockedTasks` 自动分派等待中的依赖任务（按优先级排序）。Lead 仅在所有分支解决后才汇总结果。

> **Spawn 工具变更**：v3 中 `spawn(agent="member")` 不再有效。Lead 必须改用 `team_tasks(action="create", assignee="member")`。系统会拒绝直接 spawn-to-agent 调用并给出提示性错误。

## 真实场景示例

**场景**：用户请求 lead 分析一篇研究论文并撰写摘要。

1. Lead 接收请求
2. Lead 调用 `team_tasks(action="create", subject="Extract key points from paper", assignee="researcher")` — 系统将任务分派给 researcher，附带关联的 `team_task_id`
3. 在同一轮次中，lead 调用 `team_tasks(action="create", subject="Write summary", assignee="writer", description="Use the researcher's findings", blocked_by=["<researcher-task-id>"])` — 该任务以 `blocked` 状态开始
4. Researcher 接收任务，独立工作，调用 `team_tasks(action="complete", result="<findings>")` — 任务完成，lead 收到通知
5. Writer 的任务在 researcher 完成后自动解除阻塞，writer 完成并提交结果
6. Lead 汇总并向用户发送最终响应

## 团队 vs. 其他委派模型

| 方面 | Agent 团队 | 简单委派 | Agent Link |
|------|-----------|---------|-----------|
| **协调方式** | Lead 通过任务板编排 | 父级等待结果 | 点对点直连 |
| **任务跟踪** | 共享任务板、依赖关系、优先级 | 无跟踪 | 无跟踪 |
| **消息通信** | 任务评论 | 仅父级 | 仅父级 |
| **可扩展性** | 设计支持 3-10 名成员 | 简单父子结构 | 一对一链接 |
| **TEAM.md Context** | Lead 获得完整指令；成员获得执行引导 | 不适用 | 不适用 |
| **使用场景** | 并行研究、内容审核、分析 | 快速委派并等待 | 一个 agent 通过 `delegate` 咨询另一个 agent |

**适合使用团队的情况**：
- 3+ 个 agent 需要协同工作
- 任务存在依赖关系或优先级
- 成员需要相互通信
- 结果需要并行批处理

**适合简单委派的情况**：
- 一个父级委派给一个子级
- 需要快速同步结果
- 不需要团队内通信

**适合 Agent Link 的情况**：
- 某个 agent 需要通过 `delegate` 将任务发送给特定的 agent
- 不需要任务板或编排

<!-- goclaw-source: 050aafc9 | 更新: 2026-04-09 -->
