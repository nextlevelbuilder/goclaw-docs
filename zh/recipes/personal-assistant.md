> 翻译自 [English version](/recipe-personal-assistant)

# 个人助理

> 在 Telegram 上搭建一个带记忆和自定义个性的单用户 AI 助理。

## 概览

本教程带你从零开始搭建个人助理：一个 gateway、一个 agent、一个 Telegram bot。完成后，你的助理将能跨会话记住事项，并以你赋予它的个性回应。

**所需条件：**
- GoClaw 二进制（参见[入门指南](../getting-started/)）
- 安装了 pgvector 的 PostgreSQL 数据库
- 来自 @BotFather 的 Telegram bot token
- 任意支持的 LLM provider 的 API key

## 第 1 步：运行设置向导

```bash
./goclaw onboard
```

该命令会询问你的 PostgreSQL 连接信息，然后生成 gateway token 和加密密钥，并运行迁移。

它会保存 `config.json`（无密钥）和 `.env.local`（仅密钥）。启动 gateway：

```bash
source .env.local && ./goclaw
```

在 gateway 运行时，打开第二个终端并运行设置向导：

```bash
source .env.local && ./goclaw setup
```

向导包含三个步骤：

1. **Provider** — 选择你的 LLM provider 并粘贴其 API key（OpenRouter 推荐，可访问多种模型）
2. **Agent** — 为 agent 命名，并选择其 provider 和模型
3. **Channel** — 选择 `Telegram`，粘贴你的 bot token，并将其绑定到该 agent

你也可以在 `http://localhost:18790` 的仪表盘中完成相同步骤。

## 第 2 步：了解默认配置

完成 onboarding 后，`config.json` 大致如下：

```json
{
  "agents": {
    "defaults": {
      "workspace": "~/.goclaw/workspace",
      "provider": "anthropic",
      "model": "claude-sonnet-4-5-20250929"
    }
  },
  "gateway": {
    "host": "0.0.0.0",
    "port": 18790
  },
  "tools": {
    "browser": {
      "enabled": true,
      "headless": true
    }
  }
}
```

Provider、agent 和 channel 存储在数据库中，而不是此文件中。你的 Telegram channel 默认使用 `dm_policy: "pairing"`：新用户必须经过审批，bot 才会响应，可防止陌生人使用你的 bot。

## 第 3 步：配对你的 Telegram 账号

在 Telegram 上向你的 bot 发送任意消息，它会回复一个配对码。在 Web 仪表盘（`http://localhost:18790`）的 **Nodes** 页面审批该配对码，或在终端中审批：

```bash
./goclaw pairing approve ABCD1234
```

审批通过后，bot 就会响应你的消息。

也可以使用 `./goclaw agent chat` 直接在终端中聊天，无需配对。

## 第 4 步：自定义个性（SOUL.md）

你的 agent 有一个定义其个性的 `SOUL.md` 文件。可在仪表盘中编辑：

进入**Agents → 你的 agent → Files 标签 → SOUL.md** 并内联编辑。例如：

```markdown
You are a sharp, direct research partner. You prefer short answers over long explanations
unless the user explicitly asks to dig deeper. You have a dry sense of humor.
You never hedge with "I think" or "I believe" — just state your answer.
```

完成后点击**保存**。

<details>
<summary><strong>通过 API</strong></summary>

Agent 文件通过 WebSocket RPC 编辑。连接到 `ws://localhost:18790/ws`，完成认证，然后发送（`agentId` 是你的 agent 的 key）：

```json
{
  "type": "req",
  "id": "2",
  "method": "agents.files.set",
  "params": {
    "agentId": "assistant",
    "name": "SOUL.md",
    "content": "You are a sharp, direct research partner. You prefer short answers over long explanations unless the user explicitly asks to dig deeper. You have a dry sense of humor. You never hedge with \"I think\" or \"I believe\" — just state your answer."
  }
}
```

</details>

完整 SOUL.md 参考参见[编辑个性](/editing-personality)。

## 第 5 步：启用记忆

新 agent 默认启用记忆功能。GoClaw 将记忆存储在 PostgreSQL 中，并使用 pgvector 进行混合搜索。Agent 通过 `write_file` 和 `edit` 将笔记写入记忆文件，并通过 `memory_search` 查找。如需向量搜索，请在 OpenAI 兼容 provider 的设置中启用 **Embedding**。

发送消息验证记忆是否工作："记住我更喜欢 Python 而不是 JavaScript。"然后在后续会话中问："我更喜欢哪种编程语言？" — agent 会从记忆中回忆。

也可在仪表盘中查看：进入**Agents → 你的 agent**，确认记忆配置显示为已启用。

## 可选：个性化你的 agent

在仪表盘**Agents → 你的 agent**下还可以配置几项额外设置：

- **Emoji：** 通过 agent 详情页的 emoji 选择器设置图标——显示在 agent 列表和聊天界面
- **技能学习：**（仅限预定义 agent）开启**技能学习**，让 agent 在完成复杂任务后将可复用的工作流捕获为技能。设置提示间隔以控制 agent 建议创建技能的频率。

## 常见问题

| 问题 | 解决方案 |
|---------|----------|
| Bot 在 Telegram 中不响应 | 检查 `dm_policy`。使用 `"pairing"` 时，所有者必须审批 bot 发给你的配对码。设置 `"open"` 可跳过配对。 |
| 记忆不工作 | 确认该 agent 已启用记忆，且有 provider 启用了 embedding。检查 gateway 日志中的 embedding 错误。 |
| "No provider configured" 错误 | 在仪表盘中或使用 `./goclaw setup` 添加 provider，并检查你的 agent 是否使用它。 |
| Bot 响应所有人 | 在 Telegram channel 的配置中设置 `dm_policy: "allowlist"` 和 `allow_from: ["YOUR_NUMERIC_USER_ID"]`。用户名不会匹配。 |

## 下一步

- [编辑个性](/editing-personality) — 自定义 SOUL.md、IDENTITY.md、USER.md
- [Telegram Channel](/channel-telegram) — 完整 Telegram 配置参考
- [团队聊天机器人](/recipe-team-chatbot) — 为不同任务添加专家 agent
- [多 Channel 设置](/recipe-multi-channel) — 同时在 Discord 和 WebSocket 上使用同一 agent

<!-- goclaw-source: 050aafc9 | 更新: 2026-04-09 -->
