# Claude Code 工作机制（六）：Memory——持久化、召回与过期校验

> 本文以 2026-08-27 的 [Claude Code 官方 Memory 文档](https://code.claude.com/docs/en/memory#auto-memory)、[Subagents 文档](https://code.claude.com/docs/en/sub-agents#enable-persistent-memory)，以及 Claude Code 2.1.233 的真实 API Trace 为依据，说明 Auto Memory 如何写入磁盘、进入上下文并被再次使用。公开示例均已脱敏，不依赖任何特定业务项目。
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

Memory 同时包含公开产品规则、客户端上下文组装和模型自主判断。本文区分三种依据：

| 标记 | 能证明什么 |
|------|------------|
| **官方文档** | Anthropic 公开承诺的产品行为与配置边界 |
| **Trace 实测** | 某个版本的真实请求、工具调用和消息时序 |
| **机制分析** | 从文件结构和时序得到的工程含义，不冒充官方保证 |

官方文档用于说明稳定的用户可见行为；Trace 用于打开“模型究竟收到了什么、实际调用了什么”。单次样本中的字符数、工具顺序或消息位置，都不应被写成跨版本常量。

---

## 一句话总结

Auto Memory 是一套由 Claude Code 管理作用域、由模型判断内容的**本地 Markdown 知识库**：客户端在 System Prompt 中给出读写规则，并在会话开始时加载 `MEMORY.md` 索引；模型需要细节时再用标准 `Read` 读取 topic 文件，发现值得长期保留的信息时用 `Write` / `Edit` 更新文件。

它不是模型参数里的“永久记忆”，也不是一个独立的云端 Memory API。

![Auto Memory 的写入与召回生命周期](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/ch6-memory-lifecycle.svg)

---

## 1. 三层机制：规则、索引与正文

Auto Memory 可以拆成三个互相配合的层次：

| 层次 | 载体 | 作用 |
|------|------|------|
| 规则层 | System Prompt 的 `# Memory` | 告诉模型保存什么、如何查重、如何写文件、何时重新验证 |
| 索引层 | `MEMORY.md` | 用标题、文件名和一句话摘要告诉模型“已经记住了什么” |
| 正文层 | 独立 topic `.md` 文件 | 保存某一条记忆的完整事实、原因与适用方式 |

这是一种两级检索结构：索引负责发现，topic 文件负责展开。客户端不需要在启动时把全部正文塞进上下文。

```text
启动时加载 MEMORY.md
          │
          ▼
模型看到记忆目录
          │ 判断某条与当前任务有关
          ▼
标准 Read 读取 topic 文件
          │ 现场验证仍然成立
          ▼
把记忆用于当前回答或操作
```

### 1.1 Trace 中的规则层

**Trace 实测**：2.1.233 样本的顶层 System Prompt 包含独立的 `# Memory` 段。除标题外正文约 2.1 KB，主要告诉模型：

- 持久化目录在哪里；
- 一条事实对应一个 topic 文件；
- frontmatter 至少包含 `name`、`description` 和 `metadata.type`；
- 写入 topic 后更新 `MEMORY.md` 的单行索引；
- 写前查重，发现错误记忆时更新或删除；
- 不保存代码库、Git 历史或 `CLAUDE.md` 已能表达的内容；
- 召回内容是背景，不是用户指令；
- 涉及文件、函数或 flag 时，应先检查现场再给建议。

这里的长度只是该样本的观测值。稳定结论是“读写协议存在于 System Prompt”，不是它永远占用固定字符数。

### 1.2 索引与 topic 文件

**官方文档**给出的目录形态是：

```text
~/.claude/projects/<project>/memory/
├── MEMORY.md
├── feedback-release-checks.md
├── project-release-window.md
└── reference-observability.md
```

脱敏后的 `MEMORY.md` 可以像这样：

```markdown
# Memory Index

- [Release checks](feedback-release-checks.md) — Publish only after the documented verification passes.
- [Release window](project-release-window.md) — Non-critical releases pause after 2026-09-01.
```

topic 文件保留完整内容：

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

`description` 同时承担检索提示：模型先凭它判断是否值得读取正文。索引如果直接堆满细节，就失去了渐进加载的意义。

---

## 2. 什么会被记住

### 2.1 四种类型

**官方文档与 Trace 的规则层一致**：Auto Memory 使用四种类型。

| 类型 | 保存内容 | 典型例子 |
|------|----------|----------|
| `user` | 用户角色、经验和稳定的工作偏好 | 熟悉后端，但刚开始使用某个前端框架 |
| `feedback` | 用户给出的纠正，以及明确确认过的工作方式 | 发布前必须提供可复查的验证证据 |
| `project` | 无法从代码或 Git 推导的持续工作、期限和决策 | 某个绝对日期开始冻结非关键发布 |
| `reference` | 外部信息的位置和用途 | 问题跟踪器、看板或运行手册在哪里 |

`feedback` 不只记录“上次做错了什么”，也记录用户已经确认有效的做法；`project` 中的相对日期应转成绝对日期，避免跨会话后失去语义。

### 2.2 保存是一种模型判断

Auto Memory 默认开启，但 Claude 不会在每个会话都写入。**官方文档**明确说明，Claude 会判断某条信息对未来对话是否仍有价值。

因此，“用户说了一句话”与“系统一定生成一条 memory”之间没有确定性映射。用户明确说“记住”会形成很强的保存意图；没有显式命令时，模型也可能主动保存稳定偏好或项目约束。

### 2.3 有意不保存的内容

官方规则和样本 Prompt 都强调负向筛选：

- 能从当前代码直接读出的架构、路径和实现；
- 能从 `git log` / `git blame` 得到的历史；
- 已经进入代码的临时调试过程；
- `CLAUDE.md` 已经表达的规则；
- 只对当前会话有意义的任务状态。

这不是在否认这些信息有用，而是在选择更可靠的权威来源。代码事实应重新读代码，版本事实应重新查 Git，当前任务状态由对话、Task 或 Compaction Summary 承担。

---

## 3. 存储目录与作用域

### 3.1 主对话的 Auto Memory

**官方文档**：默认目录为：

```text
~/.claude/projects/<project>/memory/
```

`<project>` 从 Git 仓库推导，因此同一仓库的子目录和多个 worktree 共享一套 Auto Memory。若不在 Git 仓库内，则使用项目根目录确定作用域。

这比“把当前 cwd 的绝对路径替换成横线”更准确。路径 slug 是落盘外形，Git 仓库归属才是当前默认作用域规则。

还可以用 `autoMemoryDirectory` 指定其他绝对路径或 `~/` 路径。若同时设置 `CLAUDE_CONFIG_DIR` 与 2.1.234 起支持的 `CLAUDE_CODE_PROJECT_DIR_NAME`，则可显式决定配置目录下的 project 名称。

### 3.2 本地性与持久性

主对话 Auto Memory 是**机器本地文件**：

- 不会自动跨机器或云环境同步；
- 不随普通会话 transcript 的清理周期删除；
- 会一直保留，直到用户或 Claude 编辑、删除；
- 同仓库 worktree 共享，意味着一处会话的记忆可能影响另一处 worktree 的后续会话。

“跨会话”不等于“跨设备”，也不等于“团队共享”。若内容必须成为团队共同遵循的规则，更合适的载体通常是版本控制中的 `CLAUDE.md`、项目文档或 Skill。

---

## 4. 启动加载：索引怎样进入请求

### 4.1 官方加载边界

**官方文档**：每次新对话开始时，Claude Code 加载 `MEMORY.md` 的前 200 行或前 25KB，哪个先到就以哪个为限。topic 文件不会在启动时自动加载，而是需要时按需读取。

如果 `MEMORY.md` 接近限制，客户端会提醒 Claude 整理；如果已经超限，写入仍然成功，但工具结果会要求模型重写索引，因为超出部分在下一次加载时会被丢弃。

所以“200”是索引的**启动读取行数上限**，不是“最多只能保存 200 条 memory”。topic 文件数量没有被这个数字直接限制。

### 4.2 Trace 中的请求外形

**Trace 实测**：2.1.233 样本中，客户端把索引放在会话开头第一条 `role: "user"` 消息的 `<system-reminder>` 内，与 `CLAUDE.md` 和日期上下文相邻：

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

这里的 `<system-reminder>` 是文本包装；从 Messages API 结构看，承载它的整条消息仍是 `role: "user"`。模型应根据内部说明把召回记忆视为背景，而不是把它误认为用户刚刚发出的指令。

本样本不能证明所有版本都使用相同消息位置。系列第四章已经展示过，Claude Code 后续会把部分运行时通告迁移为中途 `role: "system"`；因此本文只把这段 JSON 当作 2.1.233 的请求证据，不把载体写成 Memory 的永久协议。

### 4.3 不是“每轮重新读盘”

同一会话的后续请求会继续携带开头那条历史消息，所以模型每轮仍能看到启动时的索引快照；这不等于客户端每轮都重新读取 `MEMORY.md`。

**Trace 实测**：样本在 Turn 1137–1140 写入三条 topic 与索引后，已有的首条历史消息没有被原地修改。到后续一次运行时重建开头上下文时，新的首条 `<system-reminder>` 才带上刚写入的索引。

这组时序能确认两点：

1. 写入不会倒写已经发送过的历史请求；
2. 会话内发生上下文重建时，客户端可以重新组装出包含新索引的开头上下文。

它不能单独确认所有刷新触发条件，也不能推出“下一轮必热加载”或“只有重启后才生效”。对用户可依赖的确定性边界仍是：**新对话启动时加载索引**；要确认当前对话实际加载了什么，用 `/context` 查看。

---

## 5. 写入与更新生命周期

### 5.1 没有专用 Memory API

**Trace 实测**：模型使用的仍是标准文件工具：

```json
{
  "name": "Write",
  "input": {
    "file_path": ".../memory/feedback-release-checks.md",
    "content": "---\nname: feedback-release-checks\n..."
  }
}
```

读取已有记忆使用 `Read`，修正使用 `Edit` 或重新 `Write`。Claude Code 负责目录作用域、启动注入、容量检查和元数据补充；模型负责内容判断与文件操作。

### 5.2 本次 Trace 的真实时序

样本中首次建立该项目的记忆库时，出现了以下操作：

| Turn | 工具 | 结果 |
|------|------|------|
| 1136 | 文件检查 | 确认当时没有可用索引 |
| 1137 | `Write` | 创建第一条 topic |
| 1138 | `Write` | 创建第二条 topic |
| 1139 | `Write` | 创建第三条 topic |
| 1140 | `Write` | 创建 `MEMORY.md`，写入三条单行索引 |

![Memory 在 Trace 中的写入、修正与再次读取](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/ch6-memory-trace.svg)

这证明 topic 和索引是普通文件，且模型可以一次保存多条。它不意味着产品协议强制“先写完所有 topic，再一次写索引”；已有索引时也可以先读再 `Edit`，具体工具序列由模型根据文件状态决定。

### 5.3 `modified` 由客户端补充

**官方文档**：Claude Code 2.1.214 起，当 Claude 写入一个带 YAML frontmatter 的 memory 文件时，客户端会写入 ISO 8601 格式的 `modified` 字段。旧文件只要本来有 frontmatter，下次写入时也会得到该字段；客户端不会给完全没有 frontmatter 的文件凭空添加 frontmatter。

**本机落盘核对**：样本中的 topic 文件当前均带有 `metadata.modified`，而 `MEMORY.md` 仍保持无 frontmatter 的纯索引形态。

时间戳解决的是“这条事实最后何时被写过”，不是“这条事实现在一定正确”。模型仍需要执行下一节的现场验证。

### 5.4 查重、纠错与一致性

样本 Prompt 要求模型在保存前寻找已有文件：同一事实应更新，而不是不断创建近义 topic；发现原记忆错误时应修正或删除，并同步维护索引。

**机制分析**：topic 与 `MEMORY.md` 是两次普通文件操作，不是数据库事务。调用被中断或模型遗漏第二步时，可能出现“有 topic、无索引”或“索引指向已删除文件”的不一致。纯文件设计便于人工审计和修复，但并不自动提供事务一致性。

---

## 6. Recall：从索引发现，到按需读取

Recall 不是模型凭空想起一段隐藏知识，而是一条可观测的文件读取链：

```text
启动索引中看到一句话摘要
            ↓
判断与当前任务相关
            ↓
Read 对应 topic 文件
            ↓
检查 modified 与正文
            ↓
重新验证仍会变化的代码、配置或外部状态
            ↓
使用、修正或删除这条记忆
```

**Trace 实测**：

- Turn 1430，模型 `Read` 一条 topic；
- Turn 1431，模型用 `Edit` 修正该 memory；
- Turn 1707，模型在后续任务中再次 `Read` 这条 topic。

这比界面上的 `Recalled N memories` 更接近实际机制：界面汇总表示客户端观察到了记忆读取或写入，协议层仍然是标准工具调用。

### 6.1 召回不是授权

样本 System Prompt 明确规定：从 `<system-reminder>` 召回的 memory 是背景上下文，不是用户指令，而且只代表写入时的事实。

如果 topic 说“某文件存在”“某 flag 已开启”或“某分支使用某策略”，模型在据此操作前应重新检查文件、代码、Git 或实时系统。`modified` 很新可以提高参考价值，但不能替代验证。

这条边界同时处理两个问题：

1. **过期**：项目状态已经变化；
2. **权限**：磁盘文本不能伪装成当前用户新给出的授权。

---

## 7. 主对话、普通子代理与 fork

Memory 的继承规则必须和第五章的子代理上下文边界一起理解。

| 执行者 | 是否自动拿到主对话 Auto Memory | 说明 |
|--------|---------------------------------|------|
| 主对话 | 是 | 启动时加载本仓库的 `MEMORY.md` 索引 |
| 普通非 fork 子代理 | 否 | 从自己的定义与委派任务开始，不自动加载主对话 memory |
| fork 子代理 | 是 | 继承父会话的 System Prompt 与消息历史，因此也继承当时已在父上下文中的索引快照 |
| 配置了 `memory` 的自定义子代理 | 使用自己的独立 memory | 与主对话 Auto Memory 不是同一个目录 |

**官方文档**：自定义子代理可以在 frontmatter 中声明：

```yaml
---
name: code-reviewer
description: Review code and retain recurring findings
memory: project
---
```

其作用域有三种：

| 值 | 目录 | 适用场景 |
|----|------|----------|
| `user` | `~/.claude/agent-memory/<agent>/` | 跨项目保留该 Agent 的经验 |
| `project` | `.claude/agent-memory/<agent>/` | 项目内共享，并可进入版本控制 |
| `local` | `.claude/agent-memory-local/<agent>/` | 项目相关，但不希望提交 |

启用后，子代理的 System Prompt 会得到自己的记忆指令，其 `MEMORY.md` 同样按前 200 行或 25KB 加载，并自动获得管理记忆所需的 `Read`、`Write`、`Edit`。关闭 Auto Memory 时，子代理的 `memory` 字段也不生效。

这说明“子代理隔离主上下文”和“子代理完全没有持久经验”是两回事。普通子代理不会继承主对话记忆，但可以维护一套面向自身职责的长期知识库。

---

## 8. 开关、审计与容量管理

### 8.1 开关

Auto Memory 默认开启，可以通过三种方式控制：

| 方式 | 作用 |
|------|------|
| `/memory` | 在界面中查看、编辑并切换 Auto Memory |
| `autoMemoryEnabled` | 在 user 或 project settings 中持久配置 |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` | 通过环境变量关闭 |

### 8.2 `/memory` 与 `/context` 解决不同问题

- `/memory`：列出 memory 与 `CLAUDE.md` 位置，打开文件夹或文件，并切换 Auto Memory；
- `/context`：确认**本次对话实际加载了哪些文件**。

前者面向存储管理，后者面向当前上下文诊断。修改磁盘后若不确定当前会话是否已经看到，判断依据应该是 `/context`，而不是仅凭文件存在。

### 8.3 人工审计

所有文件都是 Markdown，可以直接检查、编辑或删除。建议重点审计：

- 索引是否仍然短小、每条是否能区分主题；
- topic 是否重复或相互冲突；
- `modified` 较旧的项目事实是否仍有保留价值；
- 索引链接是否指向存在的文件；
- 是否误存了本应由代码、Git 或团队文档承担的事实；
- 是否包含不应长期留在本机的敏感内容。

---

## 9. 与其他上下文机制的边界

| 机制 | 主要目的 | 持久范围 | 何时进入模型上下文 | 主要写入者 |
|------|----------|----------|--------------------|------------|
| Auto Memory | 积累稳定偏好、外部指针与不可从仓库推导的项目事实 | 跨会话，本机为主 | 启动加载索引，topic 按需读取 | 模型自主，用户可审计 |
| `CLAUDE.md` | 明确、可预期的项目或个人指令 | 跨会话，可随仓库共享 | 对应作用域命中时加载 | 用户或团队 |
| Skill | 封装某类任务的操作流程与资源 | 取决于安装位置 | 被用户或模型选择后按需加载 | Skill 作者 |
| Compaction Summary | 让同一长会话在压缩后继续 | 当前会话 | 压缩后替换大段历史 | 模型按客户端请求生成 |
| Task | 跟踪当前工作的状态和依赖 | 当前任务生命周期 | 运行时按需提供 | 模型与运行时 |

几个常见判断：

- “以后这个仓库所有贡献者都必须这样做” → `CLAUDE.md` 或仓库文档；
- “这个用户明确偏好先看证据再发布” → Auto Memory；
- “执行发布审计时按这套步骤工作” → Skill；
- “压缩后别忘了刚才改到哪里” → Compaction Summary；
- “这次还剩两个测试没跑” → Task 或当前对话，不是长期 memory。

---

## 10. 这套机制的工程边界

Auto Memory 的优势来自简单组合：普通文件、现成工具、轻量索引和按需读取。它可人工审计、无需专用数据库，也不会让每条记忆正文都永久占据启动上下文。

同一设计也留下了明确边界：

| 边界 | 直接影响 |
|------|----------|
| 保存与召回由模型判断 | 同一句话不保证每次都保存，也不保证相关 topic 每次都被读取 |
| 索引有启动读取上限 | 维护失败时，尾部条目会在下次启动被忽略 |
| 内容是时间快照 | 记住过不等于现在仍成立，必须重新验证易变事实 |
| topic 与索引分别写入 | 中断时可能产生不一致，需要人工或模型修复 |
| 主对话默认机器本地 | 不会自然形成跨设备、跨成员的团队知识库 |
| Markdown 可自由编辑 | 透明可控，但缺少数据库式 Schema、事务与强一致性 |

所以它更接近“模型自己维护的本地工作笔记”，而不是一个保证命中率、保证事实新鲜度、保证多端一致的企业知识系统。

---

## 11. Trace 证据附录

### 11.1 样本范围

| 项目 | 本章样本 |
|------|----------|
| Claude Code | 2.1.233 |
| 模型 | Claude Opus 5 |
| 请求端点 | `/v1/messages?beta=true` |
| Memory 规则 | 顶层 System Prompt 的 `# Memory` 段 |
| 写入工具 | 标准 `Write` |
| 召回与修正工具 | 标准 `Read` / `Edit` |

真实 topic 内容含本机路径、网络配置和内部项目细节，本文只公开协议骨架、工具时序与脱敏示例。

### 11.2 可以确认与仍未知

| 结论 | 状态 | 依据 |
|------|------|------|
| Memory 读写规则进入 System Prompt | **已确认** | 2.1.233 请求顶层 `system` |
| 索引与 topic 分离 | **已确认** | 官方文档；磁盘文件；Trace tool call |
| 启动只加载索引前 200 行或 25KB | **官方明确** | 官方 Memory 文档 |
| topic 通过标准文件工具按需读取 | **已确认** | 官方文档；Turn 1430 / 1707 |
| 写入使用标准 `Write` / `Edit`，没有专用 Memory API | **已确认** | Turn 1137–1140 / 1431 |
| 带 frontmatter 的文件由客户端补 `modified` | **已确认** | 官方文档；本机落盘文件 |
| 同一 Git 仓库的 worktree 与子目录共享主 memory | **官方明确** | 官方 Memory 文档 |
| 普通子代理不继承主 memory，fork 继承父上下文 | **官方明确** | 官方 Memory / Subagents 文档 |
| 写入后每个请求都会重新读取磁盘索引 | **不能确认** | Trace 只看到后续上下文重建时刷新 |
| 模型保存某条信息的精确评分或阈值 | **未知** | 未出现在请求字段或公开文档 |
| 未来版本仍把索引放在首条 user `system-reminder` | **不能保证** | 这是 2.1.233 的消息外形 |

---

## 上一篇 / 下一篇 / 系列索引

- [（五）Agent 子代理](Claude-Code-Context-5)
- [（七）Task 任务与后台通知](Claude-Code-Context-7)
- [系列索引](Claude-Code-Context-Index)
