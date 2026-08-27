# Claude Code 工作机制（六）：Memory——持久化、写入与召回

> 本文以 2026-08-27 的 [Claude Code 官方 Memory 文档](https://code.claude.com/docs/en/memory#auto-memory)、Claude Code 2.1.247 的受控请求样本，以及 2.1.233 长会话中的真实工具时序为依据。2.1.247 用于确认当前启动请求，2.1.233 用于观察记忆首次建立、修正和再次读取的完整过程；公开示例均已脱敏。
>
> **系列目录**：
> - [（一）请求结构全解](Claude-Code-Context-1)
> - [（二）Agent Loop 与运行时机制](Claude-Code-Context-2)
> - [（三）上下文压缩](Claude-Code-Context-3)
> - [（四）Skills 技能系统](Claude-Code-Context-4)
> - [（五）Agent 子代理](Claude-Code-Context-5)
> - **（六）Memory 记忆系统** ← 本文
> - [（七）Task 任务与后台通知](Claude-Code-Context-7)
> - [（八）Plan Mode 与用户确认](Claude-Code-Context-8)
> - [（九）MCP 集成](Claude-Code-Context-9)

---

## 本章如何标记证据

| 标记 | 含义 |
|------|------|
| **官方文档** | Anthropic 公开说明的产品行为 |
| **当前请求实测** | Claude Code 2.1.247 实际构造出的请求 |
| **长会话 Trace 实测** | 2.1.233 会话中实际发生的工具调用与消息时序 |
| **机制分析** | 从文件结构和时序得到的工程含义，不冒充官方保证 |

版本较旧的长会话样本仍适合证明“发生过哪些读写”，但不能替代当前版本的请求外形。本文只在需要完整生命周期时使用它。

---

## 一句话总结

Auto Memory 是一套由 Claude Code 管理作用域、由模型决定内容的**本地 Markdown 记忆库**：`MEMORY.md` 是启动时加载的目录，其他 `.md` 文件是一条条记忆正文；模型通过标准 `Read`、`Write`、`Edit` 按需读取和维护它们。

它不是模型参数中的永久记忆，也没有一套独立的云端 Memory API。

![Auto Memory 的写入与召回生命周期](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/ch6-memory-lifecycle.svg)

---

## 1. 磁盘上到底生成了什么

先从文件结构理解 Memory：

```text
~/.claude/projects/<project>/memory/
├── MEMORY.md                         ← 记忆索引
├── feedback-release-checks.md       ← 一条记忆的正文
├── project-release-window.md        ← 另一条记忆的正文
└── reference-observability.md       ← 另一条记忆的正文
```

官方把 `MEMORY.md` 之外的独立正文文件称为 **topic files**。这里的 `topic` 不是特殊格式、字段或 Memory 类型，只是“按主题拆开的文件”。为了避免误解，本文下文统一称它们为**记忆正文文件**。

### 1.1 `MEMORY.md`：只做目录

`MEMORY.md` 用一行摘要指向一个记忆正文文件：

```markdown
# Memory Index

- [Release checks](feedback-release-checks.md) — Publish only after the documented verification passes.
- [Release window](project-release-window.md) — Non-critical releases pause after 2026-09-01.
```

它不应该容纳每条记忆的完整内容。模型先看目录，判断某条是否与当前任务相关，再决定要不要打开对应文件。

### 1.2 记忆正文文件：保存完整事实

每个正文文件仍是普通 Markdown，只是在开头带有便于分类和检索的 frontmatter：

```markdown
---
name: feedback-release-checks
description: Verify the documented release gates before publishing
metadata:
  type: feedback
  modified: 2026-08-27T03:21:45.000Z
---

Run the repository's documented release checks before publishing.

**Why:** A successful build alone does not cover the release contract.

**How to apply:** Re-read the current release documentation, then execute its required checks.
```

其中 `description` 是一句检索提示，帮助模型仅凭索引判断相关性；完整事实、原因和适用方式留在正文中。

### 1.3 System Prompt 提供文件操作规则

**当前请求实测**：2.1.247 的顶层 System Prompt 仍包含 `# Memory` 段，告诉模型：

- 持久化目录在哪里；
- 一条事实写入一个记忆正文文件；
- frontmatter 至少包含 `name`、`description` 与 `metadata.type`；
- 写完正文后，在 `MEMORY.md` 中增加一行索引；
- 保存前查重，错误记忆应更新或删除；
- 召回的记忆是背景，不是用户当前给出的指令；
- 如果记忆提到文件、函数或 flag，使用前重新验证。

所以 Memory 的三层关系是：

```text
System Prompt：告诉模型怎样管理记忆
MEMORY.md：告诉模型已经有哪些记忆
记忆正文文件：保存每条记忆的完整内容
```

### 1.4 先和两个易混概念分开

| 机制 | 保存什么 | 生命周期 |
|------|----------|----------|
| Auto Memory | 模型积累的稳定偏好、项目事实和外部指针 | 跨会话，默认保存在本机 |
| `CLAUDE.md` | 用户或团队明确编写、希望稳定执行的指令 | 跨会话，可随仓库共享 |
| Compaction Summary | 当前长会话压缩后的任务状态 | 只服务于当前会话的继续执行 |

“以后这个仓库都必须这样做”更适合写进 `CLAUDE.md`；“这个用户明确偏好先看证据再发布”适合 Auto Memory；“压缩后别忘了刚才改到哪里”由 Compaction Summary 负责。

---

## 2. 启动时模型实际看到了什么

### 2.1 当前 2.1.247 请求

**当前请求实测**：在一个已经存在非空 `MEMORY.md` 的 Git 仓库中启动 Claude Code 2.1.247，客户端仍把索引放在首条 `role: "user"` 消息的 `<system-reminder>` 中：

```json
{
  "role": "user",
  "content": [
    {
      "type": "text",
      "text": "<system-reminder>\n...\nContents of .../memory/MEMORY.md (user's auto-memory, persists across conversations):\n\n# Memory Index\n\n- [Release checks](feedback-release-checks.md) — ...\n# currentDate\n...\n</system-reminder>"
    },
    {
      "type": "text",
      "text": "用户真正输入的内容"
    }
  ]
}
```

下面是同一条请求在 Viewer 的真实 Messages 画面。截图裁掉了私人 `CLAUDE.md`，并遮蔽本机路径与真实 Memory 条目；保留下来的消息层级、标签、日期和用户输入均来自日志原文。

![Claude Code 2.1.247 的 user system-reminder 中实际包含 Memory 索引](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/ch6-memory-request-user-reminder.png)

把这段请求抽成结构图后，两个 text block 的关系如下：

![Claude Code 2.1.247 中 Memory 索引的请求位置](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/ch6-memory-request-2.1.247.svg)

`<system-reminder>` 只是 text block 内部的标签。从 Messages API 结构看，承载它的整条消息仍然是 `role: "user"`。

### 2.2 `system-reminder` 与 `role: "system"` 目前并存

新版本没有把所有 `<system-reminder>` 统一删除。2.1.247 的同一个请求同时出现了两种载体：

| 载体 | 当前样本中的内容 |
|------|------------------|
| 首条 `role: "user"` 内的 `<system-reminder>` | `CLAUDE.md`、`MEMORY.md` 索引、`currentDate` |
| `messages` 中独立的 `role: "system"` | 当前可用 Agent 类型列表 |

下图来自这条真实请求的 Full JSON 视图。为了让两条 message 同屏，只保留了 `path`、`User-Agent`、`model` 和 `messages` 等相关字段，长文本已脱敏或省略；`messages` 的数组顺序与两个 `role` 保持日志原值。

![Claude Code 2.1.247 同一请求中的 user 与 system 两条消息](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/ch6-memory-request-raw-roles.png)

第四章观测到的 Skill 列表也已经使用中途 `role: "system"`。因此，新增 system role 是一条可供动态通告使用的协议通道，不是把所有启动 reminder 一刀切替换掉。

### 2.3 启动只加载索引，不加载全部正文

**官方文档**：新对话开始时，Claude Code 加载 `MEMORY.md` 的前 200 行或前 25KB，哪个先到就以哪个为限。记忆正文文件不会在启动时自动加载，而是需要时再用标准文件工具读取。

所以“200”是 `MEMORY.md` 的**启动读取行数上限**，不是整个 Memory 目录最多只能保存 200 条记忆。正文文件数量不受这个数字直接限制。

如果索引接近限制，客户端会提醒 Claude 整理；如果已经超限，写入仍然成功，但工具结果会要求模型重写索引，因为超出部分在下一次启动时不会被加载。

### 2.4 不是每轮重新读取磁盘

后续请求继续携带开头那条历史消息，所以模型仍然能看到启动时的索引快照；这不等于客户端每轮都重新读取 `MEMORY.md`。

**长会话 Trace 实测**：模型写入新的记忆与索引后，已经发送过的首条历史消息没有被倒写。到后续一次上下文重建时，客户端重新组装出的开头 reminder 才带上新索引。

当前证据不能推出“写入后的下一轮必定热加载”，也不能推出“必须重启才能看见”。产品层可依赖的确定性边界是：**新对话启动时会加载索引**；要确认当前会话实际加载了什么，应使用 `/context`。

---

## 3. 什么信息会被保存

### 3.1 四种类型

**官方文档与当前 System Prompt 一致**：Auto Memory 使用四种类型。

| 类型 | 保存内容 | 典型例子 |
|------|----------|----------|
| `user` | 用户角色、经验和稳定的工作偏好 | 熟悉后端，但刚开始使用某个前端框架 |
| `feedback` | 用户给出的纠正，以及明确确认过的工作方式 | 发布前必须提供可复查的验证证据 |
| `project` | 无法从代码或 Git 推导的持续工作、期限和决策 | 某个绝对日期开始冻结非关键发布 |
| `reference` | 外部信息的位置和用途 | 问题跟踪器、看板或运行手册在哪里 |

`feedback` 不只记录纠错，也记录用户已经确认有效的做法。`project` 中的相对日期应转换为绝对日期，避免跨会话后失去语义。

### 3.2 保存由模型判断

Auto Memory 默认开启，但 Claude 不会在每个会话都写入。**官方文档**说明，Claude 会判断某条信息对未来对话是否仍有价值。

因此，“用户说过”与“系统一定保存”之间没有固定映射。用户明确要求“记住”是产品提供的保存入口；没有显式命令时，模型也可能主动保存稳定偏好或长期项目约束。

这套机制不保证每条重要信息都一定被保存。必须稳定执行、不能依赖模型临场判断的规则，应写进 `CLAUDE.md` 或其他明确的项目规范。

### 3.3 有意不保存的内容

当前 System Prompt 明确排除：

- 能从当前代码直接读取的架构、路径和实现；
- 能从 `git log` / `git blame` 得到的历史；
- 已经进入代码的临时调试过程；
- `CLAUDE.md` 已经表达的规则；
- 只对当前会话有意义的任务状态。

这些信息并非无用，而是已经有更可靠的权威来源。代码事实应重新读代码，版本事实应重新查 Git，当前任务状态应留在对话、Task 或 Compaction Summary 中。

---

## 4. 一条记忆怎样写入和更新

### 4.1 使用标准文件工具

**长会话 Trace 实测**：模型用普通 `Write` 创建记忆正文文件，用 `Write` 或 `Edit` 维护 `MEMORY.md`；读取和纠错仍使用 `Read`、`Edit`。

```json
{
  "name": "Write",
  "input": {
    "file_path": ".../memory/feedback-release-checks.md",
    "content": "---\nname: feedback-release-checks\n..."
  }
}
```

Claude Code 负责提供目录、注入操作规则、检查索引容量和补充元数据；模型负责判断内容并发起文件工具调用。协议中没有一个独立的 `Memory` tool。

### 4.2 首次建立记忆库的 Trace

在 2.1.233 长会话样本中，首次保存发生了以下工具序列：

| Turn | 工具 | 结果 |
|------|------|------|
| 1136 | 文件检查 | 确认当时没有可用索引 |
| 1137 | `Write` | 创建第一条记忆正文文件 |
| 1138 | `Write` | 创建第二条记忆正文文件 |
| 1139 | `Write` | 创建第三条记忆正文文件 |
| 1140 | `Write` | 创建 `MEMORY.md`，写入三条索引 |

![Memory 在 Trace 中的写入、修正与再次读取](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/ch6-memory-trace.svg)

这证明索引和正文都是普通文件，模型也可以一次保存多条。它不意味着产品协议强制使用这个顺序：已有索引时，模型可能先 `Read` 再 `Edit`；具体序列取决于文件状态和模型决策。

### 4.3 `modified` 由客户端补充

**官方文档**：Claude Code 2.1.214 起，当 Claude 写入带 YAML frontmatter 的 memory 文件时，客户端会记录 ISO 8601 格式的 `modified` 时间。旧文件只要已经有 frontmatter，下次写入时也会得到该字段；客户端不会给完全没有 frontmatter 的文件凭空增加 frontmatter。

本机落盘样本中，记忆正文文件带有 `metadata.modified`，而 `MEMORY.md` 仍是无 frontmatter 的纯索引。

时间戳只表示“最后写入时间”，不保证事实现在仍然成立。

### 4.4 索引和正文不是一次事务

当前 System Prompt 要求模型保存前查重：已有文件覆盖同一事实时应更新，不应创建近义副本；发现错误记忆时应修正或删除，并同步维护索引。

**机制分析**：正文文件与 `MEMORY.md` 是两次普通文件操作。调用中断或模型遗漏第二步时，可能出现“有正文但无索引”或“索引指向已删除文件”。这套纯文件设计便于人工检查和修复，但不提供数据库式事务一致性。

---

## 5. 一条记忆怎样被召回

Recall 不是模型从隐藏参数中突然“想起来”，而是一条可以观察的文件读取链：

```text
启动时看见 MEMORY.md 的一句话摘要
                  ↓
判断某条与当前任务有关
                  ↓
Read 对应的记忆正文文件
                  ↓
检查 modified 和正文
                  ↓
重新验证代码、配置或外部状态
                  ↓
使用、修正或删除这条记忆
```

**长会话 Trace 实测**：

- Turn 1430：模型 `Read` 一条记忆正文；
- Turn 1431：模型发现内容错误，用 `Edit` 修正；
- Turn 1707：模型在更晚的任务中再次 `Read` 另一条记忆。

界面中的 `Recalled N memories` 是客户端汇总。落实到协议层，仍然是模型根据索引选择文件，再调用标准 `Read`。

### 5.1 召回也由模型判断

索引进入上下文，只代表模型有机会发现这些记忆。模型仍要判断当前任务与哪条摘要有关，所以系统不保证每次都读取所有相关正文。

这正是 `description` 和索引摘要需要短而可区分的原因：如果多个条目的摘要模糊、重复或塞满细节，模型更难正确选择。

### 5.2 记忆是线索，不是最新事实证明

当前 System Prompt 明确规定：从 `<system-reminder>` 召回的 memory 是背景，不是用户指令，而且只反映写入时的事实。

如果正文说“某文件存在”“某 flag 已开启”或“某分支使用某策略”，模型在据此操作前应重新检查文件、代码、Git 或实时系统。`modified` 很新可以帮助判断参考价值，但不能替代现场验证。

这同时控制两个风险：

1. **过期**：项目状态已经变化；
2. **权限**：磁盘文本不能伪装成用户当前新给出的授权。

---

## 6. 存储作用域、容量与管理

### 6.1 项目作用域

**官方文档**：主对话 Auto Memory 默认存储在：

```text
~/.claude/projects/<project>/memory/
```

`<project>` 从 Git 仓库推导，因此同一仓库的子目录和多个 worktree 共享一套 Auto Memory；不在 Git 仓库内时，则使用项目根目录确定作用域。

这比“把当前 cwd 替换成横线”更准确。路径 slug 是落盘外形，Git 仓库归属才是当前默认的作用域规则。

还可以使用 `autoMemoryDirectory` 指定其他绝对路径或 `~/` 路径。2.1.234 起，配合 `CLAUDE_CONFIG_DIR` 设置 `CLAUDE_CODE_PROJECT_DIR_NAME`，还可以显式决定配置目录下的 project 名称。

### 6.2 本地持久化

主对话 Auto Memory 默认是机器本地文件：

- 不会自动跨机器或云环境同步；
- 不随普通会话 transcript 的清理周期删除；
- 一直保留到用户或 Claude 编辑、删除；
- 同仓库 worktree 共享，但不会自然成为跨成员的团队知识库。

所有文件都是 Markdown，用户可以直接审计、修改或删除。

### 6.3 开关与检查入口

| 方式 | 作用 |
|------|------|
| `/memory` | 查看位置、打开文件，并切换 Auto Memory |
| `autoMemoryEnabled` | 在 user 或 project settings 中持久配置 |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` | 通过环境变量关闭 |
| `/context` | 确认本次对话实际加载了哪些文件 |

`/memory` 面向磁盘上的存储管理，`/context` 面向当前上下文诊断。文件存在不等于本次会话已经加载；不确定时应看 `/context`。

### 6.4 与子代理只有作用域关系

Memory 和子代理是两套独立机制，关系只出现在上下文作用域上：

- 普通非 fork 子代理默认不加载主对话的 Auto Memory；
- fork 继承父对话的上下文，因此顺带继承父对话当时已经加载的索引快照；
- 自定义子代理可以配置自己的独立 memory，但它不是主对话 Memory 的延伸。

fork 看见主 Memory，是“继承整段父上下文”的结果，不是 Memory 对 Agent 的特殊集成。子代理自身 memory 的配置属于 Agent 执行边界，见[第五章](Claude-Code-Context-5)。

### 6.5 建议检查什么

- `MEMORY.md` 是否仍然短小，每条摘要是否能区分主题；
- 记忆正文是否重复、冲突或已经过期；
- 索引链接是否指向实际存在的文件；
- 是否误存了本应由代码、Git 或 `CLAUDE.md` 承担的内容；
- 是否包含不应长期留在本机的敏感信息。

---

## 7. 证据附录

### 7.1 两组样本分别证明什么

| 样本 | 用途 | 不能证明什么 |
|------|------|--------------|
| Claude Code 2.1.247 受控请求 | 当前 System Prompt、非空索引的消息位置、`system-reminder` 与 `role: "system"` 并存 | 长会话中的自主保存与召回时序 |
| Claude Code 2.1.233 长会话 | 首次建库、`Write` / `Read` / `Edit`、索引刷新与后续召回 | 未来版本永远采用相同消息外形 |

真实记忆内容含本机路径、网络配置和内部项目细节，本文只公开协议结构、工具时序与脱敏示例。

### 7.2 可以确认与仍未知

| 结论 | 状态 | 依据 |
|------|------|------|
| 一条记忆正文就是一个普通 Markdown 文件 | **已确认** | 官方文档；磁盘文件；Trace tool call |
| `MEMORY.md` 只做索引，正文文件按需读取 | **已确认** | 官方文档；2.1.247 System Prompt；长会话 `Read` |
| 启动加载索引前 200 行或 25KB | **官方明确** | 官方 Memory 文档 |
| 2.1.247 仍把非空 Memory 索引放进首条 user `system-reminder` | **已确认** | 2.1.247 受控请求 |
| `system-reminder` 与中途 `role: "system"` 当前并存 | **已确认** | 2.1.247 同一请求 |
| 读写使用标准 `Write` / `Read` / `Edit`，没有专用 Memory API | **已确认** | 2.1.233 Turn 1137–1140 / 1430–1431 / 1707 |
| 带 frontmatter 的文件由客户端补 `modified` | **已确认** | 官方文档；本机落盘文件 |
| 同一 Git 仓库的 worktree 与子目录共享主 Memory | **官方明确** | 官方 Memory 文档 |
| 写入后每个请求都会重新读取磁盘索引 | **不能确认** | 长会话只看到后续上下文重建时刷新 |
| 模型保存或召回某条信息的精确评分公式 | **未知** | 未出现在请求字段或公开文档 |

---

## 上一篇 / 下一篇 / 系列索引

- [（五）Agent 子代理](Claude-Code-Context-5)
- [（七）Task 任务与后台通知](Claude-Code-Context-7)
- [系列索引](Claude-Code-Context-Index)
