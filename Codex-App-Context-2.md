# Codex App 工作机制（二）：Agent Loop 与工具回填

> 本文基于 claude-tap 捕获的真实 Codex App transcript session `4eee2871-96c7-49fe-bf69-30eea486b606`，拆解 Codex App 的运行时 loop、工具调用回填、partial record、长命令轮询和 cache 行为。
> 参考对象：[Claude Code 工作机制（二）：Agent Loop 与运行时机制](Claude-Code-Context-2)。
>
> **证据边界**：本 session 是 `transport=codex-app-transcript`，不是 CDP raw WebSocket capture。因此本文确认的是“Codex App 本地 transcript 被 claude-tap 导入并映射后的运行时事实”，不把它写成 raw network frame 结论。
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

Claude Code 的 loop 主要看 `stop_reason=tool_use/end_turn`；Codex App transcript 里没有这个 Anthropic 字段。Codex App 的 loop 要看 `response.body.output[]` 里是否出现 `function_call`、`custom_tool_call`、`web_search_call` 等行动 item，以及下一轮 `request.body.input[]` 是否出现对应的 `function_call_output` / `custom_tool_call_output`。

可以用一句话概括：

```text
模型输出 typed output item
  → Codex App runtime 执行本地工具 / 内置工具
  → transcript 写入 *_call_output
  → claude-tap flush 成下一条 Responses-style record
  → 下一轮 input 带着完整历史继续推理
```

这不是“assistant 说完一句话就停”。同一轮 output 可以同时包含：

```text
reasoning
message(role=assistant, phase=commentary/final_answer)
function_call(exec_command / write_stdin / js / ...)
custom_tool_call
web_search_call
tool_search_call
```

---

## 0. 本文主 trace

本文使用的主 trace 是：

| 字段 | 值 |
|------|----|
| claude-tap session | `4eee2871-96c7-49fe-bf69-30eea486b606` |
| Codex App session | `019e9fb9-c83a-75a0-844b-ed79fe506947` |
| client/proxy_mode | `codexapp` / `transcript` |
| transport | `codex-app-transcript` |
| Codex version | `0.137.0-alpha.4` |
| model | `gpt-5.5` |
| cwd | `/Users/youngcan/claude-tap` |
| records | 2,653 imported records |
| completed / partial | 2,166 completed / 487 in-progress partial |
| first user ask | “基于master新建一个分支和pr 让claude-tap 实现能够监听codexapp” |

为什么这个 trace 适合讲 Agent Loop：

1. 它不是玩具会话，而是一次真实开发任务：新增 Codex App transcript listener、补测试、跑 gate、截图、开 PR。
2. 它覆盖了文件读取、git、测试、长运行 pytest polling、截图、浏览器/JS、PR 创建和 goal 更新等多种工具行为。
3. 它包含 live import 的 partial records，能解释 claude-tap 观察 Codex App 时为什么会看到 `in_progress` 快照。

---

## 1. Codex App Loop：typed output 驱动，而不是 stop_reason 驱动

Claude Code（二）的核心是：

```text
POST /v1/messages
  → response.stop_reason == tool_use
  → 执行 tool_use
  → tool_result 作为 user message 回填
  → 再 POST /v1/messages
```

Codex App transcript 的观测形态不同：

```text
request.body.input[]                 ← 历史 typed event log
        ↓
response.body.output[]
  reasoning
  message(role=assistant)
  function_call(...)
  custom_tool_call(...)
        ↓
Codex App local runtime
        ↓
transcript response_item:
  function_call_output(...)
  custom_tool_call_output(...)
        ↓
claude-tap flush
        ↓
下一条 request.body.input[]
```

对应的伪代码更像这样：

```typescript
async function runCodexAppLoop(historyInput, tools) {
  while (true) {
    const response = await submitResponsesLikeTurn({
      instructions,
      input: historyInput,
      tools,
      metadata,
    });

    const output = response.output;
    transcript.append(output);

    const calls = output.filter(isRuntimeAction);
    if (calls.length === 0) {
      // 没有新的 function/custom/web action；
      // 如果有 final_answer，控制权通常回到用户。
      break;
    }

    const results = await runLocalRuntimeActions(calls);
    transcript.append(results);

    historyInput = historyInput.concat(output, results);
  }
}
```

