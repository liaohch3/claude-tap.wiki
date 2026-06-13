# Codex App 工作机制（七）：Task、线程与后台能力

> 本文解释本 trace 中能看到的 Codex App 桌面能力：automation、thread terminal、workspace dependency。它们出现在 App dynamic tools 层，而不是本轮实际都被调用。
> 数据来源：`request.body.tools` 与 viewer Tools 区块。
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

Codex App 在 agent runtime 旁边还有 App 能力层：automation、thread terminal、workspace dependency。模型能看到这些工具定义，但是否调用要看任务需要；本 trace 中它们被注册了，但没有实际调用 `codex_app.*`。

---

## 1. App tools 截图

![Codex App dynamic tools](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-dynamic-tools.png)

3 个工具分别对应三类 App 能力：

| 工具 | 能力 |
|------|------|
| `codex_app.automation_update` | 递归任务、提醒、heartbeat、monitor |
| `codex_app.read_thread_terminal` | 当前 desktop thread 的 terminal 输出 |
| `codex_app.load_workspace_dependencies` | App 打包 runtime 和文档处理依赖 |

---

## 2. automation_update：后台/定时能力

description 明确覆盖：

| 触发语义 | 行为 |
|----------|------|
| reminder / follow-up | 创建提醒 |
| recurring run | 创建周期任务 |
| monitor / keep an eye on it | 创建监控 |
| continue this thread later | 优先 heartbeat |
| existing automation | inspect `$CODEX_HOME/automations/*/automation.toml` |

这说明 Codex App 的 Task/后台能力不是简单自然语言承诺，而是有具体 App tool 承载。

---

## 3. read_thread_terminal：线程内 terminal 观察

`codex_app.read_thread_terminal` 的作用是读取当前 Codex desktop thread 的 terminal 输出。它不是 shell 执行工具，而是 App 状态读取工具。

对比：

| 工具 | 作用 |
|------|------|
| `exec_command` | 执行新命令或创建 terminal session |
| `write_stdin` | 向已有 terminal session 写入 / poll |
| `codex_app.read_thread_terminal` | 读取 App 当前 thread terminal 画面 |

本 trace 实际用了 `exec_command` 和 `write_stdin`，没有调用 `codex_app.read_thread_terminal`。

---

## 4. load_workspace_dependencies：App 打包 runtime

description 显示它用于定位 Codex desktop thread 中配置好的依赖路径，包括 Node.js、Python，以及处理 spreadsheet / slide / Word / PDF 的库。

这解释了为什么 Codex App 可以在某些文件任务中先调用依赖定位工具，而不是直接假设系统 Python / Node 环境。

---

## 5. 线程 / 子代理边界

本 trace 的 `tools[]` 没有 `create_thread`、`handoff_thread`、`send_message_to_thread` 这类工具；也没有 output 调用任何线程工具。因此不能用本 trace 证明子代理或多线程 handoff 的实际执行过程。

在更高版本 Codex App 中，线程工具可能会出现在 dynamic tools 里；那需要另取 trace，按以下证据链验证：

```text
tools[] 中出现 codex_app.create_thread / handoff_thread
  ↓
response.output[] 出现对应 function_call
  ↓
下一轮 input[] 出现 function_call_output
  ↓
Dashboard / App 线程列表发生对应变化
```

---

## 6. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| 本 trace 注册了 automation / terminal / dependency 三个 App tools | viewer Tools 区块 | ✅ 确定 |
| `automation_update` 是后台任务能力入口 | tool description | ✅ 确定 |
| 本 trace 实际调用了 `codex_app.*` 工具 | 未调用，不能这么写 | ✅ 确定 |
| Codex App 子代理 / handoff 机制 | 本 trace 未观测 | ❓ 未知 |
| App tools 是普通 shell tools | 不成立，属于 App 状态/能力平面 | ✅ 确定 |

---

## 上一篇 / 下一篇

上一篇：[（六）Instructions 与运行时规则](Codex-App-Context-6)

下一篇：[（八）CDP 旁路与 WebSocket 证据](Codex-App-Context-8)
