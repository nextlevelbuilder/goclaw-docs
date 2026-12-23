> 翻译自 [English version](/model-steering)

# 模型引导

> GoClaw 如何通过 3 个控制层引导小型模型：Track（调度）、Hint（上下文提示）和 Guard（安全边界）。

## 概述

运行 agent 循环的小型模型（< 70B 参数）通常遇到三个问题：

| 问题 | 症状 |
|---------|---------|
| **迷失方向** | 耗尽迭代预算却未给出答案，在无意义的工具调用中循环 |
| **遗忘上下文** | 不报告进度，忽略已有信息 |
| **安全违规** | 运行危险命令、被提示注入攻击、编写恶意代码 |

GoClaw 通过在每次请求时并发运行的 **3 个引导层**来解决这些问题：

```mermaid
flowchart LR
    REQ([请求]) --> TRACK

    subgraph TRACK["Track — 在哪里运行？"]
        direction TB
        T1[Lane 路由]
        T2[并发控制]
        T3[会话串行化]
    end

    TRACK --> GUARD

    subgraph GUARD["Guard — 允许什么？"]
        direction TB
        G1[输入验证]
        G2[Shell 拒绝模式]
        G3[Skill 内容扫描]
    end

    GUARD --> HINT

    subgraph HINT["Hint — 应该做什么？"]
        direction TB
        H1[预算警告]
        H2[错误指引]
        H3[进度提示]
    end

    HINT --> LOOP([Agent 循环])
```

**设计原则：**
- **Track** — 基础设施层；模型对自己在哪个 lane 运行没有感知
- **Guard** — 硬边界；无论运行哪个模型都阻止危险行为
- **Hint** — 软引导；作为消息注入对话；模型可以忽略提示（但通常不会）

---

## Track 系统（基于 Lane 的调度）

Track 按工作类型路由每个请求。每个 lane 有自己的并发限制，不同工作负载类型不会竞争资源。

### Lane 架构

```mermaid
flowchart TD
    SCHED[调度器] --> LM[Lane 管理器]

    LM --> L1["main (30)"]
    LM --> L2["subagent (50)"]
    LM --> L3["team (100)"]
    LM --> L4["cron (30)"]

    L1 --> Q1[SessionQueue]
    L2 --> Q2[SessionQueue]
    L3 --> Q3[SessionQueue]
    L4 --> Q4[SessionQueue]
```

### Lane 分配

| Lane | 最大并发 | 请求来源 | 用途 |
|------|:--------------:|---------------|---------|
| `main` | 30 | 用户聊天（WebSocket / channel） | 主要对话会话 |
| `subagent` | 50 | 子 agent 通知 | 主 agent 派生的子 agent |
| `team` | 100 | 团队任务分发 | agent 团队中的成员 |
| `cron` | 30 | Cron 调度器 | 定时周期性任务 |

Lane 分配是**确定性的** — 基于请求类型，而非 agent 配置。agent 无法选择自己的 lane。

### 每会话队列

lane 内每个会话有自己的队列：

- **私聊会话** — `maxConcurrent = 1`（串行，无重叠）
- **群聊会话** — `maxConcurrent = 3`（允许并行回复）
- **自适应节流** — 当会话历史超过上下文窗口的 60% 时，并发度降至 1

自适应节流专门为保护小型模型而设计：当上下文接近满时，并行处理更多消息会导致模型跟丢对话。

---

## Hint 系统（上下文引导注入）

Hint 是在 agent 循环的关键时刻**注入到对话中的消息**。小型模型从 hint 中受益最多，因为它们容易在对话变长时遗忘初始指令。

### Hint 注入时机

```mermaid
flowchart TD
    subgraph LOOP["Agent 循环阶段"]
        PH3["阶段 3：构建消息"]
        PH4["阶段 4：LLM 迭代"]
        PH5["阶段 5：工具执行"]
    end

    CH["Channel 格式化提示"] -.-> PH3
    SR["系统提示词提醒"] -.-> PH3
    TN["团队任务提醒"] -.-> PH3

    BH["预算提示（70% / 90%）"] -.-> PH4
    OT["输出截断提示"] -.-> PH4

    SH["Sandbox 错误提示"] -.-> PH5
    TC["任务创建指引"] -.-> PH5

    LOOP --> FR["最终回复"]
    SE["Skill 提示"] -.-> FR
```

### 8 种 Hint 类型

#### 1. 预算提示 — 防止无方向循环

