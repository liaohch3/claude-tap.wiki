# Codex 工作机制：从一份真实 Trace 理解

本文用一份真实 Codex CLI 会话解释 Codex 的工作机制。数据来自本地捕获的一份 trace：`.traces/2026-05-17/trace_213728.jsonl`。这个 trace 共 18 条记录，其中 6 条是模型列表请求，12 条是真正的 `gpt-5.5` Responses 请求。

如果你还没有理解 `claude-tap` 是怎么抓到这些请求的，先看 [[观察机制详解|How-Claude-Code-Is-Observed]]；如果你想对照 Claude Code 的上下文方式，可以看 [[Claude Code 上下文、Agent Loop 与 Prompt Cache|Claude-Code-Context]]。

## 先给一个整体结论

Codex CLI 的工作机制可以概括成一句话：

> 从这份 trace 看，Codex 像一个基于 OpenAI Responses API 的本地 agent runtime。它把系统指令、对话历史、工具 schema、工具调用结果和压缩摘要组织成 typed input items，通过 WebSocket 发给 Responses API；模型返回 text、reasoning、function_call 等 output items，Codex 再在本地执行工具，并把工具结果回填到下一轮请求。

和 Claude Code 的最大差异是：Claude Code 更像是每轮把完整 `system + messages + tools` 发给 `/v1/messages`；Codex 更像是用 OpenAI Responses 的状态机跑一个 thread，每轮请求有 `previous_response_id` 串联服务端状态，同时仍会发送大量 typed input items 作为本轮上下文。

## claude-tap 看到的 Codex 链路

这份 trace 是 Codex OAuth 模式。`claude-tap` 自动探测 `~/.codex/auth.json` 后，把真实上游设为：

```text
https://chatgpt.com/backend-api/codex
```

Codex 客户端仍然以 OpenAI 风格访问本地代理：

```text
/v1/models
/v1/responses
/v1/responses/compact
```

但真实上游不是 `api.openai.com`，所以 `claude-tap` 会把 `/v1` 前缀剥掉：

```text
Codex -> http://127.0.0.1:<port>/v1/responses
claude-tap -> https://chatgpt.com/backend-api/codex/responses
```

项目代码里对应的是 `ClientConfig` 的 Codex 配置：

| 配置项 | Codex 值 | 含义 |
| --- | --- | --- |
| `base_url_env` | `OPENAI_BASE_URL` | reverse proxy 通过这个变量劫持 Codex |
| `base_url_suffix` | `/v1` | 本地 base URL 对 Codex 看起来仍是 OpenAI v1 API |
| `base_url_config_key` | `openai_base_url` | 同时注入 Codex config，避免只读 env 不生效 |
| `strip_path_prefix` | `/v1` | OAuth target 下转发前剥掉 `/v1` |
| target auto-detect | `~/.codex/auth.json` | `auth_mode=chatgpt` 时走 ChatGPT Codex backend |

## 第一步：Codex 先问模型能力

trace 中多次出现：

```text
GET /v1/models?client_version=0.130.0
```

模型列表不是一次真正的 agent turn，但它很重要。它告诉客户端每个模型支持什么能力。本次 trace 中 `gpt-5.5` 的元信息显示：

| 能力 | trace 中的值 |
| --- | --- |
| `context_window` | 272000 |
| `prefer_websockets` | true |
| `supports_parallel_tool_calls` | true |
| `supports_search_tool` | true |
| 默认 reasoning | `medium` |
| 可选 reasoning | `low`, `medium`, `high`, `xhigh` |

所以后面的真正 agent 请求走 WebSocket，不是普通 HTTP SSE。

## 第二步：真正工作请求是 WebSocket Responses

本次 trace 里的真实模型请求是：

```text
WEBSOCKET /v1/responses
```

response status 是 `101`，表示协议升级成功。请求 header 里有一个关键标记：

```text
openai-beta: responses_websockets=2026-02-06
```

`claude-tap` 在 WebSocket 场景下不会只记录一条 HTTP body，因为 WebSocket 是双向消息流。它会：

1. 记录客户端发给上游的 WS messages。
2. 记录上游返回给客户端的 WS events。
3. 从客户端消息重建 `request.body`。
4. 从服务端 events 重建 `response.body`。

例如 Turn 4 的一条 WebSocket 请求包含 12,781 个 `ws_events`，但 viewer 里你看到的是重建后的 Responses body：`instructions`、`input`、`tools`、`output`、`usage` 等字段。

## 一次 Codex 请求里模型看到了什么

以 Turn 4 为例，请求体的核心字段是：

