> Bản dịch từ [English version](/recipe-personal-assistant)

# Trợ lý Cá nhân

> AI assistant cá nhân trên Telegram với bộ nhớ và tính cách tùy chỉnh.

## Tổng quan

Recipe này hướng dẫn bạn từ đầu đến một trợ lý cá nhân hoàn chỉnh: một gateway, một agent, một Telegram bot. Sau khi hoàn thành, trợ lý của bạn sẽ ghi nhớ mọi thứ qua các hội thoại và phản hồi theo tính cách bạn đặt ra.

**Những gì bạn cần:**
- GoClaw binary (xem [Getting Started](../getting-started/))
- PostgreSQL database với pgvector
- Telegram bot token từ @BotFather
- API key từ bất kỳ LLM provider nào được hỗ trợ

## Bước 1: Chạy wizard thiết lập

```bash
./goclaw onboard
```

Lệnh này hỏi thông tin kết nối PostgreSQL của bạn, sau đó tạo gateway token và encryption key rồi chạy migration.

Lệnh lưu file `config.json` (không có bí mật) và file `.env.local` (chỉ chứa bí mật). Khởi động gateway:

```bash
source .env.local && ./goclaw
```

Khi gateway đang chạy, mở terminal thứ hai và chạy setup wizard:

```bash
source .env.local && ./goclaw setup
```

Wizard gồm ba bước:

1. **Provider** — chọn LLM provider của bạn và dán API key (OpenRouter được khuyến nghị để truy cập nhiều model)
2. **Agent** — đặt tên cho agent và chọn provider cùng model
3. **Channel** — chọn `Telegram`, dán bot token của bạn, và gắn channel với agent

Bạn có thể thực hiện các bước tương tự trong dashboard tại `http://localhost:18790`.

## Bước 2: Hiểu config mặc định

Sau khi onboard, `config.json` trông đại khái như thế này:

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

Provider, agent và channel được lưu trong database, không phải trong file này. Channel Telegram của bạn mặc định dùng `dm_policy: "pairing"`: người dùng mới phải được phê duyệt trước khi bot phản hồi. Điều này bảo vệ bot của bạn khỏi người lạ.

## Bước 3: Ghép nối tài khoản Telegram

Gửi bất kỳ tin nhắn nào cho bot trên Telegram. Bot trả lời bằng một mã pairing. Phê duyệt mã trên trang **Nodes** của web dashboard (`http://localhost:18790`), hoặc trong terminal:

```bash
./goclaw pairing approve ABCD1234
```

Sau khi được phê duyệt, bot sẽ phản hồi tin nhắn của bạn.

Hoặc dùng `./goclaw agent chat` để chat trực tiếp trên terminal mà không cần ghép nối.

## Bước 4: Tùy chỉnh tính cách (SOUL.md)

Agent của bạn có file `SOUL.md` định nghĩa tính cách của nó. Chỉnh sửa trong dashboard:

Vào **Agents → agent của bạn → Files tab → SOUL.md** và chỉnh sửa trực tiếp. Ví dụ:

```markdown
You are a sharp, direct research partner. You prefer short answers over long explanations
unless the user explicitly asks to dig deeper. You have a dry sense of humor.
You never hedge with "I think" or "I believe" — just state your answer.
```

Click **Save** khi hoàn tất.

<details>
<summary><strong>Qua API</strong></summary>

File của agent được chỉnh sửa qua WebSocket RPC. Kết nối tới `ws://localhost:18790/ws`, xác thực, và gửi (`agentId` là key của agent):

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

Xem [Editing Personality](/editing-personality) để biết tài liệu tham khảo đầy đủ về SOUL.md.

## Bước 5: Bật bộ nhớ

Bộ nhớ được bật mặc định cho agent mới. GoClaw lưu bộ nhớ trong PostgreSQL và dùng pgvector cho tìm kiếm kết hợp. Agent ghi chú vào các file bộ nhớ bằng `write_file` và `edit`, và tìm lại bằng `memory_search`. Để dùng vector search, bật **Embedding** trong cài đặt của một provider tương thích OpenAI.

Để xác minh bộ nhớ đang hoạt động, nhắn bot: "Nhớ rằng tôi thích Python hơn JavaScript." Sau đó ở session sau: "Tôi thích ngôn ngữ lập trình nào?" — agent sẽ nhớ lại từ bộ nhớ.

Bạn cũng có thể kiểm tra trạng thái bộ nhớ trong dashboard: vào **Agents → agent của bạn** và xác minh memory config hiển thị đã bật.

## Tùy chọn: Cá nhân hóa agent

Một vài điều chỉnh thêm bạn có thể cấu hình trong dashboard tại **Agents → agent của bạn**:

- **Emoji:** Đặt emoji icon qua bộ chọn emoji trong trang chi tiết agent — hiển thị trong danh sách agent và giao diện chat
- **Skill learning:** (Chỉ agent predefined) Bật **Skill Learning** để agent ghi lại workflow tái sử dụng dưới dạng skill sau các task phức tạp. Đặt nudge interval để kiểm soát tần suất agent đề xuất tạo skill.

## Sự cố thường gặp

| Vấn đề | Giải pháp |
|---------|----------|
| Bot không phản hồi trên Telegram | Kiểm tra `dm_policy`. Với `"pairing"`, chủ sở hữu phải phê duyệt mã mà bot gửi cho bạn. Đặt `"open"` để bỏ qua ghép nối. |
| Bộ nhớ không hoạt động | Xác nhận bộ nhớ đã được bật cho agent và có provider đã bật embedding. Kiểm tra log gateway để tìm lỗi embedding. |
| Lỗi "No provider configured" | Thêm provider trong dashboard hoặc bằng `./goclaw setup`, và kiểm tra agent của bạn đang dùng provider đó. |
| Bot phản hồi với tất cả mọi người | Đặt `dm_policy: "allowlist"` và `allow_from: ["YOUR_NUMERIC_USER_ID"]` trong config của channel Telegram. Username không khớp. |

## Tiếp theo

- [Editing Personality](/editing-personality) — tùy chỉnh SOUL.md, IDENTITY.md, USER.md
- [Telegram Channel](/channel-telegram) — tài liệu tham khảo cấu hình Telegram đầy đủ
- [Team Chatbot](/recipe-team-chatbot) — thêm các agent chuyên biệt cho các task khác nhau
- [Multi-Channel Setup](/recipe-multi-channel) — đặt cùng agent trên Discord và WebSocket

<!-- goclaw-source: 050aafc9 | cập nhật: 2026-04-09 -->
