# 案例笔记

这一页记录几个适合学习 `claude-tap` 设计的案例。它们的共同点是：问题不在“怎么启动”，而在“真实流量到底长什么样”。

## Claude Code + DeepSeek

DeepSeek 提供 Anthropic-compatible API，Claude Code 可以通过 `ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic` 指向 DeepSeek。

`claude-tap` 的处理方式：

1. 启动前读取当前 `ANTHROPIC_BASE_URL` 作为真实 upstream。
2. 把被启动的 Claude Code 子进程改指向本地 reverse proxy。
3. 本地 proxy 再转发到 DeepSeek upstream。

关键点：

- 默认 Anthropic 流量不被改写。
- 仅当 target 是 DeepSeek Anthropic endpoint 时，才对不兼容的 `metadata.user_id` 做窄范围规范化。
- DeepSeek 的 `/v1/models?limit=1000` 预检可能 404，只要 `/v1/messages` 成功，主流程仍可运行。

参考：

- [`docs/guides/deepseek-claude-code.zh.md`](https://github.com/liaohch3/claude-tap/blob/main/docs/guides/deepseek-claude-code.zh.md)

## Codex OAuth 与 path strip

Codex CLI 有 API key 和 OAuth 两种目标：

- API key：`https://api.openai.com`
- OAuth：`https://chatgpt.com/backend-api/codex`

API key 模式下 `/v1/responses` 应该原样转发到 `api.openai.com/v1/responses`。

OAuth 模式下 target 已经包含 Codex backend，客户端发来的 `/v1/responses` 需要 strip `/v1`，最终转发到 `chatgpt.com/backend-api/codex/responses`。

这个案例的教训是：路径映射不能只在 fake upstream 里自洽，还要匹配真实 upstream 的 URL 规则。

## Codex WebSocket

Codex 可能通过 WebSocket 发送 Responses API 请求。普通 HTTP reverse proxy 如果没有 WebSocket 分支，就会漏掉关键上下文。

`claude-tap` 的处理：

- 检测 `Upgrade: websocket`。
- 建立 upstream WebSocket。
- 双向 relay client/server messages。
- 记录 `request.ws_events` 和 `response.ws_events`。
- 从 WebSocket messages 重建 request body 和 response body。

这样 viewer 才能显示 `instructions`、`input`、`tools`、`previous_response_id`、`output` 和 usage。

## Gemini 为什么默认 forward proxy

Gemini CLI 的 Google OAuth / Code Assist 流量并不只访问一个 base URL，而是可能访问多个 Google endpoint。用 reverse proxy 强行假设单一 upstream 会漏流量。

因此 Gemini 默认使用 forward proxy：

- 给子进程注入 `HTTPS_PROXY`。
- 注入本地 CA。
- 让遵循 proxy env 且信任本地 CA 的 HTTPS upstream 经过本地代理。

viewer 再把 Gemini 的 `systemInstruction`、`contents`、`functionDeclarations`、`functionCall`、`functionResponse` 映射成通用结构。

## Cursor transcript import

Cursor CLI 的网络 payload 可读性不强，raw proxy records 不能直接还原成完整人类可读对话。

`claude-tap` 的做法是双轨记录：

- forward proxy 捕获网络层 raw records。
- 进程退出后读取 Cursor 本地 agent transcript。
- 追加 `cursor-transcript` records，让 viewer 能展示用户输入、assistant 回复和 tool_use。

这说明一个集成不一定只能靠网络层。只要能和真实运行时间对齐，本地 transcript 也可以成为可读证据层。

## Hermes gateway start 改写

Hermes 的 `gateway start` 可能委托给 systemd / launchd，导致真正运行的 daemon 不继承 `HTTPS_PROXY` 和 CA 环境变量。结果就是启动看似成功，但没有任何 trace。

`claude-tap` 会把：

```bash
hermes gateway start
```

改写为：

```bash
hermes gateway run
```

这样 gateway 在前台运行，继承当前进程环境，LLM 请求才能被 forward proxy 捕获。

## Kimi reasoning content

Kimi CLI 的流式响应接近 Chat Completions，thinking/reasoning 可能出现在 `reasoning_content` 里，工具调用可能以 `tool_calls` delta 形式流式出现。

`claude-tap` 的 SSE reassembler 会：

- 累积 `choices[].delta.content` 为 text。
- 累积 `choices[].delta.reasoning_content` 为 thinking。
- 累积 `tool_calls[].function.arguments`。
- 在 JSON 完整后映射成 viewer 可读的 `tool_use` block。

这个案例说明：只保存原始 chunk 不够，还需要 provider-aware reconstruction。
