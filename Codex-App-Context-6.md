# Codex App 工作机制（六）：CDP WebSocket 旁路证据

> 本文解释 `claude-tap` 如何在 Codex App 暴露 debug endpoint 时，通过 Chrome DevTools Protocol 记录 WebSocket frame，作为 transcript 之外的旁路证据。
> 数据来源：`claude_tap.codex_app_cdp` 的实现和对应测试。
>
> **系列目录**：
> - [（一）本地 Transcript 与运行时日志](Codex-App-Context-1)
> - [（二）Responses Typed Input](Codex-App-Context-2)
> - [（三）Agent Loop 与工具调用](Codex-App-Context-3)
> - [（四）上下文续接、压缩与 Token](Codex-App-Context-4)
> - [（五）Instructions、Skills、Memory 与线程](Codex-App-Context-5)
> - **（六）CDP WebSocket 旁路证据** ← 本文
> - [（七）用 claude-tap 复盘 Codex App](Codex-App-Context-7)

---

## 一句话总结

CDP capture 是旁路观察，不是代理。它连接 Codex App 暴露的 debug endpoint，监听 `Network.webSocket*` 事件，把 WebSocket request frames 和 response events 重建成 viewer 可读的 websocket trace；如果 CDP 不可用，Codex App 复盘仍以本地 transcript 为准。

---

## 1. 默认入口

`claude-tap` 的默认 Codex App CDP endpoint：

```text
http://127.0.0.1:9238
```

启动 `--tap-client codexapp` 时，transcript import 是主路径；CDP 是自动尽力补充：

```text
transcript import: 必选主线
CDP websocket capture: 可选旁路
```

这点很重要：CDP 失败不会让 Codex App 支持失效。

---

## 2. target 选择

CDP endpoint 可能暴露多个 target，例如 app、webview、page、service_worker、DevTools 页面。`claude-tap` 会给 target 打分：

| target | 处理 |
|--------|------|
| `app` | 高优先级 |
| `webview` | 高优先级 |
| `page` | 可用 |
| `iframe` | 低优先级 |
| `background_page` / `service_worker` | 排除 |
| DevTools 页面 | 排除 |

加分项：

- title 或 url 包含 `codex`
- url 是 localhost / 127.0.0.1
- file URL
- target 有 title

目标是连接真正承载 Codex App UI / webview 的 target，而不是连接到 DevTools 自己。

---

## 3. CDP 监听哪些事件

连接 target 后，`claude-tap` 发送：

```text
Network.enable
```

然后处理这些事件：

| CDP method | 作用 |
|------------|------|
| `Network.webSocketCreated` | 发现 WebSocket 连接 |
| `Network.webSocketWillSendHandshakeRequest` | 记录 request headers |
| `Network.webSocketHandshakeResponseReceived` | 记录 response status / headers |
| `Network.webSocketFrameSent` | 记录客户端发出的 frame |
| `Network.webSocketFrameReceived` | 记录服务端返回的 event |
| `Network.webSocketClosed` | 连接关闭时 flush 未完成记录 |

只要 frame payload 是 JSON，并且看起来像 Responses 请求或事件，就会被归入当前 response bucket。

---

## 4. 如何重建 WebSocket record

CDP 只给 frame，不直接给完整 HTTP body。`claude-tap` 会做两次重建：

```text
client frames  -> reconstruct_ws_request_body()
server events  -> reconstruct_ws_response_body()
```

生成的 trace record 形态：

```json
{
  "transport": "websocket",
  "request": {
    "method": "WEBSOCKET",
    "path": "/backend-api/codex/responses",
    "headers": {},
    "body": {"type": "response.create", "model": "gpt-5.5"}
  },
  "response": {
    "status": 101,
    "headers": {},
    "body": {"id": "resp_...", "output": []}
  },
  "capture": {
    "source": "codexapp-cdp",
    "cdp_request_id": "..."
  }
}
```

如果开启 `--tap-store-stream-events`，还会把原始 request / response event 数组放进 `ws_events`，方便排查重建逻辑。

---

## 5. Header 脱敏

CDP 能看到 WebSocket handshake headers，因此必须脱敏。`claude-tap` 通过通用 `filter_headers(..., redact_keys=True)` 处理 header：

```text
Authorization: Bearer ... -> [redacted]
Cookie: ...               -> [redacted]
```

这是 CDP 旁路比 transcript 更敏感的地方。transcript 主要是运行时 item；CDP 可能接触网络层认证信息，所以写入 trace 前必须过滤。

---

## 6. 为什么不是直接代理

Codex App 模式没有走 reverse proxy，原因是：

| 方案 | 问题 |
|------|------|
| reverse proxy | 桌面 App 未必读取 `OPENAI_BASE_URL`，且可能使用内部 ChatGPT backend / WebSocket |
| forward proxy | 需要处理桌面 App TLS 信任、系统代理和多端点副作用 |
| transcript import | 稳定、低侵入、直接来自 App 本地运行日志 |
| CDP capture | 只在 debug endpoint 可用时补充 raw network 证据 |

所以默认设计是：**transcript-first，CDP-enrich second，proxy last**。

---

## 7. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| CDP 默认 endpoint 是 `127.0.0.1:9238` | 实现常量 | ✅ 确定 |
| CDP 捕获的是 Network WebSocket frame | `Network.webSocket*` handlers | ✅ 确定 |
| CDP record 会脱敏 headers | `filter_headers(..., redact_keys=True)` | ✅ 确定 |
| CDP 是补充证据，不替代 transcript | README / 实现路径 | ✅ 确定 |
| App 一定始终开放 debug endpoint | 不成立 | ✅ 确定 |
| 无 CDP 时无法复盘 Codex App | 不成立；transcript 仍可复盘 | ✅ 确定 |

---

## 上一篇 / 下一篇

上一篇：[（五）Instructions、Skills、Memory 与线程](Codex-App-Context-5)

下一篇：[（七）用 claude-tap 复盘 Codex App](Codex-App-Context-7)
