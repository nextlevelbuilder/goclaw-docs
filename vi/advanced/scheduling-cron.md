> Bản dịch từ [English version](/scheduling-cron)

# Scheduling & Cron

> Kích hoạt agent tự động — một lần, theo chu kỳ lặp lại, hoặc theo biểu thức cron.

## Tổng quan

Dịch vụ cron của GoClaw cho phép bạn lên lịch cho bất kỳ agent nào chạy một tin nhắn theo lịch cố định. Các job được lưu vào PostgreSQL nên tồn tại qua các lần khởi động lại. Scheduler kiểm tra các job đến hạn mỗi giây và thực thi chúng trong các goroutine song song.

Có ba loại lịch:

| Loại | Trường | Mô tả |
|---|---|---|
| `at` | `atMs` | Thực thi một lần tại thời điểm Unix timestamp cụ thể (ms) |
| `every` | `everyMs` | Khoảng lặp lại tính bằng millisecond |
| `cron` | `expr` | Biểu thức cron 5 trường tiêu chuẩn (phân tích bởi gronx) |

Các job một lần (`at`) tự động bị xóa sau khi chạy.

```mermaid
stateDiagram-v2
    [*] --> Active: job created / enabled
    Active --> Running: due time reached
    Running --> Active: reschedule (every / cron)
    Running --> Deleted: one-time (at) after run
    Active --> Paused: enabled set to false
    Paused --> Active: enabled set to true
```

## Tạo Job

### Qua Dashboard

Vào **Cron → New Job**, điền lịch, tin nhắn agent cần xử lý, và (tùy chọn) channel giao hàng.

### Qua Gateway WebSocket API

GoClaw sử dụng WebSocket RPC. Gửi method call `cron.create`:

```json
{
  "type": "req",
  "id": "1",
  "method": "cron.create",
  "params": {
    "name": "daily-standup-summary",
    "schedule": {
      "kind": "cron",
      "expr": "0 9 * * 1-5",
      "tz": "Asia/Ho_Chi_Minh"
    },
    "message": "Summarize yesterday's GitHub activity and post a standup update.",
    "deliver": true,
    "deliverChannel": "telegram",
    "deliverTo": "123456789",
    "agentId": "3f2a1b4c-0000-0000-0000-000000000000"
  }
}
```

### Qua tool `cron` tích hợp sẵn (job do agent tạo)

Agent có thể tự lên lịch các task theo dõi trong quá trình hội thoại bằng tool `cron` với `action: "add"`. GoClaw tự động loại bỏ thụt đầu dòng tab trong trường `description` và kiểm tra tham số để ngăn tạo job sai định dạng.

```json
{
  "action": "add",
  "job": {
    "name": "check-server-health",
    "schedule": { "kind": "every", "everyMs": 300000 },
    "message": "Check if the API server is responding and alert me if it's down."
  }
}
```

### Qua CLI

```bash
# Liệt kê job (chỉ hiện active)
goclaw cron list

# Liệt kê tất cả kể cả disabled
goclaw cron list --all

# Liệt kê dạng JSON
goclaw cron list --json

# Bật hoặc tắt job
goclaw cron toggle <jobId> true
goclaw cron toggle <jobId> false

# Xóa job
goclaw cron delete <jobId>
```

## Các trường Job

