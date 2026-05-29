# claude-tap 学习笔记

本 wiki 是 `claude-tap` 的学习笔记和源码导读。README 负责告诉用户怎么快速使用；这里更关注：这个项目为什么这样设计、真实 agent API 上下文怎么看、不同 coding agent 的 wire protocol 有什么差异。

这里的机制说明来自 `claude-tap` 源码和本地捕获的真实 trace，是观察视角下的工程笔记；不等同于 Anthropic、OpenAI、Google 或其他 agent 厂商的官方实现文档。

当前内容基于主仓库 `main` 分支整理，重点参考：

- [`README_zh.md`](https://github.com/liaohch3/claude-tap/blob/main/README_zh.md)
- [`docs/support-matrix.zh.md`](https://github.com/liaohch3/claude-tap/blob/main/docs/support-matrix.zh.md)
- [`claude_tap/cli.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/cli.py)
- [`claude_tap/proxy.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/proxy.py)
- [`claude_tap/forward_proxy.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/forward_proxy.py)
- [`claude_tap/ws_proxy.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/ws_proxy.py)
- [`claude_tap/viewer.py`](https://github.com/liaohch3/claude-tap/blob/main/claude_tap/viewer.py)

## 推荐阅读顺序

1. [[项目产品介绍|Product-Overview]]
2. [[项目架构介绍|Architecture]]
3. [[观察机制详解：如何拦截 Agent 流量|How-Claude-Code-Is-Observed]]
4. [[Claude Code 工作机制（9 篇系列）|Claude-Code-Context-Index]]
5. [[Codex 工作机制：从真实 Trace 理解|Codex-Working-Mechanism]]
6. [[Gemini 工作机制：从真实 Trace 理解|Gemini-Working-Mechanism]]
7. [[Antigravity 工作机制：从真实 Trace 理解|Antigravity-Working-Mechanism]]
8. [[当前支持 Agent 横向对比|Agent-Comparison]]
9. [[如何阅读一份 Trace|Reading-Traces]]
10. [[新增 Agent 支持方法论|Adding-New-Agent]]
11. [[使用 Q&A|FAQ]]
12. [[案例笔记|Case-Studies]]

## 一句话理解项目

`claude-tap` 是一个本地代理和 trace viewer。它把 Claude Code、Codex CLI、Gemini CLI、Kimi CLI、OpenCode、Pi、Hermes Agent、Cursor CLI、Qoder CLI、Antigravity CLI 等 coding agent 的真实 API 流量抓下来，让你能看到系统提示词、对话历史、工具 schema、工具调用、工具结果、流式响应、token 用量和请求 diff。

## 深入阅读：Claude Code 工作机制（9 篇）

本系列通过 claude-tap 抓取的真实 API trace，逆向分析 Claude Code 的运行时行为——涵盖请求结构、Agent Loop、上下文压缩、Skills、Memory、Task、Plan Mode、MCP 集成、子代理共 9 篇。

➡️ **[[系列索引|Claude-Code-Context-Index]]**

## 学习目标

- 从产品视角理解 `claude-tap` 解决的问题。
- 从架构视角理解 reverse proxy、forward proxy、SSE、WebSocket、trace writer 和 viewer 的协作关系。
- 从 Claude Code 的工作机制理解 coding agent 的上下文管理方式。
- 从 Codex 的 Responses API、WebSocket、typed input 和 compact 机制理解它的 agent runtime。
- 从 Antigravity 的 `CLOUD_CODE_URL` bridge 理解某些客户端为什么需要 forward proxy 加原生模型 URL 覆盖。
- 对比不同 agent 的认证、上游 target、传输方式和 trace 可读性。
- 学会拿一份真实 trace 反推 agent 为什么做出某个行为。
