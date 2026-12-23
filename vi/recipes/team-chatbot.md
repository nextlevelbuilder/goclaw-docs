> Bản dịch từ [English version](/recipe-team-chatbot)

# Team Chatbot

> Team đa agent với lead điều phối và các sub-agent chuyên biệt cho các task khác nhau.

## Tổng quan

Recipe này xây dựng một team gồm ba agent: một lead xử lý hội thoại và phân công, cộng thêm hai chuyên gia (researcher và coder). Người dùng chỉ nói chuyện với lead — lead quyết định khi nào cần gọi chuyên gia. Team dùng hệ thống delegation tích hợp của GoClaw, nên lead có thể chạy các chuyên gia song song và tổng hợp kết quả.

**Bạn cần:**
- Một gateway đang hoạt động (chạy `./goclaw onboard` trước)
- Truy cập web dashboard tại `http://localhost:18790`
- Ít nhất một LLM provider đã cấu hình

## Bước 1: Tạo các agent chuyên gia

Các chuyên gia phải là agent **predefined** — chỉ agent predefined mới có thể nhận delegation.

Mở web dashboard và vào **Agents → Create Agent**. Tạo hai chuyên gia:

**Agent researcher:**
- **Key:** `researcher`
- **Display name:** Research Specialist
- **Type:** Predefined
- **Provider / Model:** Chọn provider và model bạn muốn
- **Description:** "Deep research specialist. Searches the web, reads pages, synthesizes findings into concise reports with sources. Factual, thorough, cites everything."

Click **Save**. Phần mô tả kích hoạt **summoning** — gateway dùng LLM để tự động tạo SOUL.md và IDENTITY.md. Trạng thái agent sẽ chuyển từ `summoning` sang `active`.

**Agent coder:**

Lặp lại flow tương tự với:
- **Key:** `coder`
- **Display name:** Code Specialist
- **Type:** Predefined
- **Description:** "Senior software engineer. Writes clean, production-ready code. Explains implementation decisions. Prefers simple solutions. Tests edge cases."

Đợi cả hai agent đạt trạng thái `active` trước khi tiếp tục.

<details>
<summary><strong>Qua API</strong></summary>

```bash
# Researcher
curl -X POST http://localhost:18790/v1/agents \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "X-GoClaw-User-Id: admin" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_key": "researcher",
    "display_name": "Research Specialist",
    "agent_type": "predefined",
    "provider": "openrouter",
    "model": "anthropic/claude-sonnet-4-5-20250929",
    "agent_description": "Deep research specialist. Searches the web, reads pages, synthesizes findings into concise reports with sources. Factual, thorough, cites everything."
  }'

# Coder
curl -X POST http://localhost:18790/v1/agents \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "X-GoClaw-User-Id: admin" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_key": "coder",
    "display_name": "Code Specialist",
    "agent_type": "predefined",
    "provider": "openrouter",
    "model": "anthropic/claude-sonnet-4-5-20250929",
    "agent_description": "Senior software engineer. Writes clean, production-ready code. Explains implementation decisions. Prefers simple solutions. Tests edge cases."
  }'
```

Kiểm tra trạng thái agent cho đến khi `summoning` → `active`:

```bash
curl http://localhost:18790/v1/agents/researcher \
  -H "Authorization: Bearer YOUR_TOKEN"
```

</details>

## Bước 2: Tạo agent lead

Lead cũng là agent **predefined**. Mọi người dùng chung tính cách của lead, còn mỗi người có `USER.md` và lịch sử hội thoại riêng, tạo cảm giác như trợ lý cá nhân có cả một team phía sau.

Trong dashboard, vào **Agents → Create Agent**:
- **Key:** `lead`
- **Display name:** Assistant
- **Type:** Predefined
- **Provider / Model:** Chọn provider và model bạn muốn

Click **Save**.

<details>
<summary><strong>Qua API</strong></summary>

```bash
curl -X POST http://localhost:18790/v1/agents \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "X-GoClaw-User-Id: admin" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_key": "lead",
    "display_name": "Assistant",
    "agent_type": "predefined",
    "provider": "openrouter",
    "model": "anthropic/claude-sonnet-4-5-20250929"
  }'
```

</details>

## Bước 3: Tạo team

Vào **Teams → Create Team** trong dashboard:
- **Name:** Assistant Team
- **Description:** Personal assistant team with research and coding capabilities
- **Lead:** Chọn `lead`
- **Members:** Thêm `researcher` và `coder`

Click **Save**. Prompt của lead agent giờ bao gồm một `TEAM.md` được tạo tự động, liệt kê các chuyên gia và hướng dẫn lead giao việc cho họ bằng tool `team_tasks`.

<details>
<summary><strong>Qua API</strong></summary>

Quản lý team dùng WebSocket RPC. Kết nối đến `ws://localhost:18790/ws` và gửi:

```json
{
  "type": "req",
  "id": "1",
  "method": "teams.create",
  "params": {
    "name": "Assistant Team",
    "lead": "lead",
    "members": ["researcher", "coder"],
    "description": "Personal assistant team with research and coding capabilities"
  }
}
```

</details>

## Bước 4: Kết nối channel

Vào **Channels → Create Instance** trong dashboard:
- **Channel type:** Telegram (hoặc Discord, Slack, v.v.)
- **Name:** `team-telegram`
- **Agent:** Chọn `lead`
- **Credentials:** Dán bot token của bạn
- **Config:** Thiết lập DM policy và các tùy chọn riêng cho channel

Click **Save**. Channel hoạt động ngay lập tức — không cần khởi động lại gateway.

