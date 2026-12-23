> Bản dịch từ [English version](../../core-concepts/memory-system.md)

# Memory System

> Cách agent ghi nhớ thông tin qua các cuộc hội thoại bằng kiến trúc 3 tầng với consolidation tự động.

## Tổng quan

GoClaw v3 cho agent khả năng memory dài hạn bền vững qua các session. Memory được tổ chức thành ba tầng — working memory, episodic memory và semantic memory — mỗi tầng phục vụ một mục đích riêng trong vòng đời ghi nhớ. Pipeline consolidation chạy nền tự động thăng cấp memory qua các tầng mà không cần agent can thiệp.

## Kiến Trúc Memory 3 Tầng

```mermaid
graph TD
    L0["L0 — Working Memory<br/>(MEMORY.md, memory/*.md)<br/>FTS + Vector, per-agent/user"]
    L1["L1 — Episodic Memory<br/>(bảng episodic_summaries)<br/>Tóm tắt session, TTL 90 ngày"]
    L2["L2 — Semantic Memory<br/>(Knowledge Graph)<br/>Thực thể + quan hệ, temporal"]

    L0 -->|"dreaming_worker thăng cấp<br/>sau ≥5 episode chưa promoted"| L0
    L1 -->|"episodic_worker tạo<br/>khi session.completed"| L1
    L1 -->|"semantic_worker trích xuất<br/>KG facts khi episodic.created"| L2
    L1 -->|"dreaming_worker tổng hợp<br/>vào MEMORY.md dài hạn"| L0
```

