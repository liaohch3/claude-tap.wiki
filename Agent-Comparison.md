# 当前支持 Agent 横向对比

`claude-tap` 目前支持 Claude Code、Codex CLI、Gemini CLI、Kimi CLI、OpenCode、Pi、Hermes Agent、Cursor CLI、Qoder CLI 和 Antigravity CLI。真正的差异不在“能不能启动”，而在认证方式、上游 target、传输方式、上下文 schema 和是否能可靠改写 base URL。

## 总览表

| Agent | 默认代理模式 | API / 上下文风格 | 典型认证 | 传输 | 集成重点 |
| --- | --- | --- | --- | --- | --- |
| Claude Code | reverse | Anthropic Messages | Anthropic API key 或 Claude-compatible gateway | HTTP/SSE | 原生支持 `ANTHROPIC_BASE_URL` |
| Codex CLI | reverse | OpenAI Responses | `OPENAI_API_KEY` 或 `codex login` OAuth | HTTP/SSE + WebSocket | OAuth target 和 `/v1` path strip |
| Gemini CLI | forward | Gemini contents / functionDeclarations | Google OAuth / Code Assist | HTTP/SSE | 多 Google endpoint，forward 更稳 |
| Kimi CLI | reverse | Chat Completions | Kimi CLI auth/config | HTTP/SSE | reasoning / thinking 与 tool calls 映射 |
| OpenCode | forward | 多 provider | `opencode providers` | HTTP/SSE | provider 不固定，forward 捕获所有 upstream |
| Pi | forward | 多 provider，含 OpenAI Responses | Pi `/login` 或 auth file | HTTP/SSE + WebSocket | model registry 与 OAuth provider |
| Hermes Agent | forward | 多 provider Python agent | `~/.hermes/` provider 配置 | HTTP/SSE | `httpx` / `requests` 原生支持 proxy env |
| Cursor CLI / IDE | transcript（不走代理） | 本地 `agent-transcripts` JSONL | `cursor-agent login` 或 Cursor IDE | 本地 JSONL（`cursor-transcript`） | 一条对话 JSONL 对应一个 tap session；无账单级 Token |
| Qoder CLI | forward | Qoder endpoints | login / PAT / job token | HTTP/SSE | 多 Qoder endpoint，无稳定单一 base URL |
| Antigravity CLI | forward | Gemini / Code Assist `contents` + `functionDeclarations` | Antigravity / Google OAuth | HTTP/SSE | `HTTPS_PROXY` 捕获外围流量，`CLOUD_CODE_URL` bridge 捕获模型流量 |

## Claude Code

Claude Code 是最自然的 reverse proxy 场景：它支持 `ANTHROPIC_BASE_URL`，`claude-tap` 可以把 Claude Code 指向本地代理，再由代理转发到真实 Anthropic API 或 DeepSeek / GLM 等 Anthropic-compatible gateway。

重点看：

- `/v1/messages`
- `system`
- `messages`
- `tools`
- `tool_use`
- `tool_result`
- `usage.cache_read_input_tokens`

## Codex CLI

Codex CLI 有两种常见认证路径：

- API key：上游是 `https://api.openai.com`
- ChatGPT OAuth：上游是 `https://chatgpt.com/backend-api/codex`

OAuth 模式下请求路径需要特殊处理：客户端可能发 `/v1/responses`，但上游 target 已经是 Codex backend，因此需要 strip `/v1`。这通过 `strip_path_prefix="/v1"` 配合 `strip_path_prefix_unless_target_contains=("api.openai.com",)` 实现——当 target 是 `api.openai.com` 时不剥除（保持 `/v1/responses`），其余情况（如 OAuth backend）才剥除。

Codex 还可能使用 WebSocket。`claude-tap` 会记录 `ws_events`，并尝试重建 request body 和 response body，让 viewer 能看到 `instructions`、`input`、`tools`、`output` 和 usage。

## Gemini CLI

Gemini CLI 的 Google OAuth / Code Assist 流量会访问多个 Google endpoint。它不适合假设一个固定 base URL，所以默认使用 forward proxy。

Gemini 的上下文结构和 Anthropic / OpenAI 不同：

- system：`systemInstruction`
- messages：`contents`
- tools：`functionDeclarations`
- tool call：`functionCall`
- tool result：`functionResponse`
- token usage：`usageMetadata`

