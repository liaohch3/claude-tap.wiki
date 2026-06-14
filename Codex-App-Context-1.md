# Codex App 工作机制（一）：请求结构全解

> 本文基于真实 Codex App transcript 导入后的 7 条 Responses-style records，拆解 Codex App 每轮请求的完整结构。
> 数据来源：claude-tap SQLite session `2f6f1ceb-0e84-4eaf-8103-79361a0892f3`，Codex App `0.133.0-alpha.1`，`transport=codex-app-transcript`。
>
> **重要边界**：本 trace 是本地 transcript import，不是 CDP raw WebSocket capture。本文能确定的是“claude-tap 如何把 Codex App 本地 JSONL 导入并映射成 Responses-style record”；raw 网络 frame 是否完全同构，需要 [（八）CDP 旁路与 WebSocket 证据](Codex-App-Context-8) 里的证据链。
>
> **系列目录**（[索引页](Codex-App-Context-Index)）：
> - **（一）请求结构全解** ← 本文
> - [（二）Agent Loop 与工具回填](Codex-App-Context-2)
> - [（三）本地 Transcript 导入机制](Codex-App-Context-3)
> - [（四）上下文增长、Token 与 Cache](Codex-App-Context-4)
> - [（五）Tools 与 App 动态能力](Codex-App-Context-5)
> - [（六）Instructions 与运行时规则](Codex-App-Context-6)
> - [（七）Task、线程与后台能力](Codex-App-Context-7)
> - [（八）CDP 旁路与 WebSocket 证据](Codex-App-Context-8)
> - [（九）复盘方法与 Known Gaps](Codex-App-Context-9)

---

## 一句话总结

Codex App 不是 Claude Code 那种 `system[] + tools[] + messages[]` 请求。claude-tap 也不是把 raw 请求打乱重排；它是读取 Codex App 写在本地 transcript 里的事件，再把这些事件映射成 OpenAI Responses 风格，方便统一展示和分析：

```text
request.body.instructions  ← base instructions，一整段字符串
request.body.input[]       ← typed event log，developer/user/history/tool result 都在这里
request.body.tools[]       ← Codex App 动态工具定义，不等于所有 runtime 工具
request.body.metadata      ← Codex App session/source/cwd
response.body.output[]     ← reasoning/message/web_search_call/function_call item
response.body.usage        ← input/cache/output/reasoning token
```

最关键的差异是：**Codex App 的上下文主轴不是 messages 对话数组，而是 typed input event log**。工具调用、工具结果、reasoning 状态、assistant 可见回复都会变成下一轮 input 的一部分。

这里的“映射”可以理解成一张对照表：

| Codex App transcript 里的事实 | claude-tap viewer 里的统一字段 |
|-------------------------------|--------------------------------|
| `session_meta.base_instructions` | `request.body.instructions` |
| developer/user `response_item(message)` | `request.body.input[]` 里的 `message` |
| assistant/reasoning/tool call `response_item` | `response.body.output[]` |
| `function_call_output` | 下一轮 `request.body.input[]` 里的工具结果 |
| `event_msg(token_count)` | `response.body.usage` |

所以它不是“还原出原始网络请求”，也不是“修改 Codex App 的真实运行”。它更像把 Codex App 的本地运行日志翻译成 claude-tap 已经会展示的 Responses 结构。

---

## 1. 请求概览：一条 Codex App record 长什么样

导入后的 Turn 1 在 viewer 中显示为：

![Codex App trace input](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-trace-input.png)

把外层 trace record 和真正的 request body 分开看，会清楚很多。

### 1.1 claude-tap 外层 record

```json
{
  "timestamp": "2026-05-23T17:27:06.890Z",
  "request_id": "codex_app_...",
  "turn": 1,
  "duration_ms": 0,
  "transport": "codex-app-transcript",
  "upstream_base_url": "codex-app://sessions",
  "request": {
    "method": "CODEX_APP_TRANSCRIPT",
    "path": "/v1/responses",
    "headers": {
      "x-codex-app-session-id": "019e55e0-...",
      "x-codex-version": "0.133.0-alpha.1"
    },
    "body": { "...": "Responses-style request body" }
  },
  "response": {
    "status": 200,
    "body": { "...": "Responses-style response body" }
  },
  "capture": {
    "client": "codexapp",
    "proxy_mode": "transcript"
  }
}
```

