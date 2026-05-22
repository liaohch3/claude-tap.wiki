# Claude Code 上下文管理

本文以一次真实的 Claude Code 会话为例——**用 Claude Code 学习 claude-tap 项目**——来介绍 Claude Code 的上下文管理方式。本文所有数据来自 `trace_205814.jsonl`，由 `claude-tap` 在 2026-05-18 捕获，共 24 轮请求，模型为 `aws.claude-opus-4.6`。

如果你还不了解这些数据是怎么拿到的，请先看 [[观察机制详解|How-Claude-Code-Is-Observed]]。

## 一次请求里模型看到了什么

Claude Code 使用 Anthropic Messages API。每一轮请求发送到 `/v1/messages`，请求体包含以下核心字段：

```json
{
  "model": "aws.claude-opus-4.6",
  "system": [...],       // 系统提示词（分块）
  "messages": [...],     // 对话历史 + 用户输入 + 工具结果
  "tools": [...],        // 暴露给模型的工具 schema
  "stream": true         // 几乎总是流式
}
```

在本次 trace 的 Turn 1 中，这些字段的实际规模是：

| 字段 | 内容 |
| --- | --- |
| `system` | 3 个 block，共 ~27KB |
| `messages` | 119 条消息 |
| `tools` | 26 个工具 |
| `stream` | true |

## System Prompt 的三层结构

`system` 字段不是一个字符串，而是一个分块列表。在本次 trace 中有 3 个 block：

### Block [0]：计费标识（81 字符）

```
x-anthropic-billing-header: cc_version=2.1.143.f0a; cc_entrypoint=cli; cch=0ce6a;
```

这不是给模型看的提示词，而是 Claude Code 客户端注入的内部计费标识。它告诉 API 这个请求来自 CLI、哪个版本。

### Block [1]：角色声明（57 字符）

```
You are Claude Code, Anthropic's official CLI for Claude.
```

一句话定义角色。设置了 `cache_control: { type: "ephemeral" }`。

### Block [2]：完整行为规则（26,868 字符）

这是真正的系统提示词主体，包含：

- 安全约束（什么可以做、什么拒绝）
- 工具使用规则
- 代码编写规范（不加多余注释、不引入不必要抽象）
- 通信风格（简洁、不用 emoji、直接给结果）
- Git 操作规范
- 环境信息（OS、shell、模型名称、当前日期）
- 内存系统使用说明

同样设置了 `cache_control: { type: "ephemeral" }`。

**本 trace 的关键观察**：整个 system prompt 在 24 轮中**从未变化**。至少在这次会话里，系统提示词是稳定的，变化主要发生在 `messages` 里。

## Messages：用户输入在哪里

`messages` 是对话历史的线性列表，包含三种角色：

- `user`：用户输入 + system-reminder 注入 + 工具结果
- `assistant`：模型回复（text + thinking + tool_use）

### 首条 user message 的实际内容

在本次 trace 中，Turn 1 的首条 user message 包含 3 个 text block：

| Block | 长度 | 实际内容 |
| --- | --- | --- |
| [0] | 7,554 chars | `<system-reminder>` 标签：可用的 Skills 列表 |
| [1] | 1,061 chars | `<system-reminder>` 标签：CLAUDE.md 项目指令、当前日期 |
| [2] | 12 chars | **真正的用户输入**：`你看下我这个项目是做啥的` |

这说明 Claude Code 会把运行时上下文（skills、CLAUDE.md、项目配置）作为 `<system-reminder>` 标签注入到第一条 user message 里，而不是放在 system prompt 中。用户实际输入的文字只有最后一小段。

## Tool Use 和 Tool Result 的回填

### Turn 1 的模型响应

模型返回了 3 个 content block：

```
[0] thinking: "The user wants me to explain how claude-tap observes..."
[1] text: "让我从源码层面给你讲清楚 claude-tap 是怎么观察 Claude Code 的。"
[2] tool_use: name=Read, input={file_path: "...cli.py", offset: 114, limit: 12}
```

