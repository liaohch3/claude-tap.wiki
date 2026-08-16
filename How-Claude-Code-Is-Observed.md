# 观察机制详解：如何拦截与解密 Agent 流量

核心问题：`claude-tap` 如何在不改 Agent 源码的前提下，观察到 Coding Agent 与模型的交互？

大多数客户端走代理：拦截、解密并还原流式 API 流量。Cursor 走另一条路：不拦网络，只读它写在本机的 transcript。

下面用“快递邮寄与安检”比喻，配合代码路径说明反向代理、正向代理、TLS 终结、本地 transcript 监听，以及几个硬核特例。

---

## 目录

1. 核心比喻
2. 反向代理：改写通讯录
3. 正向代理：设立邮局中转站
4. TLS 终结与 MITM
5. 打通信任链
6. 硬核特例（Antigravity / Cursor / Hermes / Codex App / Global Monitor）
7. 核心机制速查表
8. 信任假设与安全边界

---

## 1. 核心比喻

Agent 是寄信人，模型 API 是收信人。没有 `claude-tap` 时，HTTPS 信件端到端加密，中途无法拆开。

观察入口有四条：

```text
方案 A：改写信人通讯录地址（反向代理）
方案 B：在出口邮局设关卡（正向代理）
方案 C：改掉寄信人的默认通讯录文件（Global Monitor，见 §6.5）
方案 D：不拦信，改读寄信人自己的底稿（Cursor transcript 监听，见 §6.2）
```

---

## 2. 反向代理：改写通讯录

本地起一个明文 HTTP 监听（如 `http://127.0.0.1:9123`），拉起子进程时改写 Base URL。

```mermaid
sequenceDiagram
    participant Agent as Agent 客户端
    participant LocalProxy as claude-tap reverse proxy
    participant Upstream as 真实 API 上游

    Agent->>LocalProxy: 1. HTTP/SSE 请求打到本地端口
    Note over LocalProxy: 2. 明文记录 request
    LocalProxy->>Upstream: 3. HTTPS 转发上游
    Upstream-->>LocalProxy: 4. 流式响应
    Note over LocalProxy: 5. 记录 + SSEReassembler
    LocalProxy-->>Agent: 6. 原路返回
```

代码：`claude_tap/proxy.py` + `cli_clients.py` 的 `base_url_env`。

示例：

```bash
# Claude Code
ANTHROPIC_BASE_URL=http://127.0.0.1:<local_port>

# Codex CLI
OPENAI_BASE_URL=http://127.0.0.1:<local_port>/v1
```

优点：轻量，本地无 TLS 解密。  
前提：客户端支持 Base URL 环境变量，且模型流量主要走这一条域名。

---

## 3. 正向代理：设立邮局中转站

不改通讯录域名，而是注入标准代理环境变量，强制出站先经本地代理。

```mermaid
sequenceDiagram
    participant Agent as Agent 客户端
    participant LocalProxy as claude-tap forward proxy
    participant Upstream as 任意真实上游

    Agent->>LocalProxy: 1. CONNECT（因 HTTPS_PROXY）
    Note over LocalProxy: 2. 本地 CA 做 TLS 终结
    Agent->>LocalProxy: 3. 明文 HTTP/SSE
    Note over LocalProxy: 4. 记录 request
    LocalProxy->>Upstream: 5. 与真实上游 TLS 通信
    Upstream-->>LocalProxy: 6. 加密响应
    Note over LocalProxy: 7. 解密、记录、重组
    LocalProxy-->>Agent: 8. 用本地签发证书重新加密返回
```

代码：`claude_tap/forward_proxy.py`。

注入（大小写各一份）：

```bash
HTTP_PROXY=http://127.0.0.1:<local_port>
HTTPS_PROXY=http://127.0.0.1:<local_port>
ALL_PROXY=http://127.0.0.1:<local_port>
# 同时设置 http_proxy / https_proxy / all_proxy
# 并扩展 NO_PROXY 覆盖 localhost / 127.0.0.1 / ::1
```

Gemini 等多域名客户端必须用 forward：OAuth、Code Assist、Vertex、token 刷新分散在多个 host，单改一个 Base URL 会漏抓。

---

## 4. TLS 终结与 MITM

HTTPS 加密后，盲目转发只能看到密文。正向代理需要本地 MITM：

1. `certs.py` 生成本地根 CA（`ca.pem`）
2. 收到 `CONNECT example.com` 时动态签发该域名叶子证书
3. 客户端与本地代理握手 → TLS 终结 → 明文可见
4. 代理再用系统信任链与真实上游建连

```text
[Agent] <--假证书通道--> [claude-tap] <--真证书通道--> [上游]
                         （此处明文记 Trace）
```

---

## 5. 打通信任链

客户端若不信任本地 CA，会报自签名证书错误。

实现上，**凡 forward 模式且具备 CA 路径，会同时注入**：

