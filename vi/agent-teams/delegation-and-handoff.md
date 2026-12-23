> Bản dịch từ [English version](/teams-delegation)

# Delegation & Handoff

Delegation cho phép lead giao việc cho member agent thông qua task board. Các agent được nối bằng agent link cũng có thể gửi việc trực tiếp cho nhau bằng tool `delegate`.

## Luồng Delegation của Agent

Delegation hoạt động thông qua tool `team_tasks` — lead tạo task với assignee, hệ thống tự động dispatch đến member được giao:

```mermaid
flowchart TD
    LEAD["Lead nhận yêu cầu người dùng"] --> CREATE["1. Tạo task trên board<br/>team_tasks(action=create,<br/>assignee=member)"]
    CREATE --> DISPATCH["2. Hệ thống auto-dispatch<br/>đến member được giao"]
    DISPATCH --> MEMBER["Member agent thực thi<br/>trong session độc lập"]
    MEMBER --> COMPLETE["3. Task tự động hoàn thành<br/>với kết quả"]
    COMPLETE --> ANNOUNCE["4. Kết quả được thông báo<br/>lại cho lead"]

    subgraph "Delegation Song song"
        CREATE2["tạo task → member_A"] --> RUNA["Member A làm việc"]
        CREATE3["tạo task → member_B"] --> RUNB["Member B làm việc"]
        RUNA --> COLLECT["Kết quả tích lũy"]
        RUNB --> COLLECT
        COLLECT --> ANNOUNCE2["Một thông báo kết hợp<br/>duy nhất đến lead"]
    end
```

> **Lưu ý**: Tool `spawn` chỉ dùng cho **self-clone subagent** — không nhận tham số `agent`. Để delegate cho team member, dùng `team_tasks(action="create", assignee=...)`.

### Tool `delegate`

Các agent được kết nối bằng agent link có thể delegate mà không cần task board:

```json
{
  "agent_key": "analyst_agent",
  "task": "Summarize the Q1 revenue figures",
  "mode": "sync",
  "timeout": 300
}
```

| Tham số | Bắt buộc | Mô tả |
|---------|----------|-------|
| `agent_key` | Có | Key của agent đích; phải có một link đang hoạt động cho phép hướng này |
| `task` | Có | Việc agent đích cần làm |
| `mode` | Không | `async` (mặc định): trả về ngay, kết quả được thông báo lại sau. `sync`: chờ và trả kết quả trực tiếp |
| `timeout` | Không | Số giây chờ ở chế độ `sync` (mặc định 300, tối đa 600) |

Link được tạo bằng method WebSocket `agents.links.create` hoặc trong dashboard. Việc tạo team không tạo link.

## Tạo Delegation Task

Dùng tool `team_tasks` với `action: "create"` và `assignee` bắt buộc:

```json
{
  "action": "create",
  "subject": "Phân tích xu hướng thị trường trong báo cáo Q1",
  "description": "Tập trung vào dữ liệu doanh thu Q1 và phân tích đối thủ",
  "assignee": "analyst_agent"
}
```

Hệ thống validate và auto-dispatch:
- **`assignee` là bắt buộc** — mỗi task phải được giao cho một team member
- **Assignee phải là team member** — non-member bị từ chối
- **Lead không thể tự giao cho mình** — tránh vòng lặp dual-session
- **Auto-dispatch**: sau khi turn của lead kết thúc, task pending được dispatch đến agent được giao

**Các guard được áp dụng**:
- Tối đa **3 lần dispatch** mỗi task — auto-fail sau 3 lần để tránh vòng lặp vô hạn
- Task dispatch đến lead agent bị chặn và auto-fail
- Member request (non-lead) có thể yêu cầu leader phê duyệt trước khi dispatch

> **Kiểm tra trước**: Lead phải `search` hoặc `list` các task hiện có trước lần `create` đầu tiên trong một turn. Nếu không, `create` trả về lỗi yêu cầu kiểm tra các task tương tự.

## Delegation Song song

Tạo nhiều task trong cùng một turn — chúng dispatch đồng thời sau turn:

```json
// Lead tạo 2 task trong một turn
{"action": "create", "subject": "Trích xuất sự kiện", "assignee": "analyst1"}
{"action": "create", "subject": "Trích xuất ý kiến", "assignee": "analyst2"}
```