模型先思考（thinking），然后给出一段面向用户的文本，最后调用 `Read` 工具读取源码。

### Turn 2 的 messages 增长

Turn 2 的请求里，`messages` 从 119 增长到 121——新增了 2 条：

1. **assistant message**：包含 Turn 1 的 text + tool_use（完整回填）
2. **user message**：包含 `tool_result`，内容是 Read 工具返回的文件片段

```
assistant: "让我从源码层面给你讲清楚..."
           tool_use: Read({file_path: "cli.py", offset: 114})

user:      tool_result for toolu_bdrk_01RGPvN6PESzEvmYFxh2UTAp
           content: "114  CLIENT_CONFIGS: dict[str, ClientConfig] = {\n115    \"claude\": ..."
```

**规律**：每一轮工具调用，messages 增加 2 条（assistant 的 tool_use + user 的 tool_result）。如果一轮有多个 tool_use，它们会打包在同一条 assistant message 里，对应的 tool_result 也打包在同一条 user message 里。

## Messages 增长的完整轨迹

| Turn | messages 数 | 增长原因 |
| --- | --- | --- |
| 1 | 119 | 初始对话历史（前几轮的完整上下文） |
| 2 | 121 | +2: assistant(text+tool_use) + user(tool_result) |
| 3 | 123 | +2: 同上 |
| 4 | 125 | +2: 同上 |
| ... | ... | 每轮稳定 +2 |
| 8 | 133 | Turn 7 的工具结果 + Turn 8 assistant 纯 text 回复 |
| 9 | 135 | **用户发了新消息**（recap request），+2 |
| 24 | 163 | 稳定累积到 163 条 |

**本 trace 的关键发现**：messages 在这 24 轮中只增不减，未观察到主动裁剪历史的行为。这说明在这类会话里，token 用量可能会随对话推进而增长；但不能仅凭一份 trace 推断 Claude Code 在所有会话中都不会 compact、recap 或裁剪上下文。

## `/resume` 如何恢复上下文

另一份 2026-05-22 捕获的真实 trace 记录了一个很典型的场景：用户重新打开 Claude Code 客户端后执行 `/resume`，随后继续一个已有任务。这个 trace 说明 `/resume` 不是只在本地 UI 里展示旧聊天记录；当 Claude Code 需要继续工作、生成回来后的 recap，或处理恢复后的用户输入时，它会把恢复出的历史上下文重新组织成 Messages API 请求发给模型。

需要把 `/resume` 分成两个阶段看：

1. **打开 resume 选择列表**：Claude Code 会在终端里列出可恢复会话。这个阶段不一定会产生模型请求。一次 2026-05-22 的复测中，claude-tap 创建了新的 live trace 文件 `trace_222031.jsonl`，但文件是 0 行，说明还没有捕获到上游 `/v1/messages` 请求。
2. **选中某个历史会话并继续**：一旦 Claude Code 需要恢复现场、生成 recap，或继续处理原来的任务，它会把历史会话重新打包进 `messages` 并发给模型。下面的 `trace_214139.jsonl` 就是这个阶段的证据。

因此，dashboard 在 `/resume` 列表打开时突然显示很多历史会话，并不等于 Claude Code 已经把这些历史全部发给模型。新的空 trace 只代表 claude-tap/live viewer 已经启动了一个当前会话文件；真正是否发生模型请求，要看对应 JSONL 文件是否新增记录。

这份 trace 的首轮请求有几个关键信号：

| 观察项 | 值 |
| --- | --- |
| API path | `/v1/messages?beta=true` |
| request body | 约 422KB |
| `messages` | 169 条 |
| `tools` | 26 个 |
| `input_tokens` | 109,069 |
| `cache_creation_input_tokens` | 26,251 |
| `context_management` | `clear_thinking_20251015` |

