# Codex App 工作机制（七）：用 claude-tap 复盘 Codex App

> 本文给出复盘 Codex App 运行时的实操顺序：如何启动监听、在 Dashboard 里读 records、怎么判断工具循环和上下文续接，以及哪些结论不能过度推断。
> 数据来源：`claude-tap --tap-client codexapp` 的真实使用路径。
>
> **系列目录**：
> - [（一）本地 Transcript 与运行时日志](Codex-App-Context-1)
> - [（二）Responses Typed Input](Codex-App-Context-2)
> - [（三）Agent Loop 与工具调用](Codex-App-Context-3)
> - [（四）上下文续接、压缩与 Token](Codex-App-Context-4)
> - [（五）Instructions、Skills、Memory 与线程](Codex-App-Context-5)
> - [（六）CDP WebSocket 旁路证据](Codex-App-Context-6)
> - **（七）用 claude-tap 复盘 Codex App** ← 本文

---

## 一句话总结

复盘 Codex App 时，先确认记录来源是不是 `codex-app-transcript`，再按 `input/output/function_call/function_call_output/token_count` 的顺序读。CDP WebSocket 记录若存在，用来验证 raw network；若不存在，不影响 transcript 主线分析。

---

## 1. 启动监听

默认 home：

```bash
claude-tap --tap-client codexapp
```

自定义 Codex home：

```bash
CODEX_HOME=/path/to/codex-home claude-tap --tap-client codexapp
```

这个命令会：

1. 打开/保持一个 claude-tap dashboard session。
2. 扫描 `CODEX_HOME/sessions` 或 `~/.codex/sessions`。
3. 持续导入新增 JSONL rows。
4. 在 CDP endpoint 可用时，自动尽力补充 WebSocket 证据。

---

## 2. Dashboard 里先看什么

进入某个 Codex App session 后，先确认这些字段：

| 字段 | 期望 |
|------|------|
| `transport` | `codex-app-transcript` |
| `request.method` | `CODEX_APP_TRANSCRIPT` |
| `request.path` | `/v1/responses` |
| `upstream_base_url` | `codex-app://sessions` |
| `request.headers.x-codex-app-session-id` | App session id |
| `request.headers.x-codex-version` | Codex runtime version（如果 transcript 提供） |

如果看到 `transport=websocket` 且 `capture.source=codexapp-cdp`，那是 CDP 旁路补充记录，不是主 transcript。

---

## 3. 一轮 record 的阅读顺序

建议固定按这个顺序：

1. 看 `request.body.model`，确认本轮模型。
2. 看 `request.body.metadata.cwd`，确认 workspace。
3. 看 `request.body.instructions`，确认基础指令是否变化。
4. 看 `request.body.input[]` 的尾部，找最近 user message、tool output 和 reasoning 状态。
5. 看 `response.body.output[]`，确认本轮是回复用户还是调用工具。
6. 如果有 `function_call`，用 `call_id` 去下一轮找 `function_call_output`。
7. 看 `response.body.usage`，确认 input、cached input、output、reasoning token。

不要从最终 assistant 文本倒推全部行为。Codex 真正做事的位置通常在 `function_call` 与下一轮 `function_call_output` 之间。

---

## 4. 判断一次工具循环是否完整

完整工具循环至少包含：

```text
Turn N response.output:
  function_call(call_id=A, name=...)

Turn N+1 request.input:
  function_call(call_id=A, name=...)
  function_call_output(call_id=A, output=...)
```

异常情况：

| 现象 | 可能原因 |
|------|----------|
| 只有 `function_call` 没有 output | 会话仍在进行中，或 transcript 尚未 flush |
| output 是错误文本 | 工具执行失败，模型下一轮会看到错误 |
| 多个 call 的 output 顺序接近 | 同轮并行工具调用 |
| `write_stdin` 出现 | 前面通常有一个长运行 `exec_command` session |

---

## 5. 判断上下文是否续接

看 `turn_context.summary` 和 token_count：

| 信号 | 说明 |
|------|------|
| `summary=none` | 普通上下文状态 |
| `summary=auto` | 自动摘要/续接状态参与本轮 |
| `cached_input_tokens` 高 | 大量上下文命中 prompt cache |
| input item 数突然变化 | 可能发生摘要、恢复或 transcript 截断，需要结合上下文判断 |

如果需要证明 raw compact endpoint，必须找 CDP WebSocket 记录；单靠 transcript 的 `summary=auto` 不够。

---

## 6. 与其他 Agent 的对比读法

| 维度 | Claude Code | Codex CLI | Codex App |
|------|-------------|-----------|-----------|
| 主观测面 | HTTP/SSE `/v1/messages` trace | HTTP/SSE 或 WebSocket `/v1/responses` trace | 本地 session transcript |
| 上下文主体 | `system` + `messages` | `instructions` + typed `input` | transcript row → typed `input` |
| 工具调用 | `tool_use` / `tool_result` | `function_call` / `function_call_output` | `response_item(function_call)` / `response_item(function_call_output)` |
| 压缩证据 | 可见 compaction 专用调用 | 可见 `/v1/responses/compact` | 可见 `summary` 状态；raw 调用需 CDP |
| 代理方式 | reverse proxy 常用 | reverse proxy / WebSocket | transcript-first，CDP optional |

---

## 7. Known Gaps 与写作边界

| 不要这样写 | 更准确的写法 |
|------------|--------------|
| “Codex App 一定通过 claude-tap 代理请求” | “codexapp 模式默认导入本地 transcript，不创建代理” |
| “CDP 是必需的” | “CDP 是可选旁路证据” |
| “summary=auto 等于某个固定压缩阈值” | “summary=auto 证明本轮处在自动摘要/续接状态，阈值未知” |
| “encrypted reasoning 可以被还原” | “transcript 可保留 encrypted_content，但不能解读明文” |
| “App 内部源码结构是 X” | “从 transcript 行为推断 X；内部实现未知” |

---

## 8. 最小复盘模板

```text
本次 Codex App session:
- 来源：codex-app-transcript / CDP websocket
- 模型：...
- workspace：...
- turn 数：...
- 主要工具：...
- 是否有 summary=auto：...
- token/cache 特征：...
- 关键因果链：
  1. 用户请求 ...
  2. 模型调用 ...
  3. 工具返回 ...
  4. 模型基于结果 ...
- 未确认点：...
```

这个模板能避免两类常见误读：只看最终回复、或把 transcript 没暴露的内部实现写成事实。

---

## 上一篇 / 下一篇

上一篇：[（六）CDP WebSocket 旁路证据](Codex-App-Context-6)

本篇为系列最后一篇。回到 [系列索引](Codex-App-Context-Index)。
