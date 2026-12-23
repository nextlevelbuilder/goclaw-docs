> 翻译自 [English version](/template-tools)

# TOOLS.md 模板

> 用于环境特定工具详情的本地笔记文件——摄像头名称、SSH 主机、TTS 声音、设备昵称。

## 概览

`TOOLS.md` 是你的 agent 的**你的设置备忘单**。技能定义工具_通常_如何工作；此文件记录你环境独有的具体信息。

GoClaw **不会**将此文件加载到系统提示中。创建 agent 时不会初始化它，也无法通过仪表盘或 `agents.files.set` 设置它。Agent 工作区中的 `TOOLS.md` 是普通文件：agent 只有通过 `read_file` 读取时才能看到它。

要使用这些笔记，请选择其一：
- **始终在提示中**：将其放入 `AGENTS.md` 或 `CAPABILITIES.md`，它们会作为上下文文件加载
- **按需读取**：将 `TOOLS.md` 保留在工作区中，并在 `AGENTS.md` 中告诉 agent 在需要环境详情时读取它

此文件故意是自由格式的——添加任何有助于 agent 完成工作的内容。

---

## 默认模板

```markdown
# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics —
the stuff that's unique to your setup.

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Examples

### Cameras

- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH

- home-server → 192.168.1.100, user: admin

### TTS

- Preferred voice: "Nova" (warm, slightly British)
- Default speaker: Kitchen HomePod

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can
update skills without losing your notes, and share skills without leaking
your infrastructure.

---

Add whatever helps you do your job. This is your cheat sheet.
```

---

## 自定义示例

家庭自动化 agent 的 TOOLS.md：

```markdown
# TOOLS.md - Local Notes

## Cameras

- living-room → 192.168.1.50, wide angle, covers couch + TV area
- front-door → 192.168.1.51, motion-triggered, 1080p
- garage → 192.168.1.52, offline Mon nights (maintenance window)

## SSH Hosts

- home-server → 192.168.1.100, user: admin, key: ~/.ssh/home.pem
- nas → 192.168.1.200, user: pi, Samba share at /mnt/data
- vps → 45.67.89.100, user: ubuntu (public-facing services)

## TTS

- Preferred voice: "Nova"
- Living room speaker: "HomePod Living Room"
- Bedroom speaker: "HomePod Mini Bedroom"

## Device Nicknames

- "my laptop" → MacBook Pro M3, hostname: thieunv-mbp
- "my phone" → iPhone 15 Pro
- "the TV" → Samsung Frame 65", controllable via exec + cec-client

## Smart Home

- Lights: use `exec hass-cli` with entity IDs from Home Assistant
- Thermostat entity: climate.ecobee_main
- Presence sensor: binary_sensor.thieunv_home
```

---

## 使用建议

- **保持更新** — 过时的条目会让 agent 困惑。删除不再拥有的设备。
- **具体一点** — "192.168.1.100, user: admin" 比 "home server" 更有用
- **不要在这里放密钥** — SSH key、密码、API token 应放在环境变量或密钥管理器中，而不是纯文本 markdown 文件
- **子 agent 和 cron 任务** — 它们同样不会自动看到此文件；请在任务或 cron 消息中包含所需详情，或告诉 agent 读取该文件

---

## 下一步

- [上下文文件](../../../agents/context-files.md) — 上下文文件及其加载顺序
- [系统提示结构](/system-prompt-anatomy) — 每种提示模式加载哪些上下文文件
- [AGENTS.md 模板](/template-agents) — 引用工具的操作指令

<!-- goclaw-source: 050aafc9 | 更新: 2026-04-09 -->
