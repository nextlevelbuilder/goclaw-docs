> 翻译自 [English version](/database-schema)

# 数据库 Schema

> 所有迁移版本中的 PostgreSQL 表、列、类型和约束。

## 概览

GoClaw 需要 **PostgreSQL 15+** 以及两个扩展：

```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";  -- UUID v7 生成
CREATE EXTENSION IF NOT EXISTS "vector";    -- pgvector 用于 embedding
```

自定义 `uuid_generate_v7()` 函数提供时序有序的 UUID，大多数主键默认使用此函数。部分表改为默认使用 `gen_random_uuid()`（例如 `episodic_summaries`、`vault_*`、`hooks`、`webhooks`、`usage_cap_*`、`usage_pricing_*`、`browser_cookies`），还有少数表没有默认值，因为 ID 由 gateway 设置（例如 `api_keys`、`tenants`、`workstations`、`usage_events`）。

Schema 版本由 `golang-migrate` 跟踪。运行 `goclaw migrate up` 或 `goclaw upgrade` 以应用所有迁移。当前 schema 版本：**80**。

### v3 Store 统一

v3 中，GoClaw 引入了共享的 `internal/store/base/` 包，包含 `Dialect` 接口和公共辅助函数。`pg/`（PostgreSQL）和 `sqlitestore/`（SQLite 桌面版）均通过类型别名实现此接口，消除代码重复。这是内部重构——无需任何 schema 变更或用户操作。

SQLite（桌面版）不支持 `pgvector`。以下功能**仅在 PostgreSQL 上可用**：
- `episodic_summaries` 向量搜索（`embedding` 上的 HNSW 索引）
- `vault_documents` 语义自动链接（向量相似度）
- `kg_entities` 语义搜索（`embedding` 上的 HNSW 索引）

在 SQLite 上，这些表存在，但没有向量列和 `tsvector` 列，关键词搜索使用 `LIKE` 匹配而非全文搜索。`usage_pricing_*`、`usage_cap_*` 和 `vault_versions` 表在 SQLite 上不存在，因此用量上限和 agent 月度预算不会在 SQLite 上执行。

---

## ER 图

```mermaid
erDiagram
    agents ||--o{ agent_shares : "shared with"
    agents ||--o{ agent_context_files : "has"
    agents ||--o{ user_context_files : "has"
    agents ||--o{ user_agent_profiles : "tracks"
    agents ||--o{ sessions : "owns"
    agents ||--o{ memory_documents : "stores"
    agents ||--o{ memory_chunks : "stores"
    agents ||--o{ skills : "owns"
    agents ||--o{ cron_jobs : "schedules"
    agents ||--o{ channel_instances : "bound to"
    agents ||--o{ agent_links : "links"
    agents ||--o{ agent_teams : "leads"
    agents ||--o{ agent_team_members : "member of"
    agents ||--o{ kg_entities : "has"
    agents ||--o{ kg_relations : "has"
    agents ||--o{ usage_snapshots : "measured in"
    agent_teams ||--o{ team_tasks : "has"
    memory_documents ||--o{ memory_chunks : "split into"
    cron_jobs ||--o{ cron_run_logs : "logs"
    traces ||--o{ spans : "contains"
    mcp_servers ||--o{ mcp_agent_grants : "granted to"
    mcp_servers ||--o{ mcp_user_grants : "granted to"
    skills ||--o{ skill_agent_grants : "granted to"
    skills ||--o{ skill_user_grants : "granted to"
    kg_entities ||--o{ kg_relations : "source of"
    team_tasks ||--o{ team_task_comments : "has"
    team_tasks ||--o{ team_task_events : "logs"
    team_tasks ||--o{ team_task_attachments : "has"
    agents ||--o| agent_heartbeats : "has"
    agent_heartbeats ||--o{ heartbeat_run_logs : "logs"
    agents ||--o{ agent_config_permissions : "has"
    tenants ||--o{ system_configs : "has"
```

---

## 表

> **租户范围：** 迁移 027 为在其之前创建的表（如 `llm_providers`、`agents`、`sessions`、`skills`、`traces` 和 `usage_snapshots`）添加了 `tenant_id UUID NOT NULL` 列（FK → `tenants`）。这些较早的表的列清单中未列出该列。`api_keys.tenant_id` 可空，而 `builtin_tools`、`cron_run_logs`、`agent_heartbeats` 和 `heartbeat_run_logs` 没有此列。

### `llm_providers`

已注册的 LLM provider。API key 使用 AES-256-GCM 加密。

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK | UUID v7 |
| `name` | VARCHAR(50) | NOT NULL，按租户唯一 | 标识符（如 `openrouter`）|
| `display_name` | VARCHAR(255) | | 人类可读名称 |
| `provider_type` | VARCHAR(30) | NOT NULL DEFAULT `openai_compat` | `openai_compat`、`anthropic_native`、`gemini_native`、`chatgpt_oauth`、`claude_cli` 等 |
| `api_base` | TEXT | | 自定义端点 URL |
| `api_key` | TEXT | | 加密的 API key |
| `enabled` | BOOLEAN | NOT NULL DEFAULT true | |
| `settings` | JSONB | NOT NULL DEFAULT `{}` | 额外的 provider 特定配置 |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() | |
| `updated_at` | TIMESTAMPTZ | DEFAULT NOW() | |

---

### `agents`

Agent 核心记录。每个 agent 有自己的 context、工具和模型配置。

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK | UUID v7 |
| `agent_key` | VARCHAR(100) | NOT NULL，在未删除的 agent 中按租户唯一 | Slug 标识符（如 `researcher`）|
| `display_name` | VARCHAR(255) | | UI 显示名称 |
| `owner_id` | VARCHAR(255) | NOT NULL | 创建者用户 ID |
| `provider` | VARCHAR(50) | NOT NULL DEFAULT `openrouter` | LLM provider |
| `model` | VARCHAR(200) | NOT NULL | 模型 ID |
| `context_window` | INT | NOT NULL DEFAULT 200000 | 上下文窗口（token）|
| `max_tool_iterations` | INT | NOT NULL DEFAULT 20 | 每次运行最大工具轮数 |
| `workspace` | TEXT | NOT NULL DEFAULT `.` | 工作区目录路径 |
| `restrict_to_workspace` | BOOLEAN | NOT NULL DEFAULT true | 将文件访问限制在工作区内 |
| `tools_config` | JSONB | NOT NULL DEFAULT `{}` | 工具策略覆盖 |
| `sandbox_config` | JSONB | | Docker 沙箱配置 |
| `subagents_config` | JSONB | | 子 agent 并发配置 |
| `memory_config` | JSONB | | 记忆系统配置 |
| `compaction_config` | JSONB | | 会话压缩配置 |
| `context_pruning` | JSONB | | Context 剪枝配置 |
| `other_config` | JSONB | NOT NULL DEFAULT `{}` | 没有专用列的杂项配置 |
| `emoji` | TEXT | NOT NULL DEFAULT `''` | Agent emoji（迁移 037）|
| `agent_description` | TEXT | NOT NULL DEFAULT `''` | 用于 summoning 的描述（迁移 037）|
| `thinking_level` | TEXT | NOT NULL DEFAULT `''` | 思考级别（迁移 037）|
| `max_tokens` | INT | NOT NULL DEFAULT 0 | 最大输出 token 数；0 = 默认值（迁移 037）|
| `self_evolve` / `skill_evolve` | BOOLEAN | NOT NULL DEFAULT false | 自我进化开关（迁移 037）|
| `skill_nudge_interval` | INT | NOT NULL DEFAULT 0 | Skill 进化提醒间隔（迁移 037）|
| `reasoning_config`、`workspace_sharing`、`chatgpt_oauth_routing`、`shell_deny_groups`、`kg_dedup_config` | JSONB | NOT NULL DEFAULT `{}` | 每 agent 设置（迁移 037）|
| `is_default` | BOOLEAN | NOT NULL DEFAULT false | 标记为默认 agent |
| `agent_type` | VARCHAR(20) | NOT NULL DEFAULT `open` | `open` 或 `predefined` |
| `status` | VARCHAR(20) | DEFAULT `active` | `active`、`inactive`、`summoning`、`summon_failed` |
| `frontmatter` | TEXT | | 用于委派和 UI 的简短专长摘要 |
| `tsv` | tsvector | GENERATED ALWAYS | 全文搜索向量（display_name + frontmatter）|
| `embedding` | vector(1536) | | 语义搜索 embedding |
| `budget_monthly_cents` | INTEGER | | 月度消费上限（美分）；NULL 或 0 = 无限制（迁移 015）。迁移 072 将任何正值桥接为一条 `month` 窗口的 `usage_cap_policies` 记录，`source = 'agent_budget_monthly_cents'`（1 美分 = 10,000 micros）。|
| `model_fallback` | JSONB | NOT NULL DEFAULT `{}` | Fallback 设置：一个对象，包含 `enabled`、`strategy`（`priority_order`）、`candidates`（有序的 `{provider, model}` 列表），以及可选的 `max_attempts` / `cooldown_enabled`（迁移 065）|
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() | |
| `updated_at` | TIMESTAMPTZ | DEFAULT NOW() | |
| `deleted_at` | TIMESTAMPTZ | | 软删除时间戳 |

**索引：** `owner_id`、`status`（部分，非已删除）、`tsv`（GIN）、`embedding`（HNSW 余弦）

---

### `agent_shares`

向其他用户授予 agent 访问权限。

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `id` | UUID PK | |
| `agent_id` | UUID FK → agents | |
| `user_id` | VARCHAR(255) | 被授权方 |
| `role` | VARCHAR(20) DEFAULT `user` | `user`、`operator`、`admin` |
| `granted_by` | VARCHAR(255) | 授权人 |
| `created_at` | TIMESTAMPTZ | |

---

### `agent_context_files`

按 agent 的 context 文件（SOUL.md、IDENTITY.md 等）。对该 agent 的所有用户共享。

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `id` | UUID PK | |
| `agent_id` | UUID FK → agents | |
| `file_name` | VARCHAR(255) | 文件名（如 `SOUL.md`）|
| `content` | TEXT | 文件内容 |
| `created_at` | TIMESTAMPTZ | |
| `updated_at` | TIMESTAMPTZ | |

**唯一约束：** `(agent_id, file_name)`

---

### `user_context_files`

按用户、按 agent 的 context 文件（USER.md 等）。对每个用户私有。

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `id` | UUID PK | |
| `agent_id` | UUID FK → agents | |
| `user_id` | VARCHAR(255) | |
| `file_name` | VARCHAR(255) | |
| `content` | TEXT | |
| `created_at` / `updated_at` | TIMESTAMPTZ | |

**唯一约束：** `(agent_id, user_id, file_name)`

---

### `user_agent_profiles`

跟踪每个用户在每个 agent 上的首次/最后访问时间戳。

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `agent_id` | UUID FK → agents | |
| `user_id` | VARCHAR(255) | |
| `workspace` | TEXT | 按用户的工作区覆盖 |
| `first_seen_at` | TIMESTAMPTZ | |
| `last_seen_at` | TIMESTAMPTZ | |
| `metadata` | JSONB DEFAULT `{}` | 任意 profile 元数据（迁移 011）|

**主键：** `(agent_id, user_id)`

---

### `user_agent_overrides`

特定 agent 的按用户模型/provider 覆盖。

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `id` | UUID PK | |
| `agent_id` | UUID FK → agents | |
| `user_id` | VARCHAR(255) | |
| `provider` | VARCHAR(50) | 覆盖 provider |
| `model` | VARCHAR(200) | 覆盖模型 |
| `settings` | JSONB | 额外设置 |

---

### `sessions`

聊天会话。每个 channel/用户/agent 组合对应一个会话。

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `id` | UUID PK | |
| `session_key` | VARCHAR(500)，按租户唯一 | 复合键（如 `telegram:123456789`）|
| `agent_id` | UUID FK → agents | |
| `user_id` | VARCHAR(255) | |
| `messages` | JSONB DEFAULT `[]` | 完整消息历史 |
| `summary` | TEXT | 压缩摘要 |
| `model` | VARCHAR(200) | 此会话的活跃模型 |
| `provider` | VARCHAR(50) | 活跃 provider |
| `channel` | VARCHAR(50) | 来源 channel |
| `input_tokens` | BIGINT DEFAULT 0 | 累计输入 token 数 |
| `output_tokens` | BIGINT DEFAULT 0 | 累计输出 token 数 |
| `compaction_count` | INT DEFAULT 0 | 已执行的压缩次数 |
| `memory_flush_compaction_count` | INT DEFAULT 0 | 含记忆刷新的压缩次数 |
| `label` | VARCHAR(500) | 人类可读的会话标签 |
| `spawned_by` | VARCHAR(200) | 父会话 key（用于子 agent）|
| `spawn_depth` | INT DEFAULT 0 | 嵌套深度 |
| `metadata` | JSONB DEFAULT `{}` | 任意会话元数据（迁移 011）|
| `team_id` | UUID FK → agent_teams（可空）| 团队范围会话时设置（迁移 019）|
| `created_at` / `updated_at` | TIMESTAMPTZ | |

**索引：** `agent_id`、`user_id`、`updated_at DESC`、`team_id`（部分）

---

### `memory_documents` 和 `memory_chunks`

BM25 + 向量混合记忆系统。

**`memory_documents`** — 顶层索引文档：

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `id` | UUID PK | |
| `agent_id` | UUID FK → agents | |
| `user_id` | VARCHAR(255) | 为 null 时为全局（共享）|
| `path` | VARCHAR(500) | 逻辑文档路径/标题 |
| `content` | TEXT | 完整文档内容 |
| `hash` | VARCHAR(64) | 内容的 SHA-256，用于变更检测 |
| `team_id` | UUID FK → agent_teams（可空）| 团队范围；NULL = 个人（迁移 019）|

**`memory_chunks`** — 文档的可搜索片段：

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `id` | UUID PK | |
| `agent_id` | UUID FK → agents | |
| `document_id` | UUID FK → memory_documents | |
| `user_id` | VARCHAR(255) | |
| `path` | TEXT | 来源路径 |
| `start_line` / `end_line` | INT | 来源行范围 |
| `hash` | VARCHAR(64) | chunk 内容哈希 |
| `text` | TEXT | chunk 内容 |
| `embedding` | vector(1536) | 语义 embedding |
| `tsv` | tsvector GENERATED | 全文搜索（simple 配置，多语言）|
| `team_id` | UUID FK → agent_teams（可空）| 团队范围；NULL = 个人（迁移 019）|

**索引：** agent+user（标准 + 全局的部分索引）、document、tsv GIN、embedding HNSW 余弦、`team_id`（部分）

**`embedding_cache`** — 对 embedding API 调用去重：

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `hash` | VARCHAR(64) | 内容哈希 |
| `provider` | VARCHAR(50) | Embedding provider |
| `model` | VARCHAR(200) | Embedding 模型 |
| `embedding` | vector(1536) | 缓存向量 |
| `dims` | INT | Embedding 维度 |

**主键：** `(hash, provider, model)`

---

### `skills`