这些字段不是模型请求内容本身，而是 claude-tap 为了统一 viewer、导出、筛选和 session 列表而包的一层观测元数据。

| 字段 | Turn 1 值 | 解读 |
|------|-----------|------|
| `transport` | `codex-app-transcript` | 来源是 Codex App 本地 session JSONL |
| `upstream_base_url` | `codex-app://sessions` | 明确不是 HTTP upstream |
| `request.method` | `CODEX_APP_TRANSCRIPT` | claude-tap 合成的导入方法 |
| `request.path` | `/v1/responses` | 为了复用 Responses viewer 形状 |
| `duration_ms` | `0` | import record 没有真实网络耗时 |
| `capture.proxy_mode` | `transcript` | 与 reverse/forward proxy 区分开 |

### 1.2 request.body：模型上下文形状

Turn 1 的 `request.body` 顶层字段只有 6 个：

```json
{
  "type": "response.create",
  "model": "gpt-5.5",
  "instructions": "...21,459 chars...",
  "input": [
    { "type": "message", "role": "developer", "content": [...] },
    { "type": "message", "role": "user", "content": [...] },
    { "type": "message", "role": "user", "content": [...] }
  ],
  "tools": [
    { "type": "function", "name": "codex_app.automation_update", "...": "..." },
    { "type": "function", "name": "codex_app.read_thread_terminal", "...": "..." },
    { "type": "function", "name": "codex_app.load_workspace_dependencies", "...": "..." }
  ],
  "metadata": {
    "codex_app_session_id": "019e55e0-...",
    "codex_app_source": "vscode",
    "cwd": "/Users/youngcan/stock/pi"
  }
}
```

字段按职责可以分成四类：

| 类别 | 字段 | Turn 1 规模 | 变化频率 | 说明 |
|------|------|------------:|----------|------|
| 基础规则 | `instructions` | 21,459 chars | 基本稳定 | Codex base instructions |
| 动态上下文 | `input[]` | 3 items / 56,872 JSON chars | 每轮追加 | developer/user/history/tool result |
| App 动态工具 | `tools[]` | 3 tools / 5,208 JSON chars | 本 trace 每轮相同 | Codex desktop 注入的 App 工具 |
| 运行元数据 | `metadata` | 3 fields | 随 session/workspace 更新 | session/source/cwd |

Turn 1 整个 request body 序列化后约 83,939 JSON chars。注意这不是 token 数，只是帮助理解体积来源：真正 usage 里 Turn 1 是 30,903 input tokens，其中 4,992 tokens 命中 cache read。

---

## 2. `instructions`：Codex App 的 base rules

`request.body.instructions` 来自 transcript 的 `session_meta.base_instructions`。它不是 `input[]` 里的 message，也不是数组，而是一整段字符串。

本 trace 的 `instructions`：

| 属性 | 值 |
|------|----|
| 字符数 | 21,459 chars |
| 行数 | 149 lines |
| 载体 | `request.body.instructions` |
| 来源 | transcript `session_meta.base_instructions` |
| viewer 展示 | Trace tab 中归到 `system` 区域 |
| cache 标记 | 本 transcript import record 未暴露 block 级 `cache_control` |

开头结构：

```text
You are Codex, a coding agent based on GPT-5.
You and the user share one workspace...

# Personality
...
# General
...
```

### 2.1 章节结构

这 149 行不是简单身份声明，而是 Codex App 的基础行为规则。主章节包括：

| 章节 | 内容概要 |
|------|----------|
| `# Personality` | Codex 的协作语气、主动性、与用户互动方式 |
| `# General` | 先读代码、优先 `rg`、并行读取文件、尊重现有架构 |
| `## Engineering judgment` | 保守改动、复用 repo 模式、测试覆盖随风险变化 |
| `## Frontend guidance` | 前端设计、交互控件、截图/浏览器验证、视觉资产要求 |
| `## Editing constraints` | ASCII 默认、少写注释、用 `apply_patch`、保护用户改动 |
| `## Special user requests` | review 时以 bug/risk/test gap 为先，简单命令直接执行 |
| `## Autonomy and persistence` | 能完成就端到端完成，避免只给方案 |
| `# Working with the user` | commentary/final 两个沟通通道、进度更新、格式规则 |
| `## Final answer instructions` | 结束回复怎么写、文件链接、测试失败如何说明 |
| `## Intermediary updates` | 工作中怎么向用户汇报、多久更新一次 |

