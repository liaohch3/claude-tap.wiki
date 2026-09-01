# Claude Code 工作机制（八）：运行时控制面——Human-in-the-loop、权限与执行边界

> 本章讨论 Agent Loop 在哪里暂停、谁拥有最终执行权，以及人或自动化策略作出决定后，Claude Code Runtime 如何恢复原来的循环。
>
> 权限模式、规则优先级与工具行为以 Claude Code 当前公开的 [Permission modes](https://code.claude.com/docs/en/permission-modes)、[Permissions](https://code.claude.com/docs/en/permissions) 和 [Tools reference](https://code.claude.com/docs/en/tools-reference) 为准；交互式 Plan Mode 的请求外形来自 Claude Code **2.1.250** 的受控 Trace。两类证据会明确分开。
>
> **系列目录**：
> - [（一）请求结构全解](Claude-Code-Context-1)
> - [（二）Agent Loop 与运行时机制](Claude-Code-Context-2)
> - [（三）上下文压缩](Claude-Code-Context-3)
> - [（四）Skills 技能系统](Claude-Code-Context-4)
> - [（五）Agent 子代理](Claude-Code-Context-5)
> - [（六）Memory 记忆系统](Claude-Code-Context-6)
> - [（七）后台执行、监控与调度](Claude-Code-Context-7)
> - **（八）运行时控制面：Human-in-the-loop、权限与执行边界** ← 本文
> - [（九）MCP 集成](Claude-Code-Context-9)

---

## 一句话总结

**模型可以提出问题、计划和工具调用，但不能自行赋予这些动作执行权。** Claude Code Runtime 在 Agent Loop 外围维护权限状态、应用规则、暂停待确认动作，并在获得人工决定或自动化判定后，把结果回注给模型继续推理。

这就是本章所说的“运行时控制面”：它不是另一套 Agent Loop，而是套在 Agent Loop 外面、决定循环能否继续执行的治理层。

---

## 1. 控制面位于 Agent Loop 的什么位置

[第二章](Claude-Code-Context-2)已经说明：模型通过 `tool_use` 表达下一步意图，Runtime 执行工具，再把 `tool_result` 放进下一次请求。这里还缺少中间的一层：**Runtime 不一定立刻执行。**

```mermaid
flowchart LR
    U[用户目标] --> M[模型生成 text / tool_use]
    M --> R{Runtime 控制面}
    R -->|允许| T[执行工具]
    R -->|需要语义决定| Q[AskUserQuestion]
    R -->|需要阶段授权| P[Plan 审批]
    R -->|需要动作授权| A[权限提示]
    R -->|拒绝| X[不执行 / 返回拒绝结果]
    Q --> R
    P --> R
    A --> R
    T --> B[tool_result / 运行时消息]
    X --> B
    B --> M
```

这个结构把“想做什么”和“能不能做”分开：

- **模型负责意图与动态规划**：选择工具、生成参数、决定是否继续；
- **Runtime 负责执行与约束**：检查权限模式和规则，决定直接执行、询问、阻止或交给分类器；
- **用户负责被保留给人的决定**：补充语义、批准阶段转换，或批准具体动作；
- **外部证据负责验收**：文件 diff、测试、日志和远端状态证明动作实际产生了什么结果。

因此，在 Prompt 或 `CLAUDE.md` 中写“允许执行所有命令”，只能影响模型想不想调用工具，不能改变 Runtime 的权限。官方权限文档也明确说明：权限由 Claude Code 强制执行，不由模型授予。

---

## 2. Human-in-the-loop 不是一个工具，而是三类控制点

Claude Code 中至少有三种“停下来问人”。它们的界面都可能表现为等待输入，但解决的问题不同。

| 控制点 | 典型入口 | 人决定什么 | 是否改变权限状态 |
|--------|----------|------------|------------------|
| **语义决策** | `AskUserQuestion` | 需求含义、方案偏好、缺失参数 | 否 |
| **阶段授权** | `ExitPlanMode` | 是否结束规划并进入执行阶段 | 是 |
| **动作授权** | `Write`、`Edit`、`Bash` 等工具的权限提示 | 这一项具体动作是否可以执行 | 通常不改变；选择长期允许规则或切换模式时会改变后续判断 |

### 2.1 AskUserQuestion：把业务判断交还给人

`AskUserQuestion` 用来询问“用户到底想要哪一种”，而不是申请系统权限。当前官方工具参考确认：用户可以选择预设选项，也可以通过 `Other` 或 notes 输入自己的答案。

这个工具本身不需要权限批准；真正阻塞循环的是“等待用户提供语义答案”，不是 Runtime 在评估某项副作用。

它有一项特殊的超时机制：`askUserQuestionTimeout` 可以设为 `60s`、`5m` 或 `10m`。超时后，Claude Code 会提交已经选择的内容，并告诉模型用户可能暂时离开，让模型按自己的判断继续。这个超时**只适用于结构化问题**；权限提示和计划审批不会因空闲自动通过。

所以它解决的是信息不完备，而不是授权不完备。

### 2.2 ExitPlanMode：批准从“研究”进入“执行”

`ExitPlanMode` 表示模型认为计划已经完成，申请结束 Plan Mode。用户批准的是阶段转换和目标权限模式，而不是提前批准计划中的每一个具体工具调用。

这一点很关键：**计划是对未来动作的解释，审批是允许开始执行；真实动作仍要经过执行时控制。**

### 2.3 工具权限提示：批准一项具体副作用

当模型调用 `Write`、`Edit`、`Bash`、MCP 工具等，Runtime 会依据当前权限模式、`deny / ask / allow` 规则、Hooks、沙箱和工作目录边界决定是否直接执行。

这类提示针对的是已经具体化的动作。例如，计划里写“创建配置文件”是阶段级意图；真正的 `Write` 调用带有文件路径和内容，才是动作级授权对象。

---

## 3. 暂停与恢复仍然沿用同一个协议循环

Human-in-the-loop 并没有绕开 Messages API。模型先返回一个结构化调用，Runtime 暂停当前动作并等待；决定产生后，Runtime 再把结果装入后续请求，原 Agent Loop 从新的事实继续。

```mermaid
sequenceDiagram
    autonumber
    actor U as 用户
    participant R as Claude Code Runtime
    participant M as 模型
    participant T as 工具 / 外部系统

    M-->>R: tool_use（问题、退出计划或普通工具）
    R->>R: 应用权限模式与规则
    alt 需要人工决定
        R-->>U: 显示问题 / 计划 / 动作详情
        U-->>R: 回答、批准或拒绝
    else 可自动判定
        R->>R: 规则或安全分类器给出决定
    end
    alt 允许执行
        R->>T: 执行动作
        T-->>R: 执行结果
    else 拒绝执行
        R->>R: 记录未执行及拒绝原因
    end
    R->>M: tool_result；必要时追加 role: system 状态通告
    M-->>R: 继续调用工具或 end_turn
```

需要注意两点：

1. API 历史里的 `tool_result` 通常装在 `role: "user"` 消息中，但这只是协议信封，不代表这段文字由用户亲自输入；
2. “用户批准”也不是模型可以自行猜测的自然语言状态。Runtime 必须真正收到 UI 决定，才会执行动作或回注批准结果。

这与[第七章](Claude-Code-Context-7)形成一组对照：后台完成、Monitor 事件和定时器说明 Runtime 如何在没有新用户输入时重新唤醒 Agent Loop；本章说明 Runtime 在哪些位置必须先获得一个控制决定。

---

## 4. Plan Mode：阶段门禁与权限状态机

Plan Mode 首先是一种权限模式：允许读取、搜索、探索并形成计划，但阻止直接修改源代码。`EnterPlanMode` 和 `ExitPlanMode` 是交互式会话中进入规划、提交审批的协议入口，不是 Plan Mode 的全部定义。

```mermaid
stateDiagram-v2
    [*] --> Manual: 默认交互模式
    Manual --> Plan: Shift+Tab / /plan / EnterPlanMode
    Plan --> Plan: 继续探索或用户要求修改计划
    Plan --> Manual: 批准并选择逐项审批
    Plan --> AcceptEdits: 批准并选择自动接受编辑
    Plan --> Auto: 批准并选择 Auto（可用时）
    Plan --> Manual: Shift+Tab 直接离开
    Manual --> Plan: 再次进入规划
    AcceptEdits --> Plan: 再次进入规划
    Auto --> Plan: 再次进入规划
```

图中是主要路径，不表示所有客户端都暴露完全相同的切换选项。当前官方说明还指出：Plan Mode 中的 Shell 探索也不是无条件放行；它会受内置只读命令集合、权限规则，以及 Auto classifier 是否可用等条件共同约束。

### 4.1 三种进入方式

当前官方文档给出的常用入口包括：

- 交互式 CLI 中按 `Shift+Tab` 切换；
- 在单条输入前使用 `/plan`；
- 启动时指定 `claude --permission-mode plan`。

用户也可以再次按 `Shift+Tab` 离开 Plan Mode，不必先审批一份计划。因此，“当前处于 Plan 权限状态”和“模型正在通过 ExitPlanMode 申请批准某份计划”相关，但并不是同一个动作。

### 4.2 2.1.250 Trace 中的完整审批闭环

受控样本：

- Claude Code：`2.1.250`
- Claude Code session：`fe01fb06-3469-422a-98ff-77b1bb50065a`
- 场景：空 Git 仓库，只要求为新增 `hello.txt` 制定两步计划

关键顺序如下：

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

进入阶段时，模型先调用：

```json
{
  "type": "tool_use",
  "name": "EnterPlanMode",
  "input": {}
}
```

Runtime 在下一次请求中回注：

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

退出阶段时，模型先输出计划文本，再调用：

```json
{
  "type": "tool_use",
  "name": "ExitPlanMode",
  "input": {}
}
```

用户批准后，下一次请求同时出现两条运行时输入：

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

这里的分工是：

- `tool_result` 回答这一次 `ExitPlanMode` 是否获批；
- `role: "system"` 通告会话的运行时权限状态已经变化。

它沿用了[第二章](Claude-Code-Context-2)介绍的中途 `role: "system"` 控制消息机制。

### 4.3 批准计划不等于批准后续工具

本例批准退出后，TUI 从 `plan mode on` 切换为 `manual mode on`。模型随即调用 `Write hello.txt`，Runtime 又单独弹出写文件权限提示；该动作被拒绝，仓库没有留下业务文件。

因此，`ExitPlanMode` 的批准应准确理解为：

> 用户允许结束规划阶段，并允许会话切换到所选权限模式开始执行。

如果目标是 Manual Mode，后续副作用仍会逐项询问；如果目标是 `acceptEdits` 或 Auto，则按对应模式继续判断。Plan approval 不是覆盖计划中所有动作的通行证。

### 4.4 计划文件是载体，不是协议本体

本样本进入 Plan Mode 后，Runtime 的确提供了一条 `~/.claude/plans/*.md` 路径，但模型没有写入该文件，而是直接输出两步计划并调用 `ExitPlanMode`；审批仍然正常出现。

这个样本能确认：计划文件是当前实现可使用的载体，但写入某个随机命名的 Markdown 文件并不是审批协议成立的必要前置。真正构成闭环的是 `ExitPlanMode`、用户决定和后续回注。

---

## 5. 权限模式：同一个工具调用可以走不同控制路径

当前官方文档列出以下主要模式：

| 模式 | 核心行为 | 适合的控制方式 |
|------|----------|----------------|
| `default`（界面称 Manual） | 首次使用需要授权的工具时询问；部分只读动作可直接执行 | 人逐项控制高影响动作 |
| `acceptEdits` | 自动接受工作目录范围内的文件编辑及一部分常见文件系统命令 | 先授权编码，再通过 diff 审查 |
| `plan` | 允许研究和形成计划，阻止直接修改源代码 | 执行前先做阶段审阅 |
| `auto` | 由独立安全分类器检查大部分动作，减少日常提示 | 自动化控制替代大部分人工逐项批准 |
| `dontAsk` | 未被规则预先允许的工具自动拒绝，不弹出询问 | 非交互流程中的默认拒绝 |
| `bypassPermissions` | 跳过绝大多数权限提示，仍有少数硬边界 | 仅适用于外部已经隔离的环境 |

模式不是“安全等级从低到高”的单轴排列。例如 `dontAsk` 适合无人值守，但它通过拒绝未知动作保证可预测性；Auto 同样减少提示，却通过分类器动态判定；Plan 控制的是阶段，不是每一种副作用。

`dontAsk` 还有一个与本章直接相关的边界：当前官方说明中，`AskUserQuestion` 以及被标记为必须交互的部分 MCP / connector 工具会被拒绝，即使存在 allow 规则。也就是说，无人值守模式不能靠预先 allow 来伪造一次人工交互。

`bypassPermissions` 也不等于 Runtime 消失了。官方仍保留少数任何模式都不会自动批准的动作；更重要的是，它把主要风险控制责任转移给容器、虚拟机、凭证范围和外部审批系统，因此不应在普通开发环境中把它理解为“更方便的 Manual”。

### 5.1 规则优先级：deny → ask → allow

在模式之外，Claude Code 还应用细粒度权限规则。官方给出的确定顺序是：

```text
deny → ask → allow
```

第一个匹配层决定结果，规则“更具体”不会改变这个顺序。因此：

- 一个宽泛的 `deny` 不能被更具体的 `allow` 反向覆盖；
- 一个匹配的 `ask` 仍会压过更具体的 `allow`；
- Managed settings 优先级最高，命令行参数不能覆盖其中的权限规则。

还有一个容易忽略的差异：

```jsonc
// deny 整个工具：从模型可见的工具上下文中移除
"Bash"

// deny 某类调用：工具仍可见，匹配到该参数时阻止
"Bash(rm *)"
```

这说明控制面既能在**能力暴露阶段**裁剪模型能看到什么，也能在**调用执行阶段**决定某个具体动作能否通过。它不只是一个弹窗系统。

### 5.2 Prompt、权限、沙箱与验收不是一层

| 层次 | 回答的问题 | 典型载体 |
|------|------------|----------|
| 行为指令 | 模型应该尝试做什么 | System Prompt、`CLAUDE.md`、Skill |
| 权限控制 | Runtime 允许这次调用吗 | permission mode、rules、Hooks |
| 环境隔离 | 即使获准，进程实际上能触达什么 | sandbox、容器、工作目录、凭证范围 |
| 结果验收 | 动作是否产生了正确结果 | diff、测试、日志、部署与持久化证据 |

把四层混在一起，容易得到两个错误结论：模型承诺“不做危险操作”不等于 Runtime 已禁止；Runtime 允许并成功执行也不等于任务结果已经正确。

---

## 6. Human-in-the-loop 与 Auto Mode 的关系

Auto Mode 容易被误读为“去掉控制面”。当前官方定义恰好相反：它仍保留调用前控制，只是把大量逐项人工决定替换成一个独立的安全分类器。分类器会判断动作是否超出用户请求、是否触达未知基础设施，或是否可能被模型读取到的恶意内容诱导；显式 `ask` 规则仍然强制弹出人工提示。

因此两者不是简单的开关关系：

```mermaid
flowchart TD
    C[具体工具调用] --> D{deny 规则命中?}
    D -->|是| X[阻止]
    D -->|否| K{ask 规则命中?}
    K -->|是| H[人工确认]
    K -->|否| L{allow 规则或模式直接允许?}
    L -->|是| E[执行]
    L -->|否，Auto 模式| S[安全分类器]
    L -->|否，Manual 模式| H
    S -->|批准| E
    S -->|拒绝| X
    H -->|批准| E
    H -->|拒绝| X
```

这张图是帮助理解的简化模型；Hooks、沙箱、受保护路径和少数硬限制还会继续参与真实判断。

Auto Mode 的价值，是把人从大量低风险、重复性的逐项确认中移开。但它不能消除以下需要人工承担的判断：

- 用户目标本身是否正确；
- 计划是否遗漏关键约束；
- 生产变更、删除数据、付费操作等是否应当发生；
- 代码或配置虽然执行成功，结果是否符合业务预期。

更合理的 Human-in-the-loop 设计不是“每个工具都弹窗”，而是把人放在信息增益最大的边界：**目标、计划、高影响动作和最终验收**。

---

## 7. 可审阅、可控制、可审计不是同一件事

Plan Mode 常被称作“让 Agent 可审计”，但这个说法不够准确。

| 能力 | 它能证明什么 | 它不能单独证明什么 |
|------|--------------|--------------------|
| **可审阅** | 执行前能看到模型提出的方案 | 模型之后一定完全按计划执行 |
| **可控制** | Runtime 可以允许、询问或阻止具体动作 | 已执行动作的结果一定正确 |
| **可追溯** | Trace 能还原模型请求、工具调用和回填顺序 | 外部系统最终状态一定与回复一致 |
| **可审计** | 将意图、授权、执行和结果证据关联起来 | 不能只靠其中任意单层完成 |

一条更完整的审计链应当是：

```text
Plan（执行前意图）
  → Permission（执行时决定）
  → Trace（调用与回填记录）
  → Git diff / 测试 / 日志 / 产物（外部结果证据）
```

所以 Plan Mode 的真正价值是提供一个清晰的**执行前检查点**。它能显著改善复杂任务的可审阅性，但不替代权限控制，更不替代执行后的验收。

---

## 8. 交互式会话与 Headless 的边界

官方支持将 `--permission-mode plan` 与非交互式 `-p` 一起使用，但“以 Plan Mode 运行”不等于“拥有交互式计划审批 UI”。

2.1.250 的 headless 受控样本：

- Claude Code session：`57082ec5-8d8a-428f-8497-86a7c5251953`
- 启动方式：`claude -p --permission-mode plan ...`

该会话可以使用 `Bash` 进行只读探索并输出文本计划，但请求的工具列表没有：

```text
EnterPlanMode
ExitPlanMode
AskUserQuestion
```

| 能力 | 交互式 CLI 样本 | Headless `-p --permission-mode plan` 样本 |
|------|-----------------|------------------------------------------|
| 只读探索与规划约束 | 有 | 有 |
| `EnterPlanMode` | 有 | 未暴露 |
| `ExitPlanMode` 审批 UI | 有 | 未暴露 |
| `AskUserQuestion` | 工具可见 | 未暴露 |
| 输出文本计划 | 有 | 有 |

这是 2.1.250 两个样本的实测差异，不应外推成所有客户端、账号和未来版本的永久协议。

对自动化流程而言，关键结论是：不要把 TUI 的人工审批闭环当作 headless 环境的隐含能力。CI、脚本或 Agent SDK 场景需要显式设计自己的阶段边界，例如：

1. 第一阶段只生成机器可保存的计划；
2. 外部审批系统或人工审阅计划；
3. 第二阶段在新的、受限权限环境中执行；
4. 以测试、diff 和部署证据完成验收。

Headless 不是没有 Human-in-the-loop，而是**人不再由当前终端里的工具弹窗接入，控制点必须上移到编排层**。

---

## 9. 证据分层与当前未知项

| 结论 | 证据级别 |
|------|----------|
| 权限由 Claude Code Runtime 强制执行，不由模型或 `CLAUDE.md` 授予 | ✅ 当前官方说明 |
| 规则顺序为 `deny → ask → allow`，Managed rules 不能被命令行覆盖 | ✅ 当前官方说明 |
| bare tool deny 会将工具从模型上下文中移除 | ✅ 当前官方说明 |
| Plan Mode 限制编辑，批准后切换到用户选择的权限模式 | ✅ 当前官方说明 |
| Auto Mode 使用独立分类器，显式 `ask` 规则仍会询问 | ✅ 当前官方说明 |
| `AskUserQuestion` 可配置超时，但权限提示和计划审批不会空闲自动通过 | ✅ 当前官方说明 |
| `EnterPlanMode` 结果以 `tool_result` 回注 | ✅ 2.1.250 Trace |
| `ExitPlanMode` 批准后同时出现 approved `tool_result` 与 `role: "system"` 状态通告 | ✅ 2.1.250 Trace |
| 批准计划后，普通写工具仍可能再次请求权限 | ✅ 2.1.250 TUI + Trace |
| 计划文件不是审批协议成立的必要前置 | ✅ 2.1.250 受控样本 |
| Headless Plan Mode 样本未暴露 Enter / Exit / Ask 工具 | ✅ 2.1.250 Trace；仅描述本样本 |
| 当前版本 `AskUserQuestion` 答案在 API 中的完整回注外形 | ❓ 当前 2.1.250 受控样本未覆盖 |
| Auto classifier 的内部 Prompt、模型实现与完整私有判定公式 | ❓ 官方只公开行为边界，本文不推断 |

---

## 上一篇 / 下一篇

- 上一篇：[（七）后台执行、监控与调度](Claude-Code-Context-7)
- 下一篇：[（九）MCP 集成](Claude-Code-Context-9)
