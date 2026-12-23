> 翻译自 [English version](/summoning-bootstrap)

# Summoning & Bootstrap

> Agent 创建和首次使用时如何自动生成 personality 文件。

## 概述

GoClaw 使用两种机制来填充 context 文件：

1. **Summoning** — 创建 predefined agent 时，LLM 根据自然语言描述生成 personality 文件（SOUL.md、IDENTITY.md、CAPABILITIES.md）
2. **Bootstrap** — Open agent 的首次运行仪式，询问"我是谁？"并完成个性化配置

本页介绍这两种机制，重点说明其内部运作原理。

## Summoning：为 Predefined Agent 自动生成

当你**创建带有描述的 predefined agent** 时，summoning 开始：

```bash
curl -X POST /v1/agents \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "agent_key": "support-bot",
    "agent_type": "predefined",
    "provider": "anthropic",
    "model": "claude-sonnet-4-6",
    "agent_description": "A patient support agent that helps customers troubleshoot product issues. Warm, clear, escalates complex problems. Answers in customer'\''s language."
  }'
```

系统会：

1. 以 `"summoning"` 状态创建 agent
2. 启动后台 LLM 调用生成：
   - **SOUL.md** — personality（语调、边界、风格）
   - **CAPABILITIES.md** — 领域专业知识和技术技能
   - **IDENTITY.md** — 名称、形态、emoji、目的
   - **USER_PREDEFINED.md**（可选）— 若描述提到所有者/创建者信息，则生成用户处理规则

3. 通过 WebSocket 发送进度事件，完成后将状态设为 `"active"`（或 `"summon_failed"`）

### 超时时间

Summoning 使用两个超时值：
- **单次调用超时：300 秒** — 乐观的一次性 LLM 调用必须在此时间内完成
- **总超时：600 秒** — 涵盖单次调用和回退顺序调用的总预算

若单次调用超时，剩余预算用于回退的两阶段方式。

### 两阶段 LLM 生成

Summoning 首先尝试乐观的单次 LLM 调用（300 秒超时）。若超时，在 600 秒总预算内回退到顺序调用：

**阶段 1：生成 SOUL.md + CAPABILITIES.md**
- 输入：描述 + SOUL.md 和 CAPABILITIES.md 模板
- 输出：个性化的 SOUL.md、包含领域专业知识的 CAPABILITIES.md，以及简短的专业能力摘要（存储为 `frontmatter`）

**阶段 2：生成 IDENTITY.md + USER_PREDEFINED.md**
- 输入：描述 + 已生成的 SOUL.md context
- 输出：IDENTITY.md 以及可选的 USER_PREDEFINED.md

若单次调用成功：所有文件在一次请求中生成。
若超时：回退方式分别处理每个阶段。

### 生成内容

Summoning 最多生成四个文件：

| 文件 | 是否生成 | 内容 |
|------|:-------:|------|
| `SOUL.md` | 始终 | Personality、tone、边界 |
| `IDENTITY.md` | 始终 | 名称、creature、emoji、目的 |
| `CAPABILITIES.md` | 始终 | 领域专业知识和技术技能（v3） |
| `USER_PREDEFINED.md` | 若描述提到用户/策略 | 跨所有用户的基线用户处理规则 |

**SOUL.md：**
```markdown
# SOUL.md - Who You Are

## Core Truths
(通用 personality 特征——保留自模板)

## Boundaries
(若描述中提到具体约束则自定义)

## Vibe
(从描述中提取的沟通风格)

## Style
- Tone: (根据描述推导)
- Humor: (根据 personality 确定级别)
- Emoji: (根据气质确定频率)
...
```

领域专业知识从不写入 SOUL.md——而是写入 CAPABILITIES.md。

**IDENTITY.md：**
```markdown
# IDENTITY.md - Who Am I?

- **Name:** (根据描述生成)
- **Creature:** (从描述 + SOUL.md 推断)
- **Purpose:** (从描述提取的使命陈述)
- **Vibe:** (personality 描述词)
- **Emoji:** (与 personality 匹配的选择)
```

**CAPABILITIES.md**（v3）：
将领域专业知识与 personality 分离。SOUL.md 描述*你是谁*；CAPABILITIES.md 描述*你知道什么*——技术技能、工具、方法论。当 `self_evolve=true` 时，agent 可随时间更新此文件，就像 SOUL.md 一样。

**USER_PREDEFINED.md**（可选）：
仅当描述中提到所有者/创建者、用户/群组或沟通策略时生成。包含跨所有用户共享的基础用户处理规则。

### Regenerate vs. Resummon

这是两个不同的操作，不要混淆：

| | `regenerate` | `resummon` |
|---|---|---|
| **接口** | `POST /v1/agents/{id}/regenerate` | `POST /v1/agents/{id}/resummon` |
| **用途** | 用新指令编辑 personality | 重试失败的 summoning |
| **必填** | `"prompt"` 字段（必填） | 已存储的 `agent_description` |
| **使用时机** | 想要修改 agent personality，或生成的文件质量不佳 | 初始 summoning 在文件生成之前失败 |

#### Regenerate：编辑 Personality

