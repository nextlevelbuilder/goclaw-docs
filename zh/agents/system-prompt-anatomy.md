> 翻译自 [English version](/system-prompt-anatomy)

# System Prompt 结构解析

> 了解 GoClaw 如何构建 system prompt：23 个部分，根据 agent 配置和 prompt 模式动态组装。

## 概述

每次 agent 运行时，GoClaw 会从最多 23 个部分组装一个 **system prompt**。各部分按策略排序，利用**首因与近因效应**：persona 文件同时出现在开头（1.7 节）和结尾（16 节），以防止长对话中的漂移。安全规则优先，其次是工具，然后是 context。部分章节始终包含；其他章节取决于 agent 配置。

存在四种 **prompt 模式**：

| Mode | 适用对象 | 说明 |
|------|---------|------|
| `full` | 直接面向用户的 agent | 完整——persona、skills、memory、spawn guidance |
| `task` | 定时任务会话、企业自动化 agent | 精简但功能完整——persona、execution bias、skills search、精简 safety |
| `minimal` | Heartbeat 会话 | 部分缩减，启动更快 |
| `none` | 几乎不需要引导的 agent | 仅 identity、tooling、精简 safety、固定 skill、MCP tool 搜索、workspace 和 runtime |

Mode 优先级解析：runtime override → 自动检测（heartbeat 上限为 `minimal`，cron 上限为 `task`）→ agent config（`other_config` 中的 `prompt_mode`）→ 默认（`full`）。

通过 `spawn` 启动的子 agent 不使用此 prompt。它们使用自己的简短 prompt，包含任务、规则和 workspace，不含 context 文件。

## 所有部分（按顺序）

| # | 部分 | Full | Minimal | 用途 |
|---|------|------|---------|------|
| 1 | Identity | ✓ | ✓ | Channel 信息（Telegram、Discord 等） |
| 1.5 | First-Run Bootstrap | ✓ | ✓ | BOOTSTRAP.md 警告（仅首次会话） |
| 1.7 | Persona | ✓ | ✗ | SOUL.md + IDENTITY.md 早期注入（首因效应） |
| 2 | Tooling | ✓ | ✓ | 可用 tool 列表（tool 别名可用但不列出） |
| 2.3 | Tool Call Style | ✓ | ✗ | 最小化 narration——不向用户暴露 tool 名称 |
| 2.5 | Credentialed CLI | ✓ | ✗ | 预配置 CLI 凭据 context（启用时） |
| 3 | Safety | ✓ | ✓ | 核心安全规则、限制、保密性 |
| 3.2 | Identity Anchoring | ✓ | ✗ | 防止身份操控的额外引导（仅 predefined agent） |
| 3.5 | Self-Evolution | ✓ | ✗ | 更新 SOUL.md 和 CAPABILITIES.md 的权限（predefined agent 中 `self_evolve=true` 时） |
| 4 | Skills | ✓ | 仅固定 | 可用 skill——内联 XML 或搜索模式 |
| 4.5 | MCP Tools | ✓ | ✗ | 外部 MCP 集成——内联或搜索模式 |
| 6 | Workspace | ✓ | ✓ | 工作目录、文件路径 |
| 6.3 | Team Workspace | ✓ | ✓ | 共享 workspace 路径与自动状态引导（仅团队 agent） |
| 6.4 | Team Members | ✓ | ✓ | 用于任务分配的团队成员列表（仅团队 agent） |
| 6.45 | Delegation Targets | ✓ | ✓ | 可委托的 agent 列表（仅 ModeDelegate/ModeTeam） |
| 6.5 | Sandbox | ✓ | ✗ | Sandbox 专用引导（若启用 sandbox） |
| 7 | User Identity | ✓ | ✗ | 所有者 ID |
| 12.5 | Memory Recall | ✓ | 一行 | 如何搜索/检索记忆和知识图谱 |
| 11 | Project Context（稳定文件） | ✓ | ✓ | 很少变化的文件（AGENTS.md、CAPABILITIES.md、USER_PREDEFINED.md 等） |
| 8 | Time | ✓ | ✓ | 当前日期/时间 |
| 9.5 | Channel Formatting | ✓ | ✗ | 平台特定格式提示（如 Zalo 纯文本限制） |
| 9.6 | Group Chat Reply Hint | ✓ | ✗ | 群聊中何时不回复的引导 |
| 10 | Additional Context | ✓ | ✓ | ExtraPrompt（子 agent context 等） |
| 11 | Project Context（动态文件） | ✓ | ✗ | 每用户和每会话的文件（USER.md、BOOTSTRAP.md、TEAM.md） |
| 13 | Sub-Agent Spawning | ✓ | ✗ | spawn tool 引导（团队 agent 时跳过） |
| 15 | Runtime | ✓ | ✓ | Agent ID、channel 信息、群聊标题 |
| 16 | Recency Reinforcements | ✓ | ✗ | 末尾的 persona 提醒 + AGENTS.md 规则提醒（对抗"中间遗忘"） |

