# API Keys & RBAC

> Quản lý API key với phân quyền theo vai trò cho các triển khai đa người dùng và truy cập lập trình.

## Tổng quan

GoClaw sử dụng **hệ thống phân quyền 5 lớp**. API key và vai trò nằm ở lớp 1 — xác thực gateway. Khi một yêu cầu đến, GoClaw kiểm tra header `Authorization: Bearer <token>`, ánh xạ token thành một vai trò, và áp dụng vai trò đó lên phương thức đang được gọi.

> API key và RBAC theo tenant chỉ là lớp đầu tiên. Quyền cấu hình agent, phạm vi group/channel, và credential theo context channel được mô tả trong [Ma trận phân quyền](/permission-matrix).

API key được ánh xạ thành một trong ba vai trò:

| Vai trò | Cấp độ | Mô tả |
|---------|--------|-------|
| `admin` | 3 | Toàn quyền quản trị — quản lý API key, agent, team, pairing, và mọi quyền bên dưới |
| `operator` | 2 | Đọc + ghi — chat, quản lý session, cron, phê duyệt, và yêu cầu ghép nối thiết bị |
| `viewer` | 1 | Chỉ đọc — có thể xem danh sách/chi tiết tài nguyên nhưng không thể sửa đổi |

Vai trò thứ tư, `owner`, nằm trên `admin`. Đọc và thay đổi cấu hình gateway (`config.get`, `config.apply`, `config.patch`, `config.schema`) đòi hỏi vai trò này. Bạn có vai trò `owner` khi kết nối bằng gateway token cùng một user ID nằm trong `gateway.owner_ids` (`GOCLAW_OWNER_IDS`); khi danh sách đó trống, chỉ user ID `system` là owner. API key không bao giờ được ánh xạ thành `owner`.

Vai trò **không được gán trực tiếp lên API key**. Thay vào đó, bạn chỉ định **scope** và GoClaw suy ra vai trò hiệu lực từ các scope đó khi xử lý yêu cầu.

---

## Scope

| Scope | Cấp quyền |
|-------|-----------|
| `operator.admin` | Vai trò `admin` — toàn quyền quản trị bao gồm quản lý key (không gồm các phương thức `config.*` chỉ dành cho owner) |
| `operator.write` | Vai trò `operator` — thao tác ghi (chat, session, cron) |
| `operator.approvals` | Vai trò `operator` — chấp nhận/từ chối exec approval |
| `operator.pairing` | Vai trò `operator` — thao tác ghép nối thiết bị |
| `operator.read` | Vai trò `viewer` — chỉ đọc danh sách và chi tiết |
| `operator.provision` | Vai trò `viewer` — scope hợp lệ cho các tích hợp cấp phát tenant; kết hợp với `operator.admin` để gọi `tenants.create` và `tenants.users.add` |

**Suy ra vai trò (cao nhất ưu tiên)** qua `RoleFromScopes()` trong `permissions/policy.go`:

```
admin scope có mặt               → RoleAdmin
write / approvals / pairing      → RoleOperator
chỉ read scope                   → RoleViewer
mặc định (không có scope)        → RoleViewer
```

Một key có thể có nhiều scope — scope có đặc quyền cao nhất sẽ quyết định vai trò.

---

## Phân quyền theo phương thức

| Phương thức | Vai trò yêu cầu |
|-------------|----------------|
| `config.get`, `config.apply`, `config.patch`, `config.schema`, `chat_behavior.preview` | owner |
| `tenants.*`, trừ `tenants.mine` | owner (`tenants.create` và `tenants.users.add` cũng chấp nhận key admin có `operator.provision`) |
| `api_keys.list`, `api_keys.create`, `api_keys.revoke` | admin |
| `config.permissions.*`, `config.defaults` | admin |
| `bitrix.portals.create`, `bitrix.portals.delete` | admin |
| `agents.create`, `agents.update`, `agents.delete` | admin |
| `agents.links.create`, `agents.links.update`, `agents.links.delete` | admin |
| `channels.instances.create`, `channels.instances.update`, `channels.instances.delete` | admin |
| `teams.create`, `teams.update`, `teams.delete`, `teams.members.*`, `teams.tasks.delete`, `teams.tasks.delete-bulk` | admin |
| `device.pair.approve`, `device.pair.deny`, `device.pair.list`, `device.pair.revoke` | admin |
| `skills.update`, `voices.refresh`, `logs.tail` | admin |
| `heartbeat.set`, `heartbeat.toggle`, `heartbeat.test`, `heartbeat.checklist.set` | admin |
| `hooks.create`, `hooks.update`, `hooks.delete`, `hooks.toggle` | admin |
| `workstations.*` | admin |
| `chat.send`, `chat.abort`, `chat.inject` | operator |
| `sessions.delete`, `sessions.reset`, `sessions.patch`, `sessions.compact` | operator |
| `cron.create`, `cron.update`, `cron.delete`, `cron.toggle`, `cron.run` | operator |
| `agents.files.set`, `hooks.test` | operator |
| `teams.tasks.create`, `teams.tasks.assign`, `teams.tasks.approve`, `teams.tasks.reject`, `teams.tasks.comment`, `teams.workspace.delete` | operator |
| `approvals.*`, `exec.approval.*` | operator |
| `device.pair.request` | operator |
| `send` | operator |
| Các phương thức đọc khác, như `agents.list`, `sessions.list`, `teams.list` (người không phải admin chỉ thấy các team mà mình là thành viên), `cron.list` | viewer |