| Trường | Kiểu | Mô tả |
|---|---|---|
| `name` | string | Slug nhận diện — chỉ dùng chữ thường, số, dấu gạch ngang (ví dụ: `daily-report`). Phải duy nhất theo từng agent và tenant — tạo job với tên đã được dùng sẽ thất bại (job tạo không có `agentId` không được kiểm tra) |
| `agentId` | string | UUID agent chạy job (bỏ trống để dùng agent mặc định) |
| `enabled` | bool | `true` = đang hoạt động, `false` = tạm dừng |
| `schedule.kind` | string | `at`, `every`, hoặc `cron` |
| `schedule.atMs` | int64 | Unix timestamp tính bằng ms (cho `at`) |
| `schedule.everyMs` | int64 | Khoảng thời gian tính bằng ms (cho `every`) |
| `schedule.expr` | string | Biểu thức cron 5 trường (cho `cron`) |
| `schedule.tz` | string | Múi giờ IANA cho biểu thức `cron`. Bỏ trống để dùng múi giờ mặc định của gateway. Bị bỏ qua với `at` (timestamp tuyệt đối) và `every` (khoảng thời gian) |
| `message` | string | Văn bản agent nhận làm đầu vào |
| `stateless` | bool | Chạy không cần session history — tiết kiệm token cho các tác vụ định kỳ đơn giản. Mặc định `true` với job tạo bằng `cron.create`; job do tool `cron` của agent tạo sẽ giữ history (`false`) |
| `deliver` | bool | `true` = giao kết quả đến channel; `false` = agent xử lý âm thầm. Khi tool `cron` của agent tạo job từ channel thực (Telegram, v.v.), giá trị này luôn được đặt thành `true`, kể cả khi truyền `false`. Việc giao hàng vẫn bị triệt tiêu nếu output chứa token `NO_REPLY` — xem [Triệt tiêu NO_REPLY](#triệt-tiêu-no_reply) |
| `channel` | string | Channel đích: `telegram`, `discord`, v.v. Đây là tên trường trong tool `cron` của agent, tool này tự điền từ context khi `deliver` là `true`. Trong `cron.create` và `cron.update`, dùng `deliverChannel` |
| `to` | string | Chat ID hoặc định danh người nhận. Đây là tên trường trong tool `cron` của agent, tool này tự điền từ context khi `deliver` là `true`. Trong `cron.create` và `cron.update`, dùng `deliverTo` |
| `deleteAfterRun` | bool | Tự động đặt `true` cho job `at`; có thể đặt thủ công cho bất kỳ job nào |
| `wakeHeartbeat` | bool | Khi `true`, kích hoạt chạy [Heartbeat](heartbeat.md) ngay sau khi cron job hoàn thành. Hữu ích cho các job cần báo cáo trạng thái qua hệ thống heartbeat |

## Biểu thức lịch

### `at` — chạy một lần tại thời điểm cụ thể

```json
{
  "kind": "at",
  "atMs": 1741392000000
}
```

Job bị xóa sau khi kích hoạt. Nếu `atMs` đã qua, `cron.create` vẫn tạo job nhưng job không bao giờ chạy; tool `cron` của agent từ chối kèm lỗi.

### `every` — khoảng lặp lại

```json
{ "kind": "every", "everyMs": 3600000 }
```

Các khoảng phổ biến:

| Biểu thức | Khoảng |
|---|---|
| `60000` | Mỗi phút |
| `300000` | Mỗi 5 phút |
| `3600000` | Mỗi giờ |
| `86400000` | Mỗi 24 giờ |

### `cron` — biểu thức cron 5 trường

```json
{ "kind": "cron", "expr": "30 8 * * *", "tz": "UTC" }
```

Định dạng 5 trường: `phút giờ ngày-trong-tháng tháng ngày-trong-tuần`

| Biểu thức | Ý nghĩa |
|---|---|
| `0 9 * * 1-5` | 09:00 các ngày trong tuần |
| `30 8 * * *` | 08:30 mỗi ngày |
| `0 */4 * * *` | Mỗi 4 giờ |
| `0 0 1 * *` | Nửa đêm ngày 1 mỗi tháng |
| `*/15 * * * *` | Mỗi 15 phút |

Biểu thức được phân tích bằng [gronx](https://github.com/adhocore/gronx). Chúng **không** được validate khi tạo job: biểu thức không hợp lệ được lưu thành job đang bật nhưng không có lần chạy tiếp theo, nên job không bao giờ kích hoạt. Hãy kiểm tra job vừa tạo có `nextRunAtMs`. `cron.update` validate lịch và từ chối biểu thức không hợp lệ kèm lỗi.

## Quản lý Job

GoClaw quản lý cron qua các WebSocket RPC method:

| Method | Mô tả |
|---|---|
| `cron.list` | Liệt kê job (`includeDisabled: true` để gồm cả disabled) |
| `cron.create` | Tạo job mới |
| `cron.update` | Cập nhật job (`jobId` + object `patch`) |
| `cron.delete` | Xóa job (`jobId`) |
| `cron.toggle` | Bật hoặc tắt job (`jobId` + `enabled: bool`) |
| `cron.run` | Chạy job ngay (`jobId`), dù đã đến hạn hay chưa |
| `cron.runs` | Xem lịch sử chạy (`jobId`, `limit`, `offset`) |
| `cron.status` | Trạng thái scheduler (số job active, cờ running) |

**Ví dụ:**

```json
// Tạm dừng job
{ "method": "cron.toggle", "params": { "jobId": "<id>", "enabled": false } }

// Cập nhật lịch
{ "method": "cron.update", "params": { "jobId": "<id>", "patch": { "schedule": { "kind": "cron", "expr": "0 10 * * *" } } } }

// Kích hoạt thủ công (bất kể lịch)
{ "method": "cron.run", "params": { "jobId": "<id>" } }

// Xem lịch sử chạy (mặc định 20 gần nhất)
{ "method": "cron.runs", "params": { "jobId": "<id>", "limit": 20, "offset": 0 } }
```

## Vòng đời Job

- **Active** — `enabled: true`, `nextRunAtMs` được đặt; sẽ kích hoạt khi đến hạn.
- **Paused** — `enabled: false`, `nextRunAtMs` bị xóa; bỏ qua bởi scheduler.
- **Running** — đang thực thi agent turn; `nextRunAtMs` bị xóa cho đến khi thực thi xong để tránh chạy trùng.
- **Completed (one-time)** — job `at` bị xóa khỏi store sau khi kích hoạt.

Scheduler kiểm tra job mỗi 1 giây. Job đến hạn được dispatch trong các goroutine song song. Run log được lưu vào bảng `cron_run_logs` trên PostgreSQL và truy cập được qua method `cron.runs`.

Job thất bại ghi `lastStatus: "error"` và `lastError` kèm thông báo. Job vẫn ở trạng thái enabled và sẽ thử lại vào lần tick tiếp theo (trừ khi là job một lần `at`).

## Triệt tiêu NO_REPLY

Ngay cả khi một job được cấu hình để giao hàng (`deliver: true` kèm channel đích và chat ID), GoClaw sẽ **không** gửi kết quả đến channel nếu output của agent chứa token `NO_REPLY`.

- So khớp theo **toàn từ** và **không phân biệt hoa thường** (`NO_REPLY`, `no_reply`, v.v.), nên token phải đứng độc lập — sẽ không khớp khi nằm bên trong một từ dài hơn.
- Khi bị triệt tiêu, run vẫn hoàn thành và được ghi log; chỉ việc giao đến channel bị bỏ qua (một log mức info ghi lại rằng việc giao hàng đã bị triệt tiêu).

Điều này cho phép một agent theo lịch tự quyết định tại runtime rằng không có gì đáng để gửi — ví dụ, một health check chỉ trả lời khi có sự cố:

```json
{
  "name": "api-health-check",
  "schedule": { "kind": "every", "everyMs": 300000 },
  "message": "Check https://api.example.com/health. If it returns 200, reply with exactly NO_REPLY. Otherwise describe what is wrong.",
  "deliver": true,
  "deliverChannel": "telegram",
  "deliverTo": "123456789"
}
```

Token `NO_REPLY` tuân theo cùng quy ước được dùng xuyên suốt GoClaw — xem [Cách GoClaw hoạt động](../core-concepts/how-goclaw-works.md) và [Sessions & History](../core-concepts/sessions-and-history.md).

## Retry — Exponential Backoff

Khi một cron job thất bại, GoClaw tự động thử lại với exponential backoff trước khi ghi log lỗi.

| Tham số | Mặc định |
|---------|---------|
| Max retry | 3 |
| Delay cơ bản | 2 giây |
| Max delay | 30 giây |
| Jitter | ±25% |
| Giới hạn thời gian mỗi lần thử | 10 phút (`cron.job_timeout` trong file config, ví dụ `"30m"`) |

Lần thử vượt quá giới hạn thời gian sẽ bị dừng và tính là thất bại, nên một job luôn chạy quá lâu sẽ được khởi chạy tối đa 4 lần. Hãy tăng `cron.job_timeout` cho các job dài.

**Công thức:** `delay = min(base × 2^attempt, max) ± 25% jitter`

Ví dụ: thất bại → 2s → thử lại → thất bại → 4s → thử lại → thất bại → 8s → thử lại → thất bại → ghi log lỗi.

## Lane Scheduler & Hành vi Queue

GoClaw định tuyến tất cả request — cron job, chat user, delegation — qua các scheduler lane có tên với giới hạn concurrency có thể cấu hình.

### Giá trị mặc định của lane

| Lane | Concurrency | Mục đích |
|------|:-----------:|---------|
| `main` | 30 | Phiên chat user chính |
| `subagent` | 50 | Sub-agent được spawn bởi main agent |
| `team` | 100 | Thực thi agent team/delegation |
| `cron` | 30 | Cron job theo lịch |

Tất cả giá trị có thể cấu hình qua biến môi trường (`GOCLAW_LANE_MAIN`, `GOCLAW_LANE_SUBAGENT`, `GOCLAW_LANE_TEAM`, `GOCLAW_LANE_CRON`).

### Giá trị mặc định của session queue

Mỗi session có queue tin nhắn riêng. Khi queue đầy, tin nhắn cũ nhất bị drop để nhường chỗ cho tin nhắn mới.

| Tham số | Mặc định | Mô tả |
|---------|---------|-------|
| `mode` | `queue` | Chế độ queue (xem bên dưới) |
| `cap` | 10 | Max tin nhắn trong queue |
| `drop` | `old` | Drop tin cũ nhất khi đầy |
| `debounce_ms` | 800 | Gộp tin nhắn nhanh trong khoảng thời gian này |

### Chế độ queue

| Chế độ | Hành vi |
|--------|---------|
| `queue` | FIFO — tin nhắn chờ đến khi có slot chạy |
| `followup` | Giống `queue` — tin nhắn được xếp hàng như follow-up |
| `interrupt` | Hủy run hiện tại, drain queue, bắt đầu tin nhắn mới ngay lập tức |

### Adaptive throttle

Khi lịch sử hội thoại của session vượt quá **60% context window**, scheduler tự động giảm concurrency xuống 1 cho session đó. Điều này ngăn tràn context window trong các giai đoạn có lưu lượng cao.

### /stop và /stopall

Lệnh `/stop` và `/stopall` được chặn **trước** debouncer 800ms để không bao giờ bị gộp chung với tin nhắn user đến.

| Lệnh | Hành vi |
|------|---------|
| `/stop` | Hủy task đang chạy cũ nhất; các task khác tiếp tục |
| `/stopall` | Hủy tất cả task đang chạy và drain queue |

## Ví dụ

Các ví dụ này là params của `cron.create`.

### Bản tin tức buổi sáng qua Telegram

```json
{
  "name": "morning-briefing",
  "schedule": { "kind": "cron", "expr": "0 7 * * *", "tz": "Asia/Ho_Chi_Minh" },
  "message": "Give me a brief summary of today's tech news headlines.",
  "deliver": true,
  "deliverChannel": "telegram",
  "deliverTo": "123456789"
}
```

### Kiểm tra sức khỏe định kỳ (âm thầm — agent tự quyết định có cảnh báo không)

```json
{
  "name": "api-health-check",
  "schedule": { "kind": "every", "everyMs": 300000 },
  "message": "Check https://api.example.com/health and alert me on Telegram if it returns a non-200 status.",
  "deliver": false
}
```

Nếu agent tạo job từ một chat channel bằng tool `cron`, `deliver: false` không giữ cho job im lặng. Hãy để job trả lời `NO_REPLY` khi không có gì cần báo cáo (xem [Triệt tiêu NO_REPLY](#triệt-tiêu-no_reply)), hoặc cập nhật job sau đó.

### Nhắc nhở một lần

```json
{
  "name": "meeting-reminder",
  "schedule": { "kind": "at", "atMs": 1741564200000 },
  "message": "Remind me that the quarterly review meeting starts in 15 minutes.",
  "deliver": true,
  "deliverChannel": "telegram",
  "deliverTo": "123456789"
}
```

## Các vấn đề thường gặp

| Vấn đề | Nguyên nhân | Giải pháp |
|---|---|---|
| Job không bao giờ chạy | `enabled: false`, `atMs` đã qua, hoặc biểu thức cron không hợp lệ khi tạo | Kiểm tra job đang bật và có `nextRunAtMs`; bật lại hoặc cập nhật lịch |
| `invalid cron expression` khi cập nhật | Biểu thức sai định dạng (ví dụ: cú pháp Quartz 6 trường) | Dùng cron 5 trường tiêu chuẩn |
| `invalid timezone` | Chuỗi múi giờ IANA không hợp lệ | Dùng múi giờ hợp lệ từ database IANA tz, ví dụ `America/New_York` |
| Job chạy nhưng agent không nhận tin nhắn | Trường `message` rỗng | Đặt `message` khác rỗng |
| Lỗi validation `name` | Tên không phải slug hợp lệ | Dùng chữ thường, số, dấu gạch ngang (ví dụ: `daily-report`) |
| Job chạy nhưng không có gì được giao | `cron.create` được gọi với `channel`/`to`, nên đích giao hàng bị trống | Dùng `deliverChannel` và `deliverTo` |
| Tên job trùng lặp | `name` đã tồn tại cho agent và tenant này | Tên job phải duy nhất theo `(agent_id, tenant_id, name)` — mỗi cặp agent/tenant áp dụng ràng buộc unique này (migration 047). Dùng tên khác hoặc cập nhật job hiện có |
| Thực thi trùng lặp | Clock skew giữa các lần khởi động lại (trường hợp hiếm gặp) | Scheduler xóa `next_run_at` trong DB trước khi dispatch; khi khởi động lại, job stale được tự động recompute |
| Run log trống | Job chưa kích hoạt lần nào | Kích hoạt thủ công qua method `cron.run` |

## Evolution Cron (v3 Background Worker)

GoClaw chạy một background cron nội bộ cho engine evolution agent v3. Đây không phải job do người dùng quản lý — nó tự khởi động khi gateway bắt đầu.

| Chu kỳ | Hành động |
|---------|----------|
| 1 phút sau khi khởi động (warm-up) | Phân tích suggestion ban đầu cho tất cả agent có bật evolution |
| Hằng ngày lúc 03:00, 09:00, 15:00 và 21:00 (giờ server) | Chạy lại phân tích suggestion (`SuggestionEngine.Analyze`) cho tất cả agent đang hoạt động đã bật cả hai cờ evolution |
| Chủ nhật lúc 03:00 (giờ server) | Đánh giá suggestion đã áp dụng; rollback nếu quality metric bị thoái lui (`EvaluateApplied`) |

**Cách hoạt động:**

1. Khi khởi động, `runEvolutionCron` bắt đầu như goroutine nền trong `cmd/gateway_evolution_cron.go`
2. Nó liệt kê tất cả agent đang hoạt động và kiểm tra các cờ `self_evolution_metrics` và `self_evolution_suggestions` trên từng agent
3. Với các agent đủ điều kiện, `SuggestionEngine.Analyze` tạo suggestion cải thiện dựa trên conversation metric
4. Hàng tuần, `EvaluateApplied` kiểm tra suggestion đã áp dụng so với ngưỡng guardrail và tự động rollback nếu có thoái lui

**Để bật evolution cho một agent**, đặt cả `self_evolution_metrics` và `self_evolution_suggestions` thành `true` trong `other_config` của agent, qua dashboard hoặc `PATCH /v1/agents/{id}/v3-flags`. Nếu chỉ bật `self_evolution_metrics`, metrics được thu thập nhưng không có suggestion nào được tạo. Không cần thay đổi config.json.

> Evolution cron chạy với timeout 5 phút mỗi chu kỳ. Lỗi với từng agent được log ở debug level và không hủy chu kỳ cho các agent khác.

## Tiếp theo

- [Heartbeat](heartbeat.md) — kiểm tra định kỳ chủ động với tính năng triệt tiêu thông minh
- [Custom Tools](../advanced/custom-tools.md) — các cách mở rộng khả năng của agent trong các turn theo lịch
- [Skills](../advanced/skills.md) — inject kiến thức domain để agent theo lịch hiệu quả hơn
- [Sandbox](../advanced/sandbox.md) — cô lập thực thi code trong các agent turn theo lịch

<!-- goclaw-source: fabe86b3 | updated: 2026-06-30 -->
