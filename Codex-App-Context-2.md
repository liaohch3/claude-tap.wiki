# Codex App 工作机制（二）：Agent Loop 与工具回填

> 本文用 claude-tap 捕获的 Codex App transcript session `4eee2871-96c7-49fe-bf69-30eea486b606`，说明 Codex App 一轮怎么跑、工具结果怎么回填、为什么会有 partial record，以及长命令和 cache 在 trace 里怎么看。
>
> 参考对象：[Claude Code 工作机制（二）：Agent Loop 与运行时机制](Claude-Code-Context-2)。
>
> 本篇讲 transcript 视角。CDP / WebSocket 旁路放到 [（八）CDP 旁路与 WebSocket 证据](Codex-App-Context-8)。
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

Claude Code 的主循环看 `stop_reason=tool_use/end_turn`。

Codex App transcript 里没有这个 Anthropic 字段。Codex App 要看 `response.body.output[]`：

```text
output[] 里出现 function_call
  → Codex App runtime 执行本地工具
  → 工具结果写成 function_call_output
  → 下一轮 request.body.input[] 带着结果继续
```

所以 Codex App 的上下文主轴不是 `messages[]`，而是 `input[]` 这条 typed event log。

![Codex App viewer 总览](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-viewer-overview.png)

---

## 0. 主 trace

| 字段 | 值 |
|------|----|
| claude-tap session | `4eee2871-96c7-49fe-bf69-30eea486b606` |
| Codex App session | `019e9fb9-c83a-75a0-844b-ed79fe506947` |
| client / proxy_mode | `codexapp` / `transcript` |
| transport | `codex-app-transcript` |
| Codex version | `0.137.0-alpha.4` |
| model | `gpt-5.5` |
| cwd | `/Users/youngcan/claude-tap` |
| records | 2,653 |
| completed / partial | 2,166 / 487 |
| first user ask | “基于master新建一个分支和pr 让claude-tap 实现能够监听codexapp” |

这不是一个短 demo。它是一轮真实开发任务：拉分支、读仓库、改监听器、补测试、跑 gate、截图、开 PR。正好能看清 Codex App 的 agent loop。

---

## 1. Loop 看什么字段

Claude Code 的循环可以简化成：

```text
/v1/messages
  → assistant content: tool_use
  → runtime 执行工具
  → 下一轮 messages[] 里放 tool_result
```

Codex App transcript 的循环是：

```text
request.body.input[]
  → response.body.output[]
      reasoning
      message
      function_call
  → runtime 执行 function_call
  → transcript 写入 function_call_output
  → 下一轮 request.body.input[] 带上这些 item
```

可以写成更直接的伪代码：

```typescript
while (true) {
  const response = await runModel({
    instructions,
    input,
    tools,
    metadata,
  });

  const calls = response.output.filter(item =>
    item.type === "function_call" ||
    item.type === "custom_tool_call" ||
    item.type === "web_search_call"
  );

  if (calls.length === 0) break;

  const results = await runtime.run(calls);
  input = input.concat(response.output, results);
}
```

重点就两个：

1. `response.body.output[]` 决定这一轮有没有动作。
2. `request.body.input[]` 保存下一轮继续推理所需的事件历史。

---

## 2. Turn 1：文字和工具同轮出现

Turn 1 的 output 顺序是：

```text
reasoning
message(phase=commentary)
function_call(exec_command)
function_call(exec_command)
function_call(exec_command)
```

![Codex App Turn 1 output](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-viewer-turn1-calls.png)

这说明 Codex App 不是“先回复一句，再下一轮才调用工具”。

同一个 `output[]` 里可以同时出现：

| item | 含义 |
|------|------|
| `reasoning` | 模型推理状态。内容通常不可直接读，trace 里会看到 encrypted / summary 结构 |
| `message` | assistant 可见文字 |
| `function_call` | 请求 runtime 执行工具 |
| `custom_tool_call` | 自定义工具调用 |
| `web_search_call` | 内置 web search 调用 |

本 trace Turn 1 的可见文字是 `message(phase=commentary)`，后面马上跟 3 个 `exec_command`。

---

## 3. `call_id` 是回填主键

Codex App 工具调用长这样：

