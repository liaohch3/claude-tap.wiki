# Claude Code 工作机制（八）：Plan Mode 与人工审批

> 本章讨论 Plan Mode 如何限制执行、如何把计划交给用户审批，以及它与 `AskUserQuestion` 的边界。
> 机制说明以 Claude Code 官方文档为基线；协议外形来自 Claude Code **2.1.250** 的受控 trace。
>
> **系列目录**：
> - [（一）请求结构全解](Claude-Code-Context-1)
> - [（二）Agent Loop 与运行时机制](Claude-Code-Context-2)
> - [（三）上下文压缩](Claude-Code-Context-3)
> - [（四）Skills 技能系统](Claude-Code-Context-4)
> - [（五）Agent 子代理](Claude-Code-Context-5)
> - [（六）Memory 记忆系统](Claude-Code-Context-6)
> - [（七）后台执行、监控与调度](Claude-Code-Context-7)
> - **（八）Plan Mode 与人工审批** ← 本文
> - [（九）MCP 集成](Claude-Code-Context-9)

---

## 一句话总结

**Plan Mode 首先是一种权限模式。** 它允许 Claude Code 阅读、搜索和规划，但把“开始修改”留在用户批准计划之后；`EnterPlanMode` 与 `ExitPlanMode` 是交互式 Agent Loop 进入规划阶段、提交计划审批的两个协议入口，不是 Plan Mode 的全部定义。

---

## 1. Plan Mode 到底改变了什么

官方对 Plan Mode 的描述很直接：Claude 可以读取文件、运行用于探索的命令并形成计划，但不会修改源代码。用户批准计划后，会话退出 Plan Mode，切换到审批选项指定的权限模式，Claude 才开始执行。

因此要把三个概念分开：

| 概念 | 作用 |
|------|------|
| **Plan Mode** | 当前会话的权限状态，约束哪些动作可以执行 |
| **EnterPlanMode** | 模型在交互式会话中请求进入规划阶段 |
| **ExitPlanMode** | 模型展示计划并请求用户批准离开规划阶段 |

Plan Mode 不是“模型承诺暂时不写代码”。约束由 Claude Code Runtime 执行，并通过运行时提示、工具可用性和权限检查共同生效。

### 1.1 三种进入方式

当前官方文档给出三种常用入口：

- 在交互式 CLI 中按 `Shift+Tab` 切换到 Plan Mode；
- 在单条输入前使用 `/plan`；
- 启动时指定 `claude --permission-mode plan`。

用户也可以再次按 `Shift+Tab` 离开 Plan Mode，不必先批准某份计划。换句话说，**权限模式切换**和**计划审批**有关联，但不是同一个动作。

### 1.2 计划文件不是协议本体

在本章的 2.1.250 交互样本中，进入 Plan Mode 后的运行时提示确实给出了一条计划文件路径：

```text
/Users/youngcan/.claude/plans/hello-txt-plan-snappy-squirrel.md
```

但本次模型没有写入该文件，而是直接在回复中给出两步计划并调用 `ExitPlanMode`；审批界面仍然正常出现。由此可以确认：

> `plans/*.md` 是当前实现可使用的计划载体，但“写出某个随机文件名”不是 `ExitPlanMode` 协议成立的必要条件。

因此，本章不再把随机 slug、固定目录或“必须先 Write 计划文件”当作 Plan Mode 的定义。

---

## 2. 交互式审批的完整闭环

受控样本：

- claude-tap session：`1f11ebbd-8396-46c4-874c-2e4b3ef35148`
- Claude Code session：`fe01fb06-3469-422a-98ff-77b1bb50065a`
- Claude Code：`2.1.250`
- 场景：空 Git 仓库，只要求为新增 `hello.txt` 制定两步计划

### 2.1 先后顺序

```mermaid
sequenceDiagram
    autonumber
    actor U as 用户
    participant R as Claude Code Runtime
    participant M as 主模型

    U->>R: 要求先规划，再提交审批
    R->>M: 普通消息请求
    M-->>R: tool_use: EnterPlanMode {}
    R->>M: tool_result: Entered plan mode
    M-->>R: Bash（只读探索）
    R->>M: tool_result（仓库状态）
    M-->>R: 计划文本 + ExitPlanMode {}
    R-->>U: 显示 Exit plan mode? 审批界面
    U->>R: Yes，切换到 Manual Mode
    R->>M: approved tool_result + Exited Plan Mode system 消息
    M-->>R: Write hello.txt
    R-->>U: 再次显示文件写入权限提示
```