viewer 会把这些映射成通用 messages、tools 和 response output。

## Kimi CLI

Kimi CLI 默认通过 `KIMI_BASE_URL` 走 reverse proxy。它的主要形态接近 Chat Completions：

- request: `messages`
- response stream: `choices[].delta`
- reasoning: `reasoning_content`
- tools: `tool_calls`
- usage: `prompt_tokens` / `completion_tokens` / `cached_tokens`

`claude-tap` 会把 reasoning 映射成 viewer 里的 thinking block，把 tool calls 映射成 tool_use block。

## OpenCode

OpenCode 是多 provider 终端 AI 助手。因为 provider 可能是 OpenAI、Anthropic、OpenRouter 或其他服务，默认 forward proxy 更稳：只要子进程流量走 `HTTPS_PROXY`，不需要知道具体 provider env var。

reverse 模式仍可用于单一 Anthropic provider 的场景，但不是默认推荐。

## Pi

Pi 是多 provider coding agent，可以使用 OpenAI Codex OAuth provider，也可以通过模型注册表接自定义 provider。默认 forward proxy 可以捕获 OAuth 和自定义 upstream。

Pi 可能产生 HTTP/SSE 和 WebSocket trace。观察时重点看：

- 当前 model provider。
- 请求是否进入 OpenAI Responses 风格。
- WebSocket 事件是否被重建成可读 response。

## Hermes Agent

Hermes Agent 是 Python 多 provider agent。它使用的 `httpx` / `requests` 默认能识别 `HTTPS_PROXY`，所以 forward proxy 是自然默认。

特别点：`hermes gateway start` 可能委托给 systemd / launchd 变成守护进程，子进程不会继承 `claude-tap` 注入的 proxy / CA env。`claude-tap` 会把它改写成 `gateway run`，让 gateway 在前台运行并被捕获。

## Cursor CLI / IDE

Cursor 不走 reverse / forward 代理。`claude-tap --tap-client cursor` 拉起 `cursor-agent`，同时轮询本机

`~/.cursor/projects/*/agent-transcripts/*.jsonl`

把新步骤写成 `cursor-transcript` 记录推进 Dashboard。`--tap-no-launch` 只监听 IDE，不拉 CLI。

观察重点：

- 一条 Cursor 对话 JSONL 对应一个独立 tap session
- viewer 能看到 user / assistant / `tool_use`；Tools 目录由实际出现过的调用反推
- 模型名、上下文占用、System prompt 在本机 Cursor 状态里能解析到才会带上
- 本地 transcript 没有账单级 Token（input / output / cache）

## Qoder CLI

Qoder CLI 会访问多个 Qoder 服务端点，没有可靠的单一 base URL override，因此默认 forward proxy。认证可以来自浏览器登录、`QODER_PERSONAL_ACCESS_TOKEN` 或 `QODER_JOB_TOKEN`。

观察重点：

- 请求是否经过 forward proxy。
- 敏感 Qoder/Cosy header 是否已脱敏。
- trace 是否包含实际 agent 请求，而不只是启动或健康检查。

## Antigravity CLI

Antigravity CLI 也默认使用 forward proxy，但它和普通 forward proxy 客户端不完全一样：外围流量会读取 `HTTPS_PROXY`，Code Assist 模型流量还需要 `CLOUD_CODE_URL` 指向本地代理。

`claude-tap --tap-client agy` 会自动注入：

- `HTTPS_PROXY=http://127.0.0.1:<tap-port>`
- `CLOUD_CODE_URL=http://127.0.0.1:<tap-port>`

然后 forward proxy 将 `/v1internal:*` 转发到 `https://daily-cloudcode-pa.googleapis.com`。真实模型请求是 `/v1internal:streamGenerateContent?alt=sse`，上下文结构和 Gemini / Code Assist 一样：`systemInstruction`、`contents`、`parts`、`functionDeclarations` 和 `usageMetadata`。

阅读 Antigravity trace 时不要把 turn 编号当作用户对话轮次。metrics、features、experiments 和 analytics 请求都会占用 turn；只过滤模型路径时看到跳号是正常的。真正缺号通常要看 `.log`，旧版本在 upstream connect error 时可能只写 log、不写 JSONL。