```bash
NODE_EXTRA_CA_CERTS=/path/to/ca.pem      # Node
SSL_CERT_FILE=/path/to/ca.pem            # 多数 TLS 栈 / httpx
REQUESTS_CA_BUNDLE=/path/to/ca.pem       # Python requests
CODEX_CA_CERTIFICATE=/path/to/ca.pem     # Codex / Rust 路径
```

不是“按语言只发一个”，而是一把梭；某个运行时认哪个就吃哪个。

对 **Go + macOS SystemCertPool**（Antigravity、Codex App）环境变量不够用时，再叠加 login keychain 导入（见下节）。

---

## 6. 硬核特例

### 6.1 Antigravity CLI (`agy`)

**A. `CLOUD_CODE_URL` 桥接**

Go 客户端部分模型请求会绕过 `HTTPS_PROXY`。拉起时额外注入：

```bash
CLOUD_CODE_URL=http://127.0.0.1:<local_port>
```

并限制桥接路径前缀为 `/v1internal`。

**B. macOS login keychain**

Go 默认读系统证书库，不认 `NODE_EXTRA_CA_CERTS`。当 `ClientConfig.auto_trust_ca_macos=True` 且平台为 Darwin 时，调用：

```bash
security add-trusted-cert -r trustRoot -p ssl -k ~/Library/Keychains/login.keychain-db ...
```

写入**用户 login keychain**，无需 sudo。已信任则跳过（先 `security verify-cert`）。  
同一开关也用于 Codex App。

**C. 噪音归类（不是专项过滤表）**

代理层仍会落库更多路径；Dashboard 用通用 `_is_auxiliary_record()` 把含 `features` / `oauth` / `metrics` / `userinfo` 等片段的请求标成 auxiliary，默认弱化展示。  
并没有单独的 Unleash / `recordTrajectoryAnalytics` 硬编码过滤器。  
正向代理另有 npm/yarn/pnpm 等包管理流量跳过逻辑（通用降噪）。

---

### 6.2 Cursor CLI / IDE：本地 transcript 实时监听

Cursor 是 **transcript-only** 客户端：不启动 reverse / forward 代理，不签发本地 CA，也不做 TLS 终结。对话只来自 Cursor 自己写在本机的 JSONL。

```bash
# 拉起 cursor-agent，同时监听本地 transcript
claude-tap --tap-client cursor

# 不拉 CLI，只看 Cursor IDE 正在写的同一类文件
claude-tap --tap-client cursor --tap-no-launch
```

`CursorTranscriptWatcher`（`cursor_transcript.py`）大约每秒扫描：

```text
~/.cursor/projects/*/agent-transcripts/*.jsonl
```

文件多出新的 assistant 步骤后，写成一条 Trace 记录并推进 Dashboard：

- `transport: cursor-transcript`
- `method: CURSOR_TRANSCRIPT`
- `path`: `/cursor/transcript/<conversation-id>/turn/<n>/step/<m>`
- **一条 Cursor 对话 JSONL = 一个独立 tap session**（按会话 UUID 归并，避免同一对话的扁平/嵌套副本拆成两个 session）

这是近实时，不是散场补记：延迟 ≈ Cursor 把该步刷到磁盘的时间 + 最多约 1 秒轮询。

本机还能补的元数据（来自 Cursor 本地库，不是网上抓包）：

- 模型名（`state.vscdb` / `store.db` / `ai-tracking` 等，能解析到才写入）
- 上下文占用估计（`cursor_context_tokens_used` / `cursor_context_token_limit`）
- System prompt（`store.db` 里有就带上）
- Tools 目录：Cursor 不持久化完整 tool schema，viewer 里的 Tools 由实际出现过的 `tool_use` 名称和参数键反推

本地 transcript **没有**账单级 Token（input / output / cache）。Cursor 原文仍在它自己的 JSONL 里；claude-tap 另存一份归一化 Trace，用步骤游标和 path 去重，同一轮不会进库两次。

---

### 6.3 Hermes：锁死前台，防止 daemon 逃逸

`hermes gateway start` 可能交给 systemd/launchd，子进程丢尽 `HTTPS_PROXY` / CA。  
拉起时把参数改写为 `hermes gateway run`，强制继承当前环境。

---

### 6.4 Codex App：Forward proxy 拉起 GUI

Codex App 是桌面 GUI，不能只靠 `OPENAI_BASE_URL`。策略：

1. **只允许 forward**：`--tap-client codexapp` 且 `proxy_mode != forward` 会报错
2. **拉起** `/Applications/Codex.app/.../Codex`，并注入 Chromium：
   ```bash
   --proxy-server=http://127.0.0.1:<local_port>
   ```
   同时设置标准 `HTTPS_PROXY` 族与 CA 环境变量