在这 169 条 `messages` 里，可以看到恢复后的完整会话脉络：项目指令、memory、skills 列表、用户早前的原始 prompt、assistant 的历史回复、工具结果、任务通知，以及恢复后要继续处理的输入。后续请求中 `messages` 从 169 增长到 181，说明 Claude Code 是在同一个恢复出的上下文上继续追加 assistant/tool_result/user message，而不是开启一个空会话。

这个 trace 还出现了一条 Claude Code 注入的恢复提示：

```
The user stepped away and is coming back. Recap in under 40 words...
```

这类 prompt 会作为新的 user message 进入请求，让模型基于历史上下文生成简短 recap。也就是说，`/resume` 后即使用户还没有输入新的业务问题，Claude Code 也可能为了恢复现场感而触发一次模型调用。

但这不等于每次 `/resume` 都会无条件把所有历史按未缓存 token 重新计费。trace 里可以看到 prompt cache 的作用：

| Turn | messages | input_tokens | cache_read | cache_create | 说明 |
| --- | --- | --- | --- | --- | --- |
| 1 | 169 | 109,069 | 0 | 26,251 | 恢复后首轮请求，发送大量历史上下文 |
| 5 | 177 | 1 | 136,464 | 330 | 稳定追加工具结果，主要命中 cache |
| 6 | 179 | 1 | 26,251 | 111,014 | 上下文结构变化，重建一大段 cache |
| 7 | 181 | 111,124 | 26,251 | 0 | recap 类请求重新读取大量上下文 |

**结论**：`/resume` 的语义更接近"恢复一个可继续推理的会话状态"，而不是"打开一个只读历史记录页面"。恢复后是否立即发模型请求，取决于 Claude Code 是否需要继续未完成任务、处理恢复通知、生成 recap，或响应用户的新输入。一旦触发模型请求，历史消息会进入 `messages`，同时通过 prompt cache 尽量复用稳定的上下文片段。

## Token 与 Cache 的真实行为

这是本次 trace 最有教育意义的部分。来看 token 用量变化：

| Turn | input_tokens | cache_read | cache_create | output | 解读 |
| --- | --- | --- | --- | --- | --- |
| 1 | 74,600 | 19,997 | 6,112 | 173 | 首轮：大量 input 被计费，部分命中已有 cache |
| 2 | **1** | 19,997 | **81,065** | 103 | 新上下文被大量写入 cache |
| 3 | **1** | **101,062** | 1,392 | 103 | 几乎全部命中 cache！ |
| 8 | 1 | 106,676 | 621 | **1,493** | 长 text 回复（wiki 内容生成） |
| 9 | **82,758** | 26,109 | 0 | 74 | 用户新消息触发 cache miss |
| 10 | 82,732 | 19,997 | 6,112 | **4,404** | 大 output（写 wiki 文件） |
| 20 | 1 | 119,113 | 681 | **5,000** | 最大 output（大文件写入） |

**几个关键观察**：

1. **input_tokens = 1 的含义**：从 Turn 2 开始几乎每轮 input 都是 1。这不是说请求只有 1 个 token——而是说"未被 cache 命中的新增 input 只有 1 个 token"。真正的 input 上下文在 cache_read + cache_create 里。
2. **Cache 的命中模式**：当上下文稳定（只新增 tool_result）时，cache_read 高、cache_create 低。当发生大变化（用户新消息、大文件写入）时，cache 需要重建（cache_create 暴涨、cache_read 下降）。
3. **Turn 9 的 cache miss**：用户在 Turn 8 之后离开又回来，触发了一个 recap（`The user stepped away and is coming back. Recap in under 40 words...`）。这条新消息导致缓存结构变化，input_tokens 从 1 跳到 82,758。

## Tools：26 个工具暴露给模型

Claude Code 在每一轮都传递完整的 26 个工具 schema：

