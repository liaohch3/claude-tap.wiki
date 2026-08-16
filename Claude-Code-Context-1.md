# Claude Code 工作机制（一）：请求结构全解

> 本文拆解 Claude Code 每次调用 Anthropic Messages API 时，请求里每个字段装了什么、响应怎么读。
> 观测对象是 Claude Code CLI（`cc_entrypoint=cli`），模型 ID 为 `claude-opus-5`，计费头里的 `cc_version=2.1.233`。
> 数据来自 [claude-tap](https://github.com/liaohch3/claude-tap) 抓到的真实 HTTP 往返。工具清单只写 **Claude Code 内置工具**；本机私有 MCP、私有 Skill、个人 `CLAUDE.md` 正文不进入本文。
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

---

## 1. 请求概览

主循环请求的骨架：

```
POST /v1/messages?beta=true

{
  "model": "claude-opus-5",
  "max_tokens": 64000,
  "stream": true,
  "thinking": { "type": "adaptive" },
  "context_management": {
    "edits": [{ "type": "clear_thinking_20251015", "keep": "all" }]
  },
  "system": [ ... ],       // 3 个 text block
  "tools": [ ... ],        // 内置工具 + 可选 MCP 工具
  "messages": [ ... ]      // 对话历史，每轮递增
}
```

四个核心字段按变化频率分成两类：

| 类别 | 字段 | 变化频率 | 说明 |
|------|------|----------|------|
| **静态上下文** | `system` | 几乎不变 | 身份 + 行为规则 + 会话开始时的环境快照 |
| **静态上下文** | `tools` | 会话内基本不变 | 内置工具定义；若配置了 MCP，再追加 `mcp__<server>__<tool>` |
| **动态上下文** | `messages` | 每轮追加 | 对话历史（文字、图片、tool_use、tool_result、客户端注入的 reminder） |
| **控制参数** | `max_tokens` / `stream` / `thinking` | 固定 | 生成与推理配置 |

请求头里常见的 `anthropic-beta`（一次观测快照，按逗号分隔）：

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

| 路径 | 作用 |
|------|------|
| `/v1/messages?beta=true` | 主 Agent Loop |
| `/v1/messages/count_tokens?beta=true` | 估算当前上下文体积，服务压缩决策 |

![侧栏中的 count_tokens 行：HTTP 404 也是一次真实观测](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/count-tokens-turn.png)

下面按 `system` → `tools` → `messages` → `response` 拆开。

---

## 2. System Prompt（3 个 block）

`system` 是数组，每个元素是一个 text block，可以独立标记缓存策略：

| Block | 内容 | 大小（一次观测） | 缓存 |
|-------|------|------------------|------|
| 0 | 计费元数据 | 70 chars | 不缓存 |
| 1 | 身份声明 | 57 chars | `ephemeral` |
| 2 | 行为规则（主体） | ~9,900 chars | `ephemeral` |

**Block 0 — 计费头**（不缓存，版本号会随 CLI 更新）：

```
x-anthropic-billing-header: cc_version=2.1.233.73d; cc_entrypoint=cli;
```

**Block 1 — 身份声明**（一句话，缓存）：

```
You are Claude Code, Anthropic's official CLI for Claude.
```

![身份声明 block](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/system-block-identity.png)

**Block 2 — 行为规则**。这是 Claude Code 的运行时说明书，当前章节标题如下：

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

Commit / PR 的操作纪律**不在 system 主体**，而在 `Bash` 的 `description` 里。模型只有准备调用 Bash 时才会读到。当前 Bash 描述比早期版本短得多（约 1.3KB），但仍写明：

- 交互 flag（`-i`，例如 `git rebase -i`）不受支持
- GitHub 操作走 `gh`
- 用户没要求就不要 commit / push；若在默认分支上，先开新分支
- commit message 末尾：`Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>`
- PR body 末尾带 Claude Code 生成标记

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

若本机配置了 MCP，`tools` 数组会在这 29 个之后再追加 `mcp__<server>__<tool>`。命名与往返见 [（八）](Claude-Code-Context-8)。本文不列举任何具体 MCP server。

当前内置工具（按名字排序）：

| 工具 | description 体积 | 必需参数 | 作用 |
|------|------------------|----------|------|
| `Agent` | ~1.8KB | `description`, `prompt` | 拉起子代理；`subagent_type: "fork"` 会继承当前对话 |
| `Artifact` | ~8.7KB | 无（按 action） | 把 HTML/Markdown 发布成 claude.ai Artifact |
| `AskUserQuestion` | ~1.8KB | `questions` | 真正需要用户做选择时提问 |
| `Bash` | ~1.4KB | `command` | 跑 shell；`run_in_background` 做一次性后台任务 |
| `CronCreate` / `CronDelete` / `CronList` | 2.6KB / 100 / 60 | cron 表达式或 job id | 会话内定时唤醒，不落盘 |
| `DesignSync` | ~3.7KB | `method` | 与 claude.ai/design 的 design-system 项目同步 |
| `Edit` | 360 | `file_path`, `old_string`, `new_string` | 精确替换；必须先 Read |
| `EndConversation` | ~4.5KB | 无 | 仅用于持续辱骂或用户明确要求演示 |
| `EnterPlanMode` / `ExitPlanMode` | ~4.0KB / ~1.8KB | 无 | 进入 / 退出 Plan Mode，见 [（七）](Claude-Code-Context-7) |
| `EnterWorktree` / `ExitWorktree` | ~3.2KB / ~1.9KB | exit 时要 `action` | 会话切到隔离 git worktree |
| `ListAgents` | 749 | 无 | 列出可 `SendMessage` 的对象 |
| `Monitor` | ~6.1KB | `description`, `timeout_ms`, `persistent` | 持续监听 stdout 或 WebSocket |
| `NotebookEdit` | 619 | `notebook_path`, `new_source` | 改 Jupyter 单个 cell |
| `PushNotification` | ~1.4KB | `message`, `status` | 桌面 / 手机推送，终端前台时会跳过 |
| `Read` | 790 | `file_path` | 读文件 / 图 / PDF / notebook |
| `ReportFindings` | 574 | `findings` | 按宿主 UI 要求上报 code-review 发现 |
| `ScheduleWakeup` | ~3.4KB | 无 | `/loop` 动态模式下的自调度 |
| `SendMessage` | ~2.4KB | `to`, `message` | 给子代理或其他会话发消息 |
| `Skill` | ~1.4KB | `skill` | 加载 skill 说明书，见 [（四）](Claude-Code-Context-4) |
| `TaskOutput` | ~1.0KB | `task_id`, `block`, `timeout` | **已标记 DEPRECATED**：后台任务完成会走 `<task-notification>` |
| `TaskStop` | 378 | 无 | 停后台任务 / 子代理 |
| `WebFetch` | 374 | `url`, `prompt` | 抓 URL 转 markdown，再用小模型回答 `prompt` |
| `WebSearch` | 309 | `query` | 网页搜索 |
| `Workflow` | ~19KB | 无 | 多 agent 编排脚本；**必须用户明确要求**才调用 |
| `Write` | 240 | `file_path`, `content` | 新建或整文件覆盖；已有文件必须先 Read |

当前内置集里**没有**独立的 `Glob` / `Grep` / `TaskCreate` / `TaskUpdate` / `TaskList` / `TaskGet`。文件搜索走 `Read` + `Bash`（或子代理）；任务跟踪走 `Monitor` / `Cron*` / `ScheduleWakeup` / `<task-notification>`。

### 3.1 文件操作

#### Read

| 属性 | 值 |
|------|-----|
| 体积 | 790 chars |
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
| 体积 | 360 chars |
| 参数 | `file_path`、`old_string`、`new_string`（均必需）、`replace_all` |

- **必须先 Read 再 Edit**
- `old_string` 必须唯一，否则失败
- 匹配时去掉 Read 输出里的行号前缀

#### Write

| 属性 | 值 |
|------|-----|
| 体积 | 240 chars |
| 参数 | `file_path`、`content`（均必需） |

覆盖已有、且本轮还没 Read 过的文件会失败。局部改动用 Edit。

#### NotebookEdit

编辑 `.ipynb` 的单个 cell。`edit_mode` 默认 `replace`，也可 `insert` / `delete`。同样必须先 Read。

### 3.2 命令与后台

#### Bash

| 属性 | 值 |
|------|-----|
| 体积 | 1,353 chars |
| 参数 | `command`（必需）、`timeout`、`description`、`run_in_background`、`dangerouslyDisableSandbox` |

- 工作目录在多次调用间保留；环境变量 / 函数不保留
- 不要用 `cat` / `head` / `tail` / `sed` / `awk` / `echo` 代替 Read / Edit / Write
- `timeout` 单位毫秒，默认 120000，最大 600000
- `run_in_background=true`：命令脱离前台，退出时再唤醒模型。前台 `sleep` 会被堵住
- 持续观察用 `Monitor`，不要用 Bash 空转等待

#### Monitor

| 属性 | 值 |
|------|-----|
| 体积 | 6,132 chars |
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
| 体积 | 1,811 chars |
| 参数 | `description`、`prompt`（必需）；`subagent_type`、`model`、`isolation` |

- 可用类型写在对话里的 `<system-reminder>` / agent-types 列表，不写在 system 主体
- `subagent_type: "fork"` 继承当前对话，且忽略 `model` 覆盖
- 其他类型（或省略）从空白上下文起步，默认 general-purpose
- `isolation: "worktree"` 给子代理独立 git worktree
- 子代理在后台跑，完成时用通知回来；不要编造还没返回的结果
- 继续已有子代理用 `SendMessage`，不要再 `Agent` 一次（fork 除外）

公开可见的常见类型包括 `general-purpose`、`Explore`、`Plan`、`claude-code-guide`。完整子循环见 [（九）](Claude-Code-Context-9)。

#### Workflow

体积最大的内置工具（约 19KB）。它跑一段编排脚本（`agent()` / `pipeline()` / `parallel()`），在后台扇出多个子代理。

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

`messages` 是完整历史，每轮原样重传。角色只有 `user` / `assistant` / `system`。

### 4.1 四种 content

| 类型 | 出现在 | 作用 |
|------|--------|------|
| `text` | user / assistant / system | 普通文字，也包括客户端注入的 `<system-reminder>` |
| `image` | user | 用户或 Read 带上的图，base64 内联 |
| `tool_use` | assistant | 模型要调用的工具 |
| `tool_result` | user | 上一次 tool_use 的执行结果 |

一条 user 消息的 content 经常是数组：前面几块是 reminder，最后一块才是用户原话。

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

```json
{
  "input_tokens": 57847,
  "output_tokens": 692,
  "cache_read_input_tokens": 0,
  "cache_creation_input_tokens": 35115
}
```

| 字段 | 含义 |
|------|------|
| `input_tokens` | 未命中缓存、按全价计的 input |
| `output_tokens` | 模型生成（thinking + text + tool_use） |
| `cache_read_input_tokens` | 从 prompt cache 读出的前缀 |
| `cache_creation_input_tokens` | 本轮新写入 cache 的前缀 |

总 input ≈ `cache_read + cache_creation + input_tokens`。cache read 单价约为普通 input 的 10%。分层计价的展开见 [（二）](Claude-Code-Context-2)。

---

## 6. 体积全景

一次主循环请求的量级（内置工具、不含 MCP、messages 仍较短时）：

```
请求总负载
├── system prompt:  ~10 KB（3 blocks；主体约 9.9KB）
├── tools 定义:     内置 29 个，体积随 description 变化；Workflow / Artifact / Monitor 最重
├── messages:       1 KB 起，只增不减（含图片后可达数百 KB）
└── 其他元数据:     thinking / context_management / max_tokens
```

和早期「system 主体约 27KB、Bash description 约 12KB」的快照相比，当前把更多篇幅从 system / Bash 挪到了专用工具（`Workflow`、`Artifact`、`Monitor`、`Cron*`）。静态前缀仍然每轮重传，所以 Prompt Cache 还是主循环的成本开关。

---

## 7. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| 主循环是 `POST /v1/messages?beta=true`，模型为 `claude-opus-5` | Viewer 侧栏 / 请求体 | ✅ 确定 |
| `system` 仍是 3 个 block：计费头 + 身份 + 规则主体 | 请求体 | ✅ 确定 |
| 规则主体当前章节为 Harness / Session-specific / Memory / Environment / Context management / Delivering work / Corrections | system block 2 原文 | ✅ 确定 |
| 内置工具 29 个；无独立 Glob / Grep / TaskCreate | tools 数组 | ✅ 确定 |
| `thinking` 为 `{ "type": "adaptive" }`，`max_tokens` 为 64000 | 请求体 | ✅ 确定 |
| Skill / `# claudeMd` / 日期变更走 messages 里的 `<system-reminder>` | messages | ✅ 确定 |
| `# claudeMd` 可同时带 user-global 与 project 两段，靠 `Contents of ... (标签)` 区分 | reminder 原文标签 | ✅ 确定 |
| `AGENTS.md` 不经 claudeMd 自动注入，靠 Read | 公开仓库 Plan 阶段 | ✅ 确定 |
| 同会话存在 `/v1/messages/count_tokens` | Viewer 路径过滤 | ✅ 确定 |
| 响应仍是 thinking / text / tool_use，thinking 回传带 `signature` | 响应与下一轮 messages | ✅ 确定 |
| `stop_reason=tool_use` 驱动继续 loop | 全系列 trace | ✅ 确定 |
| 具体 beta 列表是否每个账号都一样 | 仅见 CLI 快照 | ⚠️ 高置信推断 |
| MCP 工具个数与名字 | 随本机配置变化 | 不在本文展开 |

---

## 下一篇 / 系列索引

[工作机制（二）：Agent Loop 与运行时机制](Claude-Code-Context-2) 覆盖 stop_reason 循环、Prompt Cache、Extended Thinking 与完整生命周期。

[工作机制（三）：上下文压缩](Claude-Code-Context-3)——messages 骤降、Summary 块与 `count_tokens` 辅助调用。

- [系列索引](Claude-Code-Context-Index)
