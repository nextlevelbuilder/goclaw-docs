> Bản dịch từ [English version](/sessions-and-history)

# Sessions và History

> Cách GoClaw theo dõi cuộc hội thoại và quản lý lịch sử tin nhắn.

## Tổng quan

Session là một luồng hội thoại giữa người dùng và agent trên một channel cụ thể. GoClaw lưu lịch sử tin nhắn trong PostgreSQL, tự động nén cuộc hội thoại dài, và quản lý concurrency để các agent không xung đột nhau.

## Session Key

Mỗi session có một key duy nhất xác định người dùng, agent, channel, và loại chat:

```
agent:{agentId}:{channel}:{kind}:{chatId}
```

| Loại | Định dạng key | Ví dụ |
|------|--------------|-------|
| DM | `agent:default:telegram:direct:386246614` | Chat riêng |
| Group | `agent:default:telegram:group:-100123456` | Chat nhóm |
| Topic | `agent:default:telegram:group:-100123456:topic:99` | Forum topic |
| Thread | `agent:default:telegram:direct:386246614:thread:5` | Reply theo thread |
| Subagent | `agent:default:subagent:my-task` | Subtask được spawn |
| Cron | `agent:default:cron:reminder-job` | Job lên lịch |

Định dạng key này có nghĩa là cùng một người dùng chat với cùng một agent trên Telegram và Discord sẽ có hai session riêng với lịch sử độc lập.

> **Session Metadata:** Mỗi session theo dõi các trường bổ sung bên cạnh key: `label` (tên hiển thị), `channel`, `model`, `provider`, `spawned_by` (ID session cha cho subagent), `spawn_depth`, `input_tokens`, `output_tokens`, `compaction_count`, `context_window`, `last_prompt_tokens`, và `last_message_count`. Các trường này có thể truy vấn cho mục đích phân tích và debugging.
>
> Danh sách session hiển thị `last_prompt_tokens` khi session có trường này. Hiện tại các lần chạy không ghi trường này, nên với hầu hết session, giao diện hiển thị ước tính dựa trên kích thước tin nhắn đã lưu (`octet_length(messages) / 4 + 12000`).

## Lưu trữ tin nhắn

Tin nhắn được lưu dưới dạng JSONB trong PostgreSQL với write-behind cache:

1. **Đọc** — Lần đầu truy cập, load từ DB vào memory cache
2. **Ghi** — Tin nhắn tích lũy trong memory trong suốt một lượt
3. **Flush** — Cuối lượt, tất cả tin nhắn ghi vào DB nguyên tử
4. **Liệt kê** — Liệt kê session luôn đọc từ DB (không phải cache)

Cách này tối thiểu hóa DB write trong khi đảm bảo durability.

## History Pipeline

Trước khi gửi history cho LLM, GoClaw chạy pipeline 3 giai đoạn:

### 1. Giới hạn lượt

Chỉ giữ N lượt user gần nhất (và các tin nhắn assistant/tool liên quan). Các lượt cũ hơn bị loại bỏ để nằm trong context window.

### 2. Prune Context

Kết quả tool có thể lớn. GoClaw bắt đầu cắt bớt các kết quả cũ khi history vượt 70% ngân sách token của nó. **Ngân sách history** là context window trừ đi system prompt và tool schema, số output token tối đa, và `reserveTokensFloor` tùy chọn. Việc cắt bớt sau đó chạy qua hai lượt:

| Điều kiện (mặc định) | Hành động |
|-----------|----------|
| Token history ≥ 0.3 ngân sách history (thường luôn đúng khi đã qua mốc 70%) | **Soft trim**: Kết quả tool vượt quá 6.000 ký tự → giữ 3.000 đầu + 3.000 cuối. Kết quả của `read_image`, `read_document`, `read_audio`, và `read_video` có ngưỡng 8.000 ký tự và giữ 4.000 + 4.000 |
| Vẫn ≥ 0.5 ngân sách history sau soft trim, và tổng các kết quả tool có thể prune đạt ít nhất 50.000 ký tự | **Hard clear**: Thay toàn bộ kết quả tool bằng `[Old tool result content cleared]`. Kết quả media không bao giờ bị xóa |