> **Quan trọng:** Chỉ gắn agent lead vào channel. Các chuyên gia không nên có binding channel riêng — họ chỉ nhận việc từ lead.

<details>
<summary><strong>Qua API</strong></summary>

`agent_id` là UUID của lead agent, lấy từ `GET /v1/agents/lead`:

```bash
curl -X POST http://localhost:18790/v1/channels/instances \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "X-GoClaw-User-Id: admin" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "team-telegram",
    "channel_type": "telegram",
    "agent_id": "LEAD_AGENT_UUID",
    "credentials": { "token": "YOUR_BOT_TOKEN" },
    "config": { "dm_policy": "pairing" }
  }'
```

</details>

## Bước 5: Kiểm tra delegation

Gửi cho bot tin nhắn cần cả nghiên cứu lẫn code:

> "Những khác biệt chính giữa mô hình async của Rust và goroutine của Go là gì? Sau đó viết cho tôi một HTTP server đơn giản bằng mỗi ngôn ngữ."

Lead sẽ:
1. Tạo team task cho `researcher` với câu hỏi nghiên cứu
2. Tạo team task cho `coder` với yêu cầu code
3. Để cả hai chuyên gia làm việc song song
4. Tổng hợp và trả lời với cả hai kết quả

## Bước 6: Theo dõi với Task Board

Mở **Teams → Assistant Team → Task Board** trong dashboard. Kanban board hiển thị delegation task theo thời gian thực:

- **Cột:** pending, blocked, in_progress, completed, failed, cancelled — task tự động di chuyển khi chuyên gia làm việc
- **Cập nhật real-time:** Board refresh qua delta update, không cần reload thủ công
- **Chi tiết task:** Click vào task để xem agent được giao, trạng thái và output
- **Thao tác hàng loạt:** Chọn nhiều task bằng checkbox để xóa hoặc đổi trạng thái hàng loạt

Task Board là cách tốt nhất để xác minh delegation hoạt động đúng và debug khi chuyên gia không phản hồi như mong đợi.

## Workspace scope

Mỗi team có workspace cho các file được tạo trong quá trình thực thi task. Scope có thể cấu hình:

| Mode | Hành vi | Phù hợp cho |
|------|---------|-------------|
| **Isolated** (mặc định) | Mỗi cuộc hội thoại có folder riêng (`teams/{teamID}/{chatID}/`) | Bảo mật giữa người dùng, task độc lập |
| **Shared** | Tất cả member truy cập chung một folder (`teams/{teamID}/`) | Task cộng tác nơi agent xây dựng trên output của nhau |

Cấu hình qua team settings — trong dashboard, vào **Teams → team của bạn → Settings** và đặt **Workspace Scope** thành `shared` hoặc `isolated`.

**Giới hạn:** Tối đa 50 MB mỗi file, 100 file mỗi scope.

## Thông báo tiến độ

Team hỗ trợ thông báo tiến độ tự động với hai chế độ:

| Chế độ | Hành vi |
|--------|---------|
| **Direct** | Cập nhật tiến độ gửi trực tiếp đến chat channel — người dùng thấy trạng thái real-time |
| **Leader** | Cập nhật tiến độ đưa vào session của lead agent — lead quyết định hiển thị gì |

Cấu hình trong team settings ở mục **Notifications**: bật các event bạn muốn, rồi chọn **Delivery mode**.

## Delegation hoạt động như thế nào

```mermaid
flowchart TD
    USER["Tin nhắn người dùng"] --> LEAD["Agent lead"]
    LEAD -->|"delegate cho researcher"| RESEARCHER["Chuyên gia researcher"]
    LEAD -->|"delegate cho coder"| CODER["Chuyên gia coder"]
    RESEARCHER -->|kết quả| LEAD
    CODER -->|kết quả| LEAD
    LEAD -->|"phản hồi tổng hợp"| USER
```

Lead giao việc bằng tool `team_tasks`. Các chuyên gia chạy trong session riêng của mình và trả về kết quả. Lead thấy tất cả kết quả và soạn phản hồi cuối cùng.

## Sự cố thường gặp

| Vấn đề | Giải pháp |
|---------|----------|
| "cannot delegate to open agents" | Các chuyên gia phải có `agent_type: "predefined"`. Tạo lại với type đúng. |
| Lead không delegate | Lead cần biết về team của mình. Kiểm tra agent đó là lead của team và các chuyên gia được liệt kê là member (Dashboard → Agent Teams → team của bạn). `TEAM.md` được tạo vào prompt, nên không xuất hiện trong Files tab. |
| Summoning chuyên gia bị treo | Kiểm tra log gateway để tìm lỗi LLM. Summoning dùng provider đã cấu hình — đảm bảo nó có API key hợp lệ. |
| Người dùng thấy phản hồi chuyên gia trực tiếp | Chỉ lead nên được gắn vào channel. Kiểm tra Dashboard → Channels để xác minh chuyên gia không có binding channel. |
| Task không hiện trên board | Đảm bảo bạn đang xem đúng team. Delegation task xuất hiện tự động — nếu thiếu, kiểm tra team được tạo đúng với đầy đủ member. |

## Tiếp theo

- [Team là gì?](/teams-what-are-teams) — khái niệm và kiến trúc team
- [Task Board](/teams-task-board) — tham khảo đầy đủ về task board
- [Open vs. Predefined](/open-vs-predefined) — tại sao chuyên gia phải là predefined
- [Customer Support](/recipe-customer-support) — agent predefined phục vụ nhiều người dùng

<!-- goclaw-source: 050aafc9 | cập nhật: 2026-04-09 -->
