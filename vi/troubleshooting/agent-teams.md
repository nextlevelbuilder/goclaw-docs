# Sự Cố Agent Team

> Khắc phục sự cố tạo team, delegation, định tuyến task, và giao tiếp giữa các agent.

## Tổng quan

Agent team cho phép một lead agent điều phối công việc qua nhiều member agent bằng task board chung, comment trên task, và thư mục workspace chung. Hầu hết sự cố rơi vào bốn nhóm: thiết lập team, vòng đời task, lỗi dispatch, và lỗi comment.

## Tạo Team

| Vấn đề | Nguyên nhân | Giải pháp |
|--------|-------------|-----------|
| Member agent không được thêm vào team | Agent key không tìm thấy khi tạo team | Xác minh agent key tồn tại trong dashboard trước khi tạo team |
| `failed to add member` (trong log) | Lỗi DB khi thêm member trong `teams.create` | Kiểm tra kết nối PostgreSQL; thử tạo lại team |
| Agent hiển thị sai role | Role gán không đúng lúc tạo | Xóa rồi thêm lại member qua dashboard với role đúng |

## Delegation & Subagent

| Vấn đề | Nguyên nhân | Giải pháp |
|--------|-------------|-----------|
| Task tự thất bại với "auto-failed after N dispatch attempts" | Agent không hoàn thành task 3 lần liên tiếp (circuit breaker kích hoạt) | Kiểm tra log của member agent để tìm lỗi lặp lại; sửa vấn đề gốc rồi tạo lại task |
| `team_tasks.dispatch: cannot resolve agent` (log) | Agent ID được gán không tìm thấy trong DB lúc dispatch | Xác nhận member agent chưa bị xóa; gán lại task cho member đang hoạt động |
| `team_tasks.dispatch: inbound buffer full` (log) | Hàng đợi inbound của message bus bị đầy | Tạm thời — dispatcher thử lại ở ticker tiếp theo (tối đa 5 phút); giảm volume task đồng thời nếu lỗi kéo dài |
| Dùng `spawn` thay vì delegation | Agent tự nhân bản thay vì delegate cho member | Hướng dẫn lead agent: "Không dùng `spawn` để delegation trong team — dùng `team_tasks` thay thế" |
| Workspace của subagent không được tạo | Tạo thư mục workspace thất bại khi chạy | Kiểm tra quyền `data_dir`; đảm bảo thư mục data đã cấu hình có thể ghi |

## Định Tuyến Task

| Vấn đề | Nguyên nhân | Giải pháp |
|--------|-------------|-----------|
| Task bị kẹt ở trạng thái `pending` hoặc `blocked` | Chưa gán owner (`pending`), hoặc các blocker task chưa kết thúc (`blocked`) | Gán owner qua dashboard, hoặc đợi blocker task xong — task được bỏ chặn sẽ được dispatch khi run của member trên blocker kết thúc |
| `only the team lead can perform this action` | Member agent thực hiện thao tác chỉ dành cho lead (cancel, update, approve, reject, hoặc retry) | Chỉ session của lead agent mới có thể làm điều này; kiểm tra agent nào đang gọi `team_tasks` |
| `only the assigned task owner can update progress` | Lead thử cập nhật tiến độ task của member | Cập nhật tiến độ phải từ member agent được gán; lead nhận kết quả tự động khi hoàn thành |
| `blocked_by contains invalid task ID` | Danh sách `blocked_by` chứa UUID task không tồn tại hoặc thuộc team khác | Tạo các task dependency trước; dùng UUID trả về của chúng trong `blocked_by` |
| `assignee not found` hoặc `agent is not a member of this team` | Sai agent key hoặc agent đã bị xóa khỏi team | Xác minh agent key trong danh sách member trên trang dashboard của team (agent cũng nhận danh sách này trong trường `hint` của `team_tasks(action="list")`); thêm lại agent nếu cần |
| `You must check existing tasks first` | Agent gọi `create` mà không tìm kiếm task trùng trước | Gọi `team_tasks(action="search", query="<keywords>")` trước khi tạo task mới |
| `task is not in a deletable state` | Thử xóa một task vẫn đang hoạt động, trong dashboard hoặc bằng `teams.tasks.delete` | Chỉ các task `completed`, `failed`, hoặc `cancelled` mới có thể xóa; hủy task trước |