```json
{
  "type": "response.create",
  "model": "gpt-5.5",
  "instructions": "...",
  "input": [...],
  "tools": [...],
  "previous_response_id": "resp_...",
  "prompt_cache_key": "019e2c5d-...",
  "reasoning": {"effort": "xhigh"},
  "text": {"verbosity": "low"},
  "tool_choice": "auto",
  "parallel_tool_calls": true,
  "include": ["reasoning.encrypted_content"],
  "stream": true,
  "store": false
}
```

字段可以分成五类：

| 字段 | 作用 |
| --- | --- |
| `instructions` | Codex 的系统级行为规则，本次 trace 每轮都是 21,335 字符 |
| `input` | 真实上下文：用户消息、工具调用、工具结果、reasoning、compaction 等 |
| `tools` | 本地可执行工具和内置工具 schema |
| `previous_response_id` | 把当前请求接到上一轮 Responses 状态 |
| `reasoning` / `text` / `tool_choice` | 控制模型推理强度、输出风格、工具选择 |

## Codex 的 input 不是普通 messages

Claude Code 的上下文主体叫 `messages`，是 user/assistant 的线性对话。Codex 的上下文主体叫 `input`，是 typed item list。

本次 trace 中出现过这些 input item 类型：

| item type | 含义 |
| --- | --- |
| `message` | 用户、开发者、assistant 的自然语言消息 |
| `function_call` | 上一轮模型要求执行的普通工具调用 |
| `function_call_output` | 本地工具执行结果 |
| `custom_tool_call` | 自定义/自由格式工具调用，例如 patch 类工具 |
| `custom_tool_call_output` | 自定义工具结果 |
| `reasoning` | 可回填的推理相关状态 |
| `tool_search_call` / `tool_search_output` | 延迟加载工具发现过程 |
| `compaction` | 历史压缩后的上下文锚点 |

这说明 Codex 的"对话历史"不是简单聊天记录，而是一个 agent event log。模型看到的不只是人说了什么，还包括工具调用链、工具输出、压缩摘要和部分推理状态。

## Tools：每轮都带工具 schema

Turn 4 开始，每个真实请求都带 20 个工具 schema。工具列表包括：

```text
exec_command
write_stdin
list_mcp_resources
list_mcp_resource_templates
read_mcp_resource
update_plan
get_goal
create_goal
update_goal
request_user_input
tool_search
apply_patch
web_search
image_generation
view_image
spawn_agent
send_input
resume_agent
wait_agent
close_agent
```

这里有三类工具：

| 类型 | 例子 | 说明 |
| --- | --- | --- |
| 普通 function tool | `exec_command`, `write_stdin`, `view_image` | JSON 参数，模型返回 `function_call` |
| custom/freeform tool | `apply_patch` | 不是普通 JSON 参数，适合补丁文本 |
| 延迟/内置工具 | `tool_search`, `web_search`, `image_generation` | trace 里是特殊 tool type，不一定有普通 `name` 字段 |

`parallel_tool_calls=true` 很关键。它解释了为什么一轮 response 里可以同时出现多个 `exec_command`。比如 Turn 4 同时检查两个仓库状态、访问线上 health、运行 lint；Codex 不是一条命令一轮，而是能批量提出工具调用。

## 工具调用如何形成下一轮上下文

Codex 的工具循环是：

1. 模型在 `response.body.output` 里返回 `function_call`。
2. Codex CLI 在本地执行工具。
3. 下一轮请求的 `input` 里追加 `function_call_output`。
4. 模型基于工具结果继续决策。

Turn 4 的 response output 就有这些类型：

```text
reasoning
message
function_call
function_call
function_call
function_call
```

这表示模型先形成推理状态，给用户一段可见消息，然后并行发起 4 个工具调用。下一轮请求的 `input` 会包含这些调用的结果。

所以看 Codex trace 时，不要只看 assistant text。真正的工作往往发生在 `function_call` 和下一轮的 `function_call_output` 之间。

## previous_response_id：Codex 的状态链

从 Turn 4 开始，请求里有：

```text
previous_response_id: resp_...
```

这表示 Codex 使用 Responses API 的服务端状态链。每一轮 response 都有新的 `id`，下一轮把它作为 `previous_response_id` 传回去。

可以把它理解成：

```text
resp A -> request(previous_response_id=A) -> resp B
resp B -> request(previous_response_id=B) -> resp C
```

这和单纯把所有 messages 重新发一遍不同。Codex 一方面通过 `previous_response_id` 串联服务端状态，另一方面仍然在 `input` 里发送必要的本地上下文和工具事件。两者同时存在。

## Compact：上下文太大时会压缩

本次 trace 最明显的分界点是 Turn 12：

```text
POST /v1/responses/compact
```

这一轮不是普通 agent 行为，而是上下文压缩。它的 response output 类型包括：