注意这段是基于 transcript 行为的抽象，不是 Codex App 源码。我们能确定的是 typed item 链，不知道内部具体用 Promise、队列还是 worker pool。

---

## 2. Turn 1：同轮文字 + 并行 shell 调用

主 trace Turn 1 的用户需求是让 claude-tap 实现 Codex App 监听。模型第一轮没有只“回复计划”，而是直接输出了一条可见 commentary，然后并发发出 3 个 `exec_command`：

```text
Turn 1 output:
  reasoning
  message(assistant, phase=commentary)
  function_call(exec_command)
  function_call(exec_command)
  function_call(exec_command)
```

assistant message：

```text
我先做一轮很短的仓库/记忆校准，然后从 `master` 拉一个干净分支开工...
```

3 个 shell call：

| call | 命令 | 目的 |
|------|------|------|
| `call_q8j...` | `rg -n "claude-tap|Codex|codex|listen|..." /Users/youngcan/.codex/memories/MEMORY.md` | 先查 memory / 既有上下文 |
| `call_kL4...` | `git status --short --branch` | 看当前分支和工作树 |
| `call_dfR...` | `git remote -v` | 确认远端 |

这和 Claude Code 的 “text 和 tool_use 同轮共存” 很像，但字段名不同：

| 语义 | Claude Code | Codex App transcript |
|------|-------------|----------------------|
| 给用户看的文字 | `content[].type=text` | `message(role=assistant, phase=commentary)` |
| 请求执行工具 | `content[].type=tool_use` | `output[].type=function_call` |
| 配对 id | `tool_use_id` | `call_id` |
| 下一轮结果 | `tool_result` | `function_call_output` |

---

## 3. 工具结果如何回填：call_id 是主键

Turn 1 里的 `function_call` 形态：

```json
{
  "type": "function_call",
  "name": "exec_command",
  "call_id": "call_kL48GiOmxdX2R6uxH6DqTz0o",
  "arguments": "{\"cmd\":\"git status --short --branch\",...}"
}
```

下一轮 input 中会出现同一个 `call_id` 的结果：

```json
{
  "type": "function_call_output",
  "call_id": "call_kL48GiOmxdX2R6uxH6DqTz0o",
  "output": "Chunk ID: ...\nWall time: ...\nProcess exited with code 0\nOutput:\n..."
}
```

主 trace 的配对统计：

| 指标 | 数量 |
|------|-----:|
| 唯一 `function_call` call_id | 1,790 |
| 唯一 `function_call_output` call_id | 1,790 |
| 成功配对 | 1,790 |
| 缺失结果 | 0 |

这说明在这份导入后的 transcript 中，所有可见的 Responses `function_call` 都能找到对应结果。这里按唯一 `call_id` 统计，而不是按 record 里 item 出现次数统计，因为 live import 会产生 partial records，历史 input 也会累计重复出现旧 item。

viewer 中经常把它显示成 `tool_use` / `tool_result`，这是展示层归一化：

| raw item | viewer 统一展示 |
|----------|----------------|
| `function_call` | `tool_use` |
| `function_call_output` | `tool_result` |
| `custom_tool_call` | custom/tool use |
| `custom_tool_call_output` | custom/tool result |

---

## 4. 并行工具调用：同一轮可以发多个 call

主 trace 前几轮已经能看到并行调用：

| Turn | output item 摘要 | 说明 |
|------|------------------|------|
| 1 | `message` + 3 个 `exec_command` | memory/git/remote 并行校准 |
| 2 | `message` + 3 个 `exec_command` | fetch、读规则、全仓搜索并行 |
| 3 | `message` + 4 个 `exec_command` | branch + hard-rules/workflow/gates 并行 |
| 7 | `message` + 5 个 `exec_command` | 同时读 CLI/client/listener/dashboard 入口 |
| 12 | `message` + 4 个 `exec_command` | 验证 Codex App JSONL 结构和 token usage |

