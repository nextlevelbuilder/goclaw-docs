> Bản dịch từ [English version](/provider-dashscope)

# DashScope (Alibaba Qwen)

Kết nối GoClaw với các model Qwen của Alibaba qua DashScope OpenAI-compatible API.

## Tổng quan

DashScope là nền tảng phục vụ model của Alibaba, cung cấp bộ model Qwen. GoClaw dùng `DashScopeProvider` chuyên biệt — bọc lớp tương thích OpenAI chuẩn và thêm một workaround quan trọng: **DashScope không hỗ trợ tool call và streaming đồng thời**. Khi agent của bạn dùng tool, GoClaw tự động fallback sang request non-streaming rồi tổng hợp streaming callback cho caller — agent của bạn hoạt động đúng mà không cần thay đổi code.

DashScope cũng hỗ trợ extended thinking qua `thinking_level`, GoClaw ánh xạ sang các tham số `enable_thinking` và `thinking_budget` đặc thù của DashScope.

> **Lưu ý:** `dashscope` là loại provider khác với `bailian`. Endpoint Bailian Coding của Alibaba Cloud (`https://coding-intl.dashscope.aliyuncs.com/v1`, mặc định `qwen3.5-plus`) là một provider tương thích OpenAI tách biệt, với catalog cố định và **không** tiêm thinking. Nếu bạn cần endpoint Coding hoặc các model như `qwen3.7-plus`, xem [Bailian](/provider-bailian).

## Cài đặt

Chọn provider trong `config.json`:

```json
{
  "agents": {
    "defaults": {
      "provider": "dashscope",
      "model": "qwen3-max"
    }
  }
}
```

Lưu key trong `.env.local`:

```bash
export GOCLAW_DASHSCOPE_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxx
```

GoClaw đọc biến này khi khởi động; tham chiếu `$VAR` bên trong `config.json` không được mở rộng.

API base mặc định là `https://dashscope-intl.aliyuncs.com/compatible-mode/v1` (endpoint quốc tế). Để truy cập từ Trung Quốc, đặt `api_base` thành `https://dashscope.aliyuncs.com/compatible-mode/v1`.

## Models

| Model | Ghi chú |
|---|---|
| `qwen3-max` | Độ chính xác cao nhất (mặc định) |
| `qwen3-plus` | Cân bằng giữa hiệu suất và chi phí |
| `qwen3-turbo` | Model Qwen3 nhanh nhất |
| `qwen3-235b-a22b` | Open-weight, kiến trúc MoE |
| `qwq-32b` | Reasoning model; GoClaw không gửi tham số thinking cho model này |
| `qwen3.5-max` | Dòng Qwen 3.5, khả năng cao nhất |
| `qwen3.5-plus` | Dòng Qwen 3.5, cân bằng |
| `qwen3.5-turbo` | Dòng Qwen 3.5, nhanh nhất |

## Per-Model Thinking Guard

GoClaw dùng guard đơn giản theo từng model để quyết định có gửi tham số `enable_thinking` và `thinking_budget` hay không. Chỉ các model thực sự hỗ trợ extended thinking mới nhận các tham số này — các model khác im lặng bỏ qua cài đặt `thinking_level`. Trong v3, logic này được đơn giản hóa (trước đó có các kiểm tra dư thừa có thể gây hành vi không đúng với một số tên model).

**Các model hỗ trợ thinking:** `qwen3.5-plus`, `qwen3.5-turbo`, `qwen3-max` (mặc định), `qwen3-235b-a22b`, `qwen3-32b`, `qwen3-14b` và `qwen3-8b`.

## Thinking (Extended Reasoning)

Với các model hỗ trợ extended thinking (như `qwen3-max`), đặt `thinking_level` trên agent, trong dashboard hoặc bằng `PUT /v1/agents/{id}`:

```json
{
  "provider": "dashscope",
  "model": "qwen3-max",
  "thinking_level": "medium"
}
```

GoClaw ánh xạ `thinking_level` sang `thinking_budget` của DashScope:

| Level | Budget (tokens) |
|---|---|
| `low` | 4,096 |
| `medium` | 16,384 (mặc định) |
| `high` | 32,768 |

## Ví dụ

**Config tối giản với endpoint quốc tế:**

```json
{
  "agents": {
    "defaults": {
      "provider": "dashscope",
      "model": "qwen3-max",
      "max_tokens": 8192
    }
  }
}
```

**Endpoint khu vực Trung Quốc:**

```json
{
  "providers": {
    "dashscope": {
      "api_key": "sk-...",
      "api_base": "https://dashscope.aliyuncs.com/compatible-mode/v1"
    }
  }
}
```

## Lỗi thường gặp

| Vấn đề | Nguyên nhân | Cách xử lý |
|---|---|---|
| `401 Unauthorized` | API key không hợp lệ | Xác minh `GOCLAW_DASHSCOPE_API_KEY` trong `.env.local` |
| Tool call chậm | Tool tắt streaming; GoClaw dùng non-streaming fallback | Đây là giới hạn của DashScope; response vẫn được gửi đầy đủ |
| Thiếu thinking content | Model không hỗ trợ thinking | Dùng `qwen3-max` hoặc model khác trong danh sách ở trên |
| `404` trên request | Sai endpoint khu vực | Đặt `api_base` đúng endpoint Trung Quốc hoặc quốc tế |

## Tiếp theo

- [Claude CLI](/provider-claude-cli) — provider đặc biệt gọi CLI binary của Claude Code
- [Custom Provider](/provider-custom) — kết nối bất kỳ API nào tương thích OpenAI
- [Bailian](/provider-bailian) — endpoint Bailian Coding của Alibaba Cloud (tách biệt với DashScope)

<!-- goclaw-source: fabe86b3 | cập nhật: 2026-06-28 -->