| Tầng | Lưu trữ | Nội dung | Thời gian tồn tại | Tìm kiếm |
|------|---------|---------|---------|--------|
| **L0 Working** | `memory_documents` + `memory_chunks` (văn bản và embedding) | Thông tin agent tự lưu, ghi chú auto-flush, kết quả dreaming | Vĩnh viễn cho đến khi xóa | Hybrid FTS + vector |
| **L1 Episodic** | `episodic_summaries` | Tóm tắt session, key topic, L0 abstract (cộng thêm [facts từ channel thụ động đã duyệt](#passive-channel-memory-extraction)) | 90 ngày | FTS + HNSW vector |
| **L2 Semantic** | Bảng Knowledge Graph | Thực thể, quan hệ, cửa sổ hiệu lực temporal | Vĩnh viễn | Duyệt đồ thị |

### Ranh giới tầng và quy tắc thăng cấp

- **Session → L1**: Sau một lần chạy agent, `episodic_worker` tóm tắt session thành một dòng trong `episodic_summaries`, trừ khi session đó đã có sẵn (xem [`episodic_worker`](#episodic_worker)). Dùng compaction summary nếu có; nếu không thì gọi LLM với tin nhắn session (timeout 30 giây, tối đa 1.024 token).
- **L1 → L2**: Sau khi mỗi episodic summary được tạo, `semantic_worker` trích xuất các thực thể và quan hệ KG từ văn bản tóm tắt và đưa vào knowledge graph với hiệu lực temporal (`valid_from` = now).
- **L1 → L0**: Khi có ≥5 episodic entry chưa được promoted cho một cặp agent/user, `dreaming_worker` tổng hợp chúng thành tài liệu Markdown dài hạn ghi vào `_system/dreaming/YYYYMMDD-consolidated.md` và đánh dấu các episode là đã promoted.

## Cách hoạt động

```mermaid
graph LR
    W[Agent ghi<br/>MEMORY.md hoặc memory/*] --> CH[Chunk<br/>Chia theo đoạn văn]
    CH --> EM[Embed<br/>Tạo vector]
    EM --> DB[(PostgreSQL<br/>memory_documents +<br/>memory_chunks)]
    Q[Agent truy vấn memory] --> HS[Hybrid Search<br/>FTS + Vector]
    HS --> DB
    DB --> R[Kết quả xếp hạng]
```

### Ghi Memory (L0)

Khi agent ghi vào `MEMORY.md` hoặc file trong `memory/*`, GoClaw:

1. **Chặn** thao tác ghi file (định tuyến đến DB, không phải filesystem)
2. **Chia chunk** văn bản theo ranh giới đoạn văn (tối đa 1.000 ký tự mỗi chunk)
3. **Embed** mỗi chunk bằng embedding provider được cấu hình
4. **Lưu** cả văn bản (với tsvector cho FTS) và embedding vector

> Chỉ file `.md` mới được chunk và embed. Các file không phải markdown (ví dụ `.json`, `.txt`) được lưu vào DB nhưng **không được lập chỉ mục hay tìm kiếm** qua `memory_search`.

### Tìm kiếm Memory

Khi agent gọi `memory_search`, GoClaw chạy hybrid search kết hợp FTS và vector similarity:

| Phương pháp | Trọng số | Cách hoạt động |
|-------------|:--------:|----------------|
| Full-text search (FTS) | 0.3 | PostgreSQL `tsvector` + `plainto_tsquery('simple')` — tốt cho thuật ngữ chính xác |
| Vector similarity | 0.7 | `pgvector` cosine distance — tốt cho nghĩa ngữ nghĩa |

**Thuật toán weighted merge**: FTS score được normalize về khoảng 0..1 (vector score đã là 0..1), sau đó kết hợp theo `(FTS × 0.3) + (vector × 0.7)`. Khi chỉ một kênh có kết quả, score của kênh đó được dùng trực tiếp (trọng số hiệu quả normalize về 1.0).

Kết quả sau đó được xếp hạng:

1. Per-user boost: kết quả có phạm vi user hiện tại nhận hệ số 1.2×
2. Deduplication: nếu cả kết quả user-scoped và global đều khớp, bản user thắng
3. Sắp xếp cuối theo weighted score

**Embedding cache**: Bảng `embedding_cache` được tích hợp vào hot path `IndexDocument`. Việc re-index nội dung không thay đổi sẽ tái sử dụng embedding đã cache thay vì gọi embedding provider, giảm độ trễ và chi phí API.

**Phạm vi**: mỗi lần tìm kiếm bao gồm cả tài liệu của user hiện tại và tài liệu global của agent, sau đó merge và xếp hạng như trên. Áp dụng cho cả `MEMORY.md` và file `memory/*.md`. `memory_get` thì khác: nó đọc bản của user trước và chỉ dùng bản global khi user không có bản nào.

### Knowledge Graph Search

`knowledge_graph_search` bổ sung cho `memory_search` khi cần truy vấn quan hệ và thực thể. Trong khi `memory_search` truy xuất các đoạn văn bản, `knowledge_graph_search` duyệt quan hệ giữa các thực thể — hữu ích cho câu hỏi như "Alice đang làm dự án nào?" hay "agent này dùng tool gì?"

## Consolidation Workers

Pipeline consolidation chạy hoàn toàn trong nền, theo hướng sự kiện qua internal event bus. Các worker được đăng ký một lần lúc khởi động qua `consolidation.Register()` và subscribe vào domain event.

```mermaid
sequenceDiagram
    participant S as Session
    participant EW as episodic_worker
    participant SW as semantic_worker
    participant DW as dedup_worker
    participant DR as dreaming_worker
    participant L0A as l0_abstract

    S->>EW: sự kiện session.completed
    EW->>EW: LLM tóm tắt (hoặc dùng compaction summary)
    EW->>EW: l0_abstract (extractive, không gọi LLM)
    EW-->>SW: sự kiện episodic.created
    EW-->>DR: sự kiện episodic.created
    SW->>SW: Trích xuất thực thể + quan hệ KG
    SW-->>DW: sự kiện entity.upserted
    DW->>DW: Merge/flag thực thể trùng lặp
    DR->>DR: Đếm unpromoted (debounce 10 phút, ngưỡng 5)
    DR->>DR: LLM tổng hợp → _system/dreaming/YYYYMMDD.md
    DR->>DR: Đánh dấu episode là đã promoted
```

### `episodic_worker`

**Trigger**: sự kiện `session.completed`, được phát sau mỗi lần chạy agent
**Hành động**: Tạo một dòng `episodic_summaries` cho session.

- Kiểm tra `source_id` (`sessionKey:compactionCount`) để ngăn tạo summary trùng lặp. Giá trị count là số lần mid-loop compaction trong riêng lần chạy đó, không phải trong cả session. Vì vậy các lần chạy không có mid-loop compaction dùng chung một `source_id`, và chỉ lần đầu tiên trong số đó tạo summary.
- Dùng compaction summary nếu có; nếu không đọc tin nhắn session và gọi LLM với timeout 30 giây.
- Tạo **L0 abstract** — tóm tắt extractive 1 câu (~200 rune) để inject context nhanh, không gọi LLM.
- Trích xuất `key_topics` là các cụm danh từ riêng viết hoa để tăng cường FTS.
- Đặt `expires_at` là 90 ngày kể từ khi tạo.
- Phát sự kiện `episodic.created` cho các worker phía sau.

### `semantic_worker`

**Trigger**: sự kiện `episodic.created`
**Hành động**: Trích xuất thực thể và quan hệ knowledge graph từ văn bản episodic summary.

- Gọi `EntityExtractor` (trích xuất KG, không phải gọi LLM thô).
- Gán `valid_from = now()` và scope theo `agent_id` + `user_id` cho các thực thể được trích xuất.
- Đưa vào KG store qua `IngestExtraction`.
- Phát sự kiện `entity.upserted` cho dedup worker.
- Lỗi là non-fatal — lỗi trích xuất được ghi log warning và không chặn pipeline.

### `dedup_worker`

**Trigger**: sự kiện `entity.upserted`
**Hành động**: Phát hiện và merge các thực thể KG trùng lặp sau mỗi lần trích xuất.

- Gọi `kgStore.DedupAfterExtraction` với các entity ID vừa được upsert.
- Merge các thực thể tương đương về ngữ nghĩa và flag những thực thể mơ hồ.
- Worker cuối chuỗi — không phát sự kiện phía sau.
- Lỗi là non-fatal.

### `dreaming_worker`

**Trigger**: sự kiện `episodic.created`
**Hành động**: Tổng hợp các episodic summary chưa được promoted thành memory L0 dài hạn.

- **Debounce**: bỏ qua nếu đã chạy trong vòng 10 phút gần nhất cho cùng cặp agent/user (`memory_config.dreaming.debounce_ms`).
- **Ngưỡng**: yêu cầu ≥5 episodic entry chưa promoted trước khi chạy (`memory_config.dreaming.threshold`).
- Lấy tối đa 10 entry chưa promoted và gọi LLM để tổng hợp thông tin dài hạn (tối đa 4.096 token).
- Prompt tổng hợp trích xuất: sở thích người dùng, thông tin dự án, pattern lặp lại, quyết định quan trọng.
- Ghi kết quả vào `_system/dreaming/YYYYMMDD-consolidated.md` trong L0 memory và lập chỉ mục cho tìm kiếm.
- Đánh dấu tất cả entry đã xử lý là `promoted_at = now()`.

### `l0_abstract`

Không phải worker độc lập — là tiện ích được `episodic_worker` gọi để tạo L0 abstract ngắn từ summary đầy đủ. Dùng phương pháp extractive tách câu (không gọi LLM, không thêm độ trễ). Abstract được lưu trong cột `l0_abstract` của `episodic_summaries` và dùng bởi auto-injector.

**Dọn dẹp định kỳ**: Một goroutine chạy mỗi 6 giờ để xóa các episodic summary đã qua `expires_at`.

## Passive Channel Memory Extraction

Phần lớn memory đến từ việc một session hoàn thành. **Passive channel memory extraction** thêm một nguồn thứ hai, theo dạng opt-in: nó định kỳ khai thác các tin nhắn đã được đệm từ một channel (Telegram, Discord, v.v.) để tìm các facts bền vững — mà không cần ai chạy session — và đưa các facts đã được duyệt vào cùng pipeline L1 → L2.

Tính năng này **mặc định tắt** và **ưu tiên quyền riêng tư**: ở v1 nó chỉ xem các cuộc hội thoại **group**, các candidate được **xếp hàng để duyệt** thay vì tự động ghi, và **nội dung tin nhắn thô không bao giờ được lưu** — chỉ lưu các tóm tắt đã redact, topic/thực thể, độ tin cậy, và số đếm.

### Cách hoạt động

Một worker chạy nền định kỳ đọc các buffer group `channel_pending_messages` hiện có (scope theo tenant), redact nội dung nhạy cảm, và hỏi **background LLM provider** về các candidate facts bền vững. Các candidate rơi vào review queue (`channel_memory_extraction_runs` / `_items`). Việc trích xuất có thể chạy theo:

- **manual trigger** — chạy ngay cả khi `enabled` là `false`;
- **message cap** — buffer group đạt `message_cap`;
- **interval** — đã trôi qua `interval_minutes` được cấu hình.

Khi một item được **approve**, GoClaw ghi một dòng `episodic_summaries` với `source_type='channel'` và một `source_id` xác định. Từ đó các [consolidation workers](#consolidation-workers) hiện có (`semantic_worker`, `dreaming_worker`, …) thăng cấp nó lên knowledge graph và memory dài hạn như bất kỳ episodic entry nào khác. **Reject/delete** ngăn việc ghi sau này; delete cũng xóa dòng episodic liên kết (các node KG đã được thăng cấp không bị xóa đồng bộ ở v1).

### Cấu hình

Bật theo từng channel instance dưới `config.passive_memory` (xem [Channel Instances](/channel-instances#passive-channel-memory-passive_memory)):

| Trường | Mặc định | Giới hạn / Ghi chú |
|---|---|---|
| `enabled` | `false` | Mặc định tắt. |
| `review_mode` | `true` | Candidate được xếp hàng để duyệt, không tự động ghi. |
| `interval_minutes` | `360` | Giới hạn 15–10080. |
| `message_cap` | `100` | Giới hạn 10–1000. |
| `retention_hours` | `168` | Giới hạn 1–720. |
| `allowed_types` | people, projects, decisions, todos, preferences, events | Mục không hợp lệ bị bỏ; danh sách rỗng → dùng đầy đủ tập mặc định. |
| `exclude_users` | — | ≤50 mục, mỗi mục ≤255 ký tự. |
| `exclude_patterns` | — | ≤20 regex hợp lệ, mỗi cái ≤255 ký tự. |
| `min_messages` | `5` | Giới hạn 2–100. |
| `group_only` | `true` | **Bị ép `true` ở v1** (luôn được coerce). |

> Các bảng trích xuất lưu metadata, tóm tắt, topic/thực thể, độ tin cậy, trạng thái, và số đếm redaction — **không** lưu nội dung tin nhắn thô.

## Auto-Injector

**Auto-injector** tự động đưa các memory liên quan vào system prompt của agent ở đầu mỗi turn, trước khi gọi LLM.

- **Interface**: `AutoInjector.Inject(ctx, InjectParams)` — được gọi một lần mỗi turn trong giai đoạn build context.
- **Cách hoạt động**: Kiểm tra tin nhắn của người dùng với memory index. Trả về phần được định dạng cho system prompt (chuỗi rỗng nếu không có gì liên quan). Tối đa 5 L0 abstract được inject; không có giới hạn token.
- **Giá trị cố định** (giống nhau cho mọi agent, không có cài đặt để thay đổi hay tắt chúng):

| Hành vi | Giá trị |
|---------|---------|
| Auto-injection và consolidation | Luôn bật |
| Điểm liên quan tối thiểu (0–1) để memory được inject | `0.3` |
| Số memory tối đa được inject mỗi turn | `5` |
| Thời gian tồn tại của episodic summary | 90 ngày |

Phần duy nhất của pipeline có thể tinh chỉnh theo từng agent là dreaming worker, trong `memory_config.dreaming`:

```json
{
  "memory_config": {
    "dreaming": {
      "enabled": true,
      "threshold": 5,
      "debounce_ms": 600000
    }
  }
}
```

Injector trả về `InjectResult` với các trường quan sát: `MatchCount`, `Injected` và `TopScore`.

## Trivial Filter

**Trivial filter** ngăn các tin nhắn ít giá trị kích hoạt memory injection, giảm truy vấn cơ sở dữ liệu không cần thiết.

`isTrivialMessage(msg)` trả về `true` khi tin nhắn chứa ít hơn 3 từ có nghĩa sau khi loại bỏ stopword (lời chào như "hi", "ok", "thanks", xác nhận, phản hồi một từ). Tin nhắn trivial bỏ qua hoàn toàn auto-injector.

## Memory vs Session

| Khía cạnh | Memory | Session |
|-----------|--------|---------|
| Thời gian tồn tại | Vĩnh viễn (cho đến khi xóa) | Per-conversation |
| Nội dung | Thông tin, tùy chọn, kiến thức | Lịch sử tin nhắn |
| Tìm kiếm | Hybrid (FTS + vector) | Truy cập tuần tự |
| Phạm vi | Per-user per-agent | Per-session key |

Memory dành cho những thứ đáng nhớ mãi mãi. Session dành cho luồng hội thoại.

## Auto Memory Flush

Trong quá trình [auto-compaction](../../core-concepts/sessions-and-history.md), GoClaw trích xuất thông tin quan trọng từ cuộc hội thoại và lưu vào memory trước khi tóm tắt history.

- **Trigger**: sau một lần chạy, khi token history ước tính vượt 85% context window; hoặc trong một lần chạy, khi history không còn vừa ngân sách của nó (xem [Mid-Loop Compaction](./sessions-and-history.md#nén-giữa-vòng-lặp-mid-loop-compaction)). Số lượng tin nhắn không ảnh hưởng
- **Quy trình**: Flush đồng bộ, tối đa 5 lần lặp, timeout 90 giây
- **Những gì được lưu**: Thông tin quan trọng, tùy chọn người dùng, quyết định, action item
- **Thứ tự**: Memory flush chạy **trước** khi compaction history — thông tin được lưu bền vững trước, sau đó history mới được tóm tắt và rút gọn

Memory flush chỉ kích hoạt như một phần của auto-compaction — không hoạt động độc lập. Flush chạy đồng bộ trong compaction lock và ghi thêm thông tin trích xuất vào `memory/YYYY-MM-DD.md`. Điều này có nghĩa agent dần xây dựng kiến thức về mỗi người dùng mà không cần lệnh "nhớ cái này" rõ ràng.

### Extractive Memory Fallback

Nếu LLM-based flush thất bại (timeout, lỗi provider, output không hợp lệ), GoClaw sẽ fallback sang **extractive memory**: một lượt quét keyword-based qua cuộc hội thoại để trích xuất thông tin chính mà không cần gọi LLM. Điều này đảm bảo memory luôn được lưu dù LLM không khả dụng, với chất lượng trích xuất thấp hơn.

## Các Loại File Memory

GoClaw nhận diện bốn loại file memory:

| File | Vai trò | Ghi chú |
|---|---|---|
| `MEMORY.md` | Memory có cấu trúc (Markdown) | File chính; không được đưa vào system prompt — agent đọc nó bằng `memory_search` hoặc `memory_get` |
| `memory.md` | Fallback cho `MEMORY.md` | Được kiểm tra nếu thiếu `MEMORY.md` |
| `MEMORY.json` | Index machine-readable | Deprecated — không còn được khuyến nghị |
| Inline (`memory/*.md`) | File theo ngày từ auto-flush | Được lập chỉ mục và tìm kiếm; ví dụ `memory/2026-03-23.md` |

Tất cả variant `.md` đều được chunk, embed và tìm kiếm qua `memory_search`. `MEMORY.json` được lưu nhưng không được lập chỉ mục.

## Yêu cầu

Memory cần:

- **PostgreSQL 15+** với extension `pgvector`
- Một **embedding provider** được cấu hình (OpenAI hoặc provider tương thích OpenAI có cung cấp embedding). Các provider Anthropic native, Vertex, ChatGPT OAuth, Claude CLI, và ACP không dùng được cho embedding
- `memory_config.enabled` không bị đặt thành `false` trên agent (memory bật mặc định)

Để tắt memory cho một agent, đặt `memory_config` của agent đó:

```json
{
  "memory_config": { "enabled": false }
}
```

Thao tác này loại bỏ hướng dẫn memory khỏi system prompt của agent. Để bỏ luôn các memory tool, thêm `memory_search` và `memory_get` vào danh sách `deny` trong `tools_config` của agent.

## Chia sẻ Memory trong Team

Khi các agent làm việc theo [team](/teams-what-are-teams), thành viên có thể **đọc memory của leader** trong khi thực hiện task do team dispatch:

- **`memory_search`**: Luôn tìm trong cả memory riêng của thành viên lẫn memory của leader, rồi merge kết quả.
- **`memory_get`**: Đọc từ memory riêng trước. Nếu file không tìm thấy, fallback sang memory của leader.
- **Ghi bị chặn**: Trong khi thực hiện task được dispatch, thành viên không thể lưu hoặc sửa memory — chỉ leader mới có quyền ghi. Thành viên cố ghi sẽ nhận: *"memory is read-only for team members"*.

Khi thành viên chat trực tiếp với người dùng, ngoài task của team, những điều trên không áp dụng: nó đọc và ghi memory riêng như bình thường.

Điều này cho phép chia sẻ kiến thức trong team mà không cần sao chép. Leader tích lũy kiến thức chung, và tất cả thành viên tự động hưởng lợi.

## Các vấn đề thường gặp

| Vấn đề | Giải pháp |
|--------|-----------|
| Memory search không trả kết quả | Kiểm tra extension pgvector đã cài; xác minh embedding provider đã cấu hình |
| Agent quên mọi thứ | Đảm bảo `memory_config.enabled` không phải là `false`; kiểm tra auto-compaction có chạy không |
| Memory không liên quan xuất hiện | Memory tích lũy theo thời gian; cân nhắc xóa memory cũ qua API |
| Episodic summary không được tạo | Xác minh consolidation worker đã đăng ký lúc khởi động; kiểm tra event bus đang chạy |
| dreaming_worker không bao giờ promote | Kiểm tra có ≥5 episodic summary chưa promoted cho cặp agent/user (thường mỗi session một summary), và `memory_config.dreaming.enabled` không phải là `false`; xem log debounce |
| Passive channel memory không trích xuất | `passive_memory.enabled` đang tắt, cuộc hội thoại không phải group (chỉ group ở v1), hoặc buffer có ít hơn `min_messages`. Các item đã approve cũng cần được duyệt trừ khi `review_mode` bị tắt. |

## Tiếp theo

- [Multi-Tenancy](/multi-tenancy) — Cách ly memory per-user
- [Sessions and History](./sessions-and-history.md) — Lịch sử hội thoại hoạt động như thế nào
- [Context Pruning](/context-pruning) — Pruning tích hợp với pipeline consolidation như thế nào
- [Agents Explained](/agents-explained) — Loại agent và context file

<!-- goclaw-source: fabe86b3 | cập nhật: 2026-06-28 -->