Nếu `contextPruning.mode` được đặt thành `"cache-ttl"` và provider hỗ trợ prompt caching, việc cắt bớt còn chờ đến khi cache TTL (mặc định `5m`) trôi qua kể từ lần cắt gần nhất. Nếu history vượt toàn bộ ngân sách trước thời điểm đó, GoClaw bỏ qua bước cắt bớt và compact luôn. Đặt mode thành `"off"` để tắt việc cắt bớt.

Tin nhắn được bảo vệ (không bao giờ bị prune): 3 tin nhắn assistant gần nhất. System message và tin nhắn user đầu tiên tạo thành tiền tố ổn định (stable prefix) không bao giờ bị prune.

### 3. Sanitize

Sửa các cặp tool_use/tool_result bị tách vỡ do truncation. LLM kỳ vọng các cặp khớp nhau — tool call mồ côi gây lỗi.

## Kiến trúc Pipeline V3

Mỗi lần chạy agent đều đi qua **pipeline 8 giai đoạn**. Pipeline luôn bật: flag `v3_pipeline_enabled` vẫn được chấp nhận để tương thích ngược nhưng không có tác dụng. Luồng session tương ứng với các giai đoạn sau:

| Giai đoạn | Nội dung |
|-----------|---------|
| **ContextStage** (một lần) | Inject context, resolve workspace per-user, đảm bảo file per-user tồn tại, giới hạn và sanitize history, xây dựng system prompt |
| **ThinkStage** | Lọc tool (PolicyEngine), gọi LLM |
| **PruneStage** | Đếm token history; cắt bớt kết quả tool cũ khi vượt 70% ngân sách history; flush memory và compact nếu history vượt toàn bộ ngân sách |
| **ToolStage** | Thực thi tool call — song song (tối đa 4 cùng lúc) chỉ khi mọi call trong batch là tool read-only đủ điều kiện, nếu không thì chạy lần lượt |
| **ObserveStage** | Xử lý kết quả tool, ghi nhận phản hồi cuối cùng |
| **CheckpointStage** | Lưu các tin nhắn đang chờ mỗi 5 iteration để khôi phục khi crash |
| **FinalizeStage** (một lần) | Sanitize output, phát hiện `NO_REPLY`, flush tin nhắn nguyên tử, cập nhật metadata session, emit run event |

**Memory consolidation trong v3**: PruneStage kích hoạt memory flush **đồng bộ trong vòng lặp iteration** (không chỉ cuối session). Điều này có nghĩa là các lượt chạy dài trích xuất episodic fact trước khi history bị prune, thay vì chờ giai đoạn compaction sau lượt. Việc này diễn ra khi history vượt toàn bộ ngân sách history, ngay trước mid-loop compaction.

Pipeline runner, chứ không phải một giai đoạn, đếm số iteration và kết thúc vòng lặp khi đạt max iteration hoặc bị hủy.

## Auto-Compaction

Cuộc hội thoại dài kích hoạt nén tự động:

**Trigger:** sau một lần chạy, token history ước tính vượt 85% context window của agent (`maxHistoryShare`, mặc định `0.85`). Số lượng tin nhắn không ảnh hưởng.

**Điều gì xảy ra:**

```mermaid
graph LR
    T[Trigger<br/>history vượt 85% ctx] --> MF[Memory Flush<br/>Trích xuất facts → memory]
    MF --> SUM[Summarize<br/>Nén history]
    SUM --> INJ[Inject<br/>Summary thay thế msg cũ]
```

