# Extended Thinking

> Let your agent "think out loud" before answering — better results on complex tasks, at the cost of extra tokens and latency.

## Overview

Extended thinking lets a supported LLM reason through a problem before producing its final reply. The model generates internal reasoning tokens that are not part of the visible response but improve the quality of complex analysis, multi-step planning, and decision-making.

GoClaw supports extended thinking across four provider families — Anthropic, OpenAI-compatible, DashScope (Alibaba Qwen), and Codex (OpenAI ChatGPT OAuth, Responses API) — through a single unified `thinking_level` setting per agent.

---

## Configuration

Set the top-level `thinking_level` field on an agent, in the dashboard or with `PUT /v1/agents/{id}` (it is not a `config.json` key):

| Level | Behavior |
|-------|----------|
| `off` | Thinking disabled (default) |
| `low` | Minimal thinking — fast, light reasoning |
| `medium` | Moderate thinking — balanced quality and cost |
| `high` | Maximum thinking — deep reasoning for hard tasks |

This is configured per-agent and applies to all users of that agent.

---

## Provider Mapping

Each provider translates `thinking_level` differently:

```mermaid
flowchart TD
    CONFIG["Agent config:\nthinking_level = medium"] --> CHECK{"Provider supports\nthinking?"}
    CHECK -->|No| SKIP["Send request\nwithout thinking"]
    CHECK -->|Yes| MAP{"Provider type?"}

    MAP -->|Anthropic| ANTH["budget_tokens: 10,000\nHeader: anthropic-beta\nStrip temperature"]
    MAP -->|OpenAI-compat| OAI["reasoning_effort: medium\n(GPT-5, o-series)"]
    MAP -->|DashScope| DASH["enable_thinking: true\nbudget: 16,384\n⚠ No streaming when tools present"]

    ANTH --> SEND["Send to LLM"]
    OAI --> SEND
    DASH --> SEND
```

### Anthropic

| Level | Budget tokens |
|-------|:---:|
| `low` | 4,096 |
| `medium` | 10,000 |
| `high` | 32,000 |

When thinking is active, GoClaw:

- Adds `thinking: { type: "enabled", budget_tokens: N }` to the request body
- Sets the `anthropic-beta: interleaved-thinking-2025-05-14` header
- **Strips the `temperature` parameter** — Anthropic rejects thinking requests that include temperature
- Auto-adjusts `max_tokens` to `budget_tokens + 8,192` to accommodate thinking overhead

> **Sampling params on Claude 4.6+:** For Claude Opus/Sonnet 4.6+ and Opus 4.7+, GoClaw omits `temperature` (and `top_p`/`top_k`) from **every** request — independent of thinking. These models return `HTTP 400` if sampling params are included. This is broader than the thinking-only strip above. See the [Anthropic provider](/provider-anthropic) page.

### OpenAI-Compatible (OpenAI, Groq, DeepSeek, etc.)

For GPT-5 and o-series models, GoClaw maps `thinking_level` directly to `reasoning_effort`:

- `low` → `reasoning_effort: "low"`
- `medium` → `reasoning_effort: "medium"`
- `high` → `reasoning_effort: "high"`

For Gemini models, `low` and `high` pass through and `medium` is sent as `high`. For other OpenAI-compatible models (DeepSeek, Groq, Mistral, xAI, etc.), GoClaw does not send `reasoning_effort`, so `low`, `medium`, and `high` behave the same. For `deepseek-reasoner` and Kimi models, any level other than `off` keeps the model's reasoning; with `off`, GoClaw drops it.

Reasoning content arrives in `reasoning_content` during streaming. For GPT-5, o-series, DeepSeek, and Kimi models, GoClaw sends captured reasoning back as `reasoning_content` on assistant messages in later requests.

> **Kimi Coding (`kimi_coding`):** Kimi is OpenAI-compatible but has **server-side thinking on by default** for `kimi-k2-turbo-preview`. As a result, assistant tool-call messages replayed in history **must carry** a `reasoning_content` field — GoClaw auto-emits an empty string when none was captured, otherwise upstream returns `HTTP 400`. See the [Kimi Coding](/provider-kimi) page.

> **Bailian Coding (`bailian`):** Bailian is a separate OpenAI-compatible Coding endpoint. Its hardcoded catalog includes `qwen3.7-plus` (advertised with Deep Thinking and Visual Understanding), but the DashScope `enable_thinking`/`thinking_budget` injection path described below does **not** apply to Bailian — it is treated as a plain OpenAI-compatible provider. See [Bailian](/provider-bailian).

### DashScope (Alibaba Qwen)

| Level | Budget tokens |
|-------|:---:|
| `low` | 4,096 |
| `medium` | 16,384 |
| `high` | 32,768 |

Thinking is enabled via `enable_thinking: true` plus a `thinking_budget` parameter.

**Per-model guard**: GoClaw checks whether the resolved model is in the supported thinking model list before sending `enable_thinking`. If the model does not support thinking (e.g., an older Qwen2 variant), the parameters are silently omitted and a debug log is emitted. This guard means `thinking_level` on a DashScope agent is safe to set even if you later switch to a non-thinking Qwen model.

