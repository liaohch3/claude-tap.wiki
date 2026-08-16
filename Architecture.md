# 项目架构介绍：可观测性“数据工厂”的流水线

`claude-tap` 的内部架构是一座**数据工厂**：进货门有三扇，彼此不相连；进门之后共用同一间档案库和展览馆。一次 `claude-tap` 只开其中一扇门。

下面先看总图，再按四大车间拆模块。**Global Monitor** 不捕包，只改配置，让以后启动的 Claude / Codex 自己走进门 A，见文末补充。

---

## 整体数据流水线

先认入口，再认汇合。门 A / B 要经过捕手和拼图；门 C 跳过这两步，直接写档案。

```mermaid
flowchart TB
    subgraph Doors["进货门：一次只走一扇"]
        direction LR
        subgraph DoorA["门 A · 反向代理"]
            A1["改 Base URL 拉起 Agent"] --> A2["proxy.py"] --> A3["sse.py 拼 HTTP/SSE"]
        end
        subgraph DoorB["门 B · 正向代理"]
            B1["HTTPS_PROXY + MITM"] --> B2["forward_proxy.py"] --> B3["sse.py 或 ws_proxy.py"]
        end
        subgraph DoorC["门 C · Cursor transcript"]
            C1["本机 agent-transcripts JSONL"] --> C2["cursor_transcript.py"]
        end
    end

    A3 --> Writer
    B3 --> Writer
    C2 --> Writer

    subgraph Shared["共用：档案库 + 展览馆"]
        Writer["TraceWriter / trace_store.py"] --> DB[("traces.sqlite3")]
        Writer --> Live["live.py"]
        Live -->|"Dashboard /events（不是模型 SSE）"| Browser["Dashboard + Viewer"]
        DB --> Export["export.py → .ctap / html"]
        Browser --> Norm["System / Messages / Tools / Response / Usage"]
    end
```

读图：

1. **三条进货门不相连。** `claude-tap`（Claude）走门 A；`--tap-client gemini` 走门 B；`--tap-client cursor` 走门 C。不会在中间汇进同一个「代理模式」菱形再分流。
2. **真正黏在一起的是仓库。** 不论哪扇门，变成 Trace record 之后都是同一套 Writer → SQLite → Live → Dashboard。
3. **Live 不是从 DB 读出来再推。** `TraceWriter.write()` 先 `append_record`，再用同一份内存 record 调用 `live_server.broadcast()`。DB 主要用于历史列表、刷新和导出。
4. **Dashboard 的 `/events` 是展厅广播**，和门 A/B 里模型 API 的 SSE 不是同一条流。见 [[流式传输入门：SSE 与 WebSocket|SSE-and-WebSocket]] §6.2。
5. **Global Monitor** 不出现在上图：它只改 `~/.claude` / `~/.codex`，让后续新进程自己走进门 A。
6. 工作目录 `.traces/` 只做 legacy 一次性导入，不是主写入路径。

门 A/B 内部的证书、兼容补丁、事件形态，以及门 C 的轮询细节，写在下面四个车间里。

---

## 第一车间：捕手（Proxy Layer）

**职责**：在门口捕获出站流量，默认尽量透传。

### 反向代理 — `claude_tap/proxy.py`

- **原理**：把支持 Base URL 覆盖的客户端指到本地明文 HTTP 监听地址（例如 `ANTHROPIC_BASE_URL=http://127.0.0.1:<port>`）。
- **特点**：本地链路无 TLS 终结开销；代理到真实上游时仍走 HTTPS。
- **典型客户端**：Claude Code、Codex CLI（默认 reverse）。

### 正向代理 — `claude_tap/forward_proxy.py`

- **原理**：注入 `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY`（大小写各一份），对 CONNECT 做 TLS 终结，明文记录后再与真实上游建连。
- **证书**：`claude_tap/certs.py` 生成本地根 CA，按 hostname 动态签发叶子证书。
- **典型客户端**：Gemini、Codex App、Antigravity、Hermes、OpenCode 等。

### 兼容补丁（不是“永不改包”）

代理层在少数上游兼容场景会改 body/header/query，例如：

- DeepSeek Anthropic：规范化 `metadata.user_id`
- Bedrock gateway：去掉上游不支持的字段 / adaptive thinking
- capture-only：合成假响应并跳过上游（用于 prompt 导出）

这些改写应被视作**文档化的兼容补丁**，而不是无差别篡改。

---

