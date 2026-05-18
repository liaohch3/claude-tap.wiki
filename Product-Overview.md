# 项目产品介绍

`claude-tap` 的产品定位不是“另一个 agent”，而是 agent 运行时的本地可观测性工具。它不替代 Claude Code、Codex CLI 或 Gemini CLI，而是把这些客户端真正发给模型服务的请求记录下来，再用本地 HTML viewer 展示出来。

## 它解决的问题

AI coding agent 的行为经常不好解释：它为什么没看到某个文件、为什么调用了这个工具、为什么上下文突然变大、为什么第二轮回复和第一轮差异很大。普通终端输出只能看到 agent 的最终表现，看不到模型请求里的完整上下文。

`claude-tap` 补上的就是这层“线级可见性”：

- 系统提示词实际是什么。
- 历史 messages 是否进入本轮请求。
- 当前有哪些工具 schema 暴露给模型。
- 模型返回的是文本、thinking、tool use，还是错误。
- 工具结果有没有作为下一轮上下文回传。
- input / output / cache token 如何变化。
- 相邻请求之间到底新增、删除或修改了哪些上下文。

## 核心用户场景

### 调试 agent 行为

当 agent 产生奇怪行为时，先不要猜 prompt，而是打开 trace 看它到底收到了什么。很多问题可以直接归类：

- prompt 没注入。
- 工具 schema 没传。
- 工具结果没回填。
- base URL 指向了错误上游。

注意：如果 trace 里缺少预期请求，可能不是 agent 行为异常，而是部分流量（如 WebSocket 或多 endpoint 请求）绕过了 reverse proxy 未被捕获。此时应切换到 forward proxy 模式。

### 比较多轮上下文变化

viewer 的结构化 diff 适合回答这类问题：

- 第二轮比第一轮多了什么消息。
- system prompt 是否变化。
- 工具调用结果是否进入下一轮。
- token 暴涨来自 system、messages、tools 还是 tool result。

### 保存可复现证据

每次运行会产生：

- `trace_*.jsonl`：每行一个请求-响应记录，适合机器处理。
- `trace_*.log`：代理运行日志。
- `trace_*.html`：自包含 HTML viewer，适合 review、归档和分享。

这些文件默认保存在 `.traces/YYYY-MM-DD/` 下。

## 主要功能

| 功能 | 说明 |
| --- | --- |
| 本地代理 | 支持 reverse proxy 和 forward proxy 两种模式 |
| 流式捕获 | 支持 HTTP/SSE 和 WebSocket，边转发边记录 |
| Trace JSONL | 保留结构化请求、响应、事件和耗时 |
| HTML Viewer | 自包含、可离线打开、零外部依赖 |
| Live Viewer | agent 运行时实时展示新增请求 |
| Structural Diff | 对比相邻请求的 prompt、messages、tools、response |
| Token 分析 | 统一展示 input、output、cache read、cache creation |
| Tool Inspector | 展示工具名称、描述和 schema |
| 多客户端支持 | 同一工作流覆盖多个 coding agent |

## 产品边界

`claude-tap` 只自动脱敏常见认证 header，例如 `Authorization`、`Cookie`、`x-api-key`。它不会全局清洗 prompt、请求 body 或工具输出。因此不要把 secret 写进 prompt、脚本输出或 trace 内容里。

它也不是 hosted dashboard。trace 默认留在本机，HTML viewer 是本地生成的静态文件。