这和 Claude Code（一）里的 `system[0..2]` 不同：Claude Code 把 system prompt 拆成多个 block，并可能在 block 上标 `cache_control`；Codex App 在这份 transcript 里把 base rules 放成一个 `instructions` 字符串。

### 2.2 `instructions` 只是一层规则，不是全部规则

很容易误判的一点：Codex App 的“系统规则”不只在 `instructions`。Turn 1 真正输入给模型的规则还包括第一条 developer message，后者体积甚至更大。

| 规则来源 | Turn 1 位置 | 体积 | 例子 |
|----------|-------------|-----:|------|
| base instructions | `request.body.instructions` | 21,459 chars | 工程协作、编辑约束、前端要求、最终回复格式 |
| developer context | `input[0].content[]` | 45,853 JSON chars | permissions、desktop app context、skills、plugins、memory |
| repo/user rules | `input[1].content[]` | 10,907 JSON chars | `/Users/youngcan/stock/pi` 的 AGENTS.md 与环境 |
| actual user ask | `input[2].content[]` | 106 JSON chars | “怎么理解这个项目 pi最近在社区是真的火” |

所以读 Codex App trace 时，不能只看 `instructions`。真正影响模型行为的是：

```text
instructions
  + developer message blocks
  + user/repo context
  + history input items
  + tool definitions
  + metadata
```

---

## 3. `input[]`：不是 messages，而是 typed event log

Turn 1 的 `input[]` 只有 3 个 items：

| index | type | role | content blocks | JSON chars | 作用 |
|------:|------|------|---------------:|-----------:|------|
| 0 | `message` | `developer` | 7 | 45,853 | App/runtime/developer 注入的规则层 |
| 1 | `message` | `user` | 2 | 10,907 | AGENTS.md + environment_context |
| 2 | `message` | `user` | 1 | 106 | 用户真正提问 |

这里的 `message` 只是 typed input item 的一种。后续 turn 中，`input[]` 会混入 `reasoning`、`function_call`、`function_call_output`、`web_search_call` 等非 message item。

### 3.1 developer message：7 个 input_text blocks

Turn 1 的 developer message 不是一个纯文本块，而是 7 个 `input_text` blocks：

| block | 标签 / 内容 | 文本长度 | 说明 |
|------:|-------------|---------:|------|
| 0 | `<permissions instructions>` | 362 chars | sandbox、network、approval policy |
| 1 | `<app-context>` | 3,507 chars | Codex desktop app 能力、图片/文件、git directive、automations |
| 2 | `<collaboration_mode>` | 966 chars | Default mode、何时 request_user_input |
| 3 | `<apps_instructions>` | 646 chars | Connector/App 触发格式 |
| 4 | `<skills_instructions>` | 20,438 chars | skills 列表、skill roots、如何读取 `SKILL.md` |
| 5 | `<plugins_instructions>` | 2,816 chars | Browser/Chrome/GitHub/Vercel 等 plugin 描述 |
| 6 | `## Memory` | 16,313 chars | memory 决策边界、quick pass、citation 格式 |

结构示意：

```json
{
  "type": "message",
  "role": "developer",
  "content": [
    { "type": "input_text", "text": "<permissions instructions>..." },
    { "type": "input_text", "text": "<app-context>..." },
    { "type": "input_text", "text": "<collaboration_mode>..." },
    { "type": "input_text", "text": "<apps_instructions>..." },
    { "type": "input_text", "text": "<skills_instructions>..." },
    { "type": "input_text", "text": "<plugins_instructions>..." },
    { "type": "input_text", "text": "## Memory..." }
  ]
}
```

这解释了为什么 Codex App 能在同一次模型调用里知道：

- 当前文件系统权限、是否允许网络、是否需要 approval。
- 这是 Codex desktop，不是纯 CLI。
- 图片/文件在 App 里如何渲染。
- 自动化、线程、Git directive 如何使用。
- 哪些 skills/plugins 可用，以及触发 skill 时必须先读 `SKILL.md`。
- 是否应该查 memory，以及 final 里如何加 memory citation。

Claude Code 常把很多动态指令塞进 `<system-reminder>`；这份 Codex App trace 里，更明显的载体是 developer message 的多个 `input_text` blocks。

### 3.2 user message 1：仓库规则 + 环境

`input[1]` 也是 `role=user`，但它不是用户即时提问，而是 Codex App 注入的 workspace/user context：