已上传的 skill 包，支持 BM25 + 语义搜索。

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `id` | UUID PK | |
| `name` | VARCHAR(255) | 显示名称 |
| `slug` | VARCHAR(255)，按租户唯一 | URL 友好的标识符 |
| `description` | TEXT | 简短描述 |
| `owner_id` | VARCHAR(255) | 创建者用户 ID |
| `visibility` | VARCHAR(10) DEFAULT `private` | `private`、`internal`（将 skill 授予 agent 或用户时设置）或 `public` |
| `version` | INT DEFAULT 1 | 版本计数器 |
| `status` | VARCHAR(20) DEFAULT `active` | `active`、`archived` 或 `deleted` |
| `frontmatter` | JSONB | 来自 SKILL.md 的 skill 元数据 |
| `file_path` | TEXT | skill 内容的文件系统路径 |
| `file_size` | BIGINT | 文件大小（字节）|
| `file_hash` | VARCHAR(64) | 内容哈希 |
| `embedding` | vector(1536) | 语义搜索 embedding |
| `tags` | TEXT[] | 标签列表 |
| `is_system` | BOOLEAN DEFAULT false | 内置系统 skill；用户不可删除（迁移 017）|
| `deps` | JSONB DEFAULT `{}` | Skill 依赖声明（迁移 017）|
| `enabled` | BOOLEAN DEFAULT true | skill 是否激活（迁移 017）|

**索引：** owner、visibility（部分 active）、slug、HNSW embedding、GIN tags、`is_system`（部分 true）、`enabled`（部分 false）

**`skill_agent_grants`** / **`skill_user_grants`** — skill 访问控制，模式与 MCP 授权相同。`skill_agent_grants` 还增加了 `can_manage BOOLEAN NOT NULL DEFAULT FALSE`（迁移 066）——授予 agent 在租户范围内管理（发布、更新、删除）skill 的权限。自迁移 078 起，`skill_user_grants` 的唯一键改为 `(skill_id, user_id, tenant_id)`（按租户限定），因此同一 user 可以在不同租户中被授予同一 skill。

---

### `cron_jobs`

定时 agent 任务。

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `id` | UUID PK | |
| `agent_id` | UUID FK → agents | |
| `user_id` | TEXT | 所有者用户 |
| `name` | VARCHAR(255) | 人类可读的任务名称 |
| `enabled` | BOOLEAN DEFAULT true | |
| `schedule_kind` | VARCHAR(10) | `at`、`every` 或 `cron` |
| `cron_expression` | VARCHAR(100) | Cron 表达式（kind=`cron` 时）|
| `interval_ms` | BIGINT | 间隔（毫秒，kind=`every` 时）|
| `run_at` | TIMESTAMPTZ | 单次运行时间（kind=`at` 时）|
| `timezone` | VARCHAR(50) | Cron 表达式的时区 |
| `payload` | JSONB | 发送给 agent 的消息 payload |
| `delete_after_run` | BOOLEAN DEFAULT false | 首次成功运行后自删除 |
| `stateless` | BOOLEAN DEFAULT false | 无状态模式 — 无需会话历史运行 |
| `deliver` | BOOLEAN DEFAULT false | 将结果发送到频道 |
| `deliver_channel` | TEXT | 目标频道类型（`telegram`、`discord` 等）|
| `deliver_to` | TEXT | 聊天/接收者 ID |
| `wake_heartbeat` | BOOLEAN DEFAULT false | 作业完成后触发心跳 |
| `next_run_at` | TIMESTAMPTZ | 下次执行时间 |
| `last_run_at` | TIMESTAMPTZ | 上次执行时间 |
| `last_status` | VARCHAR(20) | `ok`、`error`、`running` |
| `last_error` | TEXT | 上次错误消息 |
| `team_id` | UUID FK → agent_teams（可空）| 团队范围；NULL = 个人（迁移 019）|

**`cron_run_logs`** — 含 token 数和持续时间的按运行历史记录。`team_id` 列也在迁移 019 中添加。

---

### `pairing_requests` 和 `paired_devices`

设备配对流程（channel 用户请求访问权限）。

**`pairing_requests`** — 待处理的 8 字符配对码：

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `code` | VARCHAR(8) UNIQUE | 向用户显示的配对码 |
| `sender_id` | VARCHAR(200) | Channel 用户 ID |
| `channel` | VARCHAR(255) | Channel 名称 |
| `chat_id` | VARCHAR(200) | 聊天 ID |
| `expires_at` | TIMESTAMPTZ | 配对码过期时间 |

**`paired_devices`** — 已批准的配对：

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `sender_id` | VARCHAR(200) | |
| `channel` | VARCHAR(255) | |
| `chat_id` | VARCHAR(200) | |
| `paired_by` | VARCHAR(100) | 审批人 |
| `paired_at` | TIMESTAMPTZ | |
| `metadata` | JSONB DEFAULT `{}` | 任意配对元数据（迁移 011）|
| `expires_at` | TIMESTAMPTZ | 配对过期时间；NULL = 不过期（迁移 021）|

**唯一约束：** `(tenant_id, sender_id, channel)`

> `pairing_requests` 也在迁移 011 中新增了 `metadata JSONB DEFAULT '{}'`。

---

### `traces` 和 `spans`

LLM 调用追踪。

**`traces`** — 每次 agent 运行一条记录：

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `id` | UUID PK | |
| `agent_id` | UUID | |
| `user_id` | VARCHAR(255) | |
| `session_key` | TEXT | |
| `run_id` | TEXT | |
| `parent_trace_id` | UUID | 委派场景——链接到父运行的 trace |
| `status` | VARCHAR(20) | `running`、`completed`、`error`、`cancelled` |
| `total_input_tokens` | INT | |
| `total_output_tokens` | INT | |
| `total_cost` | NUMERIC(12,6) | 估算成本 |
| `span_count` / `llm_call_count` / `tool_call_count` | INT | 汇总计数器 |
| `input_preview` / `output_preview` | TEXT | 截断的首/末消息 |
| `tags` | TEXT[] | 可搜索标签 |
| `metadata` | JSONB | |

**`spans`** — trace 内的单次 LLM 调用和工具调用：

主要列：`trace_id`、`parent_span_id`、`span_type`（`llm_call`、`tool_call`、`agent`、`event`）、`model`、`provider`、`input_tokens`、`output_tokens`、`total_cost`、`tool_name`、`finish_reason`。

**索引：** 针对 agent+时间、用户+时间、session、status=error 优化。`idx_traces_quota` 部分索引在 `(user_id, created_at DESC)` 上过滤 `parent_trace_id IS NULL` 用于配额计数。`traces` 和 `spans` 均有 `team_id UUID FK → agent_teams`（可空，迁移 019）和部分索引。`traces` 还有 `idx_traces_start_root` 在 `(start_time DESC) WHERE parent_trace_id IS NULL` 上；`spans` 有 `idx_spans_trace_type` 在 `(trace_id, span_type)` 上（迁移 016）。

---

### `mcp_servers`

外部 MCP（Model Context Protocol）工具 provider。

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `id` | UUID PK | |
| `name` | VARCHAR(255)，按租户唯一 | Server 名称 |
| `transport` | VARCHAR(50) | `stdio`、`sse`、`streamable-http` |
| `command` | TEXT | Stdio：要执行的命令 |
| `args` | JSONB | Stdio：参数 |
| `url` | TEXT | SSE/HTTP：server URL |
| `headers` | JSONB | SSE/HTTP：HTTP 请求头 |
| `env` | JSONB | Stdio：环境变量 |
| `api_key` | TEXT | 加密的 API key |
| `tool_prefix` | VARCHAR(50) | 可选的工具名称前缀 |
| `timeout_sec` | INT DEFAULT 60 | |
| `enabled` | BOOLEAN DEFAULT true | |

**`mcp_agent_grants`** / **`mcp_user_grants`** — 按 agent 和按用户的访问授权，支持可选的工具白名单/黑名单。

**`mcp_access_requests`** — agent 请求 MCP 访问权限的审批工作流。

---

### `custom_tools`

> **已在迁移 027 中移除。**

---

### `channel_instances`

数据库管理的 channel 连接（替代静态配置文件 channel 设置）。

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `id` | UUID PK | |
| `name` | VARCHAR(100)，按租户唯一 | 实例名称 |
| `channel_type` | VARCHAR(50) | `telegram`、`discord`、`feishu`、`zalo_oa`、`zalo_personal`、`whatsapp` |
| `agent_id` | UUID FK → agents | 绑定的 agent |
| `credentials` | BYTEA | 加密的 channel 凭证 |
| `config` | JSONB | Channel 特定配置 |
| `enabled` | BOOLEAN DEFAULT true | |

---

### `agent_links`

Agent 间委派权限。源 agent 可以将任务委派给目标 agent。

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `id` | UUID PK | |
| `source_agent_id` | UUID FK → agents | 委派方 agent |
| `target_agent_id` | UUID FK → agents | 被委派 agent |
| `direction` | VARCHAR(20) DEFAULT `outbound` | |
| `description` | TEXT | 委派时显示的链接描述 |
| `max_concurrent` | INT DEFAULT 3 | 最大并发委派数 |
| `team_id` | UUID FK → agent_teams（可空）| 由团队创建链接时设置 |
| `status` | VARCHAR(20) DEFAULT `active` | |

---

### `agent_teams`、`agent_team_members`、`team_tasks`、`team_messages`

多 agent 协同工作。

**`agent_teams`** — 团队记录，包含 lead agent。

**`agent_team_members`** — 多对多 `(team_id, agent_id)`，含角色（`lead`、`member`、`reviewer`）。

**`team_tasks`** — 共享任务列表：

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `subject` | VARCHAR(500) | 任务标题 |
| `description` | TEXT | 完整任务描述 |
| `status` | VARCHAR(20) DEFAULT `pending` | `pending`、`in_progress`、`in_review`、`blocked`、`completed`、`failed`、`cancelled`、`stale` |
| `owner_agent_id` | UUID | 认领任务的 agent |
| `blocked_by` | UUID[] DEFAULT `{}` | 阻塞此任务的任务 ID |
| `priority` | INT DEFAULT 0 | 越高优先级越高 |
| `result` | TEXT | 任务输出 |
| `task_type` | VARCHAR(30) DEFAULT `general` | 任务类别（迁移 018）|
| `task_number` | INT DEFAULT 0 | 每个团队和聊天的序列号（迁移 018）|
| `identifier` | VARCHAR(20) | 人类可读 ID，如 `T-001-ab12`（迁移 018）|
| `created_by_agent_id` | UUID FK → agents | 创建任务的 agent（迁移 018）|
| `assignee_user_id` | VARCHAR(255) | 人工用户受托人（迁移 018）|
| `parent_id` | UUID FK → team_tasks | 子任务的父任务（迁移 018）|
| `chat_id` | VARCHAR(255) DEFAULT `''` | 来源聊天（迁移 018）|
| `locked_at` | TIMESTAMPTZ | 任务锁获取时间（迁移 018）|
| `lock_expires_at` | TIMESTAMPTZ | 锁 TTL（迁移 018）|
| `progress_percent` | INT DEFAULT 0 | 0–100 完成度（迁移 018）|
| `progress_step` | TEXT | 当前进度描述（迁移 018）|
| `followup_at` | TIMESTAMPTZ | 下次跟进提醒时间（迁移 018）|
| `followup_count` | INT DEFAULT 0 | 已发送跟进次数（迁移 018）|
| `followup_max` | INT DEFAULT 0 | 最大跟进次数（迁移 018）|
| `followup_message` | TEXT | 跟进时发送的消息（迁移 018）|
| `followup_channel` | VARCHAR(60) | 跟进传递的 channel（迁移 018）|
| `followup_chat_id` | VARCHAR(255) | 跟进传递的聊天 ID（迁移 018）|
| `confidence_score` | FLOAT | Agent 自我评估分数（迁移 021）|

**索引：** `parent_id`（部分）、`(team_id, channel, chat_id)`、`(team_id, task_type)`、`lock_expires_at`（部分 in_progress）、`(team_id, identifier)`（唯一部分）、`followup_at`（部分 in_progress）、`blocked_by`（GIN）、`(team_id, owner_agent_id, status)`

**`team_messages`** — 已在迁移 024 中移除。

---

### `builtin_tools`

内置 gateway 工具注册表，支持启用/禁用控制。

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `name` | VARCHAR(100) PK | 工具名称（如 `exec`、`read_file`）|
| `display_name` | VARCHAR(255) | |
| `description` | TEXT | |
| `category` | VARCHAR(50) DEFAULT `general` | 工具类别 |
| `enabled` | BOOLEAN DEFAULT true | 全局启用/禁用 |
| `settings` | JSONB | 工具特定设置 |
| `requires` | TEXT[] | 所需外部依赖 |

---

### `config_secrets`

用于覆盖 `config.json` 值的加密键值存储（通过 Web UI 管理）。

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `key` | VARCHAR(100) | 密钥名称 |
| `value` | BYTEA | AES-256-GCM 加密值 |
| `tenant_id` | UUID FK → tenants | 所属租户 |

**PK：** `(key, tenant_id)`

---

### `group_file_writers`

> **已在迁移 023 中移除。** 数据已迁移到 `agent_config_permissions`（`config_type = 'file_writer'`）。

---

### `channel_pending_messages`

