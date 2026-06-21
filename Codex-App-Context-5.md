# Codex App 工作机制（五）：Tools 与 App 动态能力

> 本文区分 Codex App 的两层工具：`request.body.tools[]` 里的 App dynamic tools，以及 `response.body.output[]` 里实际发生的 runtime action。
>
> 这篇对应 Claude Code 的 Skills / MCP 章节读法：不要只看工具清单，要看工具如何进入请求、如何被调用、结果如何回填。
>
> **系列目录**：
> - [（一）请求结构全解](Codex-App-Context-1)
> - [（二）Agent Loop 与工具回填](Codex-App-Context-2)
> - [（三）本地 Transcript 导入机制](Codex-App-Context-3)
> - [（四）上下文增长、Token 与 Cache](Codex-App-Context-4)
> - **（五）Tools 与 App 动态能力** ← 本文
> - [（六）Instructions 与运行时规则](Codex-App-Context-6)
> - [（七）Task、线程与后台能力](Codex-App-Context-7)
> - [（八）CDP 旁路与 WebSocket 证据](Codex-App-Context-8)
> - [（九）复盘方法与 Known Gaps](Codex-App-Context-9)

---

## 一句话总结

Codex App 里至少有两层工具：

```text
request.body.tools[]       ← App dynamic tools，模型可见的工具定义
response.body.output[]     ← 实际调用的 runtime action
```

主 trace Turn 1 的 `tools[]` 有 12 个 `codex_app.*` 工具；但 Turn 1 实际调用的是 3 个 `exec_command`。

这不是矛盾。它说明“工具定义平面”和“实际执行平面”不是同一个列表。

![Codex App Turn 1 output](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-viewer-turn1-calls.png)

---

## 1. tools[] 里有什么

主 trace Turn 1 的 `request.body.tools[]` 有 12 个：

| tool | 能力 |
|------|------|
| `codex_app.automation_update` | 创建/更新/查看/删除 automation、reminder、monitor、heartbeat |
| `codex_app.read_thread_terminal` | 读取当前 Codex desktop thread 的 terminal 输出 |
| `codex_app.load_workspace_dependencies` | 定位 App 打包的 Node/Python/文档处理依赖 |
| `codex_app.fork_thread` | fork 当前或指定 Codex thread |
| `codex_app.handoff_thread` | 移交 thread 及其 git state |
| `codex_app.create_thread` | 显式创建新 thread |
| `codex_app.list_threads` | 列出/搜索最近 threads |
| `codex_app.read_thread` | 读取一个 thread 的最近状态和 turn summary |
| `codex_app.send_message_to_thread` | 给已有 thread 发送 follow-up prompt |
| `codex_app.set_thread_pinned` | pin / unpin thread |
| `codex_app.set_thread_archived` | archive / unarchive thread |
| `codex_app.set_thread_title` | 重命名 thread |

这些工具来自 transcript 的 `session_meta.dynamic_tools`，导入时会统一成 Responses tool 格式：

```json
{
  "type": "function",
  "name": "codex_app.create_thread",
  "description": "...",
  "parameters": {
    "type": "object",
    "properties": {}
  }
}
```

命名规则：

```text
namespace + "." + name
```

例如：

```text
namespace = codex_app
name      = create_thread
tool name = codex_app.create_thread
```

---

## 2. output 里实际调用了什么

主 trace 的实际 runtime calls 主要是：

| action | 调用次数 | 说明 |
|--------|---------:|------|
| `exec_command` | 1,450 | 本地 shell / PTY 执行 |
| `write_stdin` | 307 | 对已有 session 输入或 poll |
| `js` | 18 | Node/Browser 侧 JS 执行 |
| `view_image` | 9 | 查看本地图片 |
| `update_plan` | 4 | 更新计划 |
| `_create_pull_request` | 1 | 创建 PR |
| `update_goal` | 1 | 更新 goal 状态 |

注意：这些名字不一定出现在 `request.body.tools[]` 里。

读法：

```text
tools[] 告诉你 App 暴露了哪些动态能力
output[] 告诉你这一轮模型实际发起了哪些动作
```

所以第 2 章说的 agent loop，一定要看 `response.body.output[]`。

---

## 3. 为什么 tools[] 不等于全部 runtime 工具

Codex App 的运行环境不只是模型请求体。

它还有桌面 App、thread、terminal、浏览器、图片查看、计划状态、git/PR 操作等本地能力。

可以分成三层：

| 层 | 例子 | 在 trace 里怎么看 |
|----|------|-------------------|
| App dynamic tools | `codex_app.create_thread`、`codex_app.read_thread` | `request.body.tools[]` |
| Runtime function calls | `exec_command`、`write_stdin`、`view_image` | `response.body.output[].type=function_call` |
| Built-in typed events | `web_search_call`、`reasoning`、`message` | `response.body.output[].type` |

