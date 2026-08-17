# Claude Code 工作机制（一）：请求结构全解

> 本文拆解 Claude Code 每次调用 Anthropic Messages API 时，请求里每个字段装了什么、响应怎么读。
> 观测对象是 Claude Code CLI（`cc_entrypoint=cli`），模型 ID 为 `claude-opus-5`，计费头里的 `cc_version=2.1.233`。
> 数据来自 [claude-tap](https://github.com/liaohch3/claude-tap) 抓到的**一条真实编码会话**的完整 HTTP 往返。工具清单只写 **Claude Code 内置工具**；本机私有 MCP、私有 Skill、个人 `CLAUDE.md` 正文不进入本文。
>
> **关于数字的口径**：本文给出的体积（system block 字符数、每个工具 description 的字节数）都不是「某一次观测」，而是**在该会话的每一次主循环请求上逐条比对后确认一致**的值——它们由 CLI 版本决定，不随会话变长而变化。凡是**随任务内容变化**的量（messages 体积、MCP 工具个数、被调用了哪些工具），文中都会明确标注。因此正文不以总轮次为论据，只在需要举例时指向具体某一轮。
>
> **一处已知的数据污染**：本条 trace 经由第三方网关转发，响应里的 `usage` 被网关改写过，token 与成本数字不可直接采信；**请求侧数据完整可信**。详见 [（二）§2.4](Claude-Code-Context-2) 与本文 §5.3。
>
> **系列目录**（[索引页](Claude-Code-Context-Index)）：
> - **（一）请求结构全解** ← 本文
> - [（二）Agent Loop 与运行时机制](Claude-Code-Context-2)
> - [（三）上下文压缩（Context Compaction）](Claude-Code-Context-3)
> - [（四）Skills 技能系统](Claude-Code-Context-4)
> - [（五）Memory 记忆系统](Claude-Code-Context-5)
> - [（六）Task 任务与后台通知](Claude-Code-Context-6)
> - [（七）Plan Mode 与用户确认](Claude-Code-Context-7)
> - [（八）MCP 集成](Claude-Code-Context-8)
> - [（九）Agent 子代理](Claude-Code-Context-9)

---

## 一句话总结

Claude Code 不是「发一条消息、收一条回复」的聊天。它是一个 **Agent Loop**（智能体循环）：每轮把完整上下文（`system` + `tools` + 历史 `messages`）发给模型，模型决定是调用工具继续干活，还是回复用户停下来。

本篇拆的是「完整上下文」长什么样。

在 claude-tap Viewer 里，一次长会话的主循环几乎全是 `POST /v1/messages?beta=true`，模型栏显示 `opus-5`；穿插其中的是 `POST /v1/messages/count_tokens?beta=true`（上下文计量，详见 [（三）](Claude-Code-Context-3)）。

![Viewer 侧栏：opus-5 主循环与 count_tokens](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/viewer-turn-list-opus5.png)

![Viewer 顶部：累计 token 与 cache 命中](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/viewer-header-stats-opus5.png)

> ⚠️ 上图顶栏的 **token / cache / 成本**数字来自响应 `usage`，而本条 trace 的 `usage` 被中间网关改写过。看结构可以，别拿这几个数字算钱。`Turns` 和 `Time` 是 claude-tap 自己数的，可信。

---

## 1. 请求概览

主循环请求的骨架——这几个字段**每一次主循环请求都完整出现，取值也完全相同**：

```
POST /v1/messages?beta=true

{
  "model": "claude-opus-5",
  "max_tokens": 64000,
  "stream": true,
  "thinking": { "type": "adaptive" },
  "output_config": { "effort": "high" },
  "context_management": {
    "edits": [{ "type": "clear_thinking_20251015", "keep": "all" }]
  },
  "metadata": { "user_id": "{\"device_id\":\"...\",\"account_uuid\":\"\",\"session_id\":\"...\"}" },
  "system": [ ... ],       // 3 个 text block
  "tools": [ ... ],        // 内置工具 + 可选 MCP 工具
  "messages": [ ... ]      // 对话历史，每轮递增
}
```

核心字段按变化频率分成三类：

| 类别 | 字段 | 变化频率 | 说明 |
|------|------|----------|------|
| **静态上下文** | `system` | 会话内不变 | 身份 + 行为规则 + 会话开始时的环境快照 |
| **静态上下文** | `tools` | 会话内不变 | 内置工具定义；若配置了 MCP，再追加 `mcp__<server>__<tool>` |
| **动态上下文** | `messages` | 每轮追加 | 对话历史（文字、图片、tool_use、tool_result、客户端注入的 reminder） |
| **控制参数** | `max_tokens` / `stream` / `thinking` / `output_config` / `context_management` | 固定 | 生成、推理与历史裁剪配置 |
| **标识** | `metadata.user_id` | 会话内固定 | 内嵌 JSON 串，含 `device_id` 与 `session_id`；`account_uuid` 为空串 |

`metadata.user_id` 里的 `session_id` 和 Claude Code 本地 transcript 的文件名是同一个 UUID——这是把 HTTP 抓包和本地会话记录对上号的锚点。

`output_config.effort` 是配合 `effort-2025-11-24` beta 的推理力度档位。本例会话全程为 `"high"`。

请求头里的 `anthropic-beta`（按逗号分隔，**主循环每一次请求都是这 10 项、顺序也一致**）：

```
claude-code-20250219
interleaved-thinking-2025-05-14
redact-thinking-2026-02-12
thinking-token-count-2026-05-13
context-management-2025-06-27
prompt-caching-scope-2026-01-05
mid-conversation-system-2026-04-07
advisor-tool-2026-03-01
effort-2025-11-24
fallback-credit-2026-06-01
```

同一次会话里还会打到另一条路径：

| 路径 | 作用 | beta 头 |
|------|------|---------|
| `/v1/messages?beta=true` | 主 Agent Loop | 上面 10 项 |
| `/v1/messages/count_tokens?beta=true` | 估算当前上下文体积，服务压缩决策 | 只留 4 项：`claude-code-20250219`、`interleaved-thinking-2025-05-14`、`context-management-2025-06-27`、`token-counting-2024-11-01` |

`count_tokens` 的请求体也是另一套形状：**只有 `model` / `messages` / `tools` 三个 key**，没有 `system`、没有 `stream`、没有 `thinking`、没有 `metadata`，`tools` 是空数组，`messages` 只有一条 user。它是纯计量调用，不是精简版对话。

![侧栏中的 count_tokens 行：HTTP 404 也是一次真实观测](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/count-tokens-turn.png)

> 本例链路上 `count_tokens` **全部返回 404**（网关未实现该端点，响应体是 `Invalid URL (POST /v1/messages/count_tokens)`）。CLI 照常继续，压缩照常触发——说明这是一次 **best-effort 预检**，失败不阻塞主循环。这一点在直连官方端点时应当返回 200；本文只能确认「失败不影响主流程」这半边。

下面按 `system` → `tools` → `messages` → `response` 拆开，最后补上主循环之外的旁路子请求（§6）与整体体积（§7）。

---

## 2. System Prompt（3 个 block）

`system` 是数组，每个元素是一个 text block，可以独立标记缓存策略。三个 block 的长度在**本例每一次主循环请求上都完全一致**：

| Block | 内容 | 长度 | `cache_control` |
|-------|------|------|-----------------|
| 0 | 计费元数据 | 70 chars | 无（不缓存） |
| 1 | 身份声明 | 57 chars | `{"type":"ephemeral"}` |
| 2 | 行为规则（主体） | 9,943 chars | `{"type":"ephemeral"}` |

整个 `system` 数组序列化后约 **10.1 KB**。

Block 0 之所以不打缓存断点，是因为它是**唯一会变的那一块**：CLI 热更新时版本尾号会跳。把它放在数组最前面且不缓存，后两块的缓存断点就不受版本号变动影响——这是一个把易变字段隔离在缓存前缀之外的设计。

**Block 0 — 计费头**：

```
x-anthropic-billing-header: cc_version=2.1.233.73d; cc_entrypoint=cli;
```

本例会话跨了两天，其间 CLI 自我热更新过一次，尾号从 `.73d` 切到 `.8f7`，切换点在同一条会话中间（一次压缩之后的下一轮），主版本 `2.1.233` 不变。所以这个字段是**会话内可变**的少数例外，值得单独说明：分析长会话时不要假设它恒定。

> 另有一个 `.40a` 尾号只出现在旁路子请求（WebSearch 的独立调用）上，与主循环交错但从不混入。见 §6。

**Block 1 — 身份声明**（一句话，缓存）：

```
You are Claude Code, Anthropic's official CLI for Claude.
```

![身份声明 block](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/system-block-identity.png)

**Block 2 — 行为规则**。这是 Claude Code 的运行时说明书。开头是一段不带标题的前言（542 chars），先给角色定位，再给一条安全边界：

```
You are an interactive agent that helps users with software engineering tasks.

IMPORTANT: Assist with authorized security testing, defensive security, CTF
challenges, and educational contexts. Refuse requests for destructive
techniques, DoS attacks, mass targeting, supply chain compromise, or detection
evasion for malicious purposes. Dual-use security tools (C2 frameworks,
credential testing, exploit development) require clear authorization context:
pentesting engagements, CTF competitions, security research, or defensive use
cases.
```

值得注意的是这条安全规则的写法：它不是「拒绝所有安全相关请求」，而是**按授权上下文分流**——同一个能力（写 exploit、测凭据）在渗透测试 / CTF / 防御研究的语境里放行，在无授权语境里拒绝。判定责任交给模型的上下文理解，而不是关键词黑名单。

前言之后是 7 个一级标题章节，末尾附 `gitStatus`：

| 章节 | 内容概要 |
|------|----------|
| `# Harness` | 终端里怎么展示 Markdown、权限被拒时不要原样重试、独立工具调用可并行、代码引用写成 `file_path:line_number` |
| `# Session-specific guidance` | 需要用户自己跑交互命令时建议 `! <command>`；用户输入 `/<skill-name>` 时走 `Skill` 工具 |
| `# Memory` | 按「一条事实一个文件」写入项目 memory 目录，并在 `MEMORY.md` 里留一行索引（详见 [（五）](Claude-Code-Context-5)） |
| `# Environment` | 工作目录、是否 git 仓库、平台、shell、当前模型 ID、知识截止日期 |
| `# Context management` | 对话变长时会摘要，不必提前收尾（详见 [（三）](Claude-Code-Context-3)） |
| `# Delivering work` | 按用户请求的范围交付，不要悄悄缩小或扩大；不确定时先做不依赖答案的部分 |
| `# Corrections` | 只在错误会影响用户结论时才纠正；不要把 follow-up 自动当成自己错了 |
| `gitStatus` | 会话开始时的分支 / 脏文件 / 最近 commit **快照**，之后不会自动刷新 |

以下展开公开规则（从 system prompt 原文提取，路径已改成占位符）。

### 2.1 `# Harness` — 宿主怎么跑

- 工具调用之外的文本，会按 GitHub Flavored Markdown 显示在终端里。
- 工具跑在用户选的权限模式后面；一次拒绝表示用户不同意，应改方案，不要原样再发。
- 系统可能在对话中途插入 reminder 或改规则。这些是系统控制的，不是 function result。Hooks 截获工具调用时，把 hook 输出当作用户反馈。
- 能用专用文件 / 搜索工具时，不要改用 shell。互相独立的工具调用可以在同一轮并行。
- 引用代码写成 `file_path:line_number`，终端里可点击。
- 难逆转或对外发布的动作，先确认再做。往外部服务发内容等于发表。删除或覆盖前先看目标。测试失败就如实说。

### 2.2 `# Session-specific guidance`

- 需要用户自己跑交互登录（例如 `gcloud auth login`）时，建议他们在提示符里输入 `! <command>`，输出会回到当前会话。
- 用户输入 `/<skill-name>` 时，用 `Skill` 工具调用；只使用当前列出的、用户可调用的 skill，不要猜名字。

### 2.3 `# Memory`

记忆目录在会话开始时已经存在，直接用 `Write` 落盘，不要先 `mkdir`。每个记忆一个文件，带 frontmatter：

```markdown
---
name: <short-kebab-case-slug>
description: <one-line summary, used to decide relevance during recall>
metadata:
  type: user | feedback | project | reference
---

<the fact>
```

写完后在 `MEMORY.md` 加一行指针。`MEMORY.md` 是每轮会进上下文的索引，不要把记忆正文堆进去。仓库已经记录的东西（代码结构、git 历史、`CLAUDE.md`）不要再存一份。

路径形态：

```
~/.claude/projects/<project-slug>/memory/
```

### 2.4 `# Environment` — 动态环境段

每次会话开始时客户端注入（示意，已去掉本机路径）：

```
- Primary working directory: /path/to/project
- Is a git repository: true
- Platform: darwin
- Shell: zsh
- OS Version: Darwin 25.6.0
- You are powered by the model named Opus 5. The exact model ID is claude-opus-5.
- Assistant knowledge cutoff is May 2026.
- The most recent Claude models are the Claude 5 family and Haiku 4.5.
```

模型靠这段选择命令语法和路径格式。同一段还会写明 Claude Code 的产品形态（CLI、桌面、Web、IDE 插件）以及 `/fast` 的含义：加速输出，不降级到更小模型。

### 2.5 `# Delivering work` 与 `# Corrections`

`# Delivering work` 要求按用户实际请求交付：不要猜测「用户真正想要的是另一件事」然后改题；常规判断自己做，只有不同读法会导致完全不同产物时才停下来问。

`# Corrections` 要求克制：用户追问不等于你错了；不影响用户结论的笔误直接改掉继续，不必道歉或复盘。这条不约束 thinking block。

另外两句硬约束写在规则正文末尾，不单独成章：

```
Do not call the AgentTool unless the user requested it
Do not use workflows or deep-research unless the user requested it
```

对应工具是 `Agent` 和 `Workflow`。

### 2.6 `gitStatus` 快照

system 末尾会附带会话开始时的 `git status` 文本：当前分支、主分支名、git user、未跟踪文件、最近几条 commit。注释写明：

```
This is the git status at the start of the conversation.
Note that this status is a snapshot in time, and will not update during the conversation.
```

之后工作区变了，这段不会自动刷新；要看最新状态得再跑 `git status`。

### 2.7 Git 协议（嵌在 Bash 工具描述里）

Commit / PR 的操作纪律**不在 system 主体**，而在 `Bash` 工具 `description` 里的一个 `# Git` 小节。模型只有准备调用 Bash 时才会读到。整个 Bash description 只有 1,353 chars，其中 `# Git` 小节占了近一半：

- 交互 flag（`-i`，例如 `git rebase -i`、`git add -i`）不受支持
- GitHub 操作走 `gh` CLI
- 用户没要求就不要 commit / push；若在默认分支上，先开新分支
- commit message 末尾：`Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>`
- PR body 末尾：`🤖 Generated with [Claude Code](https://claude.com/claude-code)`

这个放置方式本身是个设计取舍：Git 纪律只在模型真要跑 shell 时才占据注意力，代价是它和 system 主体的规则不在同一处，读 system prompt 读不出完整行为约束。

### 2.8 不在 `system` 里的东西

下面这些**不会**写进 `system` 数组，而是每轮由客户端塞进 `messages`：

| 内容 | 注入位置 | 详见 |
|------|----------|------|
| 可用 Skill 列表 | 首条 user 消息的 `<system-reminder>` | [（四）](Claude-Code-Context-4) |
| `CLAUDE.md` 全文 | 同一条 reminder 里的 `# claudeMd` | 本文 §4.4 |
| 可用 Agent 类型 | user / system 消息里的 agent-types 列表 | [（九）](Claude-Code-Context-9) |
| 日期变更 | `<system-reminder>` | 本文 §4.4 |
| 后台任务完成 | `<task-notification>` | [（六）](Claude-Code-Context-6) |

---

## 3. Tools（内置 29 个）

每个工具由 `name` + `description` + `input_schema`（JSON Schema）组成。模型根据 description 决定何时调用。

**关键设计**：不少行为规则不在 system 里，而在工具 description 里。Git 工作流就是例子。

内置工具 **29 个**，名字与顺序在本例每一次主循环请求上完全一致。若本机配置了 MCP，`tools` 数组会在这 29 个之后再追加 `mcp__<server>__<tool>`；**MCP 工具的个数完全取决于本机配置，不是产品特征**。本文不列举任何具体 MCP server。命名与往返见 [（八）](Claude-Code-Context-8)。

下表的 description 字节数是**逐请求比对确认一致**的精确值，不是估算：

| 工具 | description | 必需参数 | 作用 |
|------|-------------|----------|------|
| `Agent` | 1,811 | `description`, `prompt` | 拉起子代理；`subagent_type: "fork"` 会继承当前对话 |
| `Artifact` | 8,746 | 无（按 action） | 把 HTML/Markdown 发布成 claude.ai Artifact |
| `AskUserQuestion` | 1,786 | `questions` | 真正需要用户做选择时提问 |
| `Bash` | 1,353 | `command` | 跑 shell；`run_in_background` 做一次性后台任务 |
| `CronCreate` / `CronDelete` / `CronList` | 2,595 / 100 / 60 | cron 表达式或 job id | 会话内定时唤醒，不落盘 |
| `DesignSync` | 3,724 | `method` | 与 claude.ai/design 的 design-system 项目同步 |
| `Edit` | 360 | `file_path`, `old_string`, `new_string` | 精确替换；必须先 Read |
| `EndConversation` | 4,500 | 无 | 仅用于持续辱骂或用户明确要求演示 |
| `EnterPlanMode` / `ExitPlanMode` | 4,011 / 1,849 | 无 | 进入 / 退出 Plan Mode，见 [（七）](Claude-Code-Context-7) |
| `EnterWorktree` / `ExitWorktree` | 3,220 / 1,923 | exit 时要 `action` | 会话切到隔离 git worktree |
| `ListAgents` | 749 | 无 | 列出可 `SendMessage` 的对象 |
| `Monitor` | 6,132 | `description`, `timeout_ms`, `persistent` | 持续监听 stdout 或 WebSocket |
| `NotebookEdit` | 619 | `notebook_path`, `new_source` | 改 Jupyter 单个 cell |
| `PushNotification` | 1,362 | `message`, `status` | 桌面 / 手机推送，终端前台时会跳过 |
| `Read` | 790 | `file_path` | 读文件 / 图 / PDF / notebook |
| `ReportFindings` | 574 | `findings` | 按宿主 UI 要求上报 code-review 发现 |
| `ScheduleWakeup` | 3,396 | 无 | `/loop` 动态模式下的自调度 |
| `SendMessage` | 2,401 | `to`, `message` | 给子代理或其他会话发消息 |
| `Skill` | 1,417 | `skill` | 加载 skill 说明书，见 [（四）](Claude-Code-Context-4) |
| `TaskOutput` | 1,049 | `task_id`, `block`, `timeout` | **已标记 DEPRECATED**：后台任务完成会走 `<task-notification>` |
| `TaskStop` | 378 | 无 | 停后台任务 / 子代理 |
| `WebFetch` | 374 | `url`, `prompt` | 抓 URL 转 markdown，再用小模型回答 `prompt` |
| `WebSearch` | 309 | `query` | 网页搜索 |
| `Workflow` | 19,290 | 无 | 多 agent 编排脚本；**必须用户明确要求**才调用 |
| `Write` | 240 | `file_path`, `content` | 新建或整文件覆盖；已有文件必须先 Read |

29 个 description 加起来 **73.4 KB**——比 system 主体（9,943 chars）大了 7 倍多。**Claude Code 的行为说明书主要写在工具里，不在 system 里**，这是读它设计时最容易看反的一点。其中 `Workflow` 一家就占 19.3 KB（26%），`Artifact` 8.7 KB，`Monitor` 6.1 KB；`Edit` / `Write` 这类高频工具反而最短（360 / 240）。篇幅不按调用频率分配，而按**误用代价**分配：Edit 用错只是报错重试，Workflow 用错要烧掉几十个子代理的 token。

当前内置集里**没有**独立的 `Glob` / `Grep` / `TaskCreate` / `TaskUpdate` / `TaskList` / `TaskGet`。文件搜索走 `Read` + `Bash`（或子代理）；任务跟踪走 `Monitor` / `Cron*` / `ScheduleWakeup` / `<task-notification>`。

### 3.1 文件操作

#### Read

| 属性 | 值 |
|------|-----|
| description | 790 chars |
| 参数 | `file_path`（必需）、`offset`、`limit`、`pages` |
| 能力 | 读文件、图片、PDF、Jupyter Notebook |

- 必须用绝对路径
- 默认最多 2000 行；大文件指定 `offset` / `limit`
- PDF 用 `pages`（如 `"1-5"`，单次最多 20 页）
- 输出是 `cat -n` 带行号
- 刚 Edit / Write 过的文件不要再 Read 一遍做「确认」——失败时工具自己会报错

#### Edit

| 属性 | 值 |
|------|-----|
| description | 360 chars |
| 参数 | `file_path`、`old_string`、`new_string`（均必需）、`replace_all` |

- **必须先 Read 再 Edit**
- `old_string` 必须唯一，否则失败
- 匹配时去掉 Read 输出里的行号前缀

#### Write

| 属性 | 值 |
|------|-----|
| description | 240 chars |
| 参数 | `file_path`、`content`（均必需） |

覆盖已有、且本轮还没 Read 过的文件会失败。局部改动用 Edit。

#### NotebookEdit

编辑 `.ipynb` 的单个 cell。`edit_mode` 默认 `replace`，也可 `insert` / `delete`。同样必须先 Read。

### 3.2 命令与后台

#### Bash

| 属性 | 值 |
|------|-----|
| description | 1,353 chars（含 `# Git` 小节） |
| 参数 | `command`（必需）、`timeout`、`description`、`run_in_background`、`dangerouslyDisableSandbox` |

- 工作目录在多次调用间保留；环境变量 / 函数不保留
- 不要用 `cat` / `head` / `tail` / `sed` / `awk` / `echo` 代替 Read / Edit / Write
- `timeout` 单位毫秒，默认 120000，最大 600000
- `run_in_background=true`：命令脱离前台，退出时再唤醒模型。前台 `sleep` 会被堵住
- 持续观察用 `Monitor`，不要用 Bash 空转等待

#### Monitor

| 属性 | 值 |
|------|-----|
| description | 6,132 chars |
| 参数 | `description`、`timeout_ms`、`persistent`（均必需）；`command` 或 `ws` |

- 一次性「等某个条件成立」→ Bash + `run_in_background` + `until`
- 持续「每出现一行就通知」→ Monitor（`tail -f`、`inotifywait`，或 `ws`）
- 管道必须按行刷新：`grep --line-buffered`
- 过滤器必须覆盖失败态，不能只 grep 成功关键词
- `persistent: true` 看到会话结束或 `TaskStop`

### 3.3 多 Agent 与编排

#### Agent

| 属性 | 值 |
|------|-----|
| description | 1,811 chars |
| 参数 | `description`、`prompt`（必需）；`subagent_type`、`model`、`isolation` |

- 可用类型写在对话里的 `<system-reminder>` / agent-types 列表，不写在 system 主体
- `subagent_type: "fork"` 继承当前对话，且忽略 `model` 覆盖
- 其他类型（或省略）从空白上下文起步，默认 general-purpose
- `isolation: "worktree"` 给子代理独立 git worktree
- 子代理在后台跑，完成时用通知回来；不要编造还没返回的结果
- 继续已有子代理用 `SendMessage`，不要再 `Agent` 一次（fork 除外）

公开可见的常见类型包括 `general-purpose`、`Explore`、`Plan`、`claude-code-guide`。完整子循环见 [（九）](Claude-Code-Context-9)。

#### Workflow

description 最长的内置工具（19,290 chars，占 29 个工具总篇幅的 26%）。它跑一段编排脚本（`agent()` / `pipeline()` / `parallel()`），在后台扇出多个子代理。

硬规则：只有用户明确要求多 agent 编排时才能调用。例如用户写了 `ultracode`、直接说「run a workflow / fan out agents」，或某个 skill 的说明书要求调用 `Workflow`。仅仅「这件事很适合并行」不够。

### 3.4 Plan 与 Worktree

`EnterPlanMode` 在非平凡实现任务前征求方案；`ExitPlanMode` 在计划文件写完后请用户批准。细节见 [（七）](Claude-Code-Context-7)。

`EnterWorktree` / `ExitWorktree` 只在用户或项目指令明确提到 worktree 时使用。新 worktree 建在 `.claude/worktrees/`。

### 3.5 网络与 Skill

| 工具 | 要点 |
|------|------|
| `WebFetch` | 要 `url` + `prompt`；私有 / 需登录的 URL 会失败；缓存 15 分钟 |
| `WebSearch` | 返回标题 + URL；可用 `allowed_domains` / `blocked_domains` |
| `Skill` | `skill` 必须是当前列表里的名字，不要加前导 `/`；插件 skill 写成 `plugin:skill` |

Skill 列表本身每轮由客户端注入，见 [（四）](Claude-Code-Context-4)。

### 3.6 调度与通知

| 工具 | 要点 |
|------|------|
| `CronCreate` | 5 段 cron，用户本地时区；`recurring: false` 为一次性；只活在当前 REPL，退出即丢；循环任务 7 天后到期 |
| `ScheduleWakeup` | `/loop` 动态模式用；选 delay 时要避开 prompt-cache 的 300s 断点 |
| `PushNotification` | 消息不超过 200 字符；用户正盯着终端时工具会跳过 |

---

## 4. Messages（对话历史）

`messages` 是完整历史，每轮原样重传。角色有三种：`user` / `assistant` / `system`。

**第三种角色值得单独强调**：Messages API 传统上只有 user / assistant 两种，`system` 是靠 `mid-conversation-system-2026-04-07` beta 开出来的**对话中途系统消息**。它出现在历史中间（不是顶层 `system` 字段），用来投递运行时通知。写 Claude Code trace 解析器时，**只判断 user/assistant 的代码会在这里漏数据**。协议层细节见 [（二）§1](Claude-Code-Context-2)。

### 4.1 四种 content

| 类型 | 出现在 | 作用 |
|------|--------|------|
| `text` | user / assistant / system | 普通文字，也包括客户端注入的 `<system-reminder>` |
| `image` | user | 用户或 Read 带上的图，base64 内联 |
| `tool_use` | assistant | 模型要调用的工具 |
| `tool_result` | user | 上一次 tool_use 的执行结果 |

一条 user 消息的 content 经常是数组：前面几块是 reminder，最后一块才是用户原话。

> **一个反直觉之处**：所有客户端注入的内容——skill 列表、`CLAUDE.md`、日期变更、后台任务通知——在协议层面都长成 `role: "user"`。也就是说，「这句话是不是人打的」在报文里**读不出来，只能靠内容形态推断**。做 trace 分析时不要把 user 消息等同于用户输入。

### 4.2 历史怎么涨

主循环每走一轮，就追加：

1. assistant：`thinking`? + `text`? + 0..N 个 `tool_use`
2. user：对应的 `tool_result`（并行调用打包在同一条 user 消息里）

用户新说一句话，再追加一条 user。所以 `messages` 只增不减，直到 [（三）](Claude-Code-Context-3) 的 compaction 把前缀收成 Summary。

### 4.3 图片

图片以 `type: "image"` 内联进 messages，后面的每一轮都会再带上。这是 Prompt Cache 有用的原因之一：图在历史前部，属于相对稳定的前缀。

客户端还会在图前后加文字标记（例如 `[Image #N]`）和本地缓存路径，方便模型用文字指认某一张图。

### 4.4 客户端注入的 `<system-reminder>`

`<system-reminder>` 不是用户打的，也不是模型生成的，而是 **Claude Code 在组请求时插入的系统指令**。

常见类型：

| 类型 | 典型位置 | 内容 |
|------|----------|------|
| Skills 列表 | 当前 user 消息前部 | 「以下 skill 可用，用 Skill 工具调用」+ 一句话描述 |
| `# claudeMd` | 首条 user 或当前 user 前部 | 用户级 / 项目级 `CLAUDE.md` 全文 |
| Agent 类型 | user 或 system 消息 | `Available agent types for the Agent tool:` |
| 日期变更 | user 消息前部 | `The date has changed. Today's date is ...`，并写明不要主动告诉用户 |
| 任务 / 后台通知 | tool_result 末尾或独立 reminder | `<task-notification>` 或任务工具使用提醒 |

**模式一：独立 text block**（插在 user 消息 content 数组头部）

```json
{
  "role": "user",
  "content": [
    { "type": "text", "text": "<system-reminder>\nThe following skills are available...\n</system-reminder>" },
    { "type": "text", "text": "<system-reminder>\nAs you answer the user's questions...\n# claudeMd\n...\n</system-reminder>" },
    { "type": "text", "text": "用户真正说的话" }
  ]
}
```

![Skills 列表注入](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/system-reminder-skills.png)

![上下文注入（`# claudeMd` + 日期）](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/system-reminder-context.png)

#### 4.4.1 CLAUDE.md 指令（`# claudeMd`）

Claude Code 把 CLAUDE.md **inline 进 messages**，不写进 `system`。载体是 `<system-reminder>`，内部用 `# claudeMd` 分段。

识别来源的固定句式：

```text
Contents of {绝对路径} ({标签}):
```

当前能公开核实的两种标签：

| 标签（trace 原文） | 路径 |
|-------------------|------|
| `user's private global instructions` | `~/.claude/CLAUDE.md` |
| `project instructions, checked into the repository` | `{repo}/CLAUDE.md` 或 `{repo}/.claude/CLAUDE.md` |

块头仍写 “Codebase and user instructions”，并且写明这些指令 **OVERRIDE** 默认行为。具体文件正文是用户或仓库自己的内容，本文不引用。

**和 `AGENTS.md` 的关系**（公开仓库里能核对）：

| 路径 | 机制 |
|------|------|
| **引用，非全文** | 项目 `CLAUDE.md` 可以链接 `AGENTS.md`；claudeMd 只 inline CLAUDE.md 本身 |
| **Read 主动读** | 模型在 Plan / 调研阶段自己 `Read` `AGENTS.md` |

`AGENTS.md` **不是** `# claudeMd` 自动加载的第二文件。下面这张图来自公开项目 [WyckoffTradingAgent](https://github.com/YoungCan-Wang/WyckoffTradingAgent) 的 Plan 阶段：模型自己 Read 了 `AGENTS.md`。

![Plan 阶段 Read AGENTS.md（TUI）](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-plan-read-agents.png)

压缩之后，项目指令注入仍在。compaction 换的是对话历史，不是把 `# claudeMd` 卸掉。见 [（三）](Claude-Code-Context-3)。

**日期变更**（跨自然日后，新 user 消息前注入）：

![日期变更](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/system-reminder-date.png)

#### 模式二：追加到 tool_result 末尾

```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_...",
  "content": "(Bash completed with no output)\n\n<system-reminder>\n...\n</system-reminder>"
}
```

这是软性引导：趁模型在读工具结果时塞一句。早期 trace 里常见「任务工具最近没用」这类 nudge：

![Task 提醒](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/system-reminder-task.png)

后台任务完成则用双重包裹，防止模型把系统事件当成用户确认：

![后台任务通知](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/system-reminder-background.png)

### 4.5 其他标签

| 标签 | 来源 | 作用 |
|------|------|------|
| `<session>` | 部分首条用户消息 | 把用户输入和 reminder 分开 |
| `<tool_use_error>` | tool_result | 取消、超时等工具错误 |
| `<task-notification>` | 后台任务完成 | `task-id` + 输出路径 + status + summary |
| `[Request interrupted by user for tool use]` | 用户中途打断 | 本轮工具没跑完 |

---

## 5. Response 结构

### 5.1 顶层字段

```json
{
  "id": "msg_...",
  "type": "message",
  "role": "assistant",
  "model": "claude-opus-5",
  "stop_reason": "end_turn",
  "content": [ /* thinking / text / tool_use */ ],
  "usage": { /* token 统计 */ }
}
```

| 字段 | 说明 |
|------|------|
| `stop_reason` | `"tool_use"` = 先跑工具再继续；`"end_turn"` = 本轮对用户说完了 |
| `model` | 回显实际应答模型，当前主循环为 `claude-opus-5` |

### 5.2 Content Blocks

#### thinking

内部推理，终端默认不展示。当前请求侧配置是自适应，而不是固定 budget：

```json
"thinking": { "type": "adaptive" }
```

相关 beta：

- `interleaved-thinking-2025-05-14`：thinking 可以夹在 tool_use 之间
- `redact-thinking-2026-02-12`：对终端用户隐藏 thinking
- `thinking-token-count-2026-05-13`：单独统计 thinking token

回传到下一轮 messages 时，thinking 带加密签名，证明没被客户端改过：

```json
{
  "type": "thinking",
  "thinking": "The user is asking about...",
  "signature": "EroKClsIDhABGAIqQNR0rYazZcB8b7..."
}
```

历史保留由 `context_management` 控制：

```json
{ "context_management": { "edits": [{ "type": "clear_thinking_20251015", "keep": "all" }] } }
```

`keep` 还可以是 `"last"` 或 `"none"`，用来在上下文变长时丢掉旧 thinking。

#### text

用户在终端里看到的输出。常常出现在 tool_use **之前**：先说要做什么，再调用工具。

#### tool_use

```json
{
  "type": "tool_use",
  "id": "toolu_...",
  "name": "Bash",
  "input": {
    "command": "gh pr view 436 --json number,title,state",
    "description": "View PR 436 details"
  }
}
```

下一轮用同一条 user 消息里的多个 `tool_result` 按 `tool_use_id` 回传。`is_error: true` 表示失败或取消。

### 5.3 Usage

![单轮 usage：input / output / cache read / cache create](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/request-usage-tokens.png)

本例第一轮响应的 `usage` 原文：

```json
{
  "input_tokens": 57847,
  "output_tokens": 692,
  "cache_read_input_tokens": 0,
  "cache_creation_input_tokens": 35115,
  "credit_unit": "credit",
  "credit_unit_plural": "credits",
  "credit_usage": 1.6453889276948592
}
```

官方语义下四个 token 字段的含义：

| 字段 | 含义 | 计价 |
|------|------|------|
| `input_tokens` | 既没命中缓存、也没写入缓存的那部分 input | 100% |
| `cache_read_input_tokens` | 从 prompt cache 读出的前缀 | 10% |
| `cache_creation_input_tokens` | 本轮新写入 cache 的前缀 | 125% |
| `output_tokens` | 模型生成（thinking + text + tool_use） | output 价 |

**关键点：前三者是互斥切分，加起来等于总 input**，不是「总量 + 其中命中了多少」。分层计价的展开见 [（二）§2](Claude-Code-Context-2)。

> ⚠️ **本例的 `usage` 数字对不上这个语义。** 第一轮三项加起来是 92,962，但请求实际 input 只有约 5.8 万 token；`credit_unit` / `credit_usage` 也不是官方 Messages API 的字段。原因是这条 trace 经过第三方网关（响应头带 `x-new-api-version`、`x-oneapi-request-id`），网关按自己的口径重填了 `usage`：`input_tokens` 填的是**总 input**，`cache_read` 又被额外加了一遍。
>
> 所以：**`usage` 的字段名与结构可信，数值不可信。** 本文所有体积结论都取自**请求侧**（system / tools / messages 的实际字节数），不依赖 `usage`。如果你要复现成本分析，需要直连官方端点重新抓一次。

---

## 6. 旁路子请求

前面五节讲的都是**主循环**——那条 messages 只增不减、带完整 system 与 142 个工具的请求。同一条链路上还有另一类 `POST /v1/messages`，形状和主循环完全不同：

| 特征 | 主循环 | 旁路子请求 |
|------|--------|-----------|
| `tools` | 142（29 内置 + 113 MCP） | 1（`web_search`，description 为空） |
| `messages` | 每轮递增 | 恒为 1 条 |
| `system` block 长度 | 70 / 57 / 9,943 | 70 / 57 / **57** |
| `system` block 2 内容 | 完整行为规则 | `You are an assistant for performing a web search tool use` |
| `cache_control` | block 1、2 打 `ephemeral` | **三块全不打** |
| `thinking` | `{"type":"adaptive"}` | `{"type":"disabled"}` |
| `cc_version` 尾号 | `.73d` → `.8f7` | `.40a` |

这是 WebSearch 的独立执行调用：换一个极简 system、关掉 thinking、不打缓存（一次性调用，缓存无收益）。它和主循环在时间上交错，但**从不混入主循环的 messages**——`cc_version` 尾号的分布可以严格区分两者，本例中 `.40a` 与旁路调用**一一对应，零交错**。

值得注意的是**旁路调用的次数与会话长度无关**：它只在模型真的调 WebSearch 时才发生，跟会话跑了多久没关系。所以不要拿「一条长会话里有几次旁路调用」推断任何产品行为。子请求的完整分类见 [（二）§4](Claude-Code-Context-2)。

---

## 7. 体积全景

把一次主循环请求按 JSON 序列化后逐段量一遍：

```
请求总负载
├── system:    10.1 KB   —— 3 个 block（70 + 57 + 9,943 chars），会话内恒定
├── tools:    106.3 KB   —— 内置 29 个（description 合计 73.4 KB + schema）
│   └── + MCP:  本例另有 84.9 KB，完全取决于本机配置
└── messages:  只增不减 —— 本例最短 22 KB、中位数约 160 KB、压缩触发前峰值 5.0 MB
```

三个量级差得很开，值得记住的比例是：

- **静态前缀（system + 内置 tools）约 116 KB，每一轮都原样重传。** 这就是 Prompt Cache 存在的全部理由——没有它，一条几百轮的会话要把这 116 KB 按全价买几百遍。
- **MCP 是成本放大器。** 本例挂了一个 MCP server（113 个工具），凭空给每一轮加了 84.9 KB 静态前缀，比 29 个内置工具的 description 总量还多。挂 MCP 前值得先算一下这笔固定开销。
- **messages 才是真正会爆的部分。** 从 22 KB 涨到 5 MB 是两个数量级，也是 [（三）](Claude-Code-Context-3) 里压缩机制存在的原因。

顺带一个反直觉的结论：**行为规则的篇幅，system 主体（9,943 chars）只占 tools description（73.4 KB）的 1/7**。想搞清楚 Claude Code 为什么这么干活，读工具描述比读 system prompt 收获更大。

---

## 8. 证据分级

三档：**✅ 报文实锤** = 请求 / 响应原文直接可读，且在本例每一次请求上比对一致；**⚠️ 结构推断** = 报文支持但需要一步推理；**❓ 未知** = 本条 trace 无法判定。

### ✅ 报文实锤

| 结论 | 来源 |
|------|------|
| 主循环是 `POST /v1/messages?beta=true`，模型为 `claude-opus-5` | 请求 path + body |
| `system` 是 3 个 block，长度 70 / 57 / 9,943 chars，共约 10.1 KB | 请求体逐条比对 |
| block 0（计费头）不打 `cache_control`，block 1、2 打 `ephemeral` | 请求体 |
| 规则主体为一段前言 + 7 章（Harness / Session-specific guidance / Memory / Environment / Context management / Delivering work / Corrections）+ `gitStatus` | block 2 原文 |
| 内置工具 29 个；无独立 Glob / Grep / TaskCreate | tools 数组 |
| 29 个 description 合计 73.4 KB，`Workflow` 一家 19,290 chars | tools 数组 |
| Git 纪律写在 `Bash` description 的 `# Git` 小节里，不在 system | Bash description 原文 |
| `max_tokens: 64000`、`thinking: {"type":"adaptive"}`、`output_config: {"effort":"high"}`、`context_management` 带 `clear_thinking_20251015` | 请求体 |
| `anthropic-beta` 为固定 10 项，主循环每次一致 | 请求头 |
| `count_tokens` 请求体只有 `model`/`messages`/`tools`，beta 头换成另 4 项 | 请求体 + 请求头 |
| `metadata.user_id` 内嵌 `device_id` 与 `session_id`，`account_uuid` 为空串 | 请求体 |
| messages 里存在第三种角色 `role: "system"` | messages |
| Skill / `# claudeMd` / 日期变更走 messages 里的 `<system-reminder>` | messages |
| `# claudeMd` 可同时带 user-global 与 project 两段，靠 `Contents of ... (标签)` 区分 | reminder 原文标签 |
| 响应是 thinking / text / tool_use，thinking 回传带 `signature` | 响应与下一轮 messages |
| `stop_reason=tool_use` 驱动继续 loop | 响应体 |
| WebSearch 旁路子请求用极简 system（block 2 只 57 chars）、`thinking: disabled`、不打缓存 | 请求体 |
| 本例 `usage` 被网关改写：三项相加远超实际 input，且带非官方的 `credit_usage` | 响应体 + 响应头 |

### ⚠️ 结构推断

| 结论 | 推理依据 | 缺口 |
|------|----------|------|
| `cc_version` 尾号可用于区分主循环与旁路调用 | `.40a` 与旁路调用一一对应、零交错 | 只在本条 trace 上验证过 |
| `count_tokens` 是 best-effort 预检，失败不阻塞 | 本例全部 404，CLI 照常继续、压缩照常触发 | 未见 200 响应的对照 |
| `AGENTS.md` 不经 claudeMd 自动注入，靠模型自己 Read | 公开仓库 Plan 阶段的 TUI 录屏 | 未穷举所有 CLI 版本 |

### ❓ 未知

| 问题 | 为什么答不了 |
|------|-------------|
| 这 10 项 beta 是否每个账号 / 每个版本都一样 | 只有单一账号、单一 CLI 版本的样本 |
| `usage` 的真实取值与成本 | 网关已改写，需直连官方端点重抓 |
| `count_tokens` 正常返回时的响应体形状 | 本链路该端点未实现 |
| MCP 工具个数与名字 | 完全取决于本机配置，不是产品特征 |

---

## 下一篇 / 系列索引

[工作机制（二）：Agent Loop 与运行时机制](Claude-Code-Context-2) 覆盖 stop_reason 循环、Prompt Cache、Extended Thinking 与完整生命周期。

[工作机制（三）：上下文压缩](Claude-Code-Context-3)——messages 骤降、Summary 块与 `count_tokens` 辅助调用。

- [系列索引](Claude-Code-Context-Index)
