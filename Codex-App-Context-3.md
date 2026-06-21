# Codex App 工作机制（三）：本地 Transcript 导入机制

> 本文讲 claude-tap 怎样在不代理 Codex App 网络请求的情况下复盘运行时。
>
> 核心路径很短：Codex App 写本地 JSONL，claude-tap 读取这些 transcript row，再导入并映射成 viewer 可读的 Responses-style records。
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

`claude-tap --tap-client codexapp` 不是 proxy。它是 transcript importer：

```text
~/.codex/sessions/**/*.jsonl
  → 读取新增 JSONL 行
  → 按 session_meta / turn_context / response_item / event_msg 组装
  → 写入 traces.sqlite3
  → dashboard 按 /v1/responses 形状展示
```

这里的关键词是“导入并映射”，不是“改写原请求”。原始来源仍然是 Codex App 写到本地的 transcript。

---

## 1. 和 Claude Code 第三篇的关系

Claude Code 第三篇讲的是 **context compaction**：`messages[]` 太长之后，Claude Code 会发起专门的压缩请求，把旧上下文折叠成 summary。

Codex App 这篇先不讲 compact。因为 Codex App 主 trace 的第一层事实不是 HTTP proxy 请求，而是本地 transcript。

先把导入机制讲清楚，后面才好读：

| 问题 | 在哪一篇讲 |
|------|------------|
| transcript 怎么变成 viewer record | 本篇 |
| `input[]` 怎么增长、cache 怎么看 | [（四）](Codex-App-Context-4) |
| 工具调用怎么回填 | [（二）](Codex-App-Context-2) |
| raw WebSocket 是否能看到 | [（八）](Codex-App-Context-8) |

---

## 2. 入口：transcript-only client

启动方式：

```bash
claude-tap --tap-client codexapp
```

Codex App 是 transcript-only client。几个参数不适用：

| 参数 / 模式 | Codex App 下的处理 |
|-------------|--------------------|
| `--tap-proxy-mode` | 不适用，解析参数时直接拒绝 |
| reverse proxy | 不作为主路径 |
| forward proxy / `--tap-trust-ca` | 不适用 |
| CDP capture | 自动尝试，不需要用户打开额外模式 |

启动后 claude-tap 会打印类似：

```text
listening for Codex App sessions in ~/.codex/sessions
Each Codex App query is recorded as a separate dashboard trace.
Keep Codex App running; debug WebSocket evidence is added automatically when available.
```

这几句对应三个行为：

1. 读取本地 `sessions/` 目录。
2. 每个 Codex App query 单独成为一个 dashboard session。
3. 同时后台尝试 CDP enrichment。

---

## 3. 文件位置和扫描方式

默认目录：

```text
~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl
```

如果设置了 `CODEX_HOME`：

```text
$CODEX_HOME/sessions/**/*.jsonl
```

扫描方式很朴素：

```text
每 5 秒扫描 sessions/**/*.jsonl
  → 按 mtime 找新增/变化文件
  → 每个文件维护 offset cursor
  → 只读 cursor 之后的新字节
  → 半行 JSON 暂存到 partial_line
```

这里有两个细节很重要：

| 细节 | 作用 |
|------|------|
| cursor offset | 避免重复导入已经读过的 transcript 行 |
| partial_line | 避免文件正在写入时，把半截 JSON 当坏数据 |

如果文件变小，cursor 会重置。常见场景是 App 重写或轮转 transcript 文件。

---

## 4. JSONL row 类型

Codex App transcript 不是一条完整 request/response。它是一串 row。

最常见的 row：

| row type | payload 内容 | importer 怎么处理 |
|----------|--------------|-------------------|
| `session_meta` | session id、version、source、cwd、base instructions、dynamic tools | 更新 parser state |
| `turn_context` | model、cwd、turn 级状态 | 先 flush 旧输出，再更新 turn context |
| `response_item` | message / reasoning / function_call / function_call_output 等 typed item | 放进 history、current output 或 pending tool results |
| `event_msg(token_count)` | last token usage | flush 当前 response，并写 usage |

这就是为什么 Codex App trace 的主轴是 `input[]` event log。它不是一开始就有完整的 `messages[]` 请求。

---

## 5. Parser 的三个篮子

importer 内部可以想成三个列表：

```text
history_input
pending_tool_results
current_output
```

它们分别放：

| 列表 | 放什么 |
|------|--------|
| `history_input` | 已经成为下一轮上下文的 developer/user message、旧 assistant output、旧 tool result |
| `pending_tool_results` | 当前刚读到、还没 flush 进历史的 `*_call_output` |
| `current_output` | 当前模型刚输出的 reasoning/message/function_call/web_search_call |

`response_item` 的路由规则：

| item | 去哪里 |
|------|--------|
| `message(role=developer/system/user)` | flush 当前 output，然后进入 `history_input` |
| `message(role=assistant)` | `current_output` |
| `reasoning` | `current_output` |
| `function_call` / `web_search_call` / `tool_search_call` | `current_output` |
| `function_call_output` / `custom_tool_call_output` | `pending_tool_results` |

这也是第 2 章说的：工具结果不是写回 `messages[]`，而是成为后续 `input[]` 里的 typed item。

---

## 6. Flush 规则