viewer 可能会把它们都放进“tool/use”视角展示，但 raw item type 不一样。

---

## 4. `exec_command` 调用形态

Turn 1 的 `exec_command`：

```json
{
  "type": "function_call",
  "name": "exec_command",
  "call_id": "call_kL48GiOmxdX2R6uxH6DqTz0o",
  "arguments": "{\"cmd\":\"git status --short --branch\",\"workdir\":\"/Users/youngcan/claude-tap\",...}"
}
```

几个字段：

| 字段 | 含义 |
|------|------|
| `type=function_call` | 这是普通 function action |
| `name=exec_command` | 本地 runtime 要执行 shell 命令 |
| `arguments` | JSON 字符串，里面有 `cmd/workdir/yield_time_ms/max_output_tokens` |
| `call_id` | 后续 `function_call_output` 的配对键 |

结果回填见 Turn 2：

![Codex App Turn 2 call_id 回填](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-viewer-turn2-callid-output.png)

---

## 5. `write_stdin` 调用形态

`write_stdin` 用于已经存在的 terminal session。

Turn 64：

```json
{
  "session_id": 23574,
  "chars": "",
  "yield_time_ms": 30000,
  "max_output_tokens": 60000
}
```

![Codex App Turn 64 write_stdin](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-viewer-turn64-write-stdin.png)

`chars=""` 时，多数是在 poll：

```text
等 30 秒
  → 看 session_id=23574 有没有新输出
  → 如果命令还没结束，下一轮继续 poll
```

如果 `chars` 不是空字符串，它也可以向进程输入文本，比如 Ctrl-C、确认字符、交互命令等。

---

## 6. App dynamic tools 的调用链

如果模型调用 `codex_app.create_thread`，trace 应该长这样：

```text
request.body.tools[]
  contains codex_app.create_thread

response.body.output[]
  function_call(name="codex_app.create_thread", call_id="...")

next request.body.input[]
  function_call_output(call_id="...")
```

本主 trace 里，12 个 `codex_app.*` 工具被注册了，但没有实际调用。

这点要写清楚：

| 说法 | 对不对 |
|------|--------|
| “这轮模型能看到 12 个 App tools” | 对 |
| “这轮实际调用了 create_thread” | 不对 |
| “App tools 和 runtime tools 是两层能力” | 对 |

---

## 7. 和 Claude Code Skills 的差异

Claude Code Skills 更像“按需展开的文件包”：

```text
发现 SKILL.md
  → prompt 里出现 skill 列表
  → 触发后读取 SKILL.md
  → 按 skill 指令执行
```

Codex App dynamic tools 更像“App 当前能力清单”：

```text
session_meta.dynamic_tools
  → request.body.tools[]
  → 模型可直接 function_call
```

对比：

| 维度 | Claude Code Skills | Codex App dynamic tools |
|------|--------------------|-------------------------|
| 来源 | 文件系统 skill 包 | App runtime 暴露 |
| 进入请求方式 | prompt/工具说明组合 | `request.body.tools[]` |
| 调用形态 | 通常仍落到 Read/Bash 等工具 | `function_call(name=codex_app.*)` |
| 适合表达 | 工作流知识、操作步骤 | App 状态、thread、automation、依赖定位 |

---

## 8. 和 MCP 的差异

MCP 工具通常会带 server 命名空间，例如：

```text
mcp__github__list_pull_requests
mcp__filesystem__read_file
```

Codex App dynamic tools 是 App 自己暴露的：

```text
codex_app.read_thread
codex_app.send_message_to_thread
```

本主 trace 没有 MCP server 连接证据。因此不能用它证明 Codex App MCP 的完整机制。

读 MCP 证据时要找：

```text
tools[] 中出现 mcp__... tool
  → output[] 调用对应 function_call
  → input[] 回填 function_call_output
```

---

## 9. 工具读法速查

| 想知道什么 | 看哪里 |
|------------|--------|
| 模型这一轮可见哪些 App 工具 | `request.body.tools[]` |
| 本轮实际调用了什么 | `response.body.output[]` |
| shell 命令参数 | `function_call.arguments.cmd` |
| 长命令是否在 poll | `write_stdin.arguments.session_id` |
| 工具结果 | 下一轮 `function_call_output` |
| App thread 能力是否可用 | `tools[].name` 是否有 `codex_app.*thread*` |
| MCP 是否出现 | `tools[].name` 是否有 `mcp__...` |

一句话：

```text
Codex App 的 tools[] 是能力菜单。
真正的 agent loop 要看 output[] 里实际点了哪道菜。
```

---

## 上一篇 / 下一篇

上一篇：[（四）上下文增长、Token 与 Cache](Codex-App-Context-4)

下一篇：[（六）Instructions 与运行时规则](Codex-App-Context-6)

回到 [系列索引](Codex-App-Context-Index)。
