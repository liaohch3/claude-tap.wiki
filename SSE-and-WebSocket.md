# 流式传输入门：SSE 与 WebSocket

本文是阅读 `claude-tap` Trace 之前的传输层教程。目标是建立两套模型：

1. **协议模型**：SSE 与 WebSocket 如何把模型输出从「一整包 JSON」变成「持续到达的事件」。
2. **观察模型**：这些事件在 `claude-tap` 里如何被重组、落库，以及在 viewer 里如何识别。

读完应能独立判断：一条记录走的是哪一种传输、重组发生在哪个模块、连接为什么会占资源、以及何种产品形态适合哪一种协议。拦截入口见 [[观察机制详解|How-Claude-Code-Is-Observed]]；流水线位置见 [[项目架构介绍|Architecture]]；拼好之后的阅读方法见 [[如何阅读一份 Trace|Reading-Traces]]。

---

## 目录

1. 一次请求为什么不够
2. SSE：基于 HTTP 的单向事件流
3. WebSocket：升级后的双向帧通道
4. 能力对照
5. 在 claude-tap 中的位置
6. 在 Trace 中识别
7. 连接模型、性能与资源
8. 工程选型
9. 本项目中的例外

---

## 1. 一次请求为什么不够

经典 HTTP 的语义是：**一次请求对应一次完整响应**。客户端发出 `POST`，服务器把 body 写完，连接上的这一轮就结束。这对「查询余额」「提交表单」足够；对 Coding Agent 不够。

Agent 与模型的一回合通常包含：

- 文本增量（token 一个接一个到达）
- 可选的 thinking / reasoning 片段
- 中途出现的 `tool_use` / `function_call`
- 结束时的 `usage` 与 stop reason

若等模型全部生成完毕再返回，用户界面无法边生成边显示，代理也无法在中途观察。因此模型 API 普遍采用 **流式传输**（streaming）：响应在逻辑上仍是「这一轮」，物理上却拆成一串按时序到达的事件。

在 `claude-tap` 支持的客户端里，网络侧可读对话主要落在两种标准协议上：

| 协议 | 全称 | 传输形态 |
| :--- | :--- | :--- |
| **SSE** | Server-Sent Events（服务器推送事件） | 保留 HTTP 请求/响应；响应体按行持续推送 |
| **WebSocket** | WebSocket | 先用 HTTP 做协议升级，之后改用双向帧 |

二者解决同一类问题——让生成中的结果尽早可见——但方向、生命周期和运维模型不同。后面各节先把协议本身讲清楚，再映射到本项目的模块与 Trace 字段。

---

## 2. SSE：基于 HTTP 的单向事件流

### 2.1 协议位置

SSE 仍然是 HTTP。客户端发出普通请求（Agent 场景里几乎都是 `POST`），服务器返回：

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
```

此后这条响应**不结束**，服务器按 [SSE 文本格式](https://html.spec.whatwg.org/multipage/server-sent-events.html) 写入事件。客户端（以及中间的观察代理）按行解析，直到服务器关闭响应，或客户端主动断开。

方向是单向的：服务器推，客户端收。客户端若要发送新的用户消息、工具结果或取消指令，需要另开 HTTP 请求，或直接断开当前请求。

### 2.2 事件格式

最小单元是「一行字段 + 空行结束」：

```text
event: content_block_delta
id: 42
data: {"type":"content_block_delta","delta":{"text":"你好"}}