群聊消息缓冲区。当 bot 未被提及时持久化消息，以便被提及时提供完整对话上下文。支持基于 LLM 的压缩（`is_summary` 行）和 7 天 TTL 清理。（迁移 012）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK | UUID v7 |
| `channel_name` | VARCHAR(100) | NOT NULL | Channel 实例名称 |
| `history_key` | VARCHAR(200) | NOT NULL | 限定对话缓冲区范围的复合键 |
| `sender` | VARCHAR(255) | NOT NULL | 发送者显示名称 |
| `sender_id` | VARCHAR(255) | NOT NULL DEFAULT `''` | 平台用户 ID |
| `body` | TEXT | NOT NULL | 原始消息文本 |
| `platform_msg_id` | VARCHAR(100) | NOT NULL DEFAULT `''` | 原生平台消息 ID |
| `is_summary` | BOOLEAN | NOT NULL DEFAULT false | 为 true 时此行为压缩摘要 |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |
| `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

**索引：** `(channel_name, history_key, created_at)`

---

### `kg_entities`

按 agent 和用户范围的知识图谱实体节点。（迁移 013）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK | |
| `agent_id` | UUID FK → agents | NOT NULL | 所有者 agent（级联删除）|
| `user_id` | VARCHAR(255) | NOT NULL DEFAULT `''` | 用户范围；空 = agent 全局 |
| `external_id` | VARCHAR(255) | NOT NULL | 调用方提供的实体标识符 |
| `name` | TEXT | NOT NULL | 实体显示名称 |
| `entity_type` | VARCHAR(100) | NOT NULL | 如 `person`、`company`、`concept` |
| `description` | TEXT | DEFAULT `''` | 自由文本描述 |
| `properties` | JSONB | DEFAULT `{}` | 结构化实体属性 |
| `source_id` | VARCHAR(255) | DEFAULT `''` | 来源文档/chunk 引用 |
| `confidence` | FLOAT | NOT NULL DEFAULT 1.0 | 提取置信度分数 |
| `team_id` | UUID FK → agent_teams（可空）| | 团队范围；NULL = 个人（迁移 019）|
| `created_at` / `updated_at` | TIMESTAMPTZ | | |

**唯一约束：** `(agent_id, user_id, external_id)`

**索引：** `(agent_id, user_id)`、`(agent_id, user_id, entity_type)`、`team_id`（部分）

---

### `kg_relations`

知识图谱实体间的边。（迁移 013）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK | |
| `agent_id` | UUID FK → agents | NOT NULL | 所有者 agent（级联删除）|
| `user_id` | VARCHAR(255) | NOT NULL DEFAULT `''` | 用户范围 |
| `source_entity_id` | UUID FK → kg_entities | NOT NULL | 源节点（级联删除）|
| `relation_type` | VARCHAR(200) | NOT NULL | 关系标签，如 `works_at`、`knows` |
| `target_entity_id` | UUID FK → kg_entities | NOT NULL | 目标节点（级联删除）|
| `confidence` | FLOAT | NOT NULL DEFAULT 1.0 | 提取置信度分数 |
| `properties` | JSONB | DEFAULT `{}` | 关系属性 |
| `team_id` | UUID FK → agent_teams（可空）| | 团队范围；NULL = 个人（迁移 019）|
| `created_at` | TIMESTAMPTZ | | |

**唯一约束：** `(agent_id, user_id, source_entity_id, relation_type, target_entity_id)`

**索引：** `(source_entity_id, relation_type)`、`target_entity_id`、`team_id`（部分）

---

### `channel_contacts`

从所有 channel 交互中自动收集的全局统一联系人目录。非按 agent。用于联系人选择器、分析和未来 RBAC。（迁移 014）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK | |
| `channel_type` | VARCHAR(50) | NOT NULL | 如 `telegram`、`discord` |
| `channel_instance` | VARCHAR(255) | | 实例名称（可空）|
| `sender_id` | VARCHAR(255) | NOT NULL | 平台原生用户 ID |
| `user_id` | VARCHAR(255) | | 匹配的 GoClaw 用户 ID |
| `display_name` | VARCHAR(255) | | 解析后的显示名称 |
| `username` | VARCHAR(255) | | 平台用户名/handle |
| `avatar_url` | TEXT | | 头像 URL |
| `peer_kind` | VARCHAR(20) | | `direct` 或 `group` |
| `metadata` | JSONB | DEFAULT `{}` | 额外的平台特定数据 |
| `thread_id` | VARCHAR(100) | | 聊天内的线程/话题标识符（migration 035） |
| `thread_type` | VARCHAR(20) | | 线程类型分类器（migration 035） |
| `merged_id` | UUID | | 去重后的规范联系人 |
| `first_seen_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |
| `last_seen_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

**唯一约束：** `(tenant_id, channel_type, sender_id, COALESCE(thread_id, ''))`

**索引：** `channel_instance`（部分非空）、`merged_id`（部分非空）、`(display_name, username)`

---

### `activity_logs`

用户和系统操作的不可变审计记录。（迁移 015）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK | UUID v7 |
| `actor_type` | VARCHAR(20) | NOT NULL | `user`、`agent`、`system` |
| `actor_id` | VARCHAR(255) | NOT NULL | 用户或 agent ID |
| `action` | VARCHAR(100) | NOT NULL | 如 `agent.create`、`skill.delete` |
| `entity_type` | VARCHAR(50) | | 受影响实体的类型 |
| `entity_id` | VARCHAR(255) | | 受影响实体的 ID |
| `details` | JSONB | | 操作特定上下文 |
| `ip_address` | VARCHAR(45) | | 客户端 IP（IPv4 或 IPv6）|
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

**索引：** `(actor_type, actor_id)`、`action`、`(entity_type, entity_id)`、`created_at DESC`

---

### `usage_snapshots`

按 agent/provider/model/channel 组合的每小时预聚合指标。由读取 `traces` 和 `spans` 的后台快照 worker 填充。（迁移 016）

| 列 | 类型 | 说明 |
|--------|------|-------------|
| `id` | UUID PK | UUID v7 |
| `bucket_hour` | TIMESTAMPTZ | 小时桶（截断到小时）|
| `agent_id` | UUID（可空）| Agent 范围；NULL = 全系统 |
| `provider` | VARCHAR(50) DEFAULT `''` | LLM provider |
| `model` | VARCHAR(200) DEFAULT `''` | 模型 ID |
| `channel` | VARCHAR(50) DEFAULT `''` | Channel 名称 |
| `input_tokens` | BIGINT DEFAULT 0 | |
| `output_tokens` | BIGINT DEFAULT 0 | |
| `cache_read_tokens` | BIGINT DEFAULT 0 | |
| `cache_create_tokens` | BIGINT DEFAULT 0 | |
| `thinking_tokens` | BIGINT DEFAULT 0 | |
| `total_cost` | NUMERIC(12,6) DEFAULT 0 | 估算 USD 成本 |
| `request_count` | INT DEFAULT 0 | |
| `llm_call_count` | INT DEFAULT 0 | |
| `tool_call_count` | INT DEFAULT 0 | |
| `error_count` | INT DEFAULT 0 | |
| `unique_users` | INT DEFAULT 0 | 桶内不重复用户数 |
| `avg_duration_ms` | INT DEFAULT 0 | 平均请求时长 |
| `memory_docs` | INT DEFAULT 0 | 时间点记忆文档数 |
| `memory_chunks` | INT DEFAULT 0 | 时间点记忆 chunk 数 |
| `kg_entities` | INT DEFAULT 0 | 时间点知识图谱实体数 |
| `kg_relations` | INT DEFAULT 0 | 时间点知识图谱关系数 |
| `created_at` | TIMESTAMPTZ | |

**唯一约束：** `(bucket_hour, COALESCE(agent_id, '00000000...'), provider, model, channel, tenant_id)` — 支持安全的 upsert。

**索引：** `bucket_hour DESC`、`(agent_id, bucket_hour DESC)`、`(provider, bucket_hour DESC)`（部分非空）、`(channel, bucket_hour DESC)`（部分非空）

---

### `team_workspace_files`

> **已在迁移 024 中移除。** 文件现在通过 [`team_task_attachments`](#team_task_attachments) 附加到任务。

---

### `team_workspace_file_versions`

> **已在迁移 024 中移除。**

---

### `team_workspace_comments`

> **已在迁移 024 中移除。**

---

### `team_task_attachments`

附加到团队任务的文件，按路径引用。（迁移 024；`tenant_id` 在迁移 027 中添加，`custom_scope` 在迁移 043 中添加，`base_name` 在迁移 048 中添加）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK | UUID v7 |
| `task_id` | UUID FK → team_tasks | NOT NULL ON DELETE CASCADE | 父任务 |
| `team_id` | UUID FK → agent_teams | NOT NULL ON DELETE CASCADE | 所属团队 |
| `chat_id` | VARCHAR(255) | NOT NULL DEFAULT `''` | 聊天范围 |
| `path` | TEXT | NOT NULL | 文件路径 |
| `file_size` | BIGINT | NOT NULL DEFAULT 0 | 文件大小（字节）|
| `mime_type` | VARCHAR(100) | DEFAULT `''` | MIME 类型 |
| `created_by_agent_id` | UUID FK → agents（可空）| | 附加文件的 agent |
| `created_by_sender_id` | VARCHAR(255) | DEFAULT `''` | 附加文件的 channel 用户 |
| `metadata` | JSONB | NOT NULL DEFAULT `{}` | 额外元数据 |
| `base_name` | TEXT GENERATED ALWAYS | | 取自 `path` 的小写文件名 |
| `custom_scope` | VARCHAR(255) | | 供未来扩展 |
| `tenant_id` | UUID FK → tenants | NOT NULL | 所属租户 |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

**唯一约束：** `(task_id, path)`

**索引：** `task_id`、`team_id`、`tenant_id`、`(tenant_id, base_name)`

---

### `team_task_comments`

任务上的讨论线程。（迁移 018）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK | UUID v7 |
| `task_id` | UUID FK → team_tasks | NOT NULL | 父任务 |
| `agent_id` | UUID FK → agents（可空）| | 注释者 agent |
| `user_id` | VARCHAR(255) | | 注释的人工用户 |
| `content` | TEXT | NOT NULL | 评论正文 |
| `metadata` | JSONB DEFAULT `{}` | | |
| `confidence_score` | FLOAT | | Agent 自我评估（迁移 021）|
| `created_at` | TIMESTAMPTZ | NOT NULL | |

**索引：** `task_id`

---

### `team_task_events`

任务状态变更的不可变审计日志。（迁移 018）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK | UUID v7 |
| `task_id` | UUID FK → team_tasks | NOT NULL | 父任务 |
| `event_type` | VARCHAR(30) | NOT NULL | 如 `status_change`、`assigned`、`locked` |
| `actor_type` | VARCHAR(10) | NOT NULL | `agent` 或 `user` |
| `actor_id` | VARCHAR(255) | NOT NULL | 操作实体 ID |
| `data` | JSONB | | 事件 payload |
| `created_at` | TIMESTAMPTZ | NOT NULL | |

**索引：** `task_id`

---

### `secure_cli_binaries`

Exec 工具的凭证注入配置（Direct Exec Mode）。管理员将二进制名称映射到加密的环境变量；GoClaw 自动注入到子进程。（迁移 020；迁移 036 更新）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK | UUID v7 |
| `binary_name` | TEXT | NOT NULL | 显示名称（如 `gh`、`gcloud`）|
| `binary_path` | TEXT | | 绝对路径；NULL = 运行时自动解析 |
| `description` | TEXT | NOT NULL DEFAULT `''` | 管理员可见描述 |
| `encrypted_env` | BYTEA | NOT NULL | AES-256-GCM 加密的 JSON 环境映射 |
| `deny_args` | JSONB DEFAULT `[]` | | 禁止参数前缀的正则模式 |
| `deny_verbose` | JSONB DEFAULT `[]` | | 详细标志模式；使用其中任一标志的命令会被拒绝 |
| `timeout_seconds` | INT DEFAULT 30 | | 进程超时 |
| `tips` | TEXT DEFAULT `''` | | 注入 TOOLS.md context 的提示 |
| `is_global` | BOOLEAN | NOT NULL DEFAULT true | 若为 true，所有 agent 均可使用；若为 false，仅有显式 grant 的 agent 可访问 |
| `enabled` | BOOLEAN DEFAULT true | | |
| `created_by` | TEXT DEFAULT `''` | | 创建此条目的管理员用户 |
| `adapter_name` | TEXT | NULL | 在 exec 时将该 binary 路由到带类型的 `CredentialAdapter`；NULL = 旧版 passthrough（迁移 073）|
| `created_at` / `updated_at` | TIMESTAMPTZ | | |

> **迁移 036 说明：** `agent_id` 列已从此表移除。per-agent 访问控制现通过 `secure_cli_agent_grants` 表管理。`is_global = true` 的 binary 对所有 agent 可用；`is_global = false` 的 binary 需要显式 grant。

**唯一约束：** `(binary_name, tenant_id)` — 每个租户每个名称一个 binary 定义。

**索引：** `binary_name`

---

### `api_keys`

基于范围访问控制的细粒度 API key 管理。（迁移 020）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK | |
| `name` | VARCHAR(100) | NOT NULL | 人类可读的 key 名称 |
| `prefix` | VARCHAR(8) | NOT NULL | 前 8 个字符，用于显示/搜索 |
| `key_hash` | VARCHAR(64) | NOT NULL UNIQUE | 完整 key 的 SHA-256 十六进制摘要 |
| `scopes` | TEXT[] DEFAULT `{}` | | 如 `{'operator.admin','operator.read'}` |
| `expires_at` | TIMESTAMPTZ | | NULL = 永不过期 |
| `last_used_at` | TIMESTAMPTZ | | |
| `revoked` | BOOLEAN DEFAULT false | | |
| `created_by` | VARCHAR(255) | | 创建 key 的用户 ID |
| `created_at` / `updated_at` | TIMESTAMPTZ | | |

**索引：** `key_hash`（部分 `NOT revoked`）、`prefix`

---

### `agent_heartbeats`

按 agent 的心跳配置，用于定期主动签到。（迁移 022）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK | UUID v7 |
| `agent_id` | UUID FK → agents | NOT NULL UNIQUE ON DELETE CASCADE | 每个 agent 一个配置 |
| `enabled` | BOOLEAN | NOT NULL DEFAULT false | 心跳是否激活 |
| `interval_sec` | INT | NOT NULL DEFAULT 1800 | 运行间隔（秒）|
| `prompt` | TEXT | | 每次心跳发送给 agent 的消息 |
| `provider_id` | UUID FK → llm_providers（可空）| ON DELETE SET NULL（迁移 057）| 覆盖 LLM provider；provider 被删除时置为 NULL |
| `model` | VARCHAR(200) | | 覆盖模型 |
| `isolated_session` | BOOLEAN | NOT NULL DEFAULT true | 在专用会话中运行 |
| `light_context` | BOOLEAN | NOT NULL DEFAULT false | 注入最少 context |
| `ack_max_chars` | INT | NOT NULL DEFAULT 300 | 确认响应的最大字符数 |
| `max_retries` | INT | NOT NULL DEFAULT 2 | 失败时最大重试次数 |
| `active_hours_start` | VARCHAR(5) | | 活跃窗口开始（HH:MM）|
| `active_hours_end` | VARCHAR(5) | | 活跃窗口结束（HH:MM）|
| `timezone` | TEXT | | 活跃时间的时区 |
| `channel` | VARCHAR(50) | | 传递 channel |
| `chat_id` | TEXT | | 传递聊天 ID |
| `next_run_at` | TIMESTAMPTZ | | 计划下次执行时间 |
| `last_run_at` | TIMESTAMPTZ | | 上次执行时间 |
| `last_status` | VARCHAR(20) | | 上次运行状态 |
| `last_error` | TEXT | | 上次运行错误 |
| `run_count` | INT | NOT NULL DEFAULT 0 | 总运行次数 |
| `suppress_count` | INT | NOT NULL DEFAULT 0 | 总抑制运行次数 |
| `metadata` | JSONB | DEFAULT `{}` | 额外元数据 |
| `created_at` / `updated_at` | TIMESTAMPTZ | DEFAULT NOW() | |

**索引：** `idx_heartbeats_due` 在 `(next_run_at) WHERE enabled = true AND next_run_at IS NOT NULL` 上——调度器轮询的部分索引。

---

### `heartbeat_run_logs`

每次心跳运行的执行日志。（迁移 022）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK | UUID v7 |
| `heartbeat_id` | UUID FK → agent_heartbeats | NOT NULL ON DELETE CASCADE | 父心跳配置 |
| `agent_id` | UUID FK → agents | NOT NULL ON DELETE CASCADE | 所有者 agent |
| `status` | VARCHAR(20) | NOT NULL | `ok`、`error`、`skipped`、`suppressed` |
| `summary` | TEXT | | 简短运行摘要 |
| `error` | TEXT | | 失败时的错误消息 |
| `duration_ms` | INT | | 运行时长（毫秒）|
| `input_tokens` | INT | DEFAULT 0 | |
| `output_tokens` | INT | DEFAULT 0 | |
| `skip_reason` | VARCHAR(50) | | 跳过运行的原因 |
| `metadata` | JSONB | DEFAULT `{}` | 额外元数据 |
| `ran_at` | TIMESTAMPTZ | DEFAULT NOW() | |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() | |

**索引：** `idx_hb_logs_heartbeat` 在 `(heartbeat_id, ran_at DESC)` 上，`idx_hb_logs_agent` 在 `(agent_id, ran_at DESC)` 上

---

### `agent_config_permissions`

Agent 配置的通用权限表（心跳、cron、文件写入者等）。替代 `group_file_writers`。（迁移 022）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK | UUID v7 |
| `agent_id` | UUID FK → agents | NOT NULL ON DELETE CASCADE | 所有者 agent |
| `scope` | VARCHAR(255) | NOT NULL | 群组/聊天 ID 范围 |
| `config_type` | VARCHAR(50) | NOT NULL | 如 `file_writer`、`heartbeat` |
| `user_id` | VARCHAR(255) | NOT NULL | 被授权用户 ID |
| `permission` | VARCHAR(10) | NOT NULL | `allow` 或 `deny` |
| `granted_by` | VARCHAR(255) | | 授权人 |
| `metadata` | JSONB | DEFAULT `{}` | 额外元数据（如 displayName、username）|
| `created_at` / `updated_at` | TIMESTAMPTZ | DEFAULT NOW() | |

**唯一约束：** `(agent_id, scope, config_type, user_id)`

**索引：** `idx_acp_lookup` 在 `(agent_id, scope, config_type)` 上

---

### `system_configs`

按租户的集中式键值配置存储。应用层回退到 master 租户。（迁移 029）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `key` | VARCHAR(100) | PK（复合）| 配置键 |
| `value` | TEXT | NOT NULL | 配置值（明文，非加密）|
| `tenant_id` | UUID FK → tenants | PK（复合），ON DELETE CASCADE | 所属租户 |
| `updated_at` | TIMESTAMPTZ | DEFAULT NOW() | 最后更新时间 |

**主键：** `(key, tenant_id)`

**索引：** `idx_system_configs_tenant` 在 `(tenant_id)` 上

---

## 迁移历史

| 版本 | 说明 |
|---------|-------------|
| 1 | 初始 schema——provider、agent、会话、记忆、skill、cron、配对、trace、MCP、自定义工具、channel、config_secrets、group_file_writers |
| 2 | Agent link、agent frontmatter、agent FTS + embedding、traces 上的 parent_trace_id |
| 3 | Agent team、team task、team message、agent_links 上的 team_id |
| 4 | Teams v2 优化 |
| 5 | Phase 4 新增 |
| 6 | 内置工具注册表、custom_tools 的 metadata 列 |
| 7 | 团队元数据 |
| 8 | 团队任务用户范围 |
| 9 | 配额索引——traces 上用于按用户配额计数的部分索引 |
| 10 | Agents markdown v2 |
| 11 | sessions、user_agent_profiles、pairing_requests、paired_devices 上的 `metadata JSONB` |
| 12 | `channel_pending_messages`——群聊消息缓冲区 |
| 13 | `kg_entities` 和 `kg_relations`——知识图谱表 |
| 14 | `channel_contacts`——全局统一联系人目录 |
| 15 | agents 上的 `budget_monthly_cents`；`activity_logs` 审计表 |
| 16 | 每小时指标的 `usage_snapshots`；traces 和 spans 的性能索引 |
| 17 | skills 上的 `is_system`、`deps`、`enabled` |
| 18 | 团队工作区文件/版本/注释、任务评论/事件、任务 v2 列（锁定、进度、跟进、标识符）、handoff_routes 上的 `team_id` |
| 19 | memory_documents、memory_chunks、kg_entities、kg_relations、traces、spans、cron_jobs、cron_run_logs、sessions 上的 `team_id` FK |
| 20 | `secure_cli_binaries` 和 `api_keys` 表 |
| 21 | paired_devices 上的 `expires_at`；team_tasks、team_messages、team_task_comments 上的 `confidence_score` |
| 22 | 心跳监控的 `agent_heartbeats` 和 `heartbeat_run_logs` 表；通用权限表 `agent_config_permissions` |
| 23 | Agent 硬删除支持（级联 FK 约束、活跃 agent 的唯一索引）；将 `group_file_writers` 合并到 `agent_config_permissions` |
| 24 | 团队附件重构——删除 `team_workspace_files`、`team_workspace_file_versions`、`team_workspace_comments` 和 `team_messages`；新增基于路径的 `team_task_attachments` 表与任务关联；在 `team_tasks` 上新增 `comment_count` 和 `attachment_count` 反规范化列；在 `team_tasks` 上新增 `embedding vector(1536)` 用于语义任务搜索 |
| 25 | 在 `kg_entities` 上新增 `embedding vector(1536)` 列和 HNSW 索引，支持基于 pgvector 的语义实体搜索 |
| 26 | 在 `api_keys` 上新增 `owner_id VARCHAR(255)`——设置后通过此 key 认证时强制 `user_id = owner_id`（用户绑定 API key）；新增 `team_user_grants` 表用于团队级访问控制；删除旧版 `handoff_routes` 和 `delegation_history` 表 |
| 27 | 租户基础——创建 `tenants` 和 `tenant_users` 表；种子 master 租户（`0193a5b0-7000-7000-8000-000000000001`）；在 40+ 个表上添加 `tenant_id` 列实现多租户隔离；删除全局唯一约束并以按租户复合索引替代；新增 `builtin_tool_tenant_configs`、`skill_tenant_configs` 和 `mcp_user_credentials` 表；删除 `custom_tools` 表（死代码）；将剩余 UUID v4 默认值迁移到 v7 |
| 28 | 在 `team_task_comments` 上新增 `comment_type VARCHAR(20) DEFAULT 'note'`——支持触发任务自动失败和 lead 上报的 `"blocker"` 类型 |
| 29 | `system_configs`——按租户的集中式键值配置存储；复合主键 `(key, tenant_id)` 含级联删除 |
| 30 | 在 `spans.metadata`（partial，`span_type = 'llm_call'`）和 `sessions.metadata` JSONB 列上添加 GIN 索引以提升查询性能 |
| 31 | 为 `kg_entities` 添加 `tsv tsvector` 生成列和 GIN 索引以支持全文搜索；创建 `kg_dedup_candidates` 表用于实体去重审查 |
| 32 | 创建 `secure_cli_user_credentials` 表实现按用户 CLI 凭证注入（与 `mcp_user_credentials` 模式一致）；在 `channel_contacts` 上添加 `contact_type VARCHAR(20) DEFAULT 'user'` 列 |
| 33 | 将 `stateless`、`deliver`、`deliver_channel`、`deliver_to`、`wake_heartbeat` 从 `payload` JSONB 提升为 `cron_jobs` 独立列 |
| 34 | `subagent_tasks` — subagent 任务持久化，支持基于 DB 的任务生命周期追踪、成本归因和重启恢复 |
| 35 | `contact_thread_id` — 在 `channel_contacts` 中添加 `thread_id` 和 `thread_type`；清理 `sender_id` 格式；重建唯一索引以包含线程范围 |
| 36 | `secure_cli_agent_grants` — 将 CLI 凭证从 per-binary agent 分配重构为 grants 模型；创建 `secure_cli_agent_grants` 表实现带可选设置覆盖的 per-agent 访问；为 `secure_cli_binaries` 添加 `is_global BOOLEAN`；从 `secure_cli_binaries` 移除 `agent_id` 列 |
| 37 | V3 内存进化 — 创建 `episodic_summaries`、`agent_evolution_metrics`、`agent_evolution_suggestions`；为 KG 表添加 temporal 列；将 12 个 agent 配置字段从 `other_config` JSONB 提升为独立列 |
| 38 | Knowledge Vault — 创建 `vault_documents`、`vault_links`、`vault_versions` |
| 39 | 清除过期的 `agent_links` 数据（`TRUNCATE agent_links`） |
| 40 | 为 `episodic_summaries` 添加 `search_vector tsvector` 生成列 + GIN 索引和优化 HNSW 索引 |
| 41 | 为 `episodic_summaries` 添加 `promoted_at` 列（用于 dreaming/长期记忆提升 pipeline） |
| 42 | 为 `vault_documents` 添加 `summary TEXT` 列；重建 `tsv` 生成列以包含 summary |
| 43 | 为 `vault_documents` 添加 `team_id` 和 `custom_scope`；用支持团队的复合唯一约束替换旧约束；添加 `trg_vault_docs_team_null_scope` 触发器；为 `vault_links`、`vault_versions`、`memory_documents`、`memory_chunks`、`team_tasks` 等 9 张表添加 `custom_scope` |
| 44 | 为所有现有 agent 播种 `AGENTS_CORE.md` 和 `AGENTS_TASK.md` context 文件；删除废弃的 `AGENTS_MINIMAL.md` |
| 45 | 为 `episodic_summaries` 添加 `recall_count`、`recall_score`、`last_recalled_at`；添加局部索引 `idx_episodic_recall_unpromoted` 支持 dreaming worker |
| 46 | 使 `vault_documents.agent_id` 可为 NULL 以支持团队范围和租户共享文件；FK 改为 SET NULL；替换唯一索引；添加触发器 `trg_vault_docs_agent_null_scope` 和局部索引 `idx_vault_docs_agent_scope` |
| 47 | 在 `cron_jobs(agent_id, tenant_id, name)` 上添加唯一约束并去重现有记录；为 `vault_documents` 添加 `path_basename` 生成列和 `idx_vault_docs_basename` 索引 |
| 48 | `vault_media_linking` — 为 `team_task_attachments` 添加 `base_name` 生成列 `lower(regexp_replace(path, '.+/', ''))`；为 `vault_links` 添加 `metadata JSONB NOT NULL DEFAULT '{}'`；修复 CASCADE FK 约束 |
| 49 | `vault_path_prefix_index` — 在 `vault_documents(tenant_id, path text_pattern_ops)` 上添加并发索引 `idx_vault_docs_path_prefix`，用于快速 `LIKE 'prefix%'` 查询 |
| 50 | 向 `builtin_tools` 插入 `stt` 行（通过 ElevenLabs Scribe 或代理的语音转文字）；`ON CONFLICT DO NOTHING` 保留用户自定义设置 |
| 51 | 为已有自定义 `context_pruning` 配置但缺少 `mode` 字段的 agent 回填 `mode: "cache-ttl"`；**不改变全局默认值**。剪枝在运行时默认开启；设置 `mode: "off"` 可禁用 |
| 52 | Agent hooks 系统——创建 `agent_hooks`、`hook_executions` 和 `tenant_hook_budget` 三张表 |
| 53 | 扩展 `agent_hooks`：放宽 `handler_type` CHECK 约束以添加 `'script'`；扩展 `source` CHECK 以添加 `'builtin'`；删除按 scope 的唯一索引（script 通常对同一 event 需要多个 hook） |
| 54 | 为 `agent_hooks` 添加 `name VARCHAR(255)` 列；创建 N:M 关联表 `agent_hook_agents`；将现有 `agent_id` FK 迁移到关联表；将 `agent_hooks` → `hooks`、`agent_hook_agents` → `hook_agents` 重命名；从 `hooks` 中删除已废弃的 `agent_id` 列 |
| 55 | 在 `vault_documents` 上添加 `vault_documents_scope_consistency` CHECK 约束（NOT VALID），强制 scope/agent_id/team_id 一致性：`personal` 要求 `agent_id NOT NULL`，`team` 要求 `team_id NOT NULL`，`shared` 要求两者均为 NULL，`custom` 不受约束 |
| 56 | `vault_chat_id` — 在 `vault_documents` 中新增 `chat_id TEXT NULL` 列和 `(team_id, chat_id) WHERE team_id IS NOT NULL` 上的索引 `idx_vault_docs_team_chat`，实现 chat 范围的 vault 隔离。Migration #56 follow-up（v3.11.2）：在回填 UPDATE 前 drop scope-consistency check，以避免旧数据触发约束错误 |
| 57 | `heartbeat_provider_fk_set_null`（PG）— 防御性孤儿清理；通过 constraint 名称查找 drop 现有 FK，以名称 `agent_heartbeats_provider_id_fkey` 和 `ON DELETE SET NULL` 重新添加。`ALTER TABLE` 期间对 `agent_heartbeats` 持短暂 `ACCESS EXCLUSIVE` 锁（小表下不足一秒）。SQLite：schema v25 → v26，对 `agent_heartbeats` 进行全表 rebuild，采用新 FK 子句；显式 25 列 `INSERT … SELECT` 保留所有现有数据行；`idx_heartbeats_due` 重新创建。|
| 58 | `agent_grants_env_override` — 为 `secure_cli_agent_grants` 添加 `encrypted_env BYTEA` 列；NULL 表示继承 binary 级别的 env。沿用 `secure_cli_user_credentials.encrypted_env` 的 AES-256-GCM 模式。|
| 59 | `webhooks` — 创建 `webhooks`（供外部调用者使用的入站 webhook 注册表）和 `webhook_calls`（含重试状态的投递审计日志）两张表。按租户隔离。`webhooks.secret_hash` 在未撤销状态下全局唯一。`webhook_calls.status` CHECK：`queued`、`running`、`done`、`failed`、`dead`。|
| 60 | `webhook_calls_lease_token` — 为 `webhook_calls` 添加 `lease_token TEXT` 列，用于 worker claim/update 的乐观并发 CAS；`ReclaimStale` 将其置为 NULL，使进行中的 CAS 操作在下次尝试时失败。|
| 61 | `webhooks_encrypted_secret` — 为 `webhooks` 添加 `encrypted_secret TEXT NOT NULL DEFAULT ''` 列；通过 `GOCLAW_ENCRYPTION_KEY` 以 AES-256-GCM 加密存储 raw secret。HMAC 签名使用解密后的 secret，而非 `secret_hash`。现有 webhook 收到空字符串，需要 rotation。|
| 62 | `workstations` — 创建 `workstations`（SSH/Docker 远程执行目标，`metadata` 和 `default_env` 加密存储）和 `agent_workstation_links`（agent↔workstation N:M 关联表，含 `is_default` 标志）两张表。|
| 63 | `workstation_permissions` — 创建 `workstation_permissions` allowlist 表；按 argv[0] binary name 默认拒绝；在 `WorkstationStore.Create` 事务中 seed。已启用条目有部分索引。|
| 64 | `workstation_activity` — 创建 `workstation_activity` 滚动审计日志，记录 exec 事件（`exec`/`deny`）；存储截断的命令预览和 SHA-256 哈希；append-only，通过 `Prune(before)` 每夜清理。|
| 65 | `agent_model_fallback` — 为 `agents` 添加 `model_fallback JSONB NOT NULL DEFAULT '{}'` 列；fallback 设置，包含主模型失败时按序尝试的 provider/模型候选列表。|
| 66 | `skill_agent_manage_grants` — 为 `skill_agent_grants` 添加 `can_manage BOOLEAN NOT NULL DEFAULT FALSE` 列；授予 agent 在租户范围内管理（发布、更新、删除）skill 的权限。|
| 67 | `skill_agent_grants_scope_cleanup` — 仅操作数据的迁移；删除 `skill_agent_grants` 中 `tenant_id` 与 agent 或 skill 租户不匹配的行，强制 skill grants 的租户范围隔离。无 schema 变更。|
| 68 | `bitrix_portals` — Bitrix24 portal 注册表，含加密的 OAuth 凭据，在安装流程前预置。|
| 69 | `browser_cookies` — 为 browser automation 提供按 agent 的加密浏览器 cookie 存储。|
| 70 | `usage_pricing_catalog` / `usage_pricing_overrides` — provider/model 定价目录与按租户覆盖。|
| 71 | `usage_cap_policies` / `usage_cap_counters` / `usage_cap_reservations` / `usage_cap_events` — usage-cap policy 引擎，含计数器、预留和决策审计日志。|
| 72 | agent budget ↔ usage-cap 桥接 — 将按 agent 的预算接入 usage-cap policy 引擎。|
| 73 | `secure_cli_credential_type` — 为 secure-CLI 凭据表添加 `credential_type` / `host_scope` 列。|
| 74 | `run_timeline_items` — 用于回放 run 的归档、按 run 排序时间线；FK 指向 traces/spans。|
| 75 | Channel context capabilities — `mcp_context_grants` / `mcp_context_credentials` / `secure_cli_context_grants` / `secure_cli_context_credentials`；按 channel-instance 限定范围的 MCP 与 secure-CLI 授权及加密凭据。|
| 76 | Channel memory extraction — `channel_memory_extraction_runs` / `channel_memory_extraction_items`；从 channel 历史被动、按计划提取持久记忆（仅摘要，不含原始内容），并带审核队列。|
| 77 | `secure_cli_agent_credentials` — 按 agent 的带类型 CLI 凭据，独立于授权策略；复合 FK `(binary_id, tenant_id)` 和 `(agent_id, tenant_id)`。|
| 78 | `skill_user_grants_tenant_unique` — 将 `skill_user_grants` 的唯一键替换为 `(skill_id, user_id, tenant_id)`（按租户限定）。|
| 79 | Skill self-evolution — `skill_evolution_settings` / `skill_usage_metrics` / `skill_improvement_suggestions` / `skill_versions`；按 skill 的使用追踪及建议/已应用的改进（为每个现有 skill 回填一行 `skill_versions`）。|
| 80 | Usage event analytics — `usage_events` / `usage_event_rollups`；原始逐事件分析与预聚合的小时级 rollup，用于 usage dashboard。|

---

### `kg_dedup_candidates`

存储可能重复的知识图谱实体对，供人工或自动审查。（migration 031）

| 列 | 类型 | 约束 | 说明 |
|----|------|------|------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `tenant_id` | UUID FK → tenants | ON DELETE CASCADE | 所属租户 |
| `agent_id` | UUID FK → agents | NOT NULL ON DELETE CASCADE | 所属 agent |
| `user_id` | VARCHAR(255) | NOT NULL DEFAULT `''` | 用户范围 |
| `entity_a_id` | UUID FK → kg_entities | NOT NULL ON DELETE CASCADE | 第一个实体 |
| `entity_b_id` | UUID FK → kg_entities | NOT NULL ON DELETE CASCADE | 第二个实体 |
| `similarity` | FLOAT | NOT NULL | 相似度（0–1） |
| `status` | VARCHAR(20) | NOT NULL DEFAULT `pending` | `pending`、`merged`、`dismissed` |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

**唯一约束：** `(entity_a_id, entity_b_id)`

**索引：** `idx_kg_dedup_agent` 在 `(agent_id, status)` 上

---

### `secure_cli_user_credentials`

按用户存储 CLI 二进制凭证，会覆盖 binary 默认凭证。（migration 032）

| 列 | 类型 | 约束 | 说明 |
|----|------|------|------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `binary_id` | UUID FK → secure_cli_binaries | NOT NULL ON DELETE CASCADE | 父级 binary 配置 |
| `user_id` | VARCHAR(255) | NOT NULL | 凭证所属用户 |
| `encrypted_env` | BYTEA | NOT NULL | AES-256-GCM 加密的 JSON 环境变量映射 |
| `metadata` | JSONB | NOT NULL DEFAULT `{}` | 附加元数据 |
| `tenant_id` | UUID FK → tenants | NOT NULL | 所属租户 |
| `credential_type` | TEXT | NULL | 凭证类型 — `env`、`pat`、`ssh_key`、…；NULL = 旧版 passthrough（迁移 073）|
| `host_scope` | TEXT | NULL | 将凭证绑定到特定主机名（如 `github.com`）；NULL = 无 scope（迁移 073）|
| `created_at` / `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

