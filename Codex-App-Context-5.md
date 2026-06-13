# Codex App 工作机制（五）：Tools 与 App 动态能力

> 本文区分 Codex App 的两类工具：`tools[]` 中的 App dynamic tools，以及 output event log 中实际调用的 runtime tools。
> 数据来源：Turn 1-7 的 `request.body.tools`、`response.body.output` 和 viewer Tools 区块。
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

Codex App 的 `tools[]` 不是“所有可执行工具”的列表，而是 App 注入给模型的动态工具平面。本 trace 的 `tools[]` 只有 3 个 `codex_app.*`，但实际 output 中还调用了 `exec_command`、`write_stdin` 和 `web_search_call`。

---

## 1. viewer 中的 App dynamic tools

![Codex App dynamic tools](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-dynamic-tools.png)

本 trace 每轮 `tools[]` 都是同一组 3 个：

| tool | description 摘要 |
|------|------------------|
| `codex_app.automation_update` | 创建、更新、查看、删除 Codex App automations / heartbeat |
| `codex_app.read_thread_terminal` | 读取当前 desktop thread 的 terminal 输出 |
| `codex_app.load_workspace_dependencies` | 定位 App 打包的 Node/Python/文档处理依赖 |

命名规则来自 transcript import：

```text
namespace + "." + name
```

例如 namespace=`codex_app`、name=`automation_update` → `codex_app.automation_update`。

---

## 2. runtime tools 不一定出现在 `tools[]`

本 trace 实际 output 调用：

| tool / item | output 调用次数 | 说明 |
|-------------|----------------:|------|
| `exec_command` | 12 | 本地 shell 执行 |
| `write_stdin` | 1 | 对已有 terminal session 写入 / poll |
| `web_search_call` | 3 | OpenAI/Codex 内置搜索事件 |

这些并没有作为 `codex_app.*` dynamic tools 出现在 `tools[]`。因此读 trace 时要分两步：

1. 看 `request.body.tools`：App 额外注入了哪些工具。
2. 看 `response.body.output`：模型本轮实际调用了哪些工具。

---

## 3. `exec_command` 的调用形态

典型 output：

```json
{
  "type": "function_call",
  "name": "exec_command",
  "arguments": "{\"cmd\":\"sed -n '1,240p' README.md\",\"workdir\":\"/Users/...\",\"yield_time_ms\":1000}",
  "call_id": "call_..."
}
```

这说明工具执行仍由本地 runtime 完成，模型只输出结构化调用请求；本地执行结果再写回 transcript。

---

## 4. `web_search_call` 是特殊 item

Turn 4 output 中 `web_search_call` 和 `function_call(exec_command)` 同轮共存：

![Codex App tool use output](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-tool-use-output.png)

`web_search_call` 不是普通 `function_call`，它是 Responses/Codex 的内置搜索事件。viewer 为了统一显示，会把它也归入 tool/use 视角。

---

## 5. 与 MCP 工具的区别

本 trace 没有连接 MCP server，因此没有 `mcp__<server>__<tool>` 或 MCP resources。对比：

| 类型 | 本 trace 是否出现 | 形态 |
|------|------------------|------|
| App dynamic tool | 是 | `codex_app.*` in `tools[]` |
| Runtime shell tool | 是 | `function_call(name=exec_command)` |
| Built-in web search | 是 | `web_search_call` |
| MCP tool | 否 | 未观测 |

因此不能从本 trace 推断 Codex App 的 MCP 集成细节，只能说明它的 App dynamic tools 与 runtime tools 是两层不同机制。

---

## 6. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| `tools[]` 中有 3 个 `codex_app.*` 工具 | viewer / raw JSONL | ✅ 确定 |
| output 实际调用了 `exec_command`、`write_stdin`、`web_search_call` | output item 分布 | ✅ 确定 |
| App dynamic tools 与 runtime tools 是不同平面 | `tools[]` 与 output 对比 | ✅ 确定 |
| 本 trace 证明了 MCP 工具注入方式 | 未连接 MCP，不能证明 | ❓ 未知 |
| `web_search_call` 等同普通 function tool | 不成立，item type 不同 | ✅ 确定 |

---

## 上一篇 / 下一篇

上一篇：[（四）上下文增长、Token 与 Cache](Codex-App-Context-4)

下一篇：[（六）Instructions 与运行时规则](Codex-App-Context-6)