Phương thức không được gán vai trò trong policy sẽ bị từ chối với mọi vai trò.

---

## Tương thích ngược

Nếu `gateway.token` trống (không cấu hình gateway token), gateway chỉ khởi động khi được bind vào host loopback như `127.0.0.1`, hoặc khi đặt `GOCLAW_ALLOW_INSECURE_NO_AUTH=1`. Trong chế độ local/dev đó, HTTP request không có credentials được cấp quyền `admin` còn WebSocket client được cấp `operator`. Trong mọi thiết lập khác, gateway từ chối khởi động nếu không có token. Khi đã cấu hình token, tất cả request phải cung cấp credentials hợp lệ, nếu không sẽ nhận `401 Unauthorized`.

---

## Xác thực

Tất cả các yêu cầu HTTP đều dùng xác thực Bearer token:

```
Authorization: Bearer <api-key-của-bạn>
```

Gateway cũng chấp nhận gateway token tĩnh, được đặt bằng `GOCLAW_GATEWAY_TOKEN` hoặc `gateway.token`. Token đó cấp vai trò `admin`, hoặc `owner` khi request kèm theo một user ID nằm trong `gateway.owner_ids`. API key là cách được khuyến nghị để cấp quyền có phạm vi và có thể thu hồi cho các hệ thống bên ngoài.

---

## Định dạng Key

API key theo định dạng `goclaw_` + 32 ký tự hex viết thường (16 byte ngẫu nhiên, entropy 128-bit):

```
goclaw_a1b2c3d4e5f67890123456789abcdef0
```

**Display prefix** hiển thị trong list response là 8 ký tự hex đầu tiên của phần ngẫu nhiên, không kèm `goclaw_` (ví dụ: `a1b2c3d4`). Giúp nhận dạng key trong UI mà không cần lưu trữ secret.

**Show-once pattern:** trường `key` thô chỉ được trả về trong create response. Tất cả các lần list/get sau đó chỉ trả về `prefix`. Hãy sao chép key ngay sau khi tạo — không thể lấy lại được nữa.

---

## Tạo API Key

**Yêu cầu: vai trò admin**

```bash
curl -X POST http://localhost:18790/v1/api-keys \
  -H "Authorization: Bearer <admin-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "ci-pipeline",
    "scopes": ["operator.read", "operator.write"],
    "expires_in": 2592000
  }'
```

| Trường | Bắt buộc | Mô tả |
|--------|----------|-------|
| `name` | có | Tên hiển thị, tối đa 100 ký tự |
| `scopes` | có | Một hoặc nhiều chuỗi scope hợp lệ |
| `expires_in` | không | Thời hạn tính bằng giây; bỏ qua hoặc đặt `null` để key không hết hạn |

Phản hồi (HTTP 201):

```json
{
  "id": "01944f3a-1234-7abc-8def-000000000001",
  "name": "ci-pipeline",
  "prefix": "a1b2c3d4",
  "key": "goclaw_a1b2c3d4e5f67890123456789abcdef0",
  "scopes": ["operator.read", "operator.write"],
  "expires_at": "2026-04-15T00:00:00Z",
  "created_at": "2026-03-16T10:00:00Z"
}
```

**Trường `key` chỉ được hiển thị một lần duy nhất.** Hãy lưu lại ngay lập tức — không thể lấy lại sau này. Chỉ có hash SHA-256 được lưu trong cơ sở dữ liệu.

---

## Liệt kê API Key

**Yêu cầu: vai trò admin**

```bash
curl http://localhost:18790/v1/api-keys \
  -H "Authorization: Bearer <admin-token>"
```

Phản hồi (HTTP 200):

```json
[
  {
    "id": "01944f3a-1234-7abc-8def-000000000001",
    "name": "ci-pipeline",
    "prefix": "a1b2c3d4",
    "scopes": ["operator.read", "operator.write"],
    "expires_at": "2026-04-15T00:00:00Z",
    "last_used_at": "2026-03-16T09:55:00Z",
    "revoked": false,
    "created_at": "2026-03-16T10:00:00Z"
  }
]
```

