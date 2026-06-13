# Codex App 工作机制（二）：Responses Typed Input

> 本文解释 Codex App transcript 被重建成 Responses-style trace 后，一次请求里模型看到的结构。
> 数据来源：`transport=codex-app-transcript` 的真实导入记录，以及 `claude_tap.codex_app_transcript` 的归一化逻辑。
>
> **系列目录**：
> - [（一）本地 Transcript 与运行时日志](Codex-App-Context-1)
> - **（二）Responses Typed Input** ← 本文
> - [（三）Agent Loop 与工具调用](Codex-App-Context-3)
> - [（四）上下文续接、压缩与 Token](Codex-App-Context-4)
> - [（五）Instructions、Skills、Memory 与线程](Codex-App-Context-5)
> - [（六）CDP WebSocket 旁路证据](Codex-App-Context-6)
> - [（七）用 claude-tap 复盘 Codex App](Codex-App-Context-7)

---

## 一句话总结

Codex App 的上下文不是普通 `messages` 数组，而是 OpenAI Responses 风格的 typed input event log：用户消息、developer 指令、assistant 输出、reasoning 状态、工具调用、工具结果和搜索事件都以不同 item type 进入同一条时间线。

---

## 1. 一条重建后的请求长什么样

`claude-tap` 会把 transcript flush 成这样的请求体：

```json
{
  "type": "response.create",
  "model": "gpt-5.5",
  "instructions": "You are Codex...",
  "input": [
    {"type": "message", "role": "developer", "content": [...]},
    {"type": "message", "role": "user", "content": [...]},
    {"type": "message", "role": "assistant", "content": [...]},
    {"type": "function_call", "name": "exec_command", "call_id": "..."},
    {"type": "function_call_output", "call_id": "...", "output": "..."}
  ],
  "tools": [
    {"type": "function", "name": "codex_app.read_thread_terminal", "parameters": {...}}
  ],
  "metadata": {
    "codex_app_session_id": "...",
    "codex_app_source": "vscode",
    "cwd": "/path/to/workspace"
  }
}
```

对应响应体：

```json
{
  "object": "response",
  "status": "completed",
  "model": "gpt-5.5",
  "output": [
    {"type": "reasoning", "summary": []},
    {"type": "message", "role": "assistant", "content": [...]},
    {"type": "function_call", "name": "exec_command", "call_id": "..."}
  ],
  "usage": {
    "input_tokens": 73495,
    "cache_read_input_tokens": 73088,
    "output_tokens": 297,
    "reasoning_output_tokens": 151
  }
}
```

这不是随便包装。它保留了 Codex App transcript 的核心因果关系：哪些 item 是本轮输入，哪些 item 是模型本轮输出，哪些工具结果会进入下一轮输入。

---

## 2. input item 类型

在真实 Codex App transcript 中，常见 input item 类型如下：

| item type | role / 字段 | 作用 |
|-----------|-------------|------|
| `message` | `developer` | 仓库规则、系统补充、运行时策略 |
| `message` | `user` | 用户输入、图片、文件上下文 |
| `message` | `assistant` | 之前可见给用户的回复 |
| `reasoning` | `summary` / `encrypted_content` | 模型推理状态或摘要；明文不一定可读 |
| `function_call` | `name`、`call_id`、`arguments` | 上一轮模型要求执行的本地工具 |
| `function_call_output` | `call_id`、`output` | 本地工具结果，按 call_id 配对 |
| `web_search_call` | search metadata | 搜索工具调用痕迹 |
| `tool_search_call` / `tool_search_output` | tool discovery | 延迟工具发现和加载 |

重要的是：`function_call` 和 `function_call_output` 都会成为后续上下文的一部分。模型不是只记得“我说了什么”，还会看到“我调用了什么工具、工具返回了什么”。

---

## 3. history_input 如何增长

`claude-tap` 的 transcript parser 使用一个简单但很关键的状态机：

```text
developer/user message  -> 放入 history_input
assistant/reasoning/call -> 放入 current_output
call_output             -> 暂存 pending_tool_results
token_count / 新 turn    -> flush 成一条 Responses record

flush 后：
history_input += current_output
history_input += pending_tool_results
```

所以每一轮导入记录都像一次 Responses 请求：请求体里的 `input` 是此前已经发生的事件，响应体里的 `output` 是本轮新产生的事件。下一轮再把这些 output 和工具结果回填进去。

---

## 4. 为什么这比普通聊天记录更重要

如果只看 UI，你可能只看到：

```text
我会先检查仓库状态。
```

但 trace 里同一轮可能是：

```text
reasoning
message(role=assistant)
function_call(name=exec_command)
function_call(name=exec_command)
```

下一轮输入里又出现：

```text
function_call_output(call_id=...)
function_call_output(call_id=...)
```

因此，阅读 Codex App 运行时必须优先看 typed item，而不是只看 assistant text。真正决定下一步行为的是整个 event log。

---

## 5. tools 字段与 dynamic_tools

`session_meta.dynamic_tools` 会被归一化为 Responses 风格的 function tool schema：

```json
{
  "type": "function",
  "name": "codex_app.read_thread_terminal",
  "description": "...",
  "parameters": {"type": "object"}
}
```

命名规则：

```text
namespace + "." + name
```

例如：

```text
codex_app.automation_update
codex_app.read_thread_terminal
codex_app.load_workspace_dependencies
codex_app.create_thread
codex_app.read_thread
codex_app.send_message_to_thread
```

这些是 App 注入的动态能力。普通运行时工具（例如 `exec_command`、`write_stdin`）也会以 `function_call` item 出现在 transcript 中，但未必都来自 `session_meta.dynamic_tools` 这一字段。

---

## 6. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| transcript 可以重建 `instructions/input/tools/output/usage` | `CODEX_APP_TRANSCRIPT` record | ✅ 确定 |
| Codex App 使用 typed item event log 表达上下文 | `response_item` 类型分布 | ✅ 确定 |
| 工具调用结果通过 `call_id` 回填 | `function_call` / `function_call_output` | ✅ 确定 |
| raw 网络请求是否每轮包含 `previous_response_id` | transcript 不保证暴露，需 CDP raw frame | ⚠️ 依证据而定 |
| App 内部状态机具体类名和实现文件 | 未开源 | ❓ 未知 |

---

## 上一篇 / 下一篇

上一篇：[（一）本地 Transcript 与运行时日志](Codex-App-Context-1)

下一篇：[（三）Agent Loop 与工具调用](Codex-App-Context-3)
