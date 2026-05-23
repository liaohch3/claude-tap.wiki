# Claude Code 上下文、Agent Loop 与 Prompt Cache

本文用多份真实 trace 说明 Claude Code 如何把上下文发给模型、如何自动多步执行工具、以及 prompt cache 由谁控制。

| Trace | 场景 | 日期 | 轮次 | 模型 |
| --- | --- | --- | --- | --- |
| `trace_205814.jsonl` | 用 Claude Code 学习 claude-tap 项目 | 2026-05-18 | 24 | `aws.claude-opus-4.6` |
| `trace_231138.jsonl` | 排查 TNTCloud 代理超时、批量卸载应用 | 2026-05-23 | 29+（含 turn 序号跳号） | Opus + Sonnet（Turn 1 标题） |
| `trace_030150.jsonl` | `/resume` 恢复上述 TNTCloud 会话后继续排查 | 2026-05-24 | 25（jsonl 缺 Turn 4–6） | `aws.claude-opus-4.6` |

如果你还不了解这些数据是怎么拿到的，请先看 [[观察机制详解|How-Claude-Code-Is-Observed]]。

## 一次请求里模型看到了什么

Claude Code 使用 Anthropic Messages API。每一轮请求发送到 `/v1/messages`（常见 `?beta=true`），请求体包含以下核心字段：

```json
{
  "model": "aws.claude-opus-4.6",
  "system": [...],       // 系统提示词（分块）
  "messages": [...],     // 对话历史 + 用户输入 + 工具结果
  "tools": [...],        // 暴露给模型的工具 schema
  "stream": true         // 几乎总是流式
}
```

在 `trace_205814` 的 Turn 1 中，这些字段的实际规模是：

| 字段 | 内容 |
| --- | --- |
| `system` | 3 个 block，共 ~27KB |
| `messages` | 119 条消息 |
| `tools` | 26 个工具 |
| `stream` | true |

## System Prompt 的三层结构

`system` 字段不是一个字符串，而是一个分块列表。在 `trace_205814` 中有 3 个 block：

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

**关键观察**：整个 system prompt 在同一会话内通常**不变**。变化主要发生在 `messages` 里。

## Messages：用户输入在哪里

`messages` 是对话历史的线性列表，包含三种角色：

- `user`：用户输入 + system-reminder 注入 + 工具结果
- `assistant`：模型回复（text + thinking + tool_use）

### 首条 user message 的实际内容

在 `trace_205814` 的 Turn 1 中，首条 user message 包含 3 个 text block：

| Block | 长度 | 实际内容 |
| --- | --- | --- |
| [0] | 7,554 chars | `<system-reminder>` 标签：可用的 Skills 列表 |
| [1] | 1,061 chars | `<system-reminder>` 标签：CLAUDE.md 项目指令、当前日期 |
| [2] | 12 chars | **真正的用户输入**：`你看下我这个项目是做啥的` |

Claude Code 会把运行时上下文（skills、CLAUDE.md、项目配置）作为 `<system-reminder>` 标签注入到第一条 user message 里，而不是放在 system prompt 中。用户实际输入的文字只有最后一小段。

## Tool Use 和 Tool Result 的回填

### Turn 1 的模型响应（trace_205814）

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

**关键发现**：messages 在这 24 轮中只增不减，未观察到主动裁剪历史的行为。token 用量会随对话推进而增长；但不能仅凭一份 trace 推断 Claude Code 在所有会话中都不会 compact 或裁剪上下文。

## Agent Loop：何时自动继续、何时停下来

Claude Code 的「自动干活」不是模型自己循环，而是 **harness 根据 API 响应里的 `stop_reason` 驱动内层 loop**。

### 两层循环

```
┌─────────────────────────────────────────────────────────┐
│  外层：会话循环（终端 prompt 等你输入）                      │
│    你打字 → 进入内层 → 内层结束 → 回到 prompt              │
└─────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│  内层：Agent Loop（一次用户指令内的自动多步）                │
│    API → tool_use? → 本地执行 → 再 API → … → end_turn     │
└─────────────────────────────────────────────────────────┘
```

