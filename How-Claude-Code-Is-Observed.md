# 观察机制详解：如何拦截与解密 Agent 流量

在深入可观测性之前，我们先要解决一个核心问题：**`claude-tap` 是如何神不知鬼不觉地拦截、读取并还原各种 Coding Agent 所有的流式 API 流量的？**

为了让你能在面试或技术分享中讲得生动又专业，本文将用最接地气的**“快递邮寄与安检”**比喻，配合专业的流程图和代码路径，全面拆解 `claude-tap` 的底层代理设计。

---

## 目录
1. [核心比喻：代理机制的本质是什么？](#1-核心比喻代理机制的本质是什么)
2. [反向代理 (Reverse Proxy)：改写通讯录](#2-反向代理-reverse-proxy改写通讯录)
3. [正向代理 (Forward Proxy)：设立邮局中转站](#3-正向代理-forward-proxy设立邮局中转站)
4. [TLS 终结与 MITM 证书戏法 (关键难点)](#4-tls-终结与-mitm-证书戏法-关键难点)
5. [打通信任链：让不同语言乖乖听话](#5-打通信任链让不同语言乖乖听话)
6. [Antigravity 与其他 Agent 的硬核特例处理](#6-antigravity-与其他-agent-的硬核特例处理)
7. [核心机制速查表](#7-核心机制速查表)
8. [深度思考：本地代理的信任假设与安全边界](#8-深度思考本地代理的信任假设与安全边界)

---

## 1. 核心比喻：代理机制的本质是什么？

假设 **Agent 客户端**（比如 Claude Code）是“寄信人”，**大模型 API 上游**（比如 Anthropic 官网）是“收信人”。
如果没有 `claude-tap`，寄信人直接把加密信件邮寄给收信人，任何人都无法在中途拆开（因为有 HTTPS 加密）。

为了在中途记录每一轮对话的输入和输出（Trace），`claude-tap` 提供了两种劫持信件的方案：

```
方案 A：直接改写信人的“通讯录地址”（反向代理）
方案 B：在必经的“邮局/海关”设置关卡，拦截所有外发信件（正向代理）
```

---

## 2. 反向代理 (Reverse Proxy)：改写通讯录

### 🎯 什么是反向代理？
反向代理就像是**直接篡改了寄信人的通讯录**。
原本通讯录上写着 `Anthropic 官网地址 = https://api.anthropic.com`。
`claude-tap` 启动了一个本地的监听服务（比如 `http://127.0.0.1:9123`），然后在拉起 Agent 进程时，把通讯录改成了本地的这个地址。

### 🔄 流量走向与流程图
因为通讯录被改了，Agent 发送请求时，会**主动且直接**把请求发送到本地代理。

```mermaid
sequenceDiagram
    participant Agent as Agent 客户端 (例如 Claude Code)
    participant LocalProxy as claude-tap 本地反向代理 (127.0.0.1)
    participant Upstream as 真实 API 上游 (例如 api.anthropic.com)

    Agent->>LocalProxy: 1. 发送 HTTP/SSE 请求 (发送到本地端口)
    Note over LocalProxy: 2. 拦截并明文记录 request
    LocalProxy->>Upstream: 3. 转发请求给真实上游 (使用 HTTPS)
    Upstream-->>LocalProxy: 4. 返回流式响应 (SSE / Chunked)
    Note over LocalProxy: 5. 记录 response，SSEReassembler 还原上下文
    LocalProxy-->>Agent: 6. 将响应原路返回给客户端
```

### 💻 代码落地与环境变量
在代码实现中，反向代理核心逻辑在 [claude_tap/proxy.py](file:///Users/youngcan/claude-tap/claude_tap/proxy.py) 中。我们通过改写**基础端点环境变量**（`base_url_env`）实现劫持。

例如在拉起 **Claude Code** 子进程时，我们注入：
```bash
ANTHROPIC_BASE_URL=http://127.0.0.1:<local_port>
```
而在拉起 **Codex CLI** 时，我们注入：
```bash
OPENAI_BASE_URL=http://127.0.0.1:<local_port>/v1
```

> [!TIP]
> **反向代理的优点**：极其轻量、速度极快，**完全不需要进行复杂的 TLS 解密**。因为客户端和本地代理之间走的是纯 HTTP，不存在自签名证书报错问题。
> 
> **反向代理的局限**：必须满足两个前提：
> 1. 客户端支持通过环境变量修改 Base URL（例如有 `ANTHROPIC_BASE_URL`）；
> 2. 客户端只请求这单一域名（不访问其他鉴权或辅助域名）。

---

## 3. 正向代理 (Forward Proxy)：设立邮局中转站

### 🎯 什么是正向代理？
正向代理就像是**在系统的唯一出口设立了一个“邮局安检中转站”**。
我们不修改客户端的通讯录，客户端依然把信寄给 `https://generativelanguage.googleapis.com`。但是，我们在拉起子进程时，在系统层面告诉它：“你是一个受控环境，你所有的外发快递，必须先交由 `127.0.0.1:9123` 这个邮局代发”。

### 🔄 流量走向与流程图

```mermaid
sequenceDiagram
    participant Agent as Agent 客户端 (例如 Gemini CLI)
    participant LocalProxy as claude-tap 本地正向代理
    participant Upstream as 任意真实上游 (Google / Vertex AI 等)

    Agent->>LocalProxy: 1. 发送 CONNECT 隧道请求 (由于 HTTPS_PROXY 环境变量)
    Note over LocalProxy: 2. 使用本地 CA 进行 TLS 终结 (握手解密)
    Agent->>LocalProxy: 3. 传送明文 HTTP/SSE 数据 (被解密)
    Note over LocalProxy: 4. 记录 request
    LocalProxy->>Upstream: 5. 与真实上游建立 TLS 握手，发送请求
    Upstream-->>LocalProxy: 6. 返回加密的响应数据
    Note over LocalProxy: 7. 解密、记录并使用 SSEReassembler 重组 response
    LocalProxy-->>Agent: 8. 用本地自签名证书重新加密，返回给客户端
```

### 💻 代码落地与环境变量
正向代理核心逻辑在 [claude_tap/forward_proxy.py](file:///Users/youngcan/claude-tap/claude_tap/forward_proxy.py) 中。我们通过注入系统标准的代理环境变量（Proxy Envs）强行拦截：
```bash
HTTP_PROXY=http://127.0.0.1:<local_port>
HTTPS_PROXY=http://127.0.0.1:<local_port>
ALL_PROXY=http://127.0.0.1:<local_port>
```

> [!NOTE]
> **为什么 Gemini CLI 必须用正向代理？**
> 因为 Gemini/Google Code Assist 访问非常杂，涉及 `generativelanguage.googleapis.com`、`oauth2/v2/userinfo`、Vertex AI 端点以及 token 刷新等**多个域名**。反向代理只改一个 Base URL 就会漏掉其他请求。正向代理则可以“一网打尽”。

---

## 4. TLS 终结与 MITM 证书戏法 (关键难点)

因为 HTTPS 流量在传输层是完全加密的，如果代理人只是盲目地转发加密字节，我们根本无法看到大模型的 System Prompt 和 Tool Call。这就必须使用 **MITM（Man-in-the-Middle，中间人）** 的解密戏法：

### 🔑 假防伪标识（自签名证书）
1. **本地 CA 创生**：在启动代理前，[claude_tap/certs.py](file:///Users/youngcan/claude-tap/claude_tap/certs.py) 会在本地生成一个独一无二的 **根证书（CA 证书）**。
2. **动态签发**：当 Agent 客户端向代理发送 `CONNECT google.com` 请求时，本地代理会利用这个根证书，现场临时签发一张“假的” `google.com` 证书。
3. **TLS 终结 (TLS Termination)**：客户端拿着这张假证书与本地代理握手。只要客户端**信任**我们的本地 CA，握手就能成功。此时，原本端到端的加密在本地代理处被“终结”并被解密为明文。
4. **二次加密**：代理把内容记下来后，转过身，用标准的 HTTPS 与真实的谷歌服务器通信。

```
[Agent 客户端] <---(用假证书加密的通道)---> [claude-tap 代理] <---(用真证书加密的通道)---> [大模型真实上游]
                                          (在这里解密成明文)
                                            记录并保存 Trace
```

---

## 5. 打通信任链：让不同语言乖乖听话

如果客户端发现证书是“自签名的”且不信任，就会报 `CERT_HAS_EXPIRED` 或 `Self-signed certificate in certificate chain` 并崩溃。为了打通信任链，`claude-tap` 对不同运行语言的客户端做了定向注入：

### 🟢 Node.js 客户端（如 Cursor CLI, OpenCode）
Node.js 默认不认操作系统的证书链，它使用自己硬编码的受信任 CA 列表。
* **注入手段**：
  ```bash
  NODE_EXTRA_CA_CERTS=/path/to/local/ca.pem
  ```
* **效果**：强制 Node 运行时在启动时加载并信任我们生成的 CA 证书。

### 🐍 Python 客户端（如 Hermes）
Python 的 `requests` 和 `httpx` 等库使用 `certifi` 包作为信任库。
* **注入手段**：
  ```bash
  SSL_CERT_FILE=/path/to/local/ca.pem
  REQUESTS_CA_BUNDLE=/path/to/local/ca.pem
  ```
* **效果**：覆盖 Python 网络库的默认根证书路径，信任本地 CA。

---

## 6. Antigravity 与其他 Agent 的硬核特例处理

在落地真实 Agent 可观测性时，很多客户端并不守规矩，需要做很多定制化兼容：

### 🛸 1. Antigravity CLI (`agy`) 的三大特殊处理
Antigravity CLI 是 Google Code Assist 的原生命令行工具，其劫持难度极高，为此我们做了如下深度定制：

* **特殊处理 A：`CLOUD_CODE_URL` 桥接模型流量**
  * *痛点*：`agy` 由 Go 语言编写，其核心大模型请求（`/v1internal:streamGenerateContent`）**硬编码绕过了系统的 `HTTPS_PROXY`**。
  * *解决*：我们发现它会额外读取内部变量 `CLOUD_CODE_URL`。我们在拉起子进程时强行注入 `CLOUD_CODE_URL=http://127.0.0.1:<local_port>`，强行把大模型流式流量拉回到本地代理。
* **特殊处理 B：macOS Login Keychain（登录钥匙串）证书注入**
  * *痛点*：Go 语言的静态 TLS 栈在 macOS 下**完全不信任 `NODE_EXTRA_CA_CERTS` 等环境变量**，直接抛出 `x509: certificate signed by unknown authority` 并闪退。
  * *解决*：`claude-tap` 在首次检测到启动 `agy` 时，会自动运行 macOS 的 `security add-trusted-cert` 命令，将本地 CA 证书永久且安全地导入到当前用户的 **login keychain（登录钥匙串）** 中。
  * *加分项*：此操作仅限用户级 keychain，**不需要 `sudo` 权限**，不影响系统级全局证书库，安全且无侵入。
* **特殊处理 C：控制面指标与噪音过滤**
  * *痛点*：`agy` 运行时会以极高频率访问控制面接口（如 Unleash 特征开关 `/api/client/features`、分析指标 `/v1internal:recordTrajectoryAnalytics`），这些并发流量会严重稀释和打乱真正的 Turn 模型轮次。
  * *解决*：我们在 [claude_tap/dashboard.py](file:///Users/youngcan/claude-tap/claude_tap/dashboard.py) 中进行路径清洗和解析过滤，在 UI 渲染时默认聚合/隐藏非模型噪音，确保 Trace 界面清晰直观。

### 💻 2. Cursor CLI：本地 Transcript 导入（绕过 Protobuf 与文件锁冲突）
Cursor CLI 是本地可观测性中极其特殊的案例，其劫持流程分为“运行期时序抓包”和“退出期明文覆盖”两个阶段。

* **痛点 A：网络荷载二进制化 (Protobuf)**
  * *细节*：Cursor 与大模型上游通信不采用标准的 JSON 格式，而是使用自研且非公开的 **Protobuf (Protocol Buffers)** 二进制序列化协议。我们在正向代理中解密出来的流量全是无意义的二进制流，无法还原出对话内容。
* **痛点 B：实时轮询的文件锁冲突 (Database Lock & Buffer)**
  * *细节*：Cursor 运行时会将其聊天明文缓冲在内存中，并在失去焦点或切换会话时异步落盘到本地的 SQLite 数据库/日志文件中。在 IDE 运行期，系统会锁定此文件（持有 **Write Lock**）。如果我们试图在运行期用 File Watcher 实时强读它，极其容易触发 `database is locked` 错误，甚至引发客户端发生卡顿或崩溃。
* **解决：异步后处理 (Post-processing) 归口导入**
  * *具体实现*：
    1. **时序捕获**：在 Cursor 运行期间，正向代理依然会拦截并生成 Trace 记录。虽然 Body 内容是乱码，但它准确记录了请求的时间戳、时序、状态码及网络耗时。
    2. **日记导入**：当 Cursor 进程退出并释放文件写锁后，[claude_tap/cursor_transcript.py](file:///Users/youngcan/claude-tap/claude_tap/cursor_transcript.py) 会立刻被触发，读取落盘的 Transcript 日志，提取明文数据。
    3. **融合注入**：将明文数据覆盖合并到对应的 Trace 请求中。让最终的用户既能看到精确的时序网络包，又能看到完美的明文对话内容。

---

### 🏛️ 3. Hermes Agent：后台 Daemon 规避（阻断进程的“金蝉脱壳”）
Hermes Agent 使用 Python 编写，但其服务启动机制具有很强的逃逸特征，需要从命令行执行链层面切入拦截。

* **痛点：环境变量不继承（后台逃逸）**
  * *细节*：启动 Hermes 的网关服务通常使用 `hermes gateway start` 命令，该命令会在系统后台自动拉起一个常驻守护进程（Daemon）。守护进程启动时会进行会话重构，脱离当前的 Shell 会话，从而**丢失当前终端内注入的 `HTTPS_PROXY` 和本地 CA 证书等全部环境变量**。这导致模型流量直接脱轨，绕过代理流向公网。
* **解决：重写命令行参数（锁死在前台）**
  * *具体实现*：
    在 `claude-tap` 拉起子进程的瞬间，我们通过代码拦截了用户的启动参数。一旦检测到 `gateway start` 参数，我们会在管道传递前将其**自动改写为 `gateway run`**。
  * *效果*：`gateway run` 会阻止 Hermes 进程后台化，强行将其锁死在当前的终端 Shell 窗口中前台运行。这使得 Hermes 无法脱离环境变量的作用域，必须乖乖继承终端的 `HTTPS_PROXY` 设置，全部流量被完美拦截。

### 🖥️ 4. Codex App：Transcript 监听与自动 CDP 旁路证据（桌面端特例）
Codex CLI 可以像普通 CLI 一样通过 `OPENAI_BASE_URL` 进入反向代理；但 **Codex App** 是桌面应用，真正的模型链路藏在 App 自己的运行时与本地 app-server 后面。`claude-tap` 并不是它的父进程，不能像拉起 CLI 那样稳定注入 `OPENAI_BASE_URL` 或 `HTTPS_PROXY`。换句话说，这里不是“改通讯录”或“设邮局”，而是读取 Codex App 自己写下来的**寄件流水账**。

* **痛点 A：桌面 App 不一定经过可控代理**
  * *细节*：Codex App 的前端、Electron/Chromium 层、后台 app-server 和模型请求链路并不完全等价于命令行进程。即使尝试给 Chromium 设置代理，也可能只能看到登录、资源、遥测等辅助流量，模型请求仍然由后端进程直接处理。
  * *结论*：Codex App 不能承诺像 Claude Code/Codex CLI 代理模式那样 100% 捕获网络原始请求。它需要一个不同的观测入口。
* **解决 A：本地 JSONL Transcript 作为权威来源**
  * *具体实现*：
    1. Codex App 会把会话事件写入 `CODEX_HOME/sessions` 或 `~/.codex/sessions` 下的 JSONL 文件。
    2. `claude-tap --tap-client codexapp` 不启动 Codex，也不创建网络代理；它轮询这些 JSONL transcript 文件。
    3. Importer 读取 `session_meta`、`turn_context`、`response_item`、`event_msg` 等事件，把它们重建成 viewer 熟悉的 OpenAI Responses 形态：`CODEX_APP_TRANSCRIPT /v1/responses`。
    4. 每条记录会带上 `codex_app_session_id`，dashboard 里显示为 `Codex App`，transport 显示为 `codex-app-transcript`。
  * *效果*：你在 viewer 里仍然能按同一套方式看 System/Developer/User 输入、Tools、Tool Call、Tool Result、模型输出、Token 用量和缓存信息。
* **解决 B：Codex App query/transcript 对应独立 dashboard 记录**
  * *痛点*：Codex App 左侧会有多个会话页。如果把所有 transcript 都塞进同一个 claude-tap session，dashboard 会看起来像“一个巨型会话吞掉了所有页面”。
  * *解决*：`claude-tap` 按 Codex App 的 query/transcript 拆分顶层 trace session：每个 Codex App 会话页会成为 dashboard 上一行独立的 `Codex App` 记录。进入详情页后，viewer 再按真实用户输入拆成 `Query` / `用户输入` 分组，方便查看同一个 Codex App 页面里的多轮追问。重启监听器后，会用 `codex_app_session_id` 查找已有行，只追加新增记录，避免重复导入。
* **解决 C：CDP 默认自动补强，但不是代理主链路**
  * *具体实现*：`--tap-client codexapp` 启动后会自动尝试连接 `http://127.0.0.1:9238` 这类 Codex App debug endpoint，通过 Chrome DevTools Protocol 读取 WebSocket frame 证据。用户不需要选择或额外打开 CDP；debug endpoint 不存在时会静默跳过，Transcript 导入继续工作。
  * *边界*：CDP 是默认开启的证据补丁，不是第二套用户需要理解的 capture 模式。它能补充前端暴露出来的 WebSocket 证据，但不能强制桌面 App 的模型后端走代理。raw WebSocket event 数组仍受 `--tap-store-stream-events` 控制，避免把大量调试帧无脑写入 trace。

运行方式非常简单：

```bash
claude-tap --tap-client codexapp
```

如果你的 Codex App 使用了自定义 home 目录：

```bash
CODEX_HOME=/path/to/codex-home claude-tap --tap-client codexapp
```

启动后打开 dashboard（默认 `http://127.0.0.1:19527`）。当你在 Codex App 新建一个会话并发送第一条用户输入后，Codex App 写入 JSONL，`claude-tap` 就会把它导入为新的 `Codex App` 行；如果浏览器已经停在面板上但没有立刻刷新，点击右上角 `R` 即可重新拉取。

```mermaid
sequenceDiagram
    participant CodexApp as Codex App 桌面端
    participant Jsonl as 本地 JSONL Transcript (~/.codex/sessions)
    participant Tap as claude-tap codexapp listener
    participant Dashboard as claude-tap Dashboard
    participant CDP as CDP Debug Endpoint（自动探测）

    CodexApp->>Jsonl: 1. 写入 session_meta / response_item / token_count
    Tap->>Jsonl: 2. 轮询并读取新增 JSONL 行
    Note over Tap: 3. 重建为 Responses 风格 trace record
    Tap->>Dashboard: 4. 写入 traces.sqlite3 并按 query 拆分 dashboard session
    Tap-->>CDP: 5. 默认自动尝试连接，能连上就补充 WebSocket 证据
```

> [!NOTE]
> **Codex App 的观测边界**：Transcript import 是 `claude-tap` 的权威复盘来源；CDP 是自动补强的旁路证据。它能尽可能还原 Codex App 持久化下来的输入输出全集，但不应被描述成和反向/正向代理完全等价的网络级 100% MITM。


---

## 7. 核心机制速查表

| Agent 客户端 | 默认代理模式 | 核心拦截环境变量/手段 | 底层证书打通机制 | 典型模型请求 Path |
| :--- | :--- | :--- | :--- | :--- |
| **Claude Code** | Reverse | `ANTHROPIC_BASE_URL` | 无需证书解密 (走 HTTP) | `/v1/messages` |
| **Codex CLI** | Reverse | `OPENAI_BASE_URL` | 无需证书解密 (支持 WS) | `/v1/responses` |
| **Codex App** | Transcript-only | `CODEX_HOME/sessions` 或 `~/.codex/sessions`；自动 CDP 旁路补强 | 无需 CA；不做 TLS 终结 | `codex-app://sessions` → `/v1/responses` |
| **Gemini CLI** | Forward | `HTTPS_PROXY` | `NODE_EXTRA_CA_CERTS` | `/v1internal:streamGenerateContent` |
| **Antigravity** | Forward | `HTTPS_PROXY` + `CLOUD_CODE_URL` | **macOS Login Keychain 导入** | `/v1internal:streamGenerateContent` |
| **Hermes** | Forward | `HTTPS_PROXY` (改写为前台运行) | `SSL_CERT_FILE` | `/v1/chat/completions` |
| **Cursor** | Forward | 进程退后读取本地 transcript 文件 | 自动读取与格式转换 | `/v1/messages` 对应解析 |

---

## 8. 深度思考：本地代理的信任假设与安全边界

在梳理完代理的实现后，你可能会产生一个疑问：**大模型流量的拦截与加解密，在技术上竟然如此轻量且容易实现吗？这是否意味着 Agent 客户端的设计极不安全？**

这其实触及了计算机安全领域的一个经典命题：**本地执行特权与信任域假设的权衡。**

### 🔑 1. 本地执行（Local Privilege）的特权边界
在网络安全中，有一个黄金法则：**如果你已经拥有了目标机器的本地物理接触权，或者能够在其上以同等/更高权限运行代码，那么任何本地加固策略都是可以被绕过的。**

`claude-tap` 并不是在公网上进行恶意的中间人劫持（MITM），它本身就是被测试 Agent 的父进程，拥有注入环境变量、改写子进程启动参数（如 `ANTHROPIC_BASE_URL`）的完全控制权。由于父子进程共享操作系统本地的信任链，这种“拦截”在操作系统层面是完全合理且合法的。

### 🔌 2. 灵活性与绝对安全的工程妥协
理论上，Agent 客户端如果想要绝对防御本地代理劫持，方法非常简单：
* **禁止 HTTP 降级**：客户端硬编码只允许 `https://` 协议，拒绝访问任何 `http://127.0.0.1` 域名。
* **证书绑定（Certificate Pinning）**：在二进制代码中硬编码大模型官网（如 Anthropic 或 OpenAI）的 SSL 证书公钥指纹。即使本地注入了 `HTTPS_PROXY` 且操作系统导入了本地 CA，客户端在 TLS 握手阶段一旦发现证书指纹与内置指纹不符，便会立刻断开连接，彻底让代理加解密失效。

然而，几乎所有主流的 Coding Agent 都**主动选择不采用**这些限制，原因在于实际的软件工程场景需要保留灵活的定制空间：
1. **企业私有化网关与离线开发**：在企业内网中，开发者经常需要把 Agent 指向局域网内私有部署的模型服务（如 Ollama、企业自建的 API 中转网关等），这些服务通常只支持本地 HTTP。如果强行禁止 HTTP 或绑定证书，Agent 将在企业内网中寸步难行。
2. **企业安全审计防火墙**：大型企业的公网流量通常都需要经过企业自建的 SSL 终结代理进行合规审计。如果 Agent 不支持注入自定义 CA 证书（如 `NODE_EXTRA_CA_CERTS` 等），它在这些企业网络环境中将直接报错闪退，无法工作。
3. **localhost 的受信状态**：在操作系统的安全模型中，`127.0.0.1`（本地环回地址）数据流仅在操作系统内核协议栈内循环，不会离开物理网卡，因此安全级别极高，被各种编程语言的网络库默认视为受信任域。

### 📄 3. ca.pem 里面装了什么？数字证书的“通用语言”
在 `claude-tap` 运行正向代理时，核心产物之一是 `ca.pem`。它本质上是一个采用 **PEM (Privacy-Enhanced Mail)** 编码的纯文本文件：
```text
-----BEGIN CERTIFICATE-----
MIIF3jCCA0agAwIBAgIQCgEq... (Base64 编码数据)
-----END CERTIFICATE-----
```
这是遵循国际 **X.509 标准** 的数字证书表示法。里面主要写入了我们生成的根证书公钥、自签名数字签名，以及类似 `Issuer: claude-tap Root CA` 的发行元数据。因为这是全行业通用的密码学格式，所以无论是 Node.js、Python、Go 还是操作系统底层，都能完美读取并解析它。

### 🤝 4. 谁在校验谁？单向 TLS 的信任流向
在正向代理模式下，大模型服务端（如 Anthropic 官网）为什么会放行我们的中转请求？这源于 HTTPS 的 **单向 TLS 验证（One-Way TLS）** 机制。

在此机制中，信任流向是单向的：
* **前段连接（Agent ↔ 本地代理）**：Agent 作为客户端，本地代理作为服务端。为了让 Agent 信任本地代理，我们需要将本地 CA 证书临时塞入 Agent 的信任名单中。
* **后段连接（本地代理 ↔ 大模型服务端）**：本地代理作为客户端去连接大模型。大模型出示的是权威根机构（如 DigiCert、Let's Encrypt）签发的真实公网证书，本地代理使用系统自带的权威根证书库进行校验并放行。
* **服务端验证**：大模型服务端本身**绝不校验**本地代理的 TLS 证书。大模型在传输层是“单向验证”，它在应用层只认 HTTP Headers 中携带的 `Authorization: Bearer <API_KEY>`。只要 API Key 校验通过，服务端即认为请求合法。

因此，本地代理不需要生成让大模型服务器信任的 TLS 证书，我们只需要通过 API Key 通过其身份认证即可。

### 🔒 5. Go 语言的严格性：安全优先的设计哲学
在打通信任链时，我们发现 Node.js 客户端（通过 `NODE_EXTRA_CA_CERTS`）和 Python 客户端（通过 `SSL_CERT_FILE`）都可以轻而易举地通过进程级环境变量注入本地 CA。然而，由 Go 语言编写的 Antigravity CLI 却完全对这些环境变量免疫。

这并不是因为 Go 语言不认识 `ca.pem`，而是因为 **Go 语言的标准库采用了更为严谨、安全的默认安全设计（Secure by Default）**：
* **Node/Python 的隐患**：读取进程级环境变量（如 `SSL_CERT_FILE`）的门槛极低，不需要任何系统高权限。一旦当前终端环境被恶意脚本污染，攻击者便可以无声无息地注入恶意 CA，进而实施本机的流量监控。
* **Go 语言的 SystemCertPool 哲学**：Go 语言的 `crypto/x509` 网络库为了规避上述环境变量劫持漏洞，默认完全忽略非标准的 CA 环境变量。它在需要校验 HTTPS 连接时，**强制直接读取宿主操作系统的全局根证书库**（如 macOS 的 Keychain、Windows 注册表或 Linux 的 `/etc/ssl/certs`）。

这解释了为什么 `claude-tap` 对 Antigravity 的集成最为特殊：我们无法通过修改运行环境变量来让它信任本地 CA，而必须调用系统级 API，自动将其写入 macOS 当前用户的 **login keychain** 中。虽然这会触发系统的安全弹窗确认，但这是跨越 Go 语言严苛信任门槛的唯一路径。

---

> [!IMPORTANT]
> 理解了这套“劫持 + 终结 + 注入”的闭环设计，你就掌握了 `claude-tap` 整个项目的架构命脉。下次无论是排查抓包报错，还是新增支持一个新的 Coding Agent，你都能顺藤摸瓜，快速定位。