**Important limitation**: DashScope cannot stream responses when tools are present — this is a provider-level constraint independent of thinking. Whenever an agent has tools defined, GoClaw automatically falls back to non-streaming mode (single `Chat()` call) and synthesizes chunk callbacks so the event flow remains consistent for clients.

---

## Streaming

When thinking is active, reasoning content streams alongside the regular reply content. Clients receive both separately:

```mermaid
flowchart TD
    LLM["LLM generates response"] --> THINK["Thinking tokens\n(internal reasoning)"]
    THINK --> CONTENT["Content tokens\n(final response)"]

    THINK -->|Stream| CT["StreamChunk\nThinking: 'reasoning text...'"]
    CONTENT -->|Stream| CC["StreamChunk\nContent: 'response text...'"]

    CT --> CLIENT["Client receives\nthinking + content separately"]
    CC --> CLIENT
```

| Provider | Thinking event | Content event |
|----------|---------------|---------------|
| Anthropic | `thinking_delta` in content blocks | `text_delta` in content blocks |
| OpenAI-compat | `reasoning_content` in delta | `content` in delta |
| DashScope | No streaming with tools (falls back to non-streaming) | Same |
| Codex | `OutputTokensDetails.ReasoningTokens` tracked | Standard content |

For Anthropic, thinking tokens are estimated as `character_count / 4`. OpenAI-compatible and Codex providers use the reasoning token count that the API returns.

> **Channel delivery is separate from provider streaming.** Whether a provider streams reasoning is one decision; whether a chat channel (e.g. Telegram) shows that reasoning to end users is another. Telegram exposes a `reasoning_delivery` setting for this — see the channel documentation for its modes.

---

## Tool Loop Handling

When an agent uses tools, thinking must survive across multiple turns. GoClaw handles this automatically — but the mechanics differ by provider.

```mermaid
flowchart TD
    T1["Turn 1: LLM thinks + calls tool"] --> PRESERVE["Preserve thinking blocks\nin raw assistant content"]
    PRESERVE --> TOOL["Tool executes,\nresult appended to history"]
    TOOL --> T2["Turn 2: LLM receives history\nincluding preserved thinking blocks"]
    T2 --> CONTINUE["LLM continues reasoning\nwith full context"]
```

**Anthropic**: Thinking blocks include cryptographic `signature` fields that must be echoed back exactly in subsequent turns. GoClaw accumulates raw content blocks during streaming (including `thinking` type blocks) and re-sends them on the next turn. Dropping or modifying these blocks causes the API to reject the request or produce degraded responses.

**OpenAI-compatible**: For GPT-5, o-series, DeepSeek, and Kimi models, GoClaw echoes captured reasoning back as `reasoning_content` on the assistant messages in history. Other models get no passback, because many hosts reject the extra field.

---

## Limitations

| Provider | Limitation |
|----------|-----------|
| DashScope | Cannot stream when tools are present (provider-level, not thinking-specific) — falls back to non-streaming |
| Anthropic | `temperature` is stripped when thinking is enabled |
| All | Thinking tokens count against the context window budget |
| All | Thinking increases latency and cost proportional to the budget level |

---

## Examples

**Enable medium thinking on an Anthropic agent:**

```json
{
  "agent_key": "analyst",
  "provider": "anthropic",
  "model": "claude-opus-4-5",
  "thinking_level": "medium"
}
```

At `medium`, Anthropic gets `budget_tokens: 10,000`. The agent's visible reply is unchanged — thinking happens internally.

**High thinking for a complex research agent:**

```json
{
  "agent_key": "researcher",
  "provider": "anthropic",
  "model": "claude-opus-4-5",
  "thinking_level": "high"
}
```

This sets `budget_tokens: 32,000`. Use this for tasks that require deep multi-step analysis. Expect higher latency and token cost.

**OpenAI o-series agent with low reasoning:**

```json
{
  "agent_key": "quick-reviewer",
  "provider": "openai",
  "model": "o4-mini",
  "thinking_level": "low"
}
```

Maps to `reasoning_effort: "low"` on the OpenAI API.

---

## Common Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| `temperature` stripped unexpectedly | Anthropic thinking enabled | Expected behavior — Anthropic requires no temperature with thinking |
| DashScope agent slow with tools | Streaming always disabled when tools present | Expected — DashScope provider limitation; reduce tool count if latency matters |
| High context usage | Thinking tokens fill the window | Use `low` or `medium` level; monitor context % in logs |
| No visible thinking output | Thinking is internal by default | Reasoning chunks stream separately; check client WebSocket events |
| Thinking has no effect | Provider or model doesn't support thinking | Check provider type — only Anthropic, OpenAI-compat, DashScope, and Codex are supported, and OpenAI-compat sends an effort level only for GPT-5, o-series, and Gemini models |

---

## What's Next

- [Agents Overview](/agents-explained) — per-agent configuration reference
- [Hooks & Quality Gates](/hooks-quality-gates) — validate agent outputs after reasoning

<!-- goclaw-source: fabe86b3 | updated: 2026-06-28 -->