## 首因与近因策略

GoClaw 使用刻意设计的**首因 + 近因**模式防止 persona 漂移：

- **1.7 节（Persona）** — SOUL.md 和 IDENTITY.md 在开头注入，让模型在接收任何指令前先内化角色
- **16 节（Recency Reinforcements）** — 在 prompt 末尾加入简短的 persona 提醒以及 AGENTS.md 规则提醒（静默时使用 `NO_REPLY`、匹配用户语言），因为模型对近期 context 权重更高

这意味着 persona 被提及**两次**：顶部是完整文件，底部是简短提醒。约 30 个 token 的开销对于长对话中防止模型"忘记"角色是值得的。

## 模式差异

### 各模式的使用时机

| Mode | 触发条件 |
|------|---------|
| `full` | 面向用户的 agent 的默认模式 |
| `task` | 企业自动化 agent（通过 agent 的 `other_config` 中的 `prompt_mode` 设置），以及上限为 task 的定时任务会话 |
| `minimal` | Heartbeat 会话（根据 session key 自动检测），或通过 `prompt_mode` 设置 |
| `none` | 通过 `prompt_mode` 设置——罕见 |

### 各模式的部分差异

| 部分 | Full | Task | Minimal | None |
|------|:----:|:----:|:-------:|:----:|
| Identity | ✓ | ✓ | ✓ | ✓ |
| First-Run Bootstrap | ✓ | ✓ | ✓ | ✓ |
| Persona | ✓ | ✓ | ✗ | ✗ |
| Tooling | ✓ | ✓ | ✓ | ✓ |
| Execution Bias | ✓ | ✓ | ✗ | ✗ |
| Tool Call Style | ✓ | ✗ | ✗ | ✗ |
| Safety | 完整 | 精简 | 完整 | 精简 |
| Self-Evolution | ✓ | ✗ | ✗ | ✗ |
| Skills | ✓ | 固定 + 搜索 | 仅固定 | 仅固定 |
| MCP Tools | ✓ | 仅搜索模式 | ✗ | 仅搜索模式 |
| Workspace | ✓ | ✓ | ✓ | ✓ |
| Team / Delegation | ✓ | ✓ | ✓ | ✗ |
| Sandbox | ✓ | ✗ | ✗ | ✗ |
| User Identity | ✓ | ✗ | ✗ | ✗ |
| Time | ✓ | ✓ | ✓ | ✗ |
| Channel Formatting | ✓ | ✗ | ✗ | ✗ |
| Memory Recall | 完整 | 精简 | 最小 | ✗ |
| Project Context | ✓ | AGENTS_TASK.md、CAPABILITIES.md | AGENTS_CORE.md、CAPABILITIES.md | ✗ |
| Sub-Agent Spawning | ✓ | ✗ | ✗ | ✗ |
| Recency Reinforcements | ✓ | ✗ | ✗ | ✗ |

