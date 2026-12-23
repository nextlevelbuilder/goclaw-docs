> Bản dịch từ [English version](/teams-messaging)

# Team Messaging

Các thành viên team giao tiếp qua comment trên task. Lead và member dùng hành động `comment` của tool `team_tasks`, và GoClaw gửi comment của member đến lead cùng với kết quả task. Không có mailbox hay tool nhắn tin trực tiếp riêng.

## Comment trên Task

| Tham số | Bắt buộc | Mô tả |
|---------|----------|-------|
| `action` | Có | `comment` |
| `task_id` | Với lead | UUID của task. Member đang làm một task được dispatch có thể bỏ qua — task hiện tại sẽ được dùng |
| `text` | Có | Nội dung comment, tối đa 10.000 ký tự |
| `type` | Không | `note` (mặc định) hoặc `blocker` |

## Đăng Comment

**Member comment trên task hiện tại**:

```json
{
  "action": "comment",
  "text": "Hai trong năm nguồn bị giới hạn trả phí, nên tôi đã dùng bản tóm tắt công khai."
}
```

**Điều gì xảy ra**:
1. Comment được lưu trên task
2. Event `team.task.commented` được broadcast đến UI
3. Khi run của member kết thúc, 5 comment gần nhất được thêm vào kết quả thông báo cho lead

**Phản hồi**:
```
Comment added to task #3 "Extract key points" (id: <uuid>). Your comment will be included in the task report sent to the leader. Continue working on the task.
```

Member đang chạy sẽ không thấy comment mới từ lead. Để đổi hướng công việc, hãy chờ kết quả rồi tạo task tiếp theo, hoặc hủy task và tạo task mới.

**Bảo vệ xuyên team**: Bạn chỉ có thể comment trên task của team mình. Task ID khác sẽ thất bại với lỗi `"task does not belong to your team"`.

## Báo cáo Blocker

Comment với `type="blocker"` làm fail task và cho lead biết còn thiếu gì:

```json
{
  "action": "comment",
  "type": "blocker",
  "text": "Tôi cần dataset thô cho bước 2."
}
```

