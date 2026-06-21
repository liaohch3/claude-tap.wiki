# Codex App 工作机制（四）：上下文增长、Token 与 Cache

> 本文讲 Codex App 的 `input[]` 为什么会越来越长，以及 `usage.cache_read_input_tokens` 应该怎么看。
>
> 对应 Claude Code 第四篇的阅读目标：不是只看工具，而是看上下文怎样被装进下一轮请求。
>
> **系列目录**：
> - [（一）请求结构全解](Codex-App-Context-1)
> - [（二）Agent Loop 与工具回填](Codex-App-Context-2)
> - [（三）本地 Transcript 导入机制](Codex-App-Context-3)
> - **（四）上下文增长、Token 与 Cache** ← 本文
> - [（五）Tools 与 App 动态能力](Codex-App-Context-5)
> - [（六）Instructions 与运行时规则](Codex-App-Context-6)
> - [（七）Task、线程与后台能力](Codex-App-Context-7)
> - [（八）CDP 旁路与 WebSocket 证据](Codex-App-Context-8)
> - [（九）复盘方法与 Known Gaps](Codex-App-Context-9)

---

## 一句话总结

Codex App 的上下文不是 `messages[]` 数组，而是 typed `input[]` event log。

这个 log 会持续追加：

```text
developer/user message
assistant message
reasoning
function_call
function_call_output
web_search_call
...
```

所以 input items 会变多。但 token 账面不等于每轮都全价重算，cache read 会吃掉大量重复前缀。

![Codex App viewer 总览](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-viewer-overview.png)

---

## 1. 本篇主 trace

沿用第 2 章的主 trace：

| 字段 | 值 |
|------|----|
| claude-tap session | `4eee2871-96c7-49fe-bf69-30eea486b606` |
| Codex App session | `019e9fb9-c83a-75a0-844b-ed79fe506947` |
| records | 2,653 |
| model | `gpt-5.5` |
| total input tokens | 298,893,316 |
| total output tokens | 859,466 |
| total cache read tokens | 284,650,752 |

这些 total 是 dashboard 对每条 trace row 的 usage 累加。它适合看规模，不适合直接当最终账单。真正分析某一轮成本，要看该 turn 自己的 `response.body.usage`。

---

## 2. input[] 增长方式

Turn 1 的 `request.body.input[]` 只有 3 个 item：

| index | type | role | 内容 |
|------:|------|------|------|
| 0 | `message` | `developer` | permissions、app context、workspace context、repo rules |
| 1 | `message` | `user` | AGENTS.md instructions |
| 2 | `message` | `user` | 用户原始需求 |

Turn 1 output 产生：

```text
reasoning
message(commentary)
function_call(exec_command)
function_call(exec_command)
function_call(exec_command)
```

Turn 2 的 `input[]` 就变成 11 个 item。新增的不是普通聊天消息，而是：

```text
Turn 1 output items
+ Turn 1 function_call_output items
```

所以 Codex App 的上下文增长公式可以写成：

```text
next_input = previous_input
           + previous_output
           + tool_results_since_previous_flush
```

---

## 3. 前 12 轮和最后一轮

主 trace 的 item 数和 token 数：

| turn | input items | output items | input tokens | cache read | reasoning tokens |
|-----:|------------:|-------------:|-------------:|-----------:|-----------------:|
| 1 | 3 | 5 | 25,437 | 3,456 | 516 |
| 2 | 11 | 5 | 38,099 | 24,960 | 209 |
| 3 | 19 | 6 | 50,428 | 3,456 | 188 |
| 4 | 29 | 5 | 54,164 | 50,048 | 174 |
| 5 | 37 | 3 | 54,982 | 54,144 | 41 |
| 6 | 41 | 5 | 55,219 | 54,656 | 41 |
| 7 | 49 | 7 | 67,835 | 55,168 | 492 |
| 8 | 61 | 7 | 86,225 | 37,760 | 507 |
| 9 | 72 | 2 | 96,864 | 85,888 | 122 |
| 10 | 75 | 2 | 98,047 | 96,640 | 63 |
| 11 | 78 | 2 | 100,148 | 97,664 | 59 |
| 12 | 81 | 6 | 100,946 | 99,712 | 104 |
| 2,653 | 5,977 | 2 | 150,503 | 146,304 | 516 |

直接读法：

1. `input items` 从 3 到 5,977，说明 event log 在持续累积。
2. `output items` 通常很少，一轮常见 2–7 个。
3. `cache read` 很高，说明大量旧前缀被命中。

---

## 4. Turn 64 usage 截图

