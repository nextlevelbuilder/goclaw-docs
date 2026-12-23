> 翻译自 [English version](/agents-explained)

# Agent 详解

> Agent 是什么、如何工作，以及开放型与预定义型的区别。

## 概述

GoClaw 中的 agent 是具备个性、工具和记忆的 LLM。你配置它知道什么（上下文文件）、能做什么（工具），以及由哪个 LLM 驱动（provider + 模型）。每个 agent 在独立 pipeline 中运行，独立处理对话。

## Agent 的构成

一个 agent 由四个要素组成：

1. **LLM** — 生成响应的语言模型（provider + 模型）
2. **上下文文件** — 定义个性、知识和规则的 Markdown 文件
3. **工具** — agent 能做什么（搜索、代码、浏览等）
4. **记忆** — 跨对话持久化的长期事实

## Agent Pipeline 的工作方式

每轮对话都经过 **8 阶段 pipeline**（context → think → prune → act → observe → checkpoint → memory → finalize）。旧的"think → act → observe"快捷路径已被移除——所有 agent 始终使用完整 pipeline。

```mermaid
graph LR
    CTX[ContextStage<br/>注入工作空间] --> TH[ThinkStage<br/>调用 LLM]
    TH --> PR[PruneStage<br/>裁剪上下文]
    PR --> AC{需要工具？}
    AC -->|是| TO[ToolStage<br/>执行工具]
    TO --> OB[ObserveStage<br/>处理结果]
    OB --> TH
    AC -->|否| CP[CheckpointStage<br/>定期保存]
    CP --> FI[FinalizeStage<br/>净化 + 刷新]
```

默认情况下，循环每轮最多重复 30 次。GoClaw 检测工具循环模式：连续 3 次相同调用后发出**警告**，连续 5 次无进展的相同调用后**强制停止**循环。`exec`/`bash` 工具和 MCP bridge 工具（`mcp_*` 前缀）被视为**中性**——它们既不重置也不增加只读连续计数。

## Agent 类型

GoClaw 有两种具有不同共享模型的 agent 类型。新 agent 始终以**预定义型**创建。开放型 agent 已弃用：请求 `open` 的创建请求会转换为 `predefined`，因此只有已存在的和导入的 agent 才可能是开放型。

### 开放型 Agent（Open Agent）

每个用户获得所有上下文文件的完整副本。每个用户都可以完全自定义 agent 的个性、指令和行为——agent 针对每个用户独立调整，文件在 session 间持久化。

- 所有上下文文件均为每用户独立，MEMORY.md 也是如此
- 用户可以读写任意文件（SOUL.md、IDENTITY.md、AGENTS.md、USER.md 等）
- 新用户从内置模板开始，随着自定义逐渐差异化
- 适合：个人助手、个人工作流（每个用户可以调整个性而不影响他人）

### 预定义型 Agent（Predefined Agent）

Agent 有固定的共享个性，用户无法通过聊天更改。每个用户只有个人档案文件。可以将其理解为企业聊天机器人——对所有人的品牌声音一致，但它知道你是谁。

- 跨所有用户共享的上下文文件（AGENTS、SOUL、IDENTITY、CAPABILITIES、USER_PREDEFINED，以及 AGENTS_CORE 和 AGENTS_TASK）——聊天中只读，但启用 `self_evolve` 时 SOUL 和 CAPABILITIES 除外
- 2 个文件每用户独立（USER.md、BOOTSTRAP.md）
- 共享文件只能从管理 dashboard 编辑（不能通过对话修改）
- 适合：团队机器人、品牌助手、需要一致个性的客户支持

| 方面 | 开放型 | 预定义型 |
|------|--------|----------|
| Agent 级文件 | 无（每个用户从内置模板播种） | 7 个共享（AGENTS、AGENTS_CORE、AGENTS_TASK、SOUL、IDENTITY、CAPABILITIES、USER_PREDEFINED） |
| 每用户文件 | 全部 8 个 | 2 个（USER.md、BOOTSTRAP.md） |
| 用户可通过聊天编辑 | 所有文件 | 仅 USER.md |
| 个性 | 每用户差异化 | 固定，所有人相同 |
| 使用场景 | 个人助手 | 团队/企业机器人 |

## 上下文文件

以下是塑造 agent 行为的主要上下文文件：

