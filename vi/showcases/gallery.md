> Bản dịch từ [English version](/gallery)

# Thư viện

> Ví dụ thực tế và các kịch bản deploy cho GoClaw.

## Tổng quan

Trang này giới thiệu cách GoClaw có thể được deploy trong các tình huống khác nhau — từ bot Telegram cá nhân đến nền tảng team đa tenant. Hãy dùng những ví dụ này làm điểm khởi đầu cho thiết lập của riêng bạn.

GoClaw lưu agent và channel trong database. Mỗi kịch bản hiển thị body của các API request; bạn có thể nhập các giá trị tương tự trong dashboard. `agent_id` của channel là UUID của agent, được trả về khi bạn tạo agent.

## Các Kịch bản Deploy

### Trợ lý AI Cá nhân

Một agent duy nhất trên Telegram cho sử dụng cá nhân.

**Agent** (`POST /v1/agents`):

```jsonc
{
  "agent_key": "assistant",
  "display_name": "Assistant",
  "agent_type": "predefined",
  "provider": "openrouter",
  "model": "anthropic/claude-sonnet-4-5-20250929"
}
```

**Channel** (`POST /v1/channels/instances`):

```jsonc
{
  "name": "my-telegram",
  "channel_type": "telegram",
  "agent_id": "YOUR_AGENT_UUID",
  "credentials": { "token": "" } // từ @BotFather
}
```

**Những gì bạn có:** Trợ lý cá nhân nhớ sở thích của bạn, tìm kiếm web, chạy code, và quản lý file — tất cả qua Telegram.

### Bot Coding cho Team

Một agent predefined dùng chung cho cả nhóm phát triển trên Discord.

**Agent** (`POST /v1/agents`):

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

**Channel** (`POST /v1/channels/instances`):

```jsonc
{
  "name": "team-discord",
  "channel_type": "discord",
  "agent_id": "YOUR_AGENT_UUID",
  "credentials": { "token": "" } // từ Discord Developer Portal
}
```

**Những gì bạn có:** Trợ lý coding dùng chung với tính cách nhất quán (predefined), danh sách tool tập trung vào coding, và nhiều lần lặp tool cho các task phức tạp. Mỗi thành viên team có context cá nhân qua USER.md.

### Bot Hỗ trợ Đa Channel

Một agent có mặt trên Telegram, Discord, và WebSocket cùng lúc.

**Agent** (`POST /v1/agents`):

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

**Channels** (`POST /v1/channels/instances`, mỗi channel một request):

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

**Những gì bạn có:** Trải nghiệm hỗ trợ nhất quán qua các channel. Người dùng trên Telegram và Discord đều nói chuyện với cùng một agent có cùng nền tảng kiến thức.

### Agent Team với Delegation

Một lead agent phân công các task chuyên biệt cho các agent khác.

**Agents** (`POST /v1/agents`, mỗi agent một request):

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

Sau đó tạo team trên trang **Agent Link & Team** của dashboard, với `lead` là lead và hai agent còn lại là member.

**Những gì bạn có:** Agent lead điều phối công việc, delegate nghiên cứu cho agent chạy Gemini và các task viết lách cho agent chạy Claude. Mỗi agent dùng model phù hợp nhất cho vai trò của nó.

## Cộng đồng

Bạn có một thiết lập GoClaw muốn giới thiệu? Mở pull request để thêm vào đây.

## Tiếp theo

- [What Is GoClaw](/what-is-goclaw) — Bắt đầu từ đầu
- [Quick Start](/quick-start) — Chạy trong 5 phút
- [Configuration](/configuration) — Tài liệu tham khảo config đầy đủ

<!-- goclaw-source: 050aafc9 | cập nhật: 2026-04-09 -->
