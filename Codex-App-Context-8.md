# Codex App 工作机制（八）：CDP 旁路与 WebSocket 证据

> 本文讲 Codex App 的第二条观察路径：CDP WebSocket capture。
>
> 主线仍然是 transcript-first。CDP 只负责在可用时补 raw network 证据，不是另一个用户模式，也不是 proxy。
>
> **系列目录**：
> - [（一）请求结构全解](Codex-App-Context-1)
> - [（二）Agent Loop 与工具回填](Codex-App-Context-2)
> - [（三）本地 Transcript 导入机制](Codex-App-Context-3)
> - [（四）上下文增长、Token 与 Cache](Codex-App-Context-4)
> - [（五）Tools 与 App 动态能力](Codex-App-Context-5)
> - [（六）Instructions 与运行时规则](Codex-App-Context-6)
> - [（七）Task、线程与后台能力](Codex-App-Context-7)
> - **（八）CDP 旁路与 WebSocket 证据** ← 本文
> - [（九）复盘方法与 Known Gaps](Codex-App-Context-9)

---

## 一句话总结

`--tap-client codexapp` 会做两件事：

```text
主路径：读取 ~/.codex/sessions/**/*.jsonl
旁路：自动尝试连接 Codex App CDP endpoint，监听 WebSocket frame
```

CDP 成功时，会生成：

```text
transport = websocket
request.method = WEBSOCKET
capture.source = codexapp-cdp
```

CDP 失败时，transcript 分析仍然可用。

---

## 1. 为什么需要 CDP

transcript 能回答运行时问题：

| transcript 能回答 | 例子 |
|-------------------|------|
| 模型看到什么 input | `request.body.input[]` |
| 模型输出什么 action | `response.body.output[]` |
| 工具结果怎么回填 | `function_call_output` |
| token/cache 怎么算 | `response.body.usage` |

但 transcript 不能直接证明 raw network：

| raw network 问题 | 需要 CDP |
|------------------|---------|
| WebSocket handshake headers | 是 |
| 客户端发出的原始 `response.create` frame | 是 |
| 服务端 stream event 顺序 | 是 |
| `response.completed` 原始事件 | 是 |

所以 CDP 是补证据，不是替代 transcript。

---

## 2. 默认 endpoint

默认尝试：

```text
http://127.0.0.1:9238
```

也有隐藏参数可指定：

```bash
claude-tap --tap-client codexapp --tap-codexapp-cdp-endpoint http://127.0.0.1:9238
```

但正常用户不需要选“CDP 模式”。它会自动尝试。

旧的显式开关已经移除：

```text
--tap-codexapp-cdp-capture was removed;
Codex App CDP enrichment runs automatically with --tap-client codexapp
```

---

## 3. target 选择

CDP endpoint 会返回多个 target。claude-tap 会选择最像 Codex App 的页面或 webview。

优先级大致是：

| target type | 处理 |
|-------------|------|
| `app` | 高优先级 |
| `webview` | 高优先级 |
| `page` | 可用 |
| `iframe` | 低优先级 |
| `background_page` | 排除 |
| `service_worker` | 排除 |
| DevTools 页面 | 排除 |

URL/title 中含 `codex`、`localhost`、`127.0.0.1`、`file://` 会加分。

这一步的目的很简单：

```text
不要连到 DevTools 自己
不要连到后台 worker
尽量连到 Codex App 的 webview/page
```

---

## 4. 监听哪些 Network 事件

连接上 CDP WebSocket 后，claude-tap 发送：

```json
{
  "method": "Network.enable"
}
```

然后监听：

| CDP method | 用途 |
|------------|------|
| `Network.webSocketCreated` | 创建 socket state |
| `Network.webSocketWillSendHandshakeRequest` | 保存 request headers |
| `Network.webSocketHandshakeResponseReceived` | 保存 response status / headers |
| `Network.webSocketFrameSent` | 收集客户端 frame |
| `Network.webSocketFrameReceived` | 收集服务端 event |
| `Network.webSocketClosed` | socket 关闭时 flush 未完成 response |

frame 不是直接整条写出。它会先按 socket 和 response id 聚合。

---

## 5. request frame 怎么识别

客户端发出的 WebSocket frame 如果是 JSON，并且满足任一条件，就被认为可能是 Responses request：

```text
type == "response.create"
或包含 model
或包含 input
```

这些 request frame 会进入 pending queue。

当服务端后续出现某个 response id 时，recorder 会把 pending request 和该 response 绑定起来。