Kết quả được thu thập qua **hàng đợi producer-consumer** (`BatchQueue[T]`) gộp các kết quả hoàn thành lẻ tẻ thành một lần chạy LLM thông báo duy nhất. Lead nhận một tin nhắn kết hợp thay vì bị gián đoạn riêng lẻ theo từng member — giảm đáng kể chi phí token.

## Cải tiến Sub-Agent Song song (#600)

Ngoài delegation cho team member, lead có thể spawn **self-clone subagent** bằng tool `spawn` cho các khối lượng công việc song song không yêu cầu một team member cụ thể:

```json
{"action": "spawn", "task": "Tóm tắt báo cáo PDF", "label": "pdf-summarizer"}
```

Các hành vi chính được giới thiệu trong cải tiến sub-agent song song:

### Delegation Thông minh của Leader

Prompt delegation của leader là **có điều kiện** — chỉ kích hoạt khi tình huống thực sự yêu cầu delegation, thay vì bắt buộc với mọi lần spawn. Điều này tránh lãng phí turn LLM khi phản hồi trực tiếp phù hợp hơn.

### `spawn(action=wait)` — Điều phối WaitAll

Chặn parent cho đến khi tất cả children đã spawn hoàn thành:

```json
{"action": "wait", "timeout": 300}
```

- Turn của parent tạm dừng cho đến khi tất cả subagent đang hoạt động kết thúc (hoặc hết timeout)
- Cho phép các workflow đa bước phối hợp khi lead cần kết quả trước khi tiếp tục
- Timeout mặc định: 300 giây

### Auto-Retry với Linear Backoff

Lỗi LLM của subagent kích hoạt retry tự động. Cấu hình qua `SubagentConfig`:

| Trường | Mặc định | Mô tả |
|-------|---------|-------|
| `MaxRetries` | `2` | Số lần retry tối đa mỗi subagent |
| Backoff | linear | Mỗi lần retry chờ `attempt × 2s` trước khi chạy lại |

### Giới hạn Rate theo Edition

Giới hạn đồng thời theo phạm vi tenant trên struct Edition:

| Giới hạn | Trường | Mô tả |
|---------|-------|-------|
| Subagent đồng thời | `MaxSubagentConcurrent` | Số subagent đồng thời tối đa mỗi tenant |
| Độ sâu spawn | `MaxSubagentDepth` | Độ sâu lồng tối đa (subagent spawn subagent) |

Khi đạt giới hạn, spawn bị từ chối với thông báo lỗi rõ ràng để LLM có thể điều chỉnh.

### Bảng `subagent_tasks` (Migration 34)

Trạng thái subagent task được lưu vào bảng database `subagent_tasks` (migration 000034). Interface `SubagentTaskStore` với implementation PostgreSQL cung cấp:
- Theo dõi task bền vững qua các lần khởi động lại
- Persistence write-through từ `SubagentManager`
- Lưu trữ chi phí token theo từng task

### Theo dõi Chi phí Token

Số token đầu vào và đầu ra mỗi subagent được tích lũy và bao gồm trong:
- Tin nhắn thông báo gửi đến lead
- Bản ghi DB `subagent_tasks` để thanh toán và quan sát

### Persistence Prompt Compaction

Khi context của lead agent được compaction (tóm tắt), trạng thái subagent và team task đang chờ được bảo tồn trong compaction prompt. Tính liên tục công việc được duy trì — lead không mất dấu các task đang thực hiện sau khi tóm tắt.

### Lệnh Telegram

Hai lệnh bot Telegram có sẵn để theo dõi công việc subagent:

| Lệnh | Mô tả |
|------|-------|
| `/subagents` | Liệt kê tất cả subagent task đang hoạt động kèm trạng thái |
| `/subagent <id>` | Hiển thị chi tiết của một subagent task cụ thể từ DB |

### Hạn chế Tool của Subagent

`team_tasks` bị chặn bên trong subagent qua `SubagentDenyAlways`. Subagent không thể tạo team task hoặc thực hiện điều phối team — chỉ lead mới có thể quản lý board của team.

## Tự động Hoàn thành & Artifacts

Khi một delegation kết thúc:

