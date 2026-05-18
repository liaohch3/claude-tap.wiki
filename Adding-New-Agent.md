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

典型例子：Gemini CLI、OpenCode、Pi、Hermes、Cursor、Qoder。

## 第 3 步：接入 `CLIENT_CONFIGS`

在 [`claude_tap/cli.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/cli.py) 里增加 client 配置：

- `cmd`
- `label`
- `install_url`
- `base_url_env`
- `base_url_suffix`
- `default_target`
- `extra_base_url_envs`
- `strip_path_prefix`
- `default_proxy_mode`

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

### Proxy
- [ ] Chosen reverse or forward mode
- [ ] Env/config injection works
- [ ] Path mapping is correct
- [ ] Streaming response is captured
- [ ] WebSocket behavior is handled, if applicable
- [ ] Trace contains real model calls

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
