> Bản dịch từ [English version](/teams-task-board)

# Task Board

Task board là công cụ theo dõi công việc chung mà tất cả thành viên team đều có thể truy cập. Task có thể được tạo với mức độ ưu tiên, phụ thuộc, và ràng buộc blocking. Lead tạo task kèm assignee, hệ thống tự động dispatch chúng sau turn của lead, còn member làm việc độc lập và đánh dấu hoàn thành kèm kết quả.

Dashboard hiển thị board theo **bố cục Kanban** với cột riêng cho từng trạng thái. Thanh công cụ board có nút workspace và hiển thị emoji agent để nhận biết nhanh ai đang sở hữu mỗi task.

## Vòng đời Task

```mermaid
flowchart TD
    PENDING["Pending<br/>(vừa tạo)"] -->|dispatch hoặc claim| IN_PROGRESS["In Progress<br/>(agent đang làm)"]
    PENDING -->|blocked_by được đặt| BLOCKED["Blocked<br/>(chờ phụ thuộc)"]
    BLOCKED -->|tất cả blocker đã kết thúc| PENDING
    IN_PROGRESS -->|complete| COMPLETED["Completed<br/>(kèm kết quả)"]
    IN_PROGRESS -->|review| IN_REVIEW["In Review<br/>(chờ phê duyệt)"]
    IN_REVIEW -->|approve| COMPLETED
    IN_REVIEW -->|lead reject| IN_PROGRESS
    IN_REVIEW -->|reject trên dashboard| CANCELLED["Cancelled"]
    PENDING -->|cancel| CANCELLED
    IN_PROGRESS -->|cancel| CANCELLED
    IN_PROGRESS -->|lỗi agent| FAILED["Failed<br/>(lỗi)"]
    IN_PROGRESS -->|lock hết hạn| PENDING
    PENDING -->|quá 2 giờ| STALE["Stale<br/>(hết thời gian)"]
    IN_REVIEW -->|quá 4 giờ| STALE
    FAILED -->|retry| IN_PROGRESS
    STALE -->|retry| IN_PROGRESS
```

