> 翻译自 [English version](/scheduling-cron)

# 定时任务与 Cron

> 自动触发 agent 执行 — 单次、按固定间隔或按 cron 表达式。

## 概述

GoClaw 的 cron 服务让你可以为任意 agent 安排固定计划执行的消息任务。任务持久化到 PostgreSQL，重启后不丢失。调度器每秒检查到期任务，并在并行 goroutine 中执行。

支持三种调度类型：

| 类型 | 字段 | 描述 |
|---|---|---|
| `at` | `atMs` | 在特定 Unix 时间戳（毫秒）一次性执行 |
| `every` | `everyMs` | 按毫秒间隔重复执行 |
| `cron` | `expr` | 标准 5 字段 cron 表达式（由 gronx 解析） |

一次性（`at`）任务执行后自动删除。

```mermaid
stateDiagram-v2
    [*] --> Active: 任务创建 / 启用
    Active --> Running: 到达执行时间
    Running --> Active: 重新调度（every / cron）
    Running --> Deleted: 一次性（at）执行后删除
    Active --> Paused: enabled 设为 false
    Paused --> Active: enabled 设为 true
```

## 创建任务

### 通过 Dashboard

进入 **Cron → New Job**，填写计划、agent 要处理的消息，以及可选的投递 channel。

### 通过网关 WebSocket API

GoClaw 使用 WebSocket RPC。发送 `cron.create` 方法调用：

```json
{
  "type": "req",
  "id": "1",
  "method": "cron.create",
  "params": {
    "name": "daily-standup-summary",
    "schedule": {
      "kind": "cron",
      "expr": "0 9 * * 1-5",
      "tz": "Asia/Ho_Chi_Minh"
    },
    "message": "Summarize yesterday's GitHub activity and post a standup update.",
    "deliver": true,
    "deliverChannel": "telegram",
    "deliverTo": "123456789",
    "agentId": "3f2a1b4c-0000-0000-0000-000000000000"
  }
}
```

### 通过内置 `cron` 工具（agent 创建的任务）

Agent 可以在对话中使用 `cron` 工具（`action: "add"`）为自己安排后续任务。GoClaw 会自动去除 `description` 字段开头的 tab 缩进，并验证参数以防止格式错误的任务创建。

```json
{
  "action": "add",
  "job": {
    "name": "check-server-health",
    "schedule": { "kind": "every", "everyMs": 300000 },
    "message": "Check if the API server is responding and alert me if it's down."
  }
}
```

### 通过 CLI

```bash
# 列出任务（仅活跃任务）
goclaw cron list

# 列出所有任务（包括已禁用）
goclaw cron list --all

# 以 JSON 格式列出
goclaw cron list --json

# 启用或禁用任务
goclaw cron toggle <jobId> true
goclaw cron toggle <jobId> false

# 删除任务
goclaw cron delete <jobId>
```

## 任务字段

