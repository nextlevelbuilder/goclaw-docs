> Bản dịch từ [English version](/teams-creating)

# Tạo & Quản lý Team

Tạo team qua Dashboard hoặc WebSocket API. Hệ thống ghi nhận lead và các member, đưa `TEAM.md` vào system prompt của lead, và kết nối quyền truy cập task board cho tất cả thành viên.

## Bắt đầu Nhanh

**Tạo một team** với lead agent và các member:

**Qua WebSocket RPC** (`teams.create`):

```json
{
  "name": "Research Team",
  "lead": "researcher_agent",
  "members": ["analyst_agent", "writer_agent"],
  "description": "Parallel research and writing"
}
```

**Dashboard**: Teams → Create Team → Chọn Lead → Thêm Member → Save

Trang danh sách Teams hỗ trợ **toggle card/list** để chuyển đổi giữa giao diện thẻ trực quan và dạng danh sách gọn.

## Điều gì Xảy ra khi Tạo Team

Khi bạn tạo một team, hệ thống sẽ:

1. **Xác thực** lead và member agent tồn tại
2. **Tạo bản ghi team** với `status=active`
3. **Thêm lead làm member** với `role=lead`
4. **Thêm từng member** với `role=member`
5. **Đưa TEAM.md vào** system prompt của lead với hướng dẫn điều phối đầy đủ
6. **Bật task board** cho tất cả thành viên team

Việc tạo team không tạo agent link. Lead giao việc bằng `team_tasks`, vốn không cần link. Nếu lead cũng cần gọi tool `delegate` tới một member, hãy tự thêm link bằng `agents.links.create`:

```json
{
  "sourceAgent": "researcher_agent",
  "targetAgent": "analyst_agent",
  "direction": "outbound"
}
```

## Vòng đời Team

```mermaid
flowchart TD
    CREATE["Admin tạo team<br/>(tên, lead, member)"] --> INJECT["TEAM.md tự động đưa vào<br/>system prompt của lead"]
    INJECT --> READY["Team sẵn sàng sử dụng"]

    READY --> MANAGE["Admin quản lý team"]
    MANAGE --> ADD["Thêm member<br/>→ TEAM.md được làm mới"]
    MANAGE --> REMOVE["Xóa member<br/>→ TEAM.md được làm mới"]
    MANAGE --> DELETE["Xóa team<br/>→ bản ghi bị xóa cứng khỏi DB"]
```

## Quản lý Thành viên Team

Quản lý member trên trang của team trong Dashboard, hoặc bằng các method WebSocket RPC sau.

**Thêm một member** (`teams.members.add`; `role` mặc định là `member`, hoặc `reviewer`):

```json
{
  "teamId": "550e8400-e29b-41d4-a716-446655440000",
  "agent": "analyst_agent",
  "role": "member"
}
```

**Xóa một member** (`teams.members.remove`; `agentId` nhận agent key hoặc UUID):

```json
{
  "teamId": "550e8400-e29b-41d4-a716-446655440000",
  "agentId": "analyst_agent"
}
```

Các agent link bạn tạo thủ công không thay đổi khi thêm hoặc xóa member.

**Liệt kê thành viên team** (`teams.get` trả về team và `members` của nó):

```json
{
  "teamId": "550e8400-e29b-41d4-a716-446655440000"
}
```

Thông tin member trả về từ API được làm giàu với đầy đủ **metadata agent** (display name, emoji, mô tả, model) để dashboard có thể hiển thị thẻ member phong phú.

## Vai trò Lead và Member

| Khả năng | Lead | Member |
|---------|------|--------|
| Nhận TEAM.md | Có (hướng dẫn điều phối đầy đủ) | Bản ngắn hơn, chỉ trong session của task được dispatch |
| Tạo task trên board | Có | Không |
| Delegate task cho member | Có | Không |
| Thực thi task được giao | Không | Có |
| Báo cáo tiến độ qua task board | Không | Có |
| Comment trên task | Có | Có |
| Quyền spawn / delegate | Có | Không |
| Tự gán task | Không | N/A |

> **Lưu ý**: Lead agent không thể tự gán task cho chính mình. Hành vi này bị chặn để tránh vòng lặp dual-session khi lead vừa là điều phối viên vừa là người thực thi.

Member làm việc trong cấu trúc team. Họ không có khả năng spawn hay delegate — vai trò của họ là thực thi task được giao và báo cáo kết quả.

## Cài đặt Team & Kiểm soát Truy cập

Team hỗ trợ kiểm soát truy cập và cấu hình hành vi chi tiết qua settings JSON:

```json
{
  "version": 2,
  "allow_user_ids": ["user_123", "user_456"],
  "deny_user_ids": [],
  "allow_channels": ["telegram", "slack"],
  "deny_channels": [],
  "followup_interval_minutes": 30,
  "followup_max_reminders": 3,
  "escalation_mode": "notify_lead",
  "escalation_actions": [],
  "workspace_scope": "isolated",
  "workspace_quota_mb": 500,
  "blocker_escalation": {
    "enabled": true
  }
}
```

**Các trường kiểm soát truy cập**:
- `allow_user_ids`: Chỉ những người dùng này có thể kích hoạt team (rỗng = mở)
- `deny_user_ids`: Chặn những người dùng này (deny được ưu tiên hơn allow)
- `allow_channels`: Chỉ các channel này kích hoạt team (rỗng = mở)
- `deny_channels`: Chặn các channel này

Các system channel (`teammate`, `system`) luôn vượt qua kiểm tra truy cập bất kể cài đặt.

**Phiên bản**:
- `version`: Đặt thành `2` để bật nhắc nhở follow-up và tự động khôi phục các task bị kẹt hoặc stale. Khi thiếu hoặc thấp hơn, các kiểm tra chạy nền này bỏ qua team

