# 项目架构介绍

`claude-tap` 的核心架构可以分成六层：CLI 启动层、client 配置层、代理层、流重组层、trace 存储层和 viewer 层。

![claude-tap architecture](https://raw.githubusercontent.com/liaohch3/claude-tap/main/docs/architecture.png)

## 总体链路

```mermaid
flowchart LR
    User[Developer] --> CLI[claude-tap CLI]
    CLI --> Client[Selected coding agent]
    Client --> Proxy{Proxy mode}
    Proxy -->|reverse: base URL env| Reverse[Reverse Proxy]
    Proxy -->|forward: HTTPS_PROXY + local CA| Forward[Forward Proxy]
    Reverse --> Upstream[Model/API upstream]
    Forward --> Upstream
    Upstream --> Reverse
    Upstream --> Forward
    Reverse --> Trace[trace_*.jsonl]
    Forward --> Trace
    Trace --> HTML[trace_*.html]
    Trace --> Live[Live Viewer]
```

## 关键模块

| 模块 | 文件 | 责任 |
| --- | --- | --- |
| CLI 入口 | [`claude_tap/cli.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/cli.py) | 解析 `--tap-*` 参数，选择 client，启动代理和子进程 |
| Client 配置 | [`CLIENT_CONFIGS`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/cli.py#L113) | 定义每个 agent 的命令、base URL env、默认 target、默认 proxy mode |
| Reverse proxy | [`claude_tap/proxy.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/proxy.py) | 接收本地 base URL 流量，转发到真实 upstream 并记录 |
| Forward proxy | [`claude_tap/forward_proxy.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/forward_proxy.py) | 通过 `HTTPS_PROXY` 和本地 CA 做 CONNECT/TLS termination |
| WebSocket proxy | [`claude_tap/ws_proxy.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/ws_proxy.py) | 代理并重建 WebSocket 请求/响应上下文 |
| SSE 重组 | [`claude_tap/sse.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/sse.py) | 把 Anthropic、OpenAI、Chat Completions 的流式事件重组为完整响应 |
| Trace 写入 | [`claude_tap/trace.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/trace.py) | 写 JSONL，累计 token 统计，广播给 live viewer |
| Viewer 生成 | [`claude_tap/viewer.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/viewer.py) | 把 JSONL 嵌入 HTML，并对多 provider schema 做归一化 |
| Live viewer | [`claude_tap/live.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/live.py) | 本地 SSE server，实时推送新增 trace 记录 |
| Export | [`claude_tap/export.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/export.py) | 将已有 JSONL 导出为 Markdown、JSON 或 HTML |
| 证书生成 | [`claude_tap/certs.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/certs.py) | 生成 forward proxy 的本地 CA 和站点证书 |
| Cursor 导入 | [`claude_tap/cursor_transcript.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/cursor_transcript.py) | 从 Cursor 本地 transcript 导入可读对话记录 |

## Reverse proxy

Reverse proxy 适合“客户端支持修改 base URL”的场景。`claude-tap` 启动本地 HTTP 服务，然后把子进程的 provider base URL env 指向本地代理。

典型例子：

- Claude Code：`ANTHROPIC_BASE_URL=http://127.0.0.1:<port>`
- Codex CLI：`OPENAI_BASE_URL=http://127.0.0.1:<port>/v1`
- Kimi CLI：`KIMI_BASE_URL=http://127.0.0.1:<port>`

Reverse proxy 的优点是简单、可控，路径映射也容易推理。缺点是遇到多 endpoint、多 provider 或不能改 base URL 的客户端时不够用。

## Forward proxy

Forward proxy 适合“客户端会访问多个 upstream，或者没有可靠 base URL override”的场景。`claude-tap` 注入：

- `HTTP_PROXY`
- `HTTPS_PROXY`
- `ALL_PROXY`
- `NODE_EXTRA_CA_CERTS`
- `SSL_CERT_FILE`
- `REQUESTS_CA_BUNDLE`

并用本地 CA 给 CONNECT 隧道里的 HTTPS 流量做 TLS termination。

默认走 forward proxy 的客户端包括：

- Gemini CLI
- OpenCode
- Pi
- Hermes Agent
- Cursor CLI
- Qoder CLI

## Trace record 结构

一条 JSONL 记录大致长这样：

```json
{
  "timestamp": "2026-05-18T00:00:00Z",
  "request_id": "req_xxx",
  "turn": 1,
  "duration_ms": 1200,
  "transport": "websocket",
  "upstream_base_url": "https://chatgpt.com/backend-api/codex",
  "request": {
    "method": "POST",
    "path": "/v1/responses",
    "headers": {},
    "body": {}
  },
  "response": {
    "status": 200,
    "headers": {},
    "body": {},
    "sse_events": []
  }
}
```

WebSocket 记录会使用 `ws_events`；普通 SSE 记录使用 `sse_events`。

## Viewer 的关键设计

不同 provider 的 schema 差异很大：

- Anthropic Messages：`system`、`messages`、`tools`、`content`
- OpenAI Responses：`instructions`、`input`、`tools`、`output`
- Chat Completions：`messages`、`choices`、`delta`、`tool_calls`
- Gemini：`systemInstruction`、`contents`、`functionDeclarations`

viewer 不是简单 dump JSON，而是把这些格式映射成共同概念：system、messages、tools、response output、tool use、tool result、usage。这样用户才能用同一套界面比较不同 agent。
