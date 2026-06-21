# Codex App 工作机制（七）：Task、线程与后台能力

> 本文讲 Codex App 的 App 能力层：automation、thread、terminal、workspace dependency。
>
> 对应 Claude Code 的 Task / Plan / Agent 子代理几篇：重点不是“模型说它会后台做”，而是看有没有 App tool、有没有 function_call、有没有 result。
>
> **系列目录**：
> - [（一）请求结构全解](Codex-App-Context-1)
> - [（二）Agent Loop 与工具回填](Codex-App-Context-2)
> - [（三）本地 Transcript 导入机制](Codex-App-Context-3)
> - [（四）上下文增长、Token 与 Cache](Codex-App-Context-4)
> - [（五）Tools 与 App 动态能力](Codex-App-Context-5)
> - [（六）Instructions 与运行时规则](Codex-App-Context-6)
> - **（七）Task、线程与后台能力** ← 本文
> - [（八）CDP 旁路与 WebSocket 证据](Codex-App-Context-8)
> - [（九）复盘方法与 Known Gaps](Codex-App-Context-9)

---

## 一句话总结

Codex App 的后台/线程能力主要通过 `codex_app.*` dynamic tools 暴露。

主 trace Turn 1 能看到这些工具定义：

```text
automation_update
read_thread_terminal
load_workspace_dependencies
fork_thread
handoff_thread
create_thread
list_threads
read_thread
send_message_to_thread
set_thread_pinned
set_thread_archived
set_thread_title
```

但“工具可见”不等于“工具已调用”。要证明实际发生，必须看到 `response.body.output[]` 里的 `function_call` 和后续 `function_call_output`。

---

## 1. Codex App 的 App 能力层

可以按能力分组：

| 分组 | tools |
|------|-------|
| Automation | `codex_app.automation_update` |
| 当前 thread terminal | `codex_app.read_thread_terminal` |
| workspace runtime | `codex_app.load_workspace_dependencies` |
| thread 创建/派生 | `codex_app.create_thread`、`codex_app.fork_thread` |
| thread handoff | `codex_app.handoff_thread` |
| thread 查询/读取 | `codex_app.list_threads`、`codex_app.read_thread` |
| thread 通信 | `codex_app.send_message_to_thread` |
| thread 元数据 | `set_thread_pinned`、`set_thread_archived`、`set_thread_title` |

这些工具解释了 Codex App 和纯 CLI agent 的差异：

```text
它不只是一个命令行 loop。
它还知道当前 desktop thread、sidebar threads、thread terminal、App automation。
```

---

## 2. automation_update：后台/定时入口

`codex_app.automation_update` 覆盖：

| 用户说法 | 可能动作 |
|----------|----------|
| remind me | 创建 reminder |
| follow up later | 创建 follow-up |
| every day / recurring | 创建 recurring automation |
| monitor / keep an eye on | 创建 monitor |
| continue this thread later | 创建 heartbeat / thread wakeup |
| update/delete existing automation | 查找并修改已有 automation |

读 trace 时要找：

```text
function_call(name="codex_app.automation_update")
  → arguments.action / schedule / prompt / thread target
  → function_call_output
```

只有 tool definition，不能说明 automation 已经创建。

---

## 3. thread tools：不是 Claude Code Agent tool

Claude Code 第九篇里的 Agent 子代理，是模型发 `Agent` tool_use，客户端启动一个子 loop，再把 summary 折回主 loop。

Codex App 的 thread tools 是另一种东西：

```text
create_thread / fork_thread / handoff_thread
read_thread / send_message_to_thread
```

它们操作的是 Codex App 的 desktop thread。

对比：

| 维度 | Claude Code Agent 子代理 | Codex App thread tools |
|------|--------------------------|------------------------|
| 入口 | `Agent` tool_use | `codex_app.create_thread` 等 |
| 运行位置 | 子 agent loop | Codex App thread |
| 返回主 loop | Agent tool_result summary | function_call_output + App thread state |
| UI 形态 | CLI/TUI 子任务 | Codex App sidebar/thread |
| 证据 | Sonnet 子循环、messages 折返 | thread tool call + thread id/output |

所以不要把 Codex App thread tool 写成 Claude Code Agent 的同构实现。

---

## 4. create_thread / fork_thread / handoff_thread

这三个名字很像，但语义不同：

| tool | 语义 |
|------|------|
| `create_thread` | 用户明确要求新建独立 thread 时使用 |
| `fork_thread` | 从当前或指定 thread 派生一个同状态副本 |
| `handoff_thread` | 把另一个 thread 及其 git state 移到 checkout/worktree |

