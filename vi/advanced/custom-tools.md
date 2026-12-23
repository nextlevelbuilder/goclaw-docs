> Bản dịch từ [English version](/custom-tools)

# Custom Tools

> Thêm khả năng mới cho agent bằng MCP server, skill và công cụ dòng lệnh — không cần biên dịch lại.

## Tổng quan

GoClaw không có registry hay API riêng cho shell tool do người dùng định nghĩa. Bạn mở rộng khả năng của agent theo một trong ba cách:

| Bạn muốn | Dùng | Cách agent gọi |
|---|---|---|
| Cung cấp tool có kiểu tham số của riêng bạn hoặc một dịch vụ bên ngoài | Một [MCP server](/mcp-integration) | Dưới dạng tool native có tên `mcp_<prefix>__<tool>` |
| Đóng gói một quy trình kèm script tùy chọn | Một [skill](/skills) | Đọc `SKILL.md`, rồi chạy script bằng `exec` |
| Chạy một CLI cần credential (`gh`, `aws`, `kubectl`, …) | [CLI credentials](/cli-credentials) | Chạy lệnh bằng `exec`; GoClaw inject credential |

Với lệnh dùng một lần không cần secret, tool built-in `exec` là đủ.

## Tạo Tool

### Bằng MCP server

Chọn cách này khi agent cần thấy một tool có tên, mô tả và schema tham số riêng. Mọi MCP server đều dùng được, kể cả một script nhỏ của riêng bạn. Thêm vào `config.json`:

```json
{
  "tools": {
    "mcp_servers": {
      "ops": {
        "transport": "stdio",
        "command": "python3",
        "args": ["/opt/mcp/ops_server.py"],
        "env": { "KUBECONFIG": "/opt/mcp/kubeconfig" },
        "tool_prefix": "ops",
        "timeout_sec": 120
      }
    }
  }
}
```

Nếu server cung cấp tool tên `deploy`, agent sẽ thấy nó là `mcp_ops__deploy`. Xem [MCP Integration](/mcp-integration) để biết về server từ xa, cấp quyền theo agent, và đăng ký từ Dashboard hoặc API.

### Bằng skill

Chọn cách này khi agent cần cả hướng dẫn lẫn lệnh. Skill là một thư mục có file `SKILL.md` và script tùy chọn:

```
check-disk/
├── SKILL.md
└── scripts/
    └── check_disk.py
```

```markdown
---
name: Check Disk
description: Report disk usage for a directory on the server. Use when the user asks about free space.
---

Run `scripts/check_disk.py` from this skill's directory with `python3`.
Pass the directory the user asked about as the only argument.
```

Nén thư mục thành ZIP, tải lên tại **Skills → Upload**, rồi cấp quyền cho agent. Xem [Skills](/skills).

## Bảo mật

Các lệnh agent chạy bằng `exec`, bao gồm cả script của skill, đều đi qua các shell deny group (thao tác phá hủy, đánh cắp dữ liệu, reverse shell, và nhiều loại khác). Xem [Tools Overview](/tools-overview) để có danh sách đầy đủ, [Exec Approval](/exec-approval) để yêu cầu con người phê duyệt, và [Sandbox](/sandbox) để chạy lệnh bên trong Docker.

MCP server chạy dưới dạng tiến trình riêng, nên shell deny group không áp dụng cho những gì tool của chúng thực hiện. Chỉ kết nối các server bạn tin tưởng. Với server thêm qua Dashboard hoặc API, dùng `tool_allow` và `tool_deny` để giới hạn những gì mỗi agent được gọi.

## Các vấn đề thường gặp

| Vấn đề | Nguyên nhân | Giải pháp |
|---|---|---|
| Agent không thấy tool `mcp_…` | Server chưa kết nối, hoặc agent chưa được cấp quyền dùng nó | Xem [MCP Integration](/mcp-integration) |
| Agent không dùng skill | Mô tả không khớp với yêu cầu, hoặc skill chưa được cấp quyền | Cải thiện `description` trong `SKILL.md`; cấp quyền skill cho agent |
| Script của skill bị chặn | Lệnh khớp với một deny pattern | Điều chỉnh script, hoặc thay đổi `shell_deny_groups` của agent |
| Lệnh bị timeout | `exec` mặc định dừng lệnh sau 60 giây | Tăng `timeout_seconds` của tool `exec` (tối đa 3600) |

## Built-in Tool: send_file

Tool `send_file` gửi file đã có sẵn trong workspace dưới dạng attachment — **không tạo hay sửa file**, chỉ deliver.

| Tham số | Bắt buộc | Mô tả |
|---------|---------|-------|
| `path` | Có | Đường dẫn file (relative to workspace hoặc absolute) |
| `caption` | Không | Tin nhắn kèm theo file |

**Ví dụ:** Agent đã tạo báo cáo tại `reports/summary.pdf`, sau đó gọi:

```json
{ "path": "reports/summary.pdf", "caption": "Báo cáo tuần này" }
```

### DeliveredMedia cross-tool dedup contract

GoClaw duy trì một `DeliveredMedia` tracker trong suốt vòng đời một agent run. Khi tool `message` gửi `MEDIA:<path>`, path đó được đánh dấu là đã delivered. Nếu agent sau đó gọi `send_file` trên cùng path, lần gọi đó trả về **lỗi** cho biết file đã được gửi trong lượt này — file không bị gửi lại.

Điều này tránh duplicate delivery trong pattern phổ biến: agent phản xạ gọi cả `write_file(deliver=true)` (sẽ tự gửi qua `message`) và `send_file` trên cùng file.

> Source: `internal/tools/send_file.go`, `internal/tools/message.go`

---

## Built-in Vault Tools

GoClaw có hai vault tool tích hợp cho quản lý kiến thức. Chúng khả dụng khi vault store được bật.

| Tool | Chức năng |
|---|---|
| `vault_search` | Tìm kiếm tài liệu vault, episodic memory và knowledge graph |
| `vault_read` | Đọc toàn văn một tài liệu vault theo `doc_id` từ kết quả `vault_search` |

Liên kết giữa các tài liệu không được tạo bằng tool. Hãy dùng `[[wikilinks]]` trong nội dung tài liệu, hoặc để enrichment pipeline thêm liên kết ngữ nghĩa. Xem [Knowledge Vault](/knowledge-vault).

## Tiếp theo

- [MCP Integration](/mcp-integration) — kết nối server tool bên ngoài
- [Skills](/skills) — đóng gói hướng dẫn và script cho agent
- [Exec Approval](/exec-approval) — yêu cầu phê duyệt từ người dùng trước khi lệnh chạy
- [Sandbox](/sandbox) — chạy lệnh trong Docker để tăng cô lập

<!-- goclaw-source: fabe86b3 | updated: 2026-06-30 -->