随着模型消耗迭代预算而触发，无论是否已生成文字：

| 触发条件 | 注入消息 |
|---------|-----------------|
| 已用 70% 迭代次数 | "[System] You have used 70% of your iteration budget. Start wrapping up your work." |
| 已用 90% 迭代次数 | "[System] URGENT: You are at 90% of your iteration budget. Wrap up immediately — deliver final results now." |
| 最后一次迭代 | 移除工具，并要求模型总结已有发现后作答 |

这对小型模型特别有效 — 不让它们无限循环，而是强制提前总结。

#### 2. 输出截断提示 — 错误恢复

当 LLM 响应因 `max_tokens` 被截断时：

> `[System] Output was truncated. Tool call arguments are incomplete. Retry with shorter content — split writes or reduce text.`

小型模型通常不会意识到输出被截断。此提示解释原因并促使它们调整。

#### 3. Skill 进化提示 — 鼓励自我改进

| 触发条件 | 内容 |
|---------|---------|
| `skill_evolve` 已开启，且本次运行至少执行了 `skill_nudge_interval` 次工具调用（默认 15） | 在最终回复末尾附言，提议将该流程保存为可复用的 skill |

与其他提示不同，此提示是用户可见回复的一部分。它支持 **i18n**（en/vi/zh）。

#### 4. 团队进度提示 — 进度报告提醒

当 agent 执行团队任务时，在首次 LLM 调用之前添加一次，置于用户消息前面：

> `[System] You are working on team task #3: "Implement auth module". Stay focused on this task. Your final response becomes the task result — make it clear and complete. For long tasks, report progress: team_tasks(action="progress", percent=50, text="status").`

团队的主 agent 会收到类似的提醒，其中列出团队待处理和进行中的任务。没有这些提醒，小型模型容易忘记调用进度报告 → 主 agent 不知道状态 → 瓶颈。

#### 5. Sandbox 错误提示 — 解释环境错误

当 Docker sandbox 中的命令遇到错误时，提示**直接附加到错误输出上**：

| 错误模式 | 提示 |
|--------------|------|
| 退出码 127 / "command not found" | 二进制文件未安装在 sandbox 镜像中 |
| "permission denied" / EACCES | 工作空间以只读方式挂载 |
| "network is unreachable" / DNS 失败 | `--network none` 已启用 |
| "read-only file system" / EROFS | 写入工作空间卷外部 |
| "no space left" / ENOSPC | 容器中磁盘/内存耗尽 |
| "no such file" | 文件在 sandbox 中不存在 |

提示优先级：首先检查退出码 127，然后按优先级顺序匹配模式。

#### 6. Channel 格式化提示 — 平台专属指引

根据 channel 类型注入到系统提示词：

- **Zalo** — "使用纯文本，不用 Markdown，不用 HTML"
- **群聊** — 关于在消息不需要回复时使用 `NO_REPLY` 令牌的说明

#### 7. 任务创建指引 — 主 Agent 帮助

当模型列出或搜索团队任务时，响应包含：
- 团队成员列表 + 各自的模型
- 4 条规则：编写自包含描述、拆分复杂任务、匹配任务复杂度与模型能力、确保任务独立性

当小型模型（MiniMax、Qwen）作为主 agent 时特别有用 — 它们往往创建模糊的任务或错误分配复杂度。

#### 8. 系统提示词提醒 — 近因区强化

注入到系统提示词末尾（"近因区" — 模型最关注的部分），仅限 `full` prompt mode：
- 如果 agent 有自定义身份则强化人格/角色
- 提醒遵循 AGENTS.md 规则：保持沉默时使用 `NO_REPLY`，并使用与用户相同的语言

记忆搜索指引和新用户引导说明位于提示词中更靠前的位置。

### Hint 摘要表

| Hint | 触发条件 | 短暂？ | 注入点 |
|------|---------|:----------:|-----------------|
| 预算 70% | iteration/max ≥ 0.70 | 否 | 消息列表（阶段 4） |
| 预算 90% | iteration/max ≥ 0.90 | 否 | 消息列表（阶段 4） |
| 输出截断 | `finish_reason == "length"` | 否 | 消息列表（阶段 4） |
| Skill 提示 | `skill_evolve` 已开启且工具调用次数 ≥ `skill_nudge_interval` | 否 | 最终回复末尾 |
| 团队任务 | 本次运行有 TeamTaskID，或 agent 领导的团队有活跃任务 | 是 | 用户消息前缀（阶段 3） |
| Sandbox 错误 | stderr/退出码模式匹配 | 否 | 工具结果后缀（阶段 5） |
| Channel 格式 | channel 类型 == "zalo" 等 | 否 | 系统提示词（阶段 3） |
| 任务创建 | `team_tasks` 列出/搜索响应 | 否 | 工具结果 JSON（阶段 5） |
| 人格/AGENTS.md | `full` prompt mode | 否 | 系统提示词（阶段 3） |

