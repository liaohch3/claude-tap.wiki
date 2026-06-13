# Codex App 工作机制（一）：本地 Transcript 与运行时日志

> 本文拆解 Codex App 最稳定的可观测面：本地 session JSONL transcript。
> 数据来源：`~/.codex/sessions` 中的真实 Codex App 会话，以及 `claude-tap --tap-client codexapp` 导入后的 viewer records。
>
> **系列目录**（[索引页](Codex-App-Context-Index)）：
> - **（一）本地 Transcript 与运行时日志** ← 本文
> - [（二）Responses Typed Input](Codex-App-Context-2)
> - [（三）Agent Loop 与工具调用](Codex-App-Context-3)
> - [（四）上下文续接、压缩与 Token](Codex-App-Context-4)
> - [（五）Instructions、Skills、Memory 与线程](Codex-App-Context-5)
> - [（六）CDP WebSocket 旁路证据](Codex-App-Context-6)
> - [（七）用 claude-tap 复盘 Codex App](Codex-App-Context-7)

---

## 一句话总结

Codex App 不需要像 CLI 那样通过 `OPENAI_BASE_URL` 反向代理来观察。它会把桌面运行时会话写入本地 `~/.codex/sessions/**/*.jsonl`；`claude-tap` 读取这些 JSONL，把它们重建为接近 OpenAI Responses API 的 trace records。

---

## 1. 本地目录结构

Codex App 的默认 home 是：

```text
~/.codex
```

会话 transcript 位于：

```text
~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl
```

如果设置了 `CODEX_HOME`，则从：

```text
$CODEX_HOME/sessions
```

读取。`claude-tap` 的导入逻辑会递归扫描 `sessions` 下的 `*.jsonl`，按修改时间发现新会话，并持续读取追加行。

---

## 2. transcript 的四类 row

真实 Codex App session JSONL 不是普通聊天记录，而是运行时事件流。最重要的是四类 row：

| row type | 作用 | 典型字段 |
|----------|------|----------|
| `session_meta` | 会话元信息，只在开头或状态变化时出现 | `id`、`cwd`、`originator`、`cli_version`、`source`、`base_instructions`、`dynamic_tools` |
| `turn_context` | 模型轮次上下文 | `model`、`cwd`、`workspace_roots`、`approval_policy`、`sandbox_policy`、`summary` |
| `response_item` | 模型输入/输出 item | `message`、`reasoning`、`function_call`、`function_call_output`、`web_search_call` |
| `event_msg` | App / runtime 事件 | `task_started`、`user_message`、`agent_message`、`token_count`、`web_search_end` |

一个最小化时序如下：

```text
session_meta
event_msg(task_started)
response_item(message: developer)
response_item(message: user)
turn_context(model: gpt-5.5)
response_item(reasoning)
response_item(message: assistant)
response_item(function_call)
response_item(function_call_output)
event_msg(token_count)
```

这已经足够重建一次「模型看到什么、要求做什么、本地执行了什么、用了多少 token」的运行时切片。

---

## 3. session_meta：App 启动时的运行时边界

`session_meta` 是理解 Codex App 的入口。一个真实样本中可以看到：

| 字段 | 说明 |
|------|------|
| `id` | App thread / rollout session id |
| `originator` | 例如 `Codex Desktop`，说明来源是桌面端 |
| `source` | 例如 `vscode`，说明任务来自哪个 App surface |
| `thread_source` | 用户发起、恢复、后台等来源 |
| `cwd` | 当前工作目录 |
| `cli_version` | Codex App / runtime 版本 |
| `base_instructions` | 本轮基础系统/开发者指令 |
| `dynamic_tools` | App 注入的动态工具列表 |

**关键点**：`base_instructions` 和 `dynamic_tools` 不是 UI 展示文案，而是会进入 agent runtime 的上下文和工具可用性边界。

---

## 4. turn_context：每轮的执行环境快照

`turn_context` 让 transcript 不只是「消息列表」。它把本轮运行时环境也写下来：

| 字段 | 说明 |
|------|------|
| `model` | 本轮使用的模型，例如 `gpt-5.5` |
| `workspace_roots` | 当前可见工作区 |
| `approval_policy` | 是否需要用户批准工具操作 |
| `sandbox_policy` / `permission_profile` | 文件系统和命令执行约束 |
| `timezone` / `current_date` | 时间上下文 |
| `collaboration_mode` | 默认模式、Plan mode 等协作状态 |
| `summary` | `none` 或 `auto`，表示是否处在自动摘要/续接状态 |

这解释了为什么同样一句用户请求，在不同 thread、不同目录、不同权限下会触发完全不同的工具策略。

---

## 5. claude-tap 如何把 transcript 变成 trace

`claude-tap --tap-client codexapp` 做的是导入和归一化，不是代理：

```text
Codex App transcript row
  ↓
_TranscriptParser.feed()
  ↓
Responses-style record
  ↓
TraceWriter
  ↓
Dashboard / HTML viewer
```

导入后的 record 具有稳定形状：

```json
{
  "transport": "codex-app-transcript",
  "upstream_base_url": "codex-app://sessions",
  "request": {
    "method": "CODEX_APP_TRANSCRIPT",
    "path": "/v1/responses",
    "body": {
      "type": "response.create",
      "model": "gpt-5.5",
      "input": []
    }
  },
  "response": {
    "status": 200,
    "body": {
      "object": "response",
      "status": "completed",
      "output": []
    }
  }
}
```

这里的 `/v1/responses` 是为了让 viewer 复用 Responses API 的阅读模型；它不代表 `claude-tap` 在 App 模式下真的创建了 HTTP reverse proxy。

---

## 6. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| Codex App 会写入本地 JSONL transcript | `~/.codex/sessions` 真实文件 | ✅ 确定 |
| `codexapp` 模式不会启动网络代理 | `upstream_base_url=codex-app://sessions`、README / support matrix | ✅ 确定 |
| transcript row 能重建 Responses-style trace | `CODEX_APP_TRANSCRIPT` records | ✅ 确定 |
| `session_meta.base_instructions` 是运行时基础指令来源之一 | transcript 直接包含 | ✅ 确定 |
| App 内部如何调度 UI store / worker | transcript 不暴露源码级实现 | ❓ 未知 |

---

## 上一篇 / 下一篇

上一页：[系列索引](Codex-App-Context-Index)

下一篇：[（二）Responses Typed Input](Codex-App-Context-2)