**唯一约束：** `(binary_id, user_id, tenant_id)`

**索引：** `idx_scuc_tenant` 在 `(tenant_id)` 上，`idx_scuc_binary` 在 `(binary_id)` 上

> Migration 032 同时为 `channel_contacts` 添加 `contact_type VARCHAR(20) NOT NULL DEFAULT 'user'` 以区分用户与群组联系人。

---

### `secure_cli_agent_grants`

secure CLI binary 的 per-agent 访问授权。将"哪些 agent 可以使用某个 binary"与 binary 凭证定义分离。每条授权可覆盖单独的设置——`NULL` 字段继承 binary 默认值。（迁移 036）

| 列 | 类型 | 约束 | 说明 |
|----|------|------|------|
| `id` | UUID | PK DEFAULT uuid_generate_v7() | UUID v7 |
| `binary_id` | UUID FK → secure_cli_binaries | NOT NULL ON DELETE CASCADE | 父级 binary 配置 |
| `agent_id` | UUID FK → agents | NOT NULL ON DELETE CASCADE | 被授权访问的 agent |
| `deny_args` | JSONB | NULL = 使用 binary 默认值 | 针对此 agent 的禁止参数模式覆盖 |
| `deny_verbose` | JSONB | NULL = 使用 binary 默认值 | 针对此 agent 覆盖会导致命令被拒绝的详细标志模式 |
| `timeout_seconds` | INTEGER | NULL = 使用 binary 默认值 | 针对此 agent 的进程超时覆盖 |
| `tips` | TEXT | NULL = 使用 binary 默认值 | 针对此 agent 注入 TOOLS.md 的提示覆盖 |
| `enabled` | BOOLEAN | NOT NULL DEFAULT true | 此授权是否有效 |
| `encrypted_env` | BYTEA | | 此授权专属的 AES-256-GCM 加密 JSON env map 覆盖；NULL = 使用 binary 级别的 env（迁移 058）|
| `tenant_id` | UUID FK → tenants | NOT NULL | 所属租户 |
| `created_at` / `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT now() | |

**唯一约束：** `(binary_id, agent_id, tenant_id)` — 每个租户每个 binary 每个 agent 一条授权。

**索引：** `idx_scag_binary` 在 `(binary_id)` 上，`idx_scag_agent` 在 `(agent_id)` 上，`idx_scag_tenant` 在 `(tenant_id)` 上

---

### `episodic_summaries`

第 2 层记忆：按 agent/user 存储的压缩 session 摘要，支持全文搜索和向量相似度搜索。（migration 037；`search_vector`、`promoted_at` 列在 migration 040–041 中添加）

| 列 | 类型 | 约束 | 说明 |
|----|------|------|------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `tenant_id` | UUID FK → tenants | NOT NULL | 所属租户 |
| `agent_id` | UUID FK → agents | NOT NULL ON DELETE CASCADE | 所属 agent |
| `user_id` | VARCHAR(255) | NOT NULL DEFAULT `''` | 用户范围 |
| `session_key` | TEXT | NOT NULL | 来源 session key |
| `summary` | TEXT | NOT NULL | 压缩的 session 摘要 |
| `l0_abstract` | TEXT | NOT NULL DEFAULT `''` | 单行摘要 |
| `key_topics` | TEXT[] | DEFAULT `{}` | 提取的主题标签 |
| `embedding` | vector(1536) | | 摘要的语义 embedding |
| `source_type` | TEXT | NOT NULL DEFAULT `session` | 来源类型 |
| `source_id` | TEXT | | 来源标识符（用于去重） |
| `turn_count` | INT | NOT NULL DEFAULT 0 | 被摘要 session 的轮次数 |
| `token_count` | INT | NOT NULL DEFAULT 0 | 被摘要 session 的 token 数 |
| `search_vector` | tsvector GENERATED | STORED | `summary + key_topics` 的 FTS（migration 040） |
| `promoted_at` | TIMESTAMPTZ | | NULL = 尚未提升至长期记忆（migration 041） |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |
| `expires_at` | TIMESTAMPTZ | | 可选 TTL |

**索引：** `(agent_id, user_id)`，`tenant_id`，唯一 `(agent_id, user_id, source_id) WHERE source_id IS NOT NULL`，`search_vector` 上的 GIN，`embedding WHERE embedding IS NOT NULL` 上的 HNSW cosine，`expires_at`（partial），`(agent_id, user_id, created_at) WHERE promoted_at IS NULL`

---

### `agent_evolution_metrics`

自我进化第 1 阶段：按 session 收集的原始指标观测。（migration 037）

| 列 | 类型 | 约束 | 说明 |
|----|------|------|------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `tenant_id` | UUID FK → tenants | NOT NULL | |
| `agent_id` | UUID FK → agents | NOT NULL ON DELETE CASCADE | |
| `session_key` | TEXT | NOT NULL | 来源 session |
| `metric_type` | TEXT | NOT NULL | 指标类别 |
| `metric_key` | TEXT | NOT NULL | 具体指标名称 |
| `value` | JSONB | NOT NULL | 指标值 |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

**索引：** `(agent_id, metric_type)`，`created_at`，`tenant_id`

---

### `agent_evolution_suggestions`

自我进化第 2 阶段：基于指标提出的行为变更建议，待审核。（migration 037）

| 列 | 类型 | 约束 | 说明 |
|----|------|------|------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `tenant_id` | UUID FK → tenants | NOT NULL | |
| `agent_id` | UUID FK → agents | NOT NULL ON DELETE CASCADE | |
| `suggestion_type` | TEXT | NOT NULL | `threshold`、`tool_order` 或 `skill_add` |
| `suggestion` | TEXT | NOT NULL | 提议的变更 |
| `rationale` | TEXT | NOT NULL | 建议原因 |
| `parameters` | JSONB | | 可选结构化参数 |
| `status` | TEXT | NOT NULL DEFAULT `pending` | `pending`、`approved`、`rejected`、`applied`、`rolled_back` |
| `reviewed_by` | TEXT | | 审核者 ID |
| `reviewed_at` | TIMESTAMPTZ | | 审核时间 |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

**索引：** `(agent_id, status)`，`tenant_id`

> **Migration 037 还修改：** `kg_entities` 和 `kg_relations` 添加 `valid_from` 和 `valid_until` TIMESTAMPTZ 列支持时间有效性窗口。
>
> **Migration 037 还将** 12 个 agent 配置字段从 `other_config` JSONB 提升为独立的 `agents` 列：`emoji`、`agent_description`、`thinking_level`、`max_tokens`、`self_evolve`、`skill_evolve`、`skill_nudge_interval`、`reasoning_config`、`workspace_sharing`、`chatgpt_oauth_routing`、`shell_deny_groups`、`kg_dedup_config`。

---

### `vault_documents`

Knowledge Vault 文档注册表。文件系统存储内容；数据库存储路径、哈希、embedding 和链接。（migration 038；`summary` 列在 migration 042 添加；`team_id`、`custom_scope` 在 migration 043 添加；`chat_id` 在 migration 056 添加）

| 列 | 类型 | 约束 | 说明 |
|----|------|------|------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `tenant_id` | UUID FK → tenants | NOT NULL ON DELETE CASCADE | |
| `agent_id` | UUID FK → agents | NULL ON DELETE SET NULL | 所属 agent；团队范围或租户共享文件时可为 NULL（migration 046） |
| `scope` | TEXT | NOT NULL DEFAULT `personal` | `personal`、`team` 或自定义 |
| `path` | TEXT | NOT NULL | vault 内的逻辑文件路径 |
| `title` | TEXT | NOT NULL DEFAULT `''` | 文档标题 |
| `doc_type` | TEXT | NOT NULL DEFAULT `note` | `context`、`memory`、`note`、`skill`、`episodic`、`media` 或 `document` |
| `content_hash` | TEXT | NOT NULL DEFAULT `''` | 文件内容的 SHA-256 |
| `embedding` | vector(1536) | | 语义 embedding |
| `summary` | TEXT | NOT NULL DEFAULT `''` | LLM 生成的摘要（migration 042） |
| `metadata` | JSONB | DEFAULT `{}` | 额外元数据 |
| `team_id` | UUID FK → agent_teams (nullable) | ON DELETE SET NULL | 团队范围；NULL = 个人（migration 043） |
| `custom_scope` | VARCHAR(255) | | 未来扩展（migration 043） |
| `chat_id` | TEXT | NULL | Isolated-team chat 范围隔离——将 vault 文档限定到特定 chat；NULL = 不按 chat 限定范围（migration 056） |
| `tsv` | tsvector GENERATED | STORED | `title + path + summary` 的 FTS（migration 042 重建） |
| `created_at` / `updated_at` | TIMESTAMPTZ | DEFAULT NOW() | |

**唯一：** `(agent_id, COALESCE(team_id, '00000000-0000-0000-0000-000000000000'), scope, path)`（migration 043 替换原有唯一约束）

**索引：** `tenant_id`，`(agent_id, scope)`，`(agent_id, doc_type)`，`content_hash`，`embedding` 上的 HNSW cosine（m=16, ef=64），`tsv` 上的 GIN，`team_id`（partial non-null），`idx_vault_docs_agent_scope` 在 `(agent_id, scope) WHERE agent_id IS NOT NULL` 上（migration 046），`idx_vault_docs_basename` 在 `(tenant_id, path_basename)` 上（migration 047），`idx_vault_docs_path_prefix` 在 `(tenant_id, path text_pattern_ops)` 上（migration 049 — 快速 `LIKE 'prefix%'` 查询），`idx_vault_docs_team_chat` 在 `(team_id, chat_id) WHERE team_id IS NOT NULL` 上（migration 056）

> **触发器：**
> - `trg_vault_docs_team_null_scope` — 当 `team_id` 被设为 NULL（团队被删除）时，`scope` 自动重置为 `'personal'`。
> - `trg_vault_docs_agent_null_scope` — 当 `agent_id` 被设为 NULL（agent 被删除）且未设置团队时，`scope` 重置为 `'shared'`（migration 046）。

> **约束（migration 055）：** `vault_documents_scope_consistency` CHECK（NOT VALID）强制 scope/ownership 一致性：
> ```sql
> CHECK (
>     (scope = 'personal' AND agent_id IS NOT NULL AND team_id IS NULL) OR
>     (scope = 'team'     AND team_id  IS NOT NULL AND agent_id IS NULL) OR
>     (scope = 'shared'   AND agent_id IS NULL     AND team_id  IS NULL) OR
>     scope = 'custom'
> ) NOT VALID
> ```
> 以 `NOT VALID` 方式添加，以避免升级期间锁定表。审计完历史数据后运行 `ALTER TABLE vault_documents VALIDATE CONSTRAINT vault_documents_scope_consistency;`。

---

### `vault_links`

vault 文档之间的双向 wikilink 样式连接。（migration 038；`custom_scope` 在 migration 043 添加；`metadata` 在 migration 048 添加）

| 列 | 类型 | 约束 | 说明 |
|----|------|------|------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `from_doc_id` | UUID FK → vault_documents | NOT NULL ON DELETE CASCADE | 源文档 |
| `to_doc_id` | UUID FK → vault_documents | NOT NULL ON DELETE CASCADE | 目标文档 |
| `link_type` | TEXT | NOT NULL DEFAULT `wikilink` | `wikilink`、`reference`、`depends_on`、`extends`、`related`、`supersedes`、`contradicts`、`task_attachment`、`delegation_attachment` |
| `context` | TEXT | NOT NULL DEFAULT `''` | 链接周围的上下文文本 |
| `custom_scope` | VARCHAR(255) | | 未来扩展（migration 043） |
| `metadata` | JSONB | NOT NULL DEFAULT `{}` | 来自 enrichment pipeline 的元数据（migration 048） |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() | |

**唯一：** `(from_doc_id, to_doc_id, link_type)`

---

### `vault_versions`

文档版本历史——在 migration 038 中为 v3.1 创建的 schema（空占位符）。（migration 038；`custom_scope` 在 migration 043 添加）

| 列 | 类型 | 说明 |
|----|------|------|
| `id` | UUID PK | |
| `doc_id` | UUID FK → vault_documents ON DELETE CASCADE | |
| `version` | INT DEFAULT 1 | 版本号 |
| `content` | TEXT DEFAULT `''` | 快照内容 |
| `changed_by` | TEXT DEFAULT `''` | 变更执行者 |
| `custom_scope` | VARCHAR(255) | 未来扩展（migration 043） |
| `created_at` | TIMESTAMPTZ | |

**唯一：** `(doc_id, version)`

---

### `subagent_tasks`

持久化 subagent 任务生命周期，用于审计追踪、成本归因和重启恢复。（migration 034；`custom_scope` 在 migration 043 添加）

| 列 | 类型 | 约束 | 说明 |
|----|------|------|------|
| `id` | UUID | PK | UUID v7 |
| `tenant_id` | UUID FK → tenants | NOT NULL ON DELETE CASCADE | 所属租户 |
| `parent_agent_key` | VARCHAR(255) | NOT NULL | 创建该任务的 agent key |
| `session_key` | VARCHAR(500) | | 任务所属的 session |
| `subject` | VARCHAR(255) | NOT NULL | 任务简短标题 |
| `description` | TEXT | NOT NULL | 任务完整描述 |
| `status` | VARCHAR(20) | NOT NULL DEFAULT `running` | `running`、`completed`、`failed`、`cancelled` |
| `result` | TEXT | | 任务结果文本 |
| `depth` | INT | NOT NULL DEFAULT 1 | 从根 agent 起的嵌套深度 |
| `model` | VARCHAR(255) | | 使用的 LLM 模型 |
| `provider` | VARCHAR(255) | | 使用的 LLM provider |
| `iterations` | INT | NOT NULL DEFAULT 0 | 工具循环迭代次数 |
| `input_tokens` | BIGINT | NOT NULL DEFAULT 0 | 输入 token 数 |
| `output_tokens` | BIGINT | NOT NULL DEFAULT 0 | 输出 token 数 |
| `origin_channel` | VARCHAR(50) | | 触发根任务的 channel |
| `origin_chat_id` | VARCHAR(255) | | 原始消息的 chat ID |
| `origin_peer_kind` | VARCHAR(20) | | peer 类型（`direct` 或 `group`） |
| `origin_user_id` | VARCHAR(255) | | 触发根任务的用户 |
| `spawned_by` | UUID | | 父级 `subagent_tasks` 行的 ID（自引用） |
| `completed_at` | TIMESTAMPTZ | | 任务完成时间 |
| `archived_at` | TIMESTAMPTZ | | 任务归档时间 |
| `metadata` | JSONB | NOT NULL DEFAULT `{}` | 附加元数据 |
| `created_at` / `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