```

常见字段：

| 字段 | 作用 |
| :--- | :--- |
| `event` | 事件名。Anthropic 用 `content_block_delta`、`message_stop` 等；OpenAI Chat Completions 常省略，只保留 `data` |
| `data` | 载荷，多为 JSON。一条逻辑事件可以拆成多行 `data:`，解析时再拼接 |
| `id` | 事件编号。标准客户端可用 `Last-Event-ID` 续传；模型 API 并不都实现 |
| `retry` | 建议重连间隔（毫秒） |
| `:` 开头 | 注释。常作心跳（`: ping`），防止中间设备因空闲断连 |

`claude-tap` 的 `sse.py`（SSEReassembler，SSE 重组器）按厂商事件名把增量累加回完整结构，例如：

- Anthropic Messages：`content_block_delta` → text / thinking / tool_use
- OpenAI Chat Completions：`choices[].delta`
- OpenAI Responses：`response.*` 与 output item 累加
- Google Gemini / Code Assist：`candidates[].content.parts` + usage

viewer 展示的是重组后的 request / response body，而不是原始 `data:` 行。需要核对现场时，再打开 stream events。

### 2.3 生命周期

```mermaid
sequenceDiagram
    participant Agent as Agent 客户端
    participant Proxy as claude-tap 代理
    participant API as 模型上游

    Agent->>Proxy: POST /v1/messages
    Proxy->>API: 转发同一请求
    API-->>Proxy: 200 text/event-stream
    loop 生成过程
        API-->>Proxy: data: delta
        Note over Proxy: sse.py 累加
        Proxy-->>Agent: 原样转发该行
    end
    API-->>Proxy: 关闭响应
    Note over Proxy: 写出完整 Trace record
    Proxy-->>Agent: 关闭响应
```

一轮 SSE 的寿命通常等于**这一次生成**：从发出 prompt 到 `message_stop` / `[DONE]`。生成结束，连接关闭。下一轮用户输入会再开一条 HTTP 流。

本项目中常见的 SSE 路径：

- Claude Code：`POST /v1/messages`
- 多数 Chat Completions 客户端：`POST /v1/chat/completions`
- Codex CLI 的 reverse 默认路径（见 §9）
- Antigravity 模型流：`/v1internal:streamGenerateContent?alt=sse`

### 2.4 浏览器实现上的一个事实

浏览器内建的 `EventSource` 只支持 GET，不能携带复杂 JSON body。面向浏览器的 AI 对话产品因此很少使用裸 `EventSource`，而是用 `fetch()` 读取 `ReadableStream`，再按 SSE 或 NDJSON 拆行。文档和代码里仍把这种形态称为 SSE，指的是**响应格式与单向推送语义**，不是特指 `EventSource` API。

---

## 3. WebSocket：升级后的双向帧通道

### 3.1 协议位置

WebSocket 的第一跳仍是 HTTP，但目的是**升级**，而不是完成一次业务请求：

```http
GET /backend-api/codex/responses HTTP/1.1
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: ...
Sec-WebSocket-Version: 13
```

服务器若同意，返回 `101 Switching Protocols`。此后这条 TCP 连接改走 WebSocket 帧（frame），不再解释为 HTTP 请求/响应。双方都可以在任意时刻发送文本帧或二进制帧。

### 3.2 帧与业务消息

协议层的帧只负责分片、掩码和关闭。业务语义由应用自己定义。Codex 使用的 Responses 会话里，同一条连接上会出现：

- 客户端发出的 `instructions` / `input` / `tools`
- 服务器推回的 output item、`usage`、状态变更
- 会话过程中的取消、工具结果回填等后续消息

因此 WebSocket 记录不能只保存那一次 101 握手。`claude_tap/ws_proxy.py` 的职责是：

1. 识别 `Upgrade: websocket`
2. 在客户端与上游之间双向转发帧
3. 从帧序列重建 request / response body
4. 必要时保留 `ws_events`，供核对原始时序

一条 Codex WebSocket 回合在原始层可能包含成千上万个 `ws_events`；viewer 默认展示重建后的 Responses 字段。

### 3.3 生命周期

```mermaid
sequenceDiagram
    participant Agent as Agent 客户端
    participant Proxy as claude-tap 代理
    participant API as 模型上游

    Agent->>Proxy: GET + Upgrade: websocket
    Proxy->>API: 建立上游 WebSocket
    API-->>Proxy: 101 Switching Protocols
    Proxy-->>Agent: 101 Switching Protocols
    loop 会话期间
        Agent->>Proxy: 业务帧
        Proxy->>API: 转发
        API-->>Proxy: 业务帧
        Note over Proxy: ws_proxy.py 重建 body
        Proxy-->>Agent: 转发
    end
