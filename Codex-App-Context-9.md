# Codex App 工作机制（九）：复盘方法与 Known Gaps

> 本文总结如何像读 Claude Code trace 一样读 Codex App trace：先确认来源，再读请求结构、工具链、token/cache，最后区分可观测事实与推断。
> 数据来源：本系列主 trace、viewer 截图和 claude-tap Codex App import/CDP 机制。
>
> **系列目录**：
> - [（一）请求结构全解](Codex-App-Context-1)
> - [（二）Agent Loop 与工具回填](Codex-App-Context-2)
> - [（三）本地 Transcript 导入机制](Codex-App-Context-3)
> - [（四）上下文增长、Token 与 Cache](Codex-App-Context-4)
> - [（五）Tools 与 App 动态能力](Codex-App-Context-5)
> - [（六）Instructions 与运行时规则](Codex-App-Context-6)
> - [（七）Task、线程与后台能力](Codex-App-Context-7)
> - [（八）CDP 旁路与 WebSocket 证据](Codex-App-Context-8)
> - **（九）复盘方法与 Known Gaps** ← 本文

---

## 一句话总结

读 Codex App trace 的顺序是：先看 `transport`，再看 `instructions/input/tools/output/usage`，接着用 `call_id` 串工具调用链，最后检查是否有 CDP raw WebSocket 证据。不要把 transcript import 的结论扩大成 raw network 结论。

---

## 1. 最小复盘流程

![Codex App session overview](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-session-overview.png)

建议顺序：

1. 看 session overview：client、turn 数、token 总量、path filter。
2. 看 metadata：`transport`、`method`、`path`、`upstream_base_url`。
3. 看 Trace tab Input：`instructions`、input item 数、历史 event log。
4. 看 Trace tab Output：`reasoning`、`message`、`function_call`、`web_search_call`。
5. 用 `call_id` 找下一轮 `function_call_output`。
6. 看 usage：input/cache/output/reasoning。
7. 如果要证明 raw network，再找 `capture.source=codexapp-cdp` 的 websocket record。

---

## 2. 与 Claude Code 的读法差异

| 维度 | Claude Code | Codex App |
|------|-------------|-----------|
| 主观测面 | HTTP/SSE `/v1/messages` | 本地 transcript import |
| 请求结构 | `system[]` + `messages[]` + `tools[]` | `instructions` + typed `input[]` + `tools[]` |
| 工具调用 | `tool_use` / `tool_result` | `function_call` / `function_call_output` |
| viewer 归一化 | 原生 Claude blocks | Responses items 会显示为统一 tool/message 视角 |
| 压缩证据 | 可见 compaction 专用请求 | transcript 可见状态/usage；raw compact 需 CDP |
| App 能力 | CLI tools / MCP / subagent | `codex_app.*` dynamic tools + runtime tools |

---

## 3. 与 Codex CLI 的读法差异

| 维度 | Codex CLI | Codex App |
|------|-----------|-----------|
| 捕获方式 | reverse proxy / WebSocket trace | transcript-first |
| raw request | 可见 `/v1/responses` / WebSocket frames | transcript 导入映射；raw 需 CDP |
| state link | `previous_response_id` 可能直接可见 | transcript 不保证暴露 |
| compact | CLI trace 可见 `/v1/responses/compact` | App transcript 不能直接套用 |
| 本地 UI | CLI / TUI | desktop thread / App dynamic tools |

---

## 4. 本系列截图索引

| 截图 | 对应结论 |
|------|----------|
| `codex-app-session-overview.png` | 7 turns、Codex App records、token/cache 总览 |
| `codex-app-trace-input.png` | `instructions` + typed input 的请求结构 |
| `codex-app-dynamic-tools.png` | `codex_app.*` dynamic tools |
| `codex-app-tool-use-output.png` | output 中的 `tool_use` / function_call |
| `codex-app-tool-result-input.png` | input 中的 `tool_result` / function_call_output 回填 |
| `codex-app-transport-metadata.png` | transcript transport、method/path、`codex-app://sessions` |
| `codex-app-cache-usage.png` | input/cache/output/reasoning token |

---

## 5. Known Gaps

| 机制 | 当前状态 | 需要的证据 |
|------|----------|------------|
| raw WebSocket `response.create` body | 主 trace 未捕获 | CDP websocket record |
| compact endpoint | 主 trace 未观测 | 长会话 + CDP raw frame |
| Plan Mode | 主 trace 未触发 | 包含 Plan Mode 切换的 transcript |
| MCP | 主 trace 未连接 MCP | tools 中出现 MCP tool + 调用结果 |
| 子代理 / handoff | 主 trace 未触发 | `codex_app.create_thread` / `handoff_thread` call + output |
| reasoning 明文 | 不可读 | 除非模型/API 明确提供明文 summary |

---

## 6. 可观测事实 vs 推断

| 写法 | 是否正确 | 原因 |
|------|----------|------|
| “Codex App 由本地 transcript 稳定复盘” | ✅ | 主 trace 直接证明 |
| “Codex App 通过 claude-tap 代理请求” | ❌ | `codexapp` 模式是 transcript-only |
| “Trace tab 的 `tool_use` 对应 raw Responses `function_call`” | ✅ | viewer 归一化 + raw JSONL 对照 |
| “本 trace 证明了 raw WebSocket payload” | ❌ | 需要 CDP |
| “高 input token 一定高成本” | ⚠️ | 要结合 cache read |
| “encrypted reasoning 可被还原” | ❌ | transcript 无明文 |

---

## 上一篇 / 下一篇

上一篇：[（八）CDP 旁路与 WebSocket 证据](Codex-App-Context-8)

本篇为系列最后一篇。回到 [系列索引](Codex-App-Context-Index)。