1. **Memory flush** (đồng bộ, timeout 90 giây) — Thông tin quan trọng được trích xuất và lưu vào hệ thống memory
2. **Summarize** (nền, timeout 120 giây) — Tin nhắn cũ được nén thành summary
3. **Inject** — Summary thay thế tin nhắn cũ; 4 tin nhắn cuối (`keepLastMessages`) được giữ nguyên, hoặc nhiều hơn một chút khi cần giữ một tool call đi cùng kết quả của nó

Một per-session lock ngăn nén đồng thời. Nếu lần nén thứ hai kích hoạt trong khi một lần đang chạy, nó sẽ bị bỏ qua.

### Nén giữa vòng lặp (Mid-Loop Compaction)

GoClaw cũng có thể nén history **trong khi agent đang xử lý một lượt dài** nếu history vượt toàn bộ [ngân sách history](#2-prune-context) giữa vòng lặp, ngay cả sau khi các kết quả tool cũ đã được cắt bớt. Nó tóm tắt các tin nhắn cũ hơn và giữ lại 30% cuối (ít nhất `keepLastMessages`). Điều này hoàn toàn trong suốt với agent — nó tiếp tục chạy với history đã được nén.

### Khôi phục khi nén tràn ngân sách (Compaction Overflow Recovery)

Nếu ngân sách context **vẫn bị vượt** sau một lần nén (ví dụ: system prompt và tool schema đã gần lấp đầy context window), GoClaw thực hiện một lượt khôi phục thứ cấp trước khi trả về lỗi. Cơ chế này (được đưa vào từ PR #958) giới hạn tối đa một lần thử lại và chỉ trả về lỗi cho caller khi lượt khôi phục cũng thất bại. Trên thực tế, điều này ngăn lỗi context-overflow cứng đối với các agent có tool schema hoặc system prompt rất lớn.

## Concurrency

| Loại chat | Tối đa đồng thời | Ghi chú |
|-----------|:-----------:|-------|
| DM | 1 | Single-threaded — tin nhắn xếp hàng |
| Group | 3 | Nhiều người dùng có thể nhận phản hồi cùng lúc |

Group session giảm xuống còn 1 lần chạy tại một thời điểm khi session dùng từ 60% context window trở lên.

> **Lưu ý:** Các giới hạn này áp dụng cho tin nhắn từ channel và được cố định trong gateway. Các loại session khác chạy từng tin nhắn một.

### Queue Mode

| Mode | Hành vi |
|------|---------|
| `queue` | FIFO — tin nhắn xử lý theo thứ tự |
| `followup` | Giống `queue`: tin nhắn mới được thêm thành một mục riêng và chạy sau tin nhắn hiện tại |
| `interrupt` | Hủy tác vụ hiện tại, xử lý tin nhắn mới |

Dung lượng queue mặc định là 10. Khi đầy, tin nhắn cũ nhất bị loại bỏ (drop policy: `old`). Cửa sổ debounce mặc định là 800ms — các tin nhắn đến nhanh trong khoảng thời gian này được gộp lại trước khi xử lý.

### User Control

- `/stop` — Hủy tác vụ đang chạy lâu nhất
- `/stopall` — Hủy tất cả tác vụ và xóa queue

## Các vấn đề thường gặp

| Vấn đề | Giải pháp |
|--------|-----------|
| Agent "quên" tin nhắn cũ | History đã được nén; kiểm tra memory để xem facts được trích xuất |
| Phản hồi chậm trong group | Session dài xử lý từng tin nhắn một; dùng `/reset` để bắt đầu session mới |
| Phản hồi trùng | Kiểm tra queue mode; mode `queue` ngăn điều này |

## Tiếp theo

- [Memory System](./memory-system.md) — Memory dài hạn hoạt động như thế nào
- [Tools Overview](/tools-overview) — Tool có sẵn cho agent
- [Multi-Tenancy](/multi-tenancy) — Cách ly session per-user

<!-- goclaw-source: 29457bb3 | cập nhật: 2026-04-25 -->