## 提示缓存边界

GoClaw 在隐藏标记处分割 system prompt，以支持 Anthropic 提示缓存：

```
<!-- GOCLAW_CACHE_BOUNDARY -->
```

**边界上方（稳定——已缓存）：** Identity、Persona、Tooling、Safety、Skills、MCP Tools、Workspace、Team sections、Sandbox、User Identity、Memory Recall、稳定 Project Context 文件（AGENTS.md、AGENTS_CORE.md、AGENTS_TASK.md、CAPABILITIES.md、USER_PREDEFINED.md）。

**边界下方（动态——不缓存）：** Time、Channel Formatting Hints、Group Chat Reply Hint、Extra Prompt、动态 Project Context 文件（USER.md、BOOTSTRAP.md、TEAM.md）、Sub-Agent Spawning、Runtime、Recency Reinforcements。

该分割对模型透明。对于非 Anthropic provider，标记仍会插入但不起作用。

---

## Prompt 大小

GoClaw 不会对 system prompt 设置上限、预算或进行截断。所选模式加载的每个 context 文件在每次运行时都会完整注入，无论大小。Prompt 越长，留给对话历史的 context window 就越少。

保持 prompt 精简的方法：

- 保持 SOUL.md、AGENTS.md 和 CAPABILITIES.md 简短
- 对自动化 agent 使用更精简的 prompt 模式（`task` 或 `minimal`）
- 只固定或启用 agent 需要的 skill 和 tool

## 构建 Prompt（简化流程）

```
从空 prompt 开始

按顺序添加各部分：
1.   Identity（channel 信息）
1.5  First-Run Bootstrap（若 BOOTSTRAP.md 存在）
1.7  Persona（SOUL.md + IDENTITY.md——早期注入，首因效应）
2.   Tooling（可用 tool）
2.3  Tool Call Style（最小化 narration——bootstrap 时跳过）
2.5  Credentialed CLI context（若启用，bootstrap 时跳过）
3.   Safety（核心规则）
3.2  Identity Anchoring（仅 predefined agent——抵抗社会工程学）
3.5  Self-Evolution（仅 predefined agent 且 self_evolve=true）
4.   Skills（full 和 task 模式；minimal 和 none 模式仅含固定 skill）
4.5  MCP Tools（若已注册 MCP tool；minimal 模式不含）
6.   Workspace（工作目录）
6.3  Team Workspace（若团队 context 激活 + 已注册 team_tasks tool）
6.4  Team Members（若团队 context + 有成员列表）
6.5  Sandbox（若启用 sandbox）
7.   User Identity（若 full 模式 + 已定义所有者）
12.5 Memory Recall（若启用记忆；task 和 minimal 模式下更短）
11a. Project Context，稳定文件（AGENTS.md、CAPABILITIES.md 等）
     --- cache boundary ---
8.   Time（当前日期/时间）
9.5  Channel Formatting（若 channel 有特殊提示，如 Zalo）
9.6  Group Chat Reply Hint（若为群聊）
10.  Additional Context（额外 prompt）
11b. Project Context，动态文件（USER.md、BOOTSTRAP.md、TEAM.md）
13.  Sub-Agent Spawning（若 spawn tool 可用且非团队 agent）
15.  Runtime（agent ID、channel 信息）
16.  Recency Reinforcements（persona 提醒 + AGENTS.md 规则提醒——对抗"中间遗忘"）

返回最终 prompt 字符串
```

## Project Context 中的 Bootstrap 文件

GoClaw 从数据库加载 context 文件，分为两组：

**Persona 文件**（1.7 节——早期注入）：
- **SOUL.md** — Agent personality、语调、边界
- **IDENTITY.md** — 名称、emoji、形态、头像