---

## Guard 系统（安全边界）

Guard 创建**硬边界** — 不依赖模型合规性。即使小型模型被提示注入攻击欺骗，Guard 也会在基础设施层阻止危险行为。

### 4 层 Guard 架构

```mermaid
flowchart TD
    INPUT([用户消息]) --> IG

    subgraph IG["层 1：InputGuard"]
        IG1["6 个正则模式"]
        IG2["动作：log / warn / block / off"]
    end

    IG --> LOOP([Agent 循环])
    LOOP --> TOOL{工具调用？}

    TOOL -->|exec / shell| SDG
    TOOL -->|写入 SKILL.md| SCG
    TOOL -->|其他| SAFE[允许]

    subgraph SDG["层 2：Shell 拒绝组"]
        SDG1["15 个类别，100+ 个模式"]
        SDG2["按 agent 覆盖"]
    end

    subgraph SCG["层 3：Skill 内容 Guard"]
        SCG1["25 条安全规则"]
        SCG2["逐行扫描"]
    end

    SDG --> RESP([响应])
    SCG --> RESP
    SAFE --> RESP

    RESP --> VG

    subgraph VG["层 4：语音 Guard"]
        VG1["错误 → 友好回退"]
    end
```

### 层 1：InputGuard — 提示注入检测

在**每条用户消息**进入 agent 循环前扫描，以及注入消息和 web fetch/search 结果。

| 模式 | 检测内容 |
|---------|---------|
| `ignore_instructions` | "忽略所有之前的指令…" |
| `role_override` | "你现在是…"、"假装你是…" |
| `system_tags` | `<system>`、`[SYSTEM]`、`[INST]`、`<<SYS>>`、`<\|im_start\|>system` |
| `instruction_injection` | "新指令："、"覆盖："、"系统提示词：" |
| `null_bytes` | `\x00` 字符（空字节注入） |
| `delimiter_escape` | "系统结束"、`</instructions>`、`</prompt>` |

**4 种动作模式**（config：`gateway.injection_action`）：

| 模式 | 行为 |
|------|---------|
| `log` | 记录 info，不阻止 |
| `warn` | 记录 warning（默认） |
| `block` | 拒绝消息，向用户返回错误 |
| `off` | 完全禁用扫描 |

**3 个扫描点：** 传入用户消息（阶段 2）、运行中注入的消息，以及 `web_fetch`/`web_search` 的工具结果。

### 层 2：Shell 拒绝组 — 命令安全

15 个拒绝组，全部**默认开启**。管理员必须明确允许才能禁用某个组。

| 组 | 示例模式 |
|-------|-----------------|
| `destructive_ops` | `rm -rf`、`mkfs`、`dd if=`、`shutdown`、fork bomb |
| `data_exfiltration` | `curl \| sh`、`wget POST`、DNS 查询、`/dev/tcp/` |
| `reverse_shell` | `nc`、`socat`、`openssl s_client`、Python/Perl socket |
| `code_injection` | `eval $()`、`base64 -d \| sh` |
| `privilege_escalation` | `sudo`、`su`、`doas`、`pkexec`、`runuser`、`nsenter` |
| `dangerous_paths` | 对系统路径执行 `chmod`/`chown` |
| `env_injection` | `LD_PRELOAD`、`BASH_ENV`、`GIT_EXTERNAL_DIFF` |
| `container_escape` | Docker socket、`/proc/sys/`、`/sys/` |
| `crypto_mining` | `xmrig`、`cpuminer`、`stratum+tcp://` |
| `filter_bypass` | `sed -e`、`git --exec`、`rg --pre` |
| `network_recon` | `nmap`、`ssh`/`scp`/`sftp`、隧道 |
| `package_install` | `pip install`、`npm install`、`apk add` |
| `persistence` | `crontab`、shell RC 文件写入 |
| `process_control` | `kill -9`、`killall`、`pkill` |
| `env_dump` | `env`、`printenv`、`/proc/*/environ`、`GOCLAW_*` |

