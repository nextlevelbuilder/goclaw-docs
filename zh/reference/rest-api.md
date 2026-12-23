> 翻译自 [English version](/rest-api)

# REST API

> agent 管理、provider、skill、traces 等所有 `/v1` HTTP 端点。

## 概览

> **需要完整索引？** 查看 [API 端点目录](api-endpoints-catalog.md) — 自动生成的全部 REST 端点列表。

GoClaw 的 HTTP API 与 WebSocket gateway 共用同一端口。除少数公开端点（`/health`、`/v1/edition`、`/v1/openapi.json`、`/docs`）和 webhook 接收端点外，请求需要在 `Authorization` 头中提供 `Bearer` token：gateway token（`GOCLAW_GATEWAY_TOKEN`）或 [API key](/api-keys-rbac)。

交互式文档：`/docs`（Swagger UI）· 原始规范：`/v1/openapi.json`

**Base URL：** `http://<host>:<port>`

**认证头：**
```
Authorization: Bearer YOUR_GATEWAY_TOKEN
```

**用户身份头**（可选，用于按用户范围隔离）：
```
X-GoClaw-User-Id: user123
```

下文部分端点需要 **system owner**。调用这些端点时，请使用 gateway token，并在 `X-GoClaw-User-Id` 头中发送 `gateway.owner_ids` 中列出的用户 ID。参见 [API Keys 与 RBAC](/api-keys-rbac#概述)。

### 通用请求头

| 请求头 | 用途 |
|--------|---------|
| `Authorization` | Bearer token |
| `X-GoClaw-User-Id` | 多租户上下文的外部用户 ID |
| `X-GoClaw-Agent-Id` | 范围操作的 agent 标识符 |
| `X-GoClaw-Tenant-Id` | 租户范围——UUID 或 slug |
| `Accept-Language` | 国际化错误消息的语言（`en`、`vi`、`zh`）|

**输入验证：** 所有字符串输入均经过净化——ILIKE 查询中 SQL 特殊字符会被转义，请求体限制为 1 MB，agent/provider/tool 名称通过白名单模式（`[a-zA-Z0-9_-]`）验证。

---

## 聊天补全

OpenAI 兼容的聊天 API，用于以编程方式访问 agent。只有 `messages` 中最后一条 `user` 消息会传递给 agent；请求中的 system 消息和之前的轮次会被忽略。对话历史来自 agent 的 session。

### `POST /v1/chat/completions`

```bash
curl -X POST http://localhost:18790/v1/chat/completions \
  -H "Authorization: Bearer TOKEN" \
  -H "X-GoClaw-User-Id: user123" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "goclaw:agent-id-or-key",
    "messages": [{"role": "user", "content": "Hello"}],
    "stream": false
  }'
```

**响应**（非流式）：

```json
{
  "id": "chatcmpl-...",
  "object": "chat.completion",
  "choices": [{
    "index": 0,
    "message": {"role": "assistant", "content": "..."},
    "finish_reason": "stop"
  }],
  "usage": {"prompt_tokens": 10, "completion_tokens": 20, "total_tokens": 30}
}
```

设置 `"stream": true` 可获取以 `data: [DONE]` 结尾的 SSE 数据块。完整答案会在 run 结束后作为一个内容块发送，而不是逐 token 发送。

`X-GoClaw-User-Id` 也决定 Chat Completions 的 session identity。解析到相同用户 ID 和 agent 的请求会复用一个稳定 session，从而在多次调用之间保留对话上下文。如果无法解析用户身份（未提供该请求头，且 API key 也未绑定 owner），请求会被拒绝并返回 `400`。

---

## OpenResponses 协议

### `POST /v1/responses`

基于响应的替代协议。接受相同的认证方式，返回结构化响应对象。它不能直接替代 OpenAI Responses API：

- 请求体接受 `model`、`messages`（必填；没有 `input` 字段）和 `stream`。只有最后一条 `user` 消息会传递给 agent。
- 设置 `"stream": true` 时，会发出 GoClaw 自有的 SSE 事件：`response.started`、一个包含完整答案的 `response.delta`，然后是 `response.done`。
- 每次调用都会启动新 session。

---

## 会话（Sessions）

通过 HTTP 进行只读的会话发现与分支，适用于无法保持 WebSocket 连接的自动化场景。非管理员调用方仅能看到自己的会话（按 `X-GoClaw-User-Id` 匹配）；管理员和 gateway-owner 令牌可看到所有会话。

> 完整的会话生命周期（preview、patch、delete、reset、compact）通过 [WebSocket RPC](/websocket-protocol#sessions) 提供。这些 HTTP 路由用于发现、分支和增量读取历史。

### `GET /v1/sessions`

分页列出会话。

```bash
curl "http://localhost:18790/v1/sessions?agent_id=AGENT_UUID&limit=20&offset=0" \
  -H "Authorization: Bearer TOKEN" \
  -H "X-GoClaw-User-Id: user123"
```

**查询参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `agent_id` | string | 按 agent 过滤（别名：`agentId`） |
| `channel` | string | 按 channel 过滤 |
| `limit` | integer | 每页数量（默认 20） |
| `offset` | integer | 页偏移（默认 0） |

**响应：** `{ "sessions": [...], "total": N, "limit": 20, "offset": 0 }`

### `POST /v1/chat/sessions/{key}/branch`

从已有会话分支出一个新会话，复制消息到指定索引。路径段 `{key}` 是**源**会话键；分支复用相同的 agent 键。

```bash
curl -X POST http://localhost:18790/v1/chat/sessions/{key}/branch \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "up_to_index": 8,
    "new_session_key": "",
    "label": "what-if branch",
    "metadata": {}
  }'
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `up_to_index` | integer | 必填。将消息 `[0, up_to_index)` 复制到分支 |
| `new_session_key` | string | 可选。必须与源使用相同的 agent 键。省略时自动生成 |
| `label` | string | 可选的分支标签（供人阅读） |
| `metadata` | object | 可选的字符串键值元数据 |

**响应**（`201 Created`）：

```json
{
  "ok": true,
  "source_key": "agent:researcher:direct:...",
  "session_key": "agent:researcher:branch:direct:...",
  "copied_messages": 8,
  "total_messages": 20,
  "label": "what-if branch"
}
```

若目标键已存在返回 `409`，若 `up_to_index` 越界返回 `400`。

### `GET /v1/chat/sessions/{key}/history/follow`

基于游标的增量历史读取 — 轮询新消息而无需重新获取整个对话记录。返回消息中的文件和媒体引用会被签名。

**查询参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `cursor` | integer | 起始读取索引（默认 0） |
| `limit` | integer | 返回消息数上限（默认 50，最大 200） |

**响应：**

```json
{
  "session_key": "agent:researcher:direct:...",
  "cursor": 0,
  "next_cursor": 50,
  "total": 120,
  "messages": [ ... ],
  "reset": false,
  "updated": "2026-06-07T08:00:00Z"
}
```

将 `next_cursor` 作为下一次的 `cursor` 继续读取。`reset: true`（且 `messages` 为空数组）表示游标已超出当前历史长度 — 从 `0` 重新开始。

---

## Agent

agent 管理的 CRUD 操作。多租户上下文需要 `X-GoClaw-User-Id` 头。

### `GET /v1/agents`

列出所有 agent。

```bash
curl http://localhost:18790/v1/agents \
  -H "Authorization: Bearer TOKEN"
```

### `POST /v1/agents`

创建新 agent。

```bash
curl -X POST http://localhost:18790/v1/agents \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_key": "researcher",
    "display_name": "Research Assistant",
    "agent_type": "predefined",
    "provider": "anthropic",
    "model": "claude-sonnet-4-5-20250929",
    "context_window": 200000,
    "max_tool_iterations": 20,
    "workspace": "~/.goclaw/workspace-researcher"
  }'
```

新建的 agent 始终为 `predefined`：发送 `"agent_type": "open"` 同样会创建 `predefined` agent。

### `GET /v1/agents/{id}`

按 ID 获取单个 agent。

### `PUT /v1/agents/{id}`

更新 agent。只需发送要修改的字段。

### `DELETE /v1/agents/{id}`

删除 agent。

### `POST /v1/agents/{id}/regenerate`

使用 LLM 重新生成 agent context 文件。请求体必须包含 `prompt`，描述你想要的更改：

```json
{ "prompt": "Make the tone more formal" }
```

任务在后台运行，同时返回 `202 Accepted` 与 `{"ok": "true", "status": "summoning"}`。缺少 `prompt` 时返回 `400`。

### `POST /v1/agents/{id}/resummon`

为 predefined agent 重新触发基于 LLM 的 summoning。

### `POST /v1/agents/{id}/cancel-summon`

强制中止卡住的 summoning 进程。将处于 `summoning` 状态的 agent 转换为 `summon_failed`，以便重新配置或重新触发。如果 agent 不在 `summoning` 状态，返回 `409`。

### `POST /v1/agents/sync-workspace`

将当前租户的所有 agent 更新为使用新的 workspace 根目录。需要 **admin 角色**。

```json
{ "workspace": "~/goclaw-workspaces" }
```

`workspace` 为必填项，且不能包含 `..`。GoClaw 会展开 `~`，然后将每个 agent 的 workspace 设置为 `{展开后的 workspace}/{agent_key}`。已使用正确路径的 agent 会被跳过；单个 agent 的更新失败也会被跳过，不计入结果。

**响应**（`200 OK`）：

```json
{ "ok": true, "updated": 4 }
```

无效 JSON、空 `workspace` 或包含 `..` 的路径会返回 `400`。

### Agent 共享

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/agents/{id}/shares` | 列出 agent 的共享记录 |
| `POST` | `/v1/agents/{id}/shares` | 与用户共享 agent |
| `DELETE` | `/v1/agents/{id}/shares/{userID}` | 撤销共享 |

### Predefined Agent 实例

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/agents/{id}/instances` | 列出用户实例 |
| `GET` | `/v1/agents/{id}/instances/{userID}/files` | 列出用户 context 文件，包括文件内容 |
| `PUT` | `/v1/agents/{id}/instances/{userID}/files/{fileName}` | 更新用户的 `USER.md`（管理员）。其他任何文件名都返回 `400` |
| `PATCH` | `/v1/agents/{id}/instances/{userID}/metadata` | 更新实例元数据 |
| `GET` | `/v1/agents/{id}/system-prompt-preview` | 预览已渲染的 system prompt（管理员）|

> 如需读取文件内容，请调用 `GET /v1/agents/{id}/instances/{userID}/files`：`files` 中的每个条目都包含 `content`。不存在单文件 GET 的实例文件端点。

### Agent 导出 / 导入

以 tar.gz 归档格式导出和导入 agent 配置及数据，支持按 section 选择性导出。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/agents/{id}/export/preview` | 预览各 section 数量（不生成归档）|
| `GET` | `/v1/agents/{id}/export` | 直接下载 agent 归档（tar.gz）|
| `GET` | `/v1/agents/{id}/export/download/{token}` | 通过短效 token 下载已准备好的归档（5 分钟有效）|
| `POST` | `/v1/agents/import` | 将归档导入为**新 agent**（multipart 字段 `file`）|
| `POST` | `/v1/agents/import/preview` | 解析归档并返回 manifest，不执行导入 |
| `POST` | `/v1/agents/{id}/import` | 将归档数据**合并**到已有 agent |

导入和导入预览需要 **system owner**。合并导入需要该 agent 的 owner 或 system owner。

**导出查询参数：**

| 参数 | 类型 | 说明 |
|-------|------|-------------|
| `sections` | string | 逗号分隔的 section 列表，默认 `config,context_files`。可选：`config`、`context_files`、`memory`、`knowledge_graph`、`cron`、`user_profiles`、`user_overrides`、`workspace`、`team`、`episodic`、`evolution`、`vault` |
| `stream` | `bool` | 为 `true` 时以 SSE 流式推送进度，最后发送含 `download_url` 的 `complete` 事件 |

**导入响应**（`201 Created`）：

```json
{
  "agent_id": "uuid",
  "agent_key": "researcher",
  "context_files": 3,
  "memory_docs": 12,
  "kg_entities": 50,
  "kg_relations": 30
}
```

> Cron 作业始终以**禁用**状态导入。同名作业将被跳过。归档大小上限：500 MB。

---

### `GET /v1/agents/{id}/codex-pool-activity`

返回使用 [Codex OAuth pool](/provider-codex) 的 agent 的路由活动和每账户健康状态。要求 agent 的 provider 为 `chatgpt_oauth` 类型并已配置 pool。

**认证：** 需要 Bearer token。请求用户必须有权访问该 agent。

**查询参数：**

| 参数 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------------|
| `limit` | integer | `18` | 返回的最近请求数（最大 50）|

**响应中 `strategy` 的取值：**

| 取值 | 说明 |
|------|------|
| `round_robin` | 均匀轮询分发 |
| `priority_order` | 按配置顺序优先选择 provider（默认） |

> **重大变更（客户端影响）：** Codex 账号池 API 响应中，对于原本返回 `primary_first` / `manual` 的相同路由配置，现已改为返回 `priority_order`。请求体仍接受旧值以保持向后兼容。请更新所有按字面比较 strategy 字符串的客户端代码。

**响应：**

```json
{
  "strategy": "priority_order",
  "pool_providers": ["openai-codex", "codex-work"],
  "stats_sample_size": 24,
  "provider_counts": [
    {
      "provider_name": "openai-codex",
      "request_count": 14,
      "direct_selection_count": 10,
      "failover_serve_count": 4,
      "success_count": 13,
      "failure_count": 1,
      "consecutive_failures": 0,
      "success_rate": 92,
      "health_score": 88,
      "health_state": "healthy",
      "last_used_at": "2026-03-27T08:00:00Z"
    }
  ],
  "recent_requests": [
    {
      "span_id": "uuid",
      "trace_id": "uuid",
      "started_at": "2026-03-27T08:00:00Z",
      "status": "success",
      "duration_ms": 1240,
      "provider_name": "openai-codex",
      "selected_provider": "openai-codex",
      "model": "gpt-5.4",
      "attempt_count": 1,
      "used_failover": false
    }
  ]
}
```

如果 agent 未使用 `chatgpt_oauth` provider 或未配置 pool，则 `pool_providers` 为空数组，`provider_counts`/`recent_requests` 也为空。

追踪存储不可用时返回 `503`。

---

### 唤醒（外部触发）

```
POST /v1/agents/{id}/wake
```

```json
{
  "message": "Process new data",
  "session_key": "optional-session",
  "user_id": "optional-user",
  "metadata": {}
}
```

响应：`{content, run_id, usage?}`。由编排工具（n8n、Paperclip）用于从外部触发 agent 运行。

---

## Provider

### `GET /v1/providers`

列出所有 LLM provider。

### `POST /v1/providers`

创建 LLM provider。

```bash
curl -X POST http://localhost:18790/v1/providers \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-openrouter",
    "display_name": "OpenRouter",
    "provider_type": "openai_compat",
    "api_base": "https://openrouter.ai/api/v1",
    "api_key": "sk-or-...",
    "enabled": true
  }'
```

**支持的类型：** `anthropic_native`、`openai_compat`、`chatgpt_oauth`、`gemini_native`、`openrouter`、`groq`、`deepseek`、`mistral`、`xai`、`minimax_native`、`cohere`、`perplexity`、`dashscope`、`bailian`、`claude_cli`、`yescale`、`zai`、`zai_coding`、`ollama`、`ollama_cloud`、`acp`、`novita`、`byteplus`、`byteplus_coding`、`vertex`、`kimi_coding`。其他任何值都返回 `400`。

### `GET /v1/providers/{id}`

按 ID 获取 provider。

### `PUT /v1/providers/{id}`

更新 provider。

### `DELETE /v1/providers/{id}`

删除 provider。

### `GET /v1/providers/{id}/models`

列出该 provider 可用的模型（代理到上游 API）。

### `POST /v1/providers/{id}/verify`

验证 provider 连通性或指定模型。请求体为可选（`requestBody.required: false`）。

**Ping mode** — 省略 body（或发送 `{}`）。若 provider 已在 gateway 中注册，返回 `{"valid": true}`。不发起任何网络调用，因此无法发现错误的 URL 或 API key；如需测试连接，请传入 `model`。

```bash
curl -X POST http://localhost:18790/v1/providers/{id}/verify \
  -H "Authorization: Bearer TOKEN"
```

**Chat-verify mode** — 包含 `model` 字段，对指定 model alias 执行实际 chat completion。

```bash
curl -X POST http://localhost:18790/v1/providers/{id}/verify \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"model": "anthropic/claude-sonnet-4"}'
```

**响应格式** — 成功返回 `{"valid": true}`，失败返回 `{"valid": false, "error": "<msg>"}`。旧格式 `{success, models}` 已废弃。

### `POST /v1/providers/{id}/verify-embedding`

验证 provider 的 embedding 模型连通性。

### `POST /v1/providers/{id}/reconnect`

重新建立 provider 的内存连接 — 将其从运行时注册表注销，再从已保存的配置重新注册。在修改凭证后或 provider 从在线注册表中掉线时使用。**不**执行 verify；如需验证请单独调用 `/verify`。

```bash
curl -X POST http://localhost:18790/v1/providers/{id}/reconnect \
  -H "Authorization: Bearer TOKEN"
```

请求体可选。发送 `{"verify": true}` 将被拒绝并返回 `400` — reconnect 与 verify 是两个独立操作。

**响应：**

```json
{
  "status": "reconnected",
  "provider": { "id": "uuid", "name": "my-openrouter", "...": "..." },
  "registry_updated": true,
  "cache_invalidated": true
}
```

`status` 为 `reconnected`（已在内存中重新注册）、`not_registered`（已启用但注册失败）或 `disabled`（provider 已禁用）。会发出 `cache.invalidate` 事件，使已连接的 agent 获取该变更。

### `GET /v1/providers/{id}/codex-pool-activity`

返回 provider 级别的 Codex OAuth pool 路由活动（另见上方 agent 级别端点）。

### `GET /v1/embedding/status`

检查 embedding 是否已配置并在各 provider 中可用。

### `GET /v1/providers/claude-cli/auth-status`

检查 Claude CLI 认证状态（全局，非按 provider）。

---

## Skill

### `GET /v1/skills`

列出所有 skill。

### `POST /v1/skills/upload`

以 `.zip` 文件上传 skill。默认大小上限为 20 MB；可设置 `skills.max_upload_size_mb` 进行更改（1–500）。

```bash
curl -X POST http://localhost:18790/v1/skills/upload \
  -H "Authorization: Bearer TOKEN" \
  -F "file=@my-skill.zip"
```

### `GET /v1/skills/{id}`

获取 skill 元数据。

### `PUT /v1/skills/{id}`

更新 skill 元数据。

### `DELETE /v1/skills/{id}`

删除 skill。

### `POST /v1/skills/{id}/toggle`

切换 skill 启用/禁用状态。

### `PUT /v1/skills/{id}/tenant-config`

为 skill 设置租户级覆盖（如为当前租户启用/禁用）。仅管理员。

### `DELETE /v1/skills/{id}/tenant-config`

移除租户级覆盖（恢复默认值）。仅管理员。

### Skills 导出 / 导入

以 tar.gz 归档格式导出和导入自定义 skill。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/skills/export/preview` | 预览导出数量 |
| `GET` | `/v1/skills/export` | 直接下载 skills 归档（tar.gz）|
| `POST` | `/v1/skills/import` | 导入 skills 归档（multipart 字段 `file`）|

**导出查询参数：**

| 参数 | 类型 | 说明 |
|-------|------|-------------|
| `stream` | `bool` | 为 `true` 时以 SSE 流式推送进度，最后发送含 `download_url` 的 `complete` 事件 |
| `format` | string | 归档格式 — `tar.gz`（默认）、`tgz`（gzip tar 的别名）或 `zip`。ZIP 仅用于导出/下载；导入仍要求 skills bundle 格式 |
| `id` | string | 按 ID 选择单个 skill。重复该参数可选择多个 |
| `ids` | string | 以逗号分隔的列表选择多个 skill ID |
| `include_system` | `bool` | 未选择任何 ID 进行完整导出时，包含 system skill |

> `GET /v1/skills/export` 同时支持**直接下载**（在响应中流式传输归档）和 SSE token 流（`stream=true` → `download_url`）。不指定 `id`/`ids` 时，导出保持向后兼容，默认包含租户的自定义 skill。

**归档格式**（`skills-YYYYMMDD.tar.gz`）：

```
skills/{slug}/metadata.json   — skill 元数据（name、slug、visibility、tags）
skills/{slug}/SKILL.md        — skill 文件内容
skills/{slug}/grants.jsonl    — agent grant（agent_key + pinned version）
```

**导入响应**（`201 Created`）：

```json
{
  "skills_imported": 3,
  "skills_skipped": 1,
  "grants_applied": 5
}
```

> 若 slug 在该租户中已存在则跳过（不覆盖）。Grant 通过 `agent_key` 引用 agent，未匹配的 key 将被静默跳过。

---

### Skill 授权

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/skills/{id}/grants/agent` | 列出 skill 的 agent 授权（admin+）|
| `POST` | `/v1/skills/{id}/grants/agent` | 向 agent 授权 skill（body 支持 `can_manage` 标志，migration 66）|
| `DELETE` | `/v1/skills/{id}/grants/agent/{agentID}` | 撤销 agent 授权 |
| `POST` | `/v1/skills/{id}/grants/user` | 向用户授权 skill |
| `DELETE` | `/v1/skills/{id}/grants/user/{userID}` | 撤销用户授权 |
| `GET` | `/v1/agents/{agentID}/skills` | 列出 agent 可访问的 skill |

### Skill 文件与依赖

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/skills/{id}/versions` | 列出可用版本 |
| `GET` | `/v1/skills/{id}/files` | 列出 skill 中的文件 |
| `GET` | `/v1/skills/{id}/files/{path...}` | 读取文件内容 |
| `POST` | `/v1/skills/rescan-deps` | 重新扫描运行时依赖 |
| `POST` | `/v1/skills/install-deps` | 安装所有缺失依赖 |
| `POST` | `/v1/skills/install-dep` | 安装单个依赖 |
| `GET` | `/v1/skills/runtimes` | 检查运行时可用性 |

---

### Skill 自进化与指标

Skill 可以收集使用指标并提出自身改进建议。自进化按租户限定范围，且**每个 skill 默认关闭**。使用指标仅由受信任的运行时路径写入（如 `use_skill` 工具和 slash-command 激活）——不存在公开的用量写入端点。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/skills/{id}/evolution` | 读取某 skill 的自进化设置 |
| `PATCH` | `/v1/skills/{id}/evolution` | 更新启用状态或 mode（租户管理员）|
| `GET` | `/v1/skills/{id}/metrics` | 聚合使用指标 + 状态计数 |
| `GET` | `/v1/skills/{id}/activity` | 仅管理员的进化活动日志 |
| `GET` | `/v1/skills/{id}/evolution/suggestions` | 列出该 skill 范围内的改进建议 |
| `POST` | `/v1/skills/{id}/evolution/suggestions` | 创建带证据 + 草稿补丁的建议（租户管理员）|
| `POST` | `/v1/skills/{id}/evolution/suggestions/{suggestionID}/approve` | 批准建议（租户管理员）|
| `POST` | `/v1/skills/{id}/evolution/suggestions/{suggestionID}/reject` | 拒绝建议（租户管理员）|
| `POST` | `/v1/skills/{id}/evolution/suggestions/{suggestionID}/apply` | 应用已批准的建议 → 生成新 skill 版本（租户管理员）|

**进化 mode（`PATCH .../evolution`，字段 `mode`）：**

| Mode | 行为 |
|------|----------|
| `suggest_only` | 收集指标并管理建议；不自动打补丁 |
| `auto_analyze` | 为分析自动化保留。**补丁应用始终需要显式批准** |

> Viewer/operator 调用方可读取聚合指标。原始 activity、actor ID、失败证据、草稿补丁和 apply 操作仅限管理员。System skill 不可变更；应用自定义 skill 的建议会写入一个新的版本化目录和一条 `skill_versions` 记录。

### Skill 访问控制与授权（批量）

读取和管理谁可以使用某个 skill。复数形式的 `grants/agents` 和 `grants/users` 路由是 [Skill 授权](#skill-授权)中记录的单数路由的别名。每个 `POST` 为一个 agent 或一个 user 授权。所有路由都需要 **admin 角色**。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/skills/{id}/access` | 读取访问配置（visibility + agent/user 授权）|
| `PATCH` | `/v1/skills/{id}/access` | 更新访问配置（如 `visibility`）|
| `GET` | `/v1/skills/{id}/access/effective` | 指定 `?agent_id=`（UUID，必填）和 `?user_id=` 对该 skill 的有效访问权限 |
| `GET` | `/v1/skills/access/effective` | 指定 `?agent_id=`（UUID，必填）和 `?user_id=` 对所有 skill 的有效访问权限 |
| `GET` | `/v1/skills/{id}/grants/agents` | 列出 agent 授权 |
| `POST` | `/v1/skills/{id}/grants/agents` | 为一个 agent 授予访问权限（`agent_id`、可选 `version`/`pinned_version`、`can_manage`）|
| `DELETE` | `/v1/skills/{id}/grants/agents/{agentID}` | 移除一条 agent 授权 |
| `GET` | `/v1/skills/{id}/grants/users` | 列出 user 授权 |
| `POST` | `/v1/skills/{id}/grants/users` | 为一个 user 授予访问权限（`user_id`）|
| `DELETE` | `/v1/skills/{id}/grants/users/{userID}` | 移除一条 user 授权 |

**有效访问响应**中每个 skill 包含 `accessible`、`reason`、`can_manage` 和可选的 `pinned_version`。

### Skill 依赖

检查并解析某 skill 的运行时依赖。需要 **master scope** 中的 **admin 角色**；其他租户的管理员返回 `403`。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/skills/{id}/dependencies` | 列出该 skill 的依赖及其状态 |
| `POST` | `/v1/skills/{id}/dependencies/scan` | 与 `GET` 路由相同的只读状态 |
| `POST` | `/v1/skills/{id}/dependencies/check` | 与 `GET` 路由相同的只读状态 |
| `POST` | `/v1/skills/{id}/dependencies/install` | 为该 skill 安装缺失依赖 |

---

## 工具

### 直接调用

```
POST /v1/tools/invoke
```

```json
{
  "tool": "web_fetch",
  "action": "fetch",
  "args": {"url": "https://example.com"},
  "dryRun": false,
  "agentId": "optional",
  "channel": "optional",
  "chatId": "optional",
  "peerKind": "direct"
}
```

设置 `"dryRun": true` 可返回工具 schema 而不执行。

### 内置工具

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/tools/builtin` | 列出所有内置工具 |
| `GET` | `/v1/tools/builtin/{name}` | 获取工具定义 |
| `GET` | `/v1/tools/builtin/{name}/tenant-config` | 获取内置工具的租户级配置 |
| `PUT` | `/v1/tools/builtin/{name}` | 更新整个 gateway 的启用状态/设置（管理员，master scope）。其他租户使用 `tenant-config` 路由 |
| `PUT` | `/v1/tools/builtin/{name}/tenant-config` | 设置租户级覆盖（管理员）|
| `DELETE` | `/v1/tools/builtin/{name}/tenant-config` | 移除租户级覆盖（管理员）|

> **注意：** REST API 的自定义工具端点当前未实现。推荐使用 MCP servers 和 skills 作为扩展机制。

---

## 记忆

基于 pgvector 的按 agent 向量记忆。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/memory/documents` | 全局列出所有文档 |
| `GET` | `/v1/agents/{agentID}/memory/documents` | 列出 agent 的文档 |
| `GET` | `/v1/agents/{agentID}/memory/documents/{path...}` | 获取文档详情 |
| `PUT` | `/v1/agents/{agentID}/memory/documents/{path...}` | 写入/更新文档 |
| `DELETE` | `/v1/agents/{agentID}/memory/documents/{path...}` | 删除文档 |
| `GET` | `/v1/agents/{agentID}/memory/chunks` | 列出文档的 chunk |
| `POST` | `/v1/agents/{agentID}/memory/index` | 索引单个文档 |
| `POST` | `/v1/agents/{agentID}/memory/index-all` | 索引所有文档 |
| `POST` | `/v1/agents/{agentID}/memory/search` | 语义搜索 |

如需按用户范围隔离，请传入 `user_id`。`GET` 和 `DELETE` 从查询字符串（`?user_id=`）读取。`PUT`、`index`、`index-all` 和 `search` 从 JSON 请求体读取，并忽略该查询参数。

---

## V3 Agent 能力

> v3 新增。通过 [V3 Feature Flags](#v3-feature-flags) 按 agent 启用。

### Evolution（Agent 进化）

跟踪 tool 使用指标并接收自动改进建议。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/agents/{agentID}/evolution/metrics` | 列出原始或聚合进化指标 |
| `GET` | `/v1/agents/{agentID}/evolution/suggestions` | 列出进化建议 |
| `PATCH` | `/v1/agents/{agentID}/evolution/suggestions/{suggestionID}` | 更新建议状态（`pending` → `approved`/`rejected`/`rolled_back`）。批准的影响见下方说明 |

> **批准会立即应用更改。** 根据建议类型，它会创建一个 skill、更改 agent 的检索阈值，或为整个租户禁用某个 tool。之后该建议的最终状态为 `applied`。

**`GET .../evolution/metrics` 查询参数：** `type`（过滤：`tool`/`retrieval`/`feedback`）、`aggregate`（布尔值）、`since`（ISO 8601）、`limit`

**`GET .../evolution/suggestions` 查询参数：** `status`、`limit`

---

### Episodic Memory（情节记忆）

按用户 session 存储对话摘要，用于长期上下文延续。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/agents/{agentID}/episodic` | 列出情节摘要 |
| `POST` | `/v1/agents/{agentID}/episodic/search` | BM25+向量混合搜索情节摘要 |

**查询参数：** `user_id`、`limit`（默认：20，最大：500）、`offset`

**搜索请求体：** `{ "query": "...", "user_id": "可选", "max_results": 10, "min_score": 0.5 }`

---

### Knowledge Vault（知识库）

持久化文档存储，包含向量嵌入和图谱链接。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/vault/documents` | 列出全系统文档 |
| `GET` | `/v1/vault/documents/{docID}` | 按 ID 获取单个跨 agent vault 文档 |
| `GET` | `/v1/vault/documents/{docID}/links` | 获取出链、反链和目标文档名称 |
| `GET` | `/v1/vault/tree` | 返回 vault 文档结构的层级树视图 |
| `GET` | `/v1/vault/graph` | 返回 vault 文档图谱可视化数据，限当前租户（`limit` 默认 2000 个节点，最大 10000）|
| `POST` | `/v1/vault/enrichment/stop` | 停止当前 agent 的 enrichment worker |
| `GET` | `/v1/agents/{agentID}/vault/documents` | 列出指定 agent 的文档 |
| `GET` | `/v1/agents/{agentID}/vault/documents/{docID}` | 获取单个文档（完整内容）|
| `POST` | `/v1/agents/{agentID}/vault/search` | FTS+向量混合搜索 |
| `GET` | `/v1/agents/{agentID}/vault/documents/{docID}/links` | 获取文档的出链和反链 |

**列表响应格式：** `{ "documents": [...], "total": 42 }`

响应的 document 对象新增 `chat_id` 字段（可为 null 的字符串，v3.11.0 新增）：表示该文档的 chat 范围——`null` 表示不按 chat 限定范围。`GET /v1/vault/documents/{docID}` 返回一个按租户限定范围的 document 对象；对于 team 文档，非 owner 调用方还必须是该 team 的成员。

**Links 响应**（`GET /v1/vault/documents/{docID}/links`）：

```json
{
  "outlinks": [
    {
      "id": "link-uuid",
      "from_doc_id": "source-doc-uuid",
      "to_doc_id": "target-doc-uuid",
      "link_type": "reference",
      "context": "参见部署指南",
      "metadata": {"source": "manual"},
      "created_at": "2026-08-09T10:00:00Z"
    }
  ],
  "backlinks": [
    {
      "from_doc_id": "other-doc-uuid",
      "context": "由运行手册引用",
      "title": "Operations runbook",
      "path": "docs/runbook.md",
      "team_id": "team-uuid"
    }
  ],
  "doc_names": {
    "target-doc-uuid": "Deployment guide"
  }
}
```

`outlinks` 包含完整 link 记录。`backlinks` 包含源文档 metadata（`from_doc_id`、`context`、`title`、`path`，以及可选的 `team_id`）。`doc_names` 将每个出链目标 ID 映射到其 title；没有 title 时回退为路径 basename。无结果时返回空数组；对于非 owner 调用方，backlink 会按目标文档的 team 边界过滤。

**搜索请求体：** `{ "query": "...", "scope": "team", "doc_types": ["note"], "max_results": 10 }`。文档类型包括 `context`、`memory`、`note`、`skill`、`episodic` 和 `media`。

---

### Orchestration（编排）

控制 agent 如何路由请求。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/agents/{agentID}/orchestration` | 获取当前编排模式和目标 |

**mode 取值：** `standalone`（直接处理）、`delegate`（通过 agent link 委托）、`team`（通过团队任务系统路由）

---

### V3 Feature Flags（v3 功能开关）

按 agent 控制 v3 子系统的功能开关。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/agents/{agentID}/v3-flags` | 获取 agent 的所有 v3 标志 |
| `PATCH` | `/v1/agents/{agentID}/v3-flags` | 更新标志（支持部分更新）|

**标志键：** `self_evolution_metrics`、`self_evolution_suggestions`。`v3_pipeline_enabled`、`v3_memory_enabled` 和 `v3_retrieval_enabled` 仍可接受但已弃用：这些子系统始终启用。其他任何键都返回 `400`。

---

## 知识图谱

按 agent 的实体-关系图谱。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/agents/{agentID}/kg/entities` | 列出/搜索实体（BM25）|
| `GET` | `/v1/agents/{agentID}/kg/entities/{entityID}` | 获取实体及其关系 |
| `POST` | `/v1/agents/{agentID}/kg/entities` | 更新插入实体 |
| `DELETE` | `/v1/agents/{agentID}/kg/entities/{entityID}` | 删除实体 |
| `POST` | `/v1/agents/{agentID}/kg/traverse` | 从 `entity_id` 开始遍历图谱（`max_depth` 默认 2，最大 5）|
| `POST` | `/v1/agents/{agentID}/kg/extract` | LLM 驱动的实体提取 |
| `GET` | `/v1/agents/{agentID}/kg/stats` | 知识图谱统计 |
| `GET` | `/v1/agents/{agentID}/kg/graph` | 可视化用完整图谱 |
| `GET` | `/v1/agents/{agentID}/kg/graph/compact` | 精简图谱表示（比完整图谱 payload 更轻量）|
| `POST` | `/v1/agents/{agentID}/kg/dedup/scan` | 扫描重复实体 |
| `GET` | `/v1/agents/{agentID}/kg/dedup` | 列出去重候选项 |
| `POST` | `/v1/agents/{agentID}/kg/merge` | 合并重复实体 |
| `POST` | `/v1/agents/{agentID}/kg/dedup/dismiss` | 忽略去重候选项 |

---

## Trace

### `GET /v1/traces`

列出 LLM traces。

```bash
curl "http://localhost:18790/v1/traces?agent_id=UUID&q=timeout&min_input_tokens=1000&limit=50" \
  -H "Authorization: Bearer TOKEN"
```

**查询参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `agent_id` | UUID | 按 agent 过滤 |
| `user_id` | string | 按用户过滤 |
| `status` | string | 按状态过滤 |
| `channel` | string | 按 channel 过滤 |
| `q` | string | 在 trace/span 字段上进行宽泛的 contains 搜索 |
| `min_input_tokens` / `max_input_tokens` | integer | 按输入 token 范围过滤 |
| `min_output_tokens` / `max_output_tokens` | integer | 按输出 token 范围过滤 |
| `tool_name` | string | 过滤使用了指定 tool 的 trace |
| `min_tool_calls` / `max_tool_calls` | integer | 按 tool 调用次数范围过滤 |
| `limit` | integer | 每页数量 |
| `offset` | integer | 页偏移 |

### `GET /v1/traces/follow`

按单个会话或 agent 范围轮询 trace 更新 — 专为实时"tail"视图设计。需要 `session_key` **或** `agent_id`。非管理员调用方仅限于自己的 trace。

```bash
curl "http://localhost:18790/v1/traces/follow?agent_id=AGENT_UUID&since=2026-06-07T08:00:00Z" \
  -H "Authorization: Bearer TOKEN"
```

**查询参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `session_key` | string | 要跟踪的会话（省略 `agent_id` 时必填） |
| `agent_id` | string | 要跟踪的 agent（省略 `session_key` 时必填） |
| `status` | string | 按状态过滤 |
| `channel` | string | 按 channel 过滤 |
| `since` | RFC 3339 | 仅返回此时间之后变更的 trace |
| `limit` | integer | trace 数上限（默认 50，最大 200） |
| `include_spans` | boolean | 是否包含 span 详情（默认 `false`） |

### `GET /v1/traces/{traceID}`

获取单条 trace 及其所有 span。

### `GET /v1/traces/{traceID}/export`

将 trace 树导出为 gzip 压缩的 JSON。

### `GET /v1/runs/{runID}/timeline`

返回单次运行已持久化的 display-safe 归档时间线 — 与 run/会话时间线面板中呈现的条目相同。Tool 条目仅存储有界的 preview；原始 reasoning 不会被持久化。非管理员调用方仅限于自己的条目。

### 成本

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/costs/summary` | 按 agent/时间范围统计成本 |

---

## 用量与分析

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/usage/timeseries` | 时序用量数据点 |
| `GET` | `/v1/usage/breakdown` | 按 provider/model/channel 分类 |
| `GET` | `/v1/usage/summary` | 含环比对比的摘要 |
| `GET` | `/v1/usage/events/timeseries` | 基于事件的时序（从原始用量事件计算）|
| `GET` | `/v1/usage/events/breakdown` | 基于事件的按 provider/model/channel 分类 |
| `GET` | `/v1/usage/events/summary` | 所请求时间范围内基于事件的摘要 |

**查询参数：** `from`、`to`（RFC 3339）、`agent_id`、`provider`、`model`、`channel`、`group_by`。`from` 和 `to` 为必填；缺少时请求返回 `400`。

`/v1/usage/summary` 是例外：它忽略 `from` 和 `to`，改用 `period`（默认 `24h`，或 `today`、`7d`、`30d`）。

> `/v1/usage/events/*` 变体从原始用量事件存储而非预计算快照计算相同的数据结构 — 适用于获取精确、即时到事件的数据。

---

## 用量上限（Usage Caps）

限制每个时间窗口内 token 用量和成本的支出上限策略，可选择按特定 agent、provider 或 model 限定范围。所有端点都需要**管理员角色**；写操作还需要**租户管理员（tenant-admin）**。被标记为 *managed*（由平台预置）的策略无法编辑或删除（`409`）。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/usage-caps/policies` | 列出当前租户的支出上限策略 |
| `POST` | `/v1/usage-caps/policies` | 创建策略 |
| `PATCH` | `/v1/usage-caps/policies/{id}` | 部分更新（所有字段可选） |
| `DELETE` | `/v1/usage-caps/policies/{id}` | 删除策略（`204`） |
| `GET` | `/v1/usage-caps/utilization` | 各策略的当前用量 |
| `GET` | `/v1/usage-caps/events` | 近期上限事件（限流、超限） |

### `POST /v1/usage-caps/policies`

```bash
curl -X POST http://localhost:18790/v1/usage-caps/policies \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "window": "day",
    "max_tokens": 1000000,
    "max_cost_usd": 25.0,
    "agent_id": null,
    "provider_id": null,
    "priority": 100,
    "enabled": true
  }'
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `window` | string | 重置窗口 — 如 `day`（默认）。必填 |
| `max_tokens` | integer | 每窗口 token 上限（可选） |
| `max_cost_usd` | float | 成本上限（USD，可选；转换为 micros） |
| `max_cost_micros` | integer | 成本上限（微美元）— 优先于 `max_cost_usd`（可选） |
| `agent_id` | UUID | 限定为单个 agent（可选） |
| `provider_id` | UUID | 限定为单个 provider（可选） |
| `provider_type` | string | 限定为某 provider 类型（可选） |
| `model_id` | string | 限定为单个 model（可选） |
| `priority` | integer | 评估优先级，越高越先（默认 100） |
| `enabled` | boolean | 默认 `true` |

返回 `201` 及创建的策略。`PATCH` 接受相同字段，均可选 — 对 `max_tokens` / `max_cost_*` 发送 `null` 以清除上限。

**`GET /v1/usage-caps/events`** 接受 `?limit=`，返回 `{ "events": [...] }`。Utilization 返回 `{ "rows": [...] }`。

---

## 模型定价（Model Pricing）

按模型的定价目录及按租户的覆盖（override），用于计算用量成本。读取端点需要**管理员角色**；写入覆盖需要**租户管理员**；OpenRouter 同步需要**master 范围**。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/model-pricing` | 列出定价目录 |
| `GET` | `/v1/model-pricing/overrides` | 列出租户定价覆盖 |
| `PUT` | `/v1/model-pricing/overrides` | upsert 一条定价覆盖 |
| `DELETE` | `/v1/model-pricing/overrides/{id}` | 移除一条覆盖 |
| `POST` | `/v1/model-pricing/sync-openrouter` | 从 OpenRouter 刷新目录（master 范围） |

**`GET /v1/model-pricing`** 查询参数：`model`（按 model ID 过滤）、`limit`（默认 100）。响应 `{ "models": [...] }`。

**`GET /v1/model-pricing/overrides`** 查询参数：`provider_id`（可选 UUID 过滤）。响应 `{ "overrides": [...] }`。

### `PUT /v1/model-pricing/overrides`

```bash
curl -X PUT http://localhost:18790/v1/model-pricing/overrides \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "provider_id": "PROVIDER_UUID",
    "provider_type": "openai_compat",
    "model_id": "gpt-4o",
    "pricing": { "...": "..." },
    "enabled": true
  }'
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `provider_id` | UUID | 必填 |
| `provider_type` | string | provider 类型 |
| `model_id` | string | 必填 |
| `pricing` | object | 定价字段（输入/输出费率等） |
| `enabled` | boolean | 默认 `true` |

**`POST /v1/model-pricing/sync-openrouter`** 拉取 OpenRouter 目录并 upsert。响应 `{ "count": N }`。若上游拉取失败返回 `502`。

---

## 浏览器 Cookie 同步（Browser Cookie Sync）

存储选定的浏览器 cookie，使服务端浏览器会话（如 browser 工具）能复用已登录状态。所有端点都需要**operator 角色**。Cookie 按租户 + 用户 + agent 限定范围并在静态存储时加密 — 必须设置 `GOCLAW_ENCRYPTION_KEY`，否则 sync 返回 `503`。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `POST` | `/v1/browser/cookies/sync` | 为当前范围 upsert cookie |
| `GET` | `/v1/browser/cookies` | 列出已存储的 cookie 元数据（从不返回值） |
| `DELETE` | `/v1/browser/cookies` | 删除当前范围内已存储的 cookie |

### `POST /v1/browser/cookies/sync`

```bash
curl -X POST http://localhost:18790/v1/browser/cookies/sync \
  -H "Authorization: Bearer TOKEN" \
  -H "X-GoClaw-User-Id: user123" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_id": "AGENT_UUID",
    "source": "chrome-extension",
    "cookies": [
      {
        "domain": "example.com",
        "name": "session",
        "path": "/",
        "value": "abc123",
        "secure": true,
        "httpOnly": true,
        "sameSite": "Lax",
        "expiresAt": "2026-12-31T00:00:00Z"
      }
    ]
  }'
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `agent_id` | string | 必填。agent 范围（别名：`agent`） |
| `source` | string | 来源标签（默认 `chrome-extension`） |
| `cookies` | array | cookie 项。必填、非空、最多 200 项 |

**cookie 项字段：** `domain`（或用 `url` 推导）、`name`、`path`、`value`（≤ 16 KB）、`secure`、`httpOnly`（别名 `http_only`）、`sameSite`（别名 `same_site`），以及 `expiresAt` / `expires_at` / `expirationDate` / `expiration_date` 之一。整个请求体上限为 1 MB。

**响应：** `{ "synced": N }`。

### `GET /v1/browser/cookies`

仅返回 cookie **元数据** — 值从不暴露。查询参数 `agent_id` 为必填（缺少时返回 `400`）。可选查询过滤：`domain`、`name`、`path`。响应 `{ "items": [ { "domain", "name", "path", "secure", "httpOnly", "sameSite", "expiresAt", "source", "updatedAt" } ] }`。

### `DELETE /v1/browser/cookies`

删除当前范围内的 cookie。查询参数与 list 端点相同，包括必填的 `agent_id`。响应 `{ "deleted": N }`。

---

## MCP Server

### `GET /v1/mcp/servers`

列出所有 MCP server 配置。

### `POST /v1/mcp/servers`

注册 MCP server。

```bash
curl -X POST http://localhost:18790/v1/mcp/servers \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "filesystem",
    "transport": "stdio",
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"],
    "enabled": true
  }'
```

传输选项：`"stdio"`、`"sse"`、`"streamable-http"`。

### `GET /v1/mcp/servers/{id}`

获取 MCP server。

### `PUT /v1/mcp/servers/{id}`

更新 MCP server。可更新字段：

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `name` | string | Server 名称。仅限小写字母、数字和连字符（否则返回 `400`）|
| `transport` | string | `"stdio"`、`"sse"`、`"streamable-http"` |
| `command` | string | 运行命令（stdio）|
| `args` | string[] | 命令参数 |
| `url` | string | Server URL（sse/streamable-http）|
| `api_key` | string | Server 的 API key |
| `env` | object | 环境变量 |
| `headers` | object | HTTP 请求头 |
| `enabled` | boolean | 启用/禁用 |
| `tool_prefix` | string | 工具名称前缀 |
| `timeout_sec` | integer | 请求超时（秒）|
| `settings` | object | Server 设置 |

如需让 agent 访问某个 server，请使用 agent 授权，而不是 server 字段。

### `DELETE /v1/mcp/servers/{id}`

删除 MCP server。

### `POST /v1/mcp/servers/test`

保存前测试 MCP server 连通性。

### `POST /v1/mcp/servers/{id}/reconnect`

强制重新连接运行中的 MCP server。

### `GET /v1/mcp/servers/{id}/tools`

列出运行中的 MCP server 发现的工具。

### MCP 授权

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/mcp/servers/{id}/grants` | 列出 server 的授权记录 |
| `POST` | `/v1/mcp/servers/{id}/grants/agent` | 向 agent 授权 server |
| `DELETE` | `/v1/mcp/servers/{id}/grants/agent/{agentID}` | 撤销 agent 授权 |
| `GET` | `/v1/mcp/grants/agent/{agentID}` | 列出 agent 的所有授权 |
| `POST` | `/v1/mcp/servers/{id}/grants/user` | 向用户授权 server |
| `DELETE` | `/v1/mcp/servers/{id}/grants/user/{userID}` | 撤销用户授权 |

### MCP 访问请求

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `POST` | `/v1/mcp/requests` | 提交访问请求 |
| `GET` | `/v1/mcp/requests` | 列出待处理请求 |
| `POST` | `/v1/mcp/requests/{id}/review` | 批准或拒绝请求 |

### MCP 导出 / 导入

以 tar.gz 归档格式导出和导入 MCP server 配置及 agent grant。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/mcp/export/preview` | 预览导出数量（不生成归档）|
| `GET` | `/v1/mcp/export` | 直接下载 MCP 归档（tar.gz）|
| `POST` | `/v1/mcp/import` | 导入 MCP 归档（multipart 字段 `file`）|

### MCP 用户凭证

为需要独立认证的 MCP server 提供按用户凭证存储。请求必须包含已认证的用户上下文。可选的 `?user_id=` 默认指向调用方；若要操作其他用户，需要 system admin 或 tenant admin/owner 权限，且 tenant admin/owner 只能操作同一租户内的用户。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `PUT` | `/v1/mcp/servers/{id}/user-credentials` | 设置或替换用户凭证 |
| `GET` | `/v1/mcp/servers/{id}/user-credentials` | 仅获取凭证存在性 metadata |
| `DELETE` | `/v1/mcp/servers/{id}/user-credentials` | 删除用户凭证 |

**PUT 请求体**（最大 64 KiB）：

```json
{
  "api_key": "secret",
  "headers": {"Authorization": "Bearer secret"},
  "env": {"MCP_TOKEN": "secret"}
}
```

`GET` 绝不会返回凭证值。完整响应 contract 为：

```json
{
  "user_id": "user123",
  "has_credentials": true,
  "has_api_key": true,
  "has_headers": true,
  "has_env": true
}
```

如果不存在凭证记录，四个 `has_*` 字段均为 `false`。`PUT` 返回 `{ "status": "updated" }`；`DELETE` 返回 `{ "status": "deleted" }`。

`PUT` 和 `DELETE` 都会淘汰该用户的 pooled MCP 连接。下一次 MCP 请求会使用新保存的凭证重新连接（删除后则不再使用旧凭证），无需重启 gateway。

**导出查询参数：**

| 参数 | 类型 | 说明 |
|-------|------|-------------|
| `stream` | `bool` | 为 `true` 时以 SSE 流式推送进度，最后发送含 `download_url` 的 `complete` 事件 |

**归档格式**（`mcp-servers-YYYYMMDD.tar.gz`）：

```
servers.jsonl   — MCP server 定义
grants.jsonl    — agent grant（server_name + agent_key）
```

**导入响应**（`201 Created`）：

```json
{
  "servers_imported": 2,
  "servers_skipped": 0,
  "grants_applied": 4
}
```

---

## Channel 实例

### `GET /v1/channels/instances`

列出数据库中的所有 channel 实例。

### `POST /v1/channels/instances`

创建 channel 实例。

```bash
curl -X POST http://localhost:18790/v1/channels/instances \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-telegram-bot",
    "channel_type": "telegram",
    "agent_id": "AGENT_UUID",
    "credentials": { "token": "BOT_TOKEN" },
    "enabled": true
  }'
```

**支持的 channel：** `telegram`、`discord`、`slack`、`whatsapp`、`zalo_oa`、`zalo_personal`、`feishu`、`facebook`、`pancake`、`bitrix24`

### `GET /v1/channels/instances/{id}`

获取 channel 实例。

### `PUT /v1/channels/instances/{id}`

更新 channel 实例。可更新字段：

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `channel_type` | string | Channel 类型 |
| `credentials` | object | Channel 凭证 |
| `agent_id` | string | 绑定的 agent UUID |
| `enabled` | boolean | 启用/禁用 |
| `display_name` | string | 人类可读名称 |
| `config` | object | Channel 专属设置，如 `group_policy` 和 `allow_from` |

### `DELETE /v1/channels/instances/{id}`

删除 channel 实例。

### 群组写入者

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/channels/instances/{id}/writers/groups` | 列出有写入权限的群组 |
| `GET` | `/v1/channels/instances/{id}/writers` | 列出已授权的写入者 |
| `POST` | `/v1/channels/instances/{id}/writers/test` | 测试某用户是否被允许写入某群组（不修改数据） |
| `POST` | `/v1/channels/instances/{id}/writers` | 添加写入者 |
| `DELETE` | `/v1/channels/instances/{id}/writers/{userId}` | 移除写入者 |

**`POST .../writers/test`** — 在持久化前先试运行写入者检查。请求体 `{ "group_id": "...", "user_id": "..." }`（两者均必填）。`group_id` 的格式为 `group:<channel 实例名称>:<chatId>`；其他任何格式或其他实例的名称都会得到 `invalid_group`。始终返回 `200` 并附带评估结果：

```json
{
  "allowed": true,
  "reason": "writer",
  "instance_id": "uuid",
  "agent_id": "uuid",
  "group_id": "group:my-telegram-bot:-100123",
  "user_id": "user123",
  "writer_count": 3
}
```

`reason` 为 `writer`、`not_writer`、`no_writers_configured` 或 `invalid_group` 之一。

### 被动记忆提取（Passive Memory Extraction）

按 channel 实例的被动记忆提取 — 从近期对话中挖掘出进入审核队列的记忆候选项，再将其批准进入情节记忆。读取端点 viewer 可访问；设置与条目状态转换需要**租户管理员（tenant-admin）**。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/channels/instances/{id}/memory-extraction` | 配置 + 最近一次运行 + 待处理数量 + 近期条目 |
| `PUT` | `/v1/channels/instances/{id}/memory-extraction/settings` | 替换归一化后的 `passive_memory` 配置块 |
| `POST` | `/v1/channels/instances/{id}/memory-extraction/run` | 触发一次手动提取运行 |
| `GET` | `/v1/channels/instances/{id}/memory-extraction/items` | 列出审核队列条目（可选 `status` 过滤）|
| `POST` | `/v1/channels/instances/{id}/memory-extraction/items/{itemID}/approve` | 将候选项写入情节记忆 + 发布 KG 事件 |
| `POST` | `/v1/channels/instances/{id}/memory-extraction/items/{itemID}/reject` | 拒绝候选项 |
| `DELETE` | `/v1/channels/instances/{id}/memory-extraction/items/{itemID}` | 删除候选项（及任何关联的情节摘要）|

**`passive_memory` 配置字段：** `enabled`、`review_mode`、`interval_minutes`、`message_cap`、`retention_hours`、`allowed_types`、`exclude_users`、`exclude_patterns`、`min_messages`、`group_only`。默认值：禁用、开启审核模式、仅群组、360 分钟间隔、100 条消息上限、168 小时保留，以及持久类型（people、projects、decisions、todos、preferences、events）。

### 上下文能力管理（Context Capability Administration）

管理某 channel 实例的 per-context（按 scope）工具访问。context 由 `{scopeType}/{scopeKey}` 标识（如某个群组或 DM）。Grant/credential 路由需要 **admin 角色**以及租户管理员权限（system owner，或在该租户中拥有 `owner` 或 `admin` 角色的用户 ID）；list/capabilities 读取 viewer 可访问。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/channels/instances/{id}/contexts` | 列出该实例的 context |
| `GET` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/members` | 列出某 context 的成员 |
| `GET` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/capabilities` | 为该 context 解析出的有效能力 |
| `GET` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/mcp-grants` | 列出 MCP server 授权 |
| `PUT` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/mcp-grants/{serverID}` | 设置一条 MCP 授权 |
| `DELETE` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/mcp-grants/{serverID}` | 移除一条 MCP 授权 |
| `GET` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/mcp-credentials` | 列出 MCP 凭证 |
| `PUT` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/mcp-credentials/{serverID}` | 设置一条 MCP 凭证 |
| `DELETE` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/mcp-credentials/{serverID}` | 移除一条 MCP 凭证 |
| `GET` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/cli-grants` | 列出 CLI 二进制授权 |
| `PUT` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/cli-grants/{binaryID}` | 设置一条 CLI 授权 |
| `DELETE` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/cli-grants/{binaryID}` | 移除一条 CLI 授权 |
| `GET` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/cli-credentials` | 列出 CLI 凭证 |
| `PUT` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/cli-credentials/{binaryID}` | 设置一条 CLI 凭证 |
| `DELETE` | `/v1/channels/instances/{id}/contexts/{scopeType}/{scopeKey}/cli-credentials/{binaryID}` | 移除一条 CLI 凭证 |

---

## 联系人

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/contacts` | 列出联系人（分页）|
| `GET` | `/v1/contacts/resolve` | 按发送者 ID 解析联系人（单个逗号分隔的 `ids=` 值，如 `?ids=123,456`；最多 100 个）|
| `POST` | `/v1/contacts/merge` | 合并重复联系人记录 |
| `POST` | `/v1/contacts/unmerge` | 取消已合并的联系人 |
| `GET` | `/v1/contacts/merged/{tenantUserId}` | 列出租户用户的已合并联系人 |

### 租户用户

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/tenant-users` | 列出租户用户 |
| `GET` | `/v1/users/search` | 跨 channel 搜索用户 |

---

## 团队事件

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/teams/{id}/events` | 列出团队事件（分页）|

### 团队工作区

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `POST` | `/v1/teams/{teamId}/workspace/upload` | 上传文件到团队工作区 |
| `PUT` | `/v1/teams/{teamId}/workspace/move` | 移动/重命名团队工作区中的文件 |

### 团队附件

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/teams/{teamId}/attachments/{attachmentId}/download` | 下载任务附件 |

---

## 团队导出 / 导入

以 tar.gz 归档格式导出和导入完整团队（团队元数据 + 所有成员 agent）。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/teams/{id}/export/preview` | 预览导出数量（members、tasks、agent_links），不生成归档 |
| `GET` | `/v1/teams/{id}/export` | 直接下载团队归档（tar.gz）|
| `POST` | `/v1/teams/import` | 导入团队归档，创建新 agent 并建立团队结构（multipart 字段 `file`）|

**导出查询参数：**

| 参数 | 类型 | 说明 |
|-------|------|-------------|
| `stream` | `bool` | 为 `true` 时以 SSE 流式推送进度，最后发送含 `download_url` 的 `complete` 事件 |

**归档格式**（`team-{name}-YYYYMMDD.tar.gz`）：

```
manifest.json                          — 归档 manifest（team_name、agent_keys、sections）
team/team.json                         — 团队元数据
team/members.jsonl                     — 团队成员记录
team/tasks.jsonl                       — 团队任务记录
team/comments.jsonl                    — 任务评论
team/events.jsonl                      — 任务事件
team/links.jsonl                       — agent 链接记录
team/workspace/                        — 团队工作区文件
agents/{agent_key}/agent.json          — 每个 agent 的配置
agents/{agent_key}/context_files/      — 每个 agent 的 context 文件
agents/{agent_key}/memory/             — 每个 agent 的记忆文档
agents/{agent_key}/knowledge_graph/    — 每个 agent 的 KG 实体 + 关系
agents/{agent_key}/cron/               — 每个 agent 的 cron 作业
agents/{agent_key}/workspace/          — 每个 agent 的工作区文件
```

**导入响应**（`201 Created`）：

```json
{
  "team_name": "research-team",
  "agents_added": 3,
  "agent_keys": ["researcher", "writer", "reviewer"]
}
```

> 导入需要**管理员权限**。重复的 agent key 会自动重命名（添加后缀 `-2`、`-3`……）。Cron 作业始终以禁用状态导入。

通用下载端点（所有导出类型共用）：

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/export/download/{token}` | 通过短效 token 下载归档（5 分钟有效，所有导出类型共用）|

---

## 待处理消息

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/pending-messages` | 列出所有带标题的消息组 |
| `GET` | `/v1/pending-messages/messages` | 按 channel+key 列出消息 |
| `DELETE` | `/v1/pending-messages` | 删除消息组 |
| `POST` | `/v1/pending-messages/compact` | 基于 LLM 的摘要（异步，202）|

> **数据丢失：** 如果没有可用的 LLM provider，`compact` 会**删除整个消息组**而不是进行摘要，并返回 `200` 与 `{"status": "ok", "method": "deleted"}`。

---

## 安全 CLI 凭证

需要**管理员角色**（gateway token、带 `operator.admin` 的 API key，或本地/开发模式下无需 token；参见[向后兼容性](/api-keys-rbac#向后兼容性)）。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/cli-credentials` | 列出所有凭证 |
| `POST` | `/v1/cli-credentials` | 创建新凭证 |
| `GET` | `/v1/cli-credentials/{id}` | 获取凭证详情 |
| `PUT` | `/v1/cli-credentials/{id}` | 更新凭证 |
| `DELETE` | `/v1/cli-credentials/{id}` | 删除凭证 |
| `GET` | `/v1/cli-credentials/presets` | 获取预设凭证模板 |
| `POST` | `/v1/cli-credentials/{id}/test` | 根据凭证的 deny 模式检查命令。请求体：`{"test_commands": ["gh repo list"]}`；每条结果包含 `command`、`allowed` 和 `matched_deny`。不会运行任何命令，也不会测试凭证 |
| `POST` | `/v1/cli-credentials/check-binary` | 验证 CLI 凭证的二进制路径 |

### 按用户 CLI 凭证

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/cli-credentials/{id}/user-credentials` | 列出某 CLI 配置的用户凭证 |
| `GET` | `/v1/cli-credentials/{id}/user-credentials/{userId}` | 获取用户专属凭证 |
| `PUT` | `/v1/cli-credentials/{id}/user-credentials/{userId}` | 设置用户专属凭证 |
| `DELETE` | `/v1/cli-credentials/{id}/user-credentials/{userId}` | 删除用户专属凭证 |

### 按 Agent CLI 凭证

某 CLI 配置的 agent 级凭证存储 — 存储单个 agent 应使用的凭证值。这与下方的 **[CLI 凭证 Agent 授权](#cli-凭证-agent-授权)有所区别**：授权控制 agent *是否*可以使用某二进制（含参数/超时限制），而这些端点存储的是 agent 实际的凭证 payload。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/cli-credentials/{id}/agent-credentials` | 列出某 CLI 配置的 agent 级凭证 |
| `GET` | `/v1/cli-credentials/{id}/agent-credentials/{agentId}` | 获取 agent 凭证元数据 |
| `PUT` | `/v1/cli-credentials/{id}/agent-credentials/{agentId}` | 创建或替换一条 agent 凭证 |
| `DELETE` | `/v1/cli-credentials/{id}/agent-credentials/{agentId}` | 删除一条 agent 凭证 |

### CLI 凭证 Agent 授权

按 agent 的二进制授权 — 控制哪些 agent 可使用特定 CLI 凭证二进制，可选限制参数、详细输出和超时时间。需要 **admin 角色**以及租户管理员权限（system owner，或在该租户中拥有 `owner` 或 `admin` 角色的用户 ID）。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/cli-credentials/{id}/agent-grants` | 列出凭证的所有 agent 授权 |
| `POST` | `/v1/cli-credentials/{id}/agent-grants` | 创建 agent 授权 |
| `GET` | `/v1/cli-credentials/{id}/agent-grants/{grantId}` | 获取指定授权详情 |
| `PUT` | `/v1/cli-credentials/{id}/agent-grants/{grantId}` | 更新授权 |
| `DELETE` | `/v1/cli-credentials/{id}/agent-grants/{grantId}` | 删除授权 |
| `POST` | `/v1/cli-credentials/{id}/agent-grants/{grantId}/env:reveal` | 解密并返回授权的 env vars（有速率限制；永不缓存 — 选用 POST 而非 GET 以防 CSRF）|

**创建/更新授权字段：**

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `agent_id` | UUID | 被授权的 agent（创建时必填）|
| `env_vars` | object | 按授权覆盖 env var（输入为 plaintext；通过 `GOCLAW_ENCRYPTION_KEY` 加密存储；list/get 响应仅返回 key 名称）|
| `deny_args` | JSON | 参数限制（可选）|
| `deny_verbose` | JSON | 详细输出限制（可选）|
| `timeout_seconds` | integer | 覆盖该 agent 的执行超时（可选）|
| `tips` | string | 给 agent 的使用提示（可选）|
| `enabled` | boolean | 启用/禁用授权（默认：`true`）|

**创建响应**（`201 Created`）：返回已创建的授权对象（不含 env plaintext 值 — 仅返回 `env_keys` + `env_set`）。

> **`env:reveal`** 返回授权 env vars 的解密 plaintext。端点会记录审计日志，并按调用用户进行速率限制（每分钟 10 次请求，burst 3；不可配置）。在 master 租户范围内始终返回 `403`，因此在单租户安装中无法使用。授权的 env vars 需要 `GOCLAW_ENCRYPTION_KEY`：未设置时，保存和读取都会失败。

授权变更会在消息总线上发出 `cache.invalidate` 事件，使已连接的 agent 立即感知更新。

---

## 文字转语音（TTS）

按租户的 TTS 合成与配置。合成/测试端点需要 `RoleOperator`；配置端点需要 `RoleAdmin` 以及租户管理员权限（system owner，或在该租户中拥有 `owner` 或 `admin` 角色的用户 ID）。

### `POST /v1/tts/synthesize`

使用已配置的 TTS provider 将文本转换为音频。

**请求体：**

```json
{
  "text": "你好，世界！",
  "provider": "openai",
  "voice_id": "alloy",
  "model_id": "tts-1"
}
```

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `text` | string | 要合成的文本。必填。最多 500 个字符。 |
| `provider` | string | 覆盖 provider（`openai`、`elevenlabs`、`minimax`、`edge`、`gemini`）。可选——默认使用租户配置的 provider。 |
| `voice_id` | string | 语音标识符。可选。 |
| `model_id` | string | 模型标识符。可选。 |

**响应：** 原始音频字节，`Content-Type` 与 provider 的 MIME 类型匹配（例如 `audio/mpeg`）。

**错误：** `400` 文本为空或超限 · `404` 未配置 provider · `422` 模型或参数无效 · `429` 频率限制 · `504` 合成超时

### `POST /v1/tts/test-connection`

使用提供的凭证测试 TTS provider 连通性（不持久化配置）。支持与 synthesize 相同的 provider 集。传入 `"***"` 作为 `api_key` 可复用已保存的密钥。

**请求体：**

```json
{
  "provider": "openai",
  "api_key": "sk-...",
  "api_base": "",
  "voice_id": "alloy",
  "model_id": "tts-1",
  "group_id": "",
  "timeout_ms": 10000
}
```

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `provider` | string | 必填。可选值：`openai`、`elevenlabs`、`minimax`、`edge`、`gemini`。 |
| `api_key` | string | API key。`edge` 以外的 provider 必填。传入 `"***"` 可复用已保存的密钥。 |
| `api_base` | string | 自定义 API 基础 URL。可选。 |
| `voice_id` | string | 语音标识符。可选。 |
| `model_id` | string | 模型标识符。可选。 |
| `group_id` | string | MiniMax 的 group ID。`minimax` 时必填。 |
| `rate` | string | 语速（仅 Edge TTS）。可选。 |
| `timeout_ms` | integer | 请求超时（毫秒）。可选（默认：租户的 `tts.timeout_ms`，否则为 120 000）。 |
| `params` | object | provider 专属参数 blob。可选。 |

**响应：**

```json
{
  "success": true,
  "provider": "openai",
  "latency_ms": 312
}
```

失败时：`{"success": false, "error": "..."}`

**错误：** `400` 缺少必填字段 · `422` voice/model/params 无效 · `504` 测试超时 · `502` 上游错误

### `GET /v1/tts/capabilities`

返回所有已知 TTS provider 的静态能力目录——与运行时实际配置的 provider 无关。用于在保存凭证前渲染 per-provider 参数编辑器。

**响应：**

```json
{
  "providers": [
    {
      "provider": "openai",
      "models": ["tts-1", "tts-1-hd"],
      "params": [
        { "key": "speed", "type": "range", "label": "Speed", "min": 0.25, "max": 4.0, "default": 1.0 }
      ]
    },
    ...
  ]
}
```

`params` 中每个条目包含：`key`、`label`、`type`（`range`|`number`|`integer`|`enum`|`boolean`|`string`|`text`）、可选的 `min`/`max`/`step`/`default`、`enum`（`{value, label}` 选项列表，用于 `enum` 参数），以及可选的 `depends_on` 条件。

**认证：** `RoleOperator`

### `GET /v1/tts/config`

返回当前租户的 TTS 配置。API key 以 `"***"` 脱敏显示。需要 `RoleAdmin`、租户管理员权限和有效的租户上下文。

**响应：**

```json
{
  "provider": "openai",
  "auto": "off",
  "mode": "final",
  "max_length": 1500,
  "timeout_ms": 30000,
  "openai": { "api_key": "***", "api_base": "", "voice": "alloy", "model": "tts-1" },
  "elevenlabs": { "api_key": "***", "voice_id": "", "model_id": "" },
  "edge": { "voice_id": "", "rate": "" },
  "minimax": { "api_key": "***", "group_id": "", "voice_id": "", "model_id": "" },
  "gemini": { "api_key": "***", "voice_id": "", "model_id": "" }
}
```

### `POST /v1/tts/config`

保存当前租户的 TTS 配置。需要 `RoleAdmin` 和租户管理员权限。

**请求体：**

```json
{
  "provider": "openai",
  "auto": "off",
  "mode": "final",
  "max_length": 1500,
  "timeout_ms": 30000,
  "openai": {
    "api_key": "sk-...",
    "api_base": "",
    "voice": "alloy",
    "model": "tts-1",
    "params": {}
  },
  "gemini": {
    "api_key": "...",
    "voice_id": "Aoede",
    "model_id": "gemini-2.5-flash-preview-tts",
    "speakers": "[{\"speaker\":\"Speaker1\",\"voiceId\":\"Aoede\"}]"
  }
}
```

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `provider` | string | 当前使用的 TTS provider slug。 |
| `auto` | string | 何时朗读回复：`off`、`always`、`inbound`（仅当用户发送语音时）或 `tagged`（仅包含 `[[tts]]` 的回复）。保存时不校验。 |
| `mode` | string | 哪些回复符合条件：`final`（仅最终回复）或 `all`（也包括 tool 回复和 block 回复）。保存时不校验。 |
| `max_length` | integer | 每次合成的最大字符数。 |
| `timeout_ms` | integer | provider 请求超时（毫秒）。 |
| `{provider}` | object | per-provider 配置。`api_key: "***"` 保留已存储的密钥不变。 |
| `{provider}.params` | object | provider 专属参数 blob（根据能力 schema 验证）。 |
| `gemini.speakers` | string | Gemini 多说话人模式的 JSON-encoded `{speaker, voiceId}` 对象列表。 |

**响应：** `{ "ok": true }`

---

## 语音（Voices）

按租户缓存的语音列表。支持 ElevenLabs 和 MiniMax。需要在 TTS 配置中为所请求的 provider 配置 API key。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/voices` | 列出可用语音（从缓存响应；缓存未命中时实时拉取）|
| `POST` | `/v1/voices/refresh` | 清除语音缓存并重新拉取。需要管理员角色。 |

**查询参数（`GET /v1/voices`）：**

| 参数 | 类型 | 说明 |
|-------|------|-------------|
| `provider` | string | 语音 provider：`elevenlabs`（默认）或 `minimax`。 |

> 缓存按租户而非按 provider 存储。当某个 provider 的语音已缓存时，对另一个 provider 的请求会返回已缓存的列表。如需切换，请先调用 `POST /v1/voices/refresh?provider=...`。

**`GET /v1/voices` 响应：**

```json
{
  "voices": [
    { "voice_id": "21m00Tcm4TlvDq8ikWAM", "name": "Rachel", "preview_url": "https://..." },
    ...
  ]
}
```

未为所请求的 provider 配置 API key 时返回 `404`。provider API 调用失败时返回 `502`。

---

## 运行时与包

管理系统（apk）、Python（pip）和 Node（npm）包。需要认证。

### `GET /v1/packages`

列出按类别（system、pip、npm）分组的所有已安装包。

### `POST /v1/packages/install`

安装包。需要 **master scope** 中的 **admin 角色**；卸载同样如此。

```json
{ "package": "github-cli" }
```

使用前缀 `"pip:pandas"` 或 `"npm:typescript"` 指定包管理器。不带前缀时默认使用系统（apk）。

### `POST /v1/packages/uninstall`

格式与安装相同。

### `GET /v1/packages/runtimes`

检查 Python 和 Node 运行时是否可用。

```json
{
  "runtimes": [
    { "name": "python3", "available": true, "version": "Python 3.12.8" },
    { "name": "pip3", "available": true, "version": "pip 24.3.1" },
    { "name": "node", "available": true, "version": "v22.12.0" },
    { "name": "npm", "available": false },
    { "name": "pkg-helper", "available": true, "version": "socket" },
    { "name": "github-bin", "available": false }
  ],
  "ready": true
}
```

当 `python3` 和 `pip3` 均可用时，`ready` 为 `true`。

### `GET /v1/packages/github-releases`

列出某仓库的 GitHub release（供包选择器 UI 使用）。认证：viewer+。

**查询参数：**

| 参数 | 类型 | 说明 |
|-------|------|-------------|
| `repo` | string | 仓库路径，格式为 `owner/repo`。必填。 |
| `limit` | integer | 最多返回的 release 数量（1–50，默认 10）。 |

**响应：**

```json
{
  "releases": [
    {
      "tag": "v2.40.1",
      "name": "GitHub CLI 2.40.1",
      "published_at": "2024-01-15T12:00:00Z",
      "prerelease": false,
      "matching_assets": [{ "name": "gh_2.40.1_linux_amd64.tar.gz", "size_bytes": 10485760 }],
      "all_assets_count": 12
    }
  ]
}
```

`matching_assets` 包含与服务器 OS/架构匹配的资产（无匹配则为空）。草稿 release 不包含在内。

### 包更新

监控并应用来自 system / pip / npm registry 的包更新。读取需要 viewer+；写入需要 master scope 中的 admin 角色（其他租户的管理员返回 `403`）。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/packages/updates` | 列出各 registry 发现的待更新包 |
| `POST` | `/v1/packages/updates/refresh` | 强制刷新更新 registry 缓存 |
| `POST` | `/v1/packages/update` | 应用单个更新 — body `{ "package": "pip:pandas" }` |
| `POST` | `/v1/packages/updates/apply-all` | 应用所有待更新包，或仅应用可选 `packages` 数组中列出的包。阻塞直到完成，然后返回 `{succeeded, failed, durationMs}` |

更新会在总线上发出 `package.update.checked`、`package.update.started`、`package.update.succeeded` 和 `package.update.failed` 事件。

### `GET /v1/shell-deny-groups`

列出 shell 命令拒绝组（安全策略）。

---

## 存储

工作区文件管理。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/storage/files` | 列出文件（支持深度限制）|
| `GET` | `/v1/storage/files/{path...}` | 读取文件（JSON 或原始格式）|
| `POST` | `/v1/storage/files` | 上传文件到工作区（管理员）|
| `DELETE` | `/v1/storage/files/{path...}` | 删除文件/目录 |
| `PUT` | `/v1/storage/move` | 移动/重命名文件或目录（管理员）|
| `GET` | `/v1/storage/size` | 流式传输存储大小（SSE，缓存 60 分钟）|

`?raw=true`——以原生 MIME 类型提供。`?depth=N`——限制遍历深度。

---

## 媒体

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `POST` | `/v1/media/upload` | 上传文件（multipart，50 MB 限制）|
| `GET` | `/v1/media/{id}` | 按 ID 提供媒体（带缓存）|

通过 Bearer token 认证，或通过 `?ft=` 查询参数中的短效签名文件 token 认证（用于 `<img>` 和 `<audio>` 标签）。GoClaw 会在其返回的媒体 URL 中添加 `?ft=`；切勿将 gateway token 放入 URL。

---

## 文件

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/files/{path...}` | 按路径提供工作区文件 |
| `POST` | `/v1/files/sign` | 生成文件访问的签名 URL |

**查询参数：**

| 参数 | 类型 | 说明 |
|-------|------|-------------|
| `download` | `bool` | 为 `true` 时强制 `Content-Disposition: attachment`（浏览器下载而非内联显示）|

---

## API Key

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/api-keys` | 列出所有 API key（已脱敏）|
| `POST` | `/v1/api-keys` | 创建 API key（只返回一次原始 key）|
| `POST` | `/v1/api-keys/{id}/revoke` | 撤销 API key |

### 创建请求

```json
{
  "name": "ci-deploy",
  "scopes": ["operator.read", "operator.write"],
  "expires_in": 2592000
}
```

`key` 字段只在创建响应中返回。后续调用仅显示 `prefix`。

---

## OAuth

### 按 Provider 的 ChatGPT/Codex OAuth

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/auth/chatgpt/{provider}/status` | 检查某 provider 的 OAuth 状态 |
| `GET` | `/v1/auth/chatgpt/{provider}/quota` | 获取 Codex/OpenAI 配额状态 |
| `POST` | `/v1/auth/chatgpt/{provider}/start` | 为某 provider 发起 OAuth 流程 |
| `POST` | `/v1/auth/chatgpt/{provider}/callback` | 手动处理回调 |
| `POST` | `/v1/auth/chatgpt/{provider}/logout` | 撤销某 provider 的 OAuth token |

### 旧版 OpenAI 别名

默认 `openai-codex` provider 的兼容别名：

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/auth/openai/status` | 检查 OpenAI OAuth 状态 |
| `GET` | `/v1/auth/openai/quota` | 获取配额状态 |
| `POST` | `/v1/auth/openai/start` | 发起 OAuth 流程 |
| `POST` | `/v1/auth/openai/callback` | 手动处理 OAuth 回调 |
| `POST` | `/v1/auth/openai/logout` | 移除已存储的 OAuth token |

---

## 租户

多租户管理。所有端点都需要 **system owner**；其他管理员返回 `403`。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/tenants` | 列出租户 |
| `POST` | `/v1/tenants` | 创建租户 |
| `GET` | `/v1/tenants/{id}` | 获取租户 |
| `PATCH` | `/v1/tenants/{id}` | 更新租户 |
| `GET` | `/v1/tenants/{id}/users` | 列出租户用户 |
| `POST` | `/v1/tenants/{id}/users` | 将用户添加到租户 |
| `DELETE` | `/v1/tenants/{id}/users/{userId}` | 从租户移除用户 |

---

## 备份与恢复

### 系统备份（管理员）

用于灾难恢复的全系统备份。需要 **system owner**。Preflight 仅需 admin 角色。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `POST` | `/v1/system/backup` | 触发系统备份。以 SSE 流式推送进度；`complete` 事件包含 archive 的 `download_url` |
| `GET` | `/v1/system/backup/preflight` | 检查备份前置条件 |
| `GET` | `/v1/system/backup/download/{token}` | 通过短期 token 下载备份 archive |

### 系统恢复（管理员）

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `POST` | `/v1/system/restore` | 从备份 archive 恢复系统。需要 system owner。 |

### 系统备份 S3

需要 system owner。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/system/backup/s3/config` | 获取 S3 备份配置 |
| `PUT` | `/v1/system/backup/s3/config` | 更新 S3 备份配置 |
| `GET` | `/v1/system/backup/s3/list` | 列出 S3 可用备份 |
| `POST` | `/v1/system/backup/s3/upload` | 将本地备份上传到 S3 |
| `POST` | `/v1/system/backup/s3/backup` | 直接触发备份到 S3 |

### 租户备份

按租户备份和恢复。需要管理员权限。创建备份还需要 system owner，或在该租户中拥有 `owner` 或 `admin` 角色的用户 ID；恢复需要 system owner。备份、preflight 和恢复需要 `tenant_id` 或 `tenant_slug` 查询参数（缺少时返回 `400`）；使用 `mode=new` 恢复时仅接受 `tenant_slug`。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `POST` | `/v1/tenant/backup` | 触发租户备份。以 SSE 流式推送进度；`complete` 事件包含 archive 的 `download_url` |
| `GET` | `/v1/tenant/backup/preflight` | 检查租户备份前置条件 |
| `GET` | `/v1/tenant/backup/download/{token}` | 通过短期 token 下载租户备份 archive |
| `POST` | `/v1/tenant/restore` | 从备份 archive 恢复租户 |

---

## 活动与审计

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/activity` | 列出活动审计日志（可过滤）|
| `GET` | `/v1/activity/aggregate` | 按某一维度分组的活动聚合计数 |

### `GET /v1/activity/aggregate`

返回按某一维度分组的活动计数，而非原始记录行。非管理员调用方被限制在自己的 actor ID；按 `actor_id` 分组需要管理员角色。

**查询参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `group_by` | string | 分组维度 — 如 `action`、`entity_type`、`actor_type`、`actor_id`（仅管理员） |
| `actor_type` | string | 按 actor 类型过滤 |
| `actor_id` | string | 按 actor ID 过滤 |
| `action` | string | 按 action 过滤 |
| `entity_type` | string | 按实体类型过滤 |
| `entity_id` | string | 按实体 ID 过滤 |
| `from` | RFC 3339 | 时间窗口起点 |
| `to` | RFC 3339 | 时间窗口终点（必须晚于 `from`） |
| `limit` | integer | 返回的分组数上限 |

---

## 运行时日志（Runtime Logs）

内存中运行时日志缓冲区的聚合视图。需要**管理员角色**。

### `GET /v1/logs/runtime/aggregate`

返回按 `level` 或 `source` 分组的运行时日志计数。

```bash
curl "http://localhost:18790/v1/logs/runtime/aggregate?group_by=level" \
  -H "Authorization: Bearer TOKEN"
```

**查询参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `group_by` | string | `level`（默认）或 `source` |
| `level` | string | 按日志级别过滤 |
| `source` | string | 按日志来源过滤 |
| `from` | RFC 3339 | 仅统计此时间之后的条目 |

> 服务器日志的实时 tail 可通过 WebSocket 的 `logs.tail` 获得 — 参见 [WebSocket 协议](/websocket-protocol#logs)。

---

## 系统配置

按租户的键值配置存储。所有已认证用户可读；写入需要管理员角色。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/system-configs` | 列出当前租户的所有配置项 |
| `GET` | `/v1/system-configs/{key}` | 按 key 获取单个配置值 |
| `PUT` | `/v1/system-configs/{key}` | 设置配置值（仅管理员）|
| `DELETE` | `/v1/system-configs/{key}` | 删除配置项（仅管理员）|

---

## Edition

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/edition` | 获取当前版本信息及功能限制 |

---

## Workstations

> **仅 Standard 版本。** Lite 版不注册这些路由，因此请求返回 `404`。需要 admin 角色以及租户管理员权限（system owner，或在该租户中拥有 `owner` 或 `admin` 角色的用户 ID）。

Workstation 是 agent 可用于沙盒命令执行的远程执行端点（SSH 或 Docker）。每个 workstation 拥有允许的命令模式白名单和防篡改的活动审计日志。

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/workstations` | 列出当前租户的 workstation |
| `POST` | `/v1/workstations` | 创建 workstation |
| `GET` | `/v1/workstations/{id}` | 按 ID 获取 workstation |
| `PUT` | `/v1/workstations/{id}` | 更新 workstation。此处请求体字段使用 snake_case，如 `name`、`default_cwd` 或 `active` |
| `DELETE` | `/v1/workstations/{id}` | 删除 workstation |
| `POST` | `/v1/workstations/{id}/test` | 未实现：始终返回 `501` |
| `GET` | `/v1/workstations/{id}/permissions` | 列出白名单模式 |
| `POST` | `/v1/workstations/{id}/permissions` | 添加白名单模式 |
| `DELETE` | `/v1/workstations/{id}/permissions/{permId}` | 删除某个模式 |
| `PUT` | `/v1/workstations/{id}/permissions/{permId}/toggle` | 启用/禁用模式而不删除 |
| `GET` | `/v1/workstations/{id}/activity` | 列出活动审计条目（可过滤、分页）|

**创建 body：**

```json
{
  "workstationKey": "build-host",
  "name": "Build host",
  "backendType": "ssh",
  "metadata": {
    "host": "build.internal",
    "port": 22,
    "user": "claw",
    "privateKey": "-----BEGIN OPENSSH PRIVATE KEY-----\n..."
  },
  "defaultCwd": "/srv/builds",
  "defaultEnv": {"PATH": "/usr/local/bin:/usr/bin"}
}
```

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `workstationKey` | string | 面向客户端的稳定 key — 按租户唯一 |
| `name` | string | 显示名称 |
| `backendType` | enum | `ssh` 或 `docker`（DB CHECK 约束）|
| `metadata` | object | 按 backend 的连接配置 — 加密存储。对于 `ssh`：`host`、`user`、可选的 `port`，以及 `privateKey`（内联 PEM）或 `password` 二者之一 |
| `defaultCwd` | string | exec 调用的默认工作目录 |
| `defaultEnv` | object | 合并到每次 exec 的 env var — 加密存储 |

新建的 workstation 始终处于 active 状态。

**活动日志条目：**

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `action` | enum | `exec`（已执行）或 `deny`（被白名单拒绝）|
| `cmd_hash` | string | 完整命令行的 SHA-256 |
| `cmd_preview` | string | 命令的前 200 字节（截断，不含 secret）|
| `exit_code` | integer | 进程退出码（`deny` 时为 null）|
| `duration_ms` | integer | 实际耗时（`deny` 时为 null）|
| `agent_id` | UUID | 发起调用的 agent |

> 在同一租户内，每个 workstation 允许每个 agent 每分钟执行 30 条命令，且每小时总计 300 条命令。Workstation backend 还遵循全局 shell deny-groups 列表。

---

## Webhooks

两种形式：

1. **Inbound webhook 端点** — 接收来自外部系统的请求，并通过 agent 或 channel 路由。这些端点不使用 gateway token。调用方使用 webhook 自身的 secret 进行认证：通过 `Authorization: Bearer wh_...`（`require_hmac` 为 `true` 时会被拒绝），或使用 `X-GoClaw-Signature`（HMAC-SHA256）对请求签名。IP 白名单和 `localhost_only` 门控均为可选。
2. **Webhook 管理** — 对 webhook registry 进行 CRUD 操作。需要 admin 角色以及租户管理员权限。

> Inbound webhook 需要设置 `GOCLAW_ENCRYPTION_KEY` 以便加密存储 secret。见 [环境变量](environment-variables.md#secrets)。

### Inbound Receivers

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `POST` | `/v1/webhooks/llm` | LLM 类 webhook 入口（运行已配置的 agent）。请求体：`input`（string 或 `[{role, content}]` 数组，必填）、`session_key`、`user_id`、`model`、`mode`、`callback_url`、`metadata` |
| `POST` | `/v1/webhooks/message` | Message 类 webhook 入口（投递到 channel/chat）|

发往任一 receiver 的 HMAC 签名请求使用以下请求头：

| 请求头 | 用途 |
|--------|---------|
| `X-Webhook-Id` | Webhook UUID |
| `X-GoClaw-Signature` | `t=<unix_seconds>,v1=<hex>`，其中 `v1` 是用 webhook signing key 对 `{unix_seconds}.{raw body}` 计算的 HMAC-SHA256（偏差 ≤ 5 分钟）|
| `Idempotency-Key` | 可选 — 对重复投递去重（TTL 存储在 `webhook_calls`）|

对于 `llm`，JSON 请求体中的 `mode` 选择 `sync`（默认）或 `async`；提供 `callback_url` 也会使调用异步执行。`message` 调用始终是同步的。签名示例见 [Webhooks](/webhooks)。

### Webhook 管理

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/v1/webhooks` | 列出当前租户的 webhook |
| `POST` | `/v1/webhooks` | 创建 webhook — 响应包含一次性 `secret` + `hmac_signing_key` |
| `GET` | `/v1/webhooks/{id}` | 获取 webhook（创建后 `secret` 不再返回）|
| `PATCH` | `/v1/webhooks/{id}` | 更新可变字段（scopes、rate limits、allowlist、flags）|
| `POST` | `/v1/webhooks/{id}/rotate` | 轮换 signing key — 仅返回一次新 secret |
| `DELETE` | `/v1/webhooks/{id}` | 撤销 webhook（软删除；设置 `revoked=true`）|

**创建 body：**

```json
{
  "name": "Datadog incidents",
  "kind": "message",
  "agent_id": "uuid（用于 kind=llm）",
  "channel_id": "uuid（可选，用于 kind=message）",
  "rate_limit_per_min": 60,
  "ip_allowlist": ["10.0.0.0/8", "203.0.113.42"],
  "require_hmac": true,
  "localhost_only": false
}
```

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `kind` | enum | `llm` 或 `message`（DB CHECK 约束）|
| `agent_id` | UUID | `llm` webhook 运行的 agent。创建时不检查，但调用缺少该字段的 `llm` webhook 会返回 `400`；对 `message` 忽略 |
| `channel_id` | UUID | 可选。将 `message` webhook 固定到一个 channel 实例；未设置时，每个请求通过 `channel_name` 指定 channel。对 `llm` 忽略 |
| `rate_limit_per_min` | integer | 单个 webhook 的速率限制（默认使用租户级上限）|
| `ip_allowlist` | string[] | CIDR 或单个 IP 条目；为空 = 无 IP 限制 |
| `require_hmac` | boolean | 强制 HMAC 签名并拒绝 bearer 认证（默认 `false`）|
| `localhost_only` | boolean | 拒绝非 loopback 调用方（Lite 版强制为 `true`）|

**创建响应**（`201 Created`）：

```json
{
  "id": "uuid",
  "secret": "wh_...",
  "hmac_signing_key": "wh_...（与 secret 相同的字符串）",
  "secret_prefix": "wh_xxxxx",
  "kind": "message",
  "...": "..."
}
```

> `secret` 和 `hmac_signing_key` **仅在创建和轮换时返回**。后续 GET 仅显示 `secret_prefix`（secret 的前 8 个字符）。`webhook_calls` 表记录每次投递的 `attempts`、`status`（`queued|running|done|failed|dead`）、`mode`（`sync|async`）、`delivery_id`，以及用于基于租约的异步分发的可选 `lease_token`。

---

## MCP Bridge

通过 `/mcp/bridge` 的 streamable HTTP 将 GoClaw 工具暴露给 Claude CLI。仅监听 localhost，通过 gateway token 保护，并使用 HMAC 签名的 context 请求头。

| 请求头 | 用途 |
|--------|---------|
| `X-Agent-ID` | 工具执行的 agent 上下文 |
| `X-User-ID` | 用户上下文 |
| `X-Channel` | channel 路由 |
| `X-Chat-ID` | 聊天路由 |
| `X-Peer-Kind` | `direct` 或 `group` |
| `X-Bridge-Sig` | 所有 context 字段的 HMAC 签名 |

---

## 系统

| 方法 | 路径 | 说明 |
|--------|------|-------------|
| `GET` | `/health` | 健康检查（无需认证）|
| `GET` | `/v1/openapi.json` | OpenAPI 3.0 规范 |
| `GET` | `/docs` | Swagger UI |

---

## 通用响应结构

**成功：**
```json
{ "id": "uuid", "name": "...", ... }
```

**错误：**
```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "agent not found: researcher"
  }
}
```

部分端点返回这种结构化 envelope，包含 `code`（机器可读错误类型，如 `INVALID_REQUEST`、`UNAUTHORIZED`、`NOT_FOUND`、`ALREADY_EXISTS` 或 `INTERNAL`）和 `message`（人类可读，支持 i18n 翻译）。

许多其他情况，包括认证失败以及 provider、skill、trace、MCP、包和 TTS 端点，则返回纯字符串：

```json
{ "error": "unauthorized" }
```

请首先依据 HTTP 状态码判断，并在读取 `error.code` 之前检查 `error` 是对象还是字符串。

| 状态码 | 含义 |
|------|---------|
| `200` | OK |
| `201` | Created |
| `400` | 请求错误（无效 JSON、缺少字段）|
| `401` | 未认证 |
| `403` | 禁止访问 |
| `404` | 未找到 |
| `409` | 冲突（重复名称）|
| `429` | 速率限制 |
| `500` | 内部服务器错误 |

错误消息根据 `Accept-Language` 头进行本地化。

---

## 仅 WebSocket 端点

以下功能**只能通过 WebSocket RPC 使用**，不支持 HTTP：

- **会话：** 预览、更新、删除、重置、压缩（`sessions.*`）；列出、分支和读取历史记录[可通过 HTTP 使用](#会话sessions)
- **Cron 任务：** 列出、创建、更新、删除、切换、状态、运行、运行记录（`cron.*`）
- **配置管理：** 获取、应用、修改、schema（`config.*`）
- **配置权限：** 列出、检查、授权、撤销（`config.permissions.*`）
- **Workstation 链接：** 链接和解除链接 agent（`workstations.linkAgent`、`workstations.unlinkAgent`）；其他操作均[可通过 HTTP 使用](#workstations)
- **发送消息：** 向 channel 发送（`send`）
- **聊天：** 发送、历史记录、中断、注入、会话状态（`chat.*`）
- **心跳：** 获取、设置、切换、测试、日志、检查清单、目标（`heartbeat.*`）
- **设备配对：** 请求、批准、拒绝、列出、撤销（`device.pair.*`）
- **执行审批：** 列出、批准、拒绝（`exec.approval.*`）
- **日志：** 实时追踪服务器日志（`logs.tail`）

> 完整方法参考和帧格式，见 [WebSocket 协议](/websocket-protocol)。

---

## 下一步

- [WebSocket 协议](/websocket-protocol) — 聊天和 agent 事件的实时 RPC
- [配置参考](/config-reference) — 完整的 `config.json` schema
- [数据库 Schema](/database-schema) — 表定义和关系

<!-- goclaw-source: cc510d92 | 更新: 2026-08-09 -->
