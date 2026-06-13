# Codex App 工作机制（八）：CDP 旁路与 WebSocket 证据

> 本文解释 Codex App 的旁路观测面：当桌面 App 暴露 Chrome DevTools Protocol debug endpoint 时，claude-tap 会自动尝试记录 WebSocket frame。
> 本系列主 trace 是 transcript import，没有 CDP raw frame；本篇区分“已观测的 transcript 事实”和“自动 CDP enrichment 可补充的网络事实”。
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

CDP capture 是旁路观察，不是代理。claude-tap 在 `--tap-client codexapp` 下会自动尝试连接 Codex App debug target，监听 `Network.webSocket*` 事件，把 request frame 和 response events 重建成 websocket trace；如果 CDP 不可用，Codex App 分析仍以本地 transcript 为主。

---

## 1. 为什么需要 CDP

本系列主 trace 的 metadata 明确显示它不是 CDP record：

![Codex App transport metadata](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-transport-metadata.png)

这能证明：

| 能证明 | 不能证明 |
|--------|----------|
| Codex App transcript 被导入成 `/v1/responses` 形状 | raw network 一定就是这个 body |
| model/input/tools/output/usage 的运行时日志形态 | WebSocket handshake headers |
| 工具调用链和 token 使用 | raw stream events / response.completed |

要证明 raw 网络层，就需要 CDP。

---

## 2. CDP 自动 enrichment 入口

claude-tap 的 Codex App CDP 默认 endpoint：

```text
http://127.0.0.1:9238
```

连接流程：

```text
GET /json/list 或 /json
  ↓
选择 Codex App webview/page target
  ↓
CDP WebSocket
  ↓
Network.enable
  ↓
Network.webSocket* events
```

target 选择优先级：

| target | 处理 |
|--------|------|
| `app` / `webview` | 高优先级 |
| `page` | 可用 |
| `iframe` | 低优先级 |
| `background_page` / `service_worker` | 排除 |
| DevTools 页面 | 排除 |

---

## 3. 监听的 Network 事件

| CDP method | 作用 |
|------------|------|
| `Network.webSocketCreated` | 创建 socket state |
| `Network.webSocketWillSendHandshakeRequest` | 记录 request headers |
| `Network.webSocketHandshakeResponseReceived` | 记录 status / response headers |
| `Network.webSocketFrameSent` | 保存客户端 JSON frame |
| `Network.webSocketFrameReceived` | 保存服务端 event |
| `Network.webSocketClosed` | flush 未完成 response |

客户端 frame 中如果出现 `type=response.create`、`model` 或 `input`，就会被当作 Responses request 候选。服务端 event 通过 response id 分桶，遇到 `response.completed` / `response.done` flush。

---

## 4. CDP record 形态

CDP capture 生成的 record 与 transcript import 不同：

| 字段 | transcript import | CDP WebSocket capture |
|------|-------------------|-----------------------|
| `transport` | `codex-app-transcript` | `websocket` |
| `request.method` | `CODEX_APP_TRANSCRIPT` | `WEBSOCKET` |
| `upstream_base_url` | `codex-app://sessions` | `https://...` / `wss://...` 重建 |
| `capture.source` | 无或 transcript | `codexapp-cdp` |
| headers | session id / version | handshake headers（脱敏） |
| stream events | transcript rows | raw WebSocket events（可选保存） |

CDP 记录会使用通用 header 过滤，避免把 Authorization / Cookie 写入证据。

---

## 5. 为什么不是 proxy

| 方案 | 定位 |
|------|------|
| transcript import | 主证据，稳定低侵入 |
| CDP capture | 旁路 raw network 证据 |
| reverse proxy | 只有客户端支持 base URL override 时才自然 |
| forward proxy | 成本更高，需要桌面 App TLS/系统代理配合 |

因此 Codex App 支持的设计原则是：

```text
transcript-first
automatic CDP enrichment when available
proxy only if evidence proves transcript + CDP insufficient
```

---

## 6. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| 主 trace 不是 CDP capture | metadata: `codex-app-transcript` | ✅ 确定 |
| CDP capture 可记录 WebSocket Network events | claude-tap CDP implementation | ✅ 确定 |
| CDP headers 必须脱敏 | implementation / tests | ✅ 确定 |
| 没有 CDP 就无法分析 Codex App | 不成立，transcript 可分析运行时 | ✅ 确定 |
| 本主 trace 可证明 raw WebSocket body | 不成立 | ✅ 确定 |

---

## 上一篇 / 下一篇

上一篇：[（七）Task、线程与后台能力](Codex-App-Context-7)

下一篇：[（九）复盘方法与 Known Gaps](Codex-App-Context-9)
