# 流式传输入门：SSE 与 WebSocket

打开一份 `claude-tap` Trace，侧栏里常会看到 `sse`、`websocket`，或一条只有握手、没有正文的请求。这两个词不是厂商私货，而是模型 API 把「边生成边往外推」送出来的两种管子。

本页只讲概念和「在 viewer 里怎么认」。拦截入口见 [[观察机制详解|How-Claude-Code-Is-Observed]]；拼好之后怎么破案见 [[如何阅读一份 Trace|Reading-Traces]]；`sse.py` / `ws_proxy.py` 覆盖哪些事件形态见 [[项目架构介绍|Architecture]]。

---

## 1. 为什么总碰到这两个词

普通 HTTP 像寄一封信：问一句，等整封回信写完再拆。  
Agent 对话像现场口播：字一个一个出来，thinking、tool_use 也可能中途插入。

所以模型流量很少「等全部生成完再返回」，而是 **流式传输**（streaming）。在本项目支持的客户端里，绝大多数可读网络对话走下面两条：

| 名词 | 中文理解 | 管子 |
| :--- | :--- | :--- |
| **SSE**（Server-Sent Events，服务器推送事件） | 单向直播 | 还是 HTTP，响应一直开着，服务器按行推事件 |
| **WebSocket** | 双向专线 | 先 HTTP 升级，之后双方用帧来回说话 |

`claude-tap` 的价值之一，就是把这些碎片拼回 viewer 里的一轮：`System` / `Messages` / `Tools` / `Response` / `Usage`。

---

## 2. 比喻：电台和电话

```text
SSE（电台）
  你 --HTTP 请求--> 模型
  你 <--事件流------ 模型     只能这一侧推

WebSocket（电话）
  你 <======= 帧 =======> 模型   两边都能推
```

- **SSE**：你点一首歌（发出请求），电台开始播。你要插话，得另打一通电话（再开一个 HTTP）。
- **WebSocket**：接通后同一条线可以打断、补工具结果、继续推下一截。

阅读 Trace 时，先认管子，再看拼好的正文。管子不同，因果读法一样。

---

## 3. SSE：模型还在说话

典型请求仍是 `POST /v1/messages` 这类 HTTP。响应头常有：

```http
Content-Type: text/event-stream
```

正文按行推进，例如：

```text
event: content_block_delta
data: {"type":"content_block_delta","delta":{"text":"你好"}}
```

空行表示一条事件结束。客户端（以及 `claude-tap`）按行解析，把 `delta` 累加成完整 text / thinking / tool_use。

本项目里常见走 SSE 的路径：

- Claude Code：`/v1/messages`
- 多数 Chat Completions 客户端
- Codex CLI 在 **reverse 默认路径**（会关掉 WebSocket，主动走 HTTP/SSE）
- Antigravity 模型流：`/v1internal:streamGenerateContent?alt=sse`

代码：`claude_tap/sse.py`（SSEReassembler，SSE 重组器）。

看 Trace 时：`transport` 多为 HTTP/SSE；viewer 里看到的是拼好的 body，不是原始那一堆 `data:` 行。

---

## 4. WebSocket：一条线上来回说话

典型先发普通 HTTP，带升级头：

```http
GET /...  Upgrade: websocket
```

握手成功后，这条连接改走 WebSocket 帧，不再是「一次请求一次响应」。Codex 的 Responses 会话就常长这样：同一条线上推 `instructions` / `input` / `tools`，再推回 `output` / `usage`。

`claude-tap` 不会只记那一次 `101 Switching Protocols`。`claude_tap/ws_proxy.py` 会：

1. 识别 `Upgrade: websocket`
2. 双向转发帧
3. 从帧里重建 request / response body
4. 需要时留下 `ws_events`

本项目里会碰到 WebSocket 的，主要是 Codex（尤其 OAuth / forward）和部分 Pi 会话。

