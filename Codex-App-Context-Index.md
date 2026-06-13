# Codex App 工作机制 — 系列索引

> 本系列通过 [claude-tap](https://github.com/liaohch3/claude-tap) 导入的本地 Codex App transcript，以及可选 CDP WebSocket 证据，拆解 Codex App 桌面运行时的上下文、工具循环和可观测边界。
> 所有结论标注可信度（✅ 确定 / ⚠️ 高置信推断 / ❓ 未知）。没有在 transcript 或 CDP 中看到的行为，不写成确定结论。

---

## 如何读本系列

**Codex App 与 Codex CLI 不是同一个观测面。**

已有的 [[Codex 工作机制|Codex-Working-Mechanism]] 主要讲 Codex CLI 通过 OpenAI Responses API / WebSocket 运行时的 trace。本系列讲 Codex App 桌面端：它把会话写入本地 `~/.codex/sessions` JSONL，`claude-tap --tap-client codexapp` 不启动代理，而是监听 transcript 并重建 viewer 友好的 Responses 记录。

**主要证据来源**：

| 来源 | 说明 | 可信度 |
|------|------|--------|
| 本地 Codex App transcript | `CODEX_HOME/sessions` 或 `~/.codex/sessions` 下的 JSONL 会话文件 | ✅ 确定 |
| `claude-tap` 导入记录 | `transport=codex-app-transcript`，`method=CODEX_APP_TRANSCRIPT`，`path=/v1/responses` | ✅ 确定 |
| CDP WebSocket capture | 当 Codex App 暴露 debug endpoint 时，通过 Chrome DevTools Protocol 旁路记录 WebSocket frame | ✅ 确定 |
| raw Responses 网络字段 | 只有 CDP 抓到 raw WebSocket 时才可直接确认 | ⚠️ 依证据而定 |

**阅读约定**：

- `session_meta` = transcript 的会话元信息，包含 cwd、版本、来源、基础指令和动态工具。
- `turn_context` = 每次模型轮次的运行上下文，包含 model、workspace、sandbox、approval、summary 等状态。
- `response_item` = Codex App 写入的 typed item，例如 message、reasoning、function_call、function_call_output。
- `event_msg` = UI / 运行时事件，例如 task_started、agent_message、token_count、web_search_end。
- `function_call` / `function_call_output` = 模型要求本地执行工具，以及本地 runtime 回填的执行结果。

---

## 篇目

| # | 标题 | 核心内容 |
|---|------|---------|
| [一](Codex-App-Context-1) | 本地 Transcript 与运行时日志 | `~/.codex/sessions` JSONL、row type、会话元信息、为什么 App 不走代理 |
| [二](Codex-App-Context-2) | Responses Typed Input | `instructions`、typed `input`、`output`、usage，以及 transcript 如何重建 Responses 形状 |
| [三](Codex-App-Context-3) | Agent Loop 与工具调用 | `function_call` → 本地执行 → `function_call_output` 的循环、并行工具、错误和取消 |
| [四](Codex-App-Context-4) | 上下文续接、压缩与 Token | `turn_context.summary`、token_count、cached tokens、长会话续接边界 |
| [五](Codex-App-Context-5) | Instructions、Skills、Memory 与线程 | 基础指令、developer/user 消息、Skill 注入、Memory、Goal 和线程工具 |
| [六](Codex-App-Context-6) | CDP WebSocket 旁路证据 | debug endpoint、target 选择、Network WebSocket frame 复原、脱敏和局限 |
| [七](Codex-App-Context-7) | 用 claude-tap 复盘 Codex App | 实操命令、Dashboard 阅读顺序、Known Gaps、与 Codex CLI / Claude Code 对比 |

---

## 整体数据流

```text
Codex App UI
  ↓ 写入本地会话日志
~/.codex/sessions/**/*.jsonl
  ↓ claude-tap --tap-client codexapp
codex-app-transcript records
  ↓ 归一化
Responses-style trace:
  request.body.instructions
  request.body.input[]
  request.body.tools[]
  response.body.output[]
  response.body.usage

可选旁路：
Codex App debug endpoint -> CDP Network.* WebSocket events -> raw websocket records
```

核心判断：Codex App 的稳定可观测面是 **本地 transcript**，不是 HTTP reverse proxy。CDP 只能作为补充证据；如果 CDP 不可用，App 复盘仍以本地 session JSONL 为准。

---

## Known Gaps

| 问题 | 当前状态 |
|------|----------|
| Codex App 私有前端 / 桌面壳源码 | 未开源，不能把内部实现写成确定结论 |
| raw 网络 `response.create` 每个字段 | 仅在 CDP 抓到 WebSocket frame 时可确认 |
| 加密 reasoning 内容 | transcript 可能保留 encrypted_content，但不能解读其明文 |
| 自动压缩的精确阈值 | transcript 可见 `summary` 状态和 token 用量；阈值未直接暴露 |
| 后台线程调度细节 | 可见 thread tools 和 transcript 结果；内部队列实现未知 |

---

## 上一篇 / 下一篇

本页为系列入口。从 [（一）本地 Transcript 与运行时日志](Codex-App-Context-1) 开始阅读。
