# Claude Code 工作机制（一）：请求结构全解

> 本文基于一条真实的 API trace（55 次请求，75 轮对话）拆解 Claude Code 每次 API 请求的完整结构。
> 数据来源：[claude-tap](https://github.com/liaohch3/claude-tap) 抓取的 JSONL 日志（主 trace：`trace_231138.jsonl`，claude-tap 桥接调试）。
> §4.4.1 分钟线 / AGENTS.md 样例来自使用 Claude Code 开发 [WyckoffAgent](https://github.com/YoungCan-Wang/WyckoffTradingAgent) 时的会话 `session-2a7e379a`。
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

Claude Code 不是"发一条消息、收一条回复"的聊天。它是一个 **Agent Loop**：每轮把完整上下文（system prompt + 工具定义 + 历史 messages）发给模型，模型决定是调用工具继续干活，还是回复用户停下来。

本篇拆解的是「完整上下文」长什么样——请求里每个字段都装了什么，回来的响应又怎么解读。

---

## 1. 请求概览

以 Turn 2（第一次正式调用 Opus）为例：

```
POST /v1/messages?beta=true

{
  "model": "aws.claude-opus-4.6",
  "system": [ ... ],       // 3 个 block，~27KB
  "tools": [ ... ],        // 26 个工具定义，~75KB
  "messages": [ ... ],     // 对话历史，每轮递增
  "max_tokens": 16384,
  "stream": true
}
```

四个核心字段，按作用可以分为两类：

| 类别 | 字段 | 变化频率 | 说明 |
|------|------|----------|------|
| **静态上下文** | `system` | 几乎不变 | 身份 + 行为规则 |
| **静态上下文** | `tools` | 几乎不变 | 26 个工具的完整定义 |
| **动态上下文** | `messages` | 每轮追加 | 对话历史（文字、图片、工具调用、工具结果） |
| **控制参数** | `max_tokens` / `stream` | 固定 | 生成配置 |

下面按 system → tools → messages → response 的顺序逐一拆解。

---

## 2. System Prompt（3 个 block，~27KB）

system 是一个数组，每个元素是一个 text block，可以独立标记缓存策略：

| Block | 内容 | 大小 | 缓存 |
|-------|------|------|------|
| 0 | 计费元数据 | 81 chars | 不缓存 |
| 1 | 身份声明 | 57 chars | `ephemeral` |
| 2 | 行为规则（主体） | 27,098 chars | `ephemeral` |

**Block 0 — 计费头**（不缓存，每轮 hash 会变）：
```
x-anthropic-billing-header: cc_version=2.1.148.944; cc_entrypoint=cli; cch=fab3b;
```

**Block 1 — 身份声明**（一句话，缓存）：
```
You are Claude Code, Anthropic's official CLI for Claude.
```

**Block 2 — 行为规则**（27KB，缓存）。这是 Claude Code 的"操作系统"，包含以下章节：

| 章节 | 内容概要 |
|------|----------|
| `# System` | 输出格式、工具权限机制、prompt injection 防护 |
| `# Doing tasks` | 任务执行原则：不过度设计、不加无用注释、先测后报 |
| `# Executing actions with care` | 危险操作确认机制（force push、rm -rf 等） |
| `# Using your tools` | 工具偏好：Read > cat、Edit > sed、并行调用策略 |
| `# Tone and style` | 语气简洁、不用 emoji、引用代码带行号 |
| `# Text output` | 对用户可见的输出规范：不自言自语、开头说要做什么 |
| `# Session-specific guidance` | Agent 分发、Skill 调用规则 |
| `# auto memory` | 持久化记忆系统的读写规则（详见 [（五）](Claude-Code-Context-5)） |
| `# Environment` | 当前环境信息：OS、shell、git 状态、model ID |
| `# Context management` | 上下文压缩说明（详见 [（三）](Claude-Code-Context-3)） |

以下展开各章节的核心规则（从 system prompt 原文提取）：

### 2.1 `# Doing tasks` — 任务执行原则

| 规则 | 原文要点 |
|------|----------|
| 不过度设计 | "Don't add features, refactor, or introduce abstractions beyond what the task requires" |
| 不加防御代码 | "Don't add error handling for scenarios that can't happen. Only validate at system boundaries" |
| 不写注释 | "Default to writing no comments. Only add one when the WHY is non-obvious" |
| 不写文档 | "NEVER create documentation files unless explicitly requested" |
| UI 必须实测 | "For UI changes, start the dev server and use the feature in a browser before reporting complete" |
| 探索性问题 | "Respond in 2-3 sentences with a recommendation… Don't implement until the user agrees" |

### 2.2 `# Executing actions with care` — 风险确认机制

模型被要求在执行「难以逆转」或「影响共享状态」的操作前主动确认。System Prompt 将危险操作分为四类：

| 类别 | 示例 |
|------|------|
| **破坏性操作** | 删除文件/分支、drop table、kill process、rm -rf、覆盖未提交改动 |
| **难逆转操作** | force push、git reset --hard、amend 已发布 commit、降级依赖 |
| **他人可见操作** | push 代码、创建/关闭 PR/Issue、发送消息（Slack/email/GitHub）、修改共享基础设施 |
| **上传到第三方** | 内容发布到 pastebin/gist/渲染器（可能被缓存或索引） |

核心原则：**"measure twice, cut once"** —— 遇到障碍不用破坏性操作绕过（如 `--no-verify`），遇到未知文件先调查再处理，merge conflict 优先 resolve 而非 discard。

### 2.3 `# Using your tools` — 工具使用偏好

```
优先级：Read > cat/head/tail | Edit > sed/awk | Write > echo/cat<<EOF
```

- 独立调用可并行（同一轮多个 tool_use）
- 有依赖关系的必须串行（等前一个 tool_result 再发下一个）
- 使用 TaskCreate 规划工作、完成后立即标记 completed

### 2.4 `# Tone and style` + `# Text output` — 输出规范

| 规则 | 效果 |
|------|------|
| 不用 emoji（除非用户要求） | 保持工程风格 |
| 引用代码格式 `file_path:line_number` | 方便 IDE 跳转 |
| 首次 tool call 前一句话说明意图 | 用户知道模型在干什么 |
| 关键节点给短更新 | "Brief is good — silent is not" |
| 回合结束给 1-2 句 summary | 说明改了什么、下一步什么 |
| 不自言自语 | "Don't narrate your internal deliberation" |

### 2.5 `# Environment` — 动态环境段

每次会话开始时客户端注入当前环境信息（非静态文本）：

```
- Primary working directory: /Users/youngcan/claude-tap
- Is a git repository: true
- Platform: darwin
- Shell: zsh
- OS Version: Darwin 25.5.0
- Model: aws.claude-opus-4.6
- Assistant knowledge cutoff: January 2025
- Current Claude model family: Claude 4.X
```

模型通过这段知道自己在哪个仓库、用什么 shell、当前模型版本——这决定了它选择哪些命令语法和路径格式。

### 2.6 Git 协议（嵌入 Bash tool description）

Git commit 和 PR 创建的完整协议**不在 system prompt 主体**，而是写在 Bash 工具的 `description` 字段里（~3,500 chars）。模型只有决定调用 Bash 时才会"读到"这些规则。

**Commit 流程**（4 步）：

| 步骤 | 并行/串行 | 操作 |
|------|-----------|------|
| 1 | 并行 | `git status` + `git diff` + `git log`（了解当前状态和 commit 风格） |
| 2 | 串行 | 分析变更、草拟 commit message |
| 3 | 并行 | `git add <files>` + `git commit`（message 末尾加 `Co-Authored-By: Claude Opus 4`） |
| 4 | 条件 | 若 pre-commit hook 失败 → 修复后**新建 commit**（绝不 amend） |

**安全红线**：
- NEVER amend（除非用户明确要求）
- NEVER `--no-verify` / `--no-gpg-sign`
- NEVER force push to main/master
- NEVER `git add -A`（避免提交 .env 等敏感文件）
- NEVER commit unless explicitly asked

**PR 创建流程**：`git status` + `git diff base...HEAD` → 分析所有 commit → `gh pr create --title --body`（body 含 Summary + Test plan + Co-Authored-By）

---

## 3. Tools（26 个工具定义，~75KB）

每个工具由 `name` + `description` + `input_schema`（JSON Schema）组成。模型根据 description 决定什么时候该调用什么工具。

**关键设计**：很多行为规则没有写在 system prompt 里，而是嵌入了工具的 description 中。比如 git commit 的完整工作流（先 diff、再 log、生成消息、签名）全部写在 Bash 工具的 description 里。模型只有决定"要用 Bash"时才会读到这些规则。

### 3.1 文件操作

#### Read

| 属性 | 值 |
|------|-----|
| 体积 | 2,562 chars |
| 参数 | `file_path`（必需）、`offset`、`limit`、`pages` |
| 核心能力 | 读取文件、图片、PDF、Jupyter Notebook |

关键规则：
- 必须用绝对路径
- 默认读取前 2000 行，大文件需指定 offset/limit
- 支持多模态：PNG/JPG 直接视觉呈现，PDF 支持分页（`pages: "1-5"`）
- 输出格式为 `cat -n`（带行号）

#### Edit

| 属性 | 值 |
|------|-----|
| 体积 | 1,682 chars |
| 参数 | `file_path`（必需）、`old_string`（必需）、`new_string`（必需）、`replace_all` |
| 核心能力 | 精确字符串替换 |

关键规则：
- **必须先 Read 再 Edit**，否则报错
- `old_string` 必须在文件中唯一，否则失败
- `replace_all=true` 可批量替换（用于重命名变量）
- 优先编辑现有文件，不创建新文件

#### Write

| 属性 | 值 |
|------|-----|
| 体积 | 990 chars |
| 参数 | `file_path`（必需）、`content`（必需） |
| 核心能力 | 创建新文件或完全重写 |

关键规则：
- 现有文件必须先 Read 再 Write
- 优先用 Edit（只传 diff），Write 用于新文件或完全重写
- 不主动创建 README/文档

#### NotebookEdit

| 属性 | 值 |
|------|-----|
| 体积 | 1,506 chars |
| 参数 | `notebook_path`（必需）、`new_source`（必需）、`cell_id`、`cell_type`、`edit_mode` |
| 核心能力 | 编辑 Jupyter Notebook 的单个 cell |

支持 replace/insert/delete 三种模式，cell_type 可选 code 或 markdown。

---

### 3.2 命令执行

#### Bash

| 属性 | 值 |
|------|-----|
| 体积 | **12,095 chars**（所有工具中最大） |
| 参数 | `command`（必需）、`timeout`、`description`、`run_in_background`、`dangerouslyDisableSandbox` |
| 核心能力 | 执行任意 shell 命令 |

**这是最重要的工具**，description 中内嵌了大量规则：

1. **工具优先级**：禁止用 cat/head/tail/sed/awk/echo，必须用 Read/Edit/Write 替代
2. **Git 安全协议**（完整工作流）：
   - 创建 commit：先 git status + diff + log → 分析变更 → 起草消息 → 提交（带 Co-Authored-By）
   - 创建 PR：git log + diff → 草拟标题和摘要 → gh pr create
   - 禁止：`--no-verify`、`--force`、`-i`（交互模式）、修改 git config
   - 必须：新建 commit 而非 amend、指定文件而非 `git add -A`
3. **命令规范**：
   - 用绝对路径，避免 cd
   - find 从 `.` 开始不从 `/`
   - 独立命令并行发送，依赖命令用 `&&` 串联
   - 超时默认 120s，最大 600s
4. **后台执行**：`run_in_background=true` 用于长任务，完成后自动通知

#### Monitor

| 属性 | 值 |
|------|-----|
| 体积 | 6,046 chars |
| 参数 | `description`（必需）、`timeout_ms`（必需）、`persistent`（必需）、`command`（必需） |
| 核心能力 | 后台持续监听，每行 stdout 触发一次通知 |

用于 tail -f、inotifywait 等场景。关键：
- 单次通知用 `Bash + run_in_background`，持续通知用 Monitor
- 必须用 `grep --line-buffered` 防止管道缓冲
- 必须覆盖失败状态（不能只 grep 成功关键词）

---

### 3.3 多 Agent 协作

#### Agent

| 属性 | 值 |
|------|-----|
| 体积 | **8,743 chars**（第二大） |
| 参数 | `description`（必需）、`prompt`（必需）、`subagent_type`、`model`、`run_in_background`、`isolation` |
| 核心能力 | 启动子 Agent 处理复杂任务 |

可选的 agent 类型：
- `claude`：通用 catch-all
- `claude-code-guide`：回答 Claude Code / Agent SDK / API 使用问题
- `Explore`：只读搜索，快速定位代码
- `general-purpose`：研究复杂问题、执行多步任务
- `Plan`：设计实现方案（不可 Edit/Write）
- `statusline-setup`：配置用户 status line 设置（仅 Read + Edit）

关键规则：
- 子 Agent 无法看到当前对话历史，prompt 必须自包含
- 独立任务可并行启动多个 Agent
- `isolation: "worktree"` 在隔离的 git worktree 中工作

#### TaskCreate / TaskGet / TaskList / TaskUpdate / TaskOutput / TaskStop

| 工具 | 体积 | 核心功能 |
|------|------|----------|
| TaskCreate | 2,763 chars | 创建结构化任务列表 |
| TaskGet | 966 chars | 获取任务详情和依赖关系 |
| TaskList | 1,132 chars | 列出所有任务和状态 |
| TaskUpdate | 3,421 chars | 更新状态/标记完成/设置依赖 |
| TaskOutput | 1,525 chars | 获取后台任务输出（已废弃） |
| TaskStop | 504 chars | 终止后台任务 |

任务状态流转：`pending` → `in_progress` → `completed`（或 `deleted`）。支持 `blocks`/`blockedBy` 依赖关系。

---

### 3.4 规划与流程

#### EnterPlanMode

| 属性 | 值 |
|------|-----|
| 体积 | 4,169 chars |
| 参数 | 无 |
| 核心能力 | 进入规划模式，探索代码并设计方案 |

触发条件：新功能、多种实现路径、影响多文件、架构决策、需求不明确时。不需要规划的：单行修复、简单明确任务。

#### ExitPlanMode

| 属性 | 值 |
|------|-----|
| 体积 | 2,493 chars |
| 参数 | `allowedPrompts`（可选） |
| 核心能力 | 提交方案等待用户审批 |

---

### 3.5 用户交互

#### AskUserQuestion

| 属性 | 值 |
|------|-----|
| 体积 | 4,927 chars |
| 参数 | `questions`（必需）、`answers`、`annotations`、`metadata` |
| 核心能力 | 向用户提问，支持单选/多选/预览 |

支持 2-4 个选项、描述文本、preview（代码/mockup 预览），用户总有"Other"选项输入自定义文本。

#### PushNotification

| 属性 | 值 |
|------|-----|
| 体积 | 1,517 chars |
| 参数 | `message`（必需）、`status`（必需） |
| 核心能力 | 发送桌面/手机推送通知 |

关键：模型被明确告知"通知有成本"——打断用户注意力。只在长任务完成或需要决策时发送，不为日常进度通知。

---

### 3.6 定时任务

#### CronCreate

| 属性 | 值 |
|------|-----|
| 体积 | 3,592 chars |
| 参数 | `cron`（必需）、`prompt`（必需）、`recurring`、`durable` |
| 核心能力 | 定时执行 prompt（支持一次性和循环） |

使用标准 5 字段 cron 表达式，用户本地时区。循环任务 7 天后自动过期。

#### ScheduleWakeup

| 属性 | 值 |
|------|-----|
| 体积 | 3,636 chars |
| 参数 | `delaySeconds`（必需）、`reason`（必需）、`prompt`（必需） |
| 核心能力 | /loop 模式下自定步调唤醒 |

内含详细的 Prompt Cache 优化指导：< 270s 保持缓存热、> 300s 缓存失效要付出代价，所以避开恰好 300s。

#### CronDelete / CronList

简单辅助工具，用于删除和列出已创建的定时任务。

---

### 3.7 Web 能力

#### WebFetch

| 属性 | 值 |
|------|-----|
| 体积 | 1,823 chars |
| 参数 | `url`（必需）、`prompt`（必需） |
| 核心能力 | 抓取 URL 内容并用小模型提取信息 |

限制：无法访问需认证的页面（Google Docs、Jira 等）。会将 HTML 转为 markdown 后交给小模型处理。有 15 分钟缓存。

#### WebSearch

| 属性 | 值 |
|------|-----|
| 体积 | 1,824 chars |
| 参数 | `query`（必需）、`allowed_domains`、`blocked_domains` |
| 核心能力 | 搜索互联网并返回结果 |

强制要求：回复末尾必须附带 Sources 链接列表。支持域名过滤。

---

### 3.8 其他

#### Skill

| 属性 | 值 |
|------|-----|
| 体积 | 1,665 chars |
| 参数 | `skill`（必需）、`args` |
| 核心能力 | 执行用户安装的 slash command |

Skills 列表通过 `<system-reminder>` 注入到 messages 中（不在 tools 定义里），模型看到匹配的技能时调用此工具。

#### EnterWorktree / ExitWorktree

| 工具 | 体积 | 功能 |
|------|------|------|
| EnterWorktree | 2,972 chars | 创建隔离的 git worktree |
| ExitWorktree | 2,437 chars | 退出 worktree（保留或删除） |

只在用户明确说"worktree"时使用。支持 `action: "keep"` 或 `"remove"`。

---

## 4. Messages（对话历史，每轮递增）

messages 是请求中唯一持续增长的字段。它不是纯文本列表——每条 message 的 `content` 是一个结构化数组，混合多种 block 类型。

### 4.1 Content Block 类型总览

```jsonc
// 用户消息（role: user）可包含：
{ "type": "text", "text": "帮我卸载这个app" }
{ "type": "image", "source": { "type": "base64", "media_type": "image/png", "data": "..." } }
{ "type": "tool_result", "tool_use_id": "toolu_xxx", "content": "命令输出..." }

// 模型消息（role: assistant）可包含：
{ "type": "thinking", "thinking": "用户想让我..." }
{ "type": "text", "text": "我来查找并卸载..." }
{ "type": "tool_use", "name": "Bash", "id": "toolu_xxx", "input": { "command": "find ..." } }
```

关键认知：**工具调用不是"旁路操作"——它是对话历史的一部分**。模型上一轮调用了 Bash，下一轮请求里就会多出两条内容：assistant 的 `tool_use` 和 user 的 `tool_result`。模型能"看到"自己之前所有的操作和结果。

### 4.2 Messages 增长过程（Turn 3 → Turn 4）

Turn 3 模型返回（stop_reason=tool_use）：
```json
[
  { "type": "thinking", "thinking": "让我查找 TntCloud 的文件位置..." },
  { "type": "text", "text": "我来查找并卸载 TntCloud 及其所有配置文件。" },
  { "type": "tool_use", "name": "Bash", "id": "toolu_bdrk_012w...",
    "input": { "command": "find /Applications -iname '*tnt*' ..." } },
  { "type": "tool_use", "name": "Bash", "id": "toolu_bdrk_01AC...",
    "input": { "command": "mdfind 'kMDItemDisplayName == *tnt*' ..." } }
]
```

Claude Code 执行完两个 Bash 命令后，Turn 4 的请求中 messages 新增两条：

```json
// 新增 msg[N]: 上一轮模型的完整响应
{ "role": "assistant", "content": [上面的 4 个 block] }

// 新增 msg[N+1]: 工具执行结果
{ "role": "user", "content": [
  { "type": "tool_result", "tool_use_id": "toolu_bdrk_012w...",
    "content": "/Applications/TnTCloud机场.app\nnet.tntclient.app\n..." },
  { "type": "tool_result", "tool_use_id": "toolu_bdrk_01AC...",
    "content": "/Users/youngcan/Downloads/tntapp.dmg\n..." }
]}
```

本次 trace 中，messages 从 1 条增长到 91 条。

### 4.3 图片/媒体文件的处理

用户粘贴或拖拽的图片，以 **base64 内联** 嵌入 messages：

```json
{
  "role": "user",
  "content": [
    { "type": "text", "text": "[Image #1] 我本地的tntcloude的节点都是超时..." },
    { "type": "image",
      "source": {
        "type": "base64",
        "media_type": "image/png",
        "data": "iVBORw0KGgoAAAANSUhEUg..."   // ~166 KB
      }
    },
    { "type": "text", "text": "[Image: source: /Users/youngcan/.claude/image-cache/..assets/claude-code-context/1.png]" }
  ]
}
```

**图片上下文的三段式组织**：

```
[text]  "[Image #N] 用户的文字描述..."    ← 文字引用标记
[image] { base64 数据 }                   ← 实际图片
[text]  "[Image: source: 本地路径]"       ← 元数据（本地缓存路径）
```

Claude Code 客户端做了几件事：
1. 将图片存入本地缓存目录（`.claude/image-cache/{session-id}/`）
2. 在图片前插入 `[Image #N]` 标记，让模型能用文字引用特定图片
3. 在图片后附加本地路径元数据，便于追溯

本次 trace 的三张图片：

| 图片 | 消息位置 | 原始大小 | 用途 |
|------|----------|----------|------|
| Image #1 | msg[0] content[3] | ~166 KB | 用户首次提问时的截图 |
| Image #2 | msg[26] content[1] | ~164 KB | 用户反馈问题解决后新截图 |
| Image #3 | msg[32] content[1] | ~225 KB | 用户展示修复后的设置界面 |

**关键行为：图片每轮都完整重传**。由于 messages 是完整历史，图片一旦出现就会跟随所有后续请求：

| 阶段 | 图片数量 | 每轮图片负载 |
|------|---------|-------------|
| Turn 2 ~ 23 | 1 张 | ~166 KB |
| Turn 36 ~ 75 | 3 张 | ~555 KB |

到会话后期，仅图片数据就占每次请求负载的 555 KB。这也是 Prompt Cache 能发挥作用的原因之一——图片位于 messages 前部，属于不变前缀的一部分。

### 4.4 客户端注入的 `<system-reminder>` 标签

messages 中大量出现 `<system-reminder>` XML 标签——这不是用户输入，也不是模型生成，而是 **Claude Code 客户端在组装请求时动态注入的系统级指令**。

本次 trace 共出现 **355 次** `<system-reminder>`，分为 5 种类型：

| 类型 | 出现次数 | 注入位置 | 内容 |
|------|----------|----------|------|
| Skills 列表 | 54（每轮 1 次） | 首条 user 消息开头 | 可用的 Skill 工具及其描述 |
| 上下文注入 | 54（每轮 1 次） | 首条 user 消息第二块 | CLAUDE.md 配置、当前日期等环境信息 |
| Task 提醒 | 199 | tool_result 末尾追加 | "任务工具最近未使用，考虑用 TaskCreate 跟踪进度" |
| 日期变更 | 39 | user 消息开头 | "日期已变为 2026-05-24，不要主动告诉用户" |
| 后台任务通知 | 7 | tool_result 内 | 包裹 `<task-notification>` 的完成通知 |

**注入方式**有两种模式：

#### 模式一：独立 text block（插在 user 消息的 content 数组头部）

```json
{
  "role": "user",
  "content": [
    { "type": "text", "text": "<system-reminder>\nThe following skills are available...\n</system-reminder>" },
    { "type": "text", "text": "<system-reminder>\nAs you answer the user's questions...\n</system-reminder>" },
    { "type": "text", "text": "[Image #1] 用户的实际输入..." }  // ← 用户真正说的话
  ]
}
```

这种模式用于 **Skills 列表**、**上下文注入** 和 **日期变更**——每轮都注入到首条 user 消息，确保模型始终能"看到"当前可用能力和配置。

**Skills 列表**（Turn 2 起，首条 user 消息的第一个 text block；Turn 1 尚无 Skills 块）：

![Skills 列表注入](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/system-reminder-skills.png)

**上下文注入**（Turn 2 起，紧跟 Skills 之后，包含 `# claudeMd` + `# currentDate`；详见 §4.4.1）：

![上下文注入](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/system-reminder-context.png)

#### 4.4.1 CLAUDE.md 指令（`# claudeMd`）

> 本节只描述 **trace 里实际看到的内容**（`trace_231138.jsonl`、`trace_153613.jsonl`）。未在日志中出现的层级（如 `~/.claude/CLAUDE.md`）不在此展开。

Claude Code 把 CLAUDE.md 类指令 **inline 进 messages**，而不是写进 `system` 数组。载体是首条 user 消息里、Skills 块之后的 `<system-reminder>`，内部用 `# claudeMd` / `# currentDate` 分段。

**注入时序**（`trace_231138`）：

| Turn | 首条 user 的 content blocks | 说明 |
|------|----------------------------|------|
| 1 | 1 块（`<session>` 包裹的用户输入） | 尚无 Skills / claudeMd |
| 2+ | Skills → **claudeMd** → 用户内容 → … | 之后每轮主循环均重复注入 |

**块结构**（Turn 2 原文，约 1,061 chars）：

```text
<system-reminder>
As you answer the user's questions, you can use the following context:
# claudeMd
Codebase and user instructions are shown below. Be sure to adhere to these instructions.
IMPORTANT: These instructions OVERRIDE any default behavior and you MUST follow them exactly as written.

Contents of /Users/youngcan/claude-tap/.claude/CLAUDE.md (project instructions, checked into the codebase):

# Claude Code Bridge
...
# currentDate
Today's date is 2026/05/23.

      IMPORTANT: this context may or may not be relevant to your tasks. You should not respond
      to this context unless it is highly relevant to your task.
</system-reminder>
```

**日志里如何识别来源**：每个被 inline 的文件一行 **`Contents of {绝对路径} ({标签})`**，下面是文件全文。本次两条 trace 里只观察到 **一种** 标签：

| 标签（trace 原文） | 路径 | 出现 trace |
|-------------------|------|-----------|
| `project instructions, checked into the codebase` | `{repo}/.claude/CLAUDE.md` | 231138、153613 全部主循环 turn |
| 同上 | `{repo}/CLAUDE.md`（仓库根，非 `.claude/` 子目录） | 分钟线 session `2a7e379a` Turn 2+ |

块头虽写 “Codebase and **user** instructions”，但上述 trace **没有出现** 第二段 `Contents of ...`（例如 `~/.claude/CLAUDE.md`）。扫描本地全部 `.traces/**/*.jsonl` 亦仅见此一种 `Contents of` 标签——**不能从这批日志推断个人级文件的标签格式**。

**与 `AGENTS.md` 的关系**（trace 可见，三条路径）：

| 路径 | 机制 | trace 证据 |
|------|------|-----------|
| **引用，非全文** | `CLAUDE.md` 正文链接 `AGENTS.md`（如 “canonical quality spec”），随 `# claudeMd` inline | 分钟线 Turn 2 claudeMd 块；claude-tap 的 `.claude/CLAUDE.md` 引用 `../AGENTS.md` |
| **Skills 描述** | skill 元数据文字里提到 `AGENTS.md` | 231138 `legibility-check` 等 |
| **Read 工具主动读** | `tool_result` 注入全文或片段 | 分钟线 **Turn 30–31**（Plan 阶段，见 [（七）§1.5](Claude-Code-Context-7#15-plan-阶段主动-read-agentsmd分钟线-t3031)） |

- **未见** `Contents of .../AGENTS.md (...)` 或 `agent.md` 字样——`AGENTS.md` **不是** `# claudeMd` 自动加载的第二文件。
- 压缩后若曾 Read 过，会走 **Read 回放**（见 [（三）](Claude-Code-Context-3) Turn 122 block 2–3），与 claudeMd 注入并行存在。

**分钟线 Plan 阶段 Read 实锤**（使用 Claude Code 开发 [WyckoffAgent](https://github.com/YoungCan-Wang/WyckoffTradingAgent) 时的活跃会话 `session-2a7e379a`；用户首问：「你对分钟线怎么理解的…」）：

![Plan 阶段 Read AGENTS.md（TUI）](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-plan-read-agents.png)

```json
// Turn 30 — Bash 先 peek 前 5 行，再 Read tail_buy_strategy 片段
{ "name": "Bash", "input": { "command": "... head -5 .../AGENTS.md ..." } }
{ "name": "Read", "input": { "file_path": ".../core/tail_buy_strategy.py", "offset": 157, "limit": 110 } }

// Turn 31 — 正式 Read AGENTS.md（前 50 行）
{ "name": "Read", "input": { "file_path": ".../Wyckoff-Analysis/AGENTS.md", "limit": 50 } }
```

Turn 32 的 `tool_result` 可见 `# Wyckoff-Analysis Development Rules` 开头（约 3,216 chars）。这与 TUI 里 Plan 阶段同时 Read `tail_buy_strategy.py`、`CLAUDE.md`、`AGENTS.md` 的截图一致——**claudeMd 只 inline 了 CLAUDE.md，质量规范全文靠模型自己 Read**。

**压缩后是否保留**：`trace_153613` Turn 122 压缩落地后，首条 user 的 block 8 仍是同一套 `# claudeMd` + 项目 CLAUDE.md 全文 + `# currentDate`（日期变为 `2026/05/25`）。说明 compaction **替换对话历史，但不卸掉项目指令注入**。

**日期变更**（Turn 17，跨午夜后新 user 消息前注入，附带 `DO NOT mention this to the user`）：

![日期变更](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/system-reminder-date.png)

#### 模式二：追加到 tool_result 内容末尾

```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_bdrk_012r...",
  "content": "(Bash completed with no output)\n\n<system-reminder>\nThe task tools haven't been used recently...\n</system-reminder>"
}
```

这种模式利用模型处理工具结果的时机顺带注入，属于"软性引导"。

**Task 提醒**（Turn 9，追加在 Bash tool_result 末尾）：

![Task 提醒](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/system-reminder-task.png)

**后台任务通知**（Turn 70，tool_result 内用双重包裹：`<system-reminder>` + `[SYSTEM NOTIFICATION - NOT USER INPUT]` + `<task-notification>`，强调"这不是用户说的话"，防止模型误把系统事件当成用户确认）：

![后台任务通知](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/system-reminder-background.png)

### 4.5 其他标签

| 标签 | 来源 | 作用 |
|------|------|------|
| `<session>` | 用户首条消息 | 包裹用户输入内容，与 system-reminder 区分 |
| `<tool_use_error>` | tool_result 中 | 标记工具执行错误（取消、超时等） |
| `<task-notification>` | 后台任务完成 | 结构化通知：task-id + output-file + status + summary |

---

## 5. Response 结构详解

以 Turn 21（包含 10 个并行工具调用）为例：

### 5.1 顶层结构

```json
{
  "id": "msg_bdrk_015bKgDC1ofiot94xBk8F5rh",
  "type": "message",
  "role": "assistant",
  "model": "aws.claude-opus-4.6",
  "stop_reason": "tool_use",
  "stop_sequence": null,
  "content": [ /* 12 个 block */ ],
  "usage": { /* token 统计 */ }
}
```

| 字段 | 说明 |
|------|------|
| `id` | 消息唯一 ID，`msg_bdrk_` 前缀表示 Bedrock 路由 |
| `stop_reason` | `"tool_use"` = 模型要求执行工具后继续；`"end_turn"` = 模型认为任务完成 |
| `stop_sequence` | 未触发停止序列时为 null |

### 5.2 Content Blocks（响应主体）

content 是一个有序数组，本次包含 12 个 block：

```
content[0]  → thinking    （内部推理，用户不可见）
content[1]  → text        （给用户看的文字）
content[2]  → tool_use    （curl google.com）
content[3]  → tool_use    （curl youtube.com）
...
content[11] → tool_use    （curl whatsapp.com）
```

**三种 block 类型**：

#### thinking

```json
{
  "type": "thinking",
  "thinking": "The user's proxy is working now - showing green latency numbers. Let me test connectivity to common foreign websites."
}
```

模型的内部推理，用户不可见。通过请求体中的配置开启：

```json
"thinking": { "type": "enabled", "budget_tokens": 31999 }
```

配合两个 beta header：
- `interleaved-thinking-2025-05-14`：允许 thinking 穿插在 tool_use 之间
- `redact-thinking-2026-02-12`：对终端用户隐藏 thinking 内容

**签名防篡改**：thinking block 回传到下一轮 messages 时，附带加密签名：

```json
{
  "type": "thinking",
  "thinking": "The user is asking about...",
  "signature": "EroKClsIDhABGAIqQNR0rYazZcB8b7..."  // ~1800 chars
}
```

签名由 API 生成，证明 thinking 内容未被客户端篡改。如果签名校验失败，API 拒绝请求——防止通过注入虚假推理来操纵模型行为。

**历史保留策略**：通过请求中的 `context_management` 字段控制：

```json
{ "context_management": { "edits": [{ "type": "clear_thinking_20251015", "keep": "all" }] } }
```

`keep: "all"` 保留所有历史 thinking 块；也可设为 `"last"` 或 `"none"` 在上下文变长时清除旧 thinking 以节省 token。

**长度统计**（本次 trace）：27 次 thinking 中，最短 29 chars，最长 1,215 chars，中位数 185 chars。budget 31,999 tokens 从未被用满。

#### text

```json
{
  "type": "text",
  "text": "节点恢复正常了。帮你测试一下常见外网的连通性。"
}
```

用户在终端里看到的输出。注意 text 出现在 tool_use **之前**——模型先告诉用户"我要做什么"，再实际去做。

#### tool_use

```json
{
  "type": "tool_use",
  "id": "toolu_bdrk_011RrNof7PtjpUAz1sV5CiTw",
  "name": "Bash",
  "input": {
    "command": "curl -s -o /dev/null -w \"%{http_code} %{time_total}s\" --max-time 10 https://www.google.com",
    "description": "Test Google connectivity"
  }
}
```

| 字段 | 说明 |
|------|------|
| `id` | 工具调用唯一 ID，后续 tool_result 通过此 ID 关联 |
| `name` | 对应 tools 定义中的某个工具名 |
| `input` | 符合该工具 `input_schema` 的 JSON 对象 |

### 5.3 Tool Result（下一轮请求中的回传）

Claude Code 执行完工具后，在下一轮请求的 messages 末尾追加 `role: user` 消息，内含 tool_result：

```json
{
  "role": "user",
  "content": [
    { "type": "tool_result", "tool_use_id": "toolu_bdrk_011R...", "content": "200 2.019367s" },
    { "type": "tool_result", "tool_use_id": "toolu_bdrk_01YW...", "content": "200 4.699353s" },
    { "type": "tool_result", "tool_use_id": "toolu_bdrk_01E5...", "is_error": true,
      "content": "Exit code 28\n000 10.005910s" },
    { "type": "tool_result", "tool_use_id": "toolu_bdrk_01QS...", "is_error": true,
      "content": "<tool_use_error>Cancelled: parallel tool call Bash(...)</tool_use_error>" },
    ...
  ]
}
```

三种结果状态：

| 状态 | 标识 | 含义 |
|------|------|------|
| 成功 | `"content": "200 2.019s"` | 命令正常执行并返回输出 |
| 执行错误 | `"is_error": true` + exit code | 命令执行了但返回非零（28 = curl 超时） |
| 取消 | `"is_error": true` + `<tool_use_error>Cancelled` | 用户中途取消了并行调用中的部分任务 |

关键设计：
- 每个 `tool_result` 通过 `tool_use_id` 与对应的 `tool_use` 一一配对
- 并行调用的多个结果打包在**同一条** user 消息中
- `is_error: true` 告诉模型"这个调用失败了"，模型据此决定是否重试

### 5.4 Usage（token 统计）

```json
{
  "input_tokens": 10886,
  "output_tokens": 1017,
  "cache_read_input_tokens": 20068,
  "cache_creation_input_tokens": 6190,
  "cache_creation": {
    "ephemeral_1h_input_tokens": 0,
    "ephemeral_5m_input_tokens": 6190
  }
}
```

| 字段 | 值 | 含义 |
|------|-----|------|
| `input_tokens` | 10,886 | 最后一个 `cache_control` 断点**之后**的 suffix（全价 input） |
| `output_tokens` | 1,017 | 模型生成的 token（thinking + text + 10 个 tool_use） |
| `cache_read_input_tokens` | 20,068 | 断点**之前**、从缓存读取的前缀（本轮主要为 system prompt） |
| `cache_creation_input_tokens` | 6,190 | 断点**之前**、本轮新写入缓存的前缀（本轮主要为 tools 重建） |
| `ephemeral_5m_input_tokens` | 6,190 | 缓存 TTL 为 5 分钟（ephemeral 类型） |

总 input 量：`cache_read + cache_creation + input_tokens` = 37,144。

**成本计算**：cache_read 的价格是正常 input 的 10%。本轮 20,068 个 cache_read token 相当于只花了 ~2,007 token 的钱来"重读" system prompt。另见 [（二）Prompt Cache 详解](Claude-Code-Context-2#input_tokens--1-现象) 中的 `input_tokens = 1` 场景。

---

## 6. 体积全景

把整个请求的各部分体积放在一起看：

```
请求总负载
├── system prompt:  ~27 KB（3 blocks）
├── tools 定义:     ~75 KB（26 个工具）
├── messages:       1 KB → 持续增长（含图片后 500KB+）
└── 其他元数据:     ~0.5 KB
```

首轮（Turn 2）约 ~103 KB，其中 tools 占 73%。到会话后期，messages 超过 tools 成为最大部分（91 条消息 + 3 张图片）。

这解释了为什么 Prompt Cache 至关重要——system + tools 这 102KB 的静态前缀每轮都要重传，命中后以 cache read 计价（约为正常 input 的 10%）。

---

## 7. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| 请求含 `system`（3 block）+ `tools`（26）+ `messages` 三核心字段 | trace_231138 Turn 2 | ✅ 确定 |
| system block[2] 为 ~27KB 行为规则主体 | trace 体积统计 | ✅ 确定 |
| Skills / `# claudeMd` 注入首条 user 的 `<system-reminder>`，自 Turn 2 起 | trace_231138 时序 | ✅ 确定 |
| `# claudeMd` inline 项目 `.claude/CLAUDE.md` 或根 `CLAUDE.md` 全文 | 231138、153613、2a7e379a | ✅ 确定 |
| `AGENTS.md` 不经 claudeMd 自动注入；Plan 阶段靠 Read | session-2a7e379a T30–31 | ✅ 确定 |
| Turn 1 用户输入用 `<session>` 包裹；Turn 2+ 才出现 Skills/claudeMd | trace_231138 | ✅ 确定 |
| 响应含 thinking / text / tool_use 三类 content block | Turn 21 等 | ✅ 确定 |
| thinking 回传需 `signature` 防篡改 | messages 往返 | ✅ 确定 |
| `stop_reason=tool_use` 驱动继续 loop | 全 trace | ✅ 确定 |
| usage 含 cache_read / cache_creation / input_tokens 分层 | Turn 21 usage | ✅ 确定 |
| system-reminder 亦追加在 tool_result 末尾（Task 提醒等） | Turn 9、70 | ✅ 确定 |
| 个人级 `~/.claude/CLAUDE.md` 的 claudeMd 标签格式 | 本地 jsonl 扫描无实例 | ❓ 未知 |
| 具体 beta header 与 thinking budget 的客户端默认值 | 仅见单次请求快照 | ⚠️ 高置信推断 |

---

## 下一篇 / 系列索引

[工作机制（二）：Agent Loop 与运行时机制](Claude-Code-Context-2) 覆盖 stop_reason 循环、Prompt Cache、Extended Thinking 与完整生命周期。

[工作机制（三）：上下文压缩](Claude-Code-Context-3)——messages 骤降、Summary 块与 `count_tokens` 辅助调用。

- [系列索引](Claude-Code-Context-Index)