Trường `prefix` (8 ký tự hex đầu tiên sau `goclaw_`) cho phép nhận dạng key mà không cần lưu trữ secret. Raw key không bao giờ được trả về sau khi tạo.

---

## Thu hồi API Key

**Yêu cầu: vai trò admin**

```bash
curl -X POST http://localhost:18790/v1/api-keys/<id>/revoke \
  -H "Authorization: Bearer <admin-token>"
```

Phản hồi (HTTP 200):

```json
{ "status": "revoked" }
```

Thu hồi có hiệu lực ngay lập tức — key được đánh dấu revoked trong cơ sở dữ liệu và cache trong bộ nhớ được xóa qua pubsub.

---

## Phương thức WebSocket RPC

Quản lý API key cũng khả dụng qua kết nối WebSocket. Cả ba phương thức đều yêu cầu scope `operator.admin`.

### Liệt kê key

```json
{ "type": "req", "id": "1", "method": "api_keys.list" }
```

### Tạo key

```json
{
  "type": "req",
  "id": "2",
  "method": "api_keys.create",
  "params": {
    "name": "dashboard-readonly",
    "scopes": ["operator.read"]
  }
}
```

### Thu hồi key

```json
{
  "type": "req",
  "id": "3",
  "method": "api_keys.revoke",
  "params": { "id": "01944f3a-1234-7abc-8def-000000000001" }
}
```

---

## Chi tiết bảo mật

### Băm SHA-256

Raw API key không bao giờ được lưu trữ. Khi tạo, GoClaw sinh một key ngẫu nhiên, chỉ lưu digest hex `SHA-256` của nó, và trả về giá trị thô một lần duy nhất. Mỗi yêu cầu đến đều được băm trước khi tra cứu trong cơ sở dữ liệu.

### Cache trong bộ nhớ với TTL

Sau lần tra cứu đầu tiên, dữ liệu key và vai trò được giải quyết sẽ được cache trong bộ nhớ trong **5 phút**. Điều này loại bỏ các round-trip cơ sở dữ liệu lặp lại trên các endpoint có lưu lượng cao. Cache được đánh key bằng hash — không phải raw token.

### Negative cache

Nếu một token không xác định được trình bày (ví dụ: lỗi đánh máy hoặc key đã bị thu hồi), GoClaw cache lần miss đó như một **negative entry** để tránh làm quá tải cơ sở dữ liệu. Negative cache được giới hạn ở **10.000 entries** để ngăn cạn kiệt bộ nhớ từ các cuộc tấn công token-spraying.

### Vô hiệu hóa cache

Khi một key được tạo hoặc thu hồi, sự kiện `cache.invalidate` được broadcast trên message bus nội bộ. Tất cả các HTTP handler đang hoạt động xóa cache ngay lập tức — không có entry cũ nào tồn tại sau khi thu hồi.

---

## Các vấn đề thường gặp

| Vấn đề | Nguyên nhân | Cách khắc phục |
|--------|-------------|----------------|
| `403 Forbidden` trên endpoint quản lý key | Người gọi đã xác thực nhưng không có vai trò admin | Dùng gateway token hoặc key có scope `operator.admin` |
| `400 invalid scope: X` | Chuỗi scope không được nhận dạng | Chỉ dùng: `operator.admin`, `operator.read`, `operator.write`, `operator.approvals`, `operator.pairing`, `operator.provision` |
| `400 name is required` | Trường `name` bị thiếu hoặc rỗng | Thêm `"name": "..."` vào body yêu cầu |
| `400 scopes is required` | Mảng `scopes` rỗng hoặc bị thiếu | Bao gồm ít nhất một scope |
| Mất raw key sau khi tạo | Raw key chỉ được trả về một lần theo thiết kế | Thu hồi key và tạo mới |
| `404` khi thu hồi | Key ID sai hoặc đã bị thu hồi | Kiểm tra lại UUID từ endpoint liệt kê |

---

## Tiếp theo

- [Ma trận phân quyền](/permission-matrix) — quyền cấu hình agent, phạm vi group/channel, và bảng đầy đủ các lớp phân quyền
- [Authentication & OAuth](/authentication) — gateway token và luồng OAuth
- [Exec Approval](/exec-approval) — yêu cầu scope `operator.approvals`
- [Security Hardening](/deploy-security) — tổng quan đầy đủ 5 lớp phân quyền
- [CLI Credentials](./cli-credentials.md) — SecureCLI: inject credentials vào CLI tool (gh, aws, gcloud) mà không để lộ secret cho agent

<!-- goclaw-source: fabe86b3 | cập nhật: 2026-06-30 -->