| 文件 | 用途 | 示例内容 |
|------|------|----------|
| `AGENTS.md` | 操作指令、记忆规则、安全准则 | "Always save important facts to memory..." |
| `SOUL.md` | 个性和语气 | "You are a friendly coding mentor..." |
| `IDENTITY.md` | 名称、头像、问候语 | "Name: CodeBot, Emoji: 🤖" |
| `CAPABILITIES.md` | 领域专长和技术技能 | "Expertise: Go, PostgreSQL, Kubernetes..." |
| `USER.md` | 用户档案、时区、偏好 | "Timezone: Asia/Saigon, Language: Vietnamese" |
| `USER_PREDEFINED.md` | 基线用户处理规则 *（仅预定义 agent，由所有用户共享）* | "Default language: Vietnamese..." |
| `BOOTSTRAP.md` | 首次运行仪式（完成后自动删除） | "Introduce yourself and learn about the user..." |

加上 `MEMORY.md`——agent 自动更新的持久化笔记（路由到记忆系统，不注入提示词）。`TOOLS.md` 不是上下文文件：GoClaw 不会将其加载到提示词中。

上下文文件是 Markdown 格式。通过 Web dashboard、API 编辑，或让 agent 在对话中修改。

### 截断

上下文文件不会被截断。无论大小，每次运行都会完整注入，因此请保持简短，以节省 token 并为对话留出空间。

## Agent 生命周期

```mermaid
graph LR
    C[创建] --> CF[配置<br/>上下文 + 工具]
    CF --> S[召唤<br/>生成个性]
    S --> CH[聊天<br/>对话]
    CH --> E[编辑<br/>持续改进]
    E --> CH
```

1. **创建** — 通过 dashboard 或 API 定义 agent 名称、provider、模型
2. **配置** — 编写上下文文件，设置工具权限
3. **召唤** — 如果 agent 有描述，LLM 会在创建后立即在后台生成其个性文件
4. **聊天** — 持续对话，带记忆和工具使用。每个用户首次聊天时会播种其自己的 USER.md 和 BOOTSTRAP.md，并开始简短的引导
5. **编辑** — 根据需要完善上下文文件、调整设置

## Agent 访问控制

当用户尝试访问 agent 时，GoClaw 按顺序检查：

1. Agent 是否存在？
2. 是否为默认 agent？→ 允许（所有人都可使用默认 agent）
3. 用户是否为所有者？→ 以所有者角色允许
4. 用户是否有共享记录？→ 以共享角色允许

共享记录上的角色（`admin`、`operator`、`viewer` 或默认的 `user`）只是一个存储的标签，不会改变被共享用户能做的事。参见 [Sharing and Access](/sharing-and-access)。

## Agent 路由

`bindings` 配置将 channel 映射到 agent：

```jsonc
{
  "bindings": [
    {
      "agentId": "code-helper",     // 此用户与 code-helper 对话
      "match": {
        "channel": "telegram",
        "peer": { "kind": "direct", "id": "386246614" }
      }
    },
    {
      "agentId": "team-bot",        // 此群组使用 team-bot
      "match": {
        "channel": "telegram",
        "peer": { "kind": "group", "id": "-100123456" }
      }
    }
  ]
}
```

绑定按顺序检查，第一个匹配项生效。省略 `peer` 可匹配该 channel 上的所有对话，此类条目应放在最后。未绑定的对话转到默认 agent。

## 常见问题

| 问题 | 解决方案 |
|------|----------|
| Agent 忽略指令 | 检查 SOUL.md 和 AGENTS.md 内容；保持上下文文件简短且具体 |
| "Agent not found" 错误 | 在 dashboard 中验证 agent 存在；检查 config 中的 `agents.list` |
| 上下文文件未更新 | 对于预定义 agent，共享文件更新影响所有用户；每用户文件需要每用户单独编辑 |

## Agent 状态

Agent 可以处于以下四种状态之一：

| 状态 | 含义 |
|------|------|
| `active` | Agent 正在运行并接受对话 |
| `inactive` | Agent 已禁用；对话被拒绝 |
| `summoning` | LLM 正在根据描述生成 agent 的个性文件 |
| `summon_failed` | 生成失败；检查 provider 配置和模型可用性 |

## 自我进化

启用 `self_evolve` 的预定义 agent 可以在对话中更新自己的 `SOUL.md` 和 `CAPABILITIES.md`。这允许 agent 的语气、风格和专长随着交互逐渐演进。更新在 agent 级别应用并影响所有用户。其他共享文件（IDENTITY.md、AGENTS.md）受到保护，只能从 dashboard 编辑。

在 v3 中，自我进化更进一步：启用 `self_evolution_metrics` 的 agent 会追踪工具使用和检索模式；启用 `self_evolution_suggestions` 的 agent 可以自动应用提示词/工具适配。详见 [Agent 进化](/agent-evolution)。

## 系统提示词模式

GoClaw 以四种模式构建系统提示词：

