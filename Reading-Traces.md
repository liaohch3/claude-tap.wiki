# 如何阅读一份 Trace

`claude-tap` 的核心产物是 JSONL trace 和 HTML viewer。JSONL 适合程序处理，HTML viewer 适合人工阅读。理解一份 trace 的关键，是把它看成“模型请求历史”，而不是普通日志。

## JSONL 的基本结构

每一行是一条请求记录，通常对应一次 HTTP 请求、一次 SSE 请求，或者一次 WebSocket 会话。

常见字段：

| 字段 | 含义 |
| --- | --- |
| `timestamp` | 记录时间 |
| `request_id` | 本条请求 ID |
| `turn` | 捕获顺序 |
| `duration_ms` | 请求耗时 |
| `transport` | 可选，常见为 `websocket` 或 `cursor-transcript` |
| `upstream_base_url` | 真实上游 |
| `request.method` | HTTP method 或 `WEBSOCKET` |
| `request.path` | 请求路径 |
| `request.headers` | 已过滤和脱敏的 header |
| `request.body` | 模型请求体 |
| `response.status` | 响应状态码 |
| `response.body` | 重组后的响应体 |
| `response.sse_events` | SSE 原始事件 |
| `response.ws_events` | WebSocket 原始事件 |

## Viewer 里先看什么

### 1. Sidebar

先看侧边栏的 model、path、status、token 和 tool 标记。它能快速告诉你：

- 有没有真实模型请求。
- 是否全是 `/models` 或健康检查。
- 哪些请求失败。
- 哪些请求调用了工具。
- token 是否异常偏大。

### 2. Request Context

Request Context 是最重要的区域。它告诉你模型本轮实际看到了什么：

- system / instructions
- messages / input / contents
- tools / functionDeclarations
- prompt cache key
- previous response id

如果这里没有出现你以为已经传给模型的信息，后面的行为就不用猜了。

### 3. Response

Response 区域看模型做了什么：

- 直接输出文本。
- 输出 thinking / reasoning。
- 触发 tool_use / function_call。
- 返回错误。
- usage 是否正常。

### 4. Diff

Diff 适合比较相邻请求：

- 新增了哪些 messages。
- 工具结果有没有回填。
- system prompt 是否变化。
- tools schema 是否变化。
- OpenAI Responses 的 `previous_response_id` 是否连接了前一轮。

## 常见诊断模式

### Trace 只有一两条记录

可能原因：

- 客户端实际 LLM 请求绕过了代理。
- reverse proxy 模式下客户端改用了 WebSocket 或其他 transport。
- 多 endpoint 客户端需要 forward proxy。
- agent 没有真正发起模型调用。

排查方向：看 support matrix 里该客户端默认 proxy mode，确认是否应该使用 forward。

### Token 很大

先不要直接归因于用户输入。按顺序看：

1. System Prompt 是否很长。
2. Tools schema 是否很大。
3. Messages 是否包含大量历史。
4. Tool result 是否回填了大量文件内容或命令输出。
5. 是否有 cache read，说明重复上下文被缓存命中。

### 工具没有被调用

检查：

- `request.body.tools` 是否存在。
- tool schema 的名称和描述是否正常。
- 模型响应里是否有 `tool_use` / `function_call`。
- 客户端是否执行了工具。
- 下一条请求是否有 `tool_result` / call output。

### Viewer 显示 request context only

这通常说明没有捕获到可重建的 response output。可能是：

- 请求只是预检或上下文预取。
- OpenAI Responses 使用 `previous_response_id`，真实上下文在服务端状态或前一帧里。
- WebSocket 事件里没有完整 terminal output。
- provider 返回格式尚未被 viewer normalization 支持。

## 阅读建议

读 trace 时不要只看最后一轮。好的路径是：

1. 从第一条真实 LLM 请求开始。
2. 找到用户输入进入的位置。
3. 找到第一次工具调用。
4. 找到工具结果回填的下一条请求。
5. 用 diff 验证上下文增长。
6. 最后看 token 和 cache。

这样才能把 agent 的”行为结果”还原成”上下文因果链”。

## 延伸阅读

如果你想深入理解 trace 里看到的 system-reminder 注入、tool_use 循环、上下文压缩、子代理折叠等行为背后的机制，推荐阅读：

➡️ **[[Claude Code 工作机制（9 篇系列）|Claude-Code-Context-Index]]**
