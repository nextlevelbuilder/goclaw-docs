> Bản dịch từ [English version](/deploy-observability)

# Observability

> Theo dõi mọi LLM call, tool use, và agent run — từ dashboard tích hợp đến Jaeger và xa hơn.

## Tổng quan

GoClaw có tracing tích hợp ghi lại mỗi agent run dưới dạng **trace** và mỗi LLM call hay tool use dưới dạng **span**. Traces được lưu trong PostgreSQL và hiển thị ngay trên dashboard. Nếu cần tích hợp với observability stack hiện tại (Grafana Tempo, Datadog, Honeycomb, Jaeger), bạn có thể export spans qua OTLP khi build với `-tags otel`.

```mermaid
graph LR
    A[Agent Run] --> B[Collector]
    B --> C[(PostgreSQL)]
    B --> D[OTel Exporter]
    D --> E[Jaeger / Tempo / etc.]
    C --> F[Dashboard UI]
    C --> G[HTTP API]
```

## Cách tracing hoạt động

`tracing.Collector` chạy background flush loop (mỗi 5 giây) để:

1. Drain in-memory buffer 1000 spans
2. Batch-insert spans vào PostgreSQL
3. Chuyển các span mới đến bất kỳ `SpanExporter` nào đã đính kèm (OTel, v.v.)
4. Cập nhật aggregate counters mỗi trace (tổng tokens, duration, status)

Traces và spans liên kết qua `trace_id`. Mỗi agent run tạo một trace; LLM call và tool invocation trong run đó trở thành child span.