Turn 64 的 response JSON 里可以直接看到 usage：

![Codex App Turn 64 usage](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-viewer-turn64-usage.png)

这一轮：

```json
{
  "input_tokens": 204060,
  "output_tokens": 103,
  "total_tokens": 204163,
  "cache_read_input_tokens": 196480,
  "reasoning_output_tokens": 12
}
```

换成比例：

| 指标 | 数值 |
|------|-----:|
| input tokens | 204,060 |
| cache read | 196,480 |
| cache read / input | 96.3% |
| output tokens | 103 |
| reasoning tokens | 12 |

这就是 Codex App 长会话里最常见的状态：上下文很大，但大部分是 cache read。

---

## 5. cache read 怎么理解

`cache_read_input_tokens` 表示这一轮 input 里有多少 token 来自命中的 prompt cache。

它不改变上下文结构。

```text
input[] 仍然完整传入
cache 只是让重复前缀不按普通 input token 方式处理
```

不要把它理解成：

| 错误理解 | 正确理解 |
|----------|----------|
| cache read 代表上下文没传 | 上下文仍在，只是前缀命中 cache |
| input tokens 高就一定高成本 | 要同时看 cache read |
| cache read 会删掉旧工具结果 | 不会，工具结果仍在 `input[]` |
| cache 机制等同 Claude Code 的 `cache_control` block | Codex App trace 里直接看 Responses usage |

---

## 6. reasoning token

Codex App transcript 里会保留 `reasoning` item。

本 trace 常见形态：

```json
{
  "type": "reasoning",
  "summary": [],
  "encrypted_content": "..."
}
```

usage 里另有：

```json
{
  "reasoning_output_tokens": 516
}
```

读法：

1. trace 能证明这一轮有 reasoning。
2. trace 能看到 reasoning token 数。
3. transcript 通常不能还原 reasoning 明文。

所以文章里可以写“reasoning 参与了上下文和 usage”，不要写“可以读到完整推理过程”。

---

## 7. 和 Claude Code compaction 的差异

Claude Code 第三篇能看到专门的 compaction 调用和 summary block。

Codex App 主 trace 里，本地 transcript 能看到：

| 能看到 | 例子 |
|--------|------|
| input item 继续增长 | 3 → 5,977 |
| usage 继续出现 | `input_tokens` / `cache_read_input_tokens` |
| reasoning item | encrypted reasoning |
| tool result 回填 | `function_call_output` |

但主 trace 不能直接证明：

| 不能直接证明 | 需要什么 |
|--------------|----------|
| raw compact endpoint | CDP WebSocket record |
| 内部 summary 生成请求 | raw network 或更明确 transcript item |
| compact threshold | 多个长会话对比 |

所以这里不要把 Codex CLI 的 `/v1/responses/compact` 直接套到 Codex App。

---

## 8. 长会话读法

长会话里，建议按这个顺序读：

1. 先看顶部总 token、cache read、turn 数。
2. 选一个 turn，看 `response.body.usage`。
3. 看 `request.body.input.length` 和 `response.body.output.length`。
4. 有工具调用时，用 `call_id` 找结果。
5. 有长命令时，用 `session_id` 看 `write_stdin` 是否连续 poll。
6. 如果突然 input items 下降，再去查是否有 summary / compact 证据。

主 trace 的最后一轮：

```text
turn 2653
input items: 5977
output items: 2
input_tokens: 150503
cache_read_input_tokens: 146304
```

这说明：即便 event log 很长，实际每轮新增 output 仍然很小。

---

## 9. 数据速查

| 现象 | 字段 |
|------|------|
| 上下文事件数 | `request.body.input.length` |
| 本轮输出事件数 | `response.body.output.length` |
| 本轮 input token | `response.body.usage.input_tokens` |
| cache 命中 | `response.body.usage.cache_read_input_tokens` |
| reasoning token | `response.body.usage.reasoning_output_tokens` |
| 工具调用 | `response.body.output[].type=function_call` |
| 工具结果 | 后续 `request.body.input[].type=function_call_output` |
| 长命令 poll | `write_stdin.arguments.session_id` |

一句话：

```text
Codex App 的上下文增长看 input[]。
成本和性能要同时看 usage.input_tokens 与 usage.cache_read_input_tokens。
```

---

## 上一篇 / 下一篇

上一篇：[（三）本地 Transcript 导入机制](Codex-App-Context-3)

下一篇：[（五）Tools 与 App 动态能力](Codex-App-Context-5)

回到 [系列索引](Codex-App-Context-Index)。