```

WebSocket 的寿命常常等于**整段会话**，而不是单次生成。连接上可以发生多轮问答，直到一方发送 close 帧，或中间网络断开。心跳（ping/pong）用来抵抗 NAT 与负载均衡对空闲连接的回收。

本项目中会稳定遇到 WebSocket 的，主要是 Codex（OAuth / forward 场景）以及部分 Pi 会话。

---

## 4. 能力对照

| 维度 | SSE | WebSocket |
| :--- | :--- | :--- |
| 方向 | 服务器 → 客户端 | 双向 |
| 与 HTTP 的关系 | 一次 HTTP 响应的持续写入 | HTTP 升级后的独立协议 |
| 客户端在本轮再发送 | 另开 HTTP，或断开当前请求 | 在同一连接上发送新帧 |
| 载荷 | 文本事件；二进制需编码 | 文本帧与二进制帧 |
| 标准重连 | `Last-Event-ID` / 再发请求 | 应用层自行实现 |
| 本项目重组模块 | `claude_tap/sse.py` | `claude_tap/ws_proxy.py` |
| 捕获失败时的典型外观 | 有请求，response 为空或只有半截 delta | 只有 101 握手，没有重建后的 body |

两种协议都可以承载「模型边生成边输出」。差别不在「谁更实时」——token 到达间隔由模型推理决定——而在**这一轮之后，连接还要不要继续为下一次交互服务**。

---

## 5. 在 claude-tap 中的位置

[[项目架构介绍|Architecture]] 把观察入口画成三扇门。SSE 与 WebSocket 只出现在走代理的门上：

| 入口 | 传输 | 重组 |
| :--- | :--- | :--- |
| 门 A · 反向代理 | 默认 HTTP/SSE | `sse.py` |
| 门 B · 正向代理 | HTTP/SSE 或 WebSocket | `sse.py` 或 `ws_proxy.py` |
| 门 C · Cursor transcript | 不走这两种协议 | `cursor_transcript.py` 读本地 JSONL |

一次 `claude-tap` 进程只开一扇门。重组发生在「捕手」之后、「档案库」之前：代理看到明文流，把碎片累加成一条 Trace record，再交给 `TraceWriter`。Dashboard 与导出消费的是这条 record，而不是原始行或原始帧。

分工可以记成三层，且不要互相替代：

| 层 | 决定什么 | 文档 |
| :--- | :--- | :--- |
| 入口 | 流量是否进入本地观察 | [[观察机制详解|How-Claude-Code-Is-Observed]] |
| 传输 | 碎片按何种协议到达、由谁重组 | 本文 |
| 展示 | 重组后的 System / Messages / Tools / Response 如何阅读 | [[如何阅读一份 Trace|Reading-Traces]] |

---

## 6. 在 Trace 中识别

### 6.1 判定顺序

对侧栏里的一条记录，按字段而不是按 Turn 文案判断：

1. **`transport`**  
   `websocket` 即 WebSocket。`cursor-transcript` 不属于本节两种协议。其余模型 `POST` 多数为 HTTP/SSE。
2. **请求头**  
   `Content-Type` 或 `Accept` 含 `text/event-stream` → SSE。出现 `Upgrade: websocket` 后，后续应有帧与重建 body，而不应止于 101。
3. **Path**  
   `/v1/messages`、`/v1/chat/completions`、`alt=sse` 多为 SSE。Codex 的 `/v1/responses` 或 `backend-api` 路径两种都可能，必须以 `transport` 与 Upgrade 为准。
4. **正文**  
   viewer 默认展示重组结果。核对现场再打开 stream events 或 `ws_events`。

侧栏 Turn 跳号、大量 metrics / features，优先按「未进代理或被标成 auxiliary」处理，见 [[FAQ]]。传输协议本身不会制造跳号。

### 6.2 同名的两条 SSE

仓库与文档里「SSE」出现在两个完全不同的位置。混用会导致「Dashboard 在推事件，为什么 Trace 是空的」。

| | 模型 API 的 SSE | Dashboard 的 SSE |
| :--- | :--- | :--- |
| 端点 | 上游 `/v1/messages` 等 | 本机 `http://127.0.0.1:19527` 的 `/events`、`/dashboard/events` |
| 方向 | Agent ↔ 模型（经本地代理） | 浏览器 ↔ `claude-tap` |
| 载荷 | token / thinking / tool_use 碎片 | 已经写入档案库的 Trace record |
| 处理模块 | `sse.py` | 浏览器直接消费，刷新会话列表 |

