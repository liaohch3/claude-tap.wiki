# Codex App 工作机制 — 系列索引

> 本系列通过 [claude-tap](https://github.com/liaohch3/claude-tap) 导入的真实 Codex App 本地 transcript，拆解 Codex App 桌面运行时的上下文结构、工具循环、token/cache 行为和可观测边界。
> 所有结论标注可信度（✅ 确定 / ⚠️ 高置信推断 / ❓ 未知）。没有在 trace / transcript / CDP 中观测到的行为，不写成确定结论。

---

## 如何读本系列

**工具**：[claude-tap](https://github.com/liaohch3/claude-tap) — 对 CLI agent 走代理捕获，对 Codex App 走本地 transcript import。`codexapp` 模式不会启动网络代理，而是监听 `CODEX_HOME/sessions` 或 `~/.codex/sessions` 下的 Codex App JSONL。

**主 trace**：本系列截图和统计来自一个真实 Codex App session：

| 字段 | 值 |
|------|----|
| session | `2f6f1ceb-0e84-4eaf-8103-79361a0892f3`（claude-tap SQLite session） |
| Codex App session | `019e55e0-...`（截图中可见；正文只保留前缀） |
| Codex version | `0.133.0-alpha.1` |
| source | `vscode` |
| model | `gpt-5.5` |
| records | 7 turns |
| transport | `codex-app-transcript` |
| method/path | `CODEX_APP_TRANSCRIPT /v1/responses` |
| token 合计 | 318,725 total / 313,930 input / 4,795 output / 230,528 cache read |

![Codex App session overview](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-session-overview.png)

**阅读约定**：

- `Turn N` = claude-tap 从 Codex App transcript 导入并映射出的一条 Responses-style record。
- `input items` = `request.body.input` 中的 typed item 数量。
- `output items` = `response.body.output` 中的 typed item 数量。
- `function_call` / `function_call_output` = Codex App transcript 中的工具调用和工具结果。
- viewer 中为了统一多 agent 显示，Responses `function_call` 会在 Trace tab 的通用视图里归一化为 `tool_use` / `tool_result`。

---

## 篇目

| # | 标题 | 核心内容 |
|---|------|---------|
| [一](Codex-App-Context-1) | 请求结构全解 | `instructions`、typed `input`、`tools`、`metadata`、`usage`、transport metadata |
| [二](Codex-App-Context-2) | Agent Loop 与工具回填 | `function_call` → 本地执行 → `function_call_output` → 下一轮 input |
| [三](Codex-App-Context-3) | 本地 Transcript 导入机制 | `~/.codex/sessions` JSONL、row type、flush 边界、为什么不是代理 |
| [四](Codex-App-Context-4) | 上下文增长、Token 与 Cache | input items 增长、cache read、高 token 不等于全价重算、summary 边界 |
| [五](Codex-App-Context-5) | Tools 与 App 动态能力 | `codex_app.*` 动态工具、runtime 工具、web_search、长命令 stdin |
| [六](Codex-App-Context-6) | Instructions 与运行时规则 | base instructions、developer/user 输入、环境约束、证据边界 |
| [七](Codex-App-Context-7) | Task、线程与后台能力 | automation / terminal / workspace dependency 工具，以及 App 线程能力边界 |
| [八](Codex-App-Context-8) | CDP 旁路与 WebSocket 证据 | debug endpoint、Network WebSocket frame、header 脱敏、为什么 CDP 不是代理 |
| [九](Codex-App-Context-9) | 复盘方法与 Known Gaps | 如何读 Codex App trace、与 Codex CLI / Claude Code 对比、未观测机制清单 |

---

## 主 trace 统计

| Turn | input items | tools | output items | input | cache read | output | reasoning |
|------|------------:|------:|-------------:|------:|-----------:|-------:|----------:|
| 1 | 3 | 3 | 9 | 30,903 | 4,992 | 1,471 | 1,167 |
| 2 | 16 | 3 | 6 | 33,583 | 25,984 | 352 | 42 |
| 3 | 26 | 3 | 4 | 42,765 | 33,152 | 254 | 26 |
| 4 | 33 | 3 | 7 | 51,647 | 42,368 | 454 | 292 |
| 5 | 41 | 3 | 2 | 51,808 | 46,976 | 52 | 13 |
| 6 | 44 | 3 | 2 | 52,141 | 51,584 | 877 | 516 |
| 7 | 47 | 3 | 2 | 51,083 | 25,472 | 1,335 | 516 |

output item 分布：

| item type | 数量 |
|-----------|-----:|
| `function_call(exec_command)` | 12 |
| `reasoning` | 11 |
| `message(role=assistant)` | 5 |
| `web_search_call` | 3 |
| `function_call(write_stdin)` | 1 |

input item 分布：

| item type | 数量 |
|-----------|-----:|
| `function_call_output` | 61 |
| `function_call(exec_command)` | 59 |
| `reasoning` | 39 |
| `message(role=user)` | 15 |
| `message(role=assistant)` | 15 |
| `web_search_call` | 12 |
| `message(role=developer)` | 7 |
| `function_call(write_stdin)` | 2 |

---

## Known Gaps

以下机制在本系列主 trace 中**未观测到实例**，正文不会把它们写成确定结论：

| 机制 | 当前证据状态 |
|------|--------------|
| Codex App raw 网络 `response.create` 的完整 frame | 需要 CDP WebSocket capture，本 trace 是 transcript import |
| `/v1/responses/compact` raw compact 调用 | Codex CLI trace 可见；本 Codex App transcript 未暴露 raw compact endpoint |
| Plan Mode 切换 | 主 trace 未观测到 Plan Mode |
| MCP server tool 注入 | 主 trace 未连接 MCP server，仅有 App dynamic tools 与 runtime tools |
| 子代理 / 多线程 handoff | 主 trace 未触发 create_thread / handoff_thread；只在动态工具层看到相关能力 |
| reasoning 明文 | transcript 保存 encrypted_content，不能解密 |

---

## 上一篇 / 下一篇

本页为系列入口。从 [（一）请求结构全解](Codex-App-Context-1) 开始阅读。