这和 Claude Code（二）里的并行 `tool_use` 一样：模型可以一次提出多个独立工具请求，runtime 执行后把多个结果都写回历史。

但是 transcript 不暴露内部调度策略。我们可以确定：

| 结论 | 证据 |
|------|------|
| 同一轮 output 可包含多个 `function_call` | Turn 1/2/3/7/12 |
| 每个 call 通过 `call_id` 独立配对结果 | 1,790/1,790 配对 |
| 工具结果进入后续 input，而不是直接替换原 output | 后续 `request.body.input[]` |
| 内部是否 Promise.all / 队列 / worker pool | transcript 不暴露 |

---

## 5. 长运行命令：`write_stdin` 是 poll/续读机制

主 trace 中最典型的长运行命令是全量 pytest。Turn 63 发起：

```text
uv run pytest tests/ -x --timeout=60
```

后续多个 turn 并没有重新发起 pytest，而是用 `write_stdin` 轮询已有 session：

```text
Turn 64: function_call(write_stdin)
Turn 65: function_call(write_stdin)
Turn 66: function_call(write_stdin)
Turn 67: function_call(write_stdin)
```

`write_stdin` 参数形态：

```json
{
  "type": "function_call",
  "name": "write_stdin",
  "arguments": "{\"session_id\":61247,\"chars\":\"\",...}",
  "call_id": "call_..."
}
```

`chars=""` 时，语义通常是 poll 当前 terminal session 的最新输出；如果 `chars` 非空，则是向已有进程写 stdin。

主 trace 的去重统计：

| 工具 | 唯一 call_id 数 |
|------|----------------:|
| `exec_command` | 1,450 |
| `write_stdin` | 307 |
| `js` | 18 |
| `view_image` | 9 |
| `update_plan` | 4 |
| `_create_pull_request` | 1 |
| `update_goal` | 1 |

`write_stdin` 最频繁的 session：

| session_id | `write_stdin` 出现次数 |
|------------|-----------------------:|
| `61247` | 28 |
| `2584` | 24 |
| `69409` | 18 |
| `7053` | 15 |
| `79807` | 15 |

这说明 Codex App runtime 对长命令不是“每轮重跑”，而是维护一个 terminal session，然后通过 `write_stdin` / poll 把输出逐步带回模型。

---

## 6. partial records：为什么会有 in_progress

主 trace 里有两类 record：

| response status | 数量 | 含义 |
|-----------------|-----:|------|
| `completed` | 2,166 | 已有完整 output/usage 边界 |
| `in_progress` | 487 | live import 时的未完成快照 |

这些 `in_progress` record 来自 claude-tap 的 Codex App transcript watcher：文件还在增长时，importer 可以把当前已经看到的 output 先 flush 给 dashboard，使 live viewer 不必等最终 `token_count`。

这也解释了一个统计陷阱：

| 统计口径 | 结果 | 能不能当执行次数 |
|----------|------|------------------|
| output item 出现次数：`function_call(exec_command)=2804` | 包含 partial 重复和导入快照 | 不能直接当真实执行次数 |
| 唯一 `call_id`：`exec_command=1450` | 按调用 id 去重 | 更适合当真实调用数 |
| `function_call_output` 的唯一 call_id | 1,790 | 可用于验证工具结果配对 |

所以读 Codex App live trace 时，建议遵守这个顺序：

```text
先看 response.status 是否 completed
再用 call_id 去重
最后再看 input[] 历史累计
```

不要把 `input[]` 中每次重复出现的历史工具结果相加，当成“工具又执行了一次”。

---

## 7. message phase：commentary 与 final_answer

主 trace 中 assistant message 有两个常见 phase：

| phase | 数量 | 说明 |
|-------|-----:|------|
| `commentary` | 1,996 | 过程中给用户的短更新 |
| `final_answer` | 54 | 一段工作结束后交还控制权 |

这对应 Codex App 的用户体验：它在执行过程中会频繁发 commentary，让用户知道当前在做什么；真正结束某个子任务时，才发 `final_answer`。