**索引：**
- `idx_subagent_tasks_parent_status` 在 `(tenant_id, parent_agent_key, status)` 上——主任务列表查询
- `idx_subagent_tasks_session` 在 `(session_key)` 上 WHERE `session_key IS NOT NULL`——按 session 查询
- `idx_subagent_tasks_created` 在 `(tenant_id, created_at DESC)` 上——时间序审计与清理
- `idx_subagent_tasks_metadata_gin` GIN 在 `(metadata)` 上——灵活元数据查询
- `idx_subagent_tasks_archive` 在 `(status, completed_at)` 上 WHERE `status IN ('completed', 'failed', 'cancelled') AND archived_at IS NULL`——待归档候选

---

---

### `hooks`（前身为 `agent_hooks`）

事件驱动的 hook 定义。全局 scope 的 hook 使用 `MasterTenantID` 作为 `tenant_id`。在 migration 054 中从 `agent_hooks` 重命名。（migrations 052–054）

| 列 | 类型 | 约束 | 说明 |
|----|------|------|------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `tenant_id` | UUID | NOT NULL DEFAULT MasterTenantID | 所属租户；全局 scope hook 使用 master UUID |
| `scope` | VARCHAR(8) | NOT NULL CHECK (`global`, `tenant`, `agent`) | Hook 范围 |
| `event` | VARCHAR(32) | NOT NULL | `session_start`、`user_prompt_submit`、`pre_tool_use`、`post_tool_use`、`stop`、`subagent_start` 或 `subagent_stop` |
| `handler_type` | VARCHAR(16) | NOT NULL CHECK (`command`, `http`, `prompt`, `script`) | Handler 类型（migration 053 添加 `script`） |
| `config` | JSONB | NOT NULL DEFAULT `{}` | Handler 特定选项（命令路径、HTTP URL、prompt 模板、脚本源码） |
| `name` | VARCHAR(255) | | 用户可见的标签（migration 054） |
| `matcher` | VARCHAR(256) | | hook 触发前对 `tool_name` 应用的可选正则表达式 |
| `if_expr` | TEXT | | 对 `tool_input` 求值的可选 CEL 表达式 |
| `timeout_ms` | INT | NOT NULL DEFAULT 5000 | Hook 执行超时时间 |
| `on_timeout` | VARCHAR(8) | NOT NULL DEFAULT `block` CHECK (`block`, `allow`) | 超时行为 |
| `priority` | INT | NOT NULL DEFAULT 0 | 值越高优先级越高 |
| `enabled` | BOOL | NOT NULL DEFAULT true | |
| `version` | INT | NOT NULL DEFAULT 1 | 乐观锁版本计数器 |
| `source` | VARCHAR(16) | NOT NULL DEFAULT `ui` CHECK (`ui`, `api`, `seed`, `builtin`) | Hook 来源（migration 053 添加 `builtin`） |
| `metadata` | JSONB | NOT NULL DEFAULT `{}` | 仅 UI 字段（tags、notes、lastTestedAt、createdByUsername） |
| `created_by` | UUID | | 创建者用户 ID |
| `created_at` / `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

**索引：** `idx_hooks_lookup` 在 `(tenant_id, event) WHERE enabled = TRUE` 上（ResolveForEvent 热路径）

> **Migration 054 说明：** `agent_id` 列已删除。每个 hook 的 agent 分配现在通过 `hook_agents` 关联表管理。该表也在此迁移中从 `agent_hooks` 重命名为 `hooks`。按 scope 的唯一索引（`uq_hooks_global`、`uq_hooks_tenant`、`uq_hooks_agent`）已在 migration 053 中删除。

---

### `hook_agents`

N:M 关联表，将 hook 与 agent 关联。替代 `hooks` 上原有的 1:N `agent_id` FK。在 migration 054 中创建并填充数据。

| 列 | 类型 | 约束 | 说明 |
|----|------|------|------|
| `hook_id` | UUID FK → hooks | NOT NULL ON DELETE CASCADE | |
| `agent_id` | UUID FK → agents | NOT NULL ON DELETE CASCADE | |

**主键：** `(hook_id, agent_id)`

**索引：** `idx_hook_agents_agent` 在 `(agent_id)` 上

---

### `hook_executions`

Hook 执行的追加专用审计日志。父 hook 被删除时 `hook_id` 设为 NULL，以保留审计记录。（migration 052）

| 列 | 类型 | 约束 | 说明 |
|----|------|------|------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `hook_id` | UUID FK → hooks | ON DELETE SET NULL | 父 hook；hook 被删除时为 NULL |
| `session_id` | VARCHAR(500) | | 触发来源 session |
| `event` | VARCHAR(32) | NOT NULL | 触发 hook 的事件 |
| `input_hash` | CHAR(64) | | canonical（tool_name + 排序后 args）的 SHA-256 |
| `decision` | VARCHAR(16) | NOT NULL CHECK (`allow`, `block`, `error`, `timeout`) | Hook 执行结果 |
| `duration_ms` | INT | NOT NULL DEFAULT 0 | 执行耗时 |
| `retry` | INT | NOT NULL DEFAULT 0 | 重试次数 |
| `dedup_key` | VARCHAR(128) | | 防止 (hook_id, event_id) 的重复行 |
| `error` | VARCHAR(256) | | 错误信息（截断至 256 字符） |
| `error_detail` | BYTEA | | AES-256-GCM 加密的完整错误（可 GDPR 清除） |
| `metadata` | JSONB | NOT NULL DEFAULT `{}` | 可扩展执行上下文（matcher_matched、cel_eval_result、stdout_len、http_status、prompt_model、prompt_tokens、trace_id） |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

**索引：** `idx_hook_executions_session` 在 `(session_id, created_at)` 上；唯一索引 `uq_hook_executions_dedup` 在 `(dedup_key) WHERE dedup_key IS NOT NULL` 上

---

### `tenant_hook_budget`

按租户的月度 prompt-handler token/成本预算。每个租户一行，跟踪月度支出与上限。（migration 052）

| 列 | 类型 | 约束 | 说明 |
|----|------|------|------|
| `tenant_id` | UUID | PK | 所属租户 |
| `month_start` | DATE | NOT NULL | 跟踪月份的第一天 |
| `budget_total` | BIGINT | NOT NULL DEFAULT 0 | 月度上限（provider 定义的单位） |
| `remaining` | BIGINT | NOT NULL DEFAULT 0 | 剩余单位；原子递减 |
| `last_warned_at` | TIMESTAMPTZ | | 上次阈值警告时间戳 |
| `metadata` | JSONB | NOT NULL DEFAULT `{}` | 告警阈值、覆盖标志、备注 |
| `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