## 第二车间：拼图师（Reassembler Layer）

**职责**：把流式碎片还原成可分析的完整 JSON。SSE 与 WebSocket 是什么、在 Trace 里怎么认，见 [[流式传输入门：SSE 与 WebSocket|SSE-and-WebSocket]]。

### SSE — `claude_tap/sse.py`

至少覆盖：

1. **Anthropic Messages**：`content_block_delta` → text / thinking / tool_use
2. **OpenAI Chat Completions**：`choices[].delta`
3. **OpenAI Responses API**：`response.*` / output item 累加（Codex 主路径）
4. **Google Gemini**：`candidates[].content.parts` + usage

另有 Bedrock eventstream 等二进制帧路径在 viewer/export 侧解码。

### WebSocket — `claude_tap/ws_proxy.py`

双向 relay，并从帧中还原类似 Responses API 的 Input / Tools / Output / Usage。

注意：Codex CLI 在 **reverse 默认路径**会注入 `supports_websockets=false`，主动走 HTTP/SSE；WS 能力仍用于其他客户端或 forward 场景。

---

## 第三车间：档案库（Store Layer）

**职责**：高并发、可失败隔离地落盘。

### 路径与文件

| 项 | 实际值 |
|----|--------|
| 默认 DB | `~/.local/share/claude-tap/traces.sqlite3` |
| 覆盖变量 | `CLOUDTAP_DB` 或 `XDG_DATA_HOME/claude-tap/` |
| Schema | `SCHEMA_VERSION = 4` |
| Legacy 目录 | `./.traces`（一次性导入，不是主写入路径） |

### Schema 演进

- 早期：直接写 JSONL，遇二进制 / ANSI / 裸换行易损坏整行。
- 现：SQLite 事务写入 `records`；大 payload 抽到 `record_blobs`，按 sha256 去重，`records.payload_json` 可只存 ref envelope。

### 失败隔离

`append_record` 失败时只记 `dropped_trace_records` 并告警，**不阻断代理转发**——照相机不能拖垮被观察对象。

### Cursor：本地 transcript 监听

Cursor CLI / IDE 不经过代理车间。`cursor_transcript.py` 轮询本机

`~/.cursor/projects/*/agent-transcripts/*.jsonl`

把新步骤写成 `transport: cursor-transcript` 的 Trace 记录，经同一套 Writer 进 SQLite 和 Live Dashboard。

- 一条 Cursor 对话 JSONL 对应一个独立 tap session
- 默认约每秒同步一次；Cursor 把该步刷到磁盘后，dashboard 才会看到
- 不启动 HTTPS 代理，不签发本地 CA

---

## 第四车间：展览馆（Viewer Layer）

**职责**：把各厂商协议翻译成统一概念并渲染。

### 归一化概念

- `System` / `Messages` / `Tools` / `Response` / `Usage`

实现是双层的：

- Python（`viewer.py`）：sidebar 元数据、usage 归一、Bedrock 解码等
- 浏览器 JS（`viewer_assets/*.js`）：System / Messages / Tools / Response 详情渲染

### Live / Dashboard — `claude_tap/live.py` + `shared_dashboard.py`

- SSE 端点：`/events`、`/dashboard/events`（这是 Dashboard 推 Trace 的通道，不是模型 API 的 SSE；见 [[流式传输入门：SSE 与 WebSocket|SSE-and-WebSocket]] §7）
- 默认共享面板端口：`19527`
- 多会话可共用一个 dashboard 子进程

### 导出 — `claude_tap/export.py`

| format | 用途 |
|--------|------|
| `compact`（默认） | `.ctap` 紧凑 bundle（含 blob 去重） |
| `html` / `markdown` / `json` | 可读/可分享形态 |
| `prompt-md` | capture-only prompt 快照 |

Dashboard 仍提供 JSONL / log 下载端点，但 JSONL **既不是主存储也不是默认导出**。

---

## 补充：Global Monitor（第三种拦截形态）

模块：`claude_tap/global_inject.py`（菜单栏 App / monitor 命令也会用到）。

- **enable**：把 Claude Code / Codex 的 base URL 写进 `~/.claude/settings.json`、`~/.codex/config.toml`，并备份原文件
- **disable**：从 `.tap-backup` 逐字节还原
- **边界**：只影响**之后新启动**的会话；已在跑的进程不会自动转向

这是“不包一层 CLI 启动器、也能让日常 Agent 走进代理”的形态，和 reverse/forward 子进程注入并列。
