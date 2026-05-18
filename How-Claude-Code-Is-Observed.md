# claude-tap 如何观察 Claude Code

这一页从实现层面解释 `claude-tap` 是如何拦截、记录和还原 Claude Code 的 API 流量的。如果你只想知道"trace 里能看到什么"，请看 [[Claude Code 上下文管理|Claude-Code-Context]]；这里讲的是"这些东西是怎么拿到的"。

## 核心原理：本地反向代理

```
┌──────────┐         ┌──────────────────┐         ┌──────────────────────┐
│  Claude  │  ──→    │  claude-tap       │  ──→    │  api.anthropic.com    │
│  Code    │  ←──    │  (127.0.0.1:N)    │  ←──    │  (或 DeepSeek/GLM)    │
└──────────┘         └──────────────────┘         └──────────────────────┘
      │                      │
      │  ANTHROPIC_BASE_URL  │
      │  被改写为本地地址     │
      │                      │ 记录请求/响应 → trace_*.jsonl
```

Claude Code 通过 `ANTHROPIC_BASE_URL` 环境变量决定 API 请求发到哪里。`claude-tap` 启动一个本地 HTTP server，把这个变量改写为本地地址，所有请求就会经过本地代理。代理转发给真实上游并把流量完整记录下来——对 Claude Code 完全透明。

## 完整启动流程

当你运行 `claude-tap` 时，实际执行的步骤如下：

### 1. 探测真实上游 target