这条链路中共有六次 API 请求：Turn 1 是标题旁路请求，Turn 4 是安全监控旁路请求；主 Agent Loop 的关键动作位于 Turn 2、3、5、6。

| Turn | 模型侧动作 | Runtime 侧结果 |
|------|------------|----------------|
| 2 | `EnterPlanMode {}` | 进入规划阶段 |
| 3 | 只读 `Bash` | 返回空仓库状态 |
| 5 | 计划文本 + `ExitPlanMode {}` | 阻塞并显示计划审批界面 |
| 6 | 收到批准结果后调用 `Write` | 触发独立的文件权限提示 |

### 2.2 EnterPlanMode 的结果如何回注

模型调用：

```json
{
  "type": "tool_use",
  "name": "EnterPlanMode",
  "input": {}
}
```

下一次请求中，Runtime 把状态变化作为 `tool_result` 回给模型：

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "content": "Entered plan mode. You should now focus on exploring the codebase and designing an implementation approach."
    }
  ]
}
```

同一请求的上下文还包含 `Plan mode is active` 开头的运行时指令，明确限制源代码修改，并要求最终通过 `ExitPlanMode` 提交计划。这说明 **tool result 告知动作已完成，运行时指令定义进入后的行为边界**。

### 2.3 ExitPlanMode 的批准如何回注

Turn 5 中，模型先输出计划文本，再调用：

```json
{
  "type": "tool_use",
  "name": "ExitPlanMode",
  "input": {}
}
```

Claude Code 随后向用户显示审批界面。本例选择：

```text
Exit plan mode?
Claude wants to exit plan mode

1. Yes, and switch to default (ask each time) for this session
2. No, keep planning
```

批准后的 Turn 6 同时出现两条运行时输入：

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "content": "User has approved exiting plan mode. You can now proceed."
    }
  ]
}
```

```json
{
  "role": "system",
  "content": [
    {
      "type": "text",
      "text": "## Exited Plan Mode\n\nYou have exited plan mode. You can now make edits, run tools, and take actions."
    }
  ]
}
```

这里的分工很清楚：

- `tool_result` 回答这一次 `ExitPlanMode` 是否获批；
- `role: "system"` 通告会话已经退出 Plan Mode，后续动作按新的权限状态执行。

它沿用了[第二章](Claude-Code-Context-2)介绍的中途 `role: "system"` 运行时通告机制。

### 2.4 批准计划，不等于批准后续所有工具

本例批准退出后，TUI 状态从 `plan mode on` 切换为 `manual mode on`。模型随即调用 `Write hello.txt`，但 Runtime 又单独弹出文件写入权限提示；该操作被拒绝，仓库没有留下业务文件。

所以 `ExitPlanMode` 的“批准”应准确理解为：

> 用户允许结束规划阶段，并允许会话切换到所选权限模式开始执行。

它不是一张覆盖后续所有工具的通行证。进入 Manual Mode 后，仍需逐项遵守 Manual Mode 的权限判断；若审批时选择其他模式，则按对应模式执行。

---

## 3. Headless `-p` 为什么看不到审批闭环

官方文档说明 `--permission-mode plan` 同样可以与非交互式 `-p` 搭配。但“以 Plan Mode 运行”不等于“拥有交互式计划审批 UI”。

2.1.250 受控样本：

- claude-tap session：`e7da1a7a-1299-42f2-b690-490de8170e5b`
- Claude Code session：`57082ec5-8d8a-428f-8497-86a7c5251953`
- 启动方式：`claude -p --permission-mode plan ...`

该会话中，模型能够调用 `Bash` 读取空仓库并输出文本计划，但请求的工具列表没有：

```text
EnterPlanMode
ExitPlanMode
AskUserQuestion
```

最终模型也明确报告没有可用的计划提交工具。这个样本支持的结论是：

