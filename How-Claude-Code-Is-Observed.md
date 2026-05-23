# 观察机制详解：claude-tap 如何拦截 Agent 流量

这一页从实现层面解释 `claude-tap` 是如何拦截、记录和还原所有 coding agent 的 API 流量的。如果你只想知道"trace 里能看到什么"，请看 [[如何阅读一份 Trace|Reading-Traces]]；这里讲的是"这些东西是怎么拿到的"。

## 统一设计：一套 ClientConfig 覆盖所有 Agent

`claude-tap` 对所有 client 使用**同一套主流程**。每个 client 主要是一组配置参数（[`ClientConfig`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/cli.py#L57)），再配合少量兼容 hook 处理 Codex path strip、Hermes gateway rewrite、Cursor transcript import 等差异。核心代理机制只有两种：

| 模式 | 原理 | 适用场景 |
| --- | --- | --- |
| **Reverse proxy** | 改写 base URL env → 本地 HTTP server → 转发到真实上游 | 单一 provider、有可靠 base URL env |
| **Forward proxy** | 注入 `HTTPS_PROXY` + 本地 CA → CONNECT/TLS 终结 → 解密记录 | 多 provider、多 endpoint、无 base URL override |

所有 client 的启动流程都是：

```
探测 target → 选择 proxy 模式 → 启动代理 → 注入环境变量 → 启动子进程 → 拦截并记录流量
```

差异只体现在 ClientConfig 的参数值上。

### 默认代理模式如何按 Agent 区分

`--tap-proxy-mode` 不传时，`claude-tap` 会使用每个 `ClientConfig` 里的 `default_proxy_mode`。选择规则不是看品牌名，而是看这个 agent 的网络形态：能稳定改写单一 base URL 的用 reverse；多 provider、多 endpoint 或没有可靠 base URL override 的用 forward。

| 默认模式 | Agents | 选择原因 |
| --- | --- | --- |
| **Reverse proxy** | `claude`, `codex`, `kimi` | 单一 provider，并且分别有可靠的 `ANTHROPIC_BASE_URL`、`OPENAI_BASE_URL`、`KIMI_BASE_URL` |
| **Forward proxy** | `gemini`, `opencode`, `pi`, `hermes`, `cursor`, `qoder` | 多 provider、多 endpoint，或者客户端没有可靠的单一 base URL override |

用户可以用 `--tap-proxy-mode reverse` 或 `--tap-proxy-mode forward` 显式覆盖默认值。

**容易混淆的一点：Codex 默认仍是 reverse proxy。** Codex OAuth 模式下 target 会自动切到 `https://chatgpt.com/backend-api/codex`，并且可能使用 WebSocket transport；但 WebSocket 是传输方式，不是代理模式。此时 `claude-tap` 仍然通过 `OPENAI_BASE_URL=http://127.0.0.1:<port>/v1` 把 Codex 引到本地 reverse proxy，再由本地代理转发到 ChatGPT Codex backend。

---

## 两种代理模式的工作原理

### Reverse Proxy（反向代理）

```
┌──────────┐         ┌──────────────────┐         ┌─────────────────┐
│  Agent   │  ──→    │  claude-tap       │  ──→    │  真实 API 上游   │
│  进程    │  ←──    │  127.0.0.1:N      │  ←──    │                 │
└──────────┘         └──────────────────┘         └─────────────────┘
      ▲
      │ 环境变量被改写
      │ 如 ANTHROPIC_BASE_URL=http://127.0.0.1:N
```

**工作步骤：**

1. 启动本地 HTTP server（aiohttp）
2. 把 `base_url_env` 改写为本地地址（如 `http://127.0.0.1:9123`）
3. Agent 进程以为自己在和真实 API 通信，实际请求发到了本地
4. 本地代理记录后转发到真实上游，响应原路返回

**优点：** 简单、无 TLS 开销、路径映射清晰。
**局限：** 只能劫持通过这个 env var 发出的流量。

### Forward Proxy（正向代理）

```
┌──────────┐         ┌──────────────────┐         ┌─────────────────┐
│  Agent   │  ──→    │  claude-tap       │  ──→    │  任意 HTTPS 上游 │
│  进程    │  ←──    │  HTTPS_PROXY      │  ←──    │                 │
└──────────┘         └──────────────────┘         └─────────────────┘
      ▲                      │
      │ HTTPS_PROXY=...      │ 本地 CA 证书
      │ SSL_CERT_FILE=...    │ TLS 终结 + 重建
```

**工作步骤：**

1. 生成本地 CA 证书（[`certs.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/certs.py)）
2. 注入环境变量：`HTTPS_PROXY`、`HTTP_PROXY`、`ALL_PROXY`、`NODE_EXTRA_CA_CERTS`、`SSL_CERT_FILE`、`REQUESTS_CA_BUNDLE`
3. Agent 中遵循 proxy env 的 HTTPS 连接会 CONNECT 到本地代理
4. 代理做 TLS termination（用本地 CA 签发临时证书），解密流量、记录、再建立到真实上游的 TLS 连接转发

**优点：** 能捕获遵循 proxy env 且信任本地 CA 的子进程 HTTPS 流量，不依赖单一 env var。
**局限：** 需要本地 CA、有 TLS 开销；如果客户端绕过 proxy env、使用独立证书链或把请求交给未继承环境变量的后台进程，仍可能漏流量。

---

## 统一的请求处理流程

无论 reverse 还是 forward，请求进入代理后的处理完全一样：

```mermaid
flowchart TD
    A[Agent 发送请求] --> B{WebSocket upgrade?}
    B -->|是| C[ws_proxy 双向 relay + 重建]
    B -->|否| D[解析 request body]
    D --> E{stream: true?}
    E -->|是| F[逐 chunk 透传 + SSEReassembler 重组]
    E -->|否| G[等待完整响应]
    F --> H[写 trace JSONL 记录]
    G --> H
    C --> H
```

关键组件：

- **路径白名单** — 只允许 `/v1/messages`、`/v1/responses`、`/v1/models` 等已知 API path
- **Header 脱敏** — `Authorization`/`x-api-key` 保留前缀，`Cookie`/Cosy header 全部 mask
- **SSEReassembler** — 把流式 delta 事件重组为完整 response body
- **WebSocket proxy** — 双向 relay + 从 WS messages 重建 request/response body
- **TraceWriter** — 写 JSONL 并广播给 live viewer

---

## 各 Client 差异一览

### Claude Code（reverse proxy）

| 配置项 | 值 |
| --- | --- |
| base_url_env | `ANTHROPIC_BASE_URL` |
| default_target | `https://api.anthropic.com` |
| 特殊处理 | `inject_settings_env` 双通道注入、清除 `CLAUDECODE`/`CLAUDE_CODE_SSE_PORT` 嵌套标志 |

**Claude Code 特有的观察细节：**

- **Target 自动探测**：除了环境变量，还会读 `.claude/settings.local.json` → `.claude/settings.json` → `~/.claude/settings.json` 里的 `env.ANTHROPIC_BASE_URL`。如果你配置了 DeepSeek / GLM 等网关，无需额外指定 `--tap-target`。
- **Settings 注入**：Claude Code 在某些 auth 模式下不从 env 读 base URL，而从 `--settings` CLI 参数读。所以 `inject_settings_env=True` 让 base URL 同时通过环境变量和 CLI 参数两个通道注入。
- **嵌套检测绕过**：清除 `CLAUDECODE` 和 `CLAUDE_CODE_SSE_PORT`，防止子进程误判自己在 Claude Code 内部被嵌套。
- **DeepSeek 兼容**：当 target 是 `api.deepseek.com/anthropic` 时，自动 hash 不兼容的 `metadata.user_id`。

### Codex CLI（reverse proxy）

| 配置项 | 值 |
| --- | --- |
| base_url_env | `OPENAI_BASE_URL` |
| base_url_suffix | `/v1` |
| default_target | `https://api.openai.com` |
| 特殊处理 | `strip_path_prefix="/v1"`（OAuth 模式）、`base_url_config_key`、WebSocket 支持 |

**Codex 特有的观察细节：**

- **双 target 自动探测**：读 `~/.codex/auth.json`，如果是 OAuth 用户则 target 切为 `https://chatgpt.com/backend-api/codex`。
- **路径剥除**：OAuth target 已含 backend 路径，客户端发的 `/v1/responses` 需要 strip 成 `/responses`。通过 `strip_path_prefix_unless_target_contains=("api.openai.com",)` 条件判断——API key 模式不 strip。
- **WebSocket**：Codex OAuth 可能 upgrade 到 WebSocket。`ws_proxy.py` 双向 relay 并从 WS messages 重建 Responses API 的 input/output/tools/usage。

### Kimi CLI（reverse proxy）

| 配置项 | 值 |
| --- | --- |
| base_url_env | `KIMI_BASE_URL` |
| default_target | `https://api.kimi.com/coding/v1` |
| 特殊处理 | 无额外逻辑 |

**Kimi 特有的观察细节：**

- 最简单的 reverse proxy 场景，无特殊处理。
- SSEReassembler 会把 `reasoning_content` delta 映射为 thinking block，`tool_calls` delta 映射为 tool_use block。

### Gemini CLI（forward proxy）

| 配置项 | 值 |
| --- | --- |
| base_url_env | `GOOGLE_GEMINI_BASE_URL` |
| extra_base_url_envs | `GOOGLE_VERTEX_BASE_URL` |
| default_target | `https://generativelanguage.googleapis.com` |
| 特殊处理 | 多 Google endpoint → 必须 forward |

**Gemini 特有的观察细节：**

- Google OAuth / Code Assist 会访问多个 endpoint（Gemini API、Vertex AI、token 刷新等），单一 base URL 无法覆盖，所以必须用 forward proxy。
- Viewer 把 `systemInstruction`/`contents`/`functionDeclarations`/`functionCall`/`functionResponse`/`usageMetadata` 映射成通用结构。

### OpenCode（forward proxy）

| 配置项 | 值 |
| --- | --- |
| base_url_env | `ANTHROPIC_BASE_URL`（reverse fallback 用） |
| default_target | `https://api.anthropic.com` |
| 特殊处理 | 多 provider → forward 捕获所有 |

**OpenCode 特有的观察细节：**

- 用户可能配置 Anthropic + OpenAI + OpenRouter 等多个 provider，forward proxy 可以在这些请求遵循 proxy env 时统一捕获。

### Pi（forward proxy）

| 配置项 | 值 |
| --- | --- |
| base_url_env | `OPENAI_BASE_URL`（reverse fallback 用） |
| base_url_suffix | `/v1` |
| default_target | `https://api.openai.com` |
| 特殊处理 | 多 provider + WebSocket |

**Pi 特有的观察细节：**

- Pi 可以使用 OpenAI Codex OAuth provider 或自定义 provider registry，流量可能是 HTTP/SSE 或 WebSocket。
- Forward proxy 捕获所有 OAuth + 自定义 upstream。

### Hermes Agent（forward proxy）

| 配置项 | 值 |
| --- | --- |
| base_url_env | `OPENAI_BASE_URL` |
| base_url_suffix | `/v1` |
| default_target | `https://api.openai.com` |
| 特殊处理 | `gateway start` → `gateway run` 改写 |

**Hermes 特有的观察细节：**

- `hermes gateway start` 会委托给 systemd/launchd 变成 daemon，daemon 不继承 proxy env。`claude-tap` 把 `gateway start` 改写为 `gateway run`（前台运行），保证 LLM 请求被捕获。
- Hermes 是 Python（httpx + requests），`SSL_CERT_FILE` 和 `REQUESTS_CA_BUNDLE` 让 forward proxy CA 被信任。

### Cursor CLI（forward proxy）

| 配置项 | 值 |
| --- | --- |
| base_url_env | `CURSOR_BASE_URL`（占位） |
| default_target | `https://api2.cursor.sh` |
| 特殊处理 | 网络 payload 不可读 + 本地 transcript 导入 |

**Cursor 特有的观察细节：**

- Cursor 网络 payload 是 protobuf-oriented，raw proxy records 可读性差。
- `claude-tap` 在进程退出后从 Cursor 本地 transcript 文件导入可读记录（user/assistant/tool_use），追加到 trace 里。
- 最终 trace 包含两层：网络层证据（raw records）+ 对话层证据（transcript records, `transport: "cursor-transcript"`）。

### Qoder CLI（forward proxy）

| 配置项 | 值 |
| --- | --- |
| base_url_env | `QODER_BASE_URL`（占位） |
| default_target | `https://api2.qoder.sh` |
| 特殊处理 | 多 endpoint、Cosy header 脱敏 |

**Qoder 特有的观察细节：**

- 访问多个 Qoder 服务端点，无稳定单一 base URL override。
- `cosy-key`、`cosy-machinetoken`、`cosy-machineid`、`cosy-user` 等运维 header 会被完全 mask，防止泄露。

---

## 通用机制深入

### SSE 流重组

几乎所有 agent 都使用 streaming。[`SSEReassembler`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/sse.py) 支持三种 SSE 格式：

| 格式 | 典型 client | 重组逻辑 |
| --- | --- | --- |
| Anthropic Messages | Claude Code, Kimi | 累积 `content_block_delta` → text/thinking/tool_use |
| OpenAI Responses | Codex, Pi | 从 `response.*` 事件重建 output items |
| Chat Completions | Kimi, Hermes, OpenCode | 累积 `choices[].delta.content` + `tool_calls` |

重组后，viewer 看到的是一个完整的 response body，而不是 SSE 碎片。

### WebSocket 代理

部分 client（Codex OAuth、Pi）使用 WebSocket。[`ws_proxy.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/ws_proxy.py) 的处理：

1. 检测 `Upgrade: websocket` header
2. 与真实上游建立 WebSocket 连接
3. 双向 relay：client ↔ proxy ↔ upstream
4. 记录所有 WS messages
5. 从 messages 重建 request body（instructions, input, tools）和 response body（output, usage）

### Header 脱敏

所有 client 统一适用（[`SENSITIVE_HEADER_KEYS`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/proxy.py#L43)）：

- `authorization` / `x-api-key` → 保留前 12 字符 + `...`
- `cookie` / `set-cookie` → `***`
- `cosy-*` 系列 → `***`

### 终端控制权

所有 client 的子进程都获得：
- 独立进程组（`process_group=0`）
- 前台终端控制权（`tcsetpgrp`）
- 正确的 SIGINT/SIGTSTP 信号转发

保证 TUI 交互体验不受 proxy 影响。

---

## 总结流程图

```mermaid
sequenceDiagram
    participant User
    participant Tap as claude-tap
    participant Agent as Agent 进程
    participant API as 真实上游

    User->>Tap: claude-tap --tap-client {client}
    Tap->>Tap: 读 ClientConfig
    Tap->>Tap: 探测 target
    Tap->>Tap: 启动 proxy (reverse 或 forward)
    Tap->>Agent: 启动子进程 (注入 env)

    Agent->>Tap: HTTP/SSE/WebSocket 请求
    Tap->>Tap: 记录 request
    Tap->>API: 转发到真实上游
    API-->>Tap: 响应 (stream/non-stream/WS)
    Tap-->>Agent: 透传响应
    Tap->>Tap: SSEReassembler / WS 重建
    Tap->>Tap: 写入 trace_*.jsonl

    Agent-->>Tap: 进程退出
    Tap->>Tap: (Cursor) 导入本地 transcript
    Tap->>Tap: 生成 trace_*.html
    Tap->>User: 自动打开 viewer
```

---

## 延伸阅读

- [[项目架构介绍|Architecture]] — 模块协作关系
- [[Claude Code 上下文、Agent Loop 与 Prompt Cache|Claude-Code-Context]] — 从 trace 里看 Claude Code 请求结构与 agent loop
- [[当前支持 Agent 横向对比|Agent-Comparison]] — 各 agent 认证/传输/schema 对比
- [[案例笔记|Case-Studies]] — DeepSeek、Codex OAuth、Hermes gateway 等实际案例