```
Agent, AskUserQuestion, Bash, CronCreate, CronDelete, CronList, Edit,
EnterPlanMode, EnterWorktree, ExitPlanMode, ExitWorktree, Monitor,
NotebookEdit, PushNotification, Read, ScheduleWakeup, Skill,
TaskCreate, TaskGet, TaskList, TaskOutput, TaskStop, TaskUpdate,
WebFetch, WebSearch, Write
```

**观察**：
- Tools 列表在整个会话中**不变**——所有 26 个工具每轮都传。
- 这是 token 的固定开销。工具 schema 带有完整的参数描述和 JSON Schema，占不少 token。
- 模型不是所有工具都会用到——本次会话主要用了 `Read`、`Bash`、`Write`、`Edit`、`WebFetch`。

## 响应结构：thinking + text + tool_use

模型的 response content 是一个 block 列表，可能包含：

| Block type | 含义 | 本次出现 |
| --- | --- | --- |
| `thinking` | trace/viewer 中可观察到的推理相关 block，不回填到下轮 messages | Turn 1, 9, 10 |
| `text` | 面向用户的文本输出 | 大多数 turn |
| `tool_use` | 工具调用请求 | 大多数 turn |

**Thinking 不是每轮都有**。在本次 trace 中，24 轮里只有 3 轮有 thinking（Turn 1, 9, 10）。这些恰好是需要"重新理解意图"的时刻——首轮、用户回来、大任务开始。工具连续调用阶段（Turn 2-7, 11-24）模型直接输出 tool_use，不加 thinking。

## 用 Trace 调试行为的实际路径

以本次 trace 为例，如果你想排查"为什么 Turn 10 的 output 特别大（4404 tokens, 77秒）"：

1. **看 Turn 10 的 response**：包含 thinking + text + tool_use (Write)。thinking 有 1198 字符在规划写什么。
2. **看 tool_use 的 input**：`Write` 一个 wiki 文件，content 很长。
3. **看 Turn 9**：用户新消息是 recap request，说明用户离开后回来了。
4. **看 cache**：Turn 9 的 cache_read 只有 26k（远低于 Turn 8 的 106k），说明 cache 被部分清除。Turn 10 重新 cache_create 了 6112，说明结构发生了变化。
5. **结论**：用户回来后触发了重新理解上下文（recap），然后 Turn 10 是真正开始新任务（写 wiki），所以有完整的 thinking → text → write 流程，耗时 77 秒是因为 output 很大。

这就是 trace 的价值——你能从"77 秒好慢"追溯到具体原因，而不是猜测。

## 与 viewer 的结构对应

Viewer 里你看到的每个 section 对应 trace 里的具体字段：

| Viewer section | Trace 字段 |
| --- | --- |
| System Prompt | `request.body.system` |
| Messages | `request.body.messages` |
| Tools | `request.body.tools` |
| Response | `response.body.content` |
| Token Usage | `response.body.usage` |
| Structural Diff | 相邻 turn 的 `request.body` 差异 |

## 小结

从这份真实 trace 可以得出 Claude Code 上下文管理的几个核心规则：

1. **System prompt 稳定**：在这份 trace 中同一会话内不变，由 Claude Code 客户端固定注入。
2. **运行时上下文通过 `<system-reminder>` 注入到首条 user message**：包括 skills、CLAUDE.md、项目配置。
3. **Messages 在本 trace 中只增不减**：多数工具轮次 +2（assistant + tool_result），未观察到历史裁剪。
4. **`/resume` 会恢复可继续推理的上下文**：恢复后触发模型请求时，历史 messages 会重新进入请求，而不是只在本地展示。
5. **Tools 全量传递**：26 个工具每轮都传，schema 是固定 token 开销。
6. **Cache 是 token 节省的关键**：稳定期间 input_tokens 接近 0，真实上下文全在 cache_read 里。用户新消息、`/resume` recap 或大变化会触发 cache 重建。
7. **Thinking 仅在理解意图时出现**：工具连续调用阶段不产生 thinking。
