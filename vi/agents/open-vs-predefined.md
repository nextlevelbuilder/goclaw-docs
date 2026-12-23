> Bản dịch từ [English version](/open-vs-predefined)

# Open vs. Predefined Agent

> Hai kiến trúc agent: cô lập theo từng user (open) hay context dùng chung (predefined).

## Tổng quan

GoClaw hỗ trợ hai loại agent với mô hình cô lập context khác nhau. **Open** cho mỗi user personality và bộ nhớ riêng hoàn chỉnh. **Predefined** dùng một cấu hình agent chung với profile riêng cho từng user.

> **Open agent đã deprecated.** Agent mới luôn được tạo là predefined: các lệnh tạo qua HTTP và WebSocket chuyển `"open"` thành `"predefined"`, còn CLI và dashboard dùng chính các lệnh đó. Các agent đang là open vẫn hoạt động như mô tả ở đây, và việc import agent giữ nguyên loại của nó.

## Cây quyết định

```
Bạn có muốn mỗi user có:
- SOUL.md, IDENTITY.md, personality riêng?
- Bộ nhớ riêng biệt?
          |
          CÓ → Open Agent (mọi thứ theo từng user; chỉ agent đã có hoặc được import)
          |
          KHÔNG → Predefined Agent (context dùng chung + chỉ USER.md theo user)
```

## So sánh song song

| Khía cạnh | Open | Predefined |
|--------|------|-----------|
| **Context isolation** | Theo user: 8 file seeded + MEMORY.md (riêng) | Theo agent: 7 file dùng chung + USER.md theo user + BOOTSTRAP.md |
| **SOUL.md** | Theo user (seeded từ template khi chat lần đầu) | Theo agent (dùng chung cho tất cả user) |
| **IDENTITY.md** | Theo user (seeded từ template khi chat lần đầu) | Theo agent (dùng chung cho tất cả user) |
| **USER.md** | Theo user (seeded từ template khi chat lần đầu) | Theo user (seeded từ fallback cấp agent hoặc template) |
| **AGENTS.md** | Theo user (seeded từ template) | Theo agent (dùng chung) |
| **CAPABILITIES.md, AGENTS_CORE.md, AGENTS_TASK.md** | Theo user (seeded từ template) | Theo agent (dùng chung) |
| **TOOLS.md** | Không seeded, không load vào prompt | Không seeded, không load vào prompt |
| **MEMORY.md** | Theo user (lưu riêng, không thuộc seeding) | Theo user (lưu riêng, không thuộc seeding) |
| **BOOTSTRAP.md** | Theo user (nghi lễ lần đầu, seeded từ template) | Theo user (biến thể tập trung vào user `BOOTSTRAP_PREDEFINED.md`) |
| **USER_PREDEFINED.md** | Không có | Theo agent (quy tắc xử lý user cơ bản) |
| **Use case** | Personal assistant, agent theo từng user | Dịch vụ dùng chung: FAQ bot, support agent, shared tool |
| **Quy mô** | N user × 8 file seeded | 7 file agent + N user × 2 file |
| **Tuỳ chỉnh** | User có thể tuỳ chỉnh mọi thứ | User chỉ có thể tuỳ chỉnh USER.md |
| **Tính nhất quán personality** | Mỗi user có personality riêng | Tất cả user thấy cùng một personality |

## Open Agent

Phù hợp nhất cho: personal assistant, workspace theo từng user, agent thử nghiệm.

Khi user mới bắt đầu chat với open agent:

1. **AGENTS.md, SOUL.md, IDENTITY.md, USER.md, BOOTSTRAP.md, CAPABILITIES.md, AGENTS_CORE.md, AGENTS_TASK.md** được seeded vào `user_context_files` từ template nhúng sẵn (TOOLS.md không được seeded hay load vào prompt)
2. **BOOTSTRAP.md** chạy như một nghi lễ lần đầu (thường hỏi "tôi là ai?" và "bạn là ai?")
3. User viết **IDENTITY.md, SOUL.md, USER.md** theo sở thích của họ
4. Agent ghi nội dung trống vào **BOOTSTRAP.md** để báo hoàn thành, thao tác này xoá file
5. **MEMORY.md** (nếu có) được giữ nguyên qua các session