Live 面板依赖第二条。第一条没有成功捕获时，第二条没有可广播的内容。Architecture 总图里 `Live --> Browser` 标注的是 Dashboard SSE。

### 6.3 捕获不完整时

| 现象 | 更可能的原因 | 下一步 |
| :--- | :--- | :--- |
| 完全没有模型请求 | 流量未进代理 | [[观察机制详解|How-Claude-Code-Is-Observed]] |
| 有 POST，response 空或半截 | SSE 中途断开，或重组未覆盖该事件名 | 看 stream events 与 `sse.py` 支持列表 |
| 只有 `Upgrade` / 101 | WebSocket 帧未转发或未重建 | [[FAQ]]、[[案例笔记|Case-Studies]] 中的 Codex WebSocket |
| `transport=cursor-transcript` | 本来就不是网络流 | 观察机制 §6.2 |

---

## 7. 连接模型、性能与资源

协议解析本身几乎从不构成瓶颈。把同等体积的 token 写成 SSE 行或 WebSocket 帧，CPU 与带宽差异远小于模型推理。需要单独建模的是**连接**：条数、寿命、以及服务器是否必须记住连接落在哪一个实例上。

### 7.1 一条连接占用什么

无论 SSE 还是 WebSocket，一条活着的 TCP 都占用：

- 操作系统文件描述符
- 内核与用户态的收发缓冲
- 代理或应用里的会话对象

空闲时二者数量级相同。差异来自产品把连接用成「一轮生成」还是「整个在线房间」。

| | 常见 SSE 部署 | 常见 WebSocket 部署 |
| :--- | :--- | :--- |
| 连接寿命 | 单次生成开始到结束 | 进入会话后一直保持，靠心跳续命 |
| 并发计量 | 正在流式输出的请求数 | 当前在线连接数（含未在生成的） |
| 水平扩展 | 下一轮可调度到任意实例 | 通常需要粘滞会话，或集中式连接登记 |
| 附加成本 | 关闭网关对响应的缓冲；必要时心跳注释 | Upgrade 支持、ping/pong、重连与消息重放 |

同一万名用户：若每人只在生成时占用一条 SSE，同时在线生成可能只有数百条连接。若打开产品即建立一条 WebSocket，则在线人数等于连接数，即使大多数人只在阅读历史。

因此资源差异首先来自**连接模型**，而不是协议商标。若把 SSE 做成「页面打开后永不关闭的推送通道」，其占用会接近长连接房间；若把 WebSocket 做成「每次生成新建、结束后关闭」，其占用会接近短流式请求。后者少见，因为失去了双向长会话的收益。

### 7.2 服务器

- **内存与连接表**：按在线人数持有连接时，长会话 WebSocket 更贵。按「正在生成的回合」持有时，SSE 通常更瘦。
- **CPU**：行解析与帧解析都不是选型依据。
- **网关**：SSE 走标准 HTTPS，便于 CDN 与常规负载均衡；中间层若缓冲响应，增量会积成一次刷出，需要 `X-Accel-Buffering: no` 一类关闭缓冲的设置。WebSocket 要求网关支持 Upgrade；空闲连接会被 NAT 或负载均衡断开，必须心跳。多实例时还要解决「同一用户的帧打到同一进程」。
- **取消**：SSE 的常见实现是客户端中止 HTTP 请求，服务器发现对端关闭后停止生成。WebSocket 需要应用层 `cancel` 消息；连接本身往往继续为后续回合服务。

