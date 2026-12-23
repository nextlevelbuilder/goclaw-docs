# Theo Dõi Chi Phí

> Giám sát chi phí token theo agent và provider bằng bảng giá per-model có thể cấu hình.

## Tổng quan

GoClaw tính toán chi phí USD cho mỗi lần gọi LLM khi bạn cấu hình giá trong `telemetry.model_pricing`. Dữ liệu chi phí được lưu trữ trên các trace span riêng lẻ và tổng hợp vào bảng `usage_snapshots`. Bạn có thể xem qua REST usage API hoặc WebSocket method `quota.usage`.

Theo dõi chi phí yêu cầu:
- PostgreSQL đã kết nối (`GOCLAW_POSTGRES_DSN`)
- `telemetry.model_pricing` được cấu hình trong `config.json`

Nếu không cấu hình pricing, token count vẫn được theo dõi — chỉ có giá trị USD sẽ bằng 0.

---

## Cấu Hình Giá

Thêm map `model_pricing` bên trong block `telemetry` trong `config.json`. Key là `"provider/model"` hoặc chỉ `"model"`. Lookup thử key cụ thể trước, sau đó fallback về tên model đơn giản.

```json
{
  "telemetry": {
    "model_pricing": {
      "anthropic/claude-sonnet-4-5": {
        "input_per_million": 3.00,
        "output_per_million": 15.00,
        "cache_read_per_million": 0.30,
        "cache_create_per_million": 3.75
      },
      "anthropic/claude-haiku-3-5": {
        "input_per_million": 0.80,
        "output_per_million": 4.00
      },
      "openai/gpt-4o": {
        "input_per_million": 2.50,
        "output_per_million": 10.00
      },
      "gemini-2.0-flash": {
        "input_per_million": 0.10,
        "output_per_million": 0.40
      }
    }
  }
}
```

**Các trường:**

| Trường | Bắt buộc | Mô tả |
|--------|----------|-------|
| `input_per_million` | Có | USD cho mỗi 1M prompt token |
| `output_per_million` | Có | USD cho mỗi 1M completion token |
| `cache_read_per_million` | Không | USD cho mỗi 1M cache-read token (Anthropic prompt caching) |
| `cache_create_per_million` | Không | USD cho mỗi 1M cache-creation token (Anthropic prompt caching) |
| `reasoning_per_million` | Không | USD cho mỗi 1M reasoning/thinking token. Khi không đặt, chúng được tính theo giá output |

---

## Cách Tính Chi Phí

Với mỗi lần gọi LLM, GoClaw tính:

```
cost = (prompt_tokens × input_per_million / 1_000_000)
     + (completion_tokens × output_per_million / 1_000_000)
     + (cache_read_tokens × cache_read_per_million / 1_000_000)   // nếu > 0
     + (cache_creation_tokens × cache_create_per_million / 1_000_000)  // nếu > 0
```

Khi đặt `reasoning_per_million`, thinking token được tách khỏi `completion_tokens` và tính theo mức giá đó thay vì giá output.

Token count lấy trực tiếp từ API response của provider. Chi phí được ghi lên LLM call span và tổng hợp lên trace level. Các tool thực hiện LLM call nội bộ (ví dụ: `read_image`, `read_document`) cũng có chi phí được theo dõi riêng trên span của chúng.

---

## Truy Vấn Dữ Liệu Chi Phí

### REST API

Chi phí được bao gồm trong các usage endpoint tiêu chuẩn. Tất cả endpoint yêu cầu `Authorization: Bearer <token>` nếu `gateway.token` được đặt.

**`GET /v1/usage/summary`** — tổng kỳ hiện tại so với kỳ trước:

```bash
curl -H "Authorization: Bearer your-token" \
  "http://localhost:18790/v1/usage/summary?period=30d"
```

