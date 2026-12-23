> Bản dịch từ [English version](/provider-yescale)

# YesScale

> Chạy các mô hình AI ở quy mô lớn với nền tảng AI đám mây YesScale.

🚧 **Trang này đang được xây dựng.** Nội dung sẽ sớm được cập nhật — đóng góp luôn được chào đón!

## Tổng quan

YesScale là nền tảng AI đám mây cung cấp quyền truy cập vào nhiều mô hình ngôn ngữ khác nhau thông qua API tương thích OpenAI. GoClaw kết nối với YesScale bằng `OpenAIProvider` chuẩn.

## Loại Provider

YesScale không có block trong `config.json`. Thêm nó từ dashboard (**Settings → Providers**), nơi API base được điền sẵn, hoặc bằng `POST /v1/providers`:

```json
{
  "name": "yescale",
  "provider_type": "yescale",
  "api_key": "your-yescale-api-key",
  "api_base": "https://api.yescale.one/v1",
  "enabled": true
}
```

## Tiếp theo

- [Tổng quan Provider](/providers-overview)
- [Custom / OpenAI-Compatible](/provider-custom)
- [OpenRouter](/provider-openrouter) — nền tảng đa mô hình khác

<!-- goclaw-source: 050aafc9 | cập nhật: 2026-04-09 -->