**Các trường follow-up & escalation**:
- `followup_interval_minutes`: Số phút giữa các lần nhắc nhở tự động cho task đang xử lý
- `followup_max_reminders`: Số lần nhắc nhở tối đa cho mỗi task
- `escalation_mode`: Cách xử lý task bị trì hoãn — `"notify_lead"` (gửi thông báo) hoặc `"fail_task"` (tự động fail task)
- `escalation_actions`: Các hành động bổ sung khi escalation

**Blocker escalation**:
- `blocker_escalation.enabled`: Lead có nhận thông báo escalation khi một blocker comment làm fail task hay không (mặc định: `true`)

Khi member đăng blocker comment trên task đang xử lý, task luôn tự động bị fail. Khi `blocker_escalation` được bật (mặc định), lead còn nhận thông báo escalation kèm lý do blocker và hướng dẫn retry. Đặt `enabled: false` chỉ tắt thông báo đó: task vẫn bị fail.

**Các trường workspace**:
- `workspace_scope`: `"isolated"` (mặc định, thư mục riêng theo cuộc hội thoại) hoặc `"shared"` (tất cả member dùng chung một thư mục)
- `workspace_quota_mb`: Hạn mức ổ đĩa cho workspace của team tính bằng megabyte

**Các trường khác**:
- `notifications`: Những event task nào được gửi đến channel chat, và gửi bằng cách nào. Xem [Cấu hình Thông báo Team](./team-messaging.md#cấu-hình-thông-báo-team)

**Cập nhật cài đặt team** (`teams.update`; object `settings` bạn gửi sẽ thay thế object đang lưu, nên hãy gồm mọi trường bạn muốn giữ, kể cả `version`):

```json
{
  "teamId": "550e8400-e29b-41d4-a716-446655440000",
  "settings": {
    "version": 2,
    "allow_user_ids": ["user_123"],
    "allow_channels": ["telegram"],
    "blocker_escalation": {"enabled": true}
  }
}
```

## Trạng thái Team

Team có trường `status`. Team mới được tạo với trạng thái `active`, và không có thao tác nào thay đổi trạng thái, nên không thể lưu trữ hay tắt một team.

Để xóa một team, dùng thao tác delete — bản ghi sẽ bị xóa cứng khỏi database. Không có trạng thái `deleted`.

**Xóa team** (`teams.delete`):

```json
{
  "teamId": "550e8400-e29b-41d4-a716-446655440000"
}
```

## Thành viên Team trong System Prompt

Khi team đang hoạt động, GoClaw tự động inject phần `## Team Members` vào system prompt của lead agent, liệt kê tất cả mọi người trong team. Mỗi mục hiển thị agent key, display name, vai trò, và tóm tắt chuyên môn (cắt còn 80 ký tự):

```
## Team Members

Your team (use agent_key as assignee in team_tasks):
- researcher_agent (Research Expert) [lead] — Research planning and synthesis
- analyst_agent (Data Analyst) [member] — Data analysis and visualization
- writer_agent (Content Writer) [member] — Technical writing
```

Điều này giúp lead giao task cho đúng agent theo key mà không cần đoán. Phần này tự động cập nhật khi thành viên được thêm hoặc xóa.

## Giải quyết Workspace của Lead

Khi một team task được dispatch, lead agent giải quyết thư mục workspace theo từng team cho cả lead lẫn member. Việc giải quyết này hoàn toàn trong suốt — agent dùng đường dẫn file thông thường và **WorkspaceInterceptor** tự động chuyển hướng yêu cầu đến đúng context workspace team.

Với scope isolated (`workspace_scope: "isolated"`), mỗi cuộc hội thoại có thư mục riêng. Với scope shared, tất cả member đọc và ghi vào cùng thư mục team.

## Sao chép Media Tự động

Khi task được tạo từ cuộc hội thoại có đính kèm file media (hình ảnh, tài liệu), GoClaw tự động sao chép các file đó vào workspace của team tại `{team_workspace}/attachments/`. Hard link được dùng khi có thể để tiết kiệm tài nguyên, với fallback là copy thông thường. File được xác thực và lưu với quyền hạn chế (0640).

## Đưa TEAM.md vào System Prompt

`TEAM.md` là file ảo được tạo động tại thời điểm agent resolution — không lưu trên ổ đĩa. Nó được inject vào system prompt được bọc trong tag `<system_context>`.

**TEAM.md của Lead** bao gồm:
- Tên và mô tả team
- Danh sách teammate với vai trò và chuyên môn
- **Quy trình**: kiểm tra board trước, sau đó tạo task với `assignee` — hệ thống sẽ dispatch chúng
- **Lập kế hoạch task**: tạo toàn bộ đồ thị task trong một lượt, dùng `blocked_by` cho các phụ thuộc
- Hướng dẫn nhắc nhở follow-up

**TEAM.md của Member** (chỉ trong các session được khởi tạo bởi task đã dispatch) bao gồm:
- Tên team và danh sách teammate
- Hướng dẫn tập trung vào công việc được giao
- Cách báo cáo tiến độ qua `team_tasks(action="progress", percent=50, text="...")`
- Cách comment trên task và báo cáo blocker (hoặc yêu cầu teammate giúp đỡ, nếu member request được bật)

Context tự động làm mới khi cấu hình team thay đổi (thêm/xóa member, cập nhật settings).

## Tiếp theo

- [Task Board](./task-board.md) — Tạo và quản lý task
- [Team Messaging](./team-messaging.md) — Giao tiếp giữa các member
- [Delegation & Handoff](./delegation-and-handoff.md) — Điều phối công việc

<!-- goclaw-source: 050aafc9 | updated: 2026-04-09 -->