```json
{
  "current": {
    "requests": 1240,
    "input_tokens": 8420000,
    "output_tokens": 1980000,
    "cost": 42.31,
    "unique_users": 18,
    "errors": 3,
    "llm_calls": 3810,
    "tool_calls": 6200,
    "avg_duration_ms": 3200
  },
  "previous": {
    "requests": 890,
    "cost": 29.17,
    ...
  }
}
```

Giá trị `period`: `24h` (mặc định), `today`, `7d`, `30d`.

**`GET /v1/usage/breakdown`** — chi phí theo provider, model hoặc channel:

```bash
curl -H "Authorization: Bearer your-token" \
  "http://localhost:18790/v1/usage/breakdown?from=2026-03-01T00:00:00Z&to=2026-03-16T00:00:00Z&group_by=model"
```

```json
{
  "rows": [
    {
      "key": "claude-sonnet-4-5",
      "input_tokens": 6100000,
      "output_tokens": 1400000,
      "total_cost": 35.10,
      "request_count": 820
    },
    {
      "key": "gpt-4o",
      "input_tokens": 2320000,
      "output_tokens": 580000,
      "total_cost": 7.21,
      "request_count": 420
    }
  ]
}
```

Tùy chọn `group_by`: `provider` (mặc định), `model`, `channel`.

**`GET /v1/usage/timeseries`** — chi phí theo thời gian:

```bash
curl -H "Authorization: Bearer your-token" \
  "http://localhost:18790/v1/usage/timeseries?from=2026-03-01T00:00:00Z&to=2026-03-16T00:00:00Z&group_by=hour"
```

```json
{
  "points": [
    {
      "bucket_time": "2026-03-01T00:00:00Z",
      "request_count": 48,
      "input_tokens": 320000,
      "output_tokens": 78000,
      "total_cost": 1.73,
      "llm_call_count": 142,
      "tool_call_count": 230,
      "error_count": 0,
      "unique_users": 5,
      "avg_duration_ms": 2800
    }
  ]
}
```

**Query parameter chung** (timeseries và breakdown):

| Parameter | Ví dụ | Ghi chú |
|-----------|-------|---------|
| `from` | `2026-03-01T00:00:00Z` | RFC 3339, bắt buộc |
| `to` | `2026-03-16T00:00:00Z` | RFC 3339, bắt buộc |
| `group_by` | `hour`, `model`, `provider`, `channel` | Mặc định khác nhau theo endpoint |
| `agent_id` | UUID | Lọc theo agent |
| `provider` | `anthropic` | Lọc theo provider |
| `model` | `claude-sonnet-4-5` | Lọc theo model |
| `channel` | `telegram` | Lọc theo channel |

### WebSocket

Method `quota.usage` trả về chi phí hôm nay cùng với usage counter:

```json
{ "type": "req", "id": "1", "method": "quota.usage" }
```

```json
{
  "enabled": true,
  "requestsToday": 284,
  "inputTokensToday": 1240000,
  "outputTokensToday": 310000,
  "costToday": 1.84,
  "uniqueUsersToday": 12,
  "entries": [...]
}
```

`costToday` luôn có mặt. Nếu không cấu hình pricing thì sẽ là `0`.

---

## Theo Dõi Chi Phí Token Per-Sub-Agent

