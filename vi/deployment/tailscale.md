> Bản dịch từ [English version](/deploy-tailscale)

# Tailscale Integration

> Expose GoClaw gateway của bạn an toàn trên mạng Tailscale — không cần port forwarding, không cần IP public.

## Tổng quan

GoClaw có thể tham gia mạng [Tailscale](https://tailscale.com) của bạn như một node có tên, giúp gateway có thể truy cập từ bất kỳ thiết bị nào mà không cần mở firewall port. Lý tưởng cho self-hosted setup khi bạn muốn truy cập riêng tư từ xa qua laptop, điện thoại, hoặc CI runners.

Tailscale listener chạy **song song** với HTTP listener thông thường trên cùng handler — bạn có thể truy cập qua cả local lẫn Tailscale cùng lúc.

Tính năng này là opt-in và chỉ được compile khi build với `-tags tsnet`. Binary mặc định không có dependency Tailscale.

## Cách hoạt động

```mermaid
graph LR
    A[Laptop của bạn] -->|Tailscale network| B[node goclaw-gateway]
    C[Điện thoại của bạn] -->|Tailscale network| B
    B --> D[Gateway handler]
    E[Local network] -->|Port 18790| D
```

Khi `GOCLAW_TSNET_HOSTNAME` được đặt, GoClaw khởi động một `tsnet.Server` kết nối với Tailscale và lắng nghe trên port 80 (hoặc 443 với TLS). Node Tailscale xuất hiện trong Tailscale admin console như một thiết bị thông thường.

## Build với Tailscale Support

```bash
go build -tags tsnet -o goclaw .
```

Hoặc với Docker Compose dùng overlay có sẵn:

```bash
docker compose \
  -f docker-compose.yml \
  -f docker-compose.postgres.yml \
  -f docker-compose.tailscale.yml \
  up --build
```

Overlay truyền `ENABLE_TSNET: "true"` làm build arg, compile binary với `-tags tsnet`. Hãy giữ flag `--build`: các image đã publish không có hỗ trợ Tailscale.

## Cấu hình

### Bắt buộc

```bash
# Từ https://login.tailscale.com/admin/settings/keys
# Dùng reusable auth key cho deployment lâu dài
export GOCLAW_TSNET_AUTH_KEY=tskey-auth-xxxxxxxxxxxxxxxx

# Tên thiết bị Tailscale. Thiếu biến này, Tailscale listener sẽ không khởi động.
# (Docker Compose overlay tự đặt goclaw-gateway nếu bạn bỏ trống.)
export GOCLAW_TSNET_HOSTNAME=my-goclaw
```

### Tùy chọn

```bash
# Thư mục lưu Tailscale state (giữ qua các lần restart)
# Mặc định: OS user config dir
export GOCLAW_TSNET_DIR=/app/tsnet-state
```

Hoặc qua `config.json` (auth key **không bao giờ** lưu trong config — chỉ qua env):

```json
{
  "tailscale": {
    "hostname": "my-goclaw",
    "state_dir": "/app/tsnet-state",
    "ephemeral": false,
    "enable_tls": false
  }
}
```

| Field | Mặc định | Mô tả |
|-------|----------|-------|
| `hostname` | — | Tên thiết bị Tailscale (bắt buộc) |
| `state_dir` | OS user config dir | Giữ Tailscale identity qua các lần restart |
| `ephemeral` | `false` | Nếu true, node tự động bị xóa khỏi tailnet khi GoClaw dừng — hữu ích cho CI/CD hoặc container ngắn hạn |
| `enable_tls` | `false` | Dùng Tailscale-managed HTTPS certs qua Let's Encrypt (listen trên `:443` thay vì `:80`) |

## Docker Compose Setup

Overlay `docker-compose.tailscale.yml` mount một named volume cho Tailscale state. Đặt `GOCLAW_TSNET_DIR=/app/tsnet-state` trong `.env` để GoClaw lưu state vào đó và node identity vẫn còn khi container được tạo lại:

```yaml
# docker-compose.tailscale.yml (full file)
services:
  goclaw:
    build:
      args:
        ENABLE_TSNET: "true"
    environment:
      - GOCLAW_TSNET_HOSTNAME=${GOCLAW_TSNET_HOSTNAME:-goclaw-gateway}
      - GOCLAW_TSNET_AUTH_KEY=${GOCLAW_TSNET_AUTH_KEY}
    volumes:
      - tsnet-state:/app/tsnet-state

volumes:
  tsnet-state:
```

Đặt auth key và thư mục state trong `.env`:

```bash
GOCLAW_TSNET_AUTH_KEY=tskey-auth-xxxxxxxxxxxxxxxx
GOCLAW_TSNET_HOSTNAME=my-goclaw
GOCLAW_TSNET_DIR=/app/tsnet-state
```

Rồi khởi động:

```bash
docker compose -f docker-compose.yml -f docker-compose.postgres.yml -f docker-compose.tailscale.yml up -d --build
```

## Truy cập Gateway

Sau khi chạy, gateway của bạn có thể truy cập tại:

```
http://my-goclaw.your-tailnet.ts.net     # HTTP (mặc định)
https://my-goclaw.your-tailnet.ts.net    # HTTPS (nếu enable_tls: true)
```

Tìm hostname đầy đủ trong [Tailscale admin console](https://login.tailscale.com/admin/machines).

## Các vấn đề thường gặp

| Vấn đề | Nguyên nhân | Cách xử lý |
|--------|-------------|------------|
| Node không xuất hiện trong Tailscale console | Auth key không hợp lệ hoặc hết hạn | Tạo reusable key mới tại admin/settings/keys |
| Tailscale listener không khởi động | Binary build thiếu `-tags tsnet` | Rebuild với `go build -tags tsnet`, hoặc thêm `--build` vào `docker compose up` |
| `GOCLAW_TSNET_HOSTNAME` bị bỏ qua | Thiếu build tag | Kiểm tra `ENABLE_TSNET: "true"` trong docker build args |
| State mất khi container được tạo lại | Thư mục state nằm ngoài volume | Đặt `GOCLAW_TSNET_DIR=/app/tsnet-state`, nơi volume `tsnet-state` được mount |
| Connection refused từ Tailscale | `enable_tls` không khớp | Kiểm tra xem đang dùng HTTP hay HTTPS |

## Tiếp theo

- [Production Checklist](/deploy-checklist) — bảo mật deployment end to end
- [Security Hardening](/deploy-security) — CORS, rate limits, và token auth
- [Docker Compose Setup](/deploy-docker-compose) — tham chiếu đầy đủ compose overlay

<!-- goclaw-source: 050aafc9 | cập nhật: 2026-04-09 -->