### `stop_reason` 是内层 loop 的核心判据

每条成功 API 响应的 `response.body.stop_reason`：

| stop_reason | Agent Loop 行为 |
| --- | --- |
| **`tool_use`** | **不结束**。Claude Code 本地执行 tool → 把 `tool_result` 写入 `messages` → **立刻再发 API**（不等你输入） |
| **`end_turn`** | **内层结束**。把 assistant 文本展示给你 → **等待下一条用户输入** |
| `max_tokens` | 输出被截断，通常也停（两份 trace 中均未出现） |

**模型不会「决定要不要继续 loop」**——它只输出 content block；是否继续由 Claude Code 读 `stop_reason` 后决定。

### 真实模式（trace_231138）

用户说「全部卸载吧」时，Turn 3–5 形成典型 tool 链：

| Turn | stop_reason | 触发来源 | 说明 |
| --- | --- | --- | --- |
| 3 | `tool_use` | 用户消息 | Bash ×2 |
| 4 | `tool_use` | tool_result | 继续执行 |
| 5 | `end_turn` | tool_result | 列出清单，**问你确认** → 内层结束 |

用户确认后 Turn 6–7 再开一轮 tool 链，Turn 7 `end_turn` 汇报完成。

**规律**：`tool_use → tool_use → … → end_turn`。一次你在终端里说的「一句话」，trace 里可能对应 **多个 API turn**。

### 一次 API 可以带多个 tool

Turn 12（trace_231138）：单次响应里 **4 个 Bash** → 下一 turn 继续 `tool_use` → 再 `end_turn`。

Turn 21：单次响应里 **10 个 Bash** → 仍可能继续 loop。

**结束条件不看「调了几个 tool」**，只看 **最后一次 API 是否 `end_turn`**。

### 其他会让 loop 停下来的情况

| 条件 | trace 里能否看到 |
| --- | --- |
| 模型 `end_turn` 且无需再调 tool | ✅ 最常见 |
| `AskUserQuestion` 等需用户确认 | 本次未用；Turn 5 用文字提问代替 |
| 上游 API/网络错误（502 等） | ✅ 见下文「Trace 缺口」 |
| 用户 Esc / Ctrl+C | 通常无 jsonl 记录 |

## 后台隐式请求：SUGGESTION MODE 与 RECAP

除了主对话，Claude Code 还会发 **不等你输入** 的额外 API。它们也有 `end_turn`，但 **不是** 主 Agent Loop 的一部分。

| 类型 | 如何识别（user message） | stop_reason | 作用 |
| --- | --- | --- | --- |
| **SUGGESTION MODE** | 含 `[SUGGESTION MODE:` | `end_turn` | 生成输入建议 chip |
| **RECAP** | 含 `The user stepped away and is coming back` / `Recap in under` | `end_turn` | 你离开终端后回来时的简短摘要 |
| **会话标题** | Turn 1 常由 Sonnet 生成，无 tools | `end_turn` | UI 标题，非主任务 |

在 `trace_231138` 中：Turn 8/11/15 为 SUGGESTION；Turn 16/36 为 RECAP。

排查 Agent Loop 时，应 **过滤这些 turn**，只看「你的真实指令 + tool 链 + 最终 `end_turn` 回复」。

## `/resume` 如何恢复上下文

`/resume` 不是只读历史浏览，而是**恢复一个可继续推理的会话状态**。目前观测到两种典型模式，差异主要在「恢复后第一条 API 由什么触发」。

### 两个阶段（不变）