3. **macOS keychain**：`auto_trust_ca_macos=True`，与 Antigravity 同类
4. **落库白名单**：主要追踪 `POST|WEBSOCKET` + 路径前缀 `/backend-api/codex/responses`
5. **已运行实例**：若 Codex App 已在跑，新进程可能被交给旧实例从而丢环境；交互式会询问是否 quit 后再由 claude-tap 拉起

```bash
claude-tap --tap-client codexapp
```

```mermaid
sequenceDiagram
    participant Tap as claude-tap
    participant App as Codex.app（由其拉起）
    participant Fwd as forward_proxy + MITM
    participant Upstream as chatgpt.com /backend-api/codex
    participant DB as traces.sqlite3
    participant Dash as Dashboard :19527

    Tap->>App: 1. 注入 --proxy-server + HTTPS_PROXY + CA
    App->>Fwd: 2. CONNECT / HTTPS
    Note over Fwd: 3. TLS 终结，记录 /backend-api/codex/responses
    Fwd->>Upstream: 4. 转发真实上游
    Fwd->>DB: 5. 写入 SQLite
    Tap->>Dash: 6. Live SSE 广播同一份 record
```

边界：

- 这是**网络级 MITM**，不是 transcript 复盘
- 辅助流量（登录、静态资源、遥测）可能出现；viewer/dashboard 会做 auxiliary 归类
- 必须从 claude-tap 拉起（或确保进程继承代理）；已常驻的旧 Codex App 抓不到

---

### 6.5 Global Monitor：改配置文件，不包启动器

`global_inject.py`：

- 写入 Claude / Codex 配置中的 base URL，指向本地 reverse proxy
- 备份 → enable；disable 时逐字节还原
- 状态：`~/.claude-tap/monitor-state.json`
- 只影响之后新启动的会话

菜单栏 App 也复用这套注入。

---

## 7. 核心机制速查表

| Agent | 默认模式 | 核心手段 | 证书 / 信任 | 典型模型 Path |
| :--- | :--- | :--- | :--- | :--- |
| Claude Code | Reverse | `ANTHROPIC_BASE_URL` | 本地 HTTP，无 MITM | `/v1/messages` |
| Codex CLI | Reverse | `OPENAI_BASE_URL`（`/v1`）；默认关 WS | 本地 HTTP | `/v1/responses` |
| Codex App | **Forward** | 拉起 App + `--proxy-server` + `HTTPS_PROXY` | CA env + **macOS keychain** | `/backend-api/codex/responses` |
| Gemini CLI | Forward | `HTTPS_PROXY` | 四件套 CA env | Code Assist / Gemini 多端点 |
| Antigravity | Forward | `HTTPS_PROXY` + `CLOUD_CODE_URL` | CA env + **macOS keychain** | `/v1internal:*` |
| Hermes | Forward | `HTTPS_PROXY`；`gateway start`→`run` | CA env（含 `SSL_CERT_FILE`） | `/v1/chat/completions` 等 |
| Cursor CLI / IDE | **Transcript** | 轮询本地 `agent-transcripts` JSONL；默认同启 `cursor-agent` | 不启代理 / 无 CA | `/cursor/transcript/<id>/turn/n/step/m` |
| OpenCode / MiMo / Pi / Qoder 等 | Forward（多数） | `HTTPS_PROXY` | CA env | 多 provider，视实际上游而定 |

另：`CLIENT_CONFIGS` 还包含 Grok、Kimi、OpenClaw、CodeBuddy 等；细节以代码配置为准。

Dashboard 默认：`http://127.0.0.1:19527`。  
主库：`~/.local/share/claude-tap/traces.sqlite3`。

---

## 8. 信任假设与安全边界

### 本地执行特权

`claude-tap` 通常是被测 Agent 的父进程（或配置写入者），拥有注入环境变量 / 参数 / 用户级证书的权限。这是本地调试特权，不是公网恶意 MITM。

### 为何 Agent 不强制 Pinning

企业网关、私有化 HTTP 端点、合规 SSL 审计都需要可覆盖的 Base URL / 自定义 CA。主流 Coding Agent 因此保留灵活性。

### 单向 TLS

- Agent ↔ 本地代理：需要 Agent 信任本地 CA
- 本地代理 ↔ 上游：上游出示公网证书；上游只校验 API Key，不校验本地代理的客户端证书

### Go 的 SystemCertPool

Go 默认忽略进程级 CA 环境变量，强制读 OS 信任库——所以 Antigravity / Codex App 在 macOS 上需要 login keychain，而不仅是 `SSL_CERT_FILE`。

---

> [!IMPORTANT]
> 记住闭环：**观察入口（Base URL / Proxy Env / 配置文件 / App 启动参数 / 本地 transcript）→ TLS 终结（仅 forward）→ 拼装落库 → Live 双写广播**。  
> 排查“看不到对话”时，先确认入口有没有生效：代理客户端查 CA 与路径白名单；Cursor 查本机 `agent-transcripts` 是否在增长。