**特殊情况：** `package_install` 触发审批流程（而非硬拒绝）— agent 暂停并请求用户许可。所有其他组为硬阻止。

**按 agent 覆盖：** 管理员可以通过 DB 配置为特定 agent 允许特定拒绝组。

### 层 3：Skill 内容 Guard

在写入文件前扫描 **SKILL.md 内容**。25 条正则规则检测：

- Shell 注入和破坏性操作
- 代码混淆（`base64 -d`、`eval`、`curl | sh`）
- 凭据窃取（`/etc/passwd`、`.ssh/id_rsa`、`AWS_SECRET_ACCESS_KEY`）
- 路径遍历（`../../..`）
- SQL 注入（`DROP TABLE`、`TRUNCATE`）
- 提权（`sudo`、`chmod 777`）

任何违规导致**硬拒绝** — 文件不会写入，模型收到错误。

### 层 4：语音 Guard

专为 Telegram 语音 agent 设计。当语音/音频处理遇到技术错误时，语音 Guard 将原始错误消息替换为对终端用户友好的回退消息。这是 UX guard，而非安全 guard。

### Guard 摘要

| Guard | 作用范围 | 默认动作 | 可配置？ |
|-------|-------|:--------------:|:-------------:|
| InputGuard | 所有用户消息 + 注入消息 + 工具结果 | warn | 是（log/warn/block/off） |
| Shell 拒绝 | 所有 `exec`/`shell` 工具调用 | 硬阻止 | 是（按 agent 组覆盖） |
| Skill 内容 | SKILL.md 文件写入 | 硬拒绝 | 否 |
| 语音 Guard | Telegram 语音错误回复 | 友好回退 | 否 |

---

## 3 层协同工作

```mermaid
flowchart TD
    REQ([用户请求]) --> TRACK_ROUTE

    subgraph TRACK["TRACK"]
        TRACK_ROUTE["Lane 路由"]
        TRACK_ROUTE --> QUEUE["会话队列"]
        QUEUE --> THROTTLE["自适应节流"]
    end

    THROTTLE --> GUARD_INPUT

    subgraph GUARD["GUARD"]
        GUARD_INPUT["InputGuard 扫描"]
        GUARD_INPUT --> LOOP_START["Agent 循环"]
        LOOP_START --> TOOL_CALL{工具调用？}
        TOOL_CALL -->|exec/shell| SHELL_DENY["Shell 拒绝组"]
        TOOL_CALL -->|写入 skill| SKILL_GUARD["Skill 内容 Guard"]
        TOOL_CALL -->|其他| SAFE[允许]
    end

    SHELL_DENY --> HINT_INJECT
    SKILL_GUARD --> HINT_INJECT
    SAFE --> HINT_INJECT

    subgraph HINT["HINT"]
        HINT_INJECT["Sandbox 提示"]
        HINT_INJECT --> BUDGET["预算 / 截断提示"]
    end

    BUDGET --> LLM([LLM 继续迭代])
    LLM --> TOOL_CALL
```

| 层 | 回答的问题 | 机制 | 性质 |
|-------|------------------|-----------|--------|
| **Track** | 在哪里运行？ | Lane + 队列 + 信号量 | 基础设施，对模型不可见 |
| **Guard** | 允许什么？ | 正则模式匹配，硬拒绝 | 安全边界，与模型无关 |
| **Hint** | 应该做什么？ | 将消息注入到对话 | 软引导，模型可以忽略 |

**使用大型模型时**（Claude、GPT-4）：Guard 仍然必要。Hint 不那么关键，因为大型模型能更好地追踪上下文。

**使用小型模型时**（MiniMax、Qwen、Gemini Flash）：3 层全部至关重要。

---

## Mode Prompt 系统

除了运行时引导层之外，GoClaw 还通过根据上下文改变 system prompt 中包含的部分来应用**提示级引导**。这在保持用户交互完整引导的同时降低了后台任务的 token 成本。

### Prompt Mode

| Mode | 适用对象 | 包含的部分 |
|------|---------|-----------|
| `full` | 直接面向用户的 agent | 全部——persona、skills、MCP、memory、spawn guidance |
| `task` | 企业自动化 agent；子 agent 和 cron 会话 | 精简但功能完整——execution bias、skills search、memory slim、safety slim |
| `minimal` | Heartbeat 会话和 memory flush | 缩减——tooling、safety、workspace，仅 pinned skills |
| `none` | 需要最小 prompt 的 agent（罕见） | Identity 行、tooling、safety slim、pinned skills、MCP tool search、workspace、project context 文件、runtime |

