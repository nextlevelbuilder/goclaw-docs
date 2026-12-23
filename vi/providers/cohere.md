> Bản dịch từ [English version](/provider-cohere)

# Cohere

Kết nối GoClaw với các model Command của Cohere qua OpenAI-compatible API.

## Tổng quan

Cohere cung cấp endpoint tương thích OpenAI, nghĩa là `OpenAIProvider` chuẩn của GoClaw xử lý toàn bộ giao tiếp — streaming, tool call, và usage tracking đều hoạt động ngay. Các model Command R và Command R+ của Cohere đặc biệt mạnh ở retrieval-augmented generation (RAG) và tool use.

## Cài đặt

Chọn provider trong `config.json`:

```json
{
  "agents": {
    "defaults": {
      "provider": "cohere",
      "model": "command-r-plus"
    }
  }
}
```

Lưu key trong `.env.local`:

```bash
export GOCLAW_COHERE_API_KEY=your-cohere-api-key
```

GoClaw đọc biến này khi khởi động; tham chiếu `$VAR` bên trong `config.json` không được mở rộng.

API base mặc định là `https://api.cohere.ai/compatibility/v1`. GoClaw đặt giá trị này tự động khi bạn cấu hình provider `cohere`.

## Models

| Model | Ghi chú |
|---|---|
| `command-r-plus` | Độ chính xác cao nhất, tốt nhất cho tác vụ phức tạp và RAG |
| `command-r` | Cân bằng giữa hiệu suất và chi phí |
| `command-light` | Nhanh nhất và rẻ nhất, phù hợp tác vụ đơn giản |

## Ví dụ

**Config tối giản:**

```json
{
  "agents": {
    "defaults": {
      "provider": "cohere",
      "model": "command-r-plus",
      "max_tokens": 4096
    }
  }
}
```

**Custom API base (khi bạn proxy Cohere):**

Block `cohere` trong `config.json` luôn dùng endpoint có sẵn. Để đi qua proxy, thêm một provider từ dashboard hoặc bằng `POST /v1/providers`, rồi dùng tên của nó làm `provider` của agent:

```json
{
  "name": "cohere-proxy",
  "provider_type": "cohere",
  "api_key": "your-cohere-api-key",
  "api_base": "https://your-proxy.example.com/cohere/v1",
  "enabled": true
}
```

## Lỗi thường gặp

| Vấn đề | Nguyên nhân | Cách xử lý |
|---|---|---|
| `401 Unauthorized` | API key thiếu hoặc không hợp lệ | Kiểm tra `GOCLAW_COHERE_API_KEY` trong `.env.local` |
| `model not found` | Sai model ID | Dùng model ID chính xác từ [tài liệu Cohere](https://docs.cohere.com/docs/models) |
| Tool call trả về lỗi | Vấn đề schema | Định dạng tool của Cohere tương thích OpenAI; kiểm tra lại tool parameter schemas |
| Response chậm | Context window lớn | Model Command R chậm hơn với context dài; cân nhắc dùng `command-light` để tăng tốc |

## Tiếp theo

- [Perplexity](/provider-perplexity) — AI tìm kiếm web qua OpenAI-compatible API
- [Custom Provider](/provider-custom) — kết nối bất kỳ API nào tương thích OpenAI

<!-- goclaw-source: 050aafc9 | cập nhật: 2026-04-09 -->