看 Trace 时：`transport` 为 `websocket`。若只有握手、没有重建后的 `instructions` / `output`，多半是帧没记全，不是模型没说话。

---

## 5. 对照

| | SSE | WebSocket |
| :--- | :--- | :--- |
| 方向 | 服务器 → 客户端 | 双向 |
| 底层 | 普通 HTTP 长响应 | HTTP 升级后的独立协议 |
| 客户端再说话 | 新开 HTTP 请求 | 在同一条连接上发帧 |
| 本项目重组 | `sse.py` | `ws_proxy.py` |
| viewer 里认 | `text/event-stream`、Anthropic/OpenAI/Gemini 事件名 | `Upgrade: websocket`、`transport=websocket` |
| 漏了会长什么样 | 有请求、response 空或只有半截 delta | 只有握手，没有 Responses body |

排查口诀：先确认流量进了代理，再确认管子被重组。入口问题看 [[观察机制详解|How-Claude-Code-Is-Observed]]；只有握手看 [[FAQ]] 和 [[案例笔记|Case-Studies]] 里的 Codex WebSocket。

---

## 6. 打开 Trace 怎么认

按这个顺序看一条记录：

1. **`transport`**：`cursor-transcript` 不是这两条管子（见下节）。`websocket` 走专线。其余模型 POST 多半是 HTTP/SSE。
2. **请求头**：`Accept` / `Content-Type` 含 `text/event-stream` → SSE；出现 `Upgrade: websocket` → 后面应有帧，不应只有 101。
3. **Path**：`/v1/messages`、`/v1/chat/completions`、`alt=sse` 多为 SSE；Codex `/v1/responses` 或 backend-api 路径可能是 SSE，也可能是 WebSocket。
4. **正文**：viewer 展示的是重组结果。SSE 的原始行、WebSocket 的原始帧默认不必逐条读；要核对现场再看 stream events / `ws_events`。

侧栏 Turn 跳号、只有 metrics 没有模型请求，仍然先当「没进代理或被标成 auxiliary」，不要先怀疑 SSE 定义。

---

## 7. 两个都叫 SSE，不是同一条流

wiki 和代码里「SSE」会出现两次，不要混：

| | 模型 API 的 SSE | Dashboard 的 SSE |
| :--- | :--- | :--- |
| 谁连谁 | Agent ↔ 上游模型（经本地代理） | 浏览器 ↔ `claude-tap` Dashboard |
| 端口/路径 | 上游的 `/v1/messages` 等 | 本机 `http://127.0.0.1:19527` 的 `/events`、`/dashboard/events` |
| 推的是什么 | token、thinking、tool_use 碎片 | 已经落库的那条 Trace record |
| 谁重组 | `sse.py` | 浏览器直接消费事件，刷新会话列表 |

Live 面板「边跑边看」，靠的是第二条。第一条没抓住，第二条也没有可播的内容。

---

## 8. 本项目里的边界

- **Cursor** 不走这两条管子。对话来自本机 `agent-transcripts` JSONL，`transport: cursor-transcript`。见观察机制 §6.2。
- **Bedrock** 常见的是 **EventStream**（事件流，一种二进制分帧），不是 SSE，也不是 WebSocket。viewer / export 侧单独解码。
- **Codex CLI reverse 默认**会注入 `supports_websockets=false`，所以默认抓到的是 HTTP/SSE。WebSocket 出现在其他客户端或 forward 场景；细节见 [[Codex CLI 工作机制|Codex-Working-Mechanism]]。
- 本页不展开 gRPC。新增客户端时若 wire 是 gRPC，按 [[新增 Agent 支持方法论|Adding-New-Agent]] 单独处理。

> [!TIP]
> 记住分工：**入口**决定流量进不进得来，**管子**决定碎片怎么拼，**viewer** 决定拼好之后怎么读。认管子只看 `transport` 和握手头，不要从 Turn 文案反推协议。