| block | 内容 | 文本长度 |
|------:|------|---------:|
| 0 | `# AGENTS.md instructions for /Users/youngcan/stock/pi` | 10,403 chars |
| 1 | `<environment_context>` | 182 chars |

`environment_context` 里包含：

```xml
<environment_context>
  <cwd>/Users/youngcan/stock/pi</cwd>
  <shell>zsh</shell>
  <current_date>2026-05-24</current_date>
  <timezone>Asia/Shanghai</timezone>
</environment_context>
```

这说明 AGENTS.md 并不是单独放到 `instructions`；在这份 trace 里，它作为 user-role context block 进入 `input[]`。

### 3.3 user message 2：真正的用户提问

真正的用户输入在 `input[2]`：

```json
{
  "type": "message",
  "role": "user",
  "content": [
    {
      "type": "input_text",
      "text": "怎么理解这个项目 pi最近在社区是真的火\n"
    }
  ]
}
```

对比体积会很直观：

```text
developer context: 45,853 JSON chars
repo/env context : 10,907 JSON chars
actual question  :    106 JSON chars
```

也就是说，Turn 1 不是“用户一句话直接丢给模型”。模型看到的是一大段 App/runtime/workspace 规则，加上一句用户问题。

### 3.4 本 trace 没有图片 input

这份主 trace 的 Turn 1 content blocks 全部是 `input_text`，没有 `input_image` 或 base64 图片。Codex App 当前运行时支持图片/文件，但本文不把“图片如何进入 Codex App raw input”写成主 trace 的确定结论。

---

## 4. `tools[]`：App dynamic tools，不是所有工具

Turn 1 的 `request.body.tools` 只有 3 个：

| tool | description chars | schema properties | 作用 |
|------|------------------:|------------------:|------|
| `codex_app.automation_update` | 1,237 | 14 | 创建/查看/更新/删除 App automations |
| `codex_app.read_thread_terminal` | 178 | 0 | 读取当前 desktop thread terminal 输出 |
| `codex_app.load_workspace_dependencies` | 255 | 0 | 定位 App 打包 runtime 和文档处理依赖 |

这张截图对应 viewer 的 Tools 区域：

![Codex App dynamic tools](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-dynamic-tools.png)

### 4.1 tool schema 形态

每个 tool 都是 Responses function tool：

```json
{
  "type": "function",
  "name": "codex_app.read_thread_terminal",
  "description": "Read the current app terminal output...",
  "parameters": {
    "type": "object",
    "properties": {},
    "additionalProperties": false
  }
}
```

命名规则来自 transcript importer：

```text
namespace + "." + name
```

例如 transcript dynamic tool 里 `namespace=codex_app`、`name=automation_update`，导入后变成 `codex_app.automation_update`。

### 4.2 `automation_update` 的参数

`automation_update` 是三者中唯一有复杂 schema 的工具。它有 14 个 properties：

| 参数 | 类型 | 含义 |
|------|------|------|
| `id` | string | view/update/delete/suggested_update 时定位 automation |
| `mode` | string | `view/create/update/delete/suggested_create/suggested_update` |
| `kind` | string | `cron` 或 `heartbeat` |
| `name` | string | automation 名称 |
| `prompt` | string | automation 执行的任务描述 |
| `rrule` | string | RRULE schedule |
| `cwds` | string or array | cron automation 的 workspace dirs |
| `destination` | string | heartbeat 目标，常见为 thread |
| `executionEnvironment` | string | cron automation 的 local/worktree 环境 |
| `localEnvironmentConfigPath` | string or null | worktree setup config |
| `model` | string | cron automation 使用模型 |
| `reasoningEffort` | string | reasoning effort |
| `targetThreadId` | string | heartbeat target thread id |
| `status` | string | `ACTIVE` 或 `PAUSED` |

注意这里 `required=[]`，但 description 写了大量“条件必填”规则。例如 `kind` 在 create/update/suggested_create/suggested_update 时必须有；`id` 在 view/update/delete 时必须有。这类规则不是 JSON Schema 强约束，而是靠 tool description 让模型遵守。

### 4.3 为什么 `exec_command` 不在 `tools[]`

Turn 1 output 明明调用了 4 次 `exec_command`，但 Turn 1 `tools[]` 里没有 `exec_command` schema。这是 Codex App trace 的一个重要读法：