Từ v3 (#600), chi phí token được tích lũy theo từng sub-agent và đưa vào announce message. Điều này có nghĩa:

- Mỗi sub-agent được spawn tích lũy `input_tokens` và `output_tokens` độc lập
- Khi sub-agent hoàn thành, tổng token được đưa vào announce message gửi đến LLM context của agent cha
- Token count được lưu vào bảng `subagent_tasks` (migration 000034) để truy vấn billing và observability
- LLM span của sub-agent được ghi vào trace của agent cha kèm token count, nhưng không có chi phí USD

Token của sub-agent xuất hiện trong cùng REST endpoint (`/v1/usage/timeseries`, `/v1/usage/breakdown`) dưới `agent_id` của agent cha. Chi phí USD của chúng không nằm trong `cost` hay `total_cost`; để ước tính, hãy nhân token count trong `subagent_tasks` với giá của model bạn dùng.

---

## Giới Hạn Ngân Sách Hàng Tháng

Bạn có thể giới hạn chi tiêu hàng tháng của một agent bằng cách đặt `budget_monthly_cents` trên agent record. Khi được đặt qua agents API hoặc dashboard, GoClaw mirror giá trị này vào hệ thống [AI Budget Usage Caps](/usage-quota) dưới dạng một cost-cap policy `month`-window được quản lý (managed), và chặn các lần gọi LLM sẽ làm vượt giới hạn. Không đặt giá trị hoặc đặt bằng `0` nghĩa là không giới hạn. Tính năng này cần PostgreSQL; bản build SQLite không thực thi ngân sách.

Đặt qua agents API:

```json
{
  "budget_monthly_cents": 500
}
```

Ví dụ này đặt giới hạn $5.00/tháng. Khi một lần gọi LLM sẽ khiến agent vượt giới hạn, lần gọi đó thất bại với lỗi:

```
usage cap exceeded
```

Kiểm tra chạy trước mỗi lần gọi LLM có tính phí. Các provider được miễn usage cap, như ChatGPT OAuth, Claude CLI và Ollama, không bị kiểm tra. Sub-agent khởi động bằng `spawn` được tính vào ngân sách của agent cha; agent được gọi qua `delegate` chạy dưới agent record riêng với ngân sách riêng.

> Ngân sách cần có giá cho từng model mà agent dùng, lấy từ pricing catalog hoặc override (xem mục Model Pricing bên dưới), không phải từ `telemetry.model_pricing`. Nếu cả hai đều không có giá cho model, mọi lần gọi có tính phí của agent đó sẽ bị chặn với lý do `pricing_unknown`. Hãy đồng bộ catalog OpenRouter hoặc thêm override trước khi đặt ngân sách.

---

## Model Pricing (Catalog & Override)

Map tĩnh `telemetry.model_pricing` ở trên là cách đơn giản nhất để định giá model. Với pricing động, backed bởi database — được dùng bởi cost cap của [AI Budget Usage Caps](/usage-quota) — GoClaw còn duy trì một **pricing catalog** và **override** per-tenant trong PostgreSQL (migration `000070`).

### Đồng bộ catalog từ OpenRouter

GoClaw có thể kéo toàn bộ danh sách giá model từ [OpenRouter](https://openrouter.ai) và lưu vào bảng `usage_pricing_catalog`. Mỗi entry ghi lại giá per-unit cho input, output, cache read/write, reasoning, request, image và web-search unit, lưu dưới dạng decimal độ chính xác cao.

```bash
curl -X POST -H "Authorization: Bearer your-token" \
  "http://localhost:18790/v1/model-pricing/sync-openrouter"
```

Endpoint này yêu cầu **master scope** (nó cập nhật catalog toàn cục dùng chung). Catalog được upsert theo `model_id`, nên chạy lại sync sẽ refresh giá tại chỗ.

### Override giá per-model

Khi bạn muốn giá khác cho một tổ hợp tenant + provider + model cụ thể (ví dụ: mức giá đã đàm phán, hoặc một model mà OpenRouter không liệt kê), hãy đặt một **override** trong bảng `usage_pricing_overrides`. Override được scope theo một tenant và có ưu tiên cao hơn catalog toàn cục.

```bash
# Liệt kê catalog đã sync (tùy chọn lọc theo model)
curl -H "Authorization: Bearer your-token" \
  "http://localhost:18790/v1/model-pricing?model=claude-sonnet-4-5"

# Đặt override cho tenant
curl -X PUT -H "Authorization: Bearer your-token" \
  -H "Content-Type: application/json" \
  "http://localhost:18790/v1/model-pricing/overrides" \
  -d '{
    "provider_id": "22222222-2222-2222-2222-222222222222",
    "provider_type": "anthropic_native",
    "model_id": "claude-sonnet-4-5",
    "pricing": { "input": "0.000003", "output": "0.000015" }
  }'

# Liệt kê / xóa override
curl -H "Authorization: Bearer your-token" \
  "http://localhost:18790/v1/model-pricing/overrides"
curl -X DELETE -H "Authorization: Bearer your-token" \
  "http://localhost:18790/v1/model-pricing/overrides/{id}"
```

| Method & path | Scope | Mô tả |
|---------------|-------|-------|
| `POST /v1/model-pricing/sync-openrouter` | master | Refresh catalog giá toàn cục từ OpenRouter |
| `GET /v1/model-pricing` | admin | Liệt kê catalog đã sync (`?model=`, `?limit=`) |
| `PUT /v1/model-pricing/overrides` | tenant-admin | Tạo hoặc cập nhật override giá model per-tenant |
| `GET /v1/model-pricing/overrides` | admin | Liệt kê override (`?provider_id=`) |
| `DELETE /v1/model-pricing/overrides/{id}` | tenant-admin | Xóa một override |

### Cách pricing được phân giải

Khi một cost cap cần giá cho một model, GoClaw phân giải theo thứ tự:

1. **Override của tenant** cho tổ hợp provider + model khớp (ưu tiên cao nhất)
2. **Catalog OpenRouter toàn cục** theo `model_id` / canonical id

Nếu không tìm thấy cái nào, một lần gọi bị cost-cap sẽ bị chặn với lý do `pricing_unknown`. Giá được lưu dưới dạng decimal USD **per token/unit** và được chuyển sang micro-dollar khi cap tính chi phí.

---

## Các Vấn Đề Thường Gặp

| Vấn đề | Nguyên nhân | Cách sửa |
|--------|-------------|----------|
| `cost` luôn là `0` trong API response | `model_pricing` chưa được cấu hình | Thêm pricing vào `telemetry.model_pricing` trong `config.json` |
| Chi phí chỉ ghi nhận cho một số model | Key không khớp trong pricing map | Dùng key `"provider/model"` chính xác (ví dụ: `"anthropic/claude-sonnet-4-5"`) hoặc tên model đơn giản |
| Ngân sách chặn tất cả lần chạy với `usage cap exceeded` | Mức sử dụng tháng này đã chạm `budget_monthly_cents` | Tăng hoặc bỏ ngân sách; window reset vào đầu mỗi tháng theo UTC |
| Ngân sách chặn tất cả lần chạy với `usage pricing unknown` | Không có giá cho model trong pricing catalog hoặc override | Chạy `POST /v1/model-pricing/sync-openrouter` hoặc thêm override |
| Timeseries/breakdown trả về rỗng | `from`/`to` bị thiếu hoặc nằm ngoài phạm vi snapshot | Snapshot là theo giờ; dữ liệu cũ hơn thời gian lưu trữ có thể đã bị xóa |
| `costToday` trong `quota.usage` khác với các usage endpoint | `quota.usage` cộng trực tiếp các trace của hôm nay từ 00:00 UTC, còn usage endpoint đọc snapshot theo giờ (chỉ `timeseries` bổ sung giờ hiện tại trực tiếp) | Đây là hành vi bình thường; hãy so sánh cùng một khoảng thời gian, theo UTC |

---

## Tiếp Theo

- [Usage & Quota](/usage-quota) — giới hạn request per-user và token count
- [Observability](/deploy-observability) — xuất OpenTelemetry cho span bao gồm các trường chi phí
- [Tham Chiếu Cấu Hình](/config-reference) — đầy đủ các tùy chọn cấu hình `telemetry`

<!-- goclaw-source: d85bf171 | cập nhật: 2026-06-07 -->
