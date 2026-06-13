# Codex App 工作机制（二）：Agent Loop 与工具回填

> 本文基于同一份 Codex App trace 拆解本地 agent loop：模型输出 `function_call`，Codex App runtime 执行工具，再把 `function_call_output` 写回下一轮 input。
> 数据来源：Turn 1-7 的 `response.body.output` 与下一轮 `request.body.input`。
>
> **系列目录**：
> - [（一）请求结构全解](Codex-App-Context-1)
> - **（二）Agent Loop 与工具回填** ← 本文
> - [（三）本地 Transcript 导入机制](Codex-App-Context-3)
> - [（四）上下文增长、Token 与 Cache](Codex-App-Context-4)
> - [（五）Tools 与 App 动态能力](Codex-App-Context-5)
> - [（六）Instructions 与运行时规则](Codex-App-Context-6)
> - [（七）Task、线程与后台能力](Codex-App-Context-7)
> - [（八）CDP 旁路与 WebSocket 证据](Codex-App-Context-8)
> - [（九）复盘方法与 Known Gaps](Codex-App-Context-9)

---

## 一句话总结

Codex App 的 loop 不是“assistant 回复一句话就结束”。一轮 response 可以同时包含 `reasoning`、`message`、`web_search_call`、多个 `function_call`；本地 runtime 执行后，下一轮 input 会出现对应的 `function_call_output`。

---

## 1. Agent Loop 形态

```text
request.body.input[]          ← 历史 typed event log
        ↓
model output:
  reasoning
  message(role=assistant)
  function_call(...)
        ↓
Codex App local runtime
        ↓
function_call_output(...)
        ↓
下一轮 request.body.input[]
```

和 Claude Code 的 `stop_reason=tool_use/end_turn` 不同，Codex App transcript 的关键观察点是 output item 类型：只要 output 里有 `function_call`，客户端就要执行本地工具并回填结果。

---

## 2. Turn 4：同轮 web_search + exec_command

Turn 4 的 output 在 viewer 中显示为多个 `tool_use`（Responses `function_call` 的通用展示名）：

![Codex App tool use output](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-tool-use-output.png)

raw output item 摘要：

| 顺序 | type | name | 说明 |
|------|------|------|------|
| 1 | `reasoning` | - | 加密 reasoning |
| 2 | `web_search_call` | - | open page |
| 3 | `reasoning` | - | 加密 reasoning |
| 4 | `web_search_call` | - | search query |
| 5 | `reasoning` | - | 加密 reasoning |
| 6 | `message` | - | 给用户说明实时热度 |
| 7 | `function_call` | `exec_command` | `gh repo view ...` |

这说明模型可以在同一轮里先使用内置搜索，再要求本地 shell 工具继续补证据。

---

## 3. 下一轮 input：tool_result 回填

同一个 Turn 4 的 `request.body.input` 中，已经包含前面轮次的工具结果。viewer 归一化后显示为 `role=tool` + `tool_result`：

![Codex App tool result input](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-tool-result-input.png)

关键字段：

```json
{
  "role": "tool",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "call_...",
      "content": "Chunk ID: ...\\nWall time: ...\\nOutput: ..."
    }
  ]
}
```

raw transcript 中对应的是 Responses item：

```json
{
  "type": "function_call_output",
  "call_id": "call_...",
  "output": "..."
}
```

viewer 统一多 agent 语义时把它展示为 Claude-style `tool_result`，但 `call_id/tool_use_id` 的配对关系仍保留。

---

## 4. 并行工具调用

本 trace 的 Turn 1 output 末尾连续出现 4 个 `function_call(exec_command)`：

| call | 命令目的 |
|------|----------|
| `pwd && rg --files ...` | 扫描仓库 README / package 文件 |
| `git remote -v` | 确认远端 |
| `sed -n '1,240p' README.md` | 读取根 README |
| `sed -n '1,220p' package.json` | 读取 package 元数据 |

下一轮 input 中会看到这些调用的 `function_call` 和 `function_call_output`。这就是 Codex App 的并行执行痕迹：同一轮模型提出多个工具请求，本地 runtime 执行并在后续上下文里回填。

---

## 5. 长运行命令与 `write_stdin`

Turn 5 output 只有：

```json
{
  "type": "function_call",
  "name": "write_stdin",
  "arguments": "{\"session_id\":22122,\"chars\":\"\",...}"
}
```

这通常表示前面有一个仍在运行的 terminal session，本轮只是轮询 / 继续读取输出。Codex App 不需要重新发起命令，而是向现有 session 写入 stdin 或空字符串 poll。

---

## 6. 本 trace 的 loop 统计

| 指标 | 数量 |
|------|-----:|
| output `function_call(exec_command)` | 12 |
| output `function_call(write_stdin)` | 1 |
| input `function_call_output` | 61 |
| input `function_call(exec_command)` | 59 |
| input `function_call(write_stdin)` | 2 |
| output `web_search_call` | 3 |
| input `web_search_call` | 12 |

`function_call_output` 多于 output call 的原因：每个 turn 的 input 是历史累计 event log，包含此前轮次的多次工具结果；不是只包含“上一轮”。

---

## 7. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| output 中出现 `function_call` 后，本地结果进入后续 input | Turn 1-7 typed item 链 | ✅ 确定 |
| `call_id` / `tool_use_id` 是工具调用配对关键 | raw JSONL + viewer | ✅ 确定 |
| 同轮可出现多个工具调用 | Turn 1、Turn 2、Turn 3 | ✅ 确定 |
| `write_stdin` 用于继续已有 terminal session | Turn 5 output 参数 | ✅ 确定 |
| 执行层内部是 Promise.all、队列还是 worker pool | transcript 不暴露 | ❓ 未知 |

---

## 上一篇 / 下一篇

上一篇：[（一）请求结构全解](Codex-App-Context-1)

下一篇：[（三）本地 Transcript 导入机制](Codex-App-Context-3)
