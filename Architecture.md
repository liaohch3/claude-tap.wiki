# 项目架构介绍：可观测性“数据工厂”的流水线

`claude-tap` 的内部架构设计非常清晰，可以被看作是一座**“流水线式的智能数据工厂”**。
在这个工厂中，流式原始网络字节（Raw Bytes）进入，经过层层加工、过滤、拼装和标准化，最终在展厅中呈现为直观、结构化的因果 Trace 图景。

下面，我们通过**四大流水线车间（核心分层）**来透视项目的内部设计。

---

## 🏭 整体数据流水线与架构图

在系统启动时，由命令行入口拉起，在子进程中配置网络环境，然后引导网络流量进入我们的工厂：

```mermaid
flowchart TD
    subgraph P1["1. 捕手车间 (Proxy Layer)"]
        CLI[claude_tap/cli.py] -->|1. 注入环境拉起子进程| Agent[Agent 客户端]
        Agent -->|2. HTTP/HTTPS 流量| ProxyChoice{代理模式}
        ProxyChoice -->|A. 反向代理| Rev[claude_tap/proxy.py]
        ProxyChoice -->|B. 正向代理| Fwd[claude_tap/forward_proxy.py]
    end

    subgraph P2["2. 拼图车间 (Reassembler Layer)"]
        Rev -->|3. SSE/WS 流| Reassembler{协议类型}
        Fwd -->|3. SSE/WS 流| Reassembler
        Reassembler -->|SSE 流| SSE[claude_tap/sse.py]
        Reassembler -->|WebSocket 帧| WS[claude_tap/ws_proxy.py]
    end

    subgraph P3["3. 档案库车间 (Store Layer)"]
        SSE -->|4. 完整请求/响应 JSON| Writer[claude_tap/trace_store.py]
        WS -->|4. 完整请求/响应 JSON| Writer
        Cursor[cli_clients.py - Cursor 导入] -.->|5. 补齐本地 transcript| Writer
        Writer -->|6. SQLite 事务落盘| DB[(trace.db)]
    end

    subgraph P4["4. 展览馆车间 (Viewer Layer)"]
        DB -->|7. SSE 推送实时数据| Live[claude_tap/live.py]
        DB -->|8. 静态导出 HTML/Markdown| Export[claude_tap/export.py]
        Live -->|9. 归一化渲染| HTML[claude_tap/viewer.py]
        Export -->|9. 归一化渲染| HTML
    end

```

---

## 🛠️ 第一车间：捕手（Proxy Layer）

**职责**：负责在“工厂大门口”安全、无损地捕获所有出站网络流量。

* **反向代理 (Reverse Proxy) —— [claude_tap/proxy.py](file:///Users/youngcan/claude-tap/claude_tap/proxy.py)**：
  * **工位原理**：针对支持改写 Base URL 的 Agent（如 Claude Code, Codex）。我们将子进程的 `ANTHROPIC_BASE_URL` 等变量替换为本地 HTTP 监听地址。
  * **特点**：轻量，无证书解密开销，直接监听并转发 HTTP 请求。
* **正向代理 (Forward Proxy) —— [claude_tap/forward_proxy.py](file:///Users/youngcan/claude-tap/claude_tap/forward_proxy.py)**：
  * **工位原理**：针对访问多端点或硬编码域名的 Agent（如 Gemini, Antigravity）。注入 `HTTPS_PROXY`，利用 [certs.py](file:///Users/youngcan/claude-tap/claude_tap/certs.py) 动态生成本地根 CA 及临时目标域名证书，进行 **TLS 终结（TLS Termination）**，解密读取流量后再与真实上游建连转发。

---

## 🧩 第二车间：拼图师（Reassembler Layer）

**职责**：大模型的交互绝大多数是流式的（SSE），拼图师负责把一张张“碎纸片”（Chunk/Delta）还原成一封封完整的“信件”。

* **SSE 重组器 (SSEReassembler) —— [claude_tap/sse.py](file:///Users/youngcan/claude-tap/claude_tap/sse.py)**：
  * **拼接逻辑**：兼容三种流式格式：
    1. **Anthropic 格式**：解析 `content_block_delta`，拼接 text、thinking 与 tool_use 块。
    2. **OpenAI 格式**：从流式 choices 列表中重建 delta 文本与工具调用。
    3. **Google Gemini 格式**：拼接 `candidates[].content.parts` 并聚合 usage 指标。
* **WebSocket 中转站 —— [claude_tap/ws_proxy.py](file:///Users/youngcan/claude-tap/claude_tap/ws_proxy.py)**：
  * **双向中转**：有些客户端（如 Codex OAuth 模式）使用 WebSocket 传输。中转站负责双向 relay 数据包，捕获 `jsonrpc` 或类似消息帧，并从中还原出类似 Responses API 的入参（Input/Tools）和出参（Output/Usage）。

---

## 🗄️ 第三车间：档案库（Store Layer）

**职责**：高并发、高容错地将数据落盘归档，防止格式被特殊字符污染。

* **存储层架构 —— [claude_tap/trace_store.py](file:///Users/youngcan/claude-tap/claude_tap/trace_store.py)**：
  * **核心演进**：老版本直接写纯文本 `JSONL` 文件。当工具调用输出中包含二进制内容、ANSI 颜色转义字符或未转义换行时，会导致单行 JSON 损坏，后续解析全部崩溃。
  * **SQLite 事务设计**：新架构引入了 SQLite 存储介质。当捕手拿到拼好的 JSON 后，以数据库事务的形式先序列化为 JSON 字符串存入 `records.payload_json` 字段，彻底隔离特殊字符干扰。在用户需要时，再由导出器安全转换为标准 JSONL 或 HTML。

---

## 🏛️ 第四车间：展览馆（Viewer Layer）

**职责**：把不同大模型协议千差万别的“底层方言”，翻译成用户能看懂的“普通话”，并完成可视化渲染。

* **协议归一化 —— [claude_tap/viewer.py](file:///Users/youngcan/claude-tap/claude_tap/viewer.py)**：
  * **翻译逻辑**：不同 API 上游结构差异巨大（例如 Anthropic 使用 `system` 字段，Gemini 使用 `systemInstruction.parts`，OpenAI 则是 messages 中的特殊 role）。展览馆在数据渲染前，会将这些字段映射到统一概念：
    * `System`（系统提示词约束）
    * `Messages`（历史对话链）
    * `Tools`（挂载工具清单）
    * `Response`（文本/Thinking/Tool Use 等推理结果）
    * `Usage`（Token 用量）
* **实时推送 (Live Viewer) —— [claude_tap/live.py](file:///Users/youngcan/claude-tap/claude_tap/live.py)**：
  * **工位原理**：内置一个 SSE 服务器。每当档案库写入新的 Turn 时，通过长连接直接向前端 HTML 推送最新记录，无需刷新浏览器即可看到 Agent 的最新进展。
