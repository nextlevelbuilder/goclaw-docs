> 翻译自 [English version](/provider-dashscope)

# DashScope（阿里通义千问）

通过 DashScope OpenAI 兼容 API 将 GoClaw 连接到阿里巴巴的 Qwen 模型。

## 概述

DashScope 是阿里巴巴的模型服务平台，提供 Qwen 系列模型。GoClaw 使用专用的 `DashScopeProvider`，在标准 OpenAI 兼容层之上增加了一个关键的变通处理：**DashScope 不支持工具调用与流式传输同时进行**。当 agent 使用工具时，GoClaw 自动回退到非流式请求，然后为调用方合成流式回调——无需任何代码改动，agent 即可正常工作。

DashScope 还通过 `thinking_level` 支持扩展思考，GoClaw 将其映射到 DashScope 特有的 `enable_thinking` 和 `thinking_budget` 参数。

> **注意：** `dashscope` 与 `bailian` 是不同的 provider 类型。阿里云的百炼（Bailian）Coding 端点（`https://coding-intl.dashscope.aliyuncs.com/v1`，默认 `qwen3.5-plus`）是一个独立的 OpenAI 兼容 provider，具有硬编码目录且**无**思考注入。如果你需要 Coding 端点或 `qwen3.7-plus` 等模型，请参阅 [Bailian](/provider-bailian)。

## 配置

在 `config.json` 中选择该 provider：

```json
{
  "agents": {
    "defaults": {
      "provider": "dashscope",
      "model": "qwen3-max"
    }
  }
}
```

将 key 存储在 `.env.local` 中：

```bash
export GOCLAW_DASHSCOPE_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxx
```

GoClaw 在启动时读取此变量；`config.json` 中的 `$VAR` 引用不会被展开。

默认 API base 为 `https://dashscope-intl.aliyuncs.com/compatible-mode/v1`（国际端点）。若需访问中国区，将 `api_base` 设为 `https://dashscope.aliyuncs.com/compatible-mode/v1`。

## 模型

| 模型 | 备注 |
|---|---|
| `qwen3-max` | 最高精度（默认） |
| `qwen3-plus` | 性能与成本均衡 |
| `qwen3-turbo` | 最快的 Qwen3 模型 |
| `qwen3-235b-a22b` | 开放权重，MoE 架构 |
| `qwq-32b` | 推理模型；GoClaw 不向其发送思考参数 |
| `qwen3.5-max` | Qwen 3.5 系列，能力最强 |
| `qwen3.5-plus` | Qwen 3.5 系列，均衡 |
| `qwen3.5-turbo` | Qwen 3.5 系列，最快 |

## 每模型思考保护

GoClaw 使用简化的每模型保护来决定是否发送 `enable_thinking` 和 `thinking_budget` 参数。只有实际支持扩展思考的模型才会接收这些参数——其他模型会静默忽略 `thinking_level` 设置。在 v3 中，此逻辑已简化（之前存在冗余检查，可能导致某些模型名称的错误行为）。

**支持思考的模型：** `qwen3.5-plus`、`qwen3.5-turbo`、`qwen3-max`（默认）、`qwen3-235b-a22b`、`qwen3-32b`、`qwen3-14b` 和 `qwen3-8b`。

## 思考（扩展推理）

对于支持扩展思考的模型（如 `qwen3-max`），在控制台中或通过 `PUT /v1/agents/{id}` 为 agent 设置 `thinking_level`：

```json
{
  "provider": "dashscope",
  "model": "qwen3-max",
  "thinking_level": "medium"
}
```

GoClaw 将 `thinking_level` 映射到 DashScope 的 `thinking_budget`：

| 级别 | 预算（tokens） |
|---|---|
| `low` | 4,096 |
| `medium` | 16,384（默认） |
| `high` | 32,768 |

## 示例

**使用国际端点的最简配置：**

```json
{
  "agents": {
    "defaults": {
      "provider": "dashscope",
      "model": "qwen3-max",
      "max_tokens": 8192
    }
  }
}
```

**中国区端点：**

```json
{
  "providers": {
    "dashscope": {
      "api_key": "sk-...",
      "api_base": "https://dashscope.aliyuncs.com/compatible-mode/v1"
    }
  }
}
```

## 常见问题

| 问题 | 原因 | 解决方案 |
|---|---|---|
| `401 Unauthorized` | API key 无效 | 在 `.env.local` 中验证 `GOCLAW_DASHSCOPE_API_KEY` |
| 工具调用响应慢 | 工具禁用流式传输；GoClaw 使用非流式回退 | 预期行为——DashScope 限制；响应仍会送达 |
| 思考内容缺失 | 模型不支持思考 | 使用 `qwen3-max` 或上文列表中的其他模型 |
| 请求 `404` | 端点区域错误 | 根据需要将 `api_base` 设为中国区或国际端点 |

## 下一步

- [Claude CLI](/provider-claude-cli) — 调用 Claude Code CLI 二进制文件的独特 provider
- [自定义 Provider](/provider-custom) — 连接任意 OpenAI 兼容 API
- [Bailian](/provider-bailian) — 阿里云百炼 Coding 端点（与 DashScope 分离）

<!-- goclaw-source: fabe86b3 | updated: 2026-06-29 -->
