> 翻译自 [English version](../../core-concepts/sessions-and-history.md)

# Sessions 和历史

> GoClaw 如何追踪对话并管理消息历史。

## 概述

Session 是用户与 agent 在特定 channel 上的对话线程。GoClaw 将消息历史存储在 PostgreSQL 中，自动压缩长对话，并管理并发以避免 agent 相互干扰。

## Session 键

每个 session 都有唯一的键，标识用户、agent、channel 和聊天类型：

```
agent:{agentId}:{channel}:{kind}:{chatId}
```

| 类型 | 键格式 | 示例 |
|------|--------|------|
| 私聊 | `agent:default:telegram:direct:386246614` | 私人聊天 |
| 群组 | `agent:default:telegram:group:-100123456` | 群组聊天 |
| 话题 | `agent:default:telegram:group:-100123456:topic:99` | 论坛话题 |
| Thread | `agent:default:telegram:direct:386246614:thread:5` | 回复线程 |
| 子 Agent | `agent:default:subagent:my-task` | 生成的子任务 |
| Cron | `agent:default:cron:reminder-job` | 定时任务 |

此键格式意味着同一用户在 Telegram 和 Discord 上与同一 agent 的对话有两个独立 session，各自的历史互不干扰。

> **Session 元数据：** 每个 session 除了键之外还追踪额外字段：`label`（显示名称）、`channel`、`model`、`provider`、`spawned_by`（子 agent 的父 session ID）、`spawn_depth`、`input_tokens`、`output_tokens`、`compaction_count`、`context_window`、`last_prompt_tokens` 和 `last_message_count`。这些字段可用于分析和调试。
>
> 当 session 含有 `last_prompt_tokens` 时，session 列表会显示该字段。目前运行不会记录此字段，因此对于大多数 session，UI 显示基于已存储消息大小的估算值（`octet_length(messages) / 4 + 12000`）。

## 消息存储

消息以 JSONB 形式存储在 PostgreSQL 中，带写后缓存：

1. **读取** — 首次访问时从数据库加载到内存缓存
2. **写入** — 消息在一轮对话中累积在内存中
3. **刷新** — 轮次结束时，所有消息原子性写入数据库
4. **列表** — Session 列表始终从数据库读取（不用缓存）

此方式在确保持久性的同时最小化数据库写入。

## 历史处理管道

在将历史发送给 LLM 之前，GoClaw 运行 3 阶段管道：

### 1. 限制轮次

只保留最近 N 轮用户对话（及其关联的 assistant/tool 消息）。较旧的轮次被丢弃以保持在上下文窗口内。

### 2. 裁剪上下文

工具结果可能很大。当历史超过其 token 预算的 70% 时，GoClaw 开始裁剪旧的工具结果。**历史预算**是上下文窗口减去系统提示词和工具 schema、最大输出 token 以及可选的 `reserveTokensFloor`。随后分两步裁剪：

| 条件（默认） | 操作 |
|------|------|
| 历史 token ≥ 历史预算的 0.3（超过 70% 标记后通常成立） | **软裁剪**：超过 6,000 字符的工具结果 → 保留前 3,000 + 后 3,000 字符。`read_image`、`read_document`、`read_audio` 和 `read_video` 的结果上限为 8,000 字符，保留 4,000 + 4,000 |
| 软裁剪后仍 ≥ 历史预算的 0.5，且可裁剪的工具结果总计至少 50,000 字符 | **硬清除**：将整个工具结果替换为 `[Old tool result content cleared]`。媒体结果永不清除 |

如果 `contextPruning.mode` 设为 `"cache-ttl"` 且 provider 支持提示缓存，裁剪还会等到距上次裁剪已过缓存 TTL（默认 `5m`）后才进行。如果历史在此之前超出整个预算，GoClaw 会跳过裁剪而直接压缩。将 mode 设为 `"off"` 可禁用裁剪。

受保护的消息（永不裁剪）：最近 3 条 assistant 消息。系统消息和第一条用户消息构成永不裁剪的稳定前缀。

### 3. 净化

修复被截断拆分的 tool_use/tool_result 对。LLM 期望匹配的对——孤立的工具调用会导致错误。

## V3 管道架构

每次 agent 运行都经过 **8 阶段管道**。它始终开启：`v3_pipeline_enabled` 标志仍被接受以保持向后兼容，但不起作用。Session 流程对应以下阶段：

