# Claude Code 上下文管理

这一页从 `claude-tap` 能观察到的 HTTP 请求出发，解释 Claude Code 的上下文是如何进入模型请求的。这里说的“上下文”不是抽象概念，而是实际出现在 `/v1/messages` 请求体里的字段。

## Claude Code 的典型请求结构

Claude Code 使用 Anthropic Messages API 风格。一个请求通常包含：

| 字段 | 含义 |
| --- | --- |
| `model` | 本轮使用的模型 |
| `system` | 系统提示词，可能是字符串或分块列表 |
| `messages` | 对话历史、用户输入、工具结果 |
| `tools` | 暴露给模型的工具 schema |
| `tool_choice` | 工具选择策略 |
| `stream` | 是否使用 SSE 流式响应 |
| `metadata` | 客户端附加元数据 |

在 viewer 里，最值得看的几个区域是 System Prompt、Messages、Tools、Response、Token Usage 和 Diff。

## 一轮对话里模型看到了什么

一次普通用户输入进入 Claude Code 后，真实请求里通常会有三类上下文：

1. 系统层上下文：Claude Code 自己的运行规则、工具使用规则、安全约束、工作区说明。
2. 对话层上下文：用户历史输入、assistant 历史输出、当前用户输入。
3. 工具层上下文：工具名称、描述、参数 schema，以及上一轮工具调用结果。

`claude-tap` 的价值在于把这三类东西放到同一个 viewer 里。很多时候 agent “没按预期做事”，不是模型能力问题，而是某段上下文根本没有进入请求。

## Tool use 和 tool result

Claude Code 的工具调用通常分两步：

```mermaid
sequenceDiagram
    participant User
    participant ClaudeCode as Claude Code
    participant Model
    participant Tool

    User->>ClaudeCode: 提出任务
    ClaudeCode->>Model: system + messages + tools
    Model-->>ClaudeCode: assistant content: tool_use
    ClaudeCode->>Tool: 执行工具
    Tool-->>ClaudeCode: 工具结果
    ClaudeCode->>Model: messages + tool_result
    Model-->>ClaudeCode: 最终回答或继续 tool_use
```

在 trace 里可以重点检查：

- assistant response 是否包含 `tool_use` block。
- 下一条请求的 `messages` 是否包含对应 `tool_result`。
- `tool_use_id` 是否能和工具结果对上。
- 工具输出是否过长，导致 token 明显增加。

## 多轮上下文如何增长

多轮对话不是只发送“最新一句”。一般会把历史 messages 带入下一轮请求，至少包括对当前任务有用的对话、工具调用和工具结果。

观察方式：

- 打开第 N 轮和第 N+1 轮。
- 使用 viewer 的 structural diff。
- 看 Messages 区域新增了什么。
- 看 System Prompt 和 Tools 是否稳定。
- 看 Token Usage 是否随历史增长而上升。

如果 diff 显示历史消息没有按预期进入下一轮，就要检查客户端自己的上下文裁剪策略、继续会话参数，以及是否发生了新的会话启动。

## Token 与 cache

viewer 会展示：

- input tokens
- output tokens
- cache read tokens
- cache creation tokens

这些来自 API response 的 usage 字段，并经过 `claude_tap/usage.py` 做统一归一化。

需要注意：viewer 顶部统计是已捕获请求的累计 input + output token，不等同于 Claude Code UI 里 `/context` 显示的当前上下文占用。

## 用 trace 分析 Claude Code 行为的路径

1. 先看 System Prompt：确认规则是否注入。
2. 再看 Messages：确认用户任务、历史对话和工具结果是否存在。
3. 再看 Tools：确认模型是否真的拿到了预期工具。
4. 再看 Response：确认模型选择了文本还是工具调用。
5. 最后看 Diff 和 Token：判断变化来自哪里。

这比直接看终端输出可靠得多，因为终端输出是结果，trace 才是模型当时实际看到的输入。