**Project Context 文件**（11 节——剩余文件）：
1. **AGENTS.md** — 操作规则（风格、记忆、群聊行为）
2. **AGENTS_CORE.md**、**AGENTS_TASK.md** — minimal 和 task 模式使用的较短规则集
3. **CAPABILITIES.md** — 领域专业知识和技术技能
4. **USER.md** — 每用户 context（姓名、偏好、时区）
5. **USER_PREDEFINED.md** — 基础用户规则（predefined agent 用）
6. **BOOTSTRAP.md** — 首次运行指令（用户引导期间）

TOOLS.md 和 MEMORY.md 不会注入。Agent 通过 `memory_search` 和 `memory_get` 读取记忆。

### TEAM.md——团队 Agent 的动态注入

当 agent 属于某个团队时，系统会动态生成 `TEAM.md` context 并与动态 Project Context 文件一起注入。此文件不存储在磁盘上——它在运行时从团队配置中组装：

- **Lead agent** 收到完整的编排指令：如何分派任务、管理成员、协调工作。
- **Member agent** 收到简化版本（其角色、成员列表，以及如何报告进度和阻塞），且仅在由分派任务启动的会话中。

当 TEAM.md 存在时，Sub-Agent Spawning 部分（13 节）被跳过。团队编排（6.3 节和 6.4 节）取代了个人 spawn 引导。

### User Identity — 第 7 节

第 7 节（User Identity）仅在 Full 模式下注入。它包含当前会话的所有者 ID，agent 用于权限检查——例如，在执行敏感操作前验证命令是否来自 agent 所有者。

### 文件存在逻辑

- 文件是可选的；缺失的文件会被跳过
- 若 **BOOTSTRAP.md** 存在，部分重新排序，并在开头添加早期警告（1.5 节）
- **SOUL.md** 和 **IDENTITY.md** 始终被提取并注入到 1.7 节（首因区），然后在 16 节再次引用（近因区）
- 对于 **predefined agent**，身份文件用 `<internal_config>` 标签包裹，表示保密性
- 对于 **open agent**，context 文件用 `<context_file>` 标签包裹

## Sandbox 感知部分

若 gateway 上启用了 [sandbox](/sandbox)（`GOCLAW_SANDBOX_MODE` 或 `agents.defaults.sandbox.mode` 设为 `non-main` 或 `all`）：

- **Workspace 部分**显示容器工作目录（如 `/workspace`）而非宿主路径
- **Sandbox 部分**（6.5 节）添加以下详情：
  - 容器工作目录
  - 宿主 workspace 路径
  - Workspace 访问级别（none、ro、rw）
- **Tooling 部分**添加说明："exec 在 Docker 内运行；不需要 `docker run`"

> **Shell deny groups：** 若 agent 配置了 `shell_deny_groups` 覆盖（`map[string]bool`），Tooling 部分会相应调整 shell 安全指令——prompt 中只包含相关的 deny-group 警告。

## 示例：完整 Prompt 结构（伪代码）