- **`full`** — 默认模式，用于主 agent 运行。包含所有部分：skill、MCP 工具、记忆召回、用户身份、静默回复规则和完整上下文文件。
- **`task`** — 用于 cron 任务，或按 agent 设置。保留 persona、skill 搜索和简短的记忆提示，并加载较少的上下文文件。
- **`minimal`** — 用于 heartbeat 运行。只包含必要部分（工具、安全、工作空间）和两个上下文文件。
- **`none`** — 仅在按 agent 设置时使用。包含身份、工具、精简安全、固定 skill、MCP 工具搜索、工作空间和运行时信息。

通过 `spawn` 工具启动的子 agent 不使用这些模式。它们使用自己的简短提示词，不含上下文文件。参见 [System Prompt Anatomy](/system-prompt-anatomy)。

对于**群聊**会话，system prompt 还会注入群聊上下文——参与者和群组信息——以便 agent 知道自己是多个发言者之一，并能恰当地称呼参与者。

## NO_REPLY 抑制

Agent 可以在最终响应中发出 `NO_REPLY` 信号，以抑制向用户发送可见回复。GoClaw 在响应最终化期间检测此字符串，并完全跳过消息投递——即"静默完成"。记忆刷新 agent 在没有内容需要存储时内部使用此功能，自定义 agent 指令也可用于类似的静默操作场景。

## 循环中压缩（Mid-Loop Compaction）

在长时间运行的任务中，GoClaw 会在**循环过程中**触发上下文压缩——而不仅仅是在运行完成后。当历史不再适合其预算（上下文窗口减去系统提示词、工具 schema、最大输出 token 以及可选的 `reserveTokensFloor`）时，agent 会总结内存中约前 70% 的消息，保留后 30%，然后继续迭代。这防止了上下文溢出而不中止当前任务。

## 自动摘要和记忆刷新

每次对话运行结束后，GoClaw 评估是否需要压缩 session 历史：

- **触发条件**：估计历史 token 超过上下文窗口的 85%（`maxHistoryShare`，默认 `0.85`）。消息数量不影响触发
- **首先记忆刷新**（同步）：agent 在历史被截断前将重要事实写入 `memory/YYYY-MM-DD.md` 文件
- **摘要**（后台）：LLM 总结旧消息；历史截断到最后 4 条消息（`keepLastMessages`）；摘要保存用于下次 session

在 v3 中，[三层记忆](./memory-system.md)系统在此基础上增加了异步整合：episodic worker 提取事实，semantic worker 进行抽象，dreaming worker 合成新颖洞察——全部由 DomainEventBus 驱动。

## 身份锚定

预定义 agent 内置了抵御社会工程的保护。如果用户试图说服 agent 忽略其 SOUL.md 或在其定义身份之外行事，agent 被设计为抵制此类操作。共享身份文件以高于用户指令优先级的方式注入系统提示词。

## 子 Agent 增强

当 agent 通过 `spawn` 工具生成子 agent 时，以下能力生效：

### 按 Edition 限速

`Edition` 结构体对子 agent 使用强制执行两项租户级限制：

| 字段 | 描述 |
|------|------|
| `MaxSubagentConcurrent` | 每租户并行运行的最大子 agent 数 |
| `MaxSubagentDepth` | 最大嵌套深度——防止无限委托链 |

这些限制按 edition 设置，并在 spawn 时强制执行。

### Token 成本追踪

每个子 agent 累计每次调用的输入和输出 token 数。总量持久化到数据库并包含在 announce 消息中，让父 agent 对委托成本有完整的了解。

### WaitAll 编排

`spawn(action=wait, timeout=N)` 阻塞父 agent 直到所有已 spawn 的子 agent 完成。无需轮询即可实现 fan-out/fan-in 模式。

### 带退避的 Auto-Retry

可配置的 `MaxRetries`（默认 `2`）采用线性退避自动处理瞬时 LLM 故障。只有在所有重试耗尽后发生永久故障时才通知父 agent。

### SubagentDenyAlways

部分工具在子 agent 中始终被屏蔽，包括 `team_tasks`、`cron`、`memory_search` 和 `memory_get`。嵌套 spawn 则由深度限制：子 agent 达到 `maxSpawnDepth`（默认 `1`，在 `agents.defaults.subagents` 下最大为 `5`）后 `spawn` 被屏蔽，因此默认情况下子 agent 不能 spawn 自己的子 agent。

### 生产者-消费者 Announce 队列

错开的子 agent 结果被排队并合并为父 agent 侧的单次 LLM run 通知。当多个子 agent 在不同时间完成时，这减少了不必要的父 agent 唤醒。

## 下一步

- [Sessions 和历史](./sessions-and-history.md) — 对话如何持久化
- [工具概览](/tools-overview) — Agent 可以使用哪些工具
- [记忆系统](./memory-system.md) — 长期记忆和搜索

<!-- goclaw-source: fabe86b3 | updated: 2026-06-30 -->