读证据时看三件事：

```text
tools[] 里有对应 definition
  ↓
response.output[] 里实际调用
  ↓
output 里返回 thread id / pending worktree id / state
```

如果最终答复里出现类似 directive：

```text
::created-thread{threadId="..."}
```

那是 UI/host 层提示用户“真的创建了 thread”。没有这个或没有 function output，就不要说创建成功。

---

## 5. read_thread / send_message_to_thread

这两个是跨 thread 观察和驱动：

| tool | 用途 |
|------|------|
| `list_threads` | 找 thread |
| `read_thread` | 读 thread 近期状态、turn summary |
| `send_message_to_thread` | 给已有 thread 发 follow-up prompt |

这类能力很适合长任务拆分：

```text
主 thread 发现需要并行调查
  → create/fork thread
  → send_message_to_thread
  → read_thread 检查进度
  → 汇总回主 thread
```

本主 trace 注册了这些工具，但没有实际调用。它只能证明 Codex App 当前有这些能力入口，不能证明具体 thread 协作流程。

---

## 6. read_thread_terminal vs exec_command

这两个经常容易混。

| 工具 | 做什么 |
|------|--------|
| `exec_command` | 启动/执行一个命令 |
| `write_stdin` | 对已有命令 session 输入或 poll |
| `codex_app.read_thread_terminal` | 读取当前 desktop thread 的 terminal 输出 |

`read_thread_terminal` 不负责执行命令。它更像“看当前 App terminal 屏幕”。

在调试场景里它的价值是：

```text
用户说“看一下现在终端跑到哪了”
  → read_thread_terminal
  → 根据终端输出决定是否继续 poll / stop / debug
```

---

## 7. load_workspace_dependencies

这个工具定位 App 打包好的 runtime 路径：

```text
Node.js
Python
spreadsheet / slides / Word / PDF 处理库
```

它不是用户项目的依赖扫描工具，也不是 `pip install`。

适合的场景：

| 场景 | 为什么需要它 |
|------|--------------|
| 编辑 `.docx` | 需要知道 App 打包的文档处理库 |
| 操作 spreadsheet | 需要稳定的 Python/Node 依赖 |
| 生成 PDF / slides | 不直接假设系统环境 |

这解释了 Codex App 在文件类任务里为什么可能先调用 `load_workspace_dependencies`。

---

## 8. 和 Plan Mode 的关系

Claude Code 有 `EnterPlanMode / ExitPlanMode` 这类明确工具。

Codex App 主 trace 里没有同名 Plan Mode tool。它的计划状态更多体现在：

```text
developer instructions
update_plan runtime action
assistant commentary
thread/automation tools
```

因此读 Codex App Plan/Task 时不要只搜 `PlanMode`。

更实际的搜索词：

```text
update_plan
automation_update
create_thread
send_message_to_thread
read_thread
```

---

## 9. 本 trace 的边界

主 trace 能证明：

| 能证明 | 证据 |
|--------|------|
| App tools 注册了 12 个 thread/automation 相关工具 | Turn 1 `request.body.tools[]` |
| 本任务实际主要用了 shell/poll/image/js 等 runtime tools | `response.output[]` function_call 分布 |
| `write_stdin` 能持续 poll 长命令 | Turn 64–67 |

主 trace 不能证明：

| 不能证明 | 需要什么 |
|----------|----------|
| create_thread 实际创建成功 | `codex_app.create_thread` call + output |
| automation 实际创建成功 | `automation_update` call + output |
| 多 thread handoff 的完整生命周期 | handoff call + App thread 状态 |
| Claude Code Agent 子代理同构 | 机制不同，不能套用 |

---

## 10. 读后台能力的顺序

1. 先看 `request.body.tools[]` 有没有 `codex_app.*`。
2. 再看 `response.body.output[]` 有没有实际 function call。
3. 有 call 就记 `call_id`。
4. 去下一轮 `input[]` 找 `function_call_output`。
5. 如果涉及 thread，看输出里有没有 thread id / pending worktree id。
6. 如果涉及 automation，看输出里有没有创建/更新结果。

一句话：

```text
Codex App 的后台能力以 App tools 形式暴露。
是否真的发生，要看 function_call 和 function_call_output。
```

---

## 上一篇 / 下一篇

上一篇：[（六）Instructions 与运行时规则](Codex-App-Context-6)

下一篇：[（八）CDP 旁路与 WebSocket 证据](Codex-App-Context-8)

回到 [系列索引](Codex-App-Context-Index)。
