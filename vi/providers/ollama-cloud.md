> Bản dịch từ [English version](/provider-ollama-cloud)

# Ollama Cloud

> Dùng các mô hình tương thích Ollama qua hosting đám mây — tiện lợi của inference hosted với hệ sinh thái mô hình mở của Ollama.

🚧 **Trang này đang được xây dựng.** Nội dung sẽ sớm được cập nhật — đóng góp luôn được chào đón!

## Tổng quan

Ollama Cloud cung cấp inference hosted cho các mô hình tương thích Ollama. GoClaw kết nối thông qua API tương thích OpenAI, cho phép truy cập các mô hình mã nguồn mở mà không cần quản lý phần cứng cục bộ.

## Loại Provider

```json
{
  "providers": {
    "ollama_cloud": {
      "api_key": "your-ollama-cloud-api-key"
    }
  }
}
```

Config key và `provider_type` là `ollama_cloud`, còn block này đăng ký một provider tên `ollama-cloud`, nên hãy dùng tên đó làm `provider` của agent. Bạn cũng có thể đặt key bằng `GOCLAW_OLLAMA_CLOUD_API_KEY`. `api_base` mặc định là `https://ollama.com/v1`.

## Tiếp theo

- [Tổng quan Provider](/providers-overview)
- [Ollama](/provider-ollama) — chạy mô hình cục bộ thay thế
- [Custom / OpenAI-Compatible](/provider-custom)

<!-- goclaw-source: 050aafc9 | cập nhật: 2026-04-09 -->
