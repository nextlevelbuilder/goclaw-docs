> 翻译自 [English version](../../core-concepts/memory-system.md)

# 记忆系统

> Agent 如何通过三层架构与自动整合跨对话记住事实。

## 概述

GoClaw v3 为 agent 提供跨 session 持久化的长期记忆。记忆组织为三个层级 — working memory、episodic memory 和 semantic memory — 每层在记忆生命周期中承担不同职责。后台整合 pipeline 自动跨层晋升记忆，无需 agent 干预。

## 三层记忆架构

```mermaid
graph TD
    L0["L0 — Working Memory<br/>(MEMORY.md, memory/*.md)<br/>FTS + 向量，per-agent/user"]
    L1["L1 — Episodic Memory<br/>(episodic_summaries 表)<br/>Session 摘要，90 天 TTL"]
    L2["L2 — Semantic Memory<br/>(知识图谱)<br/>实体 + 关系，时态有效期"]

    L0 -->|"dreaming_worker 在<br/>≥5 个未晋升 episode 后晋升"| L0
    L1 -->|"episodic_worker 在<br/>session.completed 时创建"| L1
    L1 -->|"semantic_worker 在<br/>episodic.created 时提取 KG 事实"| L2
    L1 -->|"dreaming_worker 合成<br/>到长期 MEMORY.md"| L0
```

