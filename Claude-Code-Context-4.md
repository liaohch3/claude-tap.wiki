# Claude Code 工作机制（四）：Skills——能力的渐进加载、调用与分发

> 本文以 Claude Code 2.1.246、[官方 Skills 文档](https://code.claude.com/docs/en/skills)和实际 API 请求为基准，说明 Skills 如何被发现、选择、加载和执行。文中的请求截图来自一个最小只读样本；示例不依赖任何特定业务项目。
>
> **系列目录**：
> - [（一）请求结构全解](Claude-Code-Context-1)
> - [（二）Agent Loop 与运行时机制](Claude-Code-Context-2)
> - [（三）上下文压缩](Claude-Code-Context-3)
> - **（四）Skills 技能系统** ← 本文
> - [（五）Agent 子代理](Claude-Code-Context-5)
> - [（六）Memory 记忆系统](Claude-Code-Context-6)
> - [（七）Task 任务与后台通知](Claude-Code-Context-7)
> - [（八）Plan Mode 与用户确认](Claude-Code-Context-8)
> - [（九）MCP 集成](Claude-Code-Context-9)

---

## 一句话总结

Skill 是一个可被用户或模型选择的**能力包**：Claude Code 先让模型看到名称和描述，命中任务后再读取完整指令与配套资源；运行时根据 Skill 配置，决定把这些内容放进主对话还是独立子代理。

因此，它的核心不是“Markdown 斜杠命令”，而是三件事：

1. 用轻量元数据建立能力索引；
2. 按需加载正文与资源，控制上下文成本；
3. 把 Prompt、文件、工具约束和执行方式封装成可分发单元。

![Skill 渐进加载流程](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/ch4-progressive-disclosure.svg)

---

## 1. Skill 在 Claude Code 中处于什么位置

仅把 Skill 理解为“一段可复用 Prompt”已经不够准确。当前 Skill 至少包含三层：

| 层次 | 解决的问题 | 典型内容 |
|------|------------|----------|
| 发现层 | Claude 怎么知道这项能力存在 | `name`、`description`、作用域、命名空间 |
| 内容层 | 选中后具体应该怎么工作 | `SKILL.md`、脚本、参考资料、模板、图片等资源 |
| 执行层 | 在哪里运行、能用什么 | 工具限制、模型与 effort、Hook、`inline` / `fork` / background |

Skill 本身通常不会给 Claude Code 增加一种全新的底层 I/O 能力。它主要组织模型已经拥有的工具，并告诉模型完成某类任务时应采用什么流程。需要访问新的外部系统时，通常仍由 MCP 或内置工具提供能力边界。

这也是 Skill 值得独立成章的原因：它位于“Agent Loop 如何运行”和“具体工具如何连接”之间，是 Claude Code 的能力编排层。

---

## 2. 一个 Skill 是什么结构

最小 Skill 只需要一个目录和一个 `SKILL.md`：

```text
.claude/skills/
└── release-check/
    └── SKILL.md
```

```markdown
---
name: release-check
description: Verify a release candidate before publishing. Use when the user asks for a release check or preflight.
argument-hint: [version]
allowed-tools:
  - Read
  - Grep
  - Bash(git status *)
  - Bash(git diff *)
---

# Release check

1. Confirm the requested version.
2. Inspect the current diff and release metadata.
3. Run the documented verification commands.
4. Report blockers separately from warnings.
```

Frontmatter 决定“怎么发现和运行”，正文决定“具体怎么做”。`description` 尤其重要：它既面向用户，也会进入模型可见的 Skill 列表，是模型判断是否需要调用该 Skill 的主要依据。

### 2.1 不只是一个文件

实际 Skill 可以把长资料和可执行内容拆到同一目录：

```text
release-check/
├── SKILL.md
├── scripts/
│   └── verify-release.sh
├── references/
│   ├── release-policy.md
│   └── rollback.md
└── assets/
    └── report-template.md
```

`SKILL.md` 充当入口和路由表，告诉模型在什么条件下读取哪个 supporting file。这样既能保留完整知识，又不必在 Skill 刚被选中时一次性把所有附件塞进上下文。

这构成两级渐进加载：

```text
名称 + 描述
    ↓ 命中任务后
SKILL.md 正文
    ↓ 执行中确有需要时
scripts / references / assets
```

### 2.2 当前常用 Frontmatter

下表不是为了让每个 Skill 都配置一遍，而是说明当前格式已经能够描述完整的执行边界：

| 字段 | 作用 |
|------|------|
| `name` | Skill 名称，也是 `/name` 的基础 |
| `description` | 列表中的能力说明，帮助用户发现，也帮助模型匹配任务 |
| `argument-hint` | 在斜杠命令后提示参数形态 |
| `user-invocable` | 为 `false` 时，不向用户提供斜杠入口，只允许模型选择 |
| `disable-model-invocation` | 为 `true` 时，模型不能主动调用，只能由用户触发 |
| `allowed-tools` | Skill 激活期间允许使用的工具集合 |
| `disallowed-tools` | Skill 激活期间从工具集合中移除的工具 |
| `model` / `effort` | 覆盖执行该能力时使用的模型或思考强度 |
| `paths` | 把 Skill 限定到匹配的文件路径 |
| `when_to_use` | 补充模型何时应选择该 Skill 的说明 |
| `context` | `inline` 进入当前对话；`fork` 启动子代理 |
| `agent` | `context: fork` 时指定代理类型 |
| `background` | `fork` 时决定等待结果还是让结果稍后通过任务通知返回 |
| `hooks` | Skill 激活期间注册事件 Hook |
| `shell` | 指定 Skill 内联 Shell 块使用 `bash` 或 `powershell` |

字段名使用连字符，例如 `user-invocable`，不是旧式的 `user_invocable`。

### 2.3 开放标准与 Claude Code 扩展不是一回事

`SKILL.md` 的目录结构与基础 Frontmatter 来自 [Agent Skills 开放规范](https://agentskills.io/specification)。截至本文版本，规范定义的字段只有：

```text
name / description / license / compatibility / metadata / allowed-tools
```

其中 `allowed-tools` 在开放规范中仍标记为 experimental。Claude Code 在此基础上增加了调用控制、模型选择、动态注入和子代理执行等字段：

| 字段层级 | 代表字段 | 可移植性 |
|----------|----------|----------|
| Agent Skills 开放规范 | `name`、`description`、`license`、`compatibility`、`metadata`、`allowed-tools` | 支持该规范的 Agent 可以识别基础结构，具体执行能力仍取决于客户端 |
| Claude Code 扩展 | `context`、`agent`、`background`、`model`、`effort`、`hooks`、`paths`、`argument-hint` 等 | 只应视为 Claude Code 客户端能力，不能假设其他 Agent 会执行 |

`context: fork` 尤其容易被误解。它不是 Claude 模型理解的一条通用协议，而是 **Claude Code 客户端解析 Frontmatter 后启动子代理**的运行时行为。官方 Changelog 显示，该字段和 `agent` 字段在 Claude Code 2.1.0 加入；2.1.218 又把 fork Skill 改为默认后台运行，并增加 `background: false` 作为等待结果的选择。

因此，把带有 `context: fork` 的 Skill 原样放进 Codex、Cursor、Gemini CLI 或其他支持 Agent Skills 的客户端，只能期待基础 Skill 内容有机会被发现，不能期待它自动启动子代理。对方可能忽略未知字段、以内联方式执行，或在严格校验时拒绝加载。甚至 claude.ai Skill 上传和 Skills API 也只接受开放规范字段，不接受这组 Claude Code 本地扩展。

需要跨 Agent 分发时，更稳妥的做法是让公共 `SKILL.md` 只依赖开放字段，把子代理调度写成各客户端自己的适配层；如果能力本来就只为 Claude Code 设计，则用 `compatibility` 明确最低版本和运行环境。

### 2.4 动态内容

Skill 可以接收参数、引用文件，也可以在模型看到正文前执行受支持的内联 Shell 表达式，把结果填入 Prompt。它适合注入短小、确定、与当前工作区有关的信息，例如当前分支或变更文件列表。

但这也意味着 Skill 不再只是“静态说明”：内联命令属于客户端执行面，会受到权限和管理设置约束。团队发布 Skill 时，应把可执行行为写得足够显式，不要把有副作用的操作藏在加载阶段。

---

## 3. Claude Code 从哪里发现 Skills

当前 Claude Code 会从多种来源汇总能力：

| 来源 | 典型位置或形态 | 适用范围 |
|------|----------------|----------|
| 个人 | `~/.claude/skills/<name>/SKILL.md` | 当前用户的所有项目 |
| 项目 | `.claude/skills/<name>/SKILL.md` | 当前仓库 |
| 嵌套目录 | 子目录内的 `.claude/skills/` | 与目录或文件范围关联的工作 |
| Plugin | Plugin 包中的 `skills/` | 随插件安装和升级 |
| Enterprise | 组织管理的 Skills | 统一下发与策略控制 |
| Synced | 从 Claude.ai、Cowork 或云端同步 | 跨设备或跨产品复用 |

目录作用域会进入 Skill 的身份判断。当前 `Skill` 工具说明给出的例子是 `apps/web:deploy`：当作用域版和无作用域版同名时，模型应优先选择包含当前工作文件的、更具体的版本。

Plugin Skill 使用 `plugin:skill` 命名空间，避免不同插件之间直接碰撞。

### 3.1 哪些变更即时生效，哪些需要重启

这部分不是从样本中推断出的经验规律，而是 Claude Code 官方文档明确说明的行为。Claude Code 会监视 `~/.claude/skills/`、项目 `.claude/skills/`，以及通过 `--add-dir` 引入目录下的 `.claude/skills/`：

| 操作 | 是否需要重启 |
|------|--------------|
| 在已被监视的 skills 目录中新增、修改或删除 Skill | 不需要；当前会话会检测到变化 |
| 会话启动时顶级 skills 目录不存在，启动后才首次创建 | 需要重启 Claude Code，使其开始监视新目录 |
| 修改 Plugin 中的 `hooks/`、`.mcp.json`、`agents/` 或 `output-styles/` | 不需要重启客户端，但需要执行 `/reload-plugins` |

这里的实时检测仅覆盖 `SKILL.md` 文本。是否重启的分界线不是“修改”还是“新增”，而是目标 skills 目录在会话启动时是否已经存在并进入监视范围。

---

## 4. 渐进加载：模型先看到什么

### 4.1 第一阶段：只暴露索引

Claude Code 不会把所有已安装 Skill 的全文永久放进 System Prompt。它先组装一个名称与描述列表，模型据此判断当前任务是否与某项能力匹配。

这层渐进加载机制没有改变，但列表在 API 请求中的载体发生过一次明确演进。

在 2.1.148.944 样本中，Claude Code 把 Skill 列表包装在 `<system-reminder>` 中，放进会话第一条 `role: "user"` 消息的首个 text block：

```json
{
  "role": "user",
  "content": [
    {
      "type": "text",
      "text": "<system-reminder>\nThe following skills are available for use with the Skill tool:\n\n- code-review: Review the current diff...\n</system-reminder>"
    },
    {
      "type": "text",
      "text": "用户实际输入的内容"
    }
  ]
}
```

这里的 `system-reminder` 只是文本标签；从 Messages API 的角色结构看，整条消息仍然是 user。后续请求会继续携带这条历史消息，所以模型每轮都能看到 Skill 索引，但并不是每个最新 user 消息都重新附带一份。

在已观测到的 2.1.233 和 2.1.246 请求中，Claude Code 启用了 `mid-conversation-system-2026-04-07` Beta，并把同一份索引改为独立的 `role: "system"` 消息：

```json
{
  "role": "system",
  "content": "The following skills are available for use with the Skill tool:\n\n- code-review: Review the current diff...\n- simplify: Review the changed code..."
}
```

它仍然不是请求顶层的 System Prompt，而是 `messages` 中途出现的 system 消息。相比用 user 消息承载 `<system-reminder>`，新结构在协议层直接表达了“这是运行时系统通告”，也让 Skill、Agent 列表和日期变化等信息可以在会话过程中按需更新。这里沿用了[第二章](Claude-Code-Context-2)介绍的中途 `role: "system"` 通告机制。

现有证据只能把切换区间限定在 2.1.148.944 之后、2.1.233 及之前；官方 Changelog 没有标出首次启用它的具体 Claude Code 版本。Beta 名称中的日期是协议标识的一部分，不能直接当作客户端上线日期。

### 4.2 列表有动态预算

当前版本按模型上下文大小为 Skill 列表分配动态预算。默认配置把总列表预算设为上下文窗口字符数的大约 1%；单条描述还有默认字符上限，超长时会被缩短。

因此，不能再把某次会话观察到的“多少个 Skill、总共多少字符”写成协议常量。真正稳定的结论只有：

- 全部 Skill 的名称和描述也有上下文成本；
- Skill 越多、描述越长，模型的发现成本越高；
- 超过预算时，客户端会缩短描述，而不是无限扩大菜单；
- Prompt Cache 可以降低重复前缀的计算或计费成本，但不会让这段逻辑上下文消失。

当前设置还允许用 `skillOverrides` 将某项 Skill 调整为：

| 状态 | 模型可见 | 用户可输入 `/name` |
|------|----------|--------------------|
| `on` | 名称和描述可见 | 是 |
| `name-only` | 只显示名称 | 是 |
| `user-invocable-only` | 不进入模型的可选列表 | 是 |
| `off` | 否 | 否 |

这让组织和用户能够分别控制“模型能否自主选择”和“用户能否手动调用”。

---

## 5. 调用：用户与模型如何选择 Skill

### 5.1 用户按名称调用

用户可以输入 `/code-review`，也可以在自然语言中明确要求使用 `code-review`。当前 `Skill` 工具说明把两者都定义为一次调用请求。

当客户端已经把斜杠命令展开，并在本轮放入 `<command-name>` 标记时，模型应直接遵循已经加载的内容，不再重复调用 `Skill`。这条防重复规则很重要：斜杠入口是用户界面，`Skill` tool call 是模型与运行时之间的协议，两者不应该造成两次加载。

内置 CLI 命令要单独区分。`/help`、`/clear`、`/model` 等由客户端自身实现，不是 Skill，也不会因为有斜杠就经过 `Skill` 工具。

### 5.2 模型按描述调用

如果用户没有说出 Skill 名称，但请求与某项 `description` 明确匹配，模型可以先输出：

```json
{
  "type": "tool_use",
  "name": "Skill",
  "input": {
    "skill": "code-review"
  }
}
```

模型只能选择列表里实际存在的名称，不能猜一个 Skill。Plugin 和目录作用域 Skill 还必须使用完整命名空间。

下面这张图来自 2.1.246 的最小样本：用户按名称要求加载 `code-review`，模型响应只有一次 `Skill` 调用。系统提示词和其他消息均已收起，截图没有展示本机私有配置。

![模型调用 Skill 工具](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/ch4-model-invokes-skill.png)

这张图能证明“明确按名称请求”的协议路径。至于模型能否在完全没有名称提示时自主匹配，则由官方调用规则和工具说明支持；本样本没有把一次刻意诱导的测试包装成自然命中率实验。

---

## 6. 加载：Skill 调用之后发生什么

### 6.1 Trace 实测：正文进入主对话

模型返回 `Skill` tool call 后，客户端查找对应的 Skill，解析 Frontmatter，并把正文带入下一次模型请求。

在本次 2.1.246 样本中，下一次 `/v1/messages` 请求的 `messages` 里出现了一条新的 user 文本，其中就是 `code-review` 的完整指令：

```json
{
  "role": "user",
  "content": [
    {
      "type": "text",
      "text": "`minimal prompt → single careful diff pass → ≤15 findings`\n\nYou are reviewing a pull request for real bugs..."
    }
  ]
}
```

![Skill 正文加载进入下一次请求](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/ch4-skill-body-loaded.png)

这修正了一个容易被旧 trace 固化的认识：**当前样本不是把 Skill 正文包装成固定的 `tool_result` block，而是把渲染后的正文作为新的 user 文本送入下一次请求。**

从模型的角度，关键语义没有变化：第一轮只知道能力名称，选中后才在下一轮获得完整做法。但做协议解析时，不能把“必然存在 `tool_result`”写成规则。

### 6.2 官方机制：客户端先决定正文放在哪里

`Skill` tool call 只提交名称和参数。客户端找到对应目录并解析 Frontmatter 后，才决定正文进入哪个执行上下文：

```text
Skill tool_use
    ↓
客户端解析 Frontmatter
    ├── context: inline ──> 正文进入主对话
    └── context: fork   ──> 正文进入独立子代理
                              ├── 前台等待结果
                              └── 后台完成后通知
```

因此，`context: fork` 不是“Skill 先在主对话加载，模型再开子代理”。分流发生在正文进入模型上下文之前；主模型不需要先读到完整正文再作一次 Agent 调度判断。

这里的“客户端”特指 Claude Code。`context: fork` 是 Claude Code 对 Agent Skills 开放规范的扩展，不是其他 Agent 必须实现的通用字段；跨客户端边界见 §2.3。

在确定正文落点之前，客户端还可能完成：

1. 参数替换；
2. 受支持的内联 Shell 求值；
3. 路径和来源解析；
4. 工具、模型、effort 与 Hook 约束的应用；
5. `inline`、`fork` 和 background 执行方式的选择。

Supporting files 不等于自动全文注入。模型通常先获得 `SKILL.md`，再按入口中的指引使用 `Read` 等工具加载确实需要的资料。

### 6.3 三条配置路径，证据强度不同

| 配置路径 | 正文落点与返回方式 | 证据状态 |
|----------|--------------------|----------|
| `context: inline` | 正文进入当前主对话，模型继续执行 | **2.1.246 Trace 已实测** |
| `context: fork`，前台 | 正文进入独立子代理，完成后返回结果 | **官方文档与当前工具定义明确支持；本文样本未实测** |
| `context: fork` + background | 正文进入后台子代理，首先返回代理名称，结果稍后通过任务通知到达 | **官方文档与当前工具定义明确支持；本文样本未实测** |

这三条是产品提供的配置路径，不代表本文聊天记录已经逐一跑通。当前 Trace 只直接证明了 inline；另外两条应被写成已经确认的产品契约，而不是伪装成实测结果。

### 6.4 不要把 Skill fork 与模型调用 Agent 混为一谈

还有两种看起来相似、实际属于另一层的情况：

1. inline Skill 的正文要求模型调用 `Agent`；
2. Skill 没有要求，但模型自行判断任务适合委派，主动调用 `Agent`。

这两种情况下，Skill 正文都已经进入主对话，随后才出现一次普通的 `Agent` tool call。它们属于模型调度，不是 Skill 的 `context: fork` 执行方式。系列历史 Trace 中存在 Agent 子代理样本，但没有证据表明那些 Agent 是由 fork Skill 启动的。

子代理的触发来源、上下文边界与返回路径，见[第五章](Claude-Code-Context-5)。

### 6.5 与上下文压缩的关系

完整 Skill 正文一旦进入主对话，就会成为上下文的一部分，和其他历史消息一样参与窗口占用与后续压缩。`fork` 则把大部分工作上下文隔离在子代理中。

本章不再沿用“每个 Skill 固定保留 5K、合计固定 25K”之类没有在当前样本重新确认的数字。压缩如何生成继续工作包，见[第三章](Claude-Code-Context-3)；对 Skill 来说，稳定的设计原则是入口文件保持聚焦、长资料按需读取，而不是依赖某个私有重注入阈值。

---

## 7. Plugin 是分发层，不是 Skill 的同义词

Skill 描述一项能力，Plugin 则负责把多种扩展组件打成可安装和升级的包。一个 Plugin 可以同时包含：

```text
plugin/
├── skills/
├── agents/
├── hooks/
├── .mcp.json
└── .claude-plugin/plugin.json
```

所以二者关系是：

```text
Plugin  ──分发──>  Skill + Agent + Hook + MCP 配置 + 其他资源
```

Plugin Skill 使用命名空间，便于第三方分发；但 Skill 的加载、调用和执行机制仍与本章相同。完整 Plugin 生命周期不需要塞进本章，只需把它理解成 Skill 的一个来源和容器。

---

## 8. Skills、Memory、MCP、Hooks、Agents 的边界

这些机制经常同时出现，但解决的不是同一个问题：

| 机制 | 它回答的问题 | 主要载体 | 典型生命周期 |
|------|--------------|----------|--------------|
| Skill | 这类任务应该怎么做 | 指令、脚本、参考资源与执行配置 | 被发现后按需加载 |
| Memory | 跨会话应该记住什么 | 持久化事实与索引 | 跨会话存在，按相关性读取 |
| MCP | Claude 能调用哪个外部系统 | 远程或本地工具协议 | 连接后作为工具暴露 |
| Hook | 某个客户端事件发生时自动做什么 | 命令或 HTTP Hook | 事件驱动，不等模型选择 |
| Agent | 这项工作应在哪个独立执行上下文完成 | 子代理配置与独立消息循环 | 任务级上下文 |
| Plugin | 如何安装、升级和分发一组扩展 | 组件清单与包结构 | 安装级生命周期 |

一个实际能力可以组合它们。例如：

```text
“发布版本” Skill
    ├── 用 Skill 固化检查流程
    ├── 用 MCP 查询发布平台
    ├── 用 Hook 记录审计事件
    ├── 用 Agent 隔离耗时验证
    └── 用 Plugin 分发给团队
```

Memory 不应和 Skill 合并：Memory 保存“过去发生了什么或用户偏好什么”，Skill 规定“现在这类任务怎么执行”。即便两者都以文件和索引实现，生命周期也完全不同。

---

## 9. 协议证据附录

### 9.1 `Skill` 工具说明的关键信息

当前工具定义明确给模型四条规则：

1. Skill 是为特定任务打包的一组指令；
2. 可用项通过带一行描述的列表出现，匹配任务时应先调用；
3. Skill 可能进入主对话，也可能在子代理或后台运行；
4. 只能使用列表中的精确名称，已经出现 `<command-name>` 时不要重复调用。

<details>
<summary><b>展开查看 2.1.246 中的英文原文与中文翻译</b></summary>

```text
Invoke a skill.

A skill is a packaged set of instructions the user or project has set up for a particular kind of task (deploy steps, a review checklist, a repo-specific workflow). Available skills appear in a system-reminder listing with one-line descriptions. When the task at hand is one a listed skill covers, call this tool first — the skill's instructions load into the turn for you to follow in place of your default approach; some skills instead run in a subagent and return the finished result. A skill that runs in the background returns only the agent's name — its result arrives later as a task notification, so don't wait on it or invoke it again in the meantime. Users may also ask for one by name (`/<name>`, or "slash command"); that's a request to invoke it.

- `skill`: exact name from the listing, no leading slash. Plugin skills use `plugin:skill`. Directory-scoped skills are listed with a path prefix (`apps/web:deploy`); when both scoped and unscoped variants of a name exist, pick the one whose directory contains the files you're working on (most specific wins; unscoped otherwise).
- `args`: optional arguments to pass through.

Only names from the listing (or that the user typed explicitly) are valid. Built-in CLI commands (`/help`, `/clear`, …) aren't skills. If a `<command-name>` block is already present this turn, the skill is loaded — follow it directly rather than calling again.
```

**译文**：

调用一个 Skill。

Skill 是用户或项目为特定任务准备的一组打包指令，例如部署步骤、评审清单或仓库工作流。可用 Skill 以一行描述的列表出现；当任务与某项能力匹配时，应先调用它，让该 Skill 的指令进入本轮并取代默认做法。有些 Skill 会改在子代理中执行；后台 Skill 首先只返回代理名称，结果稍后通过任务通知到达，因此不要原地等待或重复调用。用户按名称或 `/name` 请求，也表示要调用该 Skill。

`skill` 必须是列表中的精确名称，不带前导斜杠；Plugin 与目录作用域 Skill 要保留命名空间。`args` 用来透传可选参数。内置 CLI 命令不是 Skill；如果本轮已有 `<command-name>`，说明内容已经加载，应直接执行而不是再次调用。

</details>

### 9.2 本次最小样本的前后变化

| 阶段 | 请求或响应中出现的内容 |
|------|------------------------|
| Turn 1 请求 | `role:"system"` 的 Skill 名称与描述列表；user 明确要求加载 `code-review` |
| Turn 1 响应 | `tool_use`：`Skill({"skill":"code-review"})` |
| Turn 2 请求 | 新的 user text 中出现完整 `code-review` 指令 |
| Turn 2 之后 | 模型按照该指令进入评审流程 |

为了让证据只验证加载机制，测试请求明确要求不要修改文件；截图只展示 Skill 调用和正文加载，没有展示本机的全局指令或私有 Skill 列表。

### 9.3 哪些是确定事实

| 结论 | 依据 |
|------|------|
| Skills 遵循 Agent Skills 格式，并有 Claude Code 扩展字段 | 官方文档 |
| Skill 列表有动态总预算，不应写死会话数量和总字符 | 官方文档与当前设置定义 |
| 已监视目录中的 Skill 变更无需重启；启动后首次创建顶级 skills 目录需要重启 | 官方文档 |
| 2.1.148.944 通过 user `<system-reminder>` 携带 Skill 索引 | 历史请求 |
| 2.1.246 把列表放在独立 `role:"system"` 消息中 | 当前请求 |
| 明确按名称请求时，模型会输出 `Skill` tool call | 当前响应 |
| 本样本的 `code-review` 正文以 user text 进入主对话 | 当前请求 |
| Skill 支持 `inline`、前台 `fork` 与后台 `fork` | 官方文档与当前工具定义；本文仅实测 inline |
| 模型后续调用 `Agent` 与 Skill 自身 `context: fork` 是两层机制 | 当前工具定义与请求结构 |
| 完全不提示 Skill 名称时的自主命中率 | 本样本未测量，不给比例 |
| 压缩后每个 Skill 的固定重注入 Token 上限 | 当前未确认，不写固定数字 |

---

## 参考资料

- [Claude Code：Extend Claude with skills](https://code.claude.com/docs/en/skills)
- [Agent Skills 开放规范](https://agentskills.io/specification)
- [Claude Code：Plugins](https://code.claude.com/docs/en/plugins)
- 本文协议截图：Claude Code 2.1.246，`POST /v1/messages?beta=true`

---

## 上一篇 / 下一篇 / 系列索引

- [（三）上下文压缩](Claude-Code-Context-3)
- [（五）Agent 子代理](Claude-Code-Context-5)
- [系列索引](Claude-Code-Context-Index)