1. **打开 resume 选择列表**：Claude Code 在终端列出可恢复会话。这个阶段**不一定**产生模型请求。一次复测中 claude-tap 创建了 `trace_222031.jsonl`，但文件 0 行，说明还没有上游 `/v1/messages` 请求。
2. **选中某个历史会话并继续**：Claude Code 把本地持久化的完整对话（含 tool 链、图片、task-notification 等）重新打包进 `messages`，在用户输入、recap 或继续未完成任务时发给模型。

因此，dashboard 在 `/resume` 列表打开时突然显示很多历史会话，**不等于** Claude Code 已经把这些历史全部发给模型。新的空 trace 只代表 claude-tap 已启动当前会话文件；是否发生模型请求，要看 jsonl 是否新增记录。

### 模式 A：恢复后先 RECAP（trace_214139，2026-05-22）

用户离开终端后再回来，Claude Code 可能注入 recap prompt：

```
The user stepped away and is coming back. Recap in under 40 words...
```

| 观察项 | 值 |
| --- | --- |
| `messages` | 169 条（恢复即大包） |
| 首轮 `input_tokens` | 109,069（大量未命中 cache） |
| `cache_creation_input_tokens` | 26,251 |
| `context_management` | `clear_thinking_20251015` |
| 首轮 stop_reason | `end_turn`（摘要，无 tool） |

后续 `messages` 从 169 增长到 181，在同一恢复上下文上继续追加。

### 模式 B：恢复后直接接用户新消息（trace_030150，2026-05-24）

用户 `/resume` 选中之前的 TNTCloud 排查会话（与 `trace_231138` 同一线程），**没有 RECAP**，直接输入「我重启电脑了 咋还不行呢 也没开tun模式」。

| 观察项 | 值 |
| --- | --- |
| `messages` | **95 条**（含完整历史：图片、卸载/重装、tool 链、task-notification） |
| 首条 user message | 仍保留 `[Image #1]` + PNG block + 最早「TntCloud 节点超时」问题 |
| 最后一条 user message | `<system-reminder>` skills 列表 + **用户新输入** |
| 首轮 stop_reason | **`tool_use`**（4 个 Bash，立刻续排查） |
| 首轮 `input_tokens` | 40,825 |
| `cache_read_input_tokens` | 20,068（**部分前缀仍命中 cache**） |
| `cache_creation_input_tokens` | 6,190 |
| `context_management` | `clear_thinking_20251015` |

**关键对比**：

| | 模式 A（recap） | 模式 B（用户新消息） |
| --- | --- | --- |
| 恢复后首条 API 触发 | RECAP 隐式 user message | 用户真实输入 |
| 首轮常见 stop_reason | `end_turn` | 可能是 `tool_use`（任务未完结时） |
| Cache | 大包 + 高 `input_tokens` | 仍可能部分 `cache_read` |
| RECAP 是否必须 | — | **否** |

### 恢复后 messages 里有什么

`trace_030150` Turn 1 的 95 条 messages 说明 `/resume` 恢复的不是「摘要」，而是**完整 transcript**，包括：

- 首条 user message 里的 **图片 block**（`image/png`，~170KB base64）及 `image-cache/{session-id}/` 引用
- 完整 tool_use / tool_result 链（Bash 卸载、xattr、连通性测试等）
- `<task-notification>` 等 Claude Code 内部通知
- 每条新 turn 仍按 **+2** 规律增长（assistant + tool_result）

### 恢复后的失败与跳号

`trace_030150` 中 Turn 3 返回 `tool_use` 后，Turn 4–6 因 **DNS 解析失败**（`Cannot connect to host aigc.sankuai.com`）未写入 jsonl，Turn 7 重试成功。这与 `trace_231138` 的 502 不同，但现象一样：**turn 序号跳号 ≠ viewer 丢 turn**。

### 结论

- `/resume` = 恢复可继续推理的会话状态，不是只读历史页。
- 恢复后**不一定**有 RECAP；用户直接说话也会触发首轮 API。
- 首轮请求可能立刻进入 Agent Loop（`tool_use`），若任务尚未结束。
- Prompt cache 在 resume 后**不一定全盘 miss**，稳定前缀（system 等）仍可能 `cache_read`。