前 120 个 turn 里能看到很清楚的节奏：

| Turn | 行为 |
|------|------|
| 1 | commentary + 仓库/记忆校准工具 |
| 5 | commentary + 切分支命令 |
| 18 | commentary + 准备新增 `codex_app_transcript` 模块 |
| 28 | commentary + 新增测试 |
| 60 | commentary + 开始 ruff/pytest gate |
| 64-67 | commentary/write_stdin 轮询 pytest |
| 79 | commentary + 全量测试通过后的 diff/check |
| 93-120 | commentary + 生成真实 dashboard 截图证据 |

因此 Codex App 的 loop 不是单纯的“tool until done”。它是：

```text
边执行工具
边通过 commentary 更新用户
在子任务收口时 final_answer
```

---

## 8. Prompt Cache：大上下文靠 cache read 扛住

这条 2,653-record session 的 usage 累加：

| usage 字段 | 累计 |
|------------|-----:|
| `input_tokens` | 298,893,316 |
| `cache_read_input_tokens` | 284,650,752 |
| `output_tokens` | 859,466 |
| `reasoning_output_tokens` | 331,169 |
| `response.total_tokens` 字段累计 | 299,752,782 |

这里要注意：viewer/session summary 可能会把 input、output、cache read 用不同口径合计；本文只按 record 的 `response.body.usage` 字段解释，不把 `total_tokens` 当成本估算。

前 12 个 turn 的 cache 行为很直观：

| Turn | input items | tools | output items | input | cache read | output | reasoning |
|------|------------:|------:|-------------:|------:|-----------:|-------:|----------:|
| 1 | 3 | 12 | 5 | 25,437 | 3,456 | 787 | 516 |
| 2 | 11 | 12 | 5 | 38,099 | 24,960 | 497 | 209 |
| 3 | 19 | 12 | 6 | 50,428 | 3,456 | 510 | 188 |
| 4 | 29 | 12 | 5 | 54,164 | 50,048 | 399 | 174 |
| 5 | 37 | 12 | 3 | 54,982 | 54,144 | 157 | 41 |
| 6 | 41 | 12 | 5 | 55,219 | 54,656 | 314 | 41 |
| 7 | 49 | 12 | 7 | 67,835 | 55,168 | 879 | 492 |
| 8 | 61 | 12 | 7 | 86,225 | 37,760 | 914 | 507 |
| 9 | 72 | 12 | 2 | 96,864 | 85,888 | 303 | 122 |
| 10 | 75 | 12 | 2 | 98,047 | 96,640 | 266 | 63 |
| 11 | 78 | 12 | 2 | 100,148 | 97,664 | 323 | 59 |
| 12 | 81 | 12 | 6 | 100,946 | 99,712 | 449 | 104 |

几个观察：

1. input items 从 Turn 1 的 3 个快速增长到 Turn 12 的 81 个，说明工具调用链不断进入历史。
2. `cache_read_input_tokens` 在 Turn 4 以后通常占 input 的大部分。
3. Turn 3、Turn 8 的 cache read 明显下降，说明 prefix 变化或时间/边界变化会影响 cache 命中。
4. 这份 transcript 不暴露 block 级 cache breakpoint，因此不能像 Claude Code（二）那样还原 “system/tools/messages 三个 cache_control 断点”。

后期也能看到大上下文依然主要靠 cache：

| Turn | input items | input | cache read | output |
|------|------------:|------:|-----------:|-------:|
| 2644 | 5,927 | 141,665 | 137,088 | 558 |
| 2647 | 5,949 | 145,908 | 138,624 | 141 |
| 2651 | 5,969 | 149,779 | 144,768 | 512 |
| 2653 | 5,977 | 150,503 | 146,304 | 855 |

所以 Codex App loop 的成本/性能关键不是“input 很大”四个字，而是：

```text
typed input 历史持续增长
  + prompt cache 持续命中稳定前缀
  + partial/live import 让 viewer 能提前看到进行中状态
```

---

## 9. 上下文增长：input[] 是历史日志，不是上一轮增量