Context isolation:
- Cô lập personality hoàn toàn theo từng user
- User không thấy file của nhau
- Mỗi user định hình agent theo nhu cầu của mình

## Predefined Agent

Phù hợp nhất cho: dịch vụ dùng chung, FAQ bot, support agent của công ty, hệ thống multi-tenant.

Khi bạn tạo predefined agent:

1. **AGENTS.md, SOUL.md, IDENTITY.md, CAPABILITIES.md, AGENTS_CORE.md, AGENTS_TASK.md** được seeded vào `agent_context_files` (USER.md và TOOLS.md bị bỏ qua — USER.md chỉ theo user, TOOLS.md không được dùng làm context file)
2. **USER_PREDEFINED.md** được seeded riêng (quy tắc xử lý user cơ bản)
3. Tuỳ chọn: "summoning" dùng LLM tạo **SOUL.md, IDENTITY.md, CAPABILITIES.md**, và tuỳ chọn **USER_PREDEFINED.md** từ mô tả của bạn. AGENTS.md luôn dùng template nhúng sẵn — không được tạo bởi summoning.
4. Tất cả user thấy cùng một personality và hướng dẫn

Khi user mới bắt đầu chat:

1. **USER.md, BOOTSTRAP.md** (biến thể tập trung vào user) được seeded vào `user_context_files`
2. User điền **USER.md** với profile của họ (tuỳ chọn)
3. Agent giữ personality nhất quán cho tất cả user

Context isolation:
- Personality agent bị khoá (dùng chung)
- Chỉ USER.md là theo từng user
- USER_PREDEFINED.md (cấp agent) có thể định nghĩa quy tắc xử lý user chung

## Ví dụ: Cá nhân vs. Dùng chung

### Open: Personal Researcher

```
User: Alice
├── SOUL.md: "I like sarcasm, bold opinions, fast answers"
├── IDENTITY.md: "I'm Alice's research partner, irreverent and brilliant"
├── USER.md: "Alice is a startup founder in biotech"
└── MEMORY.md: "Alice's key research projects, key contacts, funding status..."

User: Bob
├── SOUL.md: "I'm formal, thorough, conservative"
├── IDENTITY.md: "I'm Bob's trusted researcher, careful and methodical"
├── USER.md: "Bob is an academic in philosophy"
└── MEMORY.md: "Bob's papers, collaborators, dissertation status..."
```

Cùng một agent (`researcher`), hai personality hoàn toàn khác nhau. Mỗi user định hình agent theo nhu cầu của mình.

### Predefined: FAQ Bot (Dùng chung)

```
Agent: faq-bot (predefined)
├── SOUL.md: "Helpful, patient, empathetic support agent" (DÙNG CHUNG)
├── IDENTITY.md: "FAQ Assistant — always friendly" (DÙNG CHUNG)
├── AGENTS.md: "Answer questions from our knowledge base" (DÙNG CHUNG)

User: Alice → USER.md: "Alice is a premium customer, escalate complex issues"
User: Bob → USER.md: "Bob is a free-tier user, point to self-service docs"
User: Carol → USER.md: "Carol is a beta tester, gather feedback on new features"
```

Cùng một personality agent, context khác nhau theo từng user. Agent điều chỉnh phản hồi dựa trên người dùng là ai, nhưng vẫn giữ giọng điệu và hướng dẫn nhất quán.

## Khi nào chọn loại nào

### Chọn Open khi:

Open chỉ dùng được cho các agent đang là open, hoặc agent bạn import dưới dạng open.

- Bạn đang xây dựng personal assistant (một user, một agent)
- Mỗi user muốn định hình personality của agent
- Bạn muốn cô lập bộ nhớ theo từng user
- Bạn muốn user tuỳ chỉnh SOUL.md và IDENTITY.md