---

---

### `webhooks`

入站 webhook 注册表。外部调用者使用 webhook 的密钥或 HMAC 签名进行认证，以调用 `POST /v1/webhooks/llm`（运行 agent）或 `POST /v1/webhooks/message`（发送 channel 消息）。只有异步调用的可选回调由 GoClaw 向外发出。密钥通过 `GOCLAW_ENCRYPTION_KEY` 以 AES-256-GCM 加密存储。（迁移 059、061）

| 列 | 类型 | 约束 | 说明 |
|----|------|------|------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `tenant_id` | UUID | NOT NULL | 所属租户；所有查询均按租户过滤 |
| `agent_id` | UUID FK → agents | ON DELETE SET NULL | 绑定的 agent；NULL = 租户级 webhook |
| `name` | TEXT | NOT NULL | 可读标签 |
| `kind` | TEXT | NOT NULL CHECK (`llm`, `message`) | webhook 可调用的端点 |
| `secret_prefix` | TEXT | | raw secret 前几个字符，用于显示 |
| `secret_hash` | TEXT | NOT NULL | raw secret 的 SHA-256 十六进制；用于 bearer token 查找 |
| `encrypted_secret` | TEXT | NOT NULL DEFAULT `''` | 通过 `GOCLAW_ENCRYPTION_KEY` AES-256-GCM 加密的 raw secret；用于 HMAC 签名（迁移 061）|
| `scopes` | TEXT[] | NOT NULL DEFAULT `{}` | 允许的操作范围 |
| `channel_id` | UUID | | `message` 类型绑定的 channel 实例 |
| `rate_limit_per_min` | INT | NOT NULL DEFAULT 60 | 每个 webhook 的入站速率上限 |
| `ip_allowlist` | TEXT[] | NOT NULL DEFAULT `{}` | 允许的调用方 IP；空 = 允许所有 |
| `require_hmac` | BOOLEAN | NOT NULL DEFAULT false | 拒绝无有效 HMAC 签名的请求 |
| `localhost_only` | BOOLEAN | NOT NULL DEFAULT false | 限制仅接受 loopback 调用 |
| `revoked` | BOOLEAN | NOT NULL DEFAULT false | 软禁用，不删除 |
| `created_by` | TEXT | | 创建者用户 ID |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |
| `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |
| `last_used_at` | TIMESTAMPTZ | | 最近一次成功调用时间 |

**索引：** `idx_webhooks_tenant` 在 `(tenant_id)` 上，`idx_webhooks_tenant_agent` 在 `(tenant_id, agent_id)` 上，唯一 `uq_webhooks_secret` 在 `(secret_hash) WHERE revoked = false` 上

---

### `webhook_calls`

webhook 调用的投递日志，含重试状态和乐观并发锁。实际上为 append-only。（迁移 059、060）

| 列 | 类型 | 约束 | 说明 |
|----|------|------|------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `tenant_id` | UUID | NOT NULL | 所属租户 |
| `webhook_id` | UUID FK → webhooks | NOT NULL ON DELETE CASCADE | 父 webhook |
| `agent_id` | UUID | | 处理本次调用的 agent |
| `idempotency_key` | TEXT | | 调用方提供的去重键 |
| `mode` | TEXT | NOT NULL CHECK (`sync`, `async`) | 投递模式 |
| `callback_url` | TEXT | | 异步结果投递 URL |
| `status` | TEXT | NOT NULL DEFAULT `queued` CHECK (`queued`, `running`, `done`, `failed`, `dead`) | 投递状态 |
| `attempts` | INT | NOT NULL DEFAULT 0 | 重试次数 |
| `delivery_id` | UUID | NOT NULL DEFAULT gen_random_uuid() | 唯一投递标识符 |
| `lease_token` | TEXT | | 乐观并发 CAS token；由 ClaimNext 设置，stale reclaim 时清空（迁移 060）|
| `next_attempt_at` | TIMESTAMPTZ | | 下次重试时间 |
| `started_at` | TIMESTAMPTZ | | 开始处理时间 |
| `request_payload` | JSONB | | 入站请求体 |
| `response` | JSONB | | agent 响应体 |
| `last_error` | TEXT | | 最近一次投递错误 |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |
| `completed_at` | TIMESTAMPTZ | | 投递完成时间 |

**索引：** `idx_webhook_calls_tenant_created` 在 `(tenant_id, created_at DESC)` 上，`idx_webhook_calls_status_attempt` 在 `(status, next_attempt_at)` 上，唯一 `uq_webhook_calls_idempotency` 在 `(webhook_id, idempotency_key) WHERE idempotency_key IS NOT NULL` 上

---

### `workstations`

SSH 远程执行目标。Schema 也接受 `docker` 行，但目前没有可用的 Docker backend，因此在其上执行的命令会失败。每个 workstation 定义一个后端连接；agent 通过 `workstation_exec` 工具使用。凭证加密存储。（迁移 062）

| 列 | 类型 | 约束 | 说明 |
|----|------|------|------|
| `id` | UUID | PK | |
| `workstation_key` | VARCHAR(100) | NOT NULL | Slug 标识符 |
| `tenant_id` | UUID FK → tenants | NOT NULL ON DELETE CASCADE | 所属租户 |
| `name` | VARCHAR(255) | NOT NULL | 显示名称 |
| `backend_type` | VARCHAR(20) | NOT NULL CHECK (`ssh`, `docker`) | 后端类型 |
| `metadata` | BYTEA | NOT NULL | AES-256-GCM 加密的连接元数据（host、port、credentials）|
| `default_cwd` | VARCHAR(500) | NOT NULL DEFAULT `''` | 默认工作目录 |
| `default_env` | BYTEA | NOT NULL | AES-256-GCM 加密的默认环境变量 |
| `active` | BOOLEAN | NOT NULL DEFAULT TRUE | workstation 是否可用 |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |
| `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |
| `created_by` | VARCHAR(255) | NOT NULL DEFAULT `''` | 创建者用户 ID |

