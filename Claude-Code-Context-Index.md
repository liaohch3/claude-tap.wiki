# Claude Code 工作机制 — 系列索引

> 本系列通过 [claude-tap](https://github.com/liaohch3/claude-tap) 抓取的真实 API trace，逆向分析 Claude Code 的运行时行为。
> 所有结论标注可信度（✅ 确定 / ⚠️ 高置信推断 / ❓ 未知），不猜测未观测到的行为。

---

## 如何读本系列

**工具**：[claude-tap](https://github.com/liaohch3/claude-tap) — 本地代理，记录 Claude Code ↔ API 的每一次 HTTP 往返（request + response），存入 SQLite，提供 Web Dashboard 可视化浏览。

**trace 来源**：本系列 trace 来自两类真实开发场景：

| 类型 | 仓库 | 说明 |
|------|------|------|
| **Wyckoff 开发** | [WyckoffTradingAgent](https://github.com/YoungCan-Wang/WyckoffTradingAgent) | A 股威科夫分析系统，涉及 MCP server、分钟线策略、持仓诊断等 |
| **文档写作** | [claude-tap](https://github.com/liaohch3/claude-tap) | 本系列文章本身的写作过程，涉及 claude-code-guide 子代理 |

**阅读约定**：

- `Turn N` = claude-tap 中的第 N 次 API 请求（一个 turn = 一次 POST /v1/messages）
- `msgs=N` = 该请求 messages 数组长度
- `tools=N` = 该请求 tools 数组长度（当前内置 29；配置 MCP 后会更大）
- `stop=tool_use / end_turn` = API 响应的 stop_reason

---

## 从五层结构理解 Coding Agent

这九篇不是九个彼此独立的功能。把 Claude Code 看成一个完整的 Coding Agent，核心机制可以归入五层：

```mermaid
flowchart TB
    A[请求契约<br/>system · messages · tools] --> B[编排与任务组织<br/>Agent Loop · 子代理]
    B --> C[上下文生命周期<br/>压缩 · Memory]
    C --> D[能力扩展<br/>Skills · MCP]
    D --> E[运行时控制<br/>后台唤醒 · Human-in-the-loop · 权限]

    E -.执行结果回填.-> A
```

| 层次 | 解决的问题 | 对应篇目 |
|------|------------|----------|
| **请求契约** | 模型每一轮实际收到什么、返回什么 | 第一章 |
| **编排与任务组织** | 一次请求如何演化为多轮行动，工作如何分给独立 Agent | 第二、五章 |
| **上下文生命周期** | 长任务如何压缩，跨会话信息如何保留 | 第三、六章 |
| **能力扩展** | Runtime 如何向模型增加可调用能力 | 第四、九章 |
| **运行时控制** | 无新输入时如何继续，何时必须暂停并交还决定权 | 第七、八章 |

第七章和第八章是一组有意的对照：前者解释 Agent 如何持续自主执行，后者解释 Runtime 如何限制这种自主性。五层最终仍闭合在同一个 Agent Loop 中，而不是五套独立系统。

---

## 篇目

| # | 标题 | 核心内容 |
|---|------|---------|
| [一](Claude-Code-Context-1) | 请求结构全解 | system prompt、messages、tools 数组、system-reminder 注入 |
| [二](Claude-Code-Context-2) | Agent Loop 与运行时机制 | stop_reason 驱动循环、三个缓存断点、adaptive thinking、单模型 + 旁路子请求、`role:"system"` 通告 |
| [三](Claude-Code-Context-3) | 上下文压缩 | Compaction 触发（~80% 窗口）、count_tokens、Summary 格式 |
| [四](Claude-Code-Context-4) | Skills 技能系统 | 能力包结构、渐进加载、调用路径与分发边界 |
| [五](Claude-Code-Context-5) | Agent 子代理 | 触发来源、上下文隔离、前后台执行与结果回填 |
| [六](Claude-Code-Context-6) | Memory 记忆系统 | MEMORY.md 索引注入、Write 落盘、跨会话持久化 |
| [七](Claude-Code-Context-7) | 后台执行、监控与调度 | 后台 Bash、Monitor 事件流、Cron、ScheduleWakeup、task-notification |
| [八](Claude-Code-Context-8) | 运行时控制面：Human-in-the-loop、权限与执行边界 | 三类人工控制点、Plan 状态机、权限规则、Auto Mode 与 headless 边界 |
| [九](Claude-Code-Context-9) | MCP 集成 | 内置工具之外追加 `mcp__<server>__<tool>`、tool_use 往返 |

---

## Session 对照表

claude-tap Dashboard 中的真实会话列表（按时间倒序；**Traces** = API 往返次数，**Tokens** = 累计 token）：

![claude-tap Dashboard 会话列表](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-context-session-dashboard.png)

下表补充 **会话标识**（在 Dashboard 点进详情或 export 时用）及 **系列篇目引用**（截图中无此列）：

| 会话标识 | 用户首问 | 记录数 | 系列中引用 |
|----------|---------|--------|-----------|
| `d4944d46` | （本系列的刷新工作本身） | 长会话（持续增长） | （一）（二），长会话基准 |
| `0ad4a3b3` | 看一下PR 436是干什么的。 | 5 | （二）§4.1 标题预检 |
| `91cf569f` / `1b4ba1ff` / `d49023dc` | 后台执行与调度的无业务标记受控样本 | 8 / 5 / 3 | （七），**2.1.250 基准** |
| `1f11ebbd` / `e7da1a7a` | Plan Mode 交互审批 / headless 受控样本 | 6 / 3 | （八），**2.1.250 基准** |
| `b0e2b5e8` | （blob 未保留，仅响应侧可用） | 138 | （二）参照 |
| `trace_231138` | [Image] 我本地的tntcloude的节点都是超时… | 28 | （一）（二）（四） |
| `trace_172109` | /Users/youngcan/.../mcp_server.py … | 568 | （二）（五） |
| `trace_200510` | 我现在感觉我的算法卖点很离谱… | 108 | （六）（七）（九） |
| `trace_222031` | 我现在感觉我的算法卖点很离谱… | 239 | （二）（六）（九） |
| `trace_153613` | 我想写一个claude code工作机制的文章… | 322 | （二）（三）（四）（九） |
| `session-2a7e379a` | 你对分钟线怎么理解的… | 活跃 | （一）（六）（七）（九） |
| `session-ccaae2f6` | 我现在配置了什么mcp | 27 | — |
| `session-ffcb08f5` | /Users/youngcan/.../holding_diagnostic.py … | 80 | （六） |
| `07e6c1e4…` | 低优先级：mcp_server.py 30m 拉取失败应降级… | 本地 JSONL | （五）§5.2 |

> 当前 trace 库里走 `/v1/messages` 的 Claude Code 会话只有 **3 条**（`d4944d46` / `b0e2b5e8` / `0ad4a3b3`）；库中其余会话是 Cursor（`/cursor/transcript/...`，model 为 grok 系）与云效 MCP（`/ai/mcp`，无 model/messages），**不要计入 claude 会话统计**。`b0e2b5e8` 在 `record_blobs` 中 0 行，其请求侧 tools 数组已不可解引用，只有响应侧可用。
>
> **引用规范**：`d4944d46` 是一条仍在增长的实时会话，因此各章**不以总轮次为论据**。协议结构类结论（缓存断点、请求组装、旁路形态）在每一轮请求里都成立，引用时指向具体轮次作为例证；比例类结论用约数；取决于任务内容的数字（工具调用分布）须标注为本例特征。
>
> `trace_*` 为导入的 JSONL 文件（静态）；`session-*` / `d4944d46` 为 claude-tap 实时捕获（可能仍在增长）。`07e6c1e4…` 为 Claude Code 本地会话 JSONL（非 claude-tap 代理 trace）。`trace_222031` 从 Wyckoff 长会话**中段**导出（首条 API 记录 msgs=223）；表中「用户首问」取自 Turn 1 历史里最早的用户消息，与 Dashboard 摘要（Agent 折叠报告开头）不同。

---

## Known Gaps

以下机制在当前 trace 中**未观测到实例**，不做推断：

| 机制 | 原因 |
|------|------|
| 普通工具拒绝后的下一轮回注 | （八）已观察到 `Write` 权限提示并拒绝，但拒绝后没有继续产生下一次主模型请求；计划审批的批准回注已经实证 |
| `AskUserQuestion` 答案的当前回注外形 | 当前 2.1.250 受控样本未覆盖；（八）只采用官方公开的行为边界 |
| Hooks 执行反馈 | 未配置 hooks 的会话 |
| `ReadMcpResourceTool` 实际返回 | MCP server 未暴露 resources |
| Streaming/SSE 中断恢复 | T117 观测到中断，但恢复机制未实锤 |
| Skill tool_use 调用 | 所有 trace 中模型均未主动调用 `Skill` tool |
| **Prompt Cache 的真实计价** | 当前版本 trace 经第三方中转，网关回填的 `usage` 不符合官方三桶语义（见[（二）§2.4](Claude-Code-Context-2)）。要复核成本需直连 `api.anthropic.com` |
| **thinking 明文内容** | 当前版本响应中 thinking block 出现 0 次（`redact-thinking` beta + `clear_thinking` context management，无法区分成因） |
| **Agent 子循环的报文形态** | 当前 trace 里 `Agent` 的工具定义、以及 6 种可选 agent 类型的清单**都在**（见[（二）§4.2](Claude-Code-Context-2)）。0 次调用的原因是本次会话的 system prompt 写了 "Do not call the AgentTool unless the user requested it" —— 属于**指令约束，不是版本变化**。要抓子循环报文需在没有该约束的会话里显式要求子代理 |

---

## 上一篇 / 下一篇

本页为系列入口。从 [（一）请求结构全解](Claude-Code-Context-1) 开始阅读。
