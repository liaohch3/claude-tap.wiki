# Codex App 工作机制（九）：复盘方法与 Known Gaps

> 本文收尾：把前 8 篇串成一套 Codex App trace 复盘流程。
>
> 目标很直接：读者打开 dashboard 后，知道先看哪里、怎么串工具调用、什么时候能下结论、什么时候该继续找 CDP 或新 trace。
>
> **系列目录**：
> - [（一）请求结构全解](Codex-App-Context-1)
> - [（二）Agent Loop 与工具回填](Codex-App-Context-2)
> - [（三）本地 Transcript 导入机制](Codex-App-Context-3)
> - [（四）上下文增长、Token 与 Cache](Codex-App-Context-4)
> - [（五）Tools 与 App 动态能力](Codex-App-Context-5)
> - [（六）Instructions 与运行时规则](Codex-App-Context-6)
> - [（七）Task、线程与后台能力](Codex-App-Context-7)
> - [（八）CDP 旁路与 WebSocket 证据](Codex-App-Context-8)
> - **（九）复盘方法与 Known Gaps** ← 本文

---

## 一句话总结

读 Codex App trace 的顺序：

```text
transport
  → instructions/input/tools/output/usage
  → call_id 工具链
  → write_stdin session
  → App dynamic tools
  → 是否有 CDP websocket record
```

不要从 viewer 统一展示名反推 raw 字段。要回到 JSON 里的 `type/name/call_id/usage/capture`。

---

## 1. 最小复盘流程

打开 session 后，先看顶部和左侧：

![Codex App viewer 总览](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-viewer-overview.png)

建议流程：

1. 看 session 总览：client、record 数、token、cache read。
2. 看左侧 turn 列表：哪些轮次 token 异常大，哪些轮次有 gap。
3. 看 `request.method` 和 `transport`。
4. 看 `request.body.instructions`。
5. 看 `request.body.input[]` 的前几项。
6. 看 `request.body.tools[]`。
7. 看 `response.body.output[]`。
8. 有工具调用就记 `call_id`。
9. 下一轮搜同一个 `call_id` 的 result。
10. 如果要证明 raw network，再找 `capture.source=codexapp-cdp`。

---

## 2. 快速判断 trace 类型

先看这几个字段：

| 字段 | transcript | CDP |
|------|------------|-----|
| `transport` | `codex-app-transcript` | `websocket` |
| `request.method` | `CODEX_APP_TRANSCRIPT` | `WEBSOCKET` |
| `upstream_base_url` | `codex-app://sessions` | `https://...` |
| `capture.source` | 无或 transcript metadata | `codexapp-cdp` |

判断结果决定你能说什么：

| trace 类型 | 可以说 |
|------------|--------|
| transcript | App 本地运行时 event log 被导入后的上下文/工具/usage |
| CDP | WebSocket 层的 request frame、response events、headers |
| proxy | 真实 HTTP/SSE 请求响应 |

---

## 3. 读请求结构

Codex App Responses-style request 主要看：

```text
request.body.instructions
request.body.input[]
request.body.tools[]
request.body.metadata
```

对照第 1 篇：

| 字段 | 读法 |
|------|------|
| `instructions` | base instructions |
| `input[]` | typed event log |
| `tools[]` | App dynamic tools |
| `metadata` | Codex App session/source/cwd |

最容易错的是把 `input[]` 当 `messages[]`。

准确说法：

```text
input[] 里可以放 message、reasoning、function_call、function_call_output 等 typed item。
它不是 Claude Code messages[] 的同名替代品。
```

---

## 4. 读 agent loop

agent loop 看 `response.body.output[]`：

| output item | 说明 |
|-------------|------|
| `reasoning` | 模型推理状态，通常 encrypted |
| `message` | assistant 可见文字 |
| `function_call` | runtime action |
| `web_search_call` | 内置搜索 action |
| `custom_tool_call` | 自定义 action |

Turn 1 是最直观的例子：

![Codex App Turn 1 output](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-viewer-turn1-calls.png)

同一轮里有 commentary，也有 3 个 `exec_command`。

所以不要用“有没有 assistant 文字”判断 loop 是否结束。要看有没有新的 action item。

---

## 5. 读工具结果

工具结果按 `call_id` 串。

步骤：

1. 在 `function_call` 里复制 `call_id`。
2. 搜同一个 `call_id`。
3. 找后续 `function_call_output` / viewer result。
4. 看 output 内容。

Turn 2 截图：

![Codex App Turn 2 call_id 回填](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-viewer-turn2-callid-output.png)

这个例子里：

```text
Turn 1: function_call call_kL48...
Turn 2: result call_kL48...
```

---

## 6. 读长命令

长命令看两个 id：

| id | 作用 |
|----|------|
| `call_id` | 配对 function_call 和 function_call_output |
| `session_id` | 配对同一个 terminal / process session |

Turn 64：

