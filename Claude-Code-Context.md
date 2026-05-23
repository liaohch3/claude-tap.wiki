# Claude Code 上下文、Agent Loop 与 Prompt Cache

本文说明 Claude Code 如何把上下文发给模型、如何驱动多步工具执行、以及 prompt cache 由谁控制。

**阅读方式**：先读 [证据样本目录](#证据样本目录)，了解每份 trace 是什么场景；再按需跳读各章节。每个章节先讲**通用规则**，再贴**证据举例**——举例只用来印证规则，不是规则本身。

如果你还不了解 trace 是怎么抓到的，请先看 [[观察机制详解|How-Claude-Code-Is-Observed]] 和 [[如何阅读一份 Trace|Reading-Traces]]。

---

## 证据样本目录

下面三份（加一份 resume 补充）是本文引用的真实 trace。**先知道「这份文件记录了什么故事」**，后面章节才好对号入座。

### 样本 A — `trace_205814.jsonl`（学项目 + 写 wiki）

| 项 | 内容 |
| --- | --- |
| **日期** | 2026-05-18 |
| **你在做什么** | 用 Claude Code 了解 claude-tap 项目，后来让它写 GitHub wiki |
| **对话特点** | 读源码（`Read`）、写文件（`Write`/`Edit`）、长 text 回复；24 轮成功 API |
| **Turn 1 规模** | `messages`=119（会话中段切入），`system`≈27KB，`tools`=26 |
| **适合说明** | system prompt 结构、`<system-reminder>` 注入、messages +2 增长、**cache 稳定命中**、thinking 何时出现、大 output 排查 |
| **不适合说明** | `/resume`、图片输入、纯 Bash 排查 |

**故事线（压缩）**：「你看下我这个项目是做啥的」→ 读 `cli.py` / `proxy.py` 讲观察机制 → 连续 tool 读代码 → 你离开又回来（recap）→ 写 wiki 文件（Turn 10 output 4404 tokens）。

---

### 样本 B — `trace_231138.jsonl`（TNTCloud 排查）

| 项 | 内容 |
| --- | --- |
| **日期** | 2026-05-23 |
| **你在做什么** | 本地 TntCloud 节点全超时；卸载 Clash/其他代理；查开关、执行 xattr；测外网连通性 |
| **对话特点** | 几乎全是 `Bash`；首条带**截图**；Turn 1 为 Sonnet 生成标题（无 tools） |
| **规模** | jsonl 约 55 条成功记录，turn 序号到 75；**Turn 24–35 缺失**（upstream 502） |
| **适合说明** | Agent Loop（`tool_use` 链）、SUGGESTION / RECAP、**turn 跳号**、cache 断点、一次 API 多 Bash |
| **不适合说明** | 读源码/wiki 写作、resume 恢复 |

**故事线（压缩）**：截图 + 「节点超时」→ 排查代理配置 → 「全部卸载」→ 多轮 Bash 删除 → 重装 + xattr → 开关打开后恢复 → 测社交媒体/AI 网站 → 中间 502 断档 → 继续排查卡巴斯基等。

---

### 样本 C — `trace_030150.jsonl`（`/resume` 后继续排查）

| 项 | 内容 |
| --- | --- |
| **日期** | 2026-05-24 |
| **你在做什么** | `/resume` 选中样本 B 的同一会话，重启电脑后 TNT 仍超时，继续查 AnyConnect / 卡巴斯基 |
| **对话特点** | Turn 1 即 **95 条 messages**（完整历史已恢复）；**无 RECAP**；首轮直接 `tool_use` |
| **规模** | jsonl 约 26 条，turn 到 29；**Turn 4–6 缺失**（DNS 解析失败） |
| **适合说明** | `/resume` 恢复完整 transcript、resume 后 cache 部分命中、resume 后直接续 Agent Loop |
| **不适合说明** | 从零开始的会话、RECAP 触发（本样本没有） |

**故事线（压缩）**：resume → 「我重启了还不行」→ 4 个 Bash 查 utun/Cisco → 你说没用 VPN → 关 AnyConnect（中间 DNS 失败跳号）→ 你贴终端报错 → 转向查 `proxies: []` → 对比另一台电脑 → 查卡巴斯基是否拦截。

---

### 补充样本 — `trace_214139.jsonl`（`/resume` + RECAP）

| 项 | 内容 |
| --- | --- |
| **日期** | 2026-05-22 |
| **场景** | resume 后注入「The user stepped away… Recap in under 40 words…」 |
| **Turn 1** | `messages`=169，`input_tokens`=109,069，首轮 `end_turn` 摘要 |
| **适合说明** | resume 后 **先 RECAP 再干活** 的模式、resume 大包 cache miss |

> **三份主样本怎么选**：学「正常长会话 + cache」看 A；学「工具链 + 失败跳号」看 B；学「resume」看 C（无 recap）和 214139（有 recap）。

---

## 1. 请求结构：每轮 API 长什么样

### 通用规则

Claude Code 使用 Anthropic Messages API，几乎总是 `POST /v1/messages?beta=true`，body 核心字段：

```json
{
  "model": "aws.claude-opus-4.6",
  "system": [...],
  "messages": [...],
  "tools": [...],
  "stream": true,
  "context_management": { "edits": [...] }
}
```

| 字段 | 作用 |
| --- | --- |
| `system` | 分块系统提示（见第 2 章） |
| `messages` | 线性对话历史 + 工具结果（见第 3–5 章） |
| `tools` | 每轮全量 26 个工具 schema（见第 4 章） |
| `context_management` | 如 `clear_thinking_20251015`，控制 thinking 块处理 |

**每一轮**模型看到的 = 当前全部 `system` + 全部 `messages` + 全部 `tools`（不是「只发最后一句」）。

### 在 trace 里怎么看

| 想看什么 | 字段 |
| --- | --- |
| 本轮上下文有多大 | `request.body.messages` 数组长度 |
| 是否流式 | `request.body.stream` |
| 响应是否还要继续 loop | `response.body.stop_reason`（见第 6 章） |

### 证据举例

**样本 A，Turn 1**：`messages`=119，`tools`=26，`system` 3 block ~27KB —— 说明会话可以从「已有很长历史」的中段开始被 tap 到。

**样本 C，Turn 1**：`messages`=95 —— resume 后第一轮就带着完整历史，不是空会话。

---

## 2. System Prompt：三层分块

### 通用规则

`system` 是 **block 数组**，不是单个字符串。Claude Code 在同一会话内通常固定注入 3 块：

| Block | 内容 | cache |
| --- | --- | --- |
| [0] | `x-anthropic-billing-header: cc_version=…; cc_entrypoint=cli; cch=…` | 无 |
| [1] | `You are Claude Code, Anthropic's official CLI for Claude.` | `ephemeral` |
| [2] | 完整行为规则（安全、工具、Git、环境、风格等，~27KB） | `ephemeral` |

Block [0] 是**计费/版本标识**，不是给模型读的「人设」。Block [2] 才是真正的系统指令主体。

同一会话内 system **通常不变**；变化主要在 `messages`。

### 在 trace 里怎么看

`request.body.system[]` → 看每块的 `text` 和 `cache_control`。

### 证据举例

**样本 A / B / C**：三轮会话 system 结构一致，仅 `cc_version` / `cch` 哈希随客户端版本变化。

**样本 C，Turn 1**：`cc_version=2.1.148.944` —— 与样本 B 不同日期，可对照客户端升级。

---

## 3. Messages：历史、注入与用户输入

### 通用规则

`messages` 是 **只增不减** 的线性列表（在观测到的会话中未见到 mid-session 裁剪）：

| 角色 | 常见内容 |
| --- | --- |
| `user` | 你的文字、粘贴的终端输出、`<system-reminder>`、`<task-notification>`、`tool_result` |
| `assistant` | `text`、`thinking`（下轮不回填）、`tool_use` |

**运行时上下文不进 system**，而是 Claude Code 注入到 **首条 user message** 的 `<system-reminder>` 里：

- Skills 列表
- CLAUDE.md / 项目指令
- 当前日期等

你真正打的那句话，往往只是最后一个 text block。

**多模态**：图片作为 `image` block 出现在 user message（PNG base64 + `image-cache/{session-id}/` 引用）。

### 在 trace 里怎么看

- 首条 `messages[0]`：分 block 看哪些是 reminder、哪些是用户原文、是否有 `image`
- 最后一条 `messages[-1]`：本轮 API 的直接触发内容（用户话 / tool_result / 隐式 prompt）

### 证据举例

**样本 A，Turn 1 首条 user message**：

| Block | 内容 |
| --- | --- |
| [0] | `<system-reminder>` Skills 列表 |
| [1] | `<system-reminder>` CLAUDE.md、日期 |
| [2] | **用户输入**：`你看下我这个项目是做啥的` |

**样本 B，Turn 1 首条**：`[Image #1]` + 截图 + 「TntCloud 节点为什么超时」。

**样本 C，Turn 1 末条**：`<system-reminder>` skills + **「我重启电脑了 咋还不行呢 也没开tun模式」** —— resume 后新输入追加在完整历史之后。

---

## 4. Tools：每轮全量 schema

### 通用规则

每轮 API 携带 **完整 26 个工具**（Agent, Bash, Read, Write, WebFetch, …），schema 含 JSON Schema 描述，是固定 token 开销。列表在同一会话内**不变**。

模型实际只会用到其中几个；用哪些取决于任务，不是 harness 动态裁剪。

### 在 trace 里怎么看

`request.body.tools[]` — 数量与名称；`response.body.content[]` 里 `type=tool_use` 的 `name`。

### 证据举例

| 样本 | 主要用到的工具 |
| --- | --- |
| A | `Read`, `Write`, `Edit`, `WebFetch` |
| B, C | 几乎全是 `Bash` |
| B Turn 1 | Sonnet、**tools=0**（仅生成会话标题） |

---

## 5. Tool 回填与 messages 增长

### 通用规则

一轮 tool 交互后，messages 典型 **+2**：

1. `assistant`：上轮 `text` + `tool_use`（多个 tool 可打包在同一条）
2. `user`：对应 `tool_result`(s)

若 assistant 只回复 text、不调 tool，则 +1 条 assistant；**你发新消息**时 +1 条 user，然后进入新的内层 loop。

```
Turn N:   … messages 长度 L
Turn N+1: … L+2  （assistant tool_use + user tool_result）
```

### 在 trace 里怎么看

对比相邻 turn 的 `request.body.messages.length` 和 Structural Diff（viewer）。

### 证据举例

**样本 A**：

| Turn | messages | 原因 |
| --- | --- | --- |
| 1 | 119 | 初始历史 |
| 2 | 121 | +2 tool 回填 |
| 9 | 135 | 用户新消息（recap）+2 |

**样本 C**：Turn 1→2→3 从 95→97→99；Turn 11 与 12 同为 109（SUGGESTION 不增长 messages，见第 7 章）。

---

## 6. Agent Loop：何时自动续轮、何时停下

### 通用规则

Claude Code 有两层循环：

```
外层：终端 prompt 等你输入
内层：一次输入内的 tool_use → 执行 → 再 API → … → end_turn
```

**内层是否继续，看 `response.body.stop_reason`**（harness 决定，不是模型「想不想继续」）：

| stop_reason | 行为 |
| --- | --- |
| `tool_use` | 执行 tool → 写 tool_result → **立即** 再请求 API |
| `end_turn` | 展示回复 → **等你输入** |
| `max_tokens` | 输出截断，通常也停（样本中未出现） |

一次你在终端说的一句话，trace 里可能对应 **多个 turn**。

### 在 trace 里怎么看

每个 turn 的 `response.body.stop_reason` + 最后一个 `user` 是「你的话」还是 `[tool_result]`。

### 证据举例

**样本 B — 一句话 → 多 turn**（「全部卸载吧」）：

| Turn | stop_reason | 触发 |
| --- | --- | --- |
| 3 | `tool_use` | 用户消息，Bash ×2 |
| 4 | `tool_use` | tool_result |
| 5 | `end_turn` | 列出清单问你确认 |

**样本 B — 单轮多 tool**：Turn 12 一次响应 4 个 Bash；Turn 21 一次 10 个 Bash；仍可能继续 `tool_use`。

**样本 C — resume 后立即 loop**：Turn 1 对用户新消息直接 `tool_use`（4 个 Bash），任务未完结时不先 `end_turn`。

---

## 7. 隐式请求：SUGGESTION、RECAP、标题

### 通用规则

Claude Code 会发 **不等你输入** 的额外 API。它们也有 `end_turn`，但 **不是** 你在主对话里下的指令：

| 类型 | 识别方式（user message） | 作用 |
| --- | --- | --- |
| **SUGGESTION MODE** | 含 `[SUGGESTION MODE:` | 输入框建议 chip |
| **RECAP** | 含 `stepped away` / `Recap in under` | 离开终端后回来时的短摘要 |
| **会话标题** | Turn 1、Sonnet、无 tools | UI 标题 |

排查 Agent Loop 或算「你说了几轮」时，应 **过滤** 这些 turn。

### 证据举例

| 样本 | 出现位置 |
| --- | --- |
| B | SUGGESTION Turn 8/11/15；RECAP Turn 16/36 |
| C | SUGGESTION Turn 11/23；**无 RECAP** |
| A | Turn 9 用户离开 → recap 类 user message |
| 214139 | resume 后首轮即 RECAP |

**样本 C Turn 11→12**：messages 长度不变（109）—— SUGGESTION 回复不写回主 transcript 增长（或同轮替换），与正常 +2 不同。

---

## 8. Prompt Cache：谁决定、怎么读

### 通用规则

Prompt cache **不是模型选的**，分工如下：

| 角色 | 职责 |
| --- | --- |
| **Claude Code harness** | 在 block 上标 `cache_control: { type: "ephemeral" }` |
| **Anthropic API** | 前缀匹配 → `cache_read` / `cache_create` |
| **模型** | 无感知，正常生成 |

常见断点：`system[1]`、`system[2]`、以及 **滚动到对话末尾** 的 block（如最近一条 `tool_result`）。

读 usage 时注意：

- **`input_tokens` 很小（如 1）** ≠ 请求只有 1 token，而是「未缓存的新增 input 很少」
- 真实上下文量在 `cache_read_input_tokens` + `cache_creation_input_tokens`

| 场景 | 典型 pattern |
| --- | --- |
| 稳定追加 tool_result | `input_tokens≈1`，`cache_read` 高 |
| 用户新消息 / recap / 结构大变 | `input_tokens` 跳升，`cache_create` 涨 |
| resume | 可能大包计费，也可能 **部分** `cache_read` |

### 在 trace 里怎么看

| 位置 | 字段 |
| --- | --- |
| 请求 | `*.cache_control` |
| 响应 | `usage.cache_read_input_tokens`, `usage.cache_creation_input_tokens` |
| `.log` 行尾 | `cache_read=… cache_create=…` |

### 证据举例

**样本 A — 稳定工具链后 cache 命中**：

| Turn | input | cache_read | cache_create |
| --- | --- | --- | --- |
| 2 | 1 | 19,997 | 81,065 |
| 3 | 1 | 101,062 | 1,392 |

**样本 B，Turn 5**：`input=1`, `cache_read=20068`, `cache_create=12739`；断点在 `system[1/2]` + `messages[6].content[0]`。

**样本 C，Turn 1（resume 后）**：`input=40825`, `cache_read=20068` —— resume **不等于** 全盘 cache miss。

**样本 A，Turn 9（recap）**：`input=82758`, `cache_read=26109` —— 用户回来，结构变化，cache 重建。

---

## 9. `/resume`：会话恢复

### 通用规则

`/resume` = 恢复 **可继续推理** 的会话状态，不是只读历史浏览器。

**两阶段**：

1. **打开列表**：可能 **零** API 请求（空 jsonl 文件正常）
2. **选中继续**：本地完整 transcript 打进 `messages`（含图片、tool 链、task-notification）

**恢复后第一条 API 的触发器**（观测到的几种，非互斥）：

| 触发 | 首轮常见表现 |
| --- | --- |
| RECAP 隐式 prompt | `end_turn` 短摘要 |
| 用户直接输入 | 可能立刻 `tool_use` |
| 未完成任务自动续 | `tool_use` 链 |

**RECAP 不是 resume 的必经步骤。**

### 证据举例

| | 样本 214139 | 样本 C |
| --- | --- | --- |
| 触发 | RECAP | 用户：「我重启了还不行」 |
| Turn 1 messages | 169 | 95 |
| Turn 1 stop_reason | `end_turn` | `tool_use` |
| Turn 1 input_tokens | 109,069 | 40,825（部分 cache_read） |

**样本 C 恢复的 95 条** 包含：样本 B 的截图、卸载/重装/xattr 全链路 —— 证明 resume 是 **完整 transcript**，不是摘要。

---

## 10. 响应结构：thinking、text、tool_use

### 通用规则

`response.body.content[]` 可能含：

| type | 回填到下轮 messages？ | 何时常见 |
| --- | --- | --- |
| `thinking` | **否** | 重新理解意图：首轮、用户回来、大任务开始 |
| `text` | 是（assistant message） | 几乎每轮 |
| `tool_use` | 是（assistant message） | 需要执行工具时 |

工具连续调用阶段常 **无 thinking**，直接 `tool_use`。

### 证据举例

**样本 A**：24 轮中仅 Turn 1、9、10 有 thinking —— 对应「首次理解」「用户回来」「开始写 wiki 大任务」。

**样本 B Turn 1**：Sonnet 仅 `end_turn` text，无 tool —— 标题生成。

---

## 11. Trace 缺口与排错

### 通用规则

claude-tap **只记录成功代理** 的上游请求。失败时：

- jsonl **无记录**
- Claude Code **turn 计数器仍递增**
- `.log` 有 upstream 错误

因此：

- **`turn` 字段** = 客户端 API 调用序号（含失败、隐式请求）
- **jsonl 行数** = 成功落盘数
- Viewer「Turn 37 of 25」= 序号 vs 记录数混用，**不一定是丢 turn**

常见失败类型：502、DNS 解析失败、连接超时等。

### 排错步骤（通用）

1. 看 jsonl turn 序列是否有跳号
2. 看同名 `.log` 跳号区间的 error
3. 看最后一个成功 turn 的 request/response，理解失败前在做什么

### 证据举例

| 样本 | 缺失 turn | `.log` 原因 |
| --- | --- | --- |
| B | 24–35 | upstream 502 |
| C | 4–6 | `Cannot connect to host aigc.sankuai.com`（DNS） |

**样本 A — 慢 turn 排查**（Turn 10 output 4404）：

1. Turn 10 response：`thinking` + `Write` 长 content
2. Turn 9：recap 后 cache 结构变化
3. 结论：大 output + 重新理解上下文，不是「模型卡住」

**样本 C — resume 后还在 Bash**（Turn 24–25）：连续 `tool_use` + messages 末尾 tool_result → 内层 loop 未结束。

---

## 12. Viewer 字段对照

| Viewer section | Trace 字段 |
| --- | --- |
| System Prompt | `request.body.system` |
| Messages | `request.body.messages` |
| Tools | `request.body.tools` |
| Response | `response.body.content` |
| Token Usage | `response.body.usage` |
| Structural Diff | 相邻 turn 的 `request.body` 差异 |

---

## 速查：核心规则一览

| # | 规则 |
| --- | --- |
| 1 | 每轮 API = 完整 `system` + 完整 `messages` + 全量 26 tools |
| 2 | 运行时上下文在首条 user 的 `<system-reminder>`，不在 system |
| 3 | messages 观测到的会话里只增不减；tool 轮次多数 +2 |
| 4 | Agent Loop 由 `stop_reason` 驱动：`tool_use` 续轮，`end_turn` 等你 |
| 5 | SUGGESTION / RECAP / 标题是隐式 API，分析主对话时要过滤 |
| 6 | Prompt cache 由 harness 标 `cache_control`，模型不参与 |
| 7 | `/resume` 恢复完整 transcript；RECAP 可选；可能直接 `tool_use` |
| 8 | jsonl 缺 turn 时先查 `.log` upstream 错误，不是 viewer 过滤 |
| 9 | thinking 主要在「重新理解意图」时出现，工具链中常省略 |

---

## 章节 ↔ 样本 交叉索引

| 章节 | 首选样本 | 补充样本 |
| --- | --- | --- |
| 请求结构 | A Turn 1 | C Turn 1 |
| System Prompt | A / B / C 任意 | — |
| Messages 注入 | A 首条 user | B 图片；C resume 末条 |
| Tools | A Read/Write | B/C Bash；B Turn 1 无 tools |
| messages +2 | A Turn 2 | C Turn 1→3 |
| Agent Loop | B Turn 3–7 | C Turn 1 |
| 隐式请求 | B SUGGESTION/RECAP | C 无 RECAP；214139 RECAP |
| Prompt Cache | A Turn 2–3 | B Turn 5；C Turn 1 |
| `/resume` | C | 214139 |
| Trace 缺口 | B 502 | C DNS |
| thinking | A Turn 1/9/10 | B 标题 Turn |