| 字段 | 类型 | 描述 |
|---|---|---|
| `name` | string | Slug 标签 — 仅小写字母、数字、连字符（如 `daily-report`）。每个 agent 和 tenant 内必须唯一 — 使用已存在的名称创建任务会失败（未指定 `agentId` 创建的任务不做检查） |
| `agentId` | string | 执行任务的 agent UUID（省略则使用默认 agent） |
| `enabled` | bool | `true` = 活跃，`false` = 暂停 |
| `schedule.kind` | string | `at`、`every` 或 `cron` |
| `schedule.atMs` | int64 | Unix 时间戳（毫秒，用于 `at`） |
| `schedule.everyMs` | int64 | 间隔毫秒数（用于 `every`） |
| `schedule.expr` | string | 5 字段 cron 表达式（用于 `cron`） |
| `schedule.tz` | string | 用于 `cron` 表达式的 IANA 时区。省略则使用网关默认时区。对 `at`（绝对时间戳）和 `every`（间隔）无效 |
| `message` | string | agent 接收的输入文本 |
| `stateless` | bool | 无需会话历史运行 — 为简单定时任务节省 token。通过 `cron.create` 创建的任务默认为 `true`；由 agent 的 `cron` 工具创建的任务保留历史（`false`） |
| `deliver` | bool | `true` = 将结果投递到 channel；`false` = agent 静默处理。当 agent 的 `cron` 工具从真实 channel（Telegram 等）创建任务时，该值始终设为 `true`，即使传入了 `false`。若输出包含 `NO_REPLY` 标记，投递仍会被抑制 — 见 [NO_REPLY 抑制](#no_reply-抑制) |
| `channel` | string | 目标 channel：`telegram`、`discord` 等。这是 agent 的 `cron` 工具中的字段名，`deliver` 为 `true` 时该工具会从上下文自动填充。在 `cron.create` 和 `cron.update` 中请使用 `deliverChannel` |
| `to` | string | 聊天 ID 或收件人标识符。这是 agent 的 `cron` 工具中的字段名，`deliver` 为 `true` 时该工具会从上下文自动填充。在 `cron.create` 和 `cron.update` 中请使用 `deliverTo` |
| `deleteAfterRun` | bool | `at` 任务自动设为 `true`；可手动设置在任意任务上 |
| `wakeHeartbeat` | bool | 为 `true` 时，cron 任务完成后立即触发一次 [Heartbeat](heartbeat.md) 运行。适合需要通过 heartbeat 系统报告状态的任务 |

## 调度表达式

### `at` — 在特定时间运行一次

```json
{
  "kind": "at",
  "atMs": 1741392000000
}
```

任务触发后删除。如果 `atMs` 已是过去时间，`cron.create` 仍会创建任务，但它永远不会运行；agent 的 `cron` 工具则会拒绝并返回错误。

### `every` — 重复间隔

```json
{ "kind": "every", "everyMs": 3600000 }
```

常用间隔：

| 表达式 | 间隔 |
|---|---|
| `60000` | 每分钟 |
| `300000` | 每 5 分钟 |
| `3600000` | 每小时 |
| `86400000` | 每 24 小时 |

### `cron` — 5 字段 cron 表达式

```json
{ "kind": "cron", "expr": "30 8 * * *", "tz": "UTC" }
```

5 字段格式：`分钟 小时 日 月 星期`

| 表达式 | 含义 |
|---|---|
| `0 9 * * 1-5` | 工作日 09:00 |
| `30 8 * * *` | 每天 08:30 |
| `0 */4 * * *` | 每 4 小时 |
| `0 0 1 * *` | 每月 1 日午夜 |
| `*/15 * * * *` | 每 15 分钟 |

表达式使用 [gronx](https://github.com/adhocore/gronx) 解析。创建任务时**不会**验证表达式：无效表达式会被保存为已启用但没有下次运行时间的任务，因此永远不会触发。请检查创建的任务是否有 `nextRunAtMs`。`cron.update` 会验证调度，并拒绝无效表达式、返回错误。

## 管理任务

GoClaw 通过 WebSocket RPC 方法暴露 cron 管理功能：

| 方法 | 描述 |
|---|---|
| `cron.list` | 列出任务（`includeDisabled: true` 包含已禁用任务） |
| `cron.create` | 创建新任务 |
| `cron.update` | 更新任务（`jobId` + `patch` 对象） |
| `cron.delete` | 删除任务（`jobId`） |
| `cron.toggle` | 启用或禁用任务（`jobId` + `enabled: bool`） |
| `cron.run` | 立即运行任务（`jobId`），无论是否到期 |
| `cron.runs` | 查看运行历史（`jobId`、`limit`、`offset`） |
| `cron.status` | 调度器状态（活跃任务数、运行标志） |

**示例：**

```json
// 暂停任务
{ "method": "cron.toggle", "params": { "jobId": "<id>", "enabled": false } }

// 更新计划
{ "method": "cron.update", "params": { "jobId": "<id>", "patch": { "schedule": { "kind": "cron", "expr": "0 10 * * *" } } } }

// 手动触发（无视计划立即运行）
{ "method": "cron.run", "params": { "jobId": "<id>" } }

// 查看运行历史（默认最近 20 条）
{ "method": "cron.runs", "params": { "jobId": "<id>", "limit": 20, "offset": 0 } }
```

## 任务生命周期

- **Active** — `enabled: true`，`nextRunAtMs` 已设置；到期时触发。
- **Paused** — `enabled: false`，`nextRunAtMs` 已清除；调度器跳过。
- **Running** — 正在执行 agent 轮次；执行完成前 `nextRunAtMs` 被清除，防止重复运行。
- **Completed（一次性）** — `at` 任务触发后从存储中删除。

调度器每 1 秒检查一次任务。到期任务在并行 goroutine 中分发。运行日志持久化到 `cron_run_logs` PostgreSQL 表，可通过 `cron.runs` 方法访问。

失败的任务记录 `lastStatus: "error"` 和 `lastError` 消息。任务保持启用状态，并在下次计划时间重试（除非是一次性 `at` 任务）。

## NO_REPLY 抑制

即使任务配置为投递（`deliver: true` 且带有目标 channel 和聊天 ID），如果 agent 的输出包含 `NO_REPLY` 标记，GoClaw 也**不会**将结果发送到 channel。

- 匹配为**全词**且**不区分大小写**（`NO_REPLY`、`no_reply` 等），因此该标记必须独立出现 — 嵌入在更长单词内时不会匹配。
- 被抑制时，运行仍会完成并记录日志；仅跳过 channel 投递（一条 info 级别日志记录投递已被抑制）。

这让定时 agent 可在运行时自行判断没有值得发送的内容 — 例如，仅在出现问题时才回复的健康检查：

```json
{
  "name": "api-health-check",
  "schedule": { "kind": "every", "everyMs": 300000 },
  "message": "Check https://api.example.com/health. If it returns 200, reply with exactly NO_REPLY. Otherwise describe what is wrong.",
  "deliver": true,
  "deliverChannel": "telegram",
  "deliverTo": "123456789"
}
```

`NO_REPLY` 标记遵循 GoClaw 通用的约定 — 见 [GoClaw 工作原理](../core-concepts/how-goclaw-works.md) 和 [Sessions & History](../core-concepts/sessions-and-history.md)。

## 重试 — 指数退避

cron 任务执行失败时，GoClaw 在记录错误之前自动以指数退避方式重试。

| 参数 | 默认值 |
|-----------|---------|
| 最大重试次数 | 3 |
| 基础延迟 | 2 秒 |
| 最大延迟 | 30 秒 |
| 抖动 | ±25% |
| 每次尝试的时间限制 | 10 分钟（配置文件中的 `cron.job_timeout`，如 `"30m"`） |

超过时间限制的尝试会被终止并计为失败，因此总是运行过久的任务最多会被启动 4 次。对于耗时较长的任务，请调高 `cron.job_timeout`。

**公式：** `delay = min(base × 2^attempt, max) ± 25% jitter`

示例序列：失败 → 2s → 重试 → 失败 → 4s → 重试 → 失败 → 8s → 重试 → 失败 → 记录错误。

## 调度器通道与队列行为

GoClaw 将所有请求 — cron 任务、用户对话、委托 — 路由到具有可配置并发度的命名调度器通道。

### 通道默认值

| 通道 | 并发度 | 用途 |
|------|:-----------:|---------|
| `main` | 30 | 主要用户聊天会话 |
| `subagent` | 50 | 主 agent 派生的子 agent |
| `team` | 100 | Agent 团队/委托执行 |
| `cron` | 30 | 定时 cron 任务 |

所有值可通过环境变量配置（`GOCLAW_LANE_MAIN`、`GOCLAW_LANE_SUBAGENT`、`GOCLAW_LANE_TEAM`、`GOCLAW_LANE_CRON`）。

### 会话队列默认值

每个会话维护自己的消息队列。队列满时，最旧的消息被丢弃以腾出空间。

| 参数 | 默认值 | 描述 |
|-----------|---------|-------------|
| `mode` | `queue` | 队列模式（见下文） |
| `cap` | 10 | 队列中的最大消息数 |
| `drop` | `old` | 溢出时丢弃最旧消息 |
| `debounce_ms` | 800 | 在此窗口内合并快速连续消息 |

### 队列模式

| 模式 | 行为 |
|------|----------|
| `queue` | FIFO — 消息等待运行槽位 |
| `followup` | 同 `queue` — 消息作为后续加入队列 |
| `interrupt` | 取消当前运行，清空队列，立即开始新消息 |

### 自适应节流

当会话对话历史超过**上下文窗口的 60%** 时，调度器自动将该会话的并发度降至 1，防止高吞吐量期间上下文窗口溢出。

### /stop 和 /stopall

`/stop` 和 `/stopall` 命令在 800ms 去抖动器**之前**拦截，因此不会与传入的用户消息合并。

| 命令 | 行为 |
|---------|----------|
| `/stop` | 取消最旧的活跃任务；其他任务继续 |
| `/stopall` | 取消所有活跃任务并清空队列 |

## 示例

以下示例均为 `cron.create` 的参数。

### 每日 Telegram 新闻简报

```json
{
  "name": "morning-briefing",
  "schedule": { "kind": "cron", "expr": "0 7 * * *", "tz": "Asia/Ho_Chi_Minh" },
  "message": "Give me a brief summary of today's tech news headlines.",
  "deliver": true,
  "deliverChannel": "telegram",
  "deliverTo": "123456789"
}
```

### 定期健康检查（静默 — 由 agent 决定是否告警）

```json
{
  "name": "api-health-check",
  "schedule": { "kind": "every", "everyMs": 300000 },
  "message": "Check https://api.example.com/health and alert me on Telegram if it returns a non-200 status.",
  "deliver": false
}
```

如果 agent 通过其 `cron` 工具从聊天 channel 创建任务，`deliver: false` 并不能让任务保持静默。请让任务在没有内容可报告时回复 `NO_REPLY`（见 [NO_REPLY 抑制](#no_reply-抑制)），或在创建后更新任务。

### 一次性提醒

```json
{
  "name": "meeting-reminder",
  "schedule": { "kind": "at", "atMs": 1741564200000 },
  "message": "Remind me that the quarterly review meeting starts in 15 minutes.",
  "deliver": true,
  "deliverChannel": "telegram",
  "deliverTo": "123456789"
}
```

## 常见问题

| 问题 | 原因 | 解决方法 |
|---|---|---|
| 任务从未运行 | `enabled: false`、`atMs` 已是过去时间，或创建时 cron 表达式无效 | 检查任务是否已启用且有 `nextRunAtMs`；重新启用或更新计划 |
| 更新时 `invalid cron expression` | 表达式格式错误（如 6 字段 Quartz 语法） | 使用标准 5 字段 cron |
| `invalid timezone` | IANA 时区字符串未知 | 使用 IANA tz 数据库中的有效时区，如 `America/New_York` |
| 任务运行但 agent 无消息 | `message` 字段为空 | 设置非空 `message` |
| `name` 验证错误 | 名称不是有效 slug | 仅使用小写字母、数字和连字符（如 `daily-report`） |
| 任务运行但没有投递任何内容 | 调用 `cron.create` 时使用了 `channel`/`to`，因此投递目标为空 | 使用 `deliverChannel` 和 `deliverTo` |
| 任务名称重复 | 该 agent 和 tenant 已存在相同 `name` | 任务名称按 `(agent_id, tenant_id, name)` 唯一约束（migration 047）。请使用不同名称或更新已有任务 |
| 重复执行 | 重启间的时钟偏移（极端情况） | 调度器在分发前在 DB 中清除 `next_run_at`；重启时自动重新计算旧任务 |
| 运行日志为空 | 任务尚未触发 | 通过 `cron.run` 方法手动触发 |

## 进化 Cron（v3 后台工作者）

GoClaw 为 v3 agent 进化引擎运行内部后台 cron。这不是用户管理的任务——它在网关启动时自动开始。

| 执行频率 | 操作 |
|---------|--------|
| 启动后 1 分钟（预热） | 为所有启用进化的 agent 进行初始建议分析 |
| 每天 03:00、09:00、15:00 和 21:00（服务器时间） | 为所有已开启两个进化标志的活跃 agent 重新运行建议分析（`SuggestionEngine.Analyze`） |
| 每周日 03:00（服务器时间） | 评估已应用的建议；若质量指标下降则回滚（`EvaluateApplied`） |

**工作原理：**

1. 启动时，`runEvolutionCron` 在 `cmd/gateway_evolution_cron.go` 中作为后台 goroutine 启动
2. 列出所有活跃 agent 并检查每个 agent 上的 `self_evolution_metrics` 和 `self_evolution_suggestions` 标志
3. 对符合条件的 agent，`SuggestionEngine.Analyze` 根据对话指标生成改进建议
4. 每周，`EvaluateApplied` 对照护栏阈值检查已应用的建议，并自动回滚退化的建议

**为 agent 启用进化**，请在 agent 的 `other_config` 中将 `self_evolution_metrics` 和 `self_evolution_suggestions` 都设为 `true`，可通过 dashboard 或 `PATCH /v1/agents/{id}/v3-flags` 操作。仅开启 `self_evolution_metrics` 时，会收集指标但不会创建建议。无需修改 config.json。

> 进化 cron 每个周期运行超时为 5 分钟。单个 agent 的错误以 debug 级别记录，不会中止其他 agent 的周期。

## 下一步

- [Heartbeat](heartbeat.md) — 带智能抑制的主动定期检查
- [自定义工具](/custom-tools) — 扩展 agent 在计划轮次中能力的几种方式
- [Skills](/skills) — 注入领域知识使计划任务的 agent 更高效
- [Sandbox](/sandbox) — 在计划 agent 运行期间隔离代码执行

<!-- goclaw-source: fabe86b3 | 更新: 2026-06-30 -->