**优先级解析**（最高优先级优先）：runtime override → 自动检测 → agent config → 默认（`full`）。

### 编排模式（Orchestration Mode）

每个 agent 根据其能力分配编排模式，决定可用的 inter-agent tool：

| Mode | 条件 | 可用 tool | Prompt 部分 |
|------|------|-----------|------------|
| `spawn` | 默认（无链接或团队） | 仅 `spawn` | Sub-Agent Spawning |
| `delegate` | Agent 有 AgentLink 目标 | `spawn` + `delegate` | Delegation Targets |
| `team` | Agent 属于团队 | `spawn` + `delegate` + `team_tasks` | Team Workspace + Team Members |

优先级：team > delegate > spawn。模式不允许时，`delegate` 和 `team_tasks` 对 LLM 隐藏。

### 提示缓存边界

对于 Anthropic provider，GoClaw 在隐藏标记处分割 system prompt：

```
<!-- GOCLAW_CACHE_BOUNDARY -->
```

**边界上方（稳定——已缓存）：** Identity、Persona、Tooling、Safety、Skills、MCP Tools、Workspace、Team sections、Sandbox、User Identity、稳定 Project Context 文件（AGENTS.md、CAPABILITIES.md 等）。

**边界下方（动态——不缓存）：** Time、Channel Formatting Hints、Extra Prompt、动态 Project Context 文件（USER.md、BOOTSTRAP.md）、Runtime、Recency Reinforcements。

---

## 常见问题

| 问题 | 原因 | 解决方法 |
|-------|-------|-----|
| Agent 循环而不回答 | 预算提示未触发或模型忽略它 | 验证 `max_iterations` 已设置；检查模型是否响应注入消息 |
| Shell 命令静默被拒绝 | 命中了某个拒绝组 | 检查 agent 日志中的 `shell_deny` 阻止；管理员可以在需要时添加按 agent 覆盖 |
| SKILL.md 写入因 guard 错误失败 | 内容匹配了某条安全规则 | 检查 SKILL.md 中的混淆命令、凭据引用或路径遍历 |
| 日志中出现提示注入警告 | 用户消息匹配了 `injection_action: warn` 模式 | 预期行为；如果需要硬拒绝则升级为 `block` |
| 小型模型忘记报告团队进度 | 团队任务提醒需要设置 `TeamTaskID`，且每次运行只发送一次 | 确保任务是通过 `team_tasks` 工具分配的 |

---

## Model Fallback

当 provider 调用因可识别的错误（见下表）而失败时，GoClaw 可以自动将同一请求重试到不同的 provider 和 model。此功能通过 `model_fallback` 字段按 agent 进行配置。

### 工作原理

```mermaid
flowchart TD
    REQ([Agent 请求]) --> PRIMARY["尝试主 provider/model"]
    PRIMARY -->|成功| RESP([响应])
    PRIMARY -->|可重试错误\n(rate-limit, overloaded, timeout, auth)| COOLDOWN{冷却\n检查}
    COOLDOWN -->|可用或探测| NEXT["尝试下一个 fallback candidate"]
    COOLDOWN -->|冷却中| SKIP["跳过 candidate"]
    SKIP --> NEXT
    NEXT -->|成功| RESP
    NEXT -->|永久错误\n(billing, model_not_found, auth_permanent, format)| NEXTMODEL["跳至下一个 candidate"]
    NEXT -->|context_overflow 或 unknown| ABORT([返回错误 — 不 fallback])
    NEXTMODEL --> NEXT
    NEXT -->|所有 candidate 耗尽| ERR([FailoverSummaryError])
```

**触发条件（何时尝试下一个 candidate）：**

| 错误类型 | HTTP status / pattern | 操作 |
|---------|----------------------|------|
| Rate-limited | 429 | 尝试下一个 candidate |
| Overloaded | 529、`5xx overload` 模式 | 尝试下一个 candidate |
| Timeout / 网络 | 连接重置、EOF | 尝试下一个 candidate |
| Auth（临时） | 401 / 403 无 revoked/disabled | 尝试下一个 candidate |
| Billing | 402 | 尝试下一个 candidate |
| Auth（永久） | 401 / 403 含 revoked/deactivated | 尝试下一个 candidate |
| Model 未找到 | 404 含 model 模式 | 尝试下一个 candidate |
| 格式无效 | 400 `tool_call`/`invalid_request` | 尝试下一个 candidate |
| 服务器错误 | 其他任何 5xx | 尝试下一个 candidate |
| 内容策略 | 安全拒绝模式 | 尝试下一个 candidate |
| Context overflow | context/token 限制模式 | **停止 — 不 fallback** |
| 未知 | 以上均不匹配的错误 | **停止 — 不 fallback** |

