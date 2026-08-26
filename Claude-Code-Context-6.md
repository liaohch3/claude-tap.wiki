# Claude Code 工作机制（六）：Task 任务与后台通知

> 本文拆解 Claude Code 的 **Task 工具族**（TaskCreate / Update / List / Output…）以及 **task-notification** 后台任务通知在 trace 里的形态。
> 日志来源：使用 Claude Code 开发 [WyckoffAgent](https://github.com/YoungCan-Wang/WyckoffTradingAgent) 时的会话——`trace_222031.jsonl`（239 次）、`trace_200510.jsonl`（108 次）、`session-2a7e379a`（活跃会话）；Task 提醒样例来自 `trace_231138.jsonl`（claude-tap 桥接调试，非 Wyckoff 仓库）。
>
> **系列目录**：
> - [（一）请求结构全解](Claude-Code-Context-1)
> - [（二）Agent Loop 与运行时机制](Claude-Code-Context-2)
> - [（三）上下文压缩](Claude-Code-Context-3)
> - [（四）Skills 与 Commands](Claude-Code-Context-4)
> - [（五）Memory 记忆系统](Claude-Code-Context-5)
> - **（六）Task 任务与后台通知** ← 本文
> - [（七）Plan Mode 与用户确认](Claude-Code-Context-7)
> - [（八）MCP 集成](Claude-Code-Context-8)
> - [（九）Agent 子代理](Claude-Code-Context-9)

---

## 一句话总结

Task = 客户端维护的**结构化待办列表**（非 Memory 文件）；模型通过 TaskCreate/Update 读写。后台 Bash / Agent 完成后，客户端把 **`<task-notification>`** 注入 tool_result，并强调「这不是用户输入」。

---

## 1. Task 工具族与 Memory 的边界

| | Task（本篇） | Memory（[（五）](Claude-Code-Context-5)） |
|--|-------------|-----------------------------------------------|
| 存储 | 客户端内存 / 任务列表（trace 无路径） | `~/.claude/projects/.../memory/*.md` |
| 工具 | TaskCreate / TaskUpdate / TaskList / TaskGet / TaskOutput / TaskStop | Write / Read / Edit |
| 典型用途 | 当前会话多步工程 checklist | 跨会话偏好与项目知识 |
| 注入 | 无独立索引块；靠软性 **Task 提醒** | MEMORY.md 每轮 system-reminder |

（五）§7 已说明：「临时任务状态用 TaskCreate，不用 memory」。`session-2a7e379a` 同一会话里 **两者并存**——MEMORY.md 索引仍在 block 里，Turn 35 又批量 TaskCreate。

---

## 2. 软性提醒：Consider TaskCreate

（一）§4.4 已列 **Task 提醒**（`trace_231138` 中 199 次出现在 tool_result 末尾）。典型文案（trace 原文）：

```text
<system-reminder>
The task tools haven't been used recently. If you're working on tasks that would
benefit from tracking progress, consider using TaskCreate to add new tasks and
TaskUpdate to update task status (set to in_progress when starting, completed when done).
Also consider cleaning up the task list if it has become stale. Only use these if relevant
to the current work. This is just a gentle reminder — not a requirement.
</system-reminder>
```

特征：**追加在 Bash 等 tool_result 末尾**，不阻断工具结果；属于客户端 nudge，不是模型生成。

---

## 3. TaskCreate / TaskUpdate 运行时形态

### 3.1 批量创建（`session-2a7e379a` Turn 35）

一次响应可并行多个 TaskCreate（5 个 tool_use）：

![Turn 35 批量 TaskCreate](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-taskcreate-batch.png)

```json
{
  "name": "TaskCreate",
  "input": {
    "subject": "Create core/intraday_analysis.py module",
    "description": "New module with IntradayProfile dataclass...",
    "activeForm": "Creating intraday analysis module"
  }
}
```

字段（本次 trace 观察到）：

| 字段 | 作用 |
|------|------|
| `subject` | 短标题 |
| `description` | 详细说明 |
| `activeForm` | 进行中状态的展示文案（可选） |

### 3.2 状态流转（`session-2a7e379a` Turn 36–99）

典型模式：

```
TaskCreate (pending)
  → TaskUpdate { "taskId": "1", "status": "in_progress" }
  → … 执行 Read/Edit/Bash …
  → TaskUpdate { "taskId": "1", "status": "completed" }
```

终端 checklist 把三种状态映射为 `□` pending、`■` in_progress（顶行加粗 + 耗时/token）、`✓` completed（删除线）。顶行文案对应 TaskUpdate 的 `activeForm` 或当前进行中任务的 subject：

![Task 执行中 — TUI checklist 显示 pending / in_progress / completed](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-task-checklist-tui.png)

`trace_222031` Turn 103–195 对 11 个 task 重复类似流程（含 ruff 修复、TrendPB bug、Streamlit 标签等）。

### 3.3 TaskOutput（`trace_222031` Turn 9）

拉取**后台任务**输出（与 Task 列表不同，针对 task_id）：

```json
{
  "name": "TaskOutput",
  "input": {
    "task_id": "b598cpdo8",
    "block": true,
    "timeout": 120000
  }
}
```

同轮两个 TaskOutput 并行，对应两个后台 task。

---

## 4. task-notification：后台完成通知

![TaskOutput 工具描述中的 task-notification 说明](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-task-notification.png)

### 4.1 触发场景

`trace_200510` Turn 51：Opus 调用 Bash 且 `run_in_background: true`（描述：`Run baseline backtest before code changes`）。任务完成后，客户端在**后续某轮** user 侧 tool_result 注入通知。

### 4.2 XML 结构（`trace_222031` 原文）

```text
[SYSTEM NOTIFICATION - NOT USER INPUT]
This is an automated background-task event, NOT a message from the user.
Do NOT interpret this as user acknowledgement, confirmation, or response to any pending question.

<system-reminder>
<task-notification>
<task-id>b6ib60gr2</task-id>
<tool-use-id>toolu_bdrk_01BAi3U7i73DkFPhsuAvWNc7</tool-use-id>
<output-file>/private/tmp/claude-501/.../tasks/b6ib60gr2.output</output-file>
<status>completed</status>
<summary>Background command "Run baseline backtest before code changes" completed (exit code 0)</summary>
</task-notification>
</system-reminder>
```

| 字段 | 含义 |
|------|------|
| `task-id` | 后台任务 ID |
| `tool-use-id` | 触发后台的 Bash tool_use id |
| `output-file` | stdout/stderr 落盘路径 |
| `status` | `completed` 等 |
| `summary` | 一行人类可读摘要 |

双重包裹：`[SYSTEM NOTIFICATION - NOT USER INPUT]` + `<system-reminder>`，防止模型把系统事件当作用户回复（（一）§4.4 后台任务通知截图同型）。

### 4.3 与 Agent 子任务的区别

TaskOutput 工具 description（trace 内嵌文案）指出：

- **bash 后台任务**：优先 Read `output-file`
- **local_agent 任务**：直接用 Agent tool_result，**不要** Read `.output`（ symlink 到完整 JSONL 子会话，会撑爆 context）

详见 [（九）Agent 子代理](Claude-Code-Context-9)。

---

## 5. 数据速查

| 指标 | trace_222031 | session-2a7e379a | trace_231138 |
|------|-------------|-------------|-------------|
| TaskCreate（tool_use） | 11+ | 5 | 0 |
| TaskUpdate | 17 | 10 | 0 |
| TaskOutput | 2（T9） | 0 | 0 |
| task-notification 字符串 | 927 处 | 82 处 | 27 处 |
| Task 软性提醒 | 有 | 有 | 有（199 次量级） |

---

## 6. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| TaskCreate/Update 为真实 tool_use | 222031、session-2a7e379a | ✅ 确定 |
| Task 提醒追加在 tool_result 末尾 | 231138 | ✅ 确定 |
| task-notification XML 字段结构 | 222031 | ✅ 确定 |
| `[SYSTEM NOTIFICATION]` 防误认用户输入 | 222031 | ✅ 确定 |
| Task 列表在客户端的持久化格式 | trace 未暴露 | ❓ 未知 |
| taskId 分配规则 | 仅见 `"1"`…`"11"` 字符串 | ⚠️ 部分可见 |

---

## 上一篇 / 下一篇 / 系列索引

- [（五）Memory 记忆系统](Claude-Code-Context-5)
- [（七）Plan Mode 与用户确认](Claude-Code-Context-7)
- [系列索引](Claude-Code-Context-Index)
