# Codex App 工作机制（一）：请求结构全解

> 本文基于真实 Codex App transcript 导入后的 7 条 Responses-style records，拆解 Codex App 每轮请求的结构。
> 数据来源：claude-tap SQLite session `2f6f1ceb-0e84-4eaf-8103-79361a0892f3`，Codex App `0.133.0-alpha.1`，`transport=codex-app-transcript`。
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

Codex App 不是把 Claude Code 那种 `system + messages + tools` 原样发出去。它更接近 OpenAI Responses 风格：`instructions` 承载基础规则，`input[]` 是 typed event log，`tools[]` 是 App 注入的动态工具，`response.output[]` 返回 reasoning、message、function_call 等 item。

---

## 1. Turn 1 请求概览

导入后的 Turn 1 在 viewer 中显示为：

![Codex App trace input](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-trace-input.png)

对应核心字段：

```json
{
  "type": "response.create",
  "model": "gpt-5.5",
  "instructions": "...21,459 chars...",
  "input": [
    {"type": "message", "role": "developer", "content": [...]},
    {"type": "message", "role": "user", "content": [...]},
    {"type": "message", "role": "user", "content": [...]}
  ],
  "tools": [
    {"type": "function", "name": "codex_app.automation_update"},
    {"type": "function", "name": "codex_app.read_thread_terminal"},
    {"type": "function", "name": "codex_app.load_workspace_dependencies"}
  ],
  "metadata": {
    "codex_app_session_id": "019e55e0-...",
    "codex_app_source": "vscode",
    "cwd": "/Users/youngcan/stock/pi"
  }
}
```

Turn 1 的 usage：

| 字段 | 数值 | 说明 |
|------|-----:|------|
| `input_tokens` | 30,903 | 本轮上下文总输入 |
| `cache_read_input_tokens` | 4,992 | 命中 prompt cache 的输入 |
| `output_tokens` | 1,471 | 本轮输出 token |
| `reasoning_output_tokens` | 1,167 | reasoning token |
| `total_tokens` | 32,374 | viewer 展示的 turn token 总量 |

---

## 2. transport metadata：这不是代理请求

同一条 record 的 metadata 清楚显示：

![Codex App transport metadata](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-transport-metadata.png)

| 字段 | 值 | 含义 |
|------|----|------|
| `transport` | `codex-app-transcript` | 来源是本地 transcript import |
| `upstream_base_url` | `codex-app://sessions` | 不是 HTTP upstream |
| `method` | `CODEX_APP_TRANSCRIPT` | claude-tap 合成的导入方法 |
| `path` | `/v1/responses` | 为了复用 Responses viewer 形状 |
| `model` | `gpt-5.5` | transcript 中的模型 |
| `status` | `200` | 导入记录重建为成功 response |

这和 Codex CLI 的 WebSocket trace 不一样：Codex CLI 可以真的看到 `WEBSOCKET /v1/responses`；Codex App transcript import 只能说明“本地日志被重建成 Responses-style shape”，不能直接证明 raw network frame。

---

## 3. `instructions`：基础规则层

`request.body.instructions` 来自 transcript 的 `session_meta.base_instructions`。在本 trace 中长度约 21K 字符，开头是 Codex 身份与工程行为规则：

```text
You are Codex, a coding agent based on GPT-5.
You and the user share one workspace...
```

它承担 Claude Code `system` block 的一部分职责，但在 Responses shape 中是单独字段，而不是 messages 数组的一条 system message。

---

## 4. `input[]`：typed event log

Turn 1 只有 3 个 input items；到了 Turn 7 已增长到 47 个。类型不是普通聊天 messages，而是 event log：

| item type | 角色 / 关键字段 | 说明 |
|-----------|-----------------|------|
| `message` | `developer` | 运行时约束、App context、权限和仓库规则 |
| `message` | `user` | 用户输入、图片、文件引用 |
| `message` | `assistant` | 之前已经给用户看的回复 |
| `reasoning` | `encrypted_content` | reasoning 状态；本 trace 明文不可读 |
| `function_call` | `name`、`call_id`、`arguments` | 模型要求本地 runtime 执行工具 |
| `function_call_output` | `call_id`、`output` | 本地工具结果，回填给下一轮 |
| `web_search_call` | `action` | web search / open page 行为 |

这就是 Codex App 与普通聊天 UI 的核心差异：模型不是只看“用户和助手说过什么”，还看完整工具调用链。

---

## 5. `tools[]`：App 动态能力

本 trace 每轮都有 3 个 App dynamic tools：

| tool | 作用 |
|------|------|
| `codex_app.automation_update` | 创建、查看、更新、删除 App automations / heartbeat |
| `codex_app.read_thread_terminal` | 读取当前 Codex desktop thread 的 terminal 输出 |
| `codex_app.load_workspace_dependencies` | 定位 App 打包的 Node/Python/文档处理依赖 |

注意：这里的 `tools[]` 不是本轮实际执行工具的全集。实际执行的 `exec_command`、`write_stdin`、`web_search` 以 `function_call` / `web_search_call` item 出现在 output/input event log 中。详见 [（五）](Codex-App-Context-5)。

---

## 6. Response output：不是一个字符串

Turn 1 的 `response.body.output` 有 9 个 items：

| 顺序 | type | 说明 |
|------|------|------|
| 1 | `reasoning` | 加密 reasoning |
| 2 | `message` | 给用户可见的中文说明 |
| 3 | `reasoning` | 加密 reasoning |
| 4 | `web_search_call` | 搜索外部资料 |
| 5 | `reasoning` | 加密 reasoning |
| 6-9 | `function_call(exec_command)` | 并行读取仓库与 Git 信息 |

因此，阅读 Codex App trace 时不要只看最终 assistant text。真正的工作发生在 `function_call` 和下一轮 `function_call_output` 之间。

---

## 7. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| Codex App transcript 可重建为 `response.create` shape | raw JSONL / viewer | ✅ 确定 |
| `instructions` 来自 session-level base instructions | record body 直接可见 | ✅ 确定 |
| `input[]` 是 typed event log，不是普通 chat messages | 7 turns input item 分布 | ✅ 确定 |
| `tools[]` 包含 App dynamic tools | Turn 1-7 tools 数组 | ✅ 确定 |
| raw network request 是否同样长这样 | 本 trace 不是 CDP raw capture，不能直接确认 | ⚠️ 需 CDP |

---

## 上一篇 / 下一篇

上一页：[系列索引](Codex-App-Context-Index)

下一篇：[（二）Agent Loop 与工具回填](Codex-App-Context-2)
