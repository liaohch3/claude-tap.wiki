# Claude Code 工作机制（八）：Plan Mode 与用户确认

> 本文拆解 **EnterPlanMode / ExitPlanMode** 计划模式，以及 **AskUserQuestion** 结构化问答在 trace 里的完整往返。
> 日志来源：使用 Claude Code 开发 [WyckoffAgent](https://github.com/YoungCan-Wang/WyckoffTradingAgent) 时的会话——`session-2a7e379a`（活跃会话，含 Enter+Exit 完整闭环）、`trace_200510.jsonl`（108 次，含 Enter + AskUserQuestion + 计划文件写入）。
>
> **系列目录**：
> - [（一）请求结构全解](Claude-Code-Context-1)
> - [（二）Agent Loop 与运行时机制](Claude-Code-Context-2)
> - [（三）上下文压缩](Claude-Code-Context-3)
> - [（四）Skills 技能系统](Claude-Code-Context-4)
> - [（五）Agent 子代理](Claude-Code-Context-5)
> - [（六）Memory 记忆系统](Claude-Code-Context-6)
> - [（七）Task 任务与后台通知](Claude-Code-Context-7)
> - **（八）Plan Mode 与用户确认** ← 本文
> - [（九）MCP 集成](Claude-Code-Context-9)

---

## 一句话总结

Plan Mode = 先 **EnterPlanMode**，在 `~/.claude/plans/*.md` 写计划，可选 **AskUserQuestion** 收集选项，再 **ExitPlanMode** 回到正常编码；计划阶段可以调用 **Agent 子代理**协助调研。历史样本中的子代理使用 Sonnet，但这不是当前固定规则，完整机制见[第五章](Claude-Code-Context-5)。

---

## 1. EnterPlanMode / ExitPlanMode

### 1.1 进入（`session-2a7e379a` Turn 11）

![EnterPlanMode — Turn 11 工具定义与后续 Agent 子循环](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-enter-plan-mode.png)

```json
{
  "name": "EnterPlanMode",
  "input": {}
}
```

- 主 loop 仍为 **Opus**，`tools=26`
- `input` 为空对象
- 进入后下一 turn 可立刻调用 **Agent** 做调研（Turn 12 连续 2 个 Agent）

### 1.2 计划文件写入（Turn 32）

```json
{
  "name": "Write",
  "input": {
    "file_path": "/Users/youngcan/.claude/plans/snoopy-enchanting-candle.md",
    "content": "# Plan: Intraday Analysis Module\n\n## Context\n..."
  }
}
```

计划路径模式：`~/.claude/plans/{形容词}-{形容词}-{名词}.md`（随机 slug，与 `trace_200510` 的 `twinkling-baking-corbato.md` 同型）。

### 1.3 退出（Turn 33）

```json
{
  "name": "ExitPlanMode",
  "input": {}
}
```

Turn 33 同轮 **Opus**、`tools=26` 恢复；Turn 35 即开始 TaskCreate 批量任务（见 [（七）§3](Claude-Code-Context-7#3-taskcreate--taskupdate-运行时形态)；终端 checklist UI 见 [（七）§3.2](Claude-Code-Context-7#32-状态流转session-2a7e379a-turn-3699)）。

### 1.4 Plan 阶段的特殊请求（Turn 17 / 19 / 23）

`session-2a7e379a` 在 Plan 期间出现 **`tools=0`、`messages=1`** 的 Opus 请求——user 块为**单文件大段源码**（如 `tail_buy_job.py` 全文），响应 usage 有 input、**content 为空或未完整入库**。

推断（⚠️ 高置信）：Plan Mode 下的 **只读审阅轮**——把文件内容当作 user message 送进模型，且**暂时卸掉 tools**，避免误改代码。精确触发条件 trace 未标注。

### 1.5 Plan 阶段主动 Read AGENTS.md（`session-2a7e379a` T30–31）

Wyckoff 项目把 **`AGENTS.md` 标为 canonical quality spec**，但 [（一）§4.4.1](Claude-Code-Context-1#441-claudemd-指令claudemd) 已证实：`# claudeMd` **只 inline 仓库根 `CLAUDE.md`**，不会自动附带 `Contents of .../AGENTS.md`。

Claude Code TUI 在 Plan 阶段可见模型并行 Read 业务代码与规范文件（与 trace Turn 30–31 一致）：

![Plan 阶段 Read tail_buy_strategy、CLAUDE.md、AGENTS.md](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-plan-read-agents.png)

Plan 收尾写计划文件前，主 loop Opus 会 **主动 Read**：

| Turn | 工具 | 目标 | 说明 |
|------|------|------|------|
| 30 | Bash | `head -5 .../AGENTS.md` + `grep def ... tail_buy_strategy.py` | 快速确认规范存在、函数规模 |
| 30 | Read | `core/tail_buy_strategy.py` offset 157 limit 110 | 分钟线相关 `_ensure_intraday_df` 等 |
| 31 | Read | `AGENTS.md` limit 50 | 质量规范前 50 行进 `tool_result` |

Turn 32 随即 **Write** `~/.claude/plans/snoopy-enchanting-candle.md`（Intraday Analysis Module 计划），Turn 33 **ExitPlanMode**。

**含义**：当 CLAUDE.md 只 *引用* AGENTS.md 而不 inline 全文时，Plan / 编码阶段模型常通过 **Read** 补全规范——这与 claude-tap 自身每轮自动注入 `.claude/CLAUDE.md`（内文含 AGENTS 链接）是同一模式的两面：**引用在 claudeMd，全文靠 Read**。

---

## 2. Plan 与 Agent 子循环的时序

`session-2a7e379a` Turn 11–33 简化：

```
T11  Opus  EnterPlanMode
T12  Opus  Agent ×2          ← 启动子 agent
T13–29 Sonnet/Opus 交替      ← 子 loop（tools=17）+ 偶发 tools=0 审阅
T30–31 Opus  Bash/Read       ← 主 loop 继续充实计划
T32  Opus  Write → plans/*.md
T33  Opus  ExitPlanMode
T34  Sonnet metadata（短 JSON，见（二））
T35  Opus  TaskCreate ×5
```

`trace_200510` 同类片段（Turn 30–42）：

```
T30 EnterPlanMode
T31 Agent → T32–39 Sonnet 子循环（Explore L4）
T40 Write 计划文件
T41 AskUserQuestion
T42 Edit 计划（基于用户答案）
```

**未观察到 ExitPlanMode**（108 条会话可能在退出 Plan 前结束，或用户手动切回）。完整 Enter→Exit 以 **`session-2a7e379a`** 为准。

---

## 3. AskUserQuestion

### 3.1 工具调用（`trace_200510` Turn 41）

```json
{
  "name": "AskUserQuestion",
  "input": {
    "questions": [
      {
        "question": "L2 的「加速突破」通道标签应该归入哪个 track？...",
        "header": "Track 归属",
        "options": [
          { "label": "trend_channel_tags (Recommended)", "description": "..." },
          { "label": "accum_channel_tags", "description": "..." },
          { "label": "两轨都算", "description": "..." }
        ],
        "multiSelect": false
      },
      {
        "question": "L5 洗盘过滤的确认天数 exit_confirm_days 默认设多少？",
        "header": "...",
        "options": [ ... ]
      }
    ]
  }
}
```

特征：结构化 **单选/多选**，带 `header` + `options[].label/description`；可同时问多题。

### 3.2 用户答案回到 messages（Turn 42 tool_result）

```text
Your questions have been answered: "L2 的「加速突破」通道标签应该归入哪个 track？..."="trend_channel_tags (Recommended)", "L5 洗盘过滤的确认天数 exit_confirm_days 默认设多少？"="2天 (Recommended)". You can now continue with these answers in mind.
```

- 答案以 **tool_result 纯文本** 注入，不是新的 user 打字
- 推荐项带 `(Recommended)` 后缀（客户端默认选中？trace 未区分 UI 点击 vs 默认）
- 下一轮 Opus 直接 **Edit** 计划文件（Turn 42）

### 3.3 与 Permission 的关系

本次 trace **未见** Allow/Deny 按钮文案进 API；AskUserQuestion 是 **计划/design 阶段** 的结构化选择题，与 Bash 危险命令权限弹窗是不同机制（后者在保留 trace 中证据较少，本篇不展开）。

---

## 4. 与 Agent Loop 的关系

```mermaid
stateDiagram-v2
    [*] --> Coding: Opus 主 loop
    Coding --> PlanEnter: EnterPlanMode
    PlanEnter --> Research: Agent → Sonnet 子循环
    Research --> PlanWrite: Write ~/.claude/plans/*.md
    PlanWrite --> Ask: AskUserQuestion（可选）
    Ask --> PlanWrite: 答案 → Edit 计划
    PlanWrite --> PlanExit: ExitPlanMode
    PlanExit --> Coding: TaskCreate / 正常编码
```

Plan Mode **不替换** [（二）](Claude-Code-Context-2) 的 stop_reason 模型；只是在 loop 内多一段「只允许改 plan 文件 / 问答」的行为约束（具体约束在 EnterPlanMode 后的 system 或 tool 描述中，trace 未单独 diff system block——Turn 11 vs 12 的 system 长度相同 27740 chars）。

---

## 5. 数据速查

| 指标 | session-2a7e379a | trace_200510 |
|------|-------------|-------------|
| EnterPlanMode | T11 | T30 |
| ExitPlanMode | T33 | 无 |
| AskUserQuestion | 无 | T41 |
| 计划文件 | `snoopy-enchanting-candle.md` | `twinkling-baking-corbato.md` |
| Plan 期间 Agent | T12 | T31 |
| Plan 期间 Read AGENTS.md | T31（limit 50） | 无 |
| claudeMd 路径 | `{repo}/CLAUDE.md` | 未观测 |

---

## 6. 可观测事实 vs 推断

| 结论 | 可信度 |
|------|--------|
| Enter/ExitPlanMode input 为空 `{}` | ✅ |
| 计划写入 `~/.claude/plans/*.md` | ✅ |
| Plan 期间可调用 Agent；历史样本中的子循环使用 Sonnet | ✅ 样本事实；模型不是固定规则 |
| AskUserQuestion 答案经 tool_result 回注 | ✅ |
| Plan 阶段可 Read AGENTS.md（非 claudeMd 注入） | ✅ session-2a7e379a T31 |
| `tools=0` 单文件审阅轮为 Plan 专属 | ⚠️ 高置信推断 |
| ExitPlanMode 后 system prompt 变化 | ❓ 未 diff 出差异 |

---

## 上一篇 / 下一篇 / 系列索引

- [（七）Task 任务与后台通知](Claude-Code-Context-7)
- [（九）MCP 集成](Claude-Code-Context-9)
- [系列索引](Claude-Code-Context-Index)