## Token 与 Prompt Cache 的真实行为

### 用量表（trace_205814）

| Turn | input_tokens | cache_read | cache_create | output | 解读 |
| --- | --- | --- | --- | --- | --- |
| 1 | 74,600 | 19,997 | 6,112 | 173 | 首轮：大量 input 被计费，部分命中已有 cache |
| 2 | **1** | 19,997 | **81,065** | 103 | 新上下文被大量写入 cache |
| 3 | **1** | **101,062** | 1,392 | 103 | 几乎全部命中 cache |
| 8 | 1 | 106,676 | 621 | **1,493** | 长 text 回复（wiki 内容生成） |
| 9 | **82,758** | 26,109 | 0 | 74 | 用户新消息 + recap 触发 cache 结构变化 |
| 10 | 82,732 | 19,997 | 6,112 | **4,404** | 大 output（写 wiki 文件） |
| 20 | 1 | 119,113 | 681 | **5,000** | 最大 output（大文件写入） |

**几个关键观察**：

1. **`input_tokens = 1` 的含义**：不是说请求只有 1 个 token，而是「未被 cache 命中的新增 input 只有 1 个 token」。真实上下文在 `cache_read` + `cache_create` 里。
2. **稳定追加 tool_result 时**：`cache_read` 高、`cache_create` 低。
3. **用户新消息、recap、大结构变化时**：`cache_create` 暴涨，`input_tokens` 跳升。

### Cache 由谁决定：harness + API，不是模型

Prompt cache **不是模型在推理时选择的**，而是三方分工：

| 角色 | 做什么 |
| --- | --- |
| **Claude Code harness** | 在请求里加 `cache_control: { type: "ephemeral" }`，决定 cache 断点放哪 |
| **Anthropic API** | 按前缀 hash 匹配，返回 `cache_read_input_tokens` / `cache_creation_input_tokens` |
| **模型** | 正常生成；对 cache **无感知** |

在 `trace_231138` Turn 5 的请求里可以看到 harness 打的断点：

```
system[1]  cache_control: ephemeral   ← 角色声明
system[2]  cache_control: ephemeral   ← 长段行为规则
messages[6].content[0]  cache_control: ephemeral   ← 上一轮 tool_result（滚动断点）
```

对应 usage：

```
input_tokens: 1
cache_read_input_tokens: 20068
cache_creation_input_tokens: 12739
```

`input_tokens=1` + 大 `cache_read` = 前缀 ~20k token 从 cache 读取，只有末尾增量按全价计费。

**模型只能间接影响命中率**（对话变长、compact、换 model、tool 输出变大导致前缀变化），不能开关 cache。

### 在 trace 里识别 cache

| 位置 | 字段 |
| --- | --- |
| 请求 | `request.body.*.cache_control` |
| 响应 | `response.body.usage.cache_read_input_tokens` |
| claude-tap `.log` 行尾 | `cache_read=… cache_create=…` |

## Trace 缺口：上游失败不会进 jsonl

`trace_231138` 里 turn 序号从 23 跳到 36——中间 Turn 24–35 **没有 jsonl 记录**，`.log` 显示 upstream **502**。

`trace_030150` 里 Turn 4–6 同样缺失，`.log` 显示 **DNS 解析失败**（`Cannot connect to host aigc.sankuai.com`）。

原因：claude-tap 在 upstream 异常时直接返回错误，**不会写入 trace jsonl**；Claude Code 内部的 turn 计数器仍可能递增。

排查时要注意：

- **`turn` 字段** = Claude Code 侧 API 调用序号（含失败、隐式请求）
- **jsonl 行数** = 仅成功代理并落盘的请求
- Viewer 若显示「Turn 37 of 25」，是 **turn 序号 vs 成功记录数** 混用，不一定是 viewer 过滤掉了 turn

