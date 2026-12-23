> 翻译自 [English version](#showcases-gallery)

# 展示案例

> GoClaw 的真实应用场景和部署示例。

## 概览

本页展示 GoClaw 在不同场景下的部署方式——从个人 Telegram bot 到多租户团队平台。以这些示例作为你自己配置的起点。

GoClaw 将 agent 和 channel 存储在数据库中。每个场景都展示 API 请求体；你也可以在仪表盘中输入相同的值。Channel 的 `agent_id` 是 agent 的 UUID，在创建 agent 时返回。

## 部署场景

### 个人 AI 助理

用于个人使用的单 agent Telegram bot。

**Agent**（`POST /v1/agents`）：

```jsonc
{
  "agent_key": "assistant",
  "display_name": "Assistant",
  "agent_type": "predefined",
  "provider": "openrouter",
  "model": "anthropic/claude-sonnet-4-5-20250929"
}
```

**Channel**（`POST /v1/channels/instances`）：

```jsonc
{
  "name": "my-telegram",
  "channel_type": "telegram",
  "agent_id": "YOUR_AGENT_UUID",
  "credentials": { "token": "" } // 来自 @BotFather
}
```

**你将获得：** 一个能记住你的偏好、搜索网页、运行代码和管理文件的个人助理——全程通过 Telegram。

### 团队编程 Bot

在 Discord 上共享给开发团队使用的预定义 agent。

**Agent**（`POST /v1/agents`）：

```jsonc
{
  "agent_key": "code-bot",
  "display_name": "Code Bot",
  "agent_type": "predefined",
  "provider": "anthropic",
  "model": "claude-opus-4-6",
  "tools_config": {
    "allow": ["read_file", "write_file", "list_files", "edit", "exec", "web_search", "web_fetch", "memory_search", "memory_get", "skill_search", "use_skill"]
  },
  "max_tool_iterations": 50
}
```

**Channel**（`POST /v1/channels/instances`）：

```jsonc
{
  "name": "team-discord",
  "channel_type": "discord",
  "agent_id": "YOUR_AGENT_UUID",
  "credentials": { "token": "" } // 来自 Discord Developer Portal
}
```

**你将获得：** 具有一致个性（预定义）的共享编程助理，专注于编程的工具列表，较大的工具迭代次数应对复杂任务。每位团队成员通过 USER.md 获得个人上下文。

### 多 Channel 客服 Bot

一个 agent 同时在 Telegram、Discord 和 WebSocket 上可用。

**Agent**（`POST /v1/agents`）：

```jsonc
{
  "agent_key": "support-bot",
  "display_name": "Support Bot",
  "agent_type": "predefined",
  "provider": "anthropic",
  "model": "claude-sonnet-4-5-20250929",
  "tools_config": {
    "allow": ["message", "web_search", "web_fetch", "memory_search", "memory_get", "skill_search", "use_skill"]
  }
}
```

**Channels**（`POST /v1/channels/instances`，每个 channel 一个请求）：

```jsonc
{
  "name": "support-telegram",
  "channel_type": "telegram",
  "agent_id": "YOUR_AGENT_UUID",
  "credentials": { "token": "" } // Telegram bot token
}
```

```jsonc
{
  "name": "support-discord",
  "channel_type": "discord",
  "agent_id": "YOUR_AGENT_UUID",
  "credentials": { "token": "" } // Discord bot token
}
```

**你将获得：** 跨 channel 一致的支持体验。Telegram 和 Discord 上的用户与拥有相同知识库的同一 agent 对话。

### 带委托的 Agent 团队

一个 lead agent 将专项任务委托给其他 agent。

**Agents**（`POST /v1/agents`，每个 agent 一个请求）：

```jsonc
{
  "agent_key": "lead",
  "display_name": "Lead",
  "agent_type": "predefined",
  "provider": "anthropic",
  "model": "claude-opus-4-6"
}
```

```jsonc
{
  "agent_key": "researcher",
  "display_name": "Researcher",
  "agent_type": "predefined",
  "provider": "openrouter",
  "model": "google/gemini-2.5-pro",
  "tools_config": {
    "allow": ["read_file", "write_file", "list_files", "web_search", "web_fetch", "memory_search", "memory_get", "team_tasks"]
  }
}
```

```jsonc
{
  "agent_key": "writer",
  "display_name": "Writer",
  "agent_type": "predefined",
  "provider": "anthropic",
  "model": "claude-sonnet-4-5-20250929",
  "tools_config": {
    "allow": ["read_file", "write_file", "list_files", "edit", "web_search", "web_fetch", "team_tasks"]
  }
}
```

然后在仪表盘的 **Agent Link & Team** 页面创建团队，将 `lead` 设为 lead，另外两个 agent 设为成员。

**你将获得：** Lead agent 协调工作，将调研任务委托给 Gemini 驱动的 agent，将写作任务委托给 Claude 驱动的 agent。每个 agent 使用最适合其角色的模型。

## 社区

有你想分享的 GoClaw 部署案例？欢迎提交 pull request 添加到这里。

## 下一步

- [GoClaw 是什么](/what-is-goclaw) — 从头开始了解
- [快速开始](/quick-start) — 5 分钟内跑起来
- [配置](/configuration) — 完整配置参考

<!-- goclaw-source: 050aafc9 | 更新: 2026-04-09 -->