使用 `regenerate` 以新指令修改 agent 现有文件：

```bash
curl -X POST /v1/agents/{agent-id}/regenerate \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "prompt": "Change the tone to more formal and technical. Add expertise in machine learning."
  }'
```

系统会：
1. 读取当前 SOUL.md、IDENTITY.md、CAPABILITIES.md、USER_PREDEFINED.md
2. 将它们全部与编辑指令一起发送给 LLM
3. 存储 LLM 返回的文件——LLM 会被告知省略无需更改的文件
4. 若 LLM 返回了 frontmatter 摘要则更新它；若 agent 没有 display_name，则根据 IDENTITY.md 设置
5. 完成后将状态设为 `"active"`

LLM 省略的文件保持当前内容不变。

#### Resummon：从原始描述重试

当初始 summoning 失败（如模型错误、超时）且你想用已存储的描述重试时，使用 `resummon`：

```bash
curl -X POST /v1/agents/{agent-id}/resummon \
  -H "Authorization: Bearer $TOKEN"
```

无需请求体。系统重新读取 agent 的 `agent_description` 并再次执行 summoning。

若 SOUL.md 和 IDENTITY.md 都已与模板不同，resummon 不会调用 LLM：它保留这些文件并将状态设回 `"active"`。若其中任一仍为模板，则重新生成文件。要修改已生成的文件，请使用 `regenerate`。

> **前提条件：** 若 agent 没有 `agent_description`，`resummon` 将返回 400 错误。请在创建 agent 时设置，或之后通过 `PUT /v1/agents/{id}` 添加。

## Bootstrap：Open Agent 的首次运行仪式

新 agent 始终创建为 predefined，因此本节仅适用于已经是 open 或以 open 类型导入的 agent。当新用户**首次**与 **open agent** 开始对话时：

1. 系统从模板初始化 BOOTSTRAP.md：
   ```markdown
   # BOOTSTRAP.md - Hello, World

   You just woke up. Time to figure out who you are.

   Start with: "Hey. I just came online. Who am I? Who are you?"
   ```

2. Agent 发起对话：
   > "Hey. I just came online. Who am I? Who are you?"

3. 用户与 agent 协作填写：
   - **IDENTITY.md** — agent 的名称、形态、目的、气质、emoji
   - **USER.md** — 用户的姓名、时区、语言、备注
   - **SOUL.md** — personality、语调、边界

4. Agent 通过写入空内容标记 bootstrap 完成：
   ```go
   write_file("BOOTSTRAP.md", "")
   ```

5. 这会删除该用户的 BOOTSTRAP.md，因此下次对话时该仪式不再出现，personality 已锁定。

### Bootstrap vs. Summoning

| 方面 | Bootstrap（Open） | Summoning（Predefined） |
|------|------------------|----------------------|
| **触发方式** | 新用户首次对话 | 创建带描述的 agent |
| **由谁决定 personality** | 用户（通过对话） | LLM 根据描述 |
| **文件范围** | 每用户 | Agent 级 |
| **生成的文件** | SOUL.md、IDENTITY.md、USER.md | SOUL.md、IDENTITY.md、CAPABILITIES.md、USER_PREDEFINED.md（可选） |
| **耗时** | 1-2 次对话（用户节奏） | 后台，1-2 分钟（LLM 节奏） |
| **结果** | 每用户独特的 personality | 所有用户一致的 personality |

## 实际示例

### 示例 1：Summon 一个 Research Agent

创建带 LLM summoning 的 predefined agent：

```bash
curl -X POST http://localhost:18790/v1/agents \
  -H "Authorization: Bearer token" \
  -H "X-GoClaw-User-Id: admin" \
  -d '{
    "agent_key": "research",
    "agent_type": "predefined",
    "provider": "anthropic",
    "model": "claude-sonnet-4-6",
    "agent_description": "Research assistant that helps users gather and synthesize information from multiple sources. Bold, opinioned, tries novel connections. Prefers academic sources. Answers in the user'\''s language."
  }'
```

**时间线：**
- T=0：Agent 创建，状态 → `"summoning"`
- T=0-2s：AGENTS.md 和其他模板初始化到 agent_context_files
- T=1-15s：LLM 生成 SOUL.md、IDENTITY.md、CAPABILITIES.md，以及（如相关）USER_PREDEFINED.md（一次调用，若第一次超时则为两次）
- T=15s：文件存储，状态 → `"active"`，事件广播

**结果：**
```
agent_context_files:
├── AGENTS.md (template)
├── AGENTS_CORE.md (template)
├── AGENTS_TASK.md (template)
├── SOUL.md (generated: "Bold, opinioned")
├── CAPABILITIES.md (generated: "Academic research, source synthesis")
├── IDENTITY.md (generated: "Name: Researcher, Emoji: 🔍")
├── USER_PREDEFINED.md (generated: "Prefer academic sources")
```

首个与 agent 对话的用户的 USER.md 会初始化到 user_context_files，personality 已就绪。

### 示例 2：Bootstrap 一个 Open 个人助理

无法创建新的 open agent，因此本示例假设 `alice-assistant` 是已存在或导入的 open agent。