![Codex App Turn 64 write_stdin](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-viewer-turn64-write-stdin.png)

读法：

```text
write_stdin
session_id = 23574
chars = ""
yield_time_ms = 30000
```

这表示对已有长命令 session 做 poll / 续读。

---

## 7. 读 token/cache

先看某一轮的 `usage`：

![Codex App Turn 64 usage](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-viewer-turn64-usage.png)

重点字段：

| 字段 | 含义 |
|------|------|
| `input_tokens` | 本轮 input token |
| `cache_read_input_tokens` | 命中的缓存前缀 token |
| `output_tokens` | 本轮输出 token |
| `reasoning_output_tokens` | reasoning token |

判断成本/性能时，不要只看 `input_tokens`。

```text
input_tokens 很高
但 cache_read_input_tokens 也很高
→ 说明旧上下文大多命中 cache
```

---

## 8. 与 Claude Code 的总对照

| 维度 | Claude Code | Codex App |
|------|-------------|-----------|
| 主观察面 | HTTP/SSE `/v1/messages` | 本地 transcript import |
| 请求主轴 | `messages[]` | typed `input[]` |
| 基础规则 | `system[]` | `instructions` |
| 动态规则 | system-reminder / CLAUDE.md | developer/user context + metadata |
| 工具调用 | `tool_use` block | `function_call` item |
| 工具结果 | `tool_result` block | `function_call_output` item |
| loop 信号 | `stop_reason` | `output[]` action item |
| 长命令 | Bash tool + tool_result | `exec_command` + `write_stdin` |
| 子任务/线程 | Agent tool / Task tools | `codex_app.*thread*` App tools |
| raw network | proxy trace 可见 | 需要 CDP websocket record |

这个表可以当速查表。

---

## 9. 与 Codex CLI 的差异

Codex CLI 和 Codex App 都偏 Responses 风格，但捕获路径不同：

| 维度 | Codex CLI | Codex App |
|------|-----------|-----------|
| 捕获主路径 | proxy / WebSocket | transcript-first |
| 本地状态 | CLI/TUI session | desktop thread |
| raw request | proxy 下可见 | transcript 不保证；CDP 可补 |
| thread tools | 视运行时而定 | `codex_app.*thread*` |
| App terminal | 不同 | `read_thread_terminal` |

不要把 Codex CLI 的 compact endpoint、WebSocket frame 形状直接套到 Codex App transcript 上。

---

## 10. 本系列截图索引

| 截图 | 用途 |
|------|------|
| `codex-app-viewer-overview.png` | session 总览、tokens、input/developer context |
| `codex-app-viewer-turn1-calls.png` | Turn 1 commentary + 3 个 `exec_command` |
| `codex-app-viewer-turn2-callid-output.png` | Turn 2 `call_id` result 回填 |
| `codex-app-viewer-turn64-write-stdin.png` | Turn 64 `write_stdin` poll |
| `codex-app-viewer-turn64-usage.png` | Turn 64 usage/cache/reasoning token |
| `codex-app-transport-metadata.png` | transcript metadata 老图，可辅助说明 transport |

后续如果要补图，优先补真实 viewer 截图，不需要自己画机制图。

---

## 11. Known Gaps

| 机制 | 当前状态 | 需要的证据 |
|------|----------|------------|
| raw WebSocket `response.create` body | 主 trace 未捕获 | `capture.source=codexapp-cdp` record |
| compact endpoint | 主 trace 未直接看到 | 更长会话 + CDP raw events |
| automation 实际创建 | 主 trace tools 有定义，未调用 | `codex_app.automation_update` call + output |
| thread create / handoff | tools 有定义，未调用 | `create_thread` / `handoff_thread` call + App 状态 |
| MCP 工具 | 主 trace 未连接 MCP | `mcp__...` tools + call result |
| reasoning 明文 | transcript 只有 encrypted/summary | 模型/API 提供明文 summary 才能读 |

---

## 12. 推荐写法

写 wiki 时用这些表述：

| 不推荐 | 推荐 |
|--------|------|
| Codex App 请求被 claude-tap 重建 | transcript 被导入并映射成 Responses-style record |
| Codex App 就是 messages[] | Codex App 主轴是 typed `input[]` event log |
| viewer 的 tool_use 就是 raw 字段 | viewer 归一化显示；raw 可能是 `function_call` |
| 这个 trace 证明 raw WebSocket | 这个 trace 证明 transcript 视角；raw network 需要 CDP |
| `tools[]` 等于所有工具 | `tools[]` 是 App dynamic tools；实际动作看 `output[]` |

收尾一句：

```text
读 Codex App trace，不要先套 Claude Code。
先看 transport，再看 input/output typed item，最后再和 Claude Code 对照。
```

---

## 上一篇 / 下一篇

上一篇：[（八）CDP 旁路与 WebSocket 证据](Codex-App-Context-8)

本篇为系列最后一篇。回到 [系列索引](Codex-App-Context-Index)。