`claude-tap` 作为本地代理时，门 A/B 上每一条正在流式转发的连接都会占用一份缓冲。WebSocket 路径额外保存帧序列以便重建。这解释了「只有握手」为何会丢失整轮上下文，但不规定上游产品应当采用哪种协议。

### 7.3 浏览器与原生客户端

界面上的流式气泡可以相同。运行时栈并不相同。

浏览器：

- 见 §2.4，AI 对话使用 `fetch` 流而不是 `EventSource`。
- HTTP/1.1 对同一域名大约限制 6 条并发连接。聊天、通知、仪表盘各占一条 SSE 时可能互相阻塞。HTTP/2 多路复用后缓解。WebSocket 不占用这条 HTTP/1.1 配额，但仍占用 TCP。
- 取消生成时，中止 `fetch` 只结束当前 HTTP 流。关闭 WebSocket 则结束整条会话通道，恢复需要重新握手。
- 页签休眠或系统睡眠会导致两种连接断开。SSE 的下一轮是一次新的 POST；WebSocket 必须实现重连、续会话与未确认消息处理。

原生 App 与 CLI：

- 两种协议都有成熟客户端库，语言层没有「只能用其中一个」的限制。
- 移动网络切换与锁屏会打断长连接。带心跳的 WebSocket 在待机阶段通常比「仅在生成时打开的 HTTP 流」更耗电。
- 音频 PCM、图片分块等二进制载荷更适合 WebSocket；SSE 以文本事件为主，二进制需要额外编码。

对纯文本对话，用户可感知的差异很小。对连接生命周期、取消语义、耗电和二进制通道，差异是机制性的，而不是观感上的。

---

## 8. 工程选型

选型依据是**交互是否必须在同一条连接上双向持续发生**，而不是「是否足够实时」。

适合 SSE 的形态：

- 回合制问答：一次用户提交，一次流式回答，回答结束即关闭
- 需要按请求做鉴权、限流、计费和分布式追踪（一轮对应一个 request id）
- 需要让取消生成等于中止 HTTP
- 需要经过常规 HTTPS 负载均衡与 CDN
- 需要与公开的 Anthropic Messages / OpenAI Chat Completions 流式协议对齐

适合 WebSocket 的形态：

- 同一条连接上连续发生多轮，并夹杂服务端主动推送
- 生成过程中客户端频繁回传：工具结果、打断、语音分片
- 房间态：在线状态、协同光标、多人广播
- 文本与二进制需要在同一通道复用

两种协议都能实现「逐 token 显示」。为降低首字延迟而改用 WebSocket，通常不会得到可测量的收益；首字延迟由排队与推理决定。

映射到本项目观察到的客户端：Claude Code 的 Messages 回合与 SSE 的生命周期一致；Codex 的 Responses 会话需要在一条连接上推状态与后续事件，因此出现 WebSocket；Cursor 的对话不从这两种网络协议读取，见下一节。

---

## 9. 本项目中的例外

- **Cursor** 的对话来自本机 `~/.cursor/projects/*/agent-transcripts/*.jsonl`，`transport` 为 `cursor-transcript`。不启动代理，也不经过 `sse.py` / `ws_proxy.py`。见观察机制 §6.2。
- **Amazon Bedrock** 常见 **EventStream**（事件流，二进制分帧）。它既不是 SSE，也不是 WebSocket。解码发生在 viewer / export 侧。
- **Codex CLI reverse 默认**注入 `supports_websockets=false`，因此默认捕获到的是 HTTP/SSE。WebSocket 出现在其他客户端或 forward 场景。会话结构见 [[Codex CLI 工作机制|Codex-Working-Mechanism]]。
- **gRPC** 流式不在本文展开。新增客户端若 wire 为 gRPC，按 [[新增 Agent 支持方法论|Adding-New-Agent]] 单独处理。

延伸阅读：[[案例笔记|Case-Studies]] 中的 Codex WebSocket 说明了「只处理 HTTP、不处理 Upgrade」时会丢掉整轮 Responses 上下文。