### Chọn Predefined khi:
- Bạn đang xây dựng dịch vụ dùng chung (FAQ bot, support agent, help desk)
- Bạn muốn personality nhất quán cho tất cả user
- Mỗi user chỉ có profile (tên, tier, sở thích)
- Hành vi cốt lõi của agent không thay đổi theo user
- Bạn muốn LLM tự tạo personality từ mô tả

## Chi tiết kỹ thuật

### Open: File theo từng User

Seeded vào `user_context_files` (`userSeedFilesOpen`):
```
AGENTS.md          — cách vận hành
SOUL.md            — personality (seeded từ template khi chat lần đầu)
IDENTITY.md        — bạn là ai (seeded từ template khi chat lần đầu)
USER.md            — về user (seeded từ template khi chat lần đầu)
BOOTSTRAP.md       — nghi lễ lần đầu (xoá khi trống)
CAPABILITIES.md    — kiến thức chuyên môn & kỹ năng
AGENTS_CORE.md     — quy tắc vận hành cốt lõi, dùng trong minimal mode
AGENTS_TASK.md     — quy tắc tác vụ/tự động hóa, dùng trong task mode
```

**Không seeded:** TOOLS.md (không được dùng làm context file), MEMORY.md (hệ thống bộ nhớ riêng)

### Predefined: File Agent + User

Cấp agent qua `SeedToStore()` — lặp `templateFiles` nhưng **bỏ qua USER.md và TOOLS.md**:
```
AGENTS.md          — cách vận hành
SOUL.md            — personality (tuỳ chọn tạo qua summoning)
CAPABILITIES.md    — kiến thức chuyên môn & kỹ năng (seeded từ template; backfilled khi khởi động cho agent cũ)
IDENTITY.md        — bạn là ai (tuỳ chọn tạo qua summoning)
AGENTS_CORE.md     — quy tắc vận hành cốt lõi, dùng trong minimal mode
AGENTS_TASK.md     — quy tắc tác vụ/tự động hóa, dùng trong task mode
USER_PREDEFINED.md — quy tắc xử lý user cơ bản (seeded riêng)
```

> **Capabilities backfill:** Khi khởi động, GoClaw chạy `BackfillCapabilities()` một lần để seed `CAPABILITIES.md` cho các agent hiện có chưa có file này. Quá trình này idempotent — agent đã có file sẽ không bị ảnh hưởng.

Theo user qua `SeedUserFiles()` (`userSeedFilesPredefined`):
```
USER.md            — về user này (ưu tiên USER.md cấp agent làm seed nếu có)
BOOTSTRAP.md       — onboarding tập trung vào user (dùng template BOOTSTRAP_PREDEFINED.md)
```

## Migration

Agent mới luôn là predefined, nên không có gì phải quyết định khi tạo. Để predefined agent mang tính cá nhân hơn:
- Để user điền USER.md, file riêng cho từng user
- Bật `self_evolve` để agent có thể tinh chỉnh SOUL.md và CAPABILITIES.md theo thời gian (thay đổi áp dụng cho tất cả user)

## Các vấn đề thường gặp

| Vấn đề | Giải pháp |
|---------|----------|
| User không thể thay đổi SOUL.md trong chat | Bạn đang dùng predefined mode — file dùng chung không thể chỉnh sửa qua chat. Hãy chỉnh sửa chúng trong dashboard, hoặc dùng USER.md để tuỳ chỉnh theo user |
| Agent hành xử khác nhau theo từng user | Bình thường trong open mode — mỗi user có context file riêng. Dùng predefined nếu muốn hành vi nhất quán |
| Không tìm thấy context file trên đĩa | Context file nằm trong database (`agent_context_files` / `user_context_files`), không phải trên filesystem |

## Tiếp theo

- [Context Files](./context-files.md) — tìm hiểu sâu về từng file (SOUL.md, IDENTITY.md, v.v.)
- [Summoning & Bootstrap](/summoning-bootstrap) — cách personality được tạo ra cho predefined agent
- [Creating Agents](/creating-agents) — hướng dẫn tạo agent

<!-- goclaw-source: 050aafc9 | cập nhật: 2026-04-09 -->