```json
{
  "type": "function_call",
  "name": "exec_command",
  "call_id": "call_kL48GiOmxdX2R6uxH6DqTz0o",
  "arguments": "{\"cmd\":\"git status --short --branch\",...}"
}
```

工具结果会用同一个 `call_id` 回到后续 `input[]`。

截图里是 **Turn 2**：它把 **Turn 1** 的 `call_kL48GiOmxdX2R6uxH6DqTz0o` 回填成 `result(...)`，输出是 `git status --short --branch` 的结果。

```json
{
  "type": "function_call_output",
  "call_id": "call_kL48GiOmxdX2R6uxH6DqTz0o",
  "output": "Chunk ID: ...\nOutput:\n## master..."
}
```

![Codex App Turn 2 call_id 回填](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-viewer-turn2-callid-output.png)

主 trace 的配对结果：

| 指标 | 数量 |
|------|-----:|
| unique `function_call.call_id` | 1,790 |
| unique `function_call_output.call_id` | 1,790 |
| matched `call_id` | 1,790 |
| missing result | 0 |

读 Codex App trace 时，不要只看“下一条 record”。要按 `call_id` 把调用和结果对上。

---

## 4. 并行工具调用

Turn 1 同轮发出 3 个 `exec_command`：

```text
rg ... MEMORY.md
git status --short --branch
git remote -v
```

它们都在同一个 `response.body.output[]` 里。

这类形态表示模型一次性提出多个 runtime action。runtime 可以并发执行，结果再作为多个 `function_call_output` 回填。

和 Claude Code 对照：

| 语义 | Claude Code | Codex App transcript |
|------|-------------|----------------------|
| assistant 可见文字 | `content[].type=text` | `output[].type=message` |
| 请求工具 | `content[].type=tool_use` | `output[].type=function_call` |
| 调用 id | `tool_use_id` | `call_id` |
| 工具结果 | `tool_result` | `function_call_output` |
| 结果位置 | 下一轮 `messages[]` | 下一轮 `input[]` |

viewer 里为了统一展示，常把 `function_call` 显示成 `tool_use`，把 `function_call_output` 显示成 `tool_result`。这是展示层归一化，不是 raw transcript 字段名。

---

## 5. 长命令：`exec_command` + `write_stdin`

Codex App 运行长命令时，一般是两段式：

```text
function_call(exec_command)
  → 启动进程，返回 session_id

function_call(write_stdin)
  → 用同一个 session_id 继续读取 / 输入 / poll
```

`write_stdin` 的典型参数：

```json
{
  "session_id": 23574,
  "chars": "",
  "yield_time_ms": 30000,
  "max_output_tokens": 60000
}
```

`chars=""` 时，它通常不是给进程输入文本，而是在 poll：看进程有没有新输出、有没有退出。

截图里是 **Turn 64**。左侧还能看到 Turn 64、65、66、67 连续几轮，都是同一段长命令的后续读取。

![Codex App Turn 64 write_stdin](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-viewer-turn64-write-stdin.png)

本 trace 里工具调用分布很清楚：

| 工具 | 调用次数 |
|------|---------:|
| `exec_command` | 1,450 |
| `write_stdin` | 307 |
| `js` | 18 |
| `view_image` | 9 |
| `update_plan` | 4 |
| `_create_pull_request` | 1 |
| `update_goal` | 1 |

`write_stdin` 多次指向同一个 `session_id`，说明它在持续读取同一个长运行进程。

---

## 6. 为什么会有 partial record

这个 session 有：

```text
completed:   2,166
in_progress:   487
```

partial record 不是另一套 loop。它只是 live import 过程中的中间快照。

理解方式：

```text
模型 / runtime 还在输出
  → transcript 已经出现一部分 item
  → claude-tap 先 flush 成 in_progress
  → 后面同一轮完成
  → 再出现 completed record
```

读统计时要注意：

1. 看最终行为，优先看 `completed`。
2. 看 live UI，`in_progress` 很有用。
3. 统计 `call_id` 时按唯一 id 去重，不要把 partial 和历史累计 input 重复算进去。

---

## 7. `message.phase`：commentary 和 final_answer