| 层级 | 存储 | 内容 | 生命周期 | 搜索 |
|------|------|------|---------|------|
| **L0 Working** | `memory_documents` + `memory_chunks`（文本和 embedding） | Agent 整理的事实、auto-flush 笔记、dreaming 输出 | 永久（直到删除） | FTS + 向量混合 |
| **L1 Episodic** | `episodic_summaries` | Session 摘要、关键主题、L0 摘要（外加经审核的[被动 channel 事实](#passive-channel-memory-extraction)） | 90 天 | FTS + HNSW 向量 |
| **L2 Semantic** | 知识图谱表 | 实体、关系、时态有效期窗口 | 永久 | 图遍历 |

### 层级边界与晋升规则

- **Session → L1**：每次 agent 运行后，`episodic_worker` 将 session 总结为 `episodic_summaries` 中的一行，除非该 session 已有摘要（参见 [`episodic_worker`](#episodic_worker)）。如有压缩摘要则使用；否则读取 session 消息并调用 LLM（30 秒超时，最多 1,024 token）。
- **L1 → L2**：每次创建 episodic 摘要后，`semantic_worker` 从摘要文本中提取 KG 实体和关系，并以时态有效期（`valid_from` = now）写入知识图谱。
- **L1 → L0**：当某 agent/user 对积累 ≥5 个未晋升的 episodic 条目时，`dreaming_worker` 将其合成为长期 Markdown 文档写入 `_system/dreaming/YYYYMMDD-consolidated.md`，并将这些 episode 标记为已晋升。

## 工作原理

```mermaid
graph LR
    W[Agent 写入<br/>MEMORY.md 或 memory/*] --> CH[分块<br/>按段落分割]
    CH --> EM[Embedding<br/>生成向量]
    EM --> DB[(PostgreSQL<br/>memory_documents +<br/>memory_chunks)]
    Q[Agent 查询记忆] --> HS[混合搜索<br/>FTS + 向量]
    HS --> DB
    DB --> R[排名结果]
```

### 写入记忆（L0）

当 agent 写入 `MEMORY.md` 或 `memory/*` 中的文件时，GoClaw：

1. **拦截**文件写入（路由到数据库，而非文件系统）
2. **分块**：按段落边界分割文本（每块最多 1,000 字符）
3. **Embedding**：使用配置的 embedding provider 为每块生成向量
4. **存储**：同时保存文本（含 tsvector 用于 FTS）和 embedding 向量

> 只有 `.md` 文件会被分块和 embedding。非 Markdown 文件（如 `.json`、`.txt`）存储在数据库中，但**不会被索引，也无法通过 `memory_search` 搜索**。

### 搜索记忆

当 agent 调用 `memory_search` 时，GoClaw 运行结合 FTS 和向量相似度的混合搜索：

| 方法 | 权重 | 工作原理 |
|------|:----:|----------|
| 全文搜索（FTS） | 0.3 | PostgreSQL `tsvector` + `plainto_tsquery('simple')` — 适合精确词汇 |
| 向量相似度 | 0.7 | `pgvector` 余弦距离 — 适合语义含义 |

**加权合并算法**：FTS 分数归一化到 0..1 范围（向量分数已在 0..1），然后合并为 `(FTS × 0.3) + (向量 × 0.7)`。当只有一个渠道返回结果时，直接使用其分数（有效权重归一化为 1.0）。

结果然后按以下方式排名：

1. 每用户加成：当前用户范围内的结果获得 1.2× 乘数
2. 去重：如果用户范围和全局结果都匹配，用户副本优先
3. 按加权分数最终排序

**Embedding 缓存**：`embedding_cache` 表接入 `IndexDocument` 热路径。对未更改内容的重复重新索引会复用缓存的 embedding，而不调用 embedding provider，降低延迟和 API 成本。

**范围**：每次搜索同时覆盖当前用户的文档和 agent 的全局文档，然后按上述方式合并和排名。适用于 `MEMORY.md` 和 `memory/*.md` 文件。`memory_get` 则不同：它先读取用户的副本，仅当用户没有副本时才使用全局副本。

### 知识图谱搜索

`knowledge_graph_search` 补充 `memory_search` 用于关系和实体查询。`memory_search` 检索事实文本块，而 `knowledge_graph_search` 遍历实体关系——适合"Alice 在做哪些项目？"或"此 agent 使用哪些工具？"等问题。

## 整合 Worker

整合 pipeline 完全在后台运行，通过内部 event bus 以事件驱动方式工作。Worker 在启动时通过 `consolidation.Register()` 注册一次，并订阅领域事件。

```mermaid
sequenceDiagram
    participant S as Session
    participant EW as episodic_worker
    participant SW as semantic_worker
    participant DW as dedup_worker
    participant DR as dreaming_worker
    participant L0A as l0_abstract

    S->>EW: session.completed 事件
    EW->>EW: LLM 总结（或使用压缩摘要）
    EW->>EW: l0_abstract（提取式，不调用 LLM）
    EW-->>SW: episodic.created 事件
    EW-->>DR: episodic.created 事件
    SW->>SW: 提取 KG 实体 + 关系
    SW-->>DW: entity.upserted 事件
    DW->>DW: 合并/标记重复实体
    DR->>DR: 计数未晋升条目（防抖 10 分钟，阈值 5）
    DR->>DR: LLM 合成 → _system/dreaming/YYYYMMDD.md
    DR->>DR: 将 episode 标记为已晋升
```

### `episodic_worker`

**触发**：`session.completed` 事件，在每次 agent 运行后发布
**操作**：为该 session 创建一行 `episodic_summaries`。

- 检查 `source_id`（`sessionKey:compactionCount`）防止重复摘要。该计数是单次运行中循环中压缩的次数，而非整个 session 的次数。因此，没有发生循环中压缩的运行共用一个 `source_id`，其中只有第一次运行会创建摘要。
- 如有压缩摘要则使用；否则读取 session 消息并调用 LLM（30 秒超时）。
- 生成 **L0 摘要** — 提取式单句摘要（~200 个 rune），用于快速上下文注入，不调用 LLM。
- 将大写专有名词短语提取为 `key_topics`，用于 FTS 增强。
- 将 `expires_at` 设为创建后 90 天。
- 发布 `episodic.created` 供下游 worker 使用。

### `semantic_worker`

**触发**：`episodic.created` 事件
**操作**：从 episodic 摘要文本中提取知识图谱实体和关系。

- 调用 `EntityExtractor`（KG 提取，非原始 LLM 调用）。
- 为提取的实体标记 `valid_from = now()`，并按 `agent_id` + `user_id` 限定范围。
- 通过 `IngestExtraction` 写入 KG store。
- 发布 `entity.upserted` 供 dedup worker 使用。
- 失败为非致命 — 提取错误记录为警告，不阻塞 pipeline。

### `dedup_worker`

**触发**：`entity.upserted` 事件
**操作**：每次提取批次后检测并合并重复 KG 实体。

- 以新 upsert 的实体 ID 调用 `kgStore.DedupAfterExtraction`。
- 合并语义等价实体，标记模糊实体。
- 终端 worker — 无下游事件。
- 失败为非致命。

### `dreaming_worker`

**触发**：`episodic.created` 事件
**操作**：将未晋升的 episodic 摘要整合为长期 L0 记忆。

- **防抖**：同一 agent/user 对在 10 分钟内已运行则跳过（`memory_config.dreaming.debounce_ms`）。
- **阈值**：运行前需要 ≥5 个未晋升的 episodic 条目（`memory_config.dreaming.threshold`）。
- 获取最多 10 个未晋升条目，调用 LLM 合成长期事实（最多 4,096 token）。
- 合成提示提取：用户偏好、项目事实、重复模式、关键决策。
- 将输出写入 L0 记忆中的 `_system/dreaming/YYYYMMDD-consolidated.md` 并建立搜索索引。
- 将所有已处理条目标记为 `promoted_at = now()`。

### `l0_abstract`

非独立 worker — 由 `episodic_worker` 调用的工具函数，从完整摘要生成简短 L0 摘要。使用提取式句子分割方法（不调用 LLM，无额外延迟）。摘要存储在 `episodic_summaries` 的 `l0_abstract` 列中，供 auto-injector 使用。

**定期清理**：一个 goroutine 每 6 小时运行一次，删除超过 `expires_at` 的 episodic 摘要。

## 被动 Channel 记忆提取

大多数记忆来自 session 的完成。**被动 channel 记忆提取**增加了第二个可选来源：它定期从 channel（Telegram、Discord 等）的缓冲消息中挖掘持久事实——无需任何人运行 session——并将经审核的事实送入同一套 L1 → L2 pipeline。

它**默认关闭**且**隐私优先**：在 v1 中它仅查看**群组**对话，候选项会**排队等待审核**而非自动写入，且**绝不存储原始消息正文**——只存储脱敏后的摘要、主题/实体、置信度和计数。

### 工作原理

后台 worker 定期读取现有的租户范围 `channel_pending_messages` 群组缓冲区，对敏感内容脱敏，并向**后台 LLM provider** 请求持久事实候选项。候选项进入审核队列（`channel_memory_extraction_runs` / `_items`）。提取可通过以下方式运行：

- **手动触发** — 即使 `enabled` 为 `false` 也会运行；
- **消息上限** — 群组缓冲区达到 `message_cap`；
- **时间间隔** — 已过配置的 `interval_minutes`。

当某项被**批准**时，GoClaw 写入一行 `episodic_summaries`，其 `source_type='channel'` 并带确定性的 `source_id`。从此之后，现有的[整合 worker](#consolidation-workers)（`semantic_worker`、`dreaming_worker` 等）会像处理其他任何 episodic 条目一样将其晋升到知识图谱和长期记忆。**拒绝/删除**可阻止后续写入；删除还会移除关联的 episodic 行（在 v1 中，已晋升的 KG 节点不会同步删除）。

### 配置

在每个 channel 实例的 `config.passive_memory` 下启用（参见 [Channel 实例](/channel-instances#passive-channel-memory-passive_memory)）：

| 字段 | 默认值 | 钳制 / 说明 |
|---|---|---|
| `enabled` | `false` | 默认禁用。 |
| `review_mode` | `true` | 候选项排队等待审核，不自动写入。 |
| `interval_minutes` | `360` | 钳制到 15–10080。 |
| `message_cap` | `100` | 钳制到 10–1000。 |
| `retention_hours` | `168` | 钳制到 1–720。 |
| `allowed_types` | people、projects、decisions、todos、preferences、events | 无效条目丢弃；空列表 → 完整默认集。 |
| `exclude_users` | — | ≤50 条，每条 ≤255 字符。 |
| `exclude_patterns` | — | ≤20 个有效正则，每个 ≤255 字符。 |
| `min_messages` | `5` | 钳制到 2–100。 |
| `group_only` | `true` | **v1 中强制为 `true`**（始终强制转换）。 |

> 提取表存储元数据、摘要、主题/实体、置信度、状态和脱敏计数——**而非**原始消息正文。

## Auto-Injector

**Auto-injector** 在每个 turn 开始时、LLM 调用之前，自动将相关记忆注入 agent 的 system prompt。

- **接口**：`AutoInjector.Inject(ctx, InjectParams)` — 在上下文构建阶段每个 turn 调用一次。
- **工作原理**：对照记忆索引检查用户消息。返回 system prompt 的格式化部分（若无相关内容则返回空字符串）。最多注入 5 条 L0 摘要；没有 token 限制。
- **固定值**（对每个 agent 都相同，没有可更改或关闭它们的设置）：

| 行为 | 值 |
|------|----|
| 自动注入和整合 | 始终开启 |
| 记忆被注入的最低相关度分数（0–1） | `0.3` |
| 每个 turn 注入的最大记忆数 | `5` |
| Episodic 摘要的生命周期 | 90 天 |

Pipeline 中唯一可按 agent 调整的部分是 dreaming worker，位于 `memory_config.dreaming` 下：

```json
{
  "memory_config": {
    "dreaming": {
      "enabled": true,
      "threshold": 5,
      "debounce_ms": 600000
    }
  }
}
```

Injector 返回包含可观测字段的 `InjectResult`：`MatchCount`、`Injected` 和 `TopScore`。

## Trivial Filter

**Trivial filter** 阻止低价值消息触发记忆注入，减少不必要的数据库查询。

`isTrivialMessage(msg)` 在消息去除停用词后包含少于 3 个有意义词时返回 `true`（问候语如"hi"、"ok"、"thanks"，确认语，单词回复）。Trivial 消息完全跳过 auto-injector。

## 记忆 vs Session

| 方面 | 记忆 | Session |
|------|------|---------|
| 生命周期 | 永久（直到删除） | 每次对话 |
| 内容 | 事实、偏好、知识 | 消息历史 |
| 搜索 | 混合（FTS + 向量） | 顺序访问 |
| 范围 | 每用户每 agent | 每 session 键 |

记忆用于值得永久记住的事情。Session 用于对话流。

## 自动记忆刷新

在[自动压缩](./sessions-and-history.md)期间，GoClaw 在摘要历史之前从对话中提取重要事实并保存到记忆。

- **触发条件**：运行结束后，估计历史 token 超过上下文窗口的 85%；或在运行期间，历史不再适合其预算（参见[循环中压缩](./sessions-and-history.md#循环中压缩)）。消息数量不影响触发
- **过程**：同步刷新，最多 5 次迭代，90 秒超时
- **保存内容**：关键事实、用户偏好、决策、行动项
- **顺序**：记忆刷新在历史压缩**之前**运行——事实先持久化，然后历史被摘要和截断

记忆刷新只作为自动压缩的一部分触发——不独立运行。刷新在压缩锁内同步运行，并将提取的事实追加到 `memory/YYYY-MM-DD.md`。这意味着 agent 逐渐积累对每个用户的了解，无需明确的"记住这个"命令。

### 提取式记忆回退

如果基于 LLM 的刷新失败（超时、provider 错误、错误输出），GoClaw 回退到**提取式记忆**：对对话进行基于关键词的扫描，无需 LLM 调用即可提取关键事实。这确保即使 LLM 不可用时也能保存记忆，代价是提取质量较低。

## 记忆文件变体

GoClaw 识别四种记忆文件类型：

| 文件 | 角色 | 说明 |
|------|------|------|
| `MEMORY.md` | 精选记忆（Markdown） | 主文件；不包含在系统提示词中——agent 通过 `memory_search` 或 `memory_get` 读取 |
| `memory.md` | `MEMORY.md` 的回退 | 当 `MEMORY.md` 不存在时检查 |
| `MEMORY.json` | 机器可读索引 | 已弃用——不再推荐 |
| 内联（`memory/*.md`） | 来自自动刷新的日期戳文件 | 已索引且可搜索；如 `memory/2026-03-23.md` |

所有 `.md` 变体均被分块、embedding 并可通过 `memory_search` 搜索。`MEMORY.json` 存储但不被索引。

## 需求

记忆需要：

- **PostgreSQL 15+** 含 `pgvector` 扩展
- 已配置的 **embedding provider**（OpenAI 或提供 embedding 的 OpenAI 兼容 provider）。原生 Anthropic、Vertex、ChatGPT OAuth、Claude CLI 和 ACP provider 不能用于 embedding
- Agent 上的 `memory_config.enabled` 未设为 `false`（记忆默认启用）

要关闭某个 agent 的记忆，请设置其 `memory_config`：

```json
{
  "memory_config": { "enabled": false }
}
```

这会从 agent 的系统提示词中移除记忆指令。若还要移除记忆工具，请将 `memory_search` 和 `memory_get` 添加到 agent 的 `tools_config` 中的 `deny` 列表。

## 团队记忆共享

当 agent 作为[团队](/teams-what-are-teams)工作时，团队成员在执行团队分派的任务期间可以**只读访问 leader 的记忆**：

- **`memory_search`**：始终同时搜索成员自身记忆和 leader 的记忆，并合并结果。
- **`memory_get`**：先读取成员自身记忆。未找到文件时，回退到 leader 的记忆。
- **写入被阻止**：在执行已分派任务期间，成员不能保存或修改记忆文件——只有 leader 可以写入。成员尝试写入会收到：*"memory is read-only for team members"*。

当成员在团队任务之外直接与用户聊天时，以上规则均不适用：它照常读写自己的记忆。

这允许团队内知识共享而无需复制。Leader 积累共享知识，所有成员自动受益。

## 常见问题

| 问题 | 解决方案 |
|------|----------|
| 记忆搜索无结果 | 检查 pgvector 扩展是否已安装；验证 embedding provider 已配置 |
| Agent 忘记事情 | 确认 `memory_config.enabled` 不是 `false`；检查自动压缩是否在运行 |
| 出现不相关的记忆 | 记忆随时间积累；考虑通过 API 清除旧记忆 |
| Episodic 摘要未创建 | 验证整合 worker 在启动时已注册；检查 event bus 是否在运行 |
| dreaming_worker 从不晋升 | 检查该 agent/user 对是否存在 ≥5 个未晋升的 episodic 摘要（通常每个 session 一个），且 `memory_config.dreaming.enabled` 不是 `false`；查看防抖日志 |
| 被动 channel 记忆未提取 | `passive_memory.enabled` 已关闭，对话不是群组（v1 仅限群组），或缓冲区少于 `min_messages`。除非禁用 `review_mode`，否则批准的条目也需经审核。 |

## 下一步

- [多租户](/multi-tenancy) — 每用户记忆隔离
- [Sessions 和历史](./sessions-and-history.md) — 对话历史的工作原理
- [上下文裁剪](/context-pruning) — 裁剪如何与整合 pipeline 配合
- [Agent 详解](/agents-explained) — Agent 类型和上下文文件

<!-- goclaw-source: fabe86b3 | 更新: 2026-06-28 -->