| 阶段 | 内容 |
|------|------|
| **ContextStage**（一次） | 注入 context，解析 per-user workspace，确保 per-user 文件存在，限制并净化历史，构建 system prompt |
| **ThinkStage** | 过滤工具（PolicyEngine），调用 LLM |
| **PruneStage** | 统计历史 token；超过历史预算的 70% 时裁剪旧工具结果；若历史超出整个预算则刷新记忆并压缩 |
| **ToolStage** | 执行工具调用——仅当批次中的每个调用都是符合条件的只读工具时才并行（一次最多 4 个），否则逐个执行 |
| **ObserveStage** | 处理工具结果，捕获最终响应 |
| **CheckpointStage** | 每 5 次迭代保存待处理消息，用于崩溃恢复 |
| **FinalizeStage**（一次） | 净化输出，检测 `NO_REPLY`，原子刷新消息，更新 session 元数据，emit run event |

**v3 中的记忆整合**：PruneStage 在**迭代循环中同步**触发 memory flush（而非仅在 session 结束时）。这意味着长轮次在历史被裁剪前提取 episodic 事实，无需等待轮次后的压缩阶段。它发生在历史超出整个历史预算时，即循环中压缩之前。

迭代计数以及在达到最大迭代次数或取消时结束循环，由管道 runner 负责，而非某个阶段。

## 自动压缩

长对话触发自动压缩：

**触发条件：** 运行结束后，估计历史 token 超过 agent 上下文窗口的 85%（`maxHistoryShare`，默认 `0.85`）。消息数量不影响触发。

**处理过程：**

```mermaid
graph LR
    T[触发<br/>历史超过 85% ctx] --> MF[记忆刷新<br/>提取事实 → 记忆]
    MF --> SUM[摘要<br/>压缩历史]
    SUM --> INJ[注入<br/>摘要替换旧消息]
```

1. **记忆刷新**（同步，90s 超时）— 重要事实被提取并保存到记忆系统
2. **摘要**（后台，120s 超时）— 旧消息被压缩成摘要
3. **注入** — 摘要替换旧消息；最后 4 条消息（`keepLastMessages`）原样保留，必要时会多保留几条，以使工具调用与其结果保持在一起

每 session 锁防止并发压缩。如果第二次压缩在一次运行时触发，则跳过。

### 循环中压缩

如果历史在循环过程中超出整个[历史预算](#2-裁剪上下文)，即使已裁剪旧工具结果，GoClaw 也可能在**长时间 agent 轮次期间**压缩历史。它会摘要较旧的消息，并保留最后 30%（至少 `keepLastMessages` 条）。这对 agent 透明——它以注入的压缩历史继续运行。

### 压缩溢出恢复

若上下文预算在一次压缩后**仍然超出**（例如 system prompt 和 tool schema 单独就几乎填满了上下文窗口），GoClaw 会在返回错误之前执行一次辅助恢复扫描。此溢出恢复路径（PR #958）最多重试一次，仅当第二次扫描仍失败时才向调用方返回 `context overflow after compaction` 错误。实践中，这可防止拥有大型 tool schema 或 system prompt 的 agent 出现硬性上下文溢出失败。

## 并发

| 聊天类型 | 最大并发数 | 说明 |
|----------|:----------:|------|
| 私聊 | 1 | 单线程——消息排队 |
| 群组 | 3 | 多个用户可以同时获得回复 |

当 session 使用了其上下文窗口的 60% 或以上时，群组 session 会降为一次只运行 1 个。

> **注意：** 这些限制适用于来自 channel 的消息，并在 gateway 中固定。其他类型的 session 一次只运行一条消息。

### 队列模式

| 模式 | 行为 |
|------|------|
| `queue` | FIFO——按顺序处理消息 |
| `followup` | 与 `queue` 相同：新消息作为单独条目加入，并在当前消息之后运行 |
| `interrupt` | 取消当前任务，处理新消息 |

队列容量默认为 10。满时丢弃最旧的消息（丢弃策略：`old`）。默认防抖窗口为 800ms——此窗口内的快速消息在处理前合并。

### 用户控制

- `/stop` — 取消最旧的运行任务
- `/stopall` — 取消所有任务并清空队列

## 常见问题

| 问题 | 解决方案 |
|------|----------|
| Agent "忘记"了早期消息 | 历史已被压缩；检查记忆中提取的事实 |
| 群组中响应缓慢 | 长 session 一次只处理一条消息；使用 `/reset` 开始新的 session |
| 重复响应 | 检查队列模式；`queue` 模式防止重复 |

## 下一步

- [记忆系统](./memory-system.md) — 长期记忆的工作原理
- [工具概览](/tools-overview) — Agent 可用的工具
- [多租户](/multi-tenancy) — 每用户 session 隔离

<!-- goclaw-source: 29457bb3 | 更新: 2026-04-25 -->
