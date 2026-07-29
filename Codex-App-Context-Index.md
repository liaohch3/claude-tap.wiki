# Codex App 工作机制 — 系列索引

> [!WARNING]
> **捕获路径已变更（2026-07）**：当前 `claude-tap --tap-client codexapp` 走 **forward proxy**（拉起 Codex.app、注入 `--proxy-server` + CA/keychain），不再使用本地 transcript 轮询，也不再支持 `--tap-codexapp-cdp-*`。  
> 机制真相源请先读 [[观察机制详解|How-Claude-Code-Is-Observed]] §6.4。  
> 本系列第 1–9 篇仍保留旧 `codex-app-transcript` / CDP 样本叙事，适合对照历史 trace 字段形态；**不要再按文中命令做新捕获**。

> 本系列最初用 transcript 导入拆解 Codex App 桌面运行时的请求结构、agent loop、工具回填、context/cache、App tools、instructions、thread 能力与复盘方法。
>
> 读法很简单：先看 transport，再看 `instructions/input/tools/output/usage`，最后用 `call_id` 把工具调用和结果串起来。

---

## 主 trace

本系列第 2–9 篇主要使用这个真实开发任务 trace：

| 字段 | 值 |
|------|----|
| claude-tap session | `4eee2871-96c7-49fe-bf69-30eea486b606` |
| Codex App session | `019e9fb9-c83a-75a0-844b-ed79fe506947` |
| Codex version | `0.137.0-alpha.4` |
| source | `vscode` |
| model | `gpt-5.5` |
| client / proxy_mode | `codexapp` / `transcript` |
| transport | `codex-app-transcript` |
| records | 2,653 |
| completed / partial | 2,166 / 487 |
| first user ask | “基于master新建一个分支和pr 让claude-tap 实现能够监听codexapp” |

![Codex App viewer 总览](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-viewer-overview.png)

第 1 篇保留了早期请求结构样本截图，用来讲字段形态；第 2–9 篇改用上面的长 trace 讲运行时机制。

---

## 阅读约定

| 术语 | 含义 |
|------|------|
| Turn N | claude-tap 从 Codex App transcript 导入出来的一条 Responses-style record |
| `instructions` | base instructions，一整段字符串 |
| `input[]` | typed event log，不是 Claude Code 的 `messages[]` |
| `tools[]` | Codex App dynamic tools |
| `output[]` | 本轮模型输出的 typed items |
| `function_call` | 模型请求 runtime / App tool 执行动作 |
| `function_call_output` | 工具结果，后续回到 `input[]` |
| `call_id` | 工具调用和工具结果的配对键 |
| `cache_read_input_tokens` | 本轮命中的缓存前缀 token |

viewer 会把不同 agent 的 tool 形态做统一展示，所以看到 `tool_use` / `tool_result` 时，要回到 JSON 里确认 raw item 是不是 `function_call` / `function_call_output`。

---

## 篇目

| # | 标题 | 核心内容 |
|---|------|---------|
| [一](Codex-App-Context-1) | 请求结构全解 | `instructions`、typed `input[]`、`tools[]`、`metadata`、`usage`、transport metadata |
| [二](Codex-App-Context-2) | Agent Loop 与工具回填 | `output[]` action item、`function_call`、`call_id`、`write_stdin`、cache usage |
| [三](Codex-App-Context-3) | 本地 Transcript 导入机制 | `~/.codex/sessions` JSONL、row type、parser 状态机、flush、partial record |
| [四](Codex-App-Context-4) | 上下文增长、Token 与 Cache | `input[]` 增长、Turn 64 usage、cache read、reasoning token、compaction 边界 |
| [五](Codex-App-Context-5) | Tools 与 App 动态能力 | 12 个 `codex_app.*` tools、runtime calls、`exec_command`、`write_stdin`、MCP/Skills 差异 |
| [六](Codex-App-Context-6) | Instructions 与运行时规则 | base instructions、developer/user context、metadata、permissions、AGENTS.md |
| [七](Codex-App-Context-7) | Task、线程与后台能力 | automation、thread tools、read terminal、workspace dependencies、和 Claude Code Agent 的差异 |
| [八](Codex-App-Context-8) | CDP 旁路与 WebSocket 证据 | CDP endpoint、target 选择、Network WebSocket events、record 形状、为什么不是 proxy |
| [九](Codex-App-Context-9) | 复盘方法与 Known Gaps | 最小复盘流程、Claude Code/Codex CLI 对照、截图索引、推荐写法 |

---

## 主 trace 速查

| 指标 | 数值 |
|------|-----:|
| records | 2,653 |
| `response.status=completed` | 2,166 |
| `response.status=in_progress` | 487 |
| unique `function_call.call_id` | 1,790 |
| unique `function_call_output.call_id` | 1,790 |
| missing result | 0 |
| input tokens total | 298,893,316 |
| output tokens total | 859,466 |
| cache read tokens total | 284,650,752 |
| reasoning tokens total | 331,169 |

工具调用分布：

| action | calls |
|--------|------:|
| `exec_command` | 1,450 |
| `write_stdin` | 307 |
| `js` | 18 |
| `view_image` | 9 |
| `update_plan` | 4 |
| `_create_pull_request` | 1 |
| `update_goal` | 1 |

---

## 核心对照

| 维度 | Claude Code | Codex App |
|------|-------------|-----------|
| 请求主轴 | `messages[]` | typed `input[]` event log |
| 基础规则 | `system[]` | `instructions` |
| 工具调用 | `tool_use` content block | `function_call` output item |
| 工具结果 | `tool_result` content block | `function_call_output` input item |
| loop 信号 | `stop_reason` | `output[]` 里有没有 action item |
| 长命令 | Bash tool / tool_result | `exec_command` + `write_stdin` |
| App 能力 | CLI tools / MCP / Agent | `codex_app.*` dynamic tools |
| raw network | proxy trace 可见 | transcript 不等于 raw network；CDP 可补 |

---

## 截图索引

| 截图 | 用途 |
|------|------|
| `codex-app-viewer-overview.png` | session 总览、tokens、input/developer context |
| `codex-app-viewer-turn1-calls.png` | Turn 1 commentary + 3 个 `exec_command` |
| `codex-app-viewer-turn2-callid-output.png` | Turn 2 `call_id` result 回填 |
| `codex-app-viewer-turn64-write-stdin.png` | Turn 64 `write_stdin` poll |
| `codex-app-viewer-turn64-usage.png` | Turn 64 usage/cache/reasoning token |

---

## Known Gaps

| 机制 | 当前状态 | 需要的证据 |
|------|----------|------------|
| raw WebSocket `response.create` body | 主 trace 未捕获 | `capture.source=codexapp-cdp` websocket record |
| compact endpoint | 主 trace 未直接看到 | 更长会话 + CDP raw events |
| automation 实际创建 | tools 有定义，未调用 | `codex_app.automation_update` call + output |
| thread create / handoff | tools 有定义，未调用 | `create_thread` / `handoff_thread` call + App 状态 |
| MCP 工具 | 主 trace 未连接 MCP | `mcp__...` tools + call result |
| reasoning 明文 | transcript 只有 encrypted/summary | 模型/API 提供明文 summary |

---

## 开始阅读

从 [（一）请求结构全解](Codex-App-Context-1) 开始。
