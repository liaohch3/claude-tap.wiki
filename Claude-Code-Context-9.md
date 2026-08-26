# Claude Code 工作机制（九）：Agent 子代理

> 本文拆解 **`Agent` tool** 启动的子代理在 trace 里的行为：输入形态、Sonnet 子循环、结果如何折叠回主 session。
> 调度层概述见 [（二）§4 多模型调度](Claude-Code-Context-2#多模型调度不止-turn-1-的-sonnet)。
> 日志来源：使用 Claude Code 开发 [WyckoffAgent](https://github.com/YoungCan-Wang/WyckoffTradingAgent) 时的会话——`trace_200510.jsonl`（108 次）、`session-2a7e379a`（活跃会话）、`trace_222031.jsonl`（239 次）；`trace_153613` 为撰写本系列时的 `claude-code-guide` 子代理样例（claude-tap 仓库，非 Wyckoff）。
>
> **系列目录**：
> - [（一）请求结构全解](Claude-Code-Context-1)
> - [（二）Agent Loop 与运行时机制](Claude-Code-Context-2)
> - [（三）上下文压缩](Claude-Code-Context-3)
> - [（四）Skills 与 Commands](Claude-Code-Context-4)
> - [（五）Memory 记忆系统](Claude-Code-Context-5)
> - [（六）Task 任务与后台通知](Claude-Code-Context-6)
> - [（七）Plan Mode 与用户确认](Claude-Code-Context-7)
> - [（八）MCP 集成](Claude-Code-Context-8)
> - **（九）Agent 子代理** ← 本文

---

## 一句话总结

`Agent` tool = 主 loop（Opus）派出一子任务；子任务在 **独立 API 请求链** 上用 **Sonnet + 精简 tools** 跑多轮，最后只把 **摘要 tool_result** 塞回主 session——子 loop 的 20+ 条 messages **不会** 进入主 history。

---

## 1. 与 TaskCreate 的区别

| | `Agent` tool（本篇） | TaskCreate（[（六）](Claude-Code-Context-6)） |
|--|---------------------|---------------------------------------------------|
| 目的 | 派子代理执行探索/调研 | 在主会话维护待办 checklist |
| 执行者 | 另一串 Sonnet API | 仍是主 Opus loop |
| 上下文 | 子 loop 独立 messages | 同一 messages 数组 |
| 典型输入 | `subagent_type` + 自包含 `prompt` | `subject` + `description` |

（一）§3.3 已列 Agent 工具定义；本篇补 **trace 运行时**。

---

## 2. 启动：Opus 上的 Agent tool_use

![Agent 启动 — Turn 2 Opus 响应含 Agent tool_use](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-agent-launch.png)

### 2.1 Explore 子代理（`trace_200510` Turn 2）

主 loop 第二条 API（Turn 2，`msgs=1`，Opus，`tools=26`）：

```json
{
  "name": "Agent",
  "input": {
    "subagent_type": "Explore",
    "description": "Explore sell signal logic",
    "prompt": "I need to understand the sell/exit signal logic in this Wyckoff Analysis project. Find all files related to sell signals, exit conditions, or stop-loss logic. Look for: ..."
  }
}
```

（一）工具描述要求：**prompt 必须自包含**——子 agent **看不到**主 session 历史。

### 2.2 计划阶段的 Agent（Turn 31）

```json
{
  "subagent_type": "Explore",
  "description": "Explore L4 trigger integration",
  "prompt": "In .../core/wyckoff_engine.py, I need to understand how layer4_triggers() results are used downstream..."
}
```

与 [（七）](Claude-Code-Context-7) Plan Mode 衔接：EnterPlanMode → Agent 调研 → Write 计划。

### 2.3 双 Agent 并行（`session-2a7e379a` Turn 12）

同轮响应含 **2 个** `Agent` tool_use（两个 Explore 任务）。客户端随后发起 **两路** Sonnet 子 loop（trace 层表现为交替/并行 turn，需按 `tool_use_id` 区分）。

---

## 3. 子循环：Sonnet + tools=17

`trace_200510` Turn 3–15（Turn 2 发起 Agent 之后）：

| Turn | 模型 | messages | tools |
|------|------|----------|-------|
| 3 | Sonnet | 1 | **17** |
| 4 | Sonnet | 3 | 17 |
| … | … | 递增 | 17 |
| 15 | Sonnet | 25 | 17 |

子 loop 内正常 Read/Bash/Grep，`stop_reason=tool_use` 直到 Turn 15 `end_turn`。

终端侧，子代理运行时会显示 **Ruminating** 状态，并标注 `tool_use_id`、`subagent_type` 与 `description`（与 trace 里 Agent tool_use 的 input 字段一一对应）。样例来自 `session-2a7e379a` Plan 阶段的 Explore 子代理：

![子代理运行中 — TUI 显示 Ruminating、subagent_type 与 description](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-agent-subagent-tui.png)

`trace_153613` Turn 237–250 为同类模式但 **`tools=4`**（更窄的子 agent 工具集）。

详见 [（二）§4.C](Claude-Code-Context-2#多模型调度不止-turn-1-的-sonnet)。

---

## 4. 折叠回主 loop：Turn 16 的断崖

![Turn 15 — Sonnet 子 loop 最后一轮，25 messages，17 tools](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-agent-fold-turn15.png)
![Turn 16 — Opus 主 loop 恢复，3 messages，26 tools](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-agent-fold-turn16.png)

| Turn | 模型 | messages | 说明 |
|------|------|----------|------|
| 15 | Sonnet | **25** | 子 loop 最后一轮 |
| 16 | Opus | **3** | 主 loop 恢复 |

Turn 16 的 user 消息含 **Agent 的 tool_result**（约 **10,029 字符**），内容为 Explore 报告摘要（Markdown 长文，开头 `Now I have a comprehensive picture. Let me compile the full report...`）。

要点：

- 子 loop 25 条对话 **不** 出现在 Turn 16 的 messages 里
- 主 loop 只收到 **一份压缩报告** 作为 tool_result
- 主 loop 从 `msgs=3` 继续累加（assistant tool_use + user tool_result + 可能的前序）

---

## 5. 双 Agent 并行调度（`session-2a7e379a` Turn 12–29）

![双 Agent 并行 — T12 Opus 启动后 Sonnet 交错](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-dual-agent-left.png)
![双 Agent 并行 — T20–T27 继续交错直到结束](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-dual-agent-right.png)

### 5.1 启动

Turn 12（Opus，`tools=26`）同轮输出 **2 个 Agent tool_use**：

```json
[
  { "id": "toolu_...Ym", "name": "Agent", "input": { "subagent_type": "Explore", "description": "Explore tail_buy intraday logic", ... } },
  { "id": "toolu_...Y5", "name": "Agent", "input": { "subagent_type": "Explore", "description": "Explore Agent tool patterns", ... } }
]
```

### 5.2 交错模式

客户端为两个子 loop **轮流分配** turn 编号，msgs 成对递增：

```
T13  Sonnet  msgs= 1  tools=17  stop=tool_use   ← Agent A 第1轮
T14  Sonnet  msgs= 1  tools=17  stop=tool_use   ← Agent B 第1轮
T15  Sonnet  msgs= 3  tools=17  stop=tool_use   ← Agent A 第2轮
T16  Sonnet  msgs= 3  tools=17  stop=tool_use   ← Agent B 第2轮
T17  Opus    msgs= 1  tools= 0  stop=           ← Plan 审阅轮（穿插，见（七）§1.4）
T18  Sonnet  msgs= 5  tools=17  stop=tool_use   ← Agent A 第3轮
...
T24  Sonnet  msgs= 9  tools=17  stop=tool_use
T25  Sonnet  msgs= 9  tools=17  stop=tool_use
T26  Sonnet  msgs=11  tools=17  stop=tool_use
T27  Sonnet  msgs=11  tools=17  stop=tool_use
T28  Sonnet  msgs=13  tools=17  stop=end_turn   ← Agent A 结束
T29  Sonnet  msgs=13  tools=17  stop=end_turn   ← Agent B 结束
T30  Opus    msgs=23  tools=26  stop=tool_use   ← 主 loop 恢复
```

关键观察：

- **两路 messages 独立**：A 和 B 各自 1→3→5→…→13，互不干扰
- **turn 编号共享主序列**：两路交替占用 T13/T14、T15/T16…，中间可穿插 Opus 审阅轮（T17/T19/T23）
- **结束不同步**：本例两路恰好同步到 msgs=13 结束；但这不是必然——一路先 `end_turn` 后另一路继续递增的情况理论上存在

### 5.3 合并回主 loop

Turn 30 的 messages 从 T11 的 19 增长到 23——差值 4 = 1 assistant（含 2 个 Agent tool_use）+ 1 user（含 2 个 tool_result + EnterPlanMode 结果等）。

两个 Agent **各自返回独立 tool_result**，通过 `tool_use_id` 配对：

```
tool_result (Agent A): id=toolu_...Ym  "I now have a complete picture. Here is a thorough report..."
tool_result (Agent B): id=toolu_...Y5  "Now I have a comprehensive picture. Here is the complete findings report..."
```

与单 Agent 模式（§4）一致：子 loop 的 N 条 messages **不合并**，只返回最终摘要。

---

## 6. 与 TaskOutput / 后台 Agent 的关系

[（六）](Claude-Code-Context-6) TaskOutput 工具 description（trace 内嵌）说明：

| 任务类型 | 完成后如何取结果 |
|----------|------------------|
| bash 后台 | Read `output-file` |
| **local_agent** | **直接用 Agent tool_result**；勿 Read `.output`（symlink 到 JSONL 子会话） |
| remote_agent | Read 流式 output 文件 |

即：**Agent 子会话在磁盘可能有完整 JSONL**，但主 session 只应消费 **tool_result 摘要**。

---

## 7. 完整时序（`trace_200510` Turn 2–16）

```mermaid
sequenceDiagram
    participant User
    participant Opus as Opus 主 loop
    participant Sonnet as Sonnet 子 loop

    User->>Opus: Turn 2 用户意图
    Opus->>Opus: tool_use Agent(Explore)
    Opus->>Sonnet: 启动子 loop（tools=17）
    loop Turn 3–15
        Sonnet->>Sonnet: Read/Bash/...
    end
    Sonnet->>Opus: 报告摘要 → tool_result
    Opus->>User: Turn 16+ 继续主任务
```

---

## 8. 数据速查

| 指标 | trace_200510 | trace_153613 | session-2a7e379a |
|------|-------------|-------------|-----------------|
| Agent tool_use | 2（T2, T31） | 1（T236） | 2（T12，并行） |
| 子 loop 轮数 | ~13（T3–15）+ ~8（T32–39） | 14（T237–250） | 2×8（T13–29） |
| 子 loop 模型 | Sonnet | Sonnet | Sonnet |
| 子 loop tools | 17（Explore） | 4（claude-code-guide） | 17（Explore） |
| subagent_type | Explore | claude-code-guide | Explore ×2 |
| 折叠后 tool_result 量级 | ~10k chars | 同量级 | ~10k chars ×2 |
| 并行模式 | 串行 | 串行 | turn 交错 |

---

## 9. 可观测事实 vs 推断

| 结论 | 可信度 |
|------|--------|
| Agent 由 Opus 发起，子 loop 用 Sonnet | ✅ |
| 子 loop tools 少于 26（17 或 4） | ✅ |
| 子 loop messages 不合并进主 history | ✅ |
| `subagent_type: Explore` 映射到 tools=17 | ✅ trace_200510 |
| `subagent_type: claude-code-guide` 映射到 tools=4 | ✅ trace_153613 T237–250 |
| 双子 Agent 并行 turn 交错：轮流分配、msgs 成对递增 | ✅ session-2a7e379a T12–29 |

---

## 上一篇 / 系列索引

- [（八）MCP 集成](Claude-Code-Context-8)
- [系列索引](Claude-Code-Context-Index)