```text
request.body.tools[]        ← App dynamic tools
response.body.output[]      ← 实际发生的 runtime tool calls
下一轮 request.body.input[] ← function_call + function_call_output 历史
```

本 trace 中实际出现的 runtime calls：

| item / tool | output 调用次数 | 出现位置 |
|-------------|----------------:|----------|
| `function_call(name=exec_command)` | 12 | `response.body.output[]` |
| `function_call(name=write_stdin)` | 1 | `response.body.output[]` |
| `web_search_call` | 3 | `response.body.output[]` |
| `codex_app.*` | 0 | 本 trace 未实际调用 |

所以读 Codex App trace 不能只看 Tools 区。Tools 区回答“App 额外暴露了什么能力”，Output 区才回答“模型这一轮实际要求 runtime 做了什么”。

---

## 5. Response output：不是一段 assistant 文本

Turn 1 的 `response.body.output` 有 9 个 items，总计约 11,433 JSON chars：

| 顺序 | type | 关键字段 | 说明 |
|-----:|------|----------|------|
| 0 | `reasoning` | `encrypted_content` | 加密 reasoning，无法还原明文 |
| 1 | `message` | `role=assistant`, `phase=commentary` | 给用户可见的进度/回答 |
| 2 | `reasoning` | `encrypted_content` | 第二段 reasoning 状态 |
| 3 | `web_search_call` | `status=completed`, `action.type=search` | 搜索 `pi` 项目信息 |
| 4 | `reasoning` | `encrypted_content` | 第三段 reasoning 状态 |
| 5 | `function_call` | `name=exec_command` | 扫 README/package 文件 |
| 6 | `function_call` | `name=exec_command` | 查看 git remote |
| 7 | `function_call` | `name=exec_command` | 读取 README |
| 8 | `function_call` | `name=exec_command` | 读取 package.json |

### 5.1 assistant message item

Turn 1 的可见 assistant message 是 commentary phase：

```json
{
  "type": "message",
  "role": "assistant",
  "phase": "commentary",
  "content": [
    {
      "type": "output_text",
      "text": "我先直接回答：pi 可以理解成一个面向真实开发工作的开源 coding agent/CLI 项目..."
    }
  ]
}
```

这和最终回答不同。Codex App 一轮 response 可以先向用户说一句阶段性判断，同时继续发 web search / shell 工具调用。

### 5.2 reasoning item

reasoning item 形态：

```json
{
  "type": "reasoning",
  "summary": [],
  "content": null,
  "encrypted_content": "gAAAAABq..."
}
```

Turn 1 有 3 个 reasoning items，`encrypted_content` 合计约 9,768 chars。usage 里显示 `reasoning_output_tokens=1,167`。这能证明 reasoning 参与了 output 和 token 统计，但不能读出 reasoning 明文。

### 5.3 web_search_call item

Turn 1 的 web search：

```json
{
  "type": "web_search_call",
  "status": "completed",
  "action": {
    "type": "search",
    "queries": [
      "earendil-works pi-mono GitHub pi coding agent",
      "github earendil-works pi-mono"
    ]
  }
}
```

它不是普通 function tool。raw item type 就是 `web_search_call`，viewer 会为了统一 tool 视角把它放进工具调用展示。

### 5.4 function_call item

Turn 1 的 4 个 shell calls 都是 Responses `function_call` item：

```json
{
  "type": "function_call",
  "name": "exec_command",
  "call_id": "call_XxAzH2DddJ6p6xWTQbb2YtCi",
  "arguments": "{\"cmd\":\"pwd && rg --files ...\",\"workdir\":\"/Users/youngcan/stock/pi\",...}"
}
```

4 个调用分别是：

| call | 目的 | arguments 关键字段 |
|------|------|--------------------|
| `call_XxAz...` | 扫 README/package/CONTRIBUTING 文件 | `cmd`, `workdir`, `yield_time_ms`, `max_output_tokens` |
| `call_JE8...` | 查看 git remote | `cmd`, `workdir`, `yield_time_ms`, `max_output_tokens` |
| `call_M1n...` | 读取 README 前 240 行 | `cmd`, `workdir`, `yield_time_ms`, `max_output_tokens` |
| `call_QBS...` | 读取 package.json 前 220 行 | `cmd`, `workdir`, `yield_time_ms`, `max_output_tokens` |