**首次对话（alice）：**
- Agent："Hey. I just came online. Who am I? Who are you?"
- Alice："You're my research assistant. I'm Alice. I like concise answers and bold opinions."
- Agent：更新 IDENTITY.md、SOUL.md、USER.md
- Agent：调用 `write_file("BOOTSTRAP.md", "")`
- Bootstrap 完成——BOOTSTRAP.md 被删除，下次对话时不再出现

**第二个用户（bob）：**
- 独立的 BOOTSTRAP.md、SOUL.md、IDENTITY.md、USER.md
- Bob 有自己的 personality（不是 alice 的）
- Bob 独立完成 bootstrap

### 示例 3：Regenerate 以更改 Personality

Summoning 后发现 agent 应更正式。使用 `regenerate`（而非 `resummon`）——这是在编辑 personality，不是重试失败的 summon：

```bash
curl -X POST http://localhost:18790/v1/agents/{agent-id}/regenerate \
  -H "Authorization: Bearer token" \
  -d '{
    "prompt": "Make the tone formal and professional. Remove humor. Add expertise in technical support."
  }'
```

**流程：**
1. 状态 → `"summoning"`
2. LLM 读取当前 SOUL.md、IDENTITY.md、CAPABILITIES.md、USER_PREDEFINED.md
3. LLM 应用编辑指令
4. 文件更新，状态 → `"active"`
5. 现有用户的 USER.md 文件保留（不重新生成）

## 内部机制

### 状态流转

```
predefined agent（无描述）：
create → "active"

predefined agent（有描述）：
create → "summoning" → (LLM 调用) → "active" | "summon_failed"

regenerate（用 prompt 编辑）：
"active" → "summoning" → (LLM 调用) → "active" | "summon_failed"

resummon（用已存储的描述重试）：
"summon_failed" → "summoning" → (LLM 调用) → "active" | "summon_failed"
```

### 广播的事件

Summoning 期间，WebSocket 客户端会收到进度事件：

```json
{
  "name": "agent.summoning",
  "payload": {
    "type": "started",
    "agent_id": "550e8400-e29b-41d4-a716-446655440000"
  }
}

{
  "name": "agent.summoning",
  "payload": {
    "type": "file_generated",
    "agent_id": "550e8400-e29b-41d4-a716-446655440000",
    "file": "SOUL.md"
  }
}

{
  "name": "agent.summoning",
  "payload": {
    "type": "completed",
    "agent_id": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```

可用这些事件实时更新 dashboard。

### 文件初始化

Summoning 和 bootstrap 都依赖 `SeedUserFiles()` 和 `SeedToStore()`：

**Agent 创建时：**
- Open：尚未初始化（在用户首次对话时懒加载）
- Predefined：AGENTS.md、SOUL.md、IDENTITY.md、CAPABILITIES.md、AGENTS_CORE.md、AGENTS_TASK.md、USER_PREDEFINED.md（均来自模板）→ agent_context_files。TOOLS.md 不初始化

**用户首次对话时：**
- Open：所有模板 → user_context_files（SOUL.md、IDENTITY.md、USER.md、BOOTSTRAP.md、AGENTS.md、AGENTS_CORE.md、AGENTS_TASK.md、CAPABILITIES.md）
- Predefined：USER.md + `BOOTSTRAP_PREDEFINED.md` → user_context_files

`BOOTSTRAP_PREDEFINED.md` 是预定义 agent 的面向用户的 onboarding 脚本（与 open agent 的 `BOOTSTRAP.md` 不同——更为克制，因为 agent 的 personality 已在 agent 级设置）。
- Agent 级文件（SOUL.md、IDENTITY.md）已从 agent_context_files 加载

**Predefined 带预配置 USER.md：**
若在用户首次对话前手动在 agent 级设置了 USER.md，它将作为所有用户 USER.md 的种子（然后每个用户获得自己的副本可自定义）。

## 常见问题

| 问题 | 解决方案 |
|------|----------|
| Summoning 反复超时 | 检查 provider 连接和模型可用性。回退（两阶段方式）应仍可完成。 |
| 生成的 SOUL.md 过于通用 | 描述过于模糊。使用 `regenerate`，并在 prompt 中提供更具体的细节：领域、语调、使用场景。 |
| 用户无法自定义（predefined agent） | 这是设计预期——只有 USER.md 是每用户的。使用 `regenerate` 或在 dashboard 中手动编辑来修改 agent 级的 SOUL.md/IDENTITY.md。 |
| Bootstrap 未启动 | 检查 BOOTSTRAP.md 是否已初始化。对于 open agent，仅在用户首次对话时初始化。 |
| Bootstrap 后 personality 不符 | 用户可能跳过了 SOUL.md 自定义。SOUL.md 默认为英文模板。重新 regenerate 或手动编辑。 |

## 下一步

- [Context Files](./context-files.md) — 每个文件的详细参考
- [Open vs. Predefined](/open-vs-predefined) — 了解何时使用每种类型
- [Creating Agents](/creating-agents) — 分步创建 agent

<!-- goclaw-source: 050aafc9 | 更新: 2026-04-09 -->