**Thời gian lưu trữ:** trace và các span của nó tự động bị xóa khi cũ hơn 7 ngày. Khoảng thời gian này không cấu hình được; hãy [export](#export-trace) những trace bạn muốn giữ lại.

**Các loại span được ghi:**

| Loại span | Ghi lại gì |
|-----------|------------|
| `llm_call` | Model, tokens vào/ra, finish reason, latency |
| `tool_call` | Tên tool, call ID, duration, status |
| `agent` | Toàn bộ run lifecycle, output preview |
| `event` | Sự kiện rời rạc, ví dụ một lần chạy hook |

## Xem Traces

### Dashboard

Mở phần **Traces** trong web UI (mặc định: `http://localhost:18790`). Có thể lọc theo agent, date range, và status.

Traces UI bao gồm:
- **Timestamp** trên mỗi span để timing chính xác
- **Nút copy** trong span details để dễ dàng export dữ liệu trace
- **Syntax highlighting** trên JSON payload trong span preview

### Verbose Mode

Mặc định, input và output preview của một agent run bị cắt còn 40.000 ký tự, nên phần lớn prompt được lưu đầy đủ. Span của sub-agent được spawn dùng giới hạn 500 ký tự và không ghi LLM input. Để lưu preview dài hơn (hữu ích khi debug):

```bash
export GOCLAW_TRACE_VERBOSE=1
./goclaw
```

Ở verbose mode, LLM span và tool span lưu input và output tối đa 200.000 ký tự (100.000 với span của sub-agent).

Mọi giá trị không rỗng đều bật verbose mode, kể cả `0`. File `docker-compose.yml` đi kèm đặt biến này thành `0` khi bạn không đặt, nên verbose mode được bật khi chạy bằng Docker Compose. Để tắt ở đó, đặt biến thành giá trị rỗng trong một file override:

```yaml
# docker-compose.override.yml, truyền vào làm file -f cuối cùng
services:
  goclaw:
    environment:
      - GOCLAW_TRACE_VERBOSE=
```

> Chỉ dùng verbose mode ở môi trường dev — full message có thể rất lớn.

## Export Trace

Trace riêng lẻ (bao gồm tất cả span và sub-trace) có thể export qua HTTP:

```
GET /v1/traces/{traceID}/export
```

Response là **JSON nén gzip** chứa trace, các span của nó, và child trace được thu thập đệ quy (`sub_traces`). Hữu ích để phân tích offline, báo cáo lỗi, hoặc lưu trữ các agent run dài.

```bash
curl -H "Authorization: Bearer $TOKEN" \
  http://localhost:18790/v1/traces/{traceID}/export \
  --output trace.json.gz

gunzip trace.json.gz
```

## Trace HTTP API

| Method | Path | Mô tả |
|--------|------|-------|
| GET | `/v1/traces` | Liệt kê trace với phân trang và filter |
| GET | `/v1/traces/follow` | Poll thay đổi trace cho một session hoặc agent |
| GET | `/v1/traces/{id}` | Lấy chi tiết trace với tất cả span |
| GET | `/v1/traces/{id}/export` | Export trace + sub-trace dạng gzip JSON |
| GET | `/v1/runs/{runID}/timeline` | Lấy các mục timeline run-archive đã lưu |

### Bộ lọc truy vấn (GET /v1/traces)

| Tham số | Kiểu | Mô tả |
|---------|------|-------|
| `q` | string | Tìm kiếm chứa-chuỗi trên trace ID, trace preview, nhãn session/channel, nhãn agent/channel, và span preview/tool name |
| `agent_id` | UUID | Lọc theo agent |
| `user_id` | string | Lọc theo user |
| `session_key` | string | Lọc theo session key |
| `status` | string | `running`, `completed`, `error`, `cancelled` |
| `channel` | string | Lọc theo raw channel |
| `agent` | string | Tìm kiếm chứa-chuỗi trên display name và key của agent |
| `channel_query` | string | Tìm kiếm chứa-chuỗi trên nhãn channel instance theo tenant |
| `tool_name` | string | Tìm kiếm chứa-chuỗi trên tool name của span |
| `has_tool_calls` | boolean | Trace có (`true`) hoặc không có (`false`) tool call |
| `from` / `to` | timestamp | Lọc khoảng `start_time` — `from` bao gồm, `to` loại trừ |
| `min_input_tokens` / `max_input_tokens` | int | Khoảng input token |
| `min_output_tokens` / `max_output_tokens` | int | Khoảng output token |
| `min_tool_calls` / `max_tool_calls` | int | Khoảng số lượng tool call |
| `limit` | int | Kích thước trang (mặc định 50) |
| `offset` | int | Offset phân trang |

> CLI vận hành `goclaw traces` bao bọc chính các endpoint này. Xem [CLI Commands](../reference/cli-commands.md) để tham khảo lệnh.

### Trỏ lệnh vận hành đến một gateway

Lệnh vận hành HTTP (và API của dashboard) phân giải base URL theo thứ tự:

1. Flag `--server <url>` (ưu tiên cao nhất)
2. Biến môi trường `GOCLAW_SERVER`
3. Biến môi trường `GOCLAW_GATEWAY_URL` (dự phòng)
4. Host/port gateway từ `config.json` (mặc định `http://127.0.0.1:18790`)

`GOCLAW_GATEWAY_URL` giờ điều khiển **tất cả** lệnh vận hành HTTP, không chỉ riêng `auth`. Kết hợp với `--token` / `GOCLAW_GATEWAY_TOKEN` cho bearer token.

## OpenTelemetry Export

OTel exporter chỉ được compile khi thêm `-tags otel`. Build mặc định không có dependency OTel, tiết kiệm khoảng 15–20 MB dung lượng binary.

### Build với OTel support

```bash
go build -tags otel -o goclaw .
```

### Cấu hình qua environment

```bash
export GOCLAW_TELEMETRY_ENABLED=true
export GOCLAW_TELEMETRY_ENDPOINT=localhost:4317   # OTLP gRPC endpoint
export GOCLAW_TELEMETRY_PROTOCOL=grpc             # "grpc" (mặc định) hoặc "http"
export GOCLAW_TELEMETRY_INSECURE=true             # bỏ qua TLS cho local dev
export GOCLAW_TELEMETRY_SERVICE_NAME=goclaw-gateway
```

Hoặc qua `config.json`:

```json
{
  "telemetry": {
    "enabled": true,
    "endpoint": "tempo:4317",
    "protocol": "grpc",
    "insecure": false,
    "service_name": "goclaw-gateway"
  }
}
```

Spans được export theo `gen_ai.*` semantic conventions (OpenTelemetry GenAI SIG), cộng thêm các `goclaw.*` custom attributes để liên kết với PostgreSQL trace store.

LLM, tool và agent span được export ngay khi bắt đầu. Kết quả của chúng (token count, finish reason, duration, thời điểm kết thúc, output và trạng thái lỗi) chỉ được ghi vào PostgreSQL, nên hãy tra cứu ở đó hoặc trên dashboard theo `goclaw.trace_id`.

OTel exporter batch spans với max batch size 100 và timeout 5 giây.

## Tích hợp Jaeger

Overlay `docker-compose.otel.yml` có sẵn sẽ khởi động Jaeger all-in-one và kết nối tự động với GoClaw:

```bash
docker compose \
  -f docker-compose.yml \
  -f docker-compose.postgres.yml \
  -f docker-compose.otel.yml \
  up
```

Jaeger UI tại **http://localhost:16686**.

Overlay cài đặt:

```yaml
# docker-compose.otel.yml (trích)
services:
  jaeger:
    image: jaegertracing/all-in-one:1.68.0
    ports:
      - "16686:16686"  # Jaeger UI
      - "4317:4317"    # OTLP gRPC
      - "4318:4318"    # OTLP HTTP
    environment:
      - COLLECTOR_OTLP_ENABLED=true

  goclaw:
    build:
      args:
        ENABLE_OTEL: "true"   # compile với -tags otel
    environment:
      - GOCLAW_TELEMETRY_ENABLED=true
      - GOCLAW_TELEMETRY_ENDPOINT=jaeger:4317
      - GOCLAW_TELEMETRY_PROTOCOL=grpc
      - GOCLAW_TELEMETRY_INSECURE=true
```

## Các Attribute Chính trong Exported Spans

| Attribute | Mô tả |
|-----------|-------|
| `gen_ai.request.model` | Tên LLM model |
| `gen_ai.system` | Provider (anthropic, openai, v.v.) |
| `goclaw.span_type` | `llm_call`, `tool_call`, `agent`, `event` |
| `goclaw.tool.name` | Tên tool cho tool span |
| `goclaw.trace_id` | UUID liên kết về PostgreSQL |
| `goclaw.duration_ms` | Wall-clock duration (chỉ `event` span) |

## Phân tích Usage

GoClaw tổng hợp token counts và chi phí thành hourly snapshots qua background worker (chạy lúc HH:05:00 UTC). Dữ liệu này cung cấp cho biểu đồ usage trên dashboard và các API endpoint `/v1/usage/timeseries`, `/v1/usage/breakdown` và `/v1/usage/summary`.

Bảng `usage_snapshots` lưu trữ aggregates được tính sẵn theo giờ, agent, provider, model, channel và tenant (user chỉ ở dạng số lượng duy nhất) — giúp dashboard query nhanh ngay cả với hàng triệu spans. Khi khởi động, worker tự động backfill các giờ bị bỏ lỡ.

Bảng `activity_logs` ghi lại hành động admin, thay đổi config, và sự kiện bảo mật như một audit trail.

## Streaming Log Thời gian thực

WebSocket client đã kết nối có thể subscribe nhận live log events. Tầng `LogTee` chặn tất cả `slog` records và:

1. Cache 100 entry gần nhất trong ring buffer (subscriber mới nhận history gần đây)
2. Broadcast đến client đã subscribe theo log level họ chọn
3. Tự động ẩn các field nhạy cảm: `key`, `token`, `secret`, `password`, `dsn`, `credential`, `authorization`, `cookie`

Điều này nghĩa là người dùng dashboard xem log thời gian thực mà không cần SSH, và secrets không bao giờ bị lộ qua log stream.

## Các vấn đề thường gặp

| Vấn đề | Nguyên nhân có thể | Cách xử lý |
|--------|-------------------|------------|
| Không có span trong Jaeger | Binary build thiếu `-tags otel` | Rebuild với `go build -tags otel` |
| `GOCLAW_TELEMETRY_ENABLED` bị bỏ qua | Thiếu OTel build tag | Kiểm tra `ENABLE_OTEL: "true"` trong docker build args |
| Span buffer full (log warning) | Agent throughput cao | Tăng buffer hoặc giảm flush interval trong code |
| Input preview bị cắt | Input dài hơn giới hạn preview (mặc định 40.000 ký tự) | Đặt `GOCLAW_TRACE_VERBOSE=1` để nâng giới hạn lên 200.000 |
| Spans xuất hiện trong DB nhưng không trong Jaeger | Endpoint cấu hình sai | Kiểm tra `GOCLAW_TELEMETRY_ENDPOINT` và khả năng kết nối port |

## Tiếp theo

- [Production Checklist](/deploy-checklist) — khuyến nghị monitoring và alerting
- [Docker Compose Setup](/deploy-docker-compose) — tham chiếu đầy đủ compose file
- [Security Hardening](/deploy-security) — bảo mật deployment

<!-- goclaw-source: fabe86b3 | updated: 2026-06-30 -->