**唯一约束：** `(tenant_id, workstation_key)`

**索引：** `idx_workstations_tenant_active` 在 `(tenant_id, active) WHERE active = TRUE` 上

> 迁移 062 还创建了 **`agent_workstation_links`** — 将 agent 与 workstation 关联的 N:M 关联表，在租户范围内有效。PK：`(agent_id, workstation_id)`。`is_default BOOLEAN` 标记 agent 的首选 workstation。部分唯一索引：`(agent_id) WHERE is_default = TRUE`。

---

### `workstation_permissions`

每个 workstation 允许的 binary 名称（argv[0]）allowlist。默认拒绝：若无已启用的 pattern 匹配，exec 将被拒绝。Pattern 支持 glob 前缀匹配（如 `python*`）。（迁移 063）

| 列 | 类型 | 约束 | 说明 |
|----|------|------|------|
| `id` | UUID | PK | |
| `workstation_id` | UUID FK → workstations | NOT NULL ON DELETE CASCADE | 父 workstation |
| `tenant_id` | UUID FK → tenants | NOT NULL ON DELETE CASCADE | 所属租户 |
| `pattern` | VARCHAR(500) | NOT NULL | 与 argv[0] 匹配的 binary 名称或 glob pattern |
| `enabled` | BOOLEAN | NOT NULL DEFAULT TRUE | 此 allowlist 条目是否有效 |
| `created_by` | VARCHAR(255) | NOT NULL DEFAULT `''` | 创建者用户 ID |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

**唯一约束：** `(workstation_id, pattern)`

**索引：** `idx_workstation_perms_ws` 在 `(workstation_id) WHERE enabled = TRUE` 上，`idx_workstation_perms_tenant` 在 `(tenant_id)` 上

---

### `workstation_activity`

workstation exec 事件（`exec` 和 `deny`）的滚动审计日志。Append-only；每夜清理。存储截断的命令预览（前 200 字符）和 SHA-256 哈希，用于取证。（迁移 064）

| 列 | 类型 | 约束 | 说明 |
|----|------|------|------|
| `id` | UUID | PK | |
| `tenant_id` | UUID FK → tenants | NOT NULL ON DELETE CASCADE | 所属租户 |
| `workstation_id` | UUID FK → workstations | NOT NULL ON DELETE CASCADE | 目标 workstation |
| `agent_id` | VARCHAR(255) | NOT NULL DEFAULT `''` | 触发 exec 的 agent |
| `action` | VARCHAR(20) | NOT NULL | `exec`（允许）或 `deny`（拒绝）|
| `cmd_hash` | VARCHAR(64) | NOT NULL DEFAULT `''` | 完整命令的 SHA-256，用于取证关联 |
| `cmd_preview` | VARCHAR(200) | NOT NULL DEFAULT `''` | 命令前 200 字符（密钥已脱敏）|
| `exit_code` | INTEGER | | 进程退出码；被拒绝的 exec 为 NULL |
| `duration_ms` | INTEGER | | 执行耗时（毫秒）|
| `deny_reason` | VARCHAR(200) | NOT NULL DEFAULT `''` | exec 被拒绝的原因（允许时为空）|
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

**索引：** `idx_ws_activity_ws_time` 在 `(workstation_id, created_at DESC)` 上，`idx_ws_activity_tenant_time` 在 `(tenant_id, created_at DESC)` 上，`idx_ws_activity_retention` 在 `(created_at)` 上（供每夜 pruner 使用）

---

### `bitrix_portals`

按租户存储 Bitrix24 portal 的 OAuth state。多个 Bitrix24 channel 实例（chatbot）可通过 channel 配置中的 portal 引用共享同一条 portal 记录。（迁移 068）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `tenant_id` | UUID FK → tenants | NOT NULL ON DELETE CASCADE | 所属租户 |
| `name` | VARCHAR(100) | NOT NULL | Portal 显示名称（每租户唯一）|
| `domain` | VARCHAR(255) | NOT NULL | Bitrix24 portal 域名 |
| `credentials` | BYTEA | | `{client_id, client_secret}` 的 AES-256-GCM 密文 |
| `state` | BYTEA | | portal state 的 AES-256-GCM 密文（access/refresh token、`member_id`、`app_token`、已注册 bot、媒体目录）|
| `created_at` / `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

**索引：** unique `(tenant_id, name)`；unique `LOWER(TRIM(domain))`（安装/事件回调在确定租户 scope 之前先按域名解析）

---

### `browser_cookies`

用户选定的、用于服务端浏览器上下文的 cookie。值为 AES-256-GCM 密文；cookie 按租户、用户和 agent 隔离，以防止跨主体复用。（迁移 069）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `tenant_id` | UUID FK → tenants | NOT NULL ON DELETE CASCADE | 所属租户 |
| `user_id` | VARCHAR(255) | NOT NULL | 所属用户 |
| `agent_id` | VARCHAR(255) | NOT NULL | 所属 agent |
| `domain` | TEXT | NOT NULL（非空）| Cookie 域名 |
| `name` | TEXT | NOT NULL（非空）| Cookie 名称 |
| `path` | TEXT | NOT NULL DEFAULT `/`（非空）| Cookie 路径 |
| `encrypted_value` | TEXT | NOT NULL | AES-256-GCM 加密的 cookie 值 |
| `secure` | BOOLEAN | NOT NULL DEFAULT FALSE | `Secure` 标志 |
| `http_only` | BOOLEAN | NOT NULL DEFAULT FALSE | `HttpOnly` 标志 |
| `same_site` | VARCHAR(32) | NOT NULL DEFAULT `''` | `SameSite` 属性 |
| `expires_at` | TIMESTAMPTZ | | Cookie 过期时间；NULL = 会话 cookie |
| `source` | VARCHAR(64) | NOT NULL DEFAULT `''` | Cookie 的采集来源 |
| `created_at` / `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT NOW() | |

**索引：** unique `(tenant_id, user_id, agent_id, domain, path, name)`；`(tenant_id, user_id, agent_id, domain)`；`expires_at`

---

### `usage_pricing_catalog`

同步的按模型定价参考，用于计算 token usage 成本。每个 `model_id` 一条记录。（迁移 070）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `model_id` | TEXT | NOT NULL UNIQUE | 模型标识 |
| `canonical_model_id` | TEXT | | 规范模型别名 |
| `raw_pricing` / `raw_model` | JSONB | NOT NULL DEFAULT `{}` | 上游原始定价/模型负载 |
| `input_price`、`output_price`、`cache_read_price`、`cache_write_price`、`reasoning_price`、`request_price`、`image_price`、`web_search_price` | NUMERIC(30,18) | `>= 0` 或 NULL | 单位价格 |
| `synced_at` | TIMESTAMPTZ | NOT NULL DEFAULT now() | 上次同步时间 |
| `created_at` / `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT now() | |

**索引：** `synced_at DESC`

---

### `usage_pricing_overrides`

按租户、按 provider 的价格覆盖，叠加在 catalog 之上。（迁移 070）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `tenant_id` | UUID FK → tenants | NOT NULL ON DELETE CASCADE | 所属租户 |
| `provider_id` | UUID FK → llm_providers | NOT NULL ON DELETE CASCADE | 目标 provider |
| `provider_type` | TEXT | NOT NULL | Provider 类型 |
| `model_id` | TEXT | NOT NULL | 目标模型 |
| `input_price` … `web_search_price` | NUMERIC(30,18) | `>= 0` 或 NULL | 覆盖价格（与 catalog 同一组）|
| `enabled` | BOOLEAN | NOT NULL DEFAULT true | |
| `created_at` / `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT now() | |

**Unique：** `(tenant_id, provider_id, model_id)`

**索引：** `(tenant_id, provider_id, model_id)`（部分索引，`WHERE enabled`）

---

### `usage_cap_policies`

按租户评估的 token/成本上限规则，可选地按 agent、provider、provider 类型或模型限定范围，并在与 UTC 日历对齐的固定时间窗口（小时、天、从周一开始的周，或月）内计算。（迁移 071；`source` 列在迁移 072 添加）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `tenant_id` | UUID FK → tenants | NOT NULL ON DELETE CASCADE | 所属租户 |
| `agent_id` | UUID FK → agents | NULL ON DELETE CASCADE | Agent scope；NULL = 所有 agent |
| `provider_id` | UUID FK → llm_providers | NULL ON DELETE CASCADE | Provider scope |
| `provider_type` | TEXT | | Provider 类型 scope |
| `model_id` | TEXT | | 模型 scope |
| `window_key` | TEXT | NOT NULL CHECK 取值（`hour`、`day`、`week`、`month`）| 上限窗口 |
| `max_tokens` | BIGINT | `>= 0` 或 NULL | Token 上限 |
| `max_cost_micros` | BIGINT | `>= 0` 或 NULL | 成本上限（micro-USD）|
| `enabled` | BOOLEAN | NOT NULL DEFAULT true | |
| `priority` | INTEGER | NOT NULL DEFAULT 100 | priority 越小越先评估 |
| `source` | TEXT | NOT NULL DEFAULT `manual` | `manual` 或 `agent_budget_monthly_cents`（迁移 072）|
| `created_at` / `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT now() | |

**约束：** `max_tokens` / `max_cost_micros` 至少设置一个。

**索引：** `(tenant_id, enabled, agent_id, provider_id, provider_type, model_id)`；unique `(tenant_id, agent_id)` 部分索引 `WHERE source = 'agent_budget_monthly_cents'`（每个 agent 一条由 budget 派生的 policy，迁移 072）

---

### `usage_cap_counters`

每个 policy 的按窗口累加器（已用 + 已预留）。（迁移 071）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `policy_id` | UUID FK → usage_cap_policies | NOT NULL ON DELETE CASCADE | 父 policy |
| `window_start` / `window_end` | TIMESTAMPTZ | NOT NULL | 窗口边界 |
| `used_tokens` / `reserved_tokens` | BIGINT | NOT NULL DEFAULT 0 | Token 使用量 |
| `used_cost_micros` / `reserved_cost_micros` | BIGINT | NOT NULL DEFAULT 0 | 成本（micro-USD）|
| `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT now() | |

**PK：** `(policy_id, window_start)`

---

### `usage_cap_reservations`

在请求完成前持有容量的进行中预留，随后与 actual 对账。（迁移 071）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `reservation_key` | TEXT | NOT NULL | 调用方提供的幂等 key |
| `policy_id` | UUID FK → usage_cap_policies | NOT NULL ON DELETE CASCADE | 父 policy |
| `window_start` | TIMESTAMPTZ | NOT NULL | 预留窗口 |
| `reserved_tokens` / `reserved_cost_micros` | BIGINT | NOT NULL DEFAULT 0 | 预留量 |
| `actual_tokens` / `actual_cost_micros` | BIGINT | NOT NULL DEFAULT 0 | 已对账 actual |
| `status` | TEXT | NOT NULL DEFAULT `reserved` | 预留状态 |
| `metadata` | JSONB | NOT NULL DEFAULT `{}` | |
| `created_at` / `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT now() | |

**Unique：** `(reservation_key, policy_id)`

**索引：** `reservation_key`

---

### `usage_cap_events`

记录被阻止的调用以及因 provider 豁免而跳过的调用及其原因的审计日志。被允许的调用不会记录在此。（迁移 071）

| 列 | 类型 | 约束 | 说明 |
|--------|------|-------------|-------------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `tenant_id` | UUID FK → tenants | NOT NULL ON DELETE CASCADE | 所属租户 |
| `policy_id` | UUID FK → usage_cap_policies | NULL ON DELETE SET NULL | 产生该决策的 policy |
| `reservation_key` | TEXT | | 相关预留（如有）|
| `decision` | TEXT | NOT NULL | `block` 或 `skip` |
| `reason` | TEXT | | 可读原因 |
| `estimated_tokens` / `estimated_cost_micros` | BIGINT | NOT NULL DEFAULT 0 | 预飞估算 |
| `actual_tokens` / `actual_cost_micros` | BIGINT | NOT NULL DEFAULT 0 | 最终 actual |
| `metadata` | JSONB | NOT NULL DEFAULT `{}` | |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT now() | |

**索引：** `(tenant_id, created_at DESC)`

---

### `run_timeline_items`

按 run 排序的 item 时间线（消息、工具调用等），用于回放归档的 run。（迁移 074）

| 列 | 类型 | 约束 | 描述 |
|--------|------|-------------|-------------|
| `id` | UUID | PK DEFAULT uuid_generate_v7() | |
| `tenant_id` | UUID FK → tenants | NOT NULL ON DELETE CASCADE | 所属租户 |
| `run_id` | TEXT | NOT NULL | run 标识符 |
| `session_key` | VARCHAR(500) | NOT NULL | 此 run 所属的 session |
| `agent_id` | UUID FK → agents | ON DELETE SET NULL | 产生该 run 的 agent |
| `user_id` | VARCHAR(255) | | user 范围 |
| `channel` | VARCHAR(50) | | channel |
| `chat_id` | VARCHAR(255) | | chat ID |
| `seq` | INT | NOT NULL | run 内排序 |
| `item_type` | VARCHAR(40) | NOT NULL | item 类型（message、tool call 等） |
| `status` | VARCHAR(40) | | item 状态 |
| `title` | TEXT | | item 标题 |
| `preview` | TEXT | | 简短预览 |
| `content` | TEXT | NOT NULL DEFAULT '' | item 完整内容 |
| `tool_name` | VARCHAR(255) | | 工具名称（如适用） |
| `tool_call_id` | VARCHAR(255) | | tool call ID |
| `trace_id` | UUID FK → traces | ON DELETE SET NULL | 关联 trace |
| `span_id` | UUID FK → spans | ON DELETE SET NULL | 关联 span |
| `metadata` | JSONB | NOT NULL DEFAULT `{}` | |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT now() | |

**唯一：** `(tenant_id, run_id, seq)`
**索引：** `(tenant_id, run_id, seq)`；`(tenant_id, session_key, created_at DESC)`；`(tenant_id, trace_id) WHERE trace_id IS NOT NULL`

---

### Channel context capabilities

按 channel-instance 限定范围的 MCP 与 secure-CLI 授权及加密凭据。四张表共用一个 scope 模型：`scope_type VARCHAR(32)` + `scope_key VARCHAR(255) DEFAULT ''`，让一个授权可作用于整个 channel-instance，或收窄到某个具体 scope（例如某个 chat 或 user）。（迁移 075）

**`mcp_context_grants`** — 为某个 channel-instance scope 启用一个 MCP server。

| 列 | 类型 | 约束 | 描述 |
|--------|------|-------------|-------------|
| `id` | UUID | PK DEFAULT uuid_generate_v7() | |
| `tenant_id` | UUID FK → tenants | NOT NULL ON DELETE CASCADE | |
| `channel_instance_id` | UUID FK → channel_instances | NOT NULL ON DELETE CASCADE | |
| `scope_type` | VARCHAR(32) | NOT NULL | scope 类型 |
| `scope_key` | VARCHAR(255) | NOT NULL DEFAULT '' | scope 值 |
| `server_id` | UUID FK → mcp_servers | NOT NULL ON DELETE CASCADE | 被授权的 MCP server |
| `enabled` | BOOLEAN | NOT NULL DEFAULT true | |
| `tool_allow` / `tool_deny` / `config_overrides` | JSONB | | 按 scope 的工具过滤与覆盖 |
| `granted_by` | VARCHAR(255) | NOT NULL | 授权的执行者 |
| `created_at` / `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT now() | |