Codex App 的 assistant 文字在 `message` item 里，还会带 `phase`。

本 trace：

| phase | 数量 |
|-------|-----:|
| `commentary` | 1,996 |
| `final_answer` | 54 |

含义很简单：

| phase | 含义 |
|-------|------|
| `commentary` | 工作中的可见更新 |
| `final_answer` | 本轮给用户的最终答复 |

所以不要把所有 assistant message 都当成最终回复。很多只是工作中途的进度说明。

---

## 8. Context 和 cache 怎么长

Codex App 的 `input[]` 会随着事件历史增长。

本 trace：

```text
request.body.input[] length: 3 → 5,977
response.body.output[] length: 1 → 9
```

截图里是 **Turn 64** 的 response JSON，能直接看到 `usage.input_tokens`、`usage.cache_read_input_tokens`、`usage.output_tokens` 和 `usage.reasoning_output_tokens`。

![Codex App Turn 64 usage](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-viewer-turn64-usage.png)

前 12 轮和最后一轮能看出趋势：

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
| 2653 | 5,977 | 2 | 150,503 | 146,304 | 516 |

这几个数说明：

1. `input[]` 是持续增长的事件日志。
2. 很多旧前缀被 cache 命中，所以 `cache_read_input_tokens` 很高。
3. cache 不改变上下文结构，只改变重复前缀的计费 / 性能表现。

Codex App trace 里不用找 Claude Code 那种 `cache_control` block。这里直接看 Responses usage：

```json
{
  "input_tokens": 150503,
  "cache_read_input_tokens": 146304,
  "output_tokens": 855,
  "reasoning_output_tokens": 516
}
```

---

## 9. `tools[]` 和 runtime 工具不是一回事

Codex App 请求里有：

```text
request.body.tools[]
```

它表示“这一轮模型可见、可调用的工具定义”。

但 Codex App runtime 里还有更多运行时能力，例如：

```text
本地进程
PTY session
图片查看
计划更新
浏览器 / JS 执行
PR 创建
goal 状态
```

在 trace 里，真正发生了什么，要看 `response.body.output[]` 里的 action item，而不是只数 `request.body.tools[]`。

本 trace 每轮可见 tools 是 12 个，但 2,653 条记录里实际出现过的调用集中在 `exec_command`、`write_stdin`、`js`、`view_image` 等 runtime action 上。

---

## 10. 和 Claude Code（二）的核心差异

| 维度 | Claude Code | Codex App transcript |
|------|-------------|----------------------|
| 请求主轴 | `messages[]` | `input[]` typed event log |
| 系统指令 | top-level `system[]` | `instructions` 字符串 + `input[]` 里的 developer message |
| 工具定义 | `tools[]` | `tools[]` |
| 工具调用 | `tool_use` content block | `function_call` output item |
| 工具结果 | `tool_result` content block | `function_call_output` input item |
| loop 信号 | `stop_reason=tool_use/end_turn` | `output[]` 里有没有 action item |
| assistant 文本 | `text` block | `message(phase=commentary/final_answer)` |
| live 中间态 | 通常看最终 HTTP response | transcript import 可看到 `in_progress` partial |
| cache 观察 | `cache_control` + usage | Responses usage 里的 `cache_read_input_tokens` |

最容易混的点是：Codex App 的 `input[]` 不是 Claude Code 的 `messages[]` 换个名字。它更像一条事件日志，里面会同时放 developer / user / assistant message、tool call、tool result、reasoning 状态等 typed item。

---

## 11. 读 Codex App loop 的顺序

直接按这个顺序看：

1. 先看 `response.body.output[].type`。
2. 有 `function_call`，就记下 `name` 和 `call_id`。
3. 去后续 `request.body.input[]` 找同一个 `call_id` 的 `function_call_output`。
4. 如果是长命令，再看 `write_stdin.session_id` 是否反复出现。
5. 看 assistant 文本时区分 `commentary` 和 `final_answer`。
6. 做统计时对 partial record 去重，优先用 completed 行。
7. 看成本 / 上下文时读 `usage.cache_read_input_tokens`。

一句话收尾：

```text
Claude Code 是 messages + stop_reason loop。
Codex App 是 input event log + output action item loop。
```