简化版：

```text
FrameSent(response.create)
  → pending_request_messages.push(...)

FrameReceived(response.created / response.completed)
  → 找 response.id
  → 绑定一个 pending request
  → 持续收集 response events
```

---

## 6. response event 怎么 flush

服务端 event 按 response id 分桶：

```text
response_events[response_id].append(event)
```

遇到下面任一事件就 flush：

```text
response.completed
response.done
```

如果 socket 先关闭，也会 flush，并写上错误：

```text
CDP websocket closed before response.completed
```

这能保留半截网络证据，适合排查断线或 App 中断。

---

## 7. CDP record 形状

CDP capture 生成的是 websocket record：

```json
{
  "transport": "websocket",
  "request": {
    "method": "WEBSOCKET",
    "path": "/backend-api/codex/responses",
    "headers": {},
    "body": {
      "type": "response.create",
      "model": "gpt-5.5",
      "input": []
    }
  },
  "response": {
    "status": 101,
    "body": {
      "id": "resp_...",
      "output": [],
      "usage": {}
    }
  },
  "capture": {
    "source": "codexapp-cdp",
    "cdp_request_id": "..."
  }
}
```

和 transcript record 对比：

| 字段 | transcript import | CDP capture |
|------|-------------------|-------------|
| `transport` | `codex-app-transcript` | `websocket` |
| `request.method` | `CODEX_APP_TRANSCRIPT` | `WEBSOCKET` |
| `upstream_base_url` | `codex-app://sessions` | `https://...` |
| `capture.source` | 通常没有或 transcript metadata | `codexapp-cdp` |
| headers | session id / version | WebSocket handshake headers（脱敏） |
| body | transcript 映射 | raw frame 重建 |

---

## 8. headers 和 raw events

CDP record 会经过 header 过滤。

敏感 header 会被脱敏，例如：

```text
Authorization: Bearer secre...
Cookie: ...
```

默认不保存完整 raw WebSocket events。

如果开启：

```bash
--tap-store-stream-events
```

record 里会多出：

```text
request.ws_events
response.ws_events
```

这适合调试 stream event 顺序，但不适合默认打开。

---

## 9. 为什么 CDP 不是 proxy

proxy 是“让客户端把请求发到 claude-tap”。

CDP 是“旁路看 Chromium/WebView 已经发出去的 WebSocket frame”。

对比：

| 方案 | 是否接管请求 | 是否需要 App 配合 base URL/proxy | 用途 |
|------|--------------|----------------------------------|------|
| transcript import | 否 | 否 | 稳定复盘运行时 |
| CDP capture | 否 | 需要 debug endpoint 可达 | 补 raw WebSocket 证据 |
| reverse proxy | 是 | 需要 base URL override | 捕获真实 HTTP 请求 |
| forward proxy | 是 | 需要系统代理/TLS 信任 | 捕获不能改 base URL 的客户端 |

Codex App 当前设计：

```text
transcript first
CDP automatic best-effort
proxy 不作为默认路线
```

---

## 10. 读 CDP 证据的顺序

如果你在 dashboard 里看到 Codex App websocket record，按这个顺序读：

1. 看 `transport=websocket`。
2. 看 `capture.source=codexapp-cdp`。
3. 看 `request.method=WEBSOCKET`。
4. 看 `request.path`，确认是不是 Codex/Responses endpoint。
5. 看 `request.body.type=response.create`。
6. 看 `response.body` 和 `usage`。
7. 如果有 `ws_events`，再读 stream event 顺序。

如果只有 `codex-app-transcript`，就不要写 raw WebSocket 结论。

---

## 11. 本主 trace 的边界

本系列主 trace 是 transcript：

```text
transport = codex-app-transcript
method = CODEX_APP_TRANSCRIPT
```

它能支撑第 1–7 章的运行时分析。

但它不支撑：

```text
raw WebSocket body 一定长这样
真实 upstream URL 一定是什么
handshake headers 是什么
stream event 顺序是什么
```

这些都要 CDP record。

一句话：

```text
Transcript 讲“App 运行时留下了什么”。
CDP 讲“WebSocket 网络层实际传了什么”。
```

---

## 上一篇 / 下一篇

上一篇：[（七）Task、线程与后台能力](Codex-App-Context-7)

下一篇：[（九）复盘方法与 Known Gaps](Codex-App-Context-9)

回到 [系列索引](Codex-App-Context-Index)。
