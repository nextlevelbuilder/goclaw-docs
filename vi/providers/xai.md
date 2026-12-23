> Bản dịch từ [English version](/provider-xai)

# xAI (Grok)

Kết nối GoClaw với các model Grok của xAI qua OpenAI-compatible API.

## Tổng quan

Các model Grok của xAI có thể truy cập qua endpoint tương thích OpenAI tại `https://api.x.ai/v1`. GoClaw dùng chung `OpenAIProvider` với OpenAI, Groq, và các provider khác — bạn chỉ cần trỏ đến base URL của xAI với API key xAI. Mọi tính năng chuẩn đều hoạt động: streaming, tool call, và thinking token.

## Cài đặt

Chọn provider trong `config.json`:

```json
{
  "agents": {
    "defaults": {
      "provider": "xai",
      "model": "grok-3"
    }
  }
}
```

Lưu key trong `.env.local` (không bao giờ lưu thẳng vào `config.json`):

```bash
export GOCLAW_XAI_API_KEY=xai-xxxxxxxxxxxxxxxxxxxxxxxx
```

GoClaw đọc biến này khi khởi động; tham chiếu `$VAR` bên trong `config.json` không được mở rộng.

## Models

Các model Grok phổ biến để dùng trong field `model`:

| Model | Ghi chú |
|---|---|
| `grok-3` | Model flagship mới nhất |
| `grok-3-mini` | Nhỏ hơn, nhanh hơn, rẻ hơn |
| `grok-2-vision-1212` | Multimodal (ảnh + text) |

Đặt mặc định trong `agents.defaults.model`, hoặc truyền `model` theo từng request qua API.

## Ví dụ

**Config tối giản cho Grok-3:**

```json
{
  "agents": {
    "defaults": {
      "provider": "xai",
      "model": "grok-3",
      "max_tokens": 8192
    }
  }
}
```

**Custom API base (khi bạn proxy xAI traffic):**

Block `xai` trong `config.json` luôn dùng endpoint có sẵn. Để đi qua proxy, thêm một provider từ dashboard hoặc bằng `POST /v1/providers`, rồi dùng tên của nó làm `provider` của agent:

```json
{
  "name": "xai-proxy",
  "provider_type": "xai",
  "api_key": "xai-...",
  "api_base": "https://your-proxy.example.com/xai/v1",
  "enabled": true
}
```

## Lỗi thường gặp

| Vấn đề | Nguyên nhân | Cách xử lý |
|---|---|---|
| `401 Unauthorized` | API key sai hoặc thiếu | Kiểm tra `GOCLAW_XAI_API_KEY` trong `.env.local` |
| `404 Not Found` | Sai tên model | Kiểm tra [danh sách model xAI](https://docs.x.ai/docs/models) |
| Model không trả về content | Context quá lớn | Giảm `max_tokens` hoặc rút ngắn lịch sử hội thoại |

## Tiếp theo

- [MiniMax](/provider-minimax) — provider tương thích OpenAI với đường dẫn chat tùy chỉnh
- [Custom Provider](/provider-custom) — kết nối bất kỳ API nào tương thích OpenAI

<!-- goclaw-source: 050aafc9 | cập nhật: 2026-04-09 -->