## Messaging Trong Team

| Vấn đề | Nguyên nhân | Giải pháp |
|--------|-------------|-----------|
| `task does not belong to your team` | Comment trên task của team khác | Dùng task ID lấy từ `team_tasks(action="list")` |
| `text is required for comment action` | Thiếu nội dung comment | Thêm `text` vào tham số công cụ |
| `comment text too long (max 10000 chars)` | Comment vượt quá giới hạn | Rút ngắn comment, hoặc đính kèm file workspace bằng `team_tasks(action="attach")` |
| `failed to add comment` | Lỗi DB khi lưu comment | Kiểm tra log PostgreSQL; thường là tạm thời |
| Agent tìm tool để nhắn tin cho teammate | Agent không có tool nhắn tin trực tiếp | Dùng `team_tasks(action="comment")` — xem [Team Messaging](/teams-messaging) |

## Điều Phối Subagent (v3)

GoClaw v3 bổ sung quản lý subagent có cấu trúc. Các lỗi sau xuất hiện khi dùng `spawn` với `action=wait` hoặc hệ thống retry/concurrency tự động.

| Vấn đề | Nguyên nhân | Giải pháp |
|--------|-------------|-----------|
| `spawn` với `action=wait` không bao giờ trả về | Tất cả subagent con thất bại hoặc timeout | Kiểm tra log subagent; parent unblock khi tất cả con hoàn thành hoặc khi `timeout` hết |
| Kết quả subagent mất sau context compaction | Task đang chạy không có trong compaction prompt | Task được lưu vào bảng `subagent_tasks` DB (migration 000034) — kết quả tồn tại qua summarization |
| `max concurrent subagents reached` | Tenant đạt giới hạn edition `MaxSubagentConcurrent` | Giảm số spawn song song hoặc nâng cấp edition; giới hạn scoped per-tenant |
| `spawn depth limit reached (x/y)` | Spawn lồng nhau vượt `maxSpawnDepth` (mặc định 1) hoặc `MaxSubagentDepth` của edition | Làm phẳng chuỗi delegation; subagent không thể spawn sâu hơn độ sâu đã cấu hình |
| Subagent auto-retry nhưng output sai | Mặc định `MaxRetries=2` chạy khi LLM thất bại | Bình thường — retry cải thiện độ tin cậy; nếu output sai, kiểm tra instructions của agent |
| Lệnh Telegram `/subagents` hiển thị trống | Bảng `subagent_tasks` chưa migrate | Chạy các DB migration còn tồn đọng; migration 000034 tạo bảng này |
| Kết quả `BatchQueue` không theo thứ tự | BatchQueue xử lý theo batch tenant:agent, không theo thứ tự chèn | Bình thường — dùng `blocked_by` task dependency nếu cần thứ tự |

**Kiểm tra trạng thái subagent:**
- Telegram: `/subagents` liệt kê tất cả task đang hoạt động; `/subagent <id>` hiển thị chi tiết từ DB
- Dashboard: Teams → task board hiển thị trạng thái task subagent theo thời gian thực

## Chẩn Đoán

Dùng tab **Teams** trong Dashboard để xem trạng thái task, event, và trạng thái member theo thời gian thực — lọc theo `team_id` để thu hẹp phạm vi.

Để debug ở tầng thấp hơn, truy vấn chính task đó:

```
team_tasks(action="get", task_id="<uuid>")
```

Trường `events` trong phản hồi chứa lịch sử thay đổi trạng thái của task. Bạn cũng có thể đọc event log của team bằng `GET /v1/teams/{id}/events`.

## Tiếp Theo

- [Hướng dẫn Agent Teams](/teams-what-are-teams) — thiết lập team, role, và task board
- [Sự Cố Thường Gặp](/troubleshoot-common) — khắc phục sự cố gateway và agent chung

<!-- goclaw-source: 050aafc9 | cập nhật: 2026-04-09 -->