**唯一：** `(tenant_id, channel_instance_id, scope_type, scope_key, server_id)` · **索引：** scope、`server_id`

**`mcp_context_credentials`** — 限定范围的 MCP server 的加密凭据。与上表相同的 scope key，外加 `api_key TEXT`、`headers BYTEA`、`env BYTEA`、`created_by VARCHAR(255) NOT NULL`、时间戳。相同的唯一键和索引。

**`secure_cli_context_grants`** — 为某个 channel-instance scope 启用一个 secure-CLI binary。相同的 scope key，外加 `binary_id UUID FK → secure_cli_binaries ON DELETE CASCADE`、`deny_args`/`deny_verbose JSONB`、`timeout_seconds INTEGER`、`tips TEXT`、`encrypted_env BYTEA`、`enabled BOOLEAN NOT NULL DEFAULT true`、`granted_by VARCHAR(255) NOT NULL`、时间戳。**唯一：** `(tenant_id, channel_instance_id, scope_type, scope_key, binary_id)` · **索引：** scope、`binary_id`。

**`secure_cli_context_credentials`** — 限定范围的 secure-CLI binary 的加密凭据。相同的 scope key，外加 `binary_id`、`encrypted_env BYTEA NOT NULL`、`metadata JSONB NOT NULL DEFAULT '{}'`、`credential_type TEXT`、`host_scope TEXT`、`created_by VARCHAR(255) NOT NULL`、时间戳。与 grants 表相同的唯一键和索引。

---

### Channel memory extraction

从 channel 历史被动、按计划地提取持久记忆。不存储任何原始消息内容——仅存储待审核的摘要。（迁移 076）

**`channel_memory_extraction_runs`** — 对 channel 历史的一个切片进行一次提取。

| 列 | 类型 | 约束 | 描述 |
|--------|------|-------------|-------------|
| `id` | UUID | PK | |
| `tenant_id` | UUID FK → tenants | NOT NULL ON DELETE CASCADE | |
| `channel_instance_id` | UUID FK → channel_instances | NOT NULL ON DELETE CASCADE | |
| `channel_name` | VARCHAR(255) | NOT NULL | |
| `agent_id` | UUID FK → agents | NOT NULL ON DELETE CASCADE | |
| `user_id` | VARCHAR(255) | NOT NULL DEFAULT '' | |
| `history_key` | VARCHAR(255) | NOT NULL | 历史 bucket key |
| `trigger` | VARCHAR(32) | NOT NULL DEFAULT 'scheduled' | 触发该 run 的来源 |
| `status` | VARCHAR(32) | NOT NULL DEFAULT 'pending' | run 状态 |
| `source_start_id` / `source_end_id` | VARCHAR(255) | NOT NULL DEFAULT '' | 源消息范围 |
| `source_start_at` / `source_end_at` | TIMESTAMPTZ | | 源时间范围 |
| `message_count` / `redaction_count` / `item_count` | INTEGER | NOT NULL DEFAULT 0 | 计数器 |
| `redaction_types` | JSONB | NOT NULL DEFAULT `[]` | 已应用的脱敏类别 |
| `error_message` | TEXT | NOT NULL DEFAULT '' | |
| `started_at` / `completed_at` | TIMESTAMPTZ | | |
| `created_at` / `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT now() | |

**唯一：** `(tenant_id, channel_instance_id, history_key, source_start_id, source_end_id)` · **索引：** channel、status

**`channel_memory_extraction_items`** — 候选记忆 item 的审核队列。

| 列 | 类型 | 约束 | 描述 |
|--------|------|-------------|-------------|
| `id` | UUID | PK | |
| `tenant_id` | UUID FK → tenants | NOT NULL ON DELETE CASCADE | |
| `run_id` | UUID FK → channel_memory_extraction_runs | NOT NULL ON DELETE CASCADE | 父 run |
| `channel_instance_id` | UUID FK → channel_instances | NOT NULL ON DELETE CASCADE | |
| `agent_id` | UUID FK → agents | NOT NULL ON DELETE CASCADE | |
| `user_id` | VARCHAR(255) | NOT NULL DEFAULT '' | |
| `item_hash` | VARCHAR(128) | NOT NULL | 去重 hash |
| `item_type` | VARCHAR(64) | NOT NULL | |
| `summary` | TEXT | NOT NULL | 提取的摘要（不含原始内容） |
| `topics` / `entities` | JSONB | NOT NULL DEFAULT `[]` | |
| `confidence` | DOUBLE PRECISION | NOT NULL DEFAULT 0 | |
| `source_id` | VARCHAR(255) | NOT NULL DEFAULT '' | |
| `status` | VARCHAR(32) | NOT NULL DEFAULT 'pending_review' | 审核状态 |
| `approved_by` / `rejected_by` | VARCHAR(255) | NOT NULL DEFAULT '' | 审核执行者 |
| `approved_at` / `rejected_at` / `deleted_at` / `written_at` | TIMESTAMPTZ | | 审核/生命周期时间戳 |
| `episodic_id` | VARCHAR(64) | NOT NULL DEFAULT '' | 已写入的 episodic 记忆 ID |
| `created_at` / `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT now() | |

**唯一：** `(tenant_id, run_id, item_hash)` · **索引：** channel+status、run

---

### `secure_cli_agent_credentials`

secure-CLI binary 的按 agent 带类型凭据，与 `secure_cli_agent_grants` 策略分开存储。运行时解析顺序为 user → context → agent → binary 默认值。（迁移 077）

| 列 | 类型 | 约束 | 描述 |
|--------|------|-------------|-------------|
| `id` | UUID | PK DEFAULT gen_random_uuid() | |
| `binary_id` | UUID | NOT NULL | CLI binary（与 `tenant_id` 构成复合 FK） |
| `agent_id` | UUID | NOT NULL | agent（与 `tenant_id` 构成复合 FK） |
| `encrypted_env` | BYTEA | NOT NULL | AES-256-GCM 加密的 env |
| `metadata` | JSONB | NOT NULL DEFAULT `{}` | |
| `tenant_id` | UUID FK → tenants | NOT NULL | 所属租户 |
| `credential_type` | TEXT | NULL | 可选的凭据类型 |
| `host_scope` | TEXT | NULL | 可选的 host scope |
| `created_by` | VARCHAR(255) | NOT NULL DEFAULT '' | |
| `created_at` / `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT now() | |

**唯一：** `(binary_id, agent_id, tenant_id)`
**复合 FK：** `(binary_id, tenant_id)` → `secure_cli_binaries(id, tenant_id)` CASCADE；`(agent_id, tenant_id)` → `agents(id, tenant_id)` CASCADE（由新唯一索引 `idx_secure_cli_binaries_id_tenant` 和 `idx_agents_id_tenant` 支持）
**索引：** tenant、binary、agent

---

### Skill self-evolution

追踪每个现有 skill 随时间的表现，并记录建议的、已应用的改进。区别于 agent 级的 evolution 指标。（迁移 079）

**`skill_evolution_settings`** — 按租户/按 skill 的开关与模式。

| 列 | 类型 | 约束 | 描述 |
|--------|------|-------------|-------------|
| `tenant_id` | UUID FK → tenants | NOT NULL ON DELETE CASCADE | PK 部分 |
| `skill_id` | UUID FK → skills | NOT NULL ON DELETE CASCADE | PK 部分 |
| `enabled` | BOOLEAN | NOT NULL DEFAULT false | |
| `mode` | VARCHAR(32) | NOT NULL DEFAULT 'suggest_only', CHECK in (`suggest_only`, `auto_analyze`) | |
| `last_analyzed_at` | TIMESTAMPTZ | | |
| `created_at` / `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT now() | |

**主键：** `(tenant_id, skill_id)` · **索引：** `skill_id`

**`skill_usage_metrics`** — 每次记录的 skill 调用一行。

| 列 | 类型 | 约束 | 描述 |
|--------|------|-------------|-------------|
| `id` | UUID | PK DEFAULT uuid_generate_v7() | |
| `tenant_id` | UUID FK → tenants | NOT NULL ON DELETE CASCADE | |
| `skill_id` | UUID FK → skills | NOT NULL ON DELETE CASCADE | |
| `skill_slug` | VARCHAR(255) | NOT NULL | |
| `skill_version` | INT | NOT NULL DEFAULT 1 | |
| `agent_id` | UUID FK → agents | ON DELETE SET NULL | |
| `user_id` | VARCHAR(255) | | |
| `session_key` / `trace_id` / `invocation_id` | TEXT | | 关联 |
| `invocation_source` | VARCHAR(32) | NOT NULL DEFAULT 'runtime' | |
| `status` | VARCHAR(32) | NOT NULL DEFAULT 'started', CHECK in (`started`, `succeeded`, `failed`, `abandoned`) | |
| `failure_reason` | TEXT | | |
| `tool_calls_count` | INT | NOT NULL DEFAULT 0 | |
| `duration_ms` | BIGINT | NOT NULL DEFAULT 0 | |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT now() | |

**索引：** `(skill_id, created_at DESC)`；`(tenant_id, created_at DESC)`；`(skill_id, status, created_at DESC)`；`invocation_id` 上的 partial

**`skill_improvement_suggestions`** — 带证据的建议补丁。

| 列 | 类型 | 约束 | 描述 |
|--------|------|-------------|-------------|
| `id` | UUID | PK DEFAULT uuid_generate_v7() | |
| `tenant_id` | UUID FK → tenants | NOT NULL ON DELETE CASCADE | |
| `skill_id` | UUID FK → skills | NOT NULL ON DELETE CASCADE | |
| `skill_slug` | VARCHAR(255) | NOT NULL | |
| `suggestion_type` | VARCHAR(64) | NOT NULL | |
| `status` | VARCHAR(32) | NOT NULL DEFAULT 'pending', CHECK in (`pending`, `approved`, `rejected`, `applied`) | |
| `reason` | TEXT | NOT NULL DEFAULT '' | |
| `evidence` / `draft_patch` | JSONB | NOT NULL DEFAULT `{}` | 支持证据 + 建议补丁 |
| `target_file` | TEXT | NOT NULL DEFAULT '' | |
| `created_by_actor_type` / `created_by_actor_id` | VARCHAR | NOT NULL DEFAULT '' | |
| `reviewed_by_actor_type` / `reviewed_by_actor_id` | VARCHAR | NOT NULL DEFAULT '' | |
| `reviewed_at` | TIMESTAMPTZ | | |
| `applied_version` | INT | | 若已应用则产生的版本 |
| `created_at` / `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT now() | |

**索引：** `(skill_id, status, created_at DESC)`；`(tenant_id, created_at DESC)`

**`skill_versions`** — 已应用变更的不可变版本记录。`id UUID PK`、`tenant_id`/`skill_id` FK CASCADE、`version INT NOT NULL`、`content_hash VARCHAR(64)`、`changed_files JSONB`、created-by 执行者列、`created_from_suggestion_id UUID FK → skill_improvement_suggestions ON DELETE SET NULL`、`created_at`。**唯一：** `(skill_id, version)` · **索引：** `(tenant_id, skill_id, version DESC)`。迁移为每个现有未删除的 skill 回填一行。

---

### Usage event analytics

原始的逐事件分析，加上预聚合的小时级 rollup，支撑 usage 分析 dashboard。区别于 `usage_snapshots`（迁移 016）以及 `usage_cap_*` / `usage_pricing_*` 系列。（迁移 080）

**`usage_events`** — 每个计费/可度量事件一行。

| 列 | 类型 | 约束 | 描述 |
|--------|------|-------------|-------------|
| `id` | UUID | PK | |
| `tenant_id` | UUID FK → tenants | NOT NULL | |
| `event_time` / `bucket_hour` | TIMESTAMPTZ | NOT NULL | 事件时间和小时 bucket |
| `event_type` / `resource_type` / `resource_name` | TEXT | NOT NULL | 事件维度 |
| `resource_id` / `source` | TEXT | NOT NULL DEFAULT '' | |
| `agent_id` | UUID FK → agents | ON DELETE SET NULL | |
| `team_id` | UUID | | |
| `trace_id` | UUID FK → traces | ON DELETE SET NULL | |
| `span_id` | UUID FK → spans | ON DELETE SET NULL | |
| `run_id` / `session_key` / `channel` / `provider` / `model` / `status` | TEXT | NOT NULL DEFAULT '' | |
| `input_tokens` / `output_tokens` / `total_tokens` | BIGINT | NOT NULL DEFAULT 0 | |
| `cost_usd` | DOUBLE PRECISION | NOT NULL DEFAULT 0 | |
| `duration_ms` / `call_count` / `error_count` | INTEGER | NOT NULL DEFAULT 0 / 1 / 0 | |
| `metadata` | JSONB | | |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT now() | |

**索引：** tenant+time；tenant+resource+time；tenant+type+time；tenant+agent+time；partial tenant+channel+time `WHERE channel != ''`；**unique partial** `(trace_id, span_id, event_type, source) WHERE trace_id IS NOT NULL AND span_id IS NOT NULL`（幂等摄取）

**`usage_event_rollups`** — 在相同维度（`bucket_hour`、`event_type`、`resource_type`、`resource_name`、`source`、`agent_id`、`channel`、`provider`、`model`、`status`）上预聚合的小时级 rollup，count/token/cost 求和。在完整维度元组上使用 `COALESCE(agent_id, '00000000-0000-0000-0000-000000000000')` 设置 **唯一** 约束。**索引：** `(tenant_id, bucket_hour DESC)`；`(tenant_id, resource_type, resource_name, bucket_hour DESC)`。

---

## 下一步

- [环境变量](/env-vars) — `GOCLAW_POSTGRES_DSN` 和 `GOCLAW_ENCRYPTION_KEY`
- [配置参考](/config-reference) — 数据库配置与 `config.json` 的对应关系
- [词汇表](/glossary) — Session、Compaction、Lane 等核心术语

<!-- goclaw-source: fabe86b3 | 更新: 2026-06-29 -->
