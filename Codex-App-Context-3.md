# Codex App 工作机制（三）：本地 Transcript 导入机制

> 本文解释 claude-tap 为什么能在不代理 Codex App 网络请求的情况下复盘运行时：Codex App 会把会话写成本地 JSONL，claude-tap 读取这些 transcript 事件，并映射成 viewer 可读的 Responses-style records。
> 数据来源：`claude_tap.codex_app_transcript` 导入逻辑与主 trace 的 metadata。
>
> **系列目录**：
> - [（一）请求结构全解](Codex-App-Context-1)
> - [（二）Agent Loop 与工具回填](Codex-App-Context-2)
> - **（三）本地 Transcript 导入机制** ← 本文
> - [（四）上下文增长、Token 与 Cache](Codex-App-Context-4)
> - [（五）Tools 与 App 动态能力](Codex-App-Context-5)
> - [（六）Instructions 与运行时规则](Codex-App-Context-6)
> - [（七）Task、线程与后台能力](Codex-App-Context-7)
> - [（八）CDP 旁路与 WebSocket 证据](Codex-App-Context-8)
> - [（九）复盘方法与 Known Gaps](Codex-App-Context-9)

---

## 一句话总结

`claude-tap --tap-client codexapp` 是 transcript importer，不是 proxy launcher。它轮询 `~/.codex/sessions/**/*.jsonl`，把 `session_meta`、`turn_context`、`response_item`、`event_msg` flush 成 viewer 可读的 `/v1/responses` records。

---

## 1. 观测入口

Codex App 默认写入：

```text
~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl
```

如果设置 `CODEX_HOME`，则读取：

```text
$CODEX_HOME/sessions/**/*.jsonl
```

`claude-tap` 的 discovery 是按 mtime 增量扫描；每个 JSONL 文件维护一个 cursor，避免重复导入已经读过的行。

---

## 2. transcript row 类型

Codex App JSONL 里最重要的 row：

| row type | 进入 trace 的方式 | 作用 |
|----------|-------------------|------|
| `session_meta` | 更新 parser state | session id、版本、source、cwd、base instructions、dynamic tools |
| `turn_context` | 先 flush 当前 output，再更新 model/cwd | 每轮模型、workspace、sandbox、summary 状态 |
| `response_item(message developer/user)` | 进入 `history_input` | 用户与 developer 输入 |
| `response_item(message assistant)` | 进入 `current_output` | 本轮 assistant 可见消息 |
| `response_item(reasoning)` | 进入 `current_output` | reasoning 状态 |
| `response_item(function_call)` | 进入 `current_output` | 模型请求工具 |
| `response_item(function_call_output)` | 暂存为 `pending_tool_results` | 本地工具结果，flush 后进入历史 |
| `event_msg(token_count)` | 触发 flush，并附 usage | 本轮 token 统计 |

---

## 3. flush 规则

导入状态机可以概括为：

```text
history_input = developer/user + prior output + prior tool results
current_output = assistant/reasoning/function_call/web_search_call
pending_tool_results = function_call_output

遇到 token_count 或新 turn:
  写出一条 Responses-style record
  history_input += current_output
  history_input += pending_tool_results
  清空 current_output / pending_tool_results
```

这解释了为什么 Turn 4 的 `request.body.input` 已经包含大量 `function_call_output`：那些是前面轮次的工具结果，不是当前 response 新产生的结果。

---

## 4. 导入后的 record 形态

metadata 图显示导入后的统一形状：

![Codex App transport metadata](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-transport-metadata.png)

关键设计：

| 字段 | 设计原因 |
|------|----------|
| `transport=codex-app-transcript` | 明确来源是 transcript，不伪装成 HTTP/WebSocket |
| `upstream_base_url=codex-app://sessions` | 避免误解为真实 upstream |
| `method=CODEX_APP_TRANSCRIPT` | 标识这是导入记录 |
| `path=/v1/responses` | 复用 Responses viewer、diff、token、tool 渲染 |

---

## 5. 为什么 App 不优先走代理

| 方式 | 对 Codex App 的问题 |
|------|---------------------|
| reverse proxy | 桌面 App 未必读取 `OPENAI_BASE_URL`；且可能访问 ChatGPT 内部 backend |
| forward proxy | 需要处理系统代理、桌面壳 TLS、证书信任和多端点副作用 |
| transcript import | 低侵入、稳定、直接来自 App 本地运行日志 |
| CDP capture | claude-tap 会自动尝试补 raw WebSocket 证据，但依赖 debug endpoint 是否可用 |

因此当前设计是：**transcript first，automatic CDP enrichment when available，proxy last**。

---

## 6. 与普通 JSONL trace 的差异

传统 claude-tap proxy trace 一条 record 就是真实请求/响应；Codex App transcript import 是“导入并映射”：

| 维度 | Proxy trace | Codex App transcript |
|------|-------------|----------------------|
| 来源 | HTTP/SSE/WebSocket 流量 | 本地 session JSONL |
| 请求方法 | 真实 HTTP method | `CODEX_APP_TRANSCRIPT` |
| 上游 URL | 真实 API base URL | `codex-app://sessions` |
| duration | 网络耗时 | 通常为 0 |
| raw headers | 真实 headers（脱敏） | transcript headers（session id/version） |
| raw stream events | 可选保存 | transcript 不等于 raw stream |

---

## 7. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| Codex App session 会被导入为 `codex-app-transcript` records | 主 trace metadata | ✅ 确定 |
| `token_count` 可作为 flush/usage 边界 | 导入逻辑 + usage 字段 | ✅ 确定 |
| `duration_ms=0` 是导入记录特征，不代表模型瞬时完成 | metadata / import 逻辑 | ✅ 确定 |
| transcript import 可替代 raw CDP 证明网络细节 | 不成立 | ✅ 确定 |
| Codex App 内部写 JSONL 的具体 UI/worker 实现 | 未暴露 | ❓ 未知 |

---

## 上一篇 / 下一篇

上一篇：[（二）Agent Loop 与工具回填](Codex-App-Context-2)

下一篇：[（四）上下文增长、Token 与 Cache](Codex-App-Context-4)