这说明模型在同一轮里既输出了用户可见文字，又发起了搜索和 4 个本地命令。Codex App 的 response 不是“一个字符串”，而是一个多 item 执行计划。

---

## 6. Turn 1 → Turn 2：上下文如何增长

Turn 2 的 `request.body.input` 从 3 个 items 增长到 16 个 items。

增长公式很直观：

```text
Turn 1 input 原始 3 items
  + Turn 1 output 的 9 items
  + Turn 1 本地工具执行后的 4 个 function_call_output
= Turn 2 input 的 16 items
```

Turn 2 input 分布：

| item type | 数量 |
|-----------|-----:|
| `message(role=developer)` | 1 |
| `message(role=user)` | 2 |
| `reasoning` | 3 |
| `message(role=assistant)` | 1 |
| `web_search_call` | 1 |
| `function_call(exec_command)` | 4 |
| `function_call_output` | 4 |

### 6.1 function_call 回放

上一轮模型发出的 `function_call` 会原样成为下一轮 input 的历史 item：

```json
{
  "type": "function_call",
  "name": "exec_command",
  "call_id": "call_M1no0jQREJkRDOHbpSDeIMpf",
  "arguments": "{\"cmd\":\"sed -n '1,240p' README.md\",...}"
}
```

### 6.2 function_call_output 回填

本地 runtime 执行后，结果以 `function_call_output` 进入下一轮 input：

```json
{
  "type": "function_call_output",
  "call_id": "call_M1no0jQREJkRDOHbpSDeIMpf",
  "output": "Chunk ID: f08fc2\nWall time: 0.0000 seconds\nProcess exited with code 0\n..."
}
```

输出文本有统一 wrapper：

| 字段 / 行 | 作用 |
|-----------|------|
| `Chunk ID` | 本地命令输出块标识 |
| `Wall time` | 命令耗时 |
| `Process exited with code` | 退出码 |
| `Original token count` | 工具输出 token 估算 |
| `Output:` | 真正 stdout/stderr 内容 |

4 个工具结果大小：

| call | output 长度 | 内容 |
|------|------------:|------|
| `call_XxAz...` | 1,044 chars | 文件列表 |
| `call_JE8...` | 212 chars | git remote |
| `call_M1n...` | 4,787 chars | README 内容 |
| `call_QBS...` | 2,767 chars | package.json 内容 |

### 6.3 viewer 为什么显示 `tool_result`

raw transcript / Responses shape 里是：

```json
{ "type": "function_call_output", "call_id": "call_...", "output": "..." }
```

viewer 为了统一 Claude / OpenAI / Gemini 等 agent 的显示，会在 Trace tab 里把它归一化成类似：

```json
{
  "role": "tool",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "call_...",
      "content": "..."
    }
  ]
}
```

这张截图展示的就是归一化后的输入视图：

![Codex App tool result input](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-tool-result-input.png)

所以阅读 viewer 时要记住一层映射：

| raw Responses item | viewer 通用展示 |
|--------------------|----------------|
| `function_call` | `tool_use` |
| `function_call_output` | `tool_result` |
| `message(role=assistant)` | assistant message |
| `web_search_call` | tool/search event |

---

## 7. Usage：token/cache/reasoning 怎么读

Turn 1 usage：

| 字段 | 数值 | 说明 |
|------|-----:|------|
| `input_tokens` | 30,903 | 本轮输入 token |
| `cache_read_input_tokens` | 4,992 | 命中 prompt cache 的输入 |
| `output_tokens` | 1,471 | 本轮输出 token |
| `reasoning_output_tokens` | 1,167 | reasoning token |
| `total_tokens` | 32,374 | input + output |

这个 usage 来自 transcript 的 `event_msg(token_count)`，导入后写入 `response.body.usage`。

### 7.1 体积来源

Turn 1 request/response 序列化体积：

| 部分 | JSON chars |
|------|-----------:|
| request body | 83,939 |
| `instructions` | 21,459 |
| `input[]` | 56,872 |
| `tools[]` | 5,208 |
| response body | 11,702 |
| `response.output[]` | 11,433 |

Turn 1 最大的不是用户提问，而是 developer context 和 repo context。用户真正问题只有 21 个汉字左右，但模型输入已经有 30K tokens。

### 7.2 cache read 的含义

