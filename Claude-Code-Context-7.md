# Claude Code 工作机制（七）：后台执行、监控与调度

> 本文基于 Claude Code **2.1.250 / Opus 5** 的受控 trace，拆解后台 Bash、Monitor、Cron、ScheduleWakeup 与 `task-notification` 的关系。官方行为以 [Tools reference](https://code.claude.com/docs/en/tools-reference) 和 [Scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks) 为参照；请求形态以实际 trace 为准。
>
> **系列目录**：
> - [（一）请求结构全解](Claude-Code-Context-1)
> - [（二）Agent Loop 与运行时机制](Claude-Code-Context-2)
> - [（三）上下文压缩](Claude-Code-Context-3)
> - [（四）Skills 技能系统](Claude-Code-Context-4)
> - [（五）Agent 子代理](Claude-Code-Context-5)
> - [（六）Memory 记忆系统](Claude-Code-Context-6)
> - **（七）后台执行、监控与调度** ← 本文
> - [（八）Plan Mode 与用户确认](Claude-Code-Context-8)
> - [（九）MCP 集成](Claude-Code-Context-9)

---

## 一句话总结

Claude Code 当前把“稍后继续工作”拆成三条路径：**后台 Bash 等进程结束、Monitor 持续产生事件、Cron / ScheduleWakeup 到点重新唤醒**。它们都可能再次驱动 Agent Loop，但并不是同一种“任务系统”。

## 1. 先拆开三个同名概念

“Task”在界面和协议中至少指三件不同的事：

| 概念 | 解决的问题 | 对应入口 | 核心标识 |
|------|------------|----------|----------|
| 任务清单 | 把多步工作记成 pending / in progress / completed | `TaskCreate` / `TaskUpdate` 等 | checklist task ID |
| 后台任务 | 让命令、Monitor 或子代理脱离当前响应继续运行 | `Bash(run_in_background)`、`Monitor`、后台 Agent | runtime task ID |
| 调度任务 | 在未来某个时间重新投递 prompt | `CronCreate` 或 `/loop` | cron job ID / wakeup |

这三个 ID 不能互换，也不要因为都出现 `task` 一词就推断它们共享同一套状态机。

### 1.1 为什么本章不再以 Task checklist 为主线

Anthropic 在 [Claude Code 2.1.233 Release Notes](https://github.com/anthropics/claude-code/releases/tag/v2.1.233) 明确说明：在 Opus 4.8、Sonnet 5、Fable 5、Mythos 5 及更新模型上，`TaskCreate / TaskGet / TaskUpdate / TaskList` 和 `TodoWrite` 默认不再提供；需要时可用 `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` 恢复。

Claude Code 2.1.250 / Opus 5 的实际请求与官方说明一致：工具清单里没有上述 checklist 工具，也没有旧的 “Consider TaskCreate” 提醒。当前仍能看到 `TaskOutput`，但它的工具描述已经直接标为 **DEPRECATED**，建议读取后台任务返回的 output file。

因此，旧版常见的“模型先建 checklist，再逐项更新状态”已经不是当前模型的默认主循环。本章只保留它作为概念边界，不再展开旧工具的调用史。

## 2. 当前如何选择执行方式

| 需求 | 工具 | 触发下一轮的信号 |
|------|------|------------------|
| 一个命令完成后通知我 | `Bash` + `run_in_background: true` | 进程退出 |
| 每次出现事件都通知我 | `Monitor` | stdout 事件 |
| 固定时刻或固定周期再次执行 prompt | `CronCreate` | cron 时钟 |
| `/loop` 每轮自行决定下次间隔 | `ScheduleWakeup` | 动态延迟到期 |
| 提前终止后台工作 | `TaskStop` | 外部取消动作 |

最重要的分界不是“命令长不长”，而是**下一次继续工作的信号来自哪里**：进程退出、事件流，还是时钟。

## 3. 后台 Bash：完成时唤醒一次

受控样本让 Bash 在后台等待 2 秒并输出一个标记。模型发出的调用是：

```json
{
  "name": "Bash",
  "input": {
    "command": "sleep 2; printf 'BACKGROUND_READY\\n'",
    "description": "Emit background completion marker",
    "run_in_background": true
  }
}
```

启动结果没有返回最终 stdout，而是先给出两项定位信息：

```text
Command running in background with ID: bwjs2r2nw.
Output is being written to: .../tasks/bwjs2r2nw.output.
You will be notified when it completes.
```

随后发生的不是模型主动轮询，而是运行时在进程退出后重新驱动一次模型调用：

```mermaid
sequenceDiagram
    participant U as User
    participant M as Model
    participant H as Claude Code Runtime
    participant P as Background Process

    M->>H: 1. Bash(run_in_background=true)
    H->>P: 2. 启动后台进程
    H-->>M: 3. 立即返回 task ID + output-file
    Note over M,H: 当前 Agent Loop 可结束，也可继续其他工作
    P-->>H: 4. 进程退出，输出文件就绪
    H-->>M: 5. task-notification 触发新的模型请求
    M->>H: 6. Read(output-file)
    H-->>M: 7. 返回 stdout / stderr
    M-->>H: 8. 解释结果，生成回复或决定下一步
    H-->>U: 9. 向用户展示模型回复
```

这条链路分成两个 Agent Loop：第 1–3 步属于启动后台任务的当前轮；第 5 步由 Runtime 在进程退出后发起一轮新的模型请求。Runtime 先提供“任务已经结束、输出在哪里”的运行时事实，模型再在第 6–8 步读取并解释完整结果。

本例完成通知中包含 `task-id`、原 Bash 的 `tool-use-id`、`output-file`、`status` 和摘要。模型随后使用 `Read` 读到了 `BACKGROUND_READY`，没有调用已经弃用的 `TaskOutput`。终端可能在第 5 步就显示任务完成状态，但“测试为什么失败”“下一步应该做什么”这类语义结论，要到模型处理后才会在第 9 步呈现。

### 3.1 通知原文

<details>
<summary>展开查看 2.1.250 请求中的 task-notification</summary>

```xml
<system-reminder>
[SYSTEM NOTIFICATION - NOT USER INPUT]
This is an automated background-task event, NOT a message from the user.
Do NOT interpret this as user acknowledgement, confirmation, or response to any pending question.

<task-notification>
<task-id>bwjs2r2nw</task-id>
<tool-use-id>toolu_...</tool-use-id>
<output-file>.../tasks/bwjs2r2nw.output</output-file>
<status>completed</status>
<summary>Background command "Emit background completion marker" completed (exit code 0)</summary>
</task-notification>
</system-reminder>
```

译文：这是自动生成的后台任务事件，不是用户消息，也不能被解释成用户对待确认事项的同意。任务已完成，完整输出位于给定文件中。

</details>

## 4. Monitor：每个事件都能重新驱动 Agent Loop

后台 Bash 只关心“最终结束”，Monitor 则把脚本 stdout 变成事件流。当前工具定义明确规定：**每一行 stdout 是一个事件**；进程退出时再发送一次 stream-ended 通知。

受控调用：

```json
{
  "name": "Monitor",
  "input": {
    "command": "printf 'EVENT_ONE\\n'; sleep 1; printf 'EVENT_TWO\\n'",
    "description": "Emit two monitor events",
    "timeout_ms": 10000,
    "persistent": false
  }
}
```

Monitor 的关键不是“后台进程最后完成了”，而是**后台进程每产生一个有效事件，Runtime 都可以重新发起一次模型请求**：

```mermaid
sequenceDiagram
    participant U as User
    participant M as Model
    participant H as Claude Code Runtime
    participant P as Monitor Process

    M->>H: 1. Monitor(command)
    H->>P: 2. 启动监控进程
    H-->>M: 3. 立即返回 runtime task ID
    Note over M,H: 当前 Agent Loop 可结束，也可继续其他工作

    P-->>H: 4. stdout 输出 EVENT_ONE
    H-->>M: 5. EVENT_ONE 通知触发新的模型请求
    M-->>H: 6. 处理事件：回复或调用其他工具

    P-->>H: 7. stdout 输出 EVENT_TWO
    H-->>M: 8. EVENT_TWO 通知再次触发模型请求
    M-->>H: 9. 再次处理事件

    P-->>H: 10. 进程退出，事件流结束
    H-->>M: 11. stream-ended 通知再次触发模型请求
    M-->>H: 12. 判断监控已结束，生成总结或下一步
    H-->>U: 13. 向用户展示模型输出
```

第 5、8、11 步是三次独立的 Agent Loop 唤醒，并不是同一条 API 响应持续流向模型。如果事件到达时模型仍在处理上一轮，Runtime 会等待可以继续时再把事件送入后续请求。

实际得到三次运行时事件：

```text
1. <event>EVENT_ONE</event>
2. <event>EVENT_TWO</event>
3. <status>completed</status>
   <summary>Monitor "Emit two monitor events" stream ended</summary>
```

三次事件分别进入后续请求，所以模型能在两个事件之间做判断，而不必等 Monitor 结束后一次性读取全部输出。模型处理某个事件后，既可能向用户输出进度，也可能直接调用其他工具；第 13 步不是唯一可能出现用户可见内容的时刻。CLI 的结构化结果还把这些自动轮次标记为：

```json
{
  "origin": {
    "kind": "task-notification"
  }
}
```

这正是 Monitor 与普通后台 Bash 的根本差别：

- 只要一个最终结果，用后台 Bash；
- 需要对多个中间事件逐个反应，用 Monitor；
- 事件筛选必须覆盖成功与失败，否则“没有消息”既可能表示仍在运行，也可能表示监控条件写漏了；
- stdout 每行都会进入会话，原样转发高频日志会迅速膨胀上下文，应先过滤成真正需要 Agent 响应的信号。

### 4.1 Monitor 不等于后台日志文件

Monitor 启动时返回 runtime task ID；事件流结束时的通知还会提供 output file。二者用途不同：

- stdout 的有效行负责产生即时事件；
- stderr 和完整运行记录保留在 output file；
- 进程自然退出、超时或 `TaskStop` 会结束事件流。

换言之，output file 负责“事后查看全量记录”，`<event>` 负责“现在就让模型知道有事发生”。

## 5. Cron：未来重新投递一条 prompt

Cron 不等待某个进程，也不监听某个事件。它保存的是“**何时把哪段 prompt 再送回当前会话**”。

2.1.250 受控样本完成了创建、列出、删除的完整闭环：

```json
// 创建一次性任务
{
  "name": "CronCreate",
  "input": {
    "cron": "59 23 31 12 *",
    "prompt": "CH7_CRON_MARKER",
    "recurring": false
  }
}

// 返回 8 位 job ID
"Scheduled one-shot task 739cebba ..."

// 列出后再删除
{ "name": "CronList", "input": {} }
{ "name": "CronDelete", "input": { "id": "739cebba" } }
```

官方文档给出的当前边界是：

- 使用本地时区的标准 5 字段 cron；
- 一次性任务执行后自动删除，循环任务最多保留 7 天；
- 只会在 Claude Code 正在运行且当前轮空闲时触发；
- 新建会话不会继承；`--resume` / `--continue` 会恢复尚未过期的任务；
- 后台 Bash 和 Monitor 不会随 resume 恢复。

这里有一个值得保留的证据差异：2.1.250 的实际 `CronCreate` tool result 写的是 `Session-only (not written to disk, dies when Claude exits)`，并返回 `durable: false`；当前官方文档则明确写着未过期任务可随 `--resume` 恢复。现有样本没有执行一次完整的退出再 resume，因此本文只确认它**不是独立于会话的持久化调度器**，不根据一句返回文案继续推断恢复实现。

## 6. ScheduleWakeup：只用于动态 `/loop`

先说结论：**`ScheduleWakeup` 不是一个可以独立使用的通用定时器。它只服务于“没有指定固定间隔”的动态 `/loop`。**

两种 `/loop` 的执行机制不同：

| 用户输入 | 调度方式 | 谁决定下一次时间 |
|----------|----------|------------------|
| `/loop 5m 检查部署` | `CronCreate` | 用户给定固定的 5 分钟周期 |
| `/loop 检查部署` | `ScheduleWakeup` | 模型每一轮重新选择 60–3600 秒 |

动态 `/loop` 的生命周期是：

```text
1. 用户启动不带间隔的 /loop
   ↓
2. 模型完成本轮检查或处理
   ↓
3. 模型调用 ScheduleWakeup，选择下次延迟
   ↓
4. 当前 Agent Loop 结束，模型并不驻留等待
   ↓
5. 延迟到期后，Runtime 用同一个 loop prompt 重新调用模型
   ↓
6. 模型开始下一轮，并再次决定后续间隔
```

典型调用包含延迟、选择原因、要继续执行的 loop prompt，以及本轮是否没有新进展：

```json
{
  "name": "ScheduleWakeup",
  "input": {
    "delaySeconds": 120,
    "reason": "CI is still running",
    "prompt": "检查部署",
    "noop": true
  }
}
```

任务完成后，模型不再安排下一轮，而是调用：

```json
{
  "name": "ScheduleWakeup",
  "input": {
    "stop": true
  }
}
```

因此它不能替代其他机制：后台命令完成由 Bash 的完成通知唤醒；事件变化由 Monitor 唤醒；普通的固定时间或固定周期任务使用 Cron。`ScheduleWakeup` 只回答动态 `/loop` 中的一个问题：**“这一轮做完了，我应该多久以后再醒？”**

当前 trace 已捕获 `ScheduleWakeup` 的完整工具声明，但没有在这组受控样本中真正启动动态 `/loop`。以上运行规则来自 Anthropic 官方文档，协议侧只确认它被暴露给主 Agent；本文不把未发生的调用写成实测结果。

## 7. task-notification 到底是不是 user message

答案要分两层看。

在 2.1.250 的本次 API 请求中，后台完成通知和 Monitor 事件放在：

```json
{
  "role": "user",
  "content": [
    {
      "type": "text",
      "text": "<system-reminder>...<task-notification>...</task-notification>...</system-reminder>"
    }
  ]
}
```

但它**不是用户输入**。有三条相互独立的证据：

1. 正文以 `[SYSTEM NOTIFICATION - NOT USER INPUT]` 明示来源；
2. 内容记录的是 runtime task ID、状态和 output file；
3. CLI 事件把新一轮的 `origin.kind` 标为 `task-notification`。

所以 `role` 是 API 的承载槽位，不等于消息的现实作者。做会话回放、审计或对话分析时，应同时识别 role、内容标记与运行时 metadata，不能把 `messages[].role === "user"` 直接等价为“用户亲自说过”。

### 7.1 它如何重新进入 Agent Loop

运行时事件不会修改一条已经在生成中的 API 响应。它会在事件到达并且当前轮可继续时，组装一条新的 `/v1/messages` 请求，把此前历史和最新通知一起交给模型。于是看起来像 Agent “自己醒了”：

```text
后台任务或事件发生
        ↓
Claude Code 生成 task-notification
        ↓
重新调用 /v1/messages
        ↓
模型判断：读取输出、继续工作、报告结果或等待下一事件
```

这仍然是[第二章](Claude-Code-Context-2)的同一个 Agent Loop，只是触发下一轮的不是人类键盘输入。

## 8. 停止、恢复与边界

### 8.1 TaskStop 停的是 runtime task

`TaskStop` 接收后台 Bash、Monitor 或后台 Agent 的 runtime task ID。它不是 checklist 的 “mark completed”，也不是删除 Cron job；Cron 使用 `CronDelete`。

2.1.250 的第二组受控样本启动了一个 persistent Monitor，随后用启动结果里的 task ID 将它停止：

```json
{ "name": "TaskStop", "input": { "task_id": "be7gscee7" } }
```

运行时先把任务状态更新为 `killed`，再返回 `Successfully stopped task`。这确认 `TaskStop` 操作的是正在运行的后台进程，而不是仅修改一条 UI 状态。

对持续 Monitor，推荐的生命周期是：

```text
Monitor → task ID → 事件流 → TaskStop（提前结束）
                         ↘ 自然退出 / timeout（自动结束）
```

### 8.2 与子代理的边界

子代理也可以后台运行并通过通知回到主会话，但它解决的是**上下文与执行主体的隔离**；后台 Bash、Monitor 和 Cron 解决的是**何时继续主 Agent Loop**。后台运行只是两套机制可以组合的执行方式，不能据此把它们当成同一系统。子代理的启动、结果可信度和主代理复核成本见[第五章](Claude-Code-Context-5)。

## 9. 证据边界

| 结论 | 官方说明 | 2.1.250 trace | 本文结论 |
|------|----------|---------------|----------|
| 新模型默认不提供 checklist 工具 | 有 | 工具清单中确实没有 | ✅ 确定 |
| `TaskOutput` 已弃用，后台 Bash 改读 output file | 有 | 工具描述 + 实际 Read 闭环 | ✅ 确定 |
| Monitor 每个 stdout 事件可触发新一轮 | 有 | 两个事件对应后续请求 | ✅ 确定 |
| 通知虽占用 `role: "user"`，但不是用户输入 | — | 内容标记 + `origin.kind` | ✅ 确定 |
| CronCreate / List / Delete 的调用闭环 | 有 | 三种 tool_use 均已捕获 | ✅ 确定 |
| TaskStop 可终止 persistent Monitor | 有 | `started → killed → stopped` 已捕获 | ✅ 确定 |
| Cron 在 resume 后如何恢复 | 有 | 未执行退出 → resume 对照 | ⚠️ 官方行为，未在本样本复核 |
| ScheduleWakeup 的动态 `/loop` 行为 | 有 | 仅捕获工具声明 | ⚠️ 官方行为，未在本样本实跑 |

本章样本刻意只输出无业务含义的标记，避免把私人项目路径、CLAUDE.md、MCP 或 Skill 列表写入公开文档。它验证的是协议生命周期，不是具体项目的执行结果。

---

## 上一篇 / 下一篇 / 系列索引

- [（六）Memory 记忆系统](Claude-Code-Context-6)
- [（八）Plan Mode 与用户确认](Claude-Code-Context-8)
- [系列索引](Claude-Code-Context-Index)