502 排查路径：先看 `.log` 里的 upstream 错误，再看 jsonl 中最后一个成功 turn 的 request/response。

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

- Tools 列表在整个会话中**不变**——固定 token 开销。
- 模型不会用到全部工具——`trace_205814` 主要用了 `Read`、`Bash`、`Write`、`Edit`、`WebFetch`；`trace_231138` 几乎全是 `Bash`。

## 响应结构：thinking + text + tool_use

模型的 response content 是一个 block 列表，可能包含：

| Block type | 含义 | trace_205814 |
| --- | --- | --- |
| `thinking` | 推理 block，**不回填**到下轮 messages | Turn 1, 9, 10 |
| `text` | 面向用户的文本输出 | 大多数 turn |
| `tool_use` | 工具调用请求 | 大多数 turn |

**Thinking 不是每轮都有**。24 轮里只有 3 轮有 thinking——首轮、用户回来、大任务开始。工具连续调用阶段（Turn 2–7, 11–24）模型直接输出 `tool_use`，不加 thinking。

## 用 Trace 调试行为的实际路径

### 例 1：为什么 Turn 10 output 特别大（trace_205814）

1. **看 Turn 10 response**：thinking + text + tool_use (Write)。
2. **看 tool_use input**：Write 一个 wiki 文件，content 很长。
3. **看 Turn 9**：recap request，用户离开后回来。
4. **看 cache**：Turn 9 cache 结构变化，Turn 10 重新 cache_create。
5. **结论**：recap 后开启新任务，output 大 → 耗时长。

### 例 2：为什么 turn 序号跳号（trace_231138）

1. **看 jsonl turn 序列**：23 之后直接 36。
2. **看 `.log`**：Turn 24–35 区间 upstream 502。
3. **结论**：失败请求未落盘，不是 viewer 过滤。

### 例 3：Agent 为什么还在跑 Bash（trace_231138 Turn 38–45）

1. **看 stop_reason**：连续 `tool_use`，尚未 `end_turn`。
2. **看 messages 末尾**：tool_result 不断追加。
3. **结论**：内层 Agent Loop 仍在进行，harness 自动续轮，无需用户输入。

## 与 viewer 的结构对应

| Viewer section | Trace 字段 |
| --- | --- |
| System Prompt | `request.body.system` |
| Messages | `request.body.messages` |
| Tools | `request.body.tools` |
| Response | `response.body.content` |
| Token Usage | `response.body.usage` |
| Structural Diff | 相邻 turn 的 `request.body` 差异 |

## 小结

从真实 trace 可以得出 Claude Code 上下文与运行时的核心规则：

1. **System prompt 稳定**：同一会话内通常不变，由 Claude Code 客户端固定注入。
2. **运行时上下文通过 `<system-reminder>` 注入首条 user message**：skills、CLAUDE.md、项目配置。
3. **Messages 在观测到的会话里只增不减**：工具轮次多数 +2（assistant + tool_result）。
4. **Agent Loop 由 `stop_reason` 驱动**：`tool_use` 自动续轮，`end_turn` 停下来等你；一次用户输入可对应多个 API turn。
5. **SUGGESTION / RECAP / 标题生成是后台隐式 API**：有 `end_turn`，但不等于主 Agent Loop 结束或开始。
6. **`/resume` 恢复完整 transcript**：不一定有 RECAP；用户新输入或 recap 均可触发首轮 API；任务未完结时可能直接 `tool_use`；cache 可部分命中。
7. **Prompt Cache 是 harness 工程 + API 基础设施**：Claude Code 标 `cache_control`，模型不参与决策。
8. **Tools 全量传递**：26 个工具每轮都传，schema 是固定开销。
9. **失败的上游请求可能不在 jsonl 里**：用 `.log` + turn 跳号排查。
10. **Thinking 主要在重新理解意图时出现**：工具连续调用阶段通常没有 thinking。