Turn 1 已经有 4,992 cached input tokens，说明即使是这个 session 的第一条导入 record，底层运行时仍可能复用一部分稳定前缀。到 Turn 6，cache read 达到 51,584 / 52,141 input tokens，这在 [（四）上下文增长、Token 与 Cache](Codex-App-Context-4) 展开。

但 page 1 只需要记住一点：**大上下文不等于每轮都全价重算，要同时看 input_tokens 和 cache_read_input_tokens**。

---

## 8. 与 Claude Code 请求结构对比

同样是 coding agent，Claude Code（一）里拆的是 Anthropic Messages API；Codex App（一）拆的是 Responses-style record。两者不能直接套字段。

| 维度 | Claude Code | Codex App transcript import |
|------|-------------|-----------------------------|
| 主请求形态 | `POST /v1/messages?beta=true` | `CODEX_APP_TRANSCRIPT /v1/responses` |
| 基础规则 | `system[]` blocks | `instructions` string |
| 动态上下文 | `messages[]` | typed `input[]` event log |
| 工具定义 | `tools[]`，包含 Bash/Read/Edit/Task 等完整工具 | `tools[]` 只见 App dynamic tools |
| 工具调用 | assistant `tool_use` block | output `function_call` item |
| 工具结果 | user `tool_result` block | input `function_call_output` item |
| web search | tool 或独立能力，取决于 Claude Code trace | `web_search_call` item |
| reasoning | `thinking` block 或相关字段 | `reasoning` item，多为 `encrypted_content` |
| 停止/循环线索 | `stop_reason=tool_use/end_turn` | output item 里是否有 `function_call`，以及后续 input 是否有 output |
| raw 网络证据 | proxy trace 可直接看到 HTTP/SSE | 本 trace 是 transcript import，raw 网络需 CDP |

最容易踩的坑：

1. 不要把 Codex App viewer 里的 `system` 展示理解成 raw `system[]`。
2. 不要把 `tools[]` 当成所有 runtime tools 的全集。
3. 不要把 viewer 的 `tool_use/tool_result` 展示名当成 raw item type。
4. 不要用 Codex CLI 的 WebSocket/compact 结论直接套到 Codex App transcript。

---

## 9. 读 Codex App 请求的推荐顺序

读一条 Codex App trace，可以按这个顺序：

1. 先看外层 metadata：`transport`、`method`、`upstream_base_url`，确认是不是 transcript import。
2. 看 `request.body.type/model/metadata`：确认 Responses shape、模型、session/source/cwd。
3. 看 `instructions`：基础规则层。
4. 看 `input[0]` developer blocks：permissions、App context、skills/plugins/memory。
5. 看 user context：AGENTS.md、environment_context、真正用户输入。
6. 看 `tools[]`：App dynamic tools，而不是 runtime shell tools。
7. 看 `response.output[]`：reasoning、message、web_search_call、function_call。
8. 用 `call_id` 串到下一轮 `function_call_output`。
9. 最后看 usage：input/cache/output/reasoning。

---

## 10. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| Codex App transcript 可导入并映射为 `response.create` shape | Turn 1-7 raw JSONL / viewer | ✅ 确定 |
| Turn 1 `instructions` 是 21,459 chars 的单字符串 | `request.body.instructions` | ✅ 确定 |
| Turn 1 developer message 有 7 个 `input_text` blocks | `request.body.input[0]` | ✅ 确定 |
| AGENTS.md / environment_context 以 user-role context 进入 input | `request.body.input[1]` | ✅ 确定 |
| Turn 1 `tools[]` 只有 3 个 `codex_app.*` dynamic tools | `request.body.tools` | ✅ 确定 |
| Turn 1 output 同时包含 assistant message、web_search_call、4 个 exec_command | `response.body.output` | ✅ 确定 |
| Turn 2 input = Turn 1 input + output + tool outputs | Turn 1/2 item 对比 | ✅ 确定 |
| viewer 的 `tool_use/tool_result` 是 raw item 的归一化展示 | raw JSONL + viewer 截图 | ✅ 确定 |
| raw 网络请求一定与 import record 完全一致 | 本 trace 不是 CDP raw capture，不能确认 | ⚠️ 需 CDP |
| reasoning 明文可从 transcript 还原 | 不能；只有 encrypted_content | ✅ 确定 |

---

## 上一篇 / 下一篇

上一页：[系列索引](Codex-App-Context-Index)

下一篇：[（二）Agent Loop 与工具回填](Codex-App-Context-2)