flush 发生在三个时刻：

1. 读到新的 `turn_context`。
2. 读到 `event_msg(type=token_count)`。
3. live import 需要展示中间态。

简化后的状态机：

```text
读到 model output item
  → 放入 current_output

读到 function_call_output
  → 放入 pending_tool_results

读到 token_count / 新 turn
  → 写出一条 Responses-style record
  → history_input += current_output
  → history_input += pending_tool_results
  → 清空 current_output / pending_tool_results
```

如果当前没有 `current_output`，flush 不写新 record，只会把 pending tool results 并入历史。

这个规则解释了一个常见现象：

```text
Turn N response.output[] 里是 function_call
Turn N+1 request.input[] 里出现 function_call_output
```

不是 viewer 乱放了位置，而是 importer 在 flush 后把结果追加进下一轮历史。

---

## 7. 导入后的 record 形状

导入后的 record 会长成 Responses 风格：

```json
{
  "transport": "codex-app-transcript",
  "upstream_base_url": "codex-app://sessions",
  "request": {
    "method": "CODEX_APP_TRANSCRIPT",
    "path": "/v1/responses",
    "headers": {
      "x-codex-app-session-id": "019e9fb9-c83a-75a0-844b-ed79fe506947",
      "x-codex-version": "0.137.0-alpha.4"
    },
    "body": {
      "type": "response.create",
      "model": "gpt-5.5",
      "instructions": "...",
      "input": [],
      "tools": [],
      "metadata": {
        "codex_app_session_id": "...",
        "codex_app_source": "vscode",
        "cwd": "/Users/youngcan/claude-tap"
      }
    }
  }
}
```

关键字段：

| 字段 | 含义 |
|------|------|
| `transport=codex-app-transcript` | 来源是本地 transcript |
| `method=CODEX_APP_TRANSCRIPT` | 这不是原始 HTTP method |
| `path=/v1/responses` | viewer 复用 Responses 渲染 |
| `upstream_base_url=codex-app://sessions` | 表示来源是本地 sessions，不是真实 upstream |
| `metadata.cwd` | 当时 workspace |

截图里也能看到 `CODEX_APP_TRANSCRIPT /v1/responses` 和左侧 turn 列表：

![Codex App Turn 64 write_stdin](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-viewer-turn64-write-stdin.png)

---

## 8. Partial record

live import 时，模型或工具可能还没写完。claude-tap 会先写一条中间态：

```json
{
  "response": {
    "body": {
      "status": "in_progress"
    }
  },
  "capture": {
    "codex_app_partial": true
  }
}
```

主 trace 里：

| 状态 | 数量 |
|------|-----:|
| `completed` | 2,166 |
| `in_progress` | 487 |

读法：

1. UI 展示 live 进度时，`in_progress` 有用。
2. 做最终统计时，优先看 `completed`。
3. 统计工具调用时按唯一 `call_id` 去重。

---

## 9. 一个 query 一个 dashboard session

Codex App 可以同时有多个 thread/query。claude-tap 不把所有 JSONL 混成一个大 trace，而是：

```text
transcript file A → dashboard session A
transcript file B → dashboard session B
```

如果 claude-tap 重启，它会用 Codex App session id 找旧 session：

```text
metadata.codex_app_session_id
  → find existing session row
  → skip 已导入的 completed records
  → 继续追加新 records
```

这样同一个 Codex App query 不会因为监听器重启而变成两个 dashboard session。

---

## 10. 和 proxy trace 的区别

| 维度 | proxy trace | Codex App transcript |
|------|-------------|----------------------|
| 来源 | HTTP/SSE/WebSocket 流量 | 本地 JSONL |
| 请求 method | 真实 method | `CODEX_APP_TRANSCRIPT` |
| upstream | 真实 API base URL | `codex-app://sessions` |
| duration | 网络耗时 | 通常为 0 |
| headers | 真实 headers（脱敏） | session id / version |
| stream events | 可选保存 | transcript rows，不等于 raw stream |

所以不要写“Codex App 请求被 claude-tap 代理到了 `/v1/responses`”。

准确写法是：

```text
Codex App 本地 transcript 被 claude-tap 导入并映射成 Responses-style viewer record。
```

---

## 11. 读这一层的顺序

看到一个 Codex App trace，先按这个顺序读：

1. 看 `transport`，确认是不是 `codex-app-transcript`。
2. 看 `request.method`，确认是不是 `CODEX_APP_TRANSCRIPT`。
3. 看 `headers.x-codex-app-session-id` 和 `metadata.codex_app_session_id`。
4. 看 `instructions`、`input[]`、`tools[]`。
5. 看 `response.output[]` 和 `usage`。
6. 有工具结果时，用 `call_id` 串回前一轮。
7. 如果要证明 raw network，再去找 CDP record。

一句话：

```text
Codex App transcript 不是 HTTP 请求本身。
它是 Codex App 运行时事件日志，被 claude-tap 导入成 viewer 能读的 Responses 形状。
```

---

## 上一篇 / 下一篇

上一篇：[（二）Agent Loop 与工具回填](Codex-App-Context-2)

下一篇：[（四）上下文增长、Token 与 Cache](Codex-App-Context-4)

回到 [系列索引](Codex-App-Context-Index)。