Xem [Blocker Escalation](./task-board.md#blocker-escalation) để biết toàn bộ luồng.

## Nhờ Teammate Giúp đỡ

Member không thể nhắn tin trực tiếp cho nhau. Nếu team cho phép member request, member có thể tạo task `request` cho một teammate:

```json
{
  "action": "create",
  "task_type": "request",
  "subject": "Xem lại phần phương pháp luận",
  "assignee": "analyst_agent"
}
```

Member request tắt theo mặc định. Bật trong team settings:

```json
{
  "member_requests": {
    "enabled": true,
    "auto_dispatch": true
  }
}
```

Với `auto_dispatch: false` (mặc định), request được tạo ở trạng thái `pending` thay vì được dispatch ngay cho teammate.

## Đọc Comment

`team_tasks(action="get", task_id="<uuid>")` trả về task kèm comment, event và tệp đính kèm.

## Domain Event Bus

Ngoài các event task, GoClaw còn sử dụng **Domain Event Bus** có kiểu (`eventbus.DomainEventBus`) để lan truyền sự kiện nội bộ qua pipeline v3. Bus này tách biệt với message bus channel dùng cho routing.

Domain event bus được định nghĩa trong `internal/eventbus/domain_event_bus.go`:

```go
type DomainEventBus interface {
    Publish(event DomainEvent)                                    // enqueue không chặn
    Subscribe(eventType EventType, handler DomainEventHandler) func() // trả về fn hủy đăng ký
    Start(ctx context.Context)
    Drain(timeout time.Duration) error
}
```

**Đặc điểm chính**:
- Worker pool bất đồng bộ (mặc định 2 worker, độ sâu hàng đợi 1000)
- Cửa sổ dedup theo `SourceID` (mặc định 5 phút) — ngăn xử lý trùng lặp
- Retry có thể cấu hình (mặc định 3 lần với backoff theo cấp số nhân)
- Drain nhẹ nhàng khi tắt

**Danh mục loại sự kiện** (định nghĩa trong `eventbus/event_types.go`):

| Loại sự kiện | Kích hoạt khi |
|-------------|--------------|
| `session.completed` | Một agent run kết thúc |
| `episodic.created` | Tóm tắt bộ nhớ episodic được lưu |
| `entity.upserted` | Entity trong knowledge graph được cập nhật |
| `run.completed` | Agent pipeline run kết thúc |
| `tool.executed` | Tool call hoàn thành (để thu thập metrics) |
| `vault.doc_upserted` | Tài liệu vault được đăng ký hoặc cập nhật |
| `delegate.sent` | Delegation được dispatch đến member |
| `delegate.completed` | Delegatee hoàn thành thành công |
| `delegate.failed` | Delegation thất bại |

Các sự kiện này cung cấp năng lượng cho pipeline enrichment v3 (bộ nhớ episodic, knowledge graph, lập chỉ mục vault) độc lập với các WebSocket team event dùng cho UI.

## Sự kiện Team WebSocket

Để cập nhật UI theo thời gian thực, hoạt động team phát sự kiện WebSocket qua `msgBus.Broadcast`. Các sự kiện này tách biệt với domain event bus và nhắm đến các client dashboard đang kết nối.

Khi một comment được đăng, event `team.task.commented` được broadcast đến UI:

```json
{
  "event": "team.task.commented",
  "payload": {
    "team_id": "550e8400-e29b-41d4-a716-446655440000",
    "task_id": "123e4567-e89b-12d3-a456-426614174000",
    "task_number": 3,
    "subject": "Extract key points",
    "status": "",
    "user_id": "...",
    "channel": "telegram",
    "chat_id": "...",
    "timestamp": "2026-03-16T12:34:56Z",
    "comment_text": "Two of the five sources are paywalled...",
    "actor_type": "agent",
    "actor_id": "researcher_agent"
  }
}
```

### API Sự kiện Vòng đời Task

Sự kiện vòng đời task (tạo, giao, hoàn thành, phê duyệt, từ chối, comment, thất bại, v.v.) cũng có sẵn qua REST endpoint:

```
GET /v1/teams/{id}/events
```

Endpoint này trả về nhật ký kiểm toán phân trang của tất cả thay đổi trạng thái task cho team, hữu ích để xem xét tuân thủ hoặc xây dựng dashboard tùy chỉnh.

## Trường hợp Sử dụng

**Ghi chú của member** (`comment`): "Dữ liệu chỉ bao gồm năm 2024. Tôi đã bỏ qua năm 2023."

**Blocker của member** (`comment`, `type="blocker"`): "Tôi bị blocked ở bước 2 — tôi cần dataset thô."

**Yêu cầu của member** (`create`, `task_type="request"`): "Xem lại phần phương pháp luận."

> **Lưu ý**: Dùng `team_tasks(action="progress")` để báo cáo cập nhật trạng thái thay vì comment.

## Tự động Fail khi Loop Kill

Nếu run của agent thành viên bị loop detector terminate (loop vô hạn hoặc bị kẹt), task tự động chuyển sang `failed`:

- Loop detector nhận diện pattern bị kẹt — cùng tool call với cùng args và result lặp lại, hoặc chuỗi read-only không có tiến triển
- Khi trigger mức critical, run bị kill và team task manager đánh dấu task là `failed`
- Agent lead được thông báo và có thể giao lại hoặc retry với hướng dẫn mới

Điều này ngăn vòng lặp vô hạn chặn tiến trình team — agent có thể an toàn thử các task thăm dò mà không lo bị kẹt vĩnh viễn.

## Cấu hình Thông báo Team

Các sự kiện task trong team có thể được chuyển tiếp đến kênh chat. Mặc định, chỉ các sự kiện quan trọng được bật để tránh ồn ào.

| Sự kiện | Mặc định | Mô tả |
|---------|---------|-------|
| `dispatched` | BẬT | Task được giao cho thành viên |
| `new_task` | BẬT | Task mới được tạo (do người dùng khởi tạo) |
| `completed` | BẬT | Task hoàn thành |
| `progress` | TẮT | Thành viên cập nhật tiến độ |
| `failed` | TẮT | Task thất bại |
| `commented` | TẮT | Bình luận được thêm vào task |
| `slow_tool` | TẮT | Cảnh báo khi tool call vượt quá ngưỡng thích ứng |

Chế độ giao hàng mặc định là `direct` (kênh outbound). Đặt `mode: "leader"` để chuyển tất cả thông báo qua lead agent.

Cấu hình thông báo trong team settings:

```json
{
  "notifications": {
    "dispatched": true,
    "new_task": true,
    "completed": true,
    "progress": false,
    "failed": false,
    "commented": false,
    "slow_tool": false,
    "mode": "direct"
  }
}
```

## Thực hành Tốt nhất

1. **Ngắn gọn**: Giữ comment tập trung và có thể hành động được
2. **Đưa context vào task**: Member thấy mô tả task khi bắt đầu, nên hãy ghi mọi thứ họ cần vào đó
3. **Chỉ dùng blocker khi bị kẹt**: Comment `blocker` kết thúc run của member và làm fail task
4. **Tham chiếu task**: Nhắc đến số task để tạo context ("Task #3 có danh sách nguồn")
5. **Đưa phản hồi vào task**: Để thay đổi một task `failed` hoặc `stale`, hãy `update` mô tả rồi `retry` nó. Với task đã hoàn thành, hãy tạo task tiếp theo

## Lưu trữ Tin nhắn

Comment được lưu vào database cùng với task:
- Mỗi comment ghi lại tác giả, loại (`note` hoặc `blocker`), và timestamp
- Các phê duyệt và từ chối thực hiện bằng `team_tasks` cũng được ghi lại dưới dạng comment
- Toàn bộ lịch sử comment có sẵn để kiểm tra/xem xét

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
