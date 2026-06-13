# Codex App 工作机制（三）：Agent Loop 与工具调用

> 本文拆解 Codex App 的核心工作循环：模型输出工具调用，本地 runtime 执行工具，再把结果写回 transcript，形成下一轮输入。
> 数据来源：真实 Codex App transcript 的 `response_item` 序列，以及导入后的 Responses-style records。
>
> **系列目录**：
> - [（一）本地 Transcript 与运行时日志](Codex-App-Context-1)
> - [（二）Responses Typed Input](Codex-App-Context-2)
> - **（三）Agent Loop 与工具调用** ← 本文
> - [（四）上下文续接、压缩与 Token](Codex-App-Context-4)
> - [（五）Instructions、Skills、Memory 与线程](Codex-App-Context-5)
> - [（六）CDP WebSocket 旁路证据](Codex-App-Context-6)
> - [（七）用 claude-tap 复盘 Codex App](Codex-App-Context-7)

---

## 一句话总结

Codex App 的 Agent Loop 可以从 transcript 里直接看见：`message/reasoning/function_call` 是模型本轮输出，`function_call_output` 是本地 runtime 执行后的回填。模型下一轮会看到这些结果，并继续决定是否再调用工具或回复用户。

---

## 1. 最小循环

```text
用户输入
  ↓
turn_context(model / cwd / sandbox / approval)
  ↓
模型输出:
  reasoning
  message(role=assistant)
  function_call(name=exec_command, call_id=...)
  ↓
Codex App 本地执行工具
  ↓
function_call_output(call_id=..., output=...)
  ↓
token_count
  ↓
下一轮 typed input
```

和 Claude Code 的 `stop_reason=tool_use/end_turn` 不同，Codex App transcript 的关键观察点是 output item 类型。只要本轮 output 里有 `function_call`，本地 runtime 就会执行相应工具，并把结果写成 `function_call_output`。

---

## 2. 工具调用的 wire shape

典型 `function_call`：

```json
{
  "type": "function_call",
  "name": "exec_command",
  "call_id": "call_...",
  "arguments": "{\"cmd\":\"git status --short --branch\"}"
}
```

典型 `function_call_output`：

```json
{
  "type": "function_call_output",
  "call_id": "call_...",
  "output": "## codex/example\n M file.py"
}
```

`call_id` 是配对关键。阅读 trace 时不要只看工具名，要把 `call_id` 串起来，确认结果到底回到了哪一个调用。

---

## 3. 并行工具调用

一个 response output 可以同时包含多个 `function_call`。真实 Codex App 会话中常见形态：

```text
reasoning
message(role=assistant)
function_call(name=exec_command)
function_call(name=exec_command)
```

随后 transcript 会出现多个 `function_call_output`。这说明 Codex App runtime 支持模型在同一轮提出批量工具调用，由本地执行层并行或近似并行完成，再集中回填结果。

一个真实样本的聚合统计：

| item | 数量 |
|------|-----:|
| `function_call` | 52 |
| `function_call_output` | 49 |
| `reasoning` | 23 |
| `message` | 16 |
| `web_search_call` | 2 |

其中工具名主要为：

| 工具 | 次数 |
|------|-----:|
| `exec_command` | 50 |
| `write_stdin` | 2 |

`function_call` 与 `function_call_output` 数量不完全相等通常有三种原因：会话仍在进行中、某些调用结果尚未 flush、或 transcript 截止时有未完成工具。

---

## 4. 工具平面：runtime tools 与 App dynamic tools

Codex App 里至少有两层工具概念：

| 层级 | 例子 | 说明 |
|------|------|------|
| runtime tool | `exec_command`、`write_stdin` | 直接执行命令、写 stdin、读图、打补丁等本地能力 |
| App dynamic tool | `codex_app.read_thread`、`codex_app.create_thread`、`codex_app.load_workspace_dependencies` | Codex App 注入的线程、工作区、自动化等能力 |

`session_meta.dynamic_tools` 直接记录 App dynamic tools。runtime tools 也会出现在 `function_call` item 中，但它们可能来自当前 agent runtime 的内建工具集，而不是 `dynamic_tools` 字段本身。

这解释了一个常见现象：`tools` 面板里看到的是 App 注入的一部分能力，而 transcript 的 `function_call` 里会出现更多执行工具。

---

## 5. agent_message 与用户可见文本

`event_msg(type=agent_message)` 往往和 assistant `message` 相邻出现。它更接近 UI 层事件；真正用于重建模型 output 的仍是 `response_item(type=message, role=assistant)`。

读 trace 时建议顺序：

1. 先看 `response.body.output` 的 item 类型。
2. 找所有 `function_call`。
3. 用 `call_id` 找下一轮 `function_call_output`。
4. 最后再看 assistant text 如何向用户解释工具结果。

---

## 6. 错误、取消与长运行命令

工具失败时，失败文本仍会进入 `function_call_output`。模型下一轮能看到 exit code、stderr 或错误说明，然后决定重试、换路径、或向用户报告。

长运行工具通常会拆成两步：

```text
exec_command(..., tty/session)
write_stdin(session_id=..., chars=...)
```

这就是为什么 `write_stdin` 在 transcript 里通常和已有 session id 绑定，而不是独立完成任务。

---

## 7. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| 模型通过 `function_call` 要求本地执行工具 | transcript 直接记录 | ✅ 确定 |
| 工具结果通过 `function_call_output` 回填 | transcript 直接记录 | ✅ 确定 |
| 多个工具调用可以出现在同一轮 output | item 序列直接观察 | ✅ 确定 |
| 执行层具体是 Promise.all、队列还是 worker pool | transcript 不暴露 | ❓ 未知 |
| UI `agent_message` 是模型 output 的唯一来源 | 不成立；应以 `response_item` 为准 | ✅ 确定 |

---

## 上一篇 / 下一篇

上一篇：[（二）Responses Typed Input](Codex-App-Context-2)

下一篇：[（四）上下文续接、压缩与 Token](Codex-App-Context-4)
