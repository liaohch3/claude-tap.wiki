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
- `tools=N` = 该请求 tools 数组长度（26 = 内置，43 = 内置 + MCP）
- `stop=tool_use / end_turn` = API 响应的 stop_reason

---

## 篇目

| # | 标题 | 核心内容 |
|---|------|---------|
| [一](Claude-Code-Context-1) | 请求结构全解 | system prompt、messages、tools 数组、system-reminder 注入 |
| [二](Claude-Code-Context-2) | Agent Loop 与运行时机制 | stop_reason 驱动循环、Prompt Cache、多模型调度 |
| [三](Claude-Code-Context-3) | 上下文压缩 | Compaction 触发（~80% 窗口）、count_tokens、Summary 格式 |
| [四](Claude-Code-Context-4) | Skills 技能系统 | SKILL.md 格式、每轮注入 Skill 列表、触发路径 |
| [五](Claude-Code-Context-5) | Memory 记忆系统 | MEMORY.md 索引注入、Write 落盘、跨会话持久化 |
| [六](Claude-Code-Context-6) | Task 任务与后台通知 | TaskCreate/Update、task-notification XML、后台 Bash |
| [七](Claude-Code-Context-7) | Plan Mode 与用户确认 | EnterPlanMode → Agent 调研 → Write 计划 → ExitPlanMode |
| [八](Claude-Code-Context-8) | MCP 集成 | tools 26→43、`mcp__<server>__<tool>` 命名、tool_use 往返 |
| [九](Claude-Code-Context-9) | Agent 子代理 | Sonnet 子循环、tool_result 折叠、双 Agent 并行交错 |

---

## Session 对照表

claude-tap Dashboard 中的真实会话列表（按时间倒序；**Traces** = API 往返次数，**Tokens** = 累计 token）：

![claude-tap Dashboard 会话列表](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-context-session-dashboard.png)

下表补充 **会话标识**（在 Dashboard 点进详情或 export 时用）及 **系列篇目引用**（截图中无此列）：

| 会话标识 | 用户首问 | 记录数 | 系列中引用 |
|----------|---------|--------|-----------|
| `trace_231138` | [Image] 我本地的tntcloude的节点都是超时… | 28 | （一）（二）（四） |
| `trace_172109` | /Users/youngcan/.../mcp_server.py … | 568 | （二）（五）（八） |
| `trace_200510` | 我现在感觉我的算法卖点很离谱… | 108 | （六）（七）（九） |
| `trace_222031` | 我现在感觉我的算法卖点很离谱… | 239 | （二）（六）（九） |
| `trace_153613` | 我想写一个claude code工作机制的文章… | 322 | （二）（三）（四）（九） |
| `session-2a7e379a` | 你对分钟线怎么理解的… | 活跃 | （一）（六）（七）（九） |
| `session-ccaae2f6` | 我现在配置了什么mcp | 27 | （八） |
| `session-ffcb08f5` | /Users/youngcan/.../holding_diagnostic.py … | 80 | （六）（八） |
| `07e6c1e4…` | 低优先级：mcp_server.py 30m 拉取失败应降级… | 本地 JSONL | （五）§5.2 |

> `trace_*` 为导入的 JSONL 文件（静态）；`session-*` 为 claude-tap 实时捕获（可能仍在增长）。`07e6c1e4…` 为 Claude Code 本地会话 JSONL（非 claude-tap 代理 trace）。`trace_222031` 从 Wyckoff 长会话**中段**导出（首条 API 记录 msgs=223）；表中「用户首问」取自 Turn 1 历史里最早的用户消息，与 Dashboard 摘要（Agent 折叠报告开头）不同。

---

## Known Gaps

以下机制在当前 trace 中**未观测到实例**，不做推断：

| 机制 | 原因 |
|------|------|
| Permission 弹窗（Allow/Deny） | 所有 trace 中用户均未拒绝过工具调用 |
| Hooks 执行反馈 | 未配置 hooks 的会话 |
| `ReadMcpResourceTool` 实际返回 | MCP server 未暴露 resources |
| 个人级 `~/.claude/CLAUDE.md` | 仅观测到项目级 `.claude/CLAUDE.md` |
| Streaming/SSE 中断恢复 | T117 观测到中断，但恢复机制未实锤 |
| Skill tool_use 调用 | 所有 trace 中模型均未主动调用 `Skill` tool |

---

## 上一篇 / 下一篇

本页为系列入口。从 [（一）请求结构全解](Claude-Code-Context-1) 开始阅读。