1. Task liên kết được đánh dấu `completed` cùng kết quả delegation
2. Tóm tắt kết quả được lưu trữ
3. Các file media (hình ảnh, tài liệu) được chuyển tiếp
4. Delegation artifacts được lưu với context team
5. Session được dọn dẹp

**Thông báo bao gồm**:
- Kết quả từ từng member agent
- Deliverable và file media
- Thống kê thời gian đã qua
- Hướng dẫn: trình bày kết quả cho người dùng, delegate follow-up, hoặc yêu cầu chỉnh sửa

## Tìm kiếm Delegation

Không có tool tìm kiếm target delegation. GoClaw liệt kê mọi agent mà agent hiện tại được link tới trong phần `## Delegation Targets` của system prompt, kèm agent key, display name và mô tả của link. Hãy viết `description` rõ ràng cho mỗi link để agent chọn đúng target.

Với team member, lead dùng danh sách member trong `TEAM.md` và phần `## Team Members`.

## Kiểm soát Truy cập: Agent Link

Mỗi delegation link (lead → member) có thể có kiểm soát truy cập riêng:

```json
{
  "user_allow": ["user_123", "user_456"],
  "user_deny": []
}
```

**Giới hạn đồng thời**:
- Mỗi link: có thể cấu hình qua `max_concurrent` trên agent link
- Mỗi agent: mặc định 5 delegation đồng thời nhắm vào một member bất kỳ (có thể cấu hình qua `max_delegation_load` của agent)

Khi đạt giới hạn, thông báo lỗi: `"Agent at capacity. Try a different agent or handle it yourself."`

## Handoff: Chuyển giao Hội thoại

Agent không thể chuyển hội thoại sang agent khác: không có tool handoff. Bạn có hai cách thay thế:

- **Tham vấn agent khác**: agent hiện tại dùng `delegate` (hoặc `team_tasks` trong một team) và trả lời người dùng bằng kết quả nhận được. Hội thoại vẫn ở agent hiện tại.
- **Định tuyến chat sang agent khác**: thêm một mục vào `bindings` trong gateway config, để tin nhắn mới từ chat đó đến agent bạn chọn. Xem [Định tuyến Agent](/agents-explained#định-tuyến-agent).

## Vòng lặp Đánh giá (Generator-Evaluator)

Với công việc lặp đi lặp lại, dùng mẫu evaluate với task creation:

```json
{"action": "create", "subject": "Tạo đề xuất ban đầu", "assignee": "generator_agent"}

// Chờ kết quả, sau đó:

{"action": "create", "subject": "Xem xét đề xuất và cung cấp phản hồi", "assignee": "evaluator_agent"}

// Generator tinh chỉnh dựa trên phản hồi...
```

**Lưu ý**: Hệ thống không tự động giới hạn số vòng lặp cho mẫu này. Hãy đặt giới hạn trong phần hướng dẫn của lead để tránh vòng lặp vô hạn.

## Cập nhật Tiến độ

Team có thể đăng cập nhật task vào chat nơi task được tạo. Tin nhắn được gửi khi có sự kiện xảy ra với task (được dispatch, báo cáo tiến độ, hoàn thành, thất bại), không theo chu kỳ thời gian:

```
📋 Task #3 "Analyze Q1 report" → dispatched to analyst_agent
⏳ Task #3 "Analyze Q1 report": 50% — comparing competitors
✅ Task #3 "Analyze Q1 report" completed
```

Object `notifications` trong team settings quyết định event nào được gửi. Thông báo tiến độ và thất bại tắt theo mặc định. Xem [Cấu hình Thông báo Team](./team-messaging.md#cấu-hình-thông-báo-team).

## Thực hành Tốt nhất

1. **Dùng `team_tasks` để delegate**: tạo task với `assignee` — hệ thống auto-dispatch
2. **Không dùng `spawn` để delegation**: `spawn` chỉ dùng cho self-clone, không dùng cho team member
3. **Tạo nhiều task trong một turn**: chúng dispatch song song sau turn
4. **Dùng `blocked_by`**: phối hợp thứ tự task với dependency
5. **Dùng `spawn(action=wait)`**: khi lead cần tất cả kết quả của subagent trước khi tiếp tục
6. **Đặt giới hạn vòng lặp trong hướng dẫn**: Tránh vòng lặp evaluate vô hạn

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