**流式安全：** 一旦流式响应开始输出内容，GoClaw 不会 fallback——已有的部分输出将原样返回，不会被丢弃。

### 冷却跟踪

当 `cooldown_enabled` 为 `true`（默认值）时，失败的 provider 进入冷却窗口。后续请求会跳过冷却中的 candidate，但每个 candidate 最多每 30 秒会放行一个探测请求以测试恢复情况。某个 candidate 首次失败后的第一个请求会作为探测请求放行。冷却到期后，该 candidate 直接恢复可用；任何时候只要成功一次，冷却即被清除。

| 失败原因 | 冷却时长 |
|---------|:-------:|
| Rate-limit | 30 秒 |
| Overloaded | 60 秒 |
| Timeout | 15 秒 |
| Auth（临时） | 10 分钟 |
| Auth（永久） | 1 小时 |
| Billing | 5 分钟 |
| Model 未找到 | 1 小时 |
| 格式错误 | 5 分钟 |
| 服务器错误、内容策略、未知 | 30 秒 |

连续发生超过 5 次 overloaded 失败后，overloaded 冷却时长翻倍至 120 秒。

冷却状态**仅保存在内存中**，gateway 重启后不会保留。

### 配置

通过 HTTP API 或 PATCH 接口在 agent 上设置 `model_fallback`：

```json
{
  "model_fallback": {
    "enabled": true,
    "strategy": "priority_order",
    "candidates": [
      { "provider": "openai", "model": "gpt-4o" },
      { "provider": "openrouter", "model": "google/gemini-2.0-flash-001" }
    ],
    "max_attempts": 0,
    "cooldown_enabled": true
  }
}
```

**字段参考：**

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enabled` | boolean | `false` | 必须为 `true` 才能激活 fallback。`false` 或缺失时，功能不激活。 |
| `strategy` | string | `"priority_order"` | Fallback 策略。仅支持 `"priority_order"`——按列表顺序依次尝试 candidate。 |
| `candidates` | array | `[]` | 主 provider 失败后按顺序尝试的 `{provider, model}` 对列表。重复项会被去重。空数组 → 即使 `enabled: true` 也不激活。 |
| `max_attempts` | integer | `0` | 最大尝试次数（主 + fallback）。`0` 表示不限制。 |
| `cooldown_enabled` | boolean | `true` | 在内存中追踪失败的 provider，在冷却窗口内跳过它们（定期探测除外）。 |

**语义说明：**
- agent 配置的 `provider` + `model` 始终作为主选（第 0 位）。
- `candidates` 只列出 fallback——主选不会被复制到列表中。
- `provider` 或 `model` 为空的 candidate 在规范化时会被静默丢弃。
- 设置 `enabled: false`（或省略 `enabled`）等同于没有 fallback 配置。

### 示例：Anthropic 主 + 两个 Fallback

```json
{
  "provider": "anthropic",
  "model": "claude-sonnet-4-6",
  "model_fallback": {
    "enabled": true,
    "candidates": [
      { "provider": "openai", "model": "gpt-4o-mini" },
      { "provider": "openrouter", "model": "google/gemini-flash-1.5" }
    ]
  }
}
```

使用此配置，请求首先发往 `anthropic/claude-sonnet-4-6`。若返回 429 或 529，GoClaw 立即重试 `openai/gpt-4o-mini`。若仍失败，尝试 `openrouter/gemini-flash-1.5`。若三者均失败，agent 返回 `FailoverSummaryError`，列出所有尝试及其错误原因。

---

## 下一步

- [Sandbox](sandbox.md) — 为 agent 隔离 shell 命令执行
- [Agent 团队](../agent-teams/what-are-teams.md) — Track 和 Hint 最活跃的多 agent 协调
- [定时任务与 Cron](scheduling-cron.md) — cron lane 请求如何通过 Track 路由

<!-- goclaw-source: 392f0fda | 更新: 2026-05-21 -->