主 trace 的 `input[]` 长度：

| 指标 | 数值 |
|------|-----:|
| 最小 input items | 3 |
| 最大 input items | 5,977 |
| 最小 output items | 1 |
| 最大 output items | 9 |

为什么 input 会这么大？因为它不是“上一轮新增内容”，而是完整历史 typed event log：

```text
developer message
user messages
assistant messages
reasoning items
function_call
function_call_output
custom_tool_call
custom_tool_call_output
web_search_call
tool_search_call / output
...
```

这也是为什么本文不使用累计 input item 出现次数来表示真实事件数。比如同一个早期 `function_call_output` 会在后续很多轮 input 中反复出现，因为它是历史上下文的一部分。

读法建议：

| 你想知道什么 | 应看哪里 |
|--------------|----------|
| 这一轮模型新做了什么 | `response.body.output[]` |
| 工具有没有结果 | 后续 `request.body.input[]` 中同 `call_id` 的 `*_output` |
| 工具真实调用数量 | 唯一 `call_id` |
| 上下文变多到什么程度 | 每轮 `input[]` 长度 / usage input |
| live import 是否还没完成 | `response.body.status=in_progress` 或 `capture.codex_app_partial=true` |

---

## 10. 与 Claude Code（二）的核心差异

| 维度 | Claude Code | Codex App transcript |
|------|-------------|----------------------|
| 循环信号 | `stop_reason=tool_use/end_turn` | output 中是否有 action item |
| 请求结构 | `system + tools + messages` | `instructions + input[] + tools` |
| 工具调用 | `tool_use` content block | `function_call` / `custom_tool_call` |
| 工具结果 | user message 中的 `tool_result` | 下一轮 input 中的 `function_call_output` / `custom_tool_call_output` |
| 并行调用 | 同一 response 多个 `tool_use` | 同一 output 多个 `function_call` |
| 长命令 | Bash tool result / background shell | `write_stdin(session_id, chars="")` poll |
| prompt cache 证据 | 可见 `cache_control` 断点和 cache_creation | usage 只见 `cache_read_input_tokens`，不见 block 级断点 |
| live 中间态 | SSE stream 可观察 | transcript watcher 可写 `in_progress` partial record |
| raw 网络 | proxy trace 直接捕获 | 本 trace 是 transcript import，raw 需 CDP |

一句话：Claude Code（二）是在解释 Anthropic Messages loop；Codex App（二）是在解释 Responses-style typed event log 如何被桌面 runtime 执行并写回 transcript。

---

## 11. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| 主 trace 有 2,653 条 Codex App transcript records | SQLite session `4eee2871-...` | ✅ 确定 |
| 其中 2,166 completed、487 in_progress partial | `response.body.status` / `capture.codex_app_partial` | ✅ 确定 |
| output 中有 `function_call` 后，结果通过同 `call_id` 的 `function_call_output` 回到后续 input | 1,790/1,790 call_id 配对 | ✅ 确定 |
| 同一轮可出现多个 `function_call` | Turn 1/2/3/7/12 | ✅ 确定 |
| `write_stdin` 用于轮询或写入已有 terminal session | 307 个唯一 `write_stdin` call_id，参数含 `session_id` | ✅ 确定 |
| `commentary` 是过程中更新，`final_answer` 多用于交还控制权 | message phase 分布 | ✅ 确定 |
| prompt cache 对长上下文很关键 | usage 中 `cache_read_input_tokens` 大量命中 | ✅ 确定 |
| Codex App 具体内部调度实现是 Promise.all / queue / worker pool | transcript 不暴露 | ❓ 未知 |
| raw WebSocket request body 与 import record 完全同构 | 本 trace 不是 CDP capture，不能确认 | ⚠️ 需 CDP |
| `output_counter` 的原始出现次数等于真实执行次数 | 不成立，partial records 和历史累计会重复 | ✅ 确定 |

---

## 上一篇 / 下一篇

上一篇：[（一）请求结构全解](Codex-App-Context-1)

下一篇：[（三）本地 Transcript 导入机制](Codex-App-Context-3)
