# Tài liệu Agent Teams

Agent teams cho phép nhiều agent cộng tác với bảng công việc chung, comment trên task, và ủy quyền phối hợp.

## Điều hướng nhanh

1. **[Agent Teams là gì?](/teams-what-are-teams)** — Tổng quan mô hình team, nguyên tắc thiết kế, ví dụ thực tế
2. **[Tạo & Quản lý Teams](/teams-creating)** — Tạo team qua dashboard hoặc WebSocket API, agent link tùy chọn cho `delegate`, quản lý thành viên, cài đặt
3. **[Bảng công việc](/teams-task-board)** — Vòng đời task, trạng thái, các hành động core
4. **[Nhắn tin Team](/teams-messaging)** — Comment trên task và blocker escalation, yêu cầu từ member, domain event và WebSocket event, cài đặt thông báo
5. **[Ủy quyền & Chuyển giao](/teams-delegation)** — Ủy quyền dựa trên task, tool `delegate` (sync và async), target ủy quyền trong system prompt, định tuyến chat sang agent khác

## Khái niệm chính

**Lead Agent**: Điều phối công việc, tạo task, ủy quyền cho thành viên, tổng hợp kết quả. Nhận `TEAM.md` với hướng dẫn đầy đủ.

**Member Agent**: Thực thi task được dispatch, báo cáo tiến độ và kết quả. Truy cập ngữ cảnh qua tools.

**Bảng công việc**: Theo dõi công việc chung với độ ưu tiên, phụ thuộc, và vòng đời.

**Comment trên task**: Ghi chú và báo cáo blocker mà member và lead để lại trên task.

**Ủy quyền**: Lead giao task cho member bằng `team_tasks`; các agent được nối bằng agent link cũng có thể dùng `delegate`.

## Tham khảo Tool

| Tool | Hành động | Người dùng |
|------|---------|-------|
| `team_tasks` | list, get, create, claim, complete, cancel, search, comment, progress, và các hành động khác | Tất cả thành viên |
| `spawn` | (hành động ngầm) | Chỉ Lead |
| `delegate` | (hành động ngầm) | Agent có agent link tới target |

## Bắt đầu

1. Bắt đầu với [Agent Teams là gì?](/teams-what-are-teams) để hiểu tổng quan
2. Đọc [Tạo & Quản lý Teams](/teams-creating) để thiết lập team đầu tiên
3. Tìm hiểu [Bảng công việc](/teams-task-board) để tạo và quản lý công việc
4. Đọc [Nhắn tin Team](/teams-messaging) cho các mẫu giao tiếp
5. Nắm vững [Ủy quyền & Chuyển giao](/teams-delegation) cho phân phối công việc

## Quy trình phổ biến

### Nghiên cứu song song (3 agent)
1. Lead tạo 3 task
2. Ủy quyền cho analyst, researcher, writer song song
3. Kết quả tự động thông báo cùng nhau
4. Lead tổng hợp và phản hồi

### Review lặp (2 agent)
1. Lead tạo task cho generator
2. Chờ kết quả
3. Tạo task thứ hai cho reviewer với đầu ra của generator
4. Review phản hồi
5. Lặp lại nếu cần

### Hỏi chuyên gia (agent có link)
1. Người dùng hỏi câu chuyên gia
2. Agent hiện tại nhận ra thiếu chuyên môn
3. Dùng `delegate` để gửi câu hỏi tới chuyên gia đã được link
4. Câu trả lời của chuyên gia trở về agent hiện tại
5. Agent hiện tại trả lời người dùng

## Triết lý thiết kế

- **Tập trung Lead**: Lead nhận TEAM.md đầy đủ; member nhận bản ngắn hơn trong các session thực thi task
- **Theo dõi task**: Công việc giao qua `team_tasks` được theo dõi trên bảng
- **Tự động hoàn thành**: Không cần quản lý state thủ công
- **Batch song song**: Tổng hợp kết quả hiệu quả
- **Fail-open**: Kiểm soát truy cập mặc định mở nếu cấu hình sai