Các chuyển trạng thái do lock hết hạn và stale, cũng như nhắc nhở follow-up, chỉ chạy với những team có `"version": 2` trong settings (xem [Cài đặt Team](./creating-managing-teams.md#cài-đặt-team--kiểm-soát-truy-cập)).

## Tool Cốt lõi: `team_tasks`

Tất cả thành viên team truy cập task board qua tool `team_tasks`. Các hành động có sẵn:

| Hành động | Tham số bắt buộc | Mô tả |
|--------|-----------------|-------------|
| `list` | `action` | Hiển thị task (mặc định: tất cả trạng thái; 30 task mỗi trang) |
| `get` | `action`, `task_id` | Lấy chi tiết đầy đủ của task kèm comment, sự kiện, tệp đính kèm (giới hạn 8.000 ký tự) |
| `create` | `action`, `subject`, `assignee` | Tạo task mới (chỉ lead); `assignee` là **bắt buộc**; tùy chọn: `description`, `priority`, `blocked_by`, `require_approval` |
| `claim` | `action`, `task_id` | Nhận theo kiểu atomic một task đang chờ chưa có owner (task tạo qua tool này luôn có owner) |
| `complete` | `action`, `task_id`, `result` | Đánh dấu task hoàn thành kèm tóm tắt kết quả |
| `cancel` | `action`, `task_id` | Hủy task (chỉ lead); tùy chọn: `text` (lý do) |
| `search` | `action`, `query` | Tìm kiếm kết hợp (full-text, cộng thêm embedding khi có cấu hình embedding provider); trả về tối đa 5 task (kiểm tra trước khi tạo để tránh trùng lặp) |
| `review` | `action`, `task_id` | Gửi task đang xử lý để review; chuyển sang `in_review` (chỉ owner) |
| `approve` | `action`, `task_id` | Phê duyệt task đang review → `completed` (chỉ lead/admin) |
| `reject` | `action`, `task_id` | Từ chối task đang review (chỉ lead): task được dispatch lại cho assignee, và chỉ chuyển sang `cancelled` nếu không có assignee hoặc không thể reset; tùy chọn: `text` (lý do, lưu thành comment) |
| `comment` | `action`, `task_id`, `text` | Thêm bình luận; dùng `type="blocker"` để báo blocker (tự động fail task + escalation cho lead) |
| `progress` | `action`, `task_id`, `percent` | Cập nhật tiến độ 0-100 (chỉ owner); tùy chọn: `text` (mô tả bước) |
| `update` | `action`, `task_id` | Cập nhật subject hoặc description của task (chỉ lead) |
| `attach` | `action`, `task_id`, `path` | Đính kèm file workspace vào task; `path` là đường dẫn tương đối so với workspace của team |
| `ask_user` | `action`, `task_id`, `text` | Đặt nhắc nhở follow-up định kỳ gửi cho user (chỉ owner) |
| `clear_ask_user` | `action`, `task_id` | Xóa nhắc nhở ask_user (owner hoặc lead) |
| `retry` | `action`, `task_id` | Dispatch lại ngay task `stale` hoặc `failed` cho assignee; trạng thái chuyển thành `in_progress` (chỉ lead) |

Gán và xóa task không phải là hành động của `team_tasks`. Hãy thực hiện trong dashboard, hoặc bằng các method WebSocket `teams.tasks.assign` và `teams.tasks.delete`.

## Tạo Task

**Lead tạo task** cho member thực hiện:

> **Lưu ý**: Trường `assignee` là **bắt buộc** khi tạo task. Bỏ qua sẽ trả lỗi: `"assignee is required — specify which team member should handle this task"`.

> **Lưu ý**: Agent phải gọi `search` hoặc `list` trước `create` để tránh tạo task trùng lặp. Tạo mà không kiểm tra trước sẽ trả lỗi yêu cầu tìm kiếm trước.

```json
{
  "action": "create",
  "subject": "Trích xuất điểm chính từ bài nghiên cứu",
  "description": "Đọc PDF và tóm tắt các phát hiện chính dưới dạng bullet point",
  "priority": 10,
  "assignee": "researcher",
  "blocked_by": []
}
```

**Phản hồi**:
```
Task created: Trích xuất điểm chính từ bài nghiên cứu (id=<uuid>, task_number=1, status=pending, assignee=Researcher)
```

Mỗi task còn có một `identifier` (ví dụ: `T-001-ab12`), tham chiếu ngắn dễ đọc được tạo từ số thứ tự task và 4 ký tự cuối của task ID. Nó xuất hiện trong kết quả của `list`, `search` và `get`.

**Với phụ thuộc** (blocked_by):

```json
{
  "action": "create",
  "subject": "Viết tóm tắt",
  "priority": 5,
  "assignee": "writer_agent",
  "blocked_by": ["<first-task-uuid>"]
}
```

Task này giữ trạng thái `blocked` cho đến khi task đầu tiên kết thúc. Khi blocker hoàn thành, thất bại hoặc bị hủy, task này tự động chuyển sang `pending` và được dispatch cho assignee.

**Với yêu cầu phê duyệt** (require_approval):

```json
{
  "action": "create",
  "subject": "Deploy lên production",
  "assignee": "devops_agent",
  "require_approval": true
}
```

Task được tạo thẳng ở trạng thái `in_review` và không được dispatch cho assignee. Phê duyệt sẽ chuyển thẳng task sang `completed`, nên member không thực hiện công việc nào trên đó. Để member làm việc rồi chờ phê duyệt, hãy bỏ `require_approval` và yêu cầu member gọi `review` — xem [Review Workflow](#review-workflow).

## Nhận & Hoàn thành Task

**Task được dispatch không cần claim**: chúng đã ở trạng thái `in_progress` và thuộc về member nhận chúng. Claim chỉ áp dụng cho task đang chờ chưa có owner, chẳng hạn các task chưa gán được tạo trong dashboard.

**Member nhận task đang chờ chưa được gán**:

```json
{
  "action": "claim",
  "task_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Nhận theo kiểu atomic**: Database đảm bảo chỉ một agent thành công. Nếu hai agent cùng nhận một task, một nhận được `claimed successfully`; agent kia nhận `failed to claim task` (người khác đã nhanh hơn).

**Member hoàn thành task**:

```json
{
  "action": "complete",
  "task_id": "550e8400-e29b-41d4-a716-446655440000",
  "result": "Đã trích xuất 12 phát hiện chính:\n1. Giả thuyết chính được xác nhận\n2. Dữ liệu cho thấy..."
}
```

**Tự động nhận**: Bạn có thể bỏ qua bước claim. Gọi `complete` trên task đang chờ chưa được gán sẽ tự động nhận nó (một API call thay vì hai).

> **Lưu ý**: Member được hướng dẫn gọi `complete` khi làm xong task được dispatch. Nếu run của member kết thúc bình thường mà không gọi `complete` hay `review`, hệ thống sẽ hoàn thành task với phản hồi cuối cùng của member. Nếu run kết thúc với lỗi, task chuyển sang `failed`.

## Xóa Task

Task ở trạng thái terminal (completed, cancelled, failed) có thể bị xóa cứng khỏi board. Dùng nút xóa trong trang chi tiết task của dashboard, hoặc method WebSocket `teams.tasks.delete`:

```json
{
  "teamId": "123e4567-e89b-12d3-a456-426614174000",
  "taskId": "550e8400-e29b-41d4-a716-446655440000"
}
```

Agent không thể xóa task: `team_tasks` không có hành động `delete`. Xóa chỉ được phép khi task ở trạng thái terminal. Cố xóa task đang hoạt động sẽ trả lỗi. Sự kiện WebSocket `team.task.deleted` được phát khi thành công.

## Phụ thuộc Task & Tự động Mở khóa

Khi bạn tạo task với `blocked_by: [task_A, task_B]`:
- Trạng thái task được đặt là `blocked`
- Task không thể nhận được
- Khi **tất cả** blocker đã kết thúc, task tự động chuyển sang `pending` và được dispatch cho assignee
- Blocker `failed` và `cancelled` cũng được tính là đã kết thúc, nên một task phụ thuộc có thể chạy mà không có kết quả của task tiên quyết

```mermaid
flowchart LR
    A["Task A<br/>Nghiên cứu"] -->|complete, fail hoặc cancel| A_DONE["Task A: đã kết thúc"]
    B["Task B<br/>Phân tích"] -->|complete, fail hoặc cancel| B_DONE["Task B: đã kết thúc"]

    C["Task C: blocked<br/>blockers=[A,B]"]

    A_DONE --> UNBLOCK["Kiểm tra blocker"]
    B_DONE --> UNBLOCK
    UNBLOCK -->|tất cả xong| C_READY["Task C: pending<br/>(sau đó được dispatch)"]
```

**Kiểm tra blocked_by**: Hệ thống kiểm tra rằng các tham chiếu `blocked_by` không tạo vòng phụ thuộc hoặc tham chiếu đến task ở trạng thái terminal khiến việc unblock không thể xảy ra.

## Blocker Escalation

Khi member bị chặn, họ đăng comment blocker:

```json
{
  "action": "comment",
  "task_id": "550e8400-...",
  "text": "Không tìm thấy tài liệu API",
  "type": "blocker"
}
```

Những gì xảy ra tự động:
1. Comment được lưu với `comment_type='blocker'`
2. Task **tự động thất bại** (`in_progress` → `failed`)
3. Session của member bị hủy; UI dashboard cập nhật real-time
4. **Lead nhận tin nhắn escalation** từ `system:escalation` kèm tên member bị chặn, số task, lý do blocker, và hướng dẫn `retry`

Lead có thể xử lý vấn đề rồi tái phân công:

```json
{
  "action": "retry",
  "task_id": "550e8400-..."
}
```

Tin nhắn escalation được bật theo mặc định. Tắt theo từng team qua settings: `{"blocker_escalation": {"enabled": false}}`. Cài đặt này chỉ tắt bước 4: task vẫn tự động thất bại.

## Review Workflow

Khi công việc của member cần phê duyệt, hãy yêu cầu điều đó trong mô tả task để member gọi `review` thay vì `complete`:

1. **Member gửi review**: `action="review"` → task chuyển sang `in_review`
2. **Lead hoặc người dùng phê duyệt** (`action="approve"`, hoặc dashboard) → task chuyển sang `completed`
3. **Từ chối** tùy thuộc vào ai từ chối:
   - **Lead** (`action="reject"`) → lý do được lưu thành comment và task được dispatch lại cho assignee
   - **Người dùng** (dashboard) → task chuyển sang `cancelled` kèm lý do; không được dispatch lại

Nếu member gọi `complete` thay vào đó, task chuyển thẳng sang `completed` (không qua giai đoạn in_review).

**Lọc**: Dashboard hỗ trợ lọc theo tất cả trạng thái task bao gồm `in_review`, `cancelled`, và `failed`. Bộ lọc trạng thái mặc định hiển thị **tất cả** task (30 task mỗi trang).

## Liệt kê & Tìm kiếm

**Liệt kê task** (mặc định hiển thị tất cả trạng thái, 30 task mỗi trang):

```json
{
  "action": "list"
}
```

**Lọc theo trạng thái**:

```json
{
  "action": "list",
  "status": "in_review"
}
```

Các giá trị `status` hợp lệ:

| Giá trị | Trả về |
|---------|--------|
| `""` hoặc `"all"` (mặc định) | Tất cả task bất kể trạng thái |
| `"active"` | Mọi task trừ completed và cancelled: pending, in_progress, blocked, in_review, failed, stale |
| `"completed"` | Task đã hoàn thành và đã hủy |
| `"in_review"` | Task đang chờ phê duyệt |

**Tìm kiếm** task cụ thể:

```json
{
  "action": "search",
  "query": "bài nghiên cứu"
}
```

Trả về tối đa 5 task khớp, không kèm nội dung kết quả. Dùng `action=get` để xem kết quả.

## Ưu tiên & Sắp xếp

Task được sắp xếp theo priority (cao nhất trước), sau đó theo thời gian tạo. Priority cao hơn = được đẩy lên đầu danh sách:

```json
{
  "action": "create",
  "subject": "Cần sửa gấp",
  "assignee": "fixer_agent",
  "priority": 100
}
```

## Phạm vi Người dùng

Quyền truy cập khác nhau theo channel:

- **Delegate/system channel**: Xem tất cả task của team
- **End user**: Chỉ xem task mà họ kích hoạt (lọc theo user ID)

Kết quả bị cắt ngắn:
- `action=list`: Kết quả không hiển thị (dùng `get` để xem đầy đủ)
- `action=get`: Tối đa 8.000 ký tự
- `action=search`: Tối đa 5 task, kết quả không hiển thị (dùng `get` để xem đầy đủ)

## Xem Chi tiết Đầy đủ của Task

```json
{
  "action": "get",
  "task_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Phản hồi** bao gồm:
- Toàn bộ metadata của task (bao gồm `identifier`, `status`, `priority`, `progress_percent`)
- Văn bản kết quả đầy đủ (cắt ngắn ở 8.000 ký tự nếu cần)
- Key và display name kèm emoji của agent sở hữu
- Timestamps
- Comment, sự kiện kiểm toán và tệp đính kèm (nếu có)

## Hủy Task

**Lead hủy task**:

```json
{
  "action": "cancel",
  "task_id": "550e8400-e29b-41d4-a716-446655440000",
  "text": "Yêu cầu người dùng đã thay đổi, không còn cần thiết"
}
```

Lưu ý: lý do hủy được truyền qua tham số `text` (không phải `reason`).

**Điều gì xảy ra**:
- Trạng thái task → `cancelled`
- Nếu có delegation đang chạy cho task này, nó bị dừng ngay lập tức
- Các task phụ thuộc (có `blocked_by` trỏ đến đây) được mở khóa

## Cải tiến Đồng thời Dispatch Task

Dispatch task dùng hàng đợi post-turn để tránh race condition: task được lead tạo trong một turn được đưa vào hàng đợi và dispatch cùng nhau sau khi turn kết thúc. Điều này có nghĩa là:

- Phụ thuộc đặt qua `blocked_by` được giải quyết hoàn toàn trước khi bất kỳ dispatch nào kích hoạt
- Chỉ một task mỗi assignee được dispatch mỗi vòng (theo thứ tự priority) để tránh xung đột hủy
- Kết quả của các blocker đã kết thúc được tự động thêm vào nội dung dispatch cho task được unblock

## Thực hành Tốt nhất

1. **Tạo các task cùng nhau**: Tạo tất cả task liên quan trong một turn (chỉ lead)
2. **Luôn đặt assignee**: Trường `assignee` là bắt buộc — chỉ định thành viên khi tạo task
3. **Tìm kiếm trước khi tạo**: Dùng `action=search` để kiểm tra task tương tự trước khi tạo, tránh trùng lặp
4. **Dùng priority**: Đặt priority theo mức độ khẩn cấp (100 = khẩn cấp, 10 = cao, 0 = bình thường)
5. **Thêm phụ thuộc**: Liên kết các task liên quan với `blocked_by` để đảm bảo thứ tự
6. **Thêm context**: Viết mô tả rõ ràng để member biết cần làm gì
7. **Dùng blocker comment**: Nếu bị chặn, đăng comment `type="blocker"` — lead sẽ được thông báo tự động
8. **Xóa task đã xong**: Xóa các task terminal trong dashboard để giữ board gọn gàng

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
