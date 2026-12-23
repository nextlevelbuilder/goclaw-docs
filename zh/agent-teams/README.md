> 翻译自 [English version](#agent-teams)

# Agent 团队文档

Agent 团队支持多 agent 协作，提供共享任务板、任务评论和协调委派。

## 快速导航

1. **[什么是 Agent 团队？](/teams-what-are-teams)**（82 行）
   - 团队模型概述
   - 关键设计原则
   - 真实场景示例
   - 与其他委派模型的对比

2. **[创建与管理团队](/teams-creating)**（169 行）
   - 通过 Dashboard 或 WebSocket API 创建团队
   - 用于 `delegate` 的可选 agent link
   - 管理成员
   - 团队设置与访问控制
   - TEAM.md 注入

3. **[任务板](/teams-task-board)**（218 行）
   - 任务生命周期与状态
   - 核心 `team_tasks` 工具操作
   - 创建、认领、完成、取消
   - 任务依赖与自动解除阻塞
   - 分页与用户范围

4. **[团队消息](/teams-messaging)**（156 行）
   - 任务评论与阻塞升级
   - 成员请求
   - 领域事件与 WebSocket 事件
   - 通知设置
   - 最佳实践

5. **[委派与交接](/teams-delegation)**（297 行）
   - 基于任务的委派
   - `delegate` 工具（同步与异步）
   - 并行批处理
   - system prompt 中的委派目标
   - 将聊天路由到另一个 agent
   - 评估循环模式
   - 访问控制与并发限制

## 核心概念

**Lead Agent**：编排工作，创建任务，委派给成员，汇总结果。接收包含完整指令的 `TEAM.md`。

**Member Agent**：执行分派的任务，报告进度和结果。通过工具按需获取 context。

**任务板**：共享工作跟踪器，支持优先级、依赖关系和生命周期跟踪。

**任务评论**：成员和 lead 在任务上留下的备注与阻塞报告。

**委派（Delegation）**：Lead 通过 `team_tasks` 将任务分配给成员；通过 agent link 相连的 agent 还可以使用 `delegate`。

## 工具参考

| 工具 | 操作 | 使用者 |
|------|------|--------|
| `team_tasks` | list, get, create, claim, complete, cancel, search, comment, progress 等 | 所有团队成员 |
| `spawn` | （操作隐式） | 仅 lead |
| `delegate` | （操作隐式） | 与目标之间有 agent link 的 agent |

## 实现文件

GoClaw 源文件（只读参考）：

- `internal/tools/team_tool_manager.go` - 共享后端
- `internal/tools/team_tasks_tool.go` - 任务板工具
- `internal/tools/team_tasks_mutations.go` - 任务评论、进度、附件
- `internal/tools/delegate_tool.go` - `delegate` 工具
- `internal/store/pg/teams.go` - PostgreSQL 实现

## 入门指南

1. 从[什么是 Agent 团队？](/teams-what-are-teams)开始，了解概念概述
2. 阅读[创建与管理团队](/teams-creating)，搭建你的第一个团队
3. 学习[任务板](/teams-task-board)，创建和管理工作
4. 阅读[团队消息](/teams-messaging)，了解通信模式
5. 掌握[委派与交接](/teams-delegation)，分配工作

## 常见工作流

### 并行研究（3 个 agent）
1. Lead 创建 3 个任务
2. 并行委派给 analyst、researcher、writer
3. 结果自动一起通报
4. Lead 汇总并响应

### 迭代审核（2 个 agent）
1. Lead 为 generator 创建任务
2. 等待结果
3. 以 generator 的输出为基础，为 reviewer 创建第二个任务
4. 审查反馈
5. 如需要则循环

### 咨询专家（已链接的 agent）
1. 用户提出专业问题
2. 当前 agent 识别到专业能力缺口
3. 使用 `delegate` 将问题发送给已链接的专家
4. 专家的回答返回给当前 agent
5. 当前 agent 回复用户

## 设计理念

- **以 Lead 为中心**：lead 获得完整 TEAM.md；成员在任务会话中获得较短的版本
- **任务跟踪**：通过 `team_tasks` 分配的工作会在任务板上跟踪
- **自动完成**：无需手动状态管理
- **并行批处理**：高效结果聚合
- **开放失败（Fail-open）**：访问控制配置异常时默认开放