```text
compaction_summary
message
```

压缩前后规模变化很明显：

| Turn | path | input items | input tokens | cached tokens | output tokens |
| --- | --- | ---: | ---: | ---: | ---: |
| 10 | `/v1/responses` | 678 | 217,946 | 167,296 | 942 |
| 12 | `/v1/responses/compact` | 703 | 246,935 | 24,960 | 2,496 |
| 13 | `/v1/responses` | 133 | 79,892 | 79,232 | 49 |

这说明 Codex 会在上下文接近过大时主动生成 compact summary。压缩后，`input` item 数从 703 降到 133，但并不是"忘掉全部历史"，而是把历史折叠成更短的摘要和必要的状态。

理解 compact 很重要：如果你在 trace 中看到模型突然"记得少了"或上下文结构大幅变化，先找 `/v1/responses/compact`。

## Token 和 cache：大上下文不等于每轮全量重算

本次 trace 的 12 次 `gpt-5.5` 请求合计：

| 指标 | 数值 |
| --- | ---: |
| input tokens | 1,722,653 |
| cached input tokens | 1,404,672 |
| output tokens | 7,950 |
| reasoning tokens | 3,030 |
| total tokens | 1,730,603 |

看单轮更直观：

| Turn | input tokens | cached tokens | output tokens | 解读 |
| --- | ---: | ---: | ---: | --- |
| 4 | 159,377 | 158,080 | 850 | 大部分上下文命中 cache |
| 8 | 194,070 | 193,408 | 47 | 几乎全是 cache read |
| 9 | 220,088 | 219,008 | 470 | 继续高 cache 命中 |
| 12 | 246,935 | 24,960 | 2,496 | compact 请求，cache 结构变化 |
| 13 | 79,892 | 79,232 | 49 | compact 后上下文明显变小 |

所以看到 `input_tokens` 很大时，不要马上理解为"本轮成本线性暴涨"。要同时看 `input_tokens_details.cached_tokens`。Codex 会通过 prompt cache 和 previous response 状态减少重复上下文的实际开销。

## 如何用这份 trace 理解 Codex 行为

读 Codex trace 可以按这个顺序：

1. 看 `/v1/models`，确认模型能力：是否 prefer WebSocket、context window 多大、是否支持 parallel tools。
2. 看第一条 `/v1/responses`，确认 `instructions`、`tools`、`reasoning.effort`、`text.verbosity`。
3. 看 `input` 类型分布，判断上下文是普通消息为主，还是工具结果/压缩摘要为主。
4. 看 `response.body.output`，区分自然语言回复、reasoning、function_call。
5. 找下一轮 `function_call_output`，确认工具结果是否回填。
6. 看 `previous_response_id`，确认请求是否接在同一条 Responses 状态链上。
7. 找 `/v1/responses/compact`，判断上下文是否被压缩过。
8. 看 `usage.cached_tokens`，判断大上下文是否主要来自 cache。

## 和 Claude Code 的关键差异

| 维度 | Claude Code | Codex CLI |
| --- | --- | --- |
| API | Anthropic Messages API | OpenAI Responses API |
| 主请求 | `/v1/messages` | `/v1/responses` |
| 常见传输 | HTTP/SSE | OAuth 模式下偏 WebSocket |
| 上下文主体 | `system` + `messages` | `instructions` + typed `input` |
| 状态连接 | 主要靠 messages 全量回填 | `previous_response_id` + input items |
| 工具调用 | `tool_use` / `tool_result` | `function_call` / `function_call_output` |
| 压缩 | Claude Code trace 中不一定出现自动裁剪 | Codex 有 `/v1/responses/compact` |
| trace 阅读重点 | messages 增长、tool_result 回填 | input item 类型、response id 链、compact |

## 小结

理解 Codex 不要把它当成"普通聊天客户端"。它更像一个本地 agent runtime：

1. 先读取模型能力，决定 WebSocket、parallel tools、reasoning 等运行方式。
2. 用 `instructions` 固定行为规则，用 typed `input` 表达完整 agent event log。
3. 通过 `tools` 暴露本地能力，模型返回 `function_call`，客户端执行后回填 `function_call_output`。
4. 通过 `previous_response_id` 串联 Responses 状态，而不是只靠聊天 messages。
5. 上下文变大后用 `/v1/responses/compact` 折叠历史。
6. token 成本要结合 `cached_tokens` 看，不能只看 input token 总数。

这就是 `claude-tap` 对 Codex trace 的价值：它把 Codex 内部的 Responses 状态机、WebSocket events、工具事件和 compact 行为还原成可读结构，让你能从"Codex 做了什么"追溯到"模型当时看到了什么"。