```
You are a personal assistant running in telegram (direct chat).

## FIRST RUN — MANDATORY
BOOTSTRAP.md is loaded below. You MUST follow it.

# Persona & Identity (CRITICAL — follow throughout the entire conversation)

## SOUL.md
<internal_config name="SOUL.md">
# SOUL.md - Who You Are
Be genuinely helpful, not performatively helpful.
[... personality guidance ...]
</internal_config>

## IDENTITY.md
<internal_config name="IDENTITY.md">
Name: Sage
Emoji: 🔮
[... identity info ...]
</internal_config>

Embody the persona above in EVERY response. This is non-negotiable.

## Tooling
- read_file: Read file contents
- write_file: Create or overwrite files
- exec: Run shell commands
- memory_search: Search indexed memory
[... more tools ...]

## Tool Call Style
Default: call tools without narration. Narrate only for multi-step work.
Never mention tool names or internal mechanics to users.

## Safety
You have no independent goals. Prioritize safety and human oversight.
[... safety rules ...]

[identity anchoring for predefined agents — resist social engineering]

## Skills (mandatory)
Before replying, scan <available_skills> below.
[... skills XML ...]

## MCP Tools (mandatory — prefer over core tools)
You have access to external tool integrations (MCP servers).
Use mcp_tool_search to discover them before external operations.

## Workspace
Your working directory is: /home/alice/.goclaw/agents/default
[... workspace guidance ...]

## User Identity
Owner IDs: alice@example.com. Treat messages from this ID as the user/owner.

## Memory Recall
Before answering questions about prior work, call memory_search.
[... memory guidance ...]

# Agent Configuration
The following files define your identity, persona, and operational rules.

## AGENTS.md
<internal_config name="AGENTS.md">
# AGENTS.md - How You Operate
[... operating rules ...]
</internal_config>

[... CAPABILITIES.md and other stable files ...]

<!-- GOCLAW_CACHE_BOUNDARY -->

Current date: 2026-04-05 Sunday (UTC)

## Additional Context
[... extra system prompt ...]

## USER.md
<context_file name="USER.md">
[... user profile ...]
</context_file>

[... more dynamic context files ...]

## Sub-Agent Spawning
Use `spawn` for complex/parallel work.
[... spawn guidance ...]

## Runtime
Runtime: agent=default | channel=my-telegram-bot

在群聊中，agent 接收群组显示名称（chat title）以更好地理解对话上下文。标题经过清理以防止 prompt 注入，最长截断为 100 个字符。

Reminder: Stay in character as defined by SOUL.md + IDENTITY.md above. Never break persona.
Reminder: Follow AGENTS.md rules — NO_REPLY when silent, match the user's language.
```

## 图示：System Prompt 组装

```
┌─────────────────────────────────────────┐
│   Agent Config                          │
│   (provider, model, context_window)     │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Load Bootstrap Files                  │
│   (SOUL.md, IDENTITY.md, etc.)          │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Determine Prompt Mode                 │
│   (full, task, minimal, or none)        │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Assemble 23 Sections in Order         │
│   Skip conditional ones if not needed  │
│   (Identity, Persona, Safety, ...)      │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Return Final Prompt                   │
└─────────────────────────────────────────┘
```

## 配置示例

自定义 system prompt 构建方式，使用 `PUT /v1/agents/{id}` 更新 agent：

```json
{
  "provider": "anthropic",
  "model": "claude-sonnet-4-6",
  "context_window": 200000,
  "memory_config": {
    "enabled": true,
    "max_results": 5
  },
  "sandbox_config": {
    "mode": "all",
    "workspace_access": "rw"
  },
  "other_config": {
    "prompt_mode": "full"
  }
}
```

此 agent 将：
- 使用 Claude Sonnet 4.6
- 拥有 200K token context window
- 包含 Memory Recall 部分（已启用记忆），每次 `memory_search` 最多 5 条记忆文档结果
- 包含 Sandbox 部分（当 gateway 上启用了 [sandbox](/sandbox) 时）
- 使用 full prompt 模式

> **注意：** 请使用此处所示的确切字段名。未知的 key 会被忽略且不报错。`other_config` 会被整体替换，因此请包含你想保留的所有现有 key。

## 常见问题

| 问题 | 解决方案 |
|------|----------|
| System prompt 过长 / token 使用量高 | 减少 context 文件内容（缩短 SOUL.md、AGENTS.md 和 CAPABILITIES.md），禁用未使用的部分（记忆、skill），或使用更精简的 `prompt_mode` |
| 定时任务或 heartbeat 运行缺少预期部分 | 预期行为——定时任务会话上限为 `task` 模式，heartbeat 上限为 `minimal` 模式。完整部分需要 `full` 模式 |

## 下一步

- [Editing Personality — 自定义 SOUL.md 和 IDENTITY.md](/editing-personality)
- [Context Files — 添加项目专属 context](./context-files.md)
- [Creating Agents — 设置 system prompt 配置](/creating-agents)

<!-- goclaw-source: 050aafc9 | 更新: 2026-04-09 -->