| 能力 | 交互式 CLI | `-p --permission-mode plan` 本例 |
|------|------------|---------------------------------|
| 只读探索与规划约束 | 有 | 有 |
| `EnterPlanMode` | 有 | 未暴露 |
| `ExitPlanMode` 审批 UI | 有 | 未暴露 |
| 输出文本计划 | 有 | 有 |

所以在 CI 或脚本里使用 Plan Mode 时，不能默认等待一个 TUI 审批框。非交互流程应自行设计后续阶段，例如把计划作为本次输出交给另一个人工或自动化门禁，而不是假设 `ExitPlanMode` 一定存在。

---

## 4. AskUserQuestion 不是计划审批

`AskUserQuestion` 和 `ExitPlanMode` 都会暂停 Agent Loop 等待人，但语义不同。

| 维度 | AskUserQuestion | ExitPlanMode |
|------|-----------------|--------------|
| 目的 | 澄清需求、让用户选择方案 | 提交计划并申请离开 Plan Mode |
| 用户输入 | 选项、Other 自由文本或备注 | 批准并选择目标权限模式，或继续规划 |
| 工具本身是否需要权限批准 | 否 | 是 |
| 空闲超时 | 可配置 `askUserQuestionTimeout` | 计划审批不会因空闲自动通过 |
| 是否改变权限模式 | 否 | 批准后会改变 |

官方工具参考明确指出：`AskUserQuestion` 默认会一直等待用户回答；可以把 `askUserQuestionTimeout` 配置为 `60s`、`5m` 或 `10m`。但这个超时只适用于结构化问题，**权限提示（包括计划审批）不会因超时自动解决**。

因此，模型若需要确认“方案 A 还是方案 B”，应使用 `AskUserQuestion`；计划已经完成、需要申请开始执行时，应使用 `ExitPlanMode`。不能用一个普通选择题替代权限审批。

本章没有把未在 2.1.250 受控样本中重新跑通的答案回注格式写成当前实证；这里采用的是官方公开的行为边界。

---

## 5. 与其他机制的边界

### 5.1 与 Agent Loop

Plan Mode 不建立第二套循环。模型仍然通过 `stop_reason: "tool_use"` 请求工具，Runtime 执行或等待用户输入，再把结果放入下一次请求；完整循环见[第二章](Claude-Code-Context-2)。

### 5.2 与子代理

Plan Mode 期间可以使用 Agent 做只读探索，但这不是进入 Plan Mode 的必要步骤。是否创建子代理取决于任务、Skill 指令和模型判断；子代理的上下文隔离与结果可信度问题见[第五章](Claude-Code-Context-5)。

### 5.3 与普通工具权限

Plan approval 只决定是否离开规划阶段、切换到哪个权限模式。退出后的 `Write`、`Edit`、`Bash` 等动作，仍由目标权限模式、权限规则、Hooks 和沙箱共同判断。

---

## 6. 证据分层

| 结论 | 证据 |
|------|------|
| Plan Mode 是限制修改的权限模式 | ✅ 官方说明 |
| 可通过 `Shift+Tab`、`/plan`、`--permission-mode plan` 进入 | ✅ 官方说明 |
| `EnterPlanMode` 结果以 `tool_result` 回注 | ✅ 2.1.250 trace |
| `ExitPlanMode` 批准后同时出现 approved `tool_result` 与 `role: "system"` 退出通告 | ✅ 2.1.250 trace |
| 批准退出后，普通写工具仍可能再次请求权限 | ✅ 2.1.250 TUI + trace |
| 计划文件是可用载体，不是审批协议的必要前置 | ✅ 2.1.250 受控样本 |
| headless Plan Mode 本例不暴露 Enter / Exit / Ask 工具 | ✅ 2.1.250 trace；样本事实 |
| `AskUserQuestion` 可超时，计划审批不会自动超时通过 | ✅ 官方说明 |

### 官方资料

- [Choose a permission mode](https://code.claude.com/docs/en/permission-modes)
- [Tools reference](https://code.claude.com/docs/en/tools-reference)

---

## 上一篇 / 下一篇 / 系列索引

- [（七）后台执行、监控与调度](Claude-Code-Context-7)
- [（九）MCP 集成](Claude-Code-Context-9)
- [系列索引](Claude-Code-Context-Index)
