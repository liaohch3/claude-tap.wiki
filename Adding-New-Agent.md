# 新增 Agent 支持方法论

新增一个 agent 的关键不是“能把进程启动起来”，而是能确认真实模型流量被捕获、重建并在 viewer 中可读。

## 第 1 步：侦察 wire protocol

先回答这些问题：

- 客户端调用哪个 API endpoint。
- 有没有多个 endpoint 或备用 target。
- 使用 HTTP、SSE、WebSocket、gRPC 还是私有协议。
- 哪个环境变量能控制 base URL。
- 子进程是否真的继承该环境变量。
- 请求体是否有 gzip、zstd、br 等编码。
- 认证信息从环境变量、配置文件、浏览器登录还是 OAuth state 来。

不要只看文档。以真实运行时流量为准。

## 第 2 步：决定 proxy mode

### 适合 reverse proxy

满足这些条件时优先 reverse：

- 客户端有稳定 base URL env 或 config。
- 上游是单 provider。
- 请求路径容易映射。
- 传输主要是 HTTP/SSE。

典型例子：Claude Code、Codex API key、Kimi CLI。

### 适合 forward proxy

满足这些条件时优先 forward：

- 多 provider。
- 多 endpoint。
- 没有可靠 base URL override。
- OAuth / subscription backend 不方便改 target。
- 客户端可能内部启动子进程或访问私有 endpoint。

典型例子：Gemini CLI、OpenCode、Pi、Hermes、Qoder。

### 适合 transcript-only

满足这些条件时不要上代理，改为监听本地会话文件：

- 客户端把可读对话持久化成本机 JSONL / SQLite。
- 网络 payload 不是分析对话的可靠来源（或根本不必 MITM）。
- 目标是近实时复盘 user / assistant / tool 步骤，而不是还原 raw HTTP。

典型例子：Cursor CLI / IDE（`transcript_only=True`，轮询 `agent-transcripts`）。

## 第 3 步：接入 `CLIENT_CONFIGS`

在 [`claude_tap/cli_clients.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/cli_clients.py) 里增加 client 配置：

- `cmd`：客户端命令名
- `label`：显示名称
- `install_url`：安装指引 URL
- `base_url_env`：控制 base URL 的环境变量
- `base_url_suffix`：追加到 `http://127.0.0.1:{port}` 后的路径（如 `/v1`）
- `default_target`：默认上游地址
- `extra_base_url_envs`：需要同时注入的额外 base URL 环境变量
- `nesting_env_keys`：启动子进程前需要清除的环境变量（防止嵌套检测）
- `inject_settings_env`：是否需要把 env 复制进 CLI 配置 payload
- `base_url_config_key`：是否需要通过 CLI 参数同时传入 base URL（如 Codex 的 `-c openai_base_url="..."`）
- `strip_path_prefix`：转发时要剥除的路径前缀
- `strip_path_prefix_unless_target_contains`：当 target URL 包含指定字符串时跳过剥除（如 Codex API key 模式不剥除 `/v1`）
- `default_proxy_mode`：默认代理模式，`"reverse"` 或 `"forward"`（transcript-only 客户端不会使用该值）
- `transcript_only`：为 `True` 时不启动代理 / CA，改由对应 watcher 读本地会话文件

如果客户端有特殊启动行为，例如 Hermes gateway daemon，需要在启动参数层做显式处理。

## 第 4 步：确保 trace 捕获的是关键请求

最小验证不是“有 trace 文件”，而是 trace 里有真实模型调用。

需要确认：

- 请求路径是模型 endpoint，而不只是 `/models` 或 health check。
- request body 里有 prompt / messages / input。
- response body 或 stream events 能重建文本或工具调用。
- 失败时 status、error 和 upstream URL 可见。

## 第 5 步：viewer schema normalization

不同 provider schema 需要映射到共同概念。

| 概念 | Anthropic | OpenAI Responses | Gemini | Chat Completions |
| --- | --- | --- | --- | --- |
| System | `system` | `instructions` | `systemInstruction` | system role message |
| Messages | `messages` | `input` | `contents` | `messages` |
| Tools | `tools` | `tools` | `functionDeclarations` | `tools` |
| Tool call | `tool_use` | `*_call` | `functionCall` | `tool_calls` |
| Tool result | `tool_result` | `*_call_output` | `functionResponse` | tool role message |
| Usage | `usage` | `usage` | `usageMetadata` | `usage` |

如果 viewer 只能 dump JSON，看起来“捕获成功”，但对用户来说仍然不可读。新增 agent 的交付标准应该是 system、messages、tools、response、usage、diff 都能合理展示。

## 第 6 步：测试与证据

建议至少覆盖：

- client registration test。
- parse args / default proxy mode test。
- launch env 注入 test。
- fake upstream e2e test。
- viewer contract test。
- 如果有认证条件，再做 real E2E。

真实 E2E 重点验证：

- trace 有真实模型请求。
- viewer 能看到 system / messages / tools / response / tokens。
- 工具调用和工具结果能连起来。
- 截图使用真实 `.traces/` 数据。

## Checklist

```markdown
## Adding support for: <CLIENT_NAME>

### Recon
- [ ] Identified API endpoint(s)
- [ ] Identified transport: HTTP / SSE / WebSocket / gRPC / other
- [ ] Identified auth source
- [ ] Identified base URL override, if any
- [ ] Verified child process sees injected env
- [ ] Identified request/response encoding

### Proxy or transcript
- [ ] Chosen reverse, forward, or transcript-only
- [ ] Env/config injection works, or local session files are watched
- [ ] Path mapping is correct (proxy clients)
- [ ] Streaming response is captured (proxy clients)
- [ ] WebSocket behavior is handled, if applicable
- [ ] Trace contains real model calls or complete transcript turns

### Viewer
- [ ] System prompt renders
- [ ] Messages render
- [ ] Tools render
- [ ] Tool calls render
- [ ] Tool results render
- [ ] Token usage renders
- [ ] Diff works

### Verification
- [ ] Unit tests
- [ ] Fake upstream e2e
- [ ] Real E2E when auth is available
- [ ] README and support matrix updated
```