`claude-tap` 需要知道请求最终转发到哪。探测顺序（[`_detect_claude_target`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/cli.py#L703)）：

1. 读 `ANTHROPIC_BASE_URL` 环境变量（用户已设置的自定义上游）
2. 读 `.claude/settings.local.json` 里的 `env.ANTHROPIC_BASE_URL`
3. 读 `.claude/settings.json` 里的 `env.ANTHROPIC_BASE_URL`
4. 读 `~/.claude/settings.json` 里的 `env.ANTHROPIC_BASE_URL`
5. 如果都没有，fallback 到默认值 `https://api.anthropic.com`

这意味着如果你已经配置了 DeepSeek、GLM 或其他 Anthropic-compatible gateway，`claude-tap` 会自动识别并转发到正确的上游，无需额外指定 `--tap-target`。

### 2. 启动本地代理

在随机端口（或 `--tap-port` 指定的端口）启动 `aiohttp` HTTP server，监听 `127.0.0.1`。

### 3. 改写子进程环境变量

```python
# reverse proxy 模式下
env["ANTHROPIC_BASE_URL"] = "http://127.0.0.1:{port}"
```

同时通过 `inject_settings_env=True`，以 CLI 参数形式把 base URL 传给 Claude Code：

```bash
claude --settings '{"env":{"ANTHROPIC_BASE_URL":"http://127.0.0.1:9123"}}' ...
```

这是因为 Claude Code 在某些 auth 模式下（如 Max subscription）不从环境变量读 base URL，而从 settings payload 读。双管齐下确保劫持生效。

### 4. 清除嵌套检测标志

```python
nesting_env_keys=("CLAUDECODE", "CLAUDE_CODE_SSE_PORT")
```

Claude Code 运行时会设置 `CLAUDECODE` 和 `CLAUDE_CODE_SSE_PORT` 环境变量。如果子进程看到这些变量，会认为自己在另一个 Claude Code 进程内部被嵌套调用，可能拒绝启动或改变行为。`claude-tap` 在启动子进程前清除这些 key。

### 5. 启动 Claude Code 子进程

把修改后的环境变量传给 `claude` 进程。子进程获得独立的进程组（`process_group=0`）和前台终端控制权（`tcsetpgrp`），保证 TUI 交互体验不受影响。

## 请求拦截与转发

当 Claude Code 发出 `POST /v1/messages` 请求，[`proxy_handler`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/proxy.py#L159) 的处理流程：

```mermaid
flowchart TD
    A[Claude Code 发送请求] --> B{路径白名单?}
    B -->|不在白名单| C[返回 404]
    B -->|允许| D{WebSocket upgrade?}
    D -->|是| E[路由到 ws_proxy]
    D -->|否| F[解析请求体 JSON]
    F --> G{stream: true?}
    G -->|是| H[流式转发 + SSE 重组]
    G -->|否| I[非流式转发]
    H --> J[写入 trace JSONL]
    I --> J
```

### 路径白名单

代理只允许已知的 API 路径通过：

- `/v1/messages` — 核心对话 API
- `/v1/models` — 模型列表
- `/v1/embeddings`、`/v1/files` — 辅助 API

未知路径（扫描器、爬虫、或客户端发的健康检查）直接 404。这是安全防护。

### Header 脱敏

转发前会对 header 做处理：

- `Authorization`：保留前 12 字符 + `...`（如 `sk-ant-api03...`）
- `x-api-key`：同上
- `Cookie`、`Set-Cookie`：替换为 `***`
- Hop-by-hop header（`Transfer-Encoding`、`Connection` 等）：剥除

脱敏后的 header 进入 trace，原始值转发给上游。

### 请求体规范化

对特定上游做窄范围兼容处理。目前唯一的例子是 DeepSeek：

- DeepSeek 的 Anthropic-compatible endpoint 对 `metadata.user_id` 格式有限制
- 如果 Claude Code 传了不兼容的 user_id，`claude-tap` 会 hash 后替换
- 仅对 DeepSeek target 生效，默认 Anthropic 流量不做任何修改

## 流式响应处理（SSE）

Claude Code 几乎所有请求都使用 `stream: true`。上游返回的是 Server-Sent Events 流：

```
event: message_start
data: {"type":"message_start","message":{"id":"msg_xxx","model":"claude-sonnet-4-6",...}}

event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"Hello"}}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"end_turn"},"usage":{"output_tokens":42}}

event: message_stop
data: {"type":"message_stop"}
```

`claude-tap` 的处理（[`_handle_streaming`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/proxy.py#L280)）：

1. **逐 chunk 透传** — 上游发什么，立刻转发给 Claude Code，不引入延迟
2. **同时喂给 SSEReassembler** — 累积所有 delta 事件
3. **流结束后重组** — 把碎片拼成完整的 response body

[`SSEReassembler`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/sse.py) 做的事：

- 累积 `content_block_delta` → 完整的 text block / thinking block / tool_use block
- 提取 `message_start` 里的 model、id
- 提取 `message_delta` 里的 usage、stop_reason
- 最终输出一个结构等同于非流式 `/v1/messages` 响应的完整 JSON

这样 viewer 能看到完整的 response，而不是一堆 SSE 事件碎片。

## Trace 写入

每一轮请求-响应被打包成一条 JSONL 记录（[`TraceWriter`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/trace.py)），包含：

```json
{
  "timestamp": "2026-05-18T10:00:00+08:00",
  "request_id": "req_a1b2c3d4e5f6",
  "turn": 3,
  "duration_ms": 1450,
  "upstream_base_url": "https://api.anthropic.com",
  "request": {
    "method": "POST",
    "path": "/v1/messages",
    "headers": { "authorization": "sk-ant-api03..." },
    "body": {
      "model": "claude-sonnet-4-6",
      "system": [...],
      "messages": [...],
      "tools": [...],
      "stream": true
    }
  },
  "response": {
    "status": 200,
    "headers": {},
    "body": {
      "id": "msg_xxx",
      "content": [{"type": "text", "text": "..."}],
      "usage": {"input_tokens": 3000, "output_tokens": 150}
    },
    "sse_events": [...]
  }
}
```

`body` 是 SSEReassembler 重组后的完整响应；`sse_events` 保留原始事件流（可选查看）。

## 与 forward proxy 模式的区别

Claude Code 默认用 reverse proxy，但也可以强制 forward：

```bash
claude-tap --tap-proxy-mode forward
```

| 对比 | Reverse proxy | Forward proxy |
| --- | --- | --- |
| 劫持方式 | 改 `ANTHROPIC_BASE_URL` | 设 `HTTPS_PROXY` + 本地 CA |
| TLS | 不涉及（本地是 HTTP） | 需要 MITM（TLS termination） |
| 多 endpoint | 只能拦一个 base URL | 拦截所有 HTTPS 出站 |
| Claude Code 场景 | 够用（单一 Anthropic endpoint） | 多余但可用 |

Claude Code 通常只访问一个 API endpoint，reverse proxy 足够且更简单。Forward proxy 主要用于 Gemini、OpenCode 等多 provider 客户端。

## 特殊处理

### DeepSeek / GLM 等 Anthropic-compatible gateway

Claude Code 通过 `ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic` 可以对接 DeepSeek。`claude-tap` 的处理：

1. 自动探测 target 为 DeepSeek
2. 对 `metadata.user_id` 做兼容规范化（DeepSeek 不接受某些 user_id 格式）
3. 其他字段原样转发

### 终端控制权

Claude Code 是 TUI 应用，需要完整的终端控制。`claude-tap`：

- 给子进程独立进程组（`process_group=0`）
- 通过 `tcsetpgrp` 把前台控制权交给子进程
- 正确处理 `SIGINT`（Ctrl+C）和 `SIGTSTP`（Ctrl+Z）转发

用户在 Claude Code 里的交互体验与直接运行完全一致。

### Live viewer

加上 `--tap-live` 参数后，`claude-tap` 额外启动一个本地 SSE server。每写入一条 trace 记录，就通过 SSE 实时推送到浏览器，实现 Claude Code 运行时同步查看请求。

## 总结流程图

```mermaid
sequenceDiagram
    participant User
    participant Tap as claude-tap
    participant Claude as Claude Code
    participant API as Anthropic API

    User->>Tap: claude-tap -- "帮我写个函数"
    Tap->>Tap: 探测 target → api.anthropic.com
    Tap->>Tap: 启动 proxy → 127.0.0.1:9123
    Tap->>Claude: 启动子进程 (ANTHROPIC_BASE_URL=127.0.0.1:9123)

    Claude->>Tap: POST /v1/messages (stream=true)
    Tap->>Tap: 记录 request body
    Tap->>API: 转发 POST /v1/messages
    API-->>Tap: SSE stream (content_block_delta...)
    Tap-->>Claude: 逐 chunk 透传
    Tap->>Tap: SSEReassembler 重组完整响应
    Tap->>Tap: 写入 trace_xxx.jsonl

    Claude->>Tap: POST /v1/messages (第二轮)
    Tap->>API: 转发
    API-->>Tap: SSE stream
    Tap-->>Claude: 透传
    Tap->>Tap: 写入 trace

    Claude->>Tap: 进程退出
    Tap->>Tap: 生成 trace_xxx.html
    Tap->>User: 自动打开 viewer
```

## 延伸阅读

- [[Claude Code 上下文管理|Claude-Code-Context]] — 从 trace 里观察 Claude Code 的请求结构
- [[项目架构介绍|Architecture]] — 整体模块协作关系
- [[案例笔记|Case-Studies]] — Claude Code + DeepSeek 等实际案例
