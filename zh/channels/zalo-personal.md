> 翻译自 [English version](/channel-zalo-personal)

# Zalo 个人 Channel

使用逆向工程协议（zcago）的非官方个人 Zalo 账号集成。支持 DM 和群组，采用严格访问控制。

## 警告：使用风险自负

Zalo 个人使用**非官方逆向工程协议**。你的账号随时可能被 Zalo 锁定、封禁或限制。**不建议**用于生产 bot。正式集成请使用 [Zalo OA](/channel-zalo-oa)。

启动时会记录安全警告：`security.unofficial_api`。

## 设置

**前置条件：**
- 个人 Zalo 账号
- 手机上的 Zalo 应用，用于扫描登录 QR 码

**启用 Zalo 个人：**

1. 在 dashboard 中进入 **Channels → Add Channel**，选择 Zalo Personal
2. 选择 agent 并创建实例
3. 使用 Zalo 应用扫描 QR 码

GoClaw 将登录会话保存为实例的凭据（`imei`、`cookie`、`userAgent` 以及可选的 `language`）并启动 channel。你无需输入手机号或密码。

实例 `config` 示例：

```json
{
  "dm_policy": "allowlist",
  "group_policy": "allowlist",
  "allow_from": ["friend_zalo_id", "group_chat_id"]
}
```

`config.json` 中的 `channels.zalo_personal` 配置块不会启动 channel。

## 配置

这些配置项放在 channel 实例的 `config` 中。`enabled` 是实例本身的字段：

| 配置项 | 类型 | 默认值 | 说明 |
|-----|------|---------|-------------|
| `enabled` | bool | true | 启用/禁用 channel |
| `allow_from` | list | -- | 用户/群组 ID 白名单 |
| `dm_policy` | string | `"allowlist"` | `pairing`、`allowlist`、`open`、`disabled`（严格默认值） |
| `group_policy` | string | `"allowlist"` | `open`、`allowlist`、`disabled`（严格默认值） |
| `require_mention` | bool | true | 群组中是否需要提及 bot |
| `block_reply` | bool | -- | 覆盖 gateway block_reply（nil=继承） |
| `chat_behavior` | object | -- | 为此 channel 覆盖 gateway 的[拟人化投递](/channels-overview#human-like-delivery)（nil = 继承） |

## 功能特性

### 与 Zalo OA 的对比

| 方面 | Zalo OA | Zalo 个人 |
|--------|---------|---------------|
| 协议 | 官方 Bot API | 逆向工程（zcago） |
| 账号类型 | 官方账号 | 个人账号 |
| DM 支持 | 是 | 是 |
| 群组支持 | 否 | 是 |
| 默认 DM 策略 | `pairing` | `allowlist`（严格） |
| 默认群组策略 | 无 | `allowlist`（严格） |
| 认证方式 | API key | QR 码登录 |
| 风险等级 | 无 | 高（账号可能被封禁） |
| 推荐用途 | 正式 bot | 仅限开发/测试 |

### DM 和群组支持

与 Zalo OA 不同，个人版支持 DM 和群组：

- DM：与个人用户的直接对话
- 群组：群聊（Zalo 聊天群组）
- 默认策略**严格**：DM 和群组均为 `allowlist`

通过 `allow_from` 显式允许用户/群组：

```json
{
  "allow_from": [
    "user_zalo_id_1",
    "user_zalo_id_2",
    "group_chat_id_3"
  ]
}
```

### 认证

使用 Zalo 应用扫描 QR 码登录。GoClaw 会存储生成的会话，并在重启时复用。

**QR 重新认证**：通过 QR 扫描重新认证（如 session 过期后），GoClaw 在启动新 QR 流程前安全取消上一个 session。此竞态安全取消防止重复 session 同时运行，避免登录尝试冲突。

### 媒体处理

媒体发送包含写入后验证——文件在发送到 Zalo API 前确认已写入磁盘。

### 韧性

连接失败时：
- 最多 10 次重启尝试
- 指数退避：2s → 最大 60s
- 错误码 3000 的特殊处理：60 秒初始延迟（重复会话——该账号已在其他地方连接）
- 每个线程的 Typing 控制器（本地 key）

## 故障排查

| 问题 | 解决方案 |
|-------|----------|
| "Account locked" | 你的账号被 Zalo 限制。这在 bot 集成中经常发生。请改用 Zalo OA。 |
| "Invalid credentials" | 已保存的会话已过期或被撤销。请在 dashboard 中使用 QR 码重新登录。 |
| 未收到消息 | 检查 `allow_from` 是否包含发送者。验证 DM/群组策略不是 `disabled`。 |
| Bot 持续断连 | 检查日志中的代码 3000（重复会话）。关闭使用同一账号的其他会话，例如 Zalo Web 或另一个 GoClaw 实例。 |
| "Unofficial API"警告 | 此为预期行为。承认风险后仅用于开发/测试。 |

## 下一步

- [概览](/channels-overview) — Channel 概念和策略
- [Zalo OA](/channel-zalo-oa) — 官方 Zalo 集成（推荐）
- [Telegram](/channel-telegram) — Telegram bot 设置
- [Browser Pairing](/channel-browser-pairing) — 配对流程

<!-- goclaw-source: fabe86b3 | 更新: 2026-06-28 -->
