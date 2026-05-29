# Gemini CLI 工作机制：观察视角导读

> **归档声明**：Gemini CLI 已于 2026-06-18 起停止服务。本文档作为历史参考保留，不再更新。

本文不是要求读者拿到某一份 `.traces/` 文件再逐行对照，而是总结 `claude-tap` 在 Gemini CLI 会话中通常能观察到的链路、字段和诊断方法。文中的例子来自一次本地捕获的真实 trace，但所有路径、模型名和字段都应理解为“观察样本”，不是 Google 官方接口文档。

如果你还不了解 `claude-tap` 是怎么抓到这些请求的，先看 [[观察机制详解|How-Claude-Code-Is-Observed]]；如果你想对照其他工具的上下文方式，可以看 [[Claude Code工作机制|Claude-Code-Context]] 和 [[Codex 工作机制|Codex-Working-Mechanism]]。

## 先给一个整体结论

从 `claude-tap` 的观察视角看，Gemini CLI 和 Claude Code / Codex 的差异主要在三点：

1. **Gemini CLI 默认更适合 forward proxy**：它会访问多个 Google endpoint，不是单一 base URL 能完整覆盖。
2. **真正的模型上下文在 `generateContent` / `streamGenerateContent` 请求里**：上下文主体是 Gemini 风格的 `contents`、`parts` 和 `functionDeclarations`。
3. **Gemini CLI 的外围流量很多**：鉴权、配额、实验开关、管理员策略、遥测和版本检查都会出现在 trace 里。读 trace 时要先把这些和真实模型请求分开。

换句话说，Gemini CLI 更像一个和 Google Code Assist / Cloud Code 生态深度绑定的终端 agent。`claude-tap` 的价值不是只抓到最终回答，而是把这些外围请求和真正模型请求放在同一条时间线上。

## 先按 Host 和 Path 分层

一份 Gemini trace 通常先按 host 分层，而不是直接看 turn 编号。

| Host | 常见内容 | 读法 |
| --- | --- | --- |
| `oauth2.googleapis.com` | `/token`、`/tokeninfo` | 鉴权和 token 校验，不是模型上下文 |
| `cloudcode-pa.googleapis.com` | `loadCodeAssist`、`retrieveUserQuota`、`listExperiments`、`generateContent` | Gemini CLI 的核心控制面和模型请求 |
| `play.googleapis.com` | `/log?format=json&hasfast=true` | 遥测和性能日志，信息量大但敏感字段也多 |
| `registry.npmjs.org` | `@google/gemini-cli` 包信息 | 版本检查 |
| `github.com` | git fetch / clone | 当前任务自己的网络操作，不一定属于 Gemini runtime |

这一步可以避免误读。例如 trace 里有大量 `/log` 请求，并不代表模型调用很多；真正需要优先看的通常是 `cloudcode-pa.googleapis.com` 下的生成接口。

## 启动阶段：鉴权、配额和策略

Gemini CLI 在真正发起模型请求前，通常会先做一批初始化请求：

| 请求 | 作用 |
| --- | --- |
| `/token` | 用 refresh token 换取 access token |
| `/tokeninfo` | 校验 token、账号和 scope |
| `/v1internal:loadCodeAssist` | 获取 Code Assist tier、项目和订阅信息 |
| `/v1internal:retrieveUserQuota` | 获取模型额度和限流相关信息 |
| `/v1internal:listExperiments` | 获取实验开关、功能 flag 和策略配置 |
| `/v1internal:fetchAdminControls` | 获取管理员控制策略 |

这些请求解释了为什么 Gemini CLI 适合 forward proxy：它不是只访问一个模型 API host，而是先和 Google 的鉴权、配额、实验系统、Code Assist backend 建立运行环境。

阅读时要注意边界：这些接口能说明 Gemini CLI 的运行依赖，但不要把单次 trace 中的 tier、项目名、实验 ID 或策略值写成通用结论。

## 模型请求：generateContent 和 streamGenerateContent

Gemini 的真实模型请求主要有两类：

```text
POST /v1internal:generateContent
POST /v1internal:streamGenerateContent?alt=sse
```

非流式 `generateContent` 常见于摘要、会话准备、轻量判断等场景。流式 `streamGenerateContent` 才更像主对话 turn。

请求体一般包含这些核心字段：

| 字段 | 含义 |
| --- | --- |
| `model` | 本轮实际使用的 Gemini 模型 |
| `project` | Code Assist 关联项目 |
| `user_prompt_id` | 会话或请求标识，可能包含 session 维度信息 |
| `request.contents` | Gemini 风格上下文，按 `role` + `parts` 组织 |
| `request.tools[].functionDeclarations` | 暴露给模型的工具 schema |
| `generationConfig` | 生成参数，例如 temperature / topP / maxOutputTokens |
| `session_id` | 会话跟踪 ID |

和 Anthropic Messages / OpenAI Responses 不同，Gemini 的上下文不是 `messages` 或 typed `input`，而是 `contents`。每个 content 有 `role`，每个 `parts` 可以包含 text、functionCall、functionResponse、thoughtSignature 等不同形态。

## Contents 如何增长

在观察到的会话中，`streamGenerateContent` 的 `contents` 呈现线性增长：

```text
user + user
user + user + model + user
user + user + model + user + model + user
...
```

这说明 Gemini CLI 会把模型输出、工具调用和工具结果持续回填到后续请求里。具体表现是：

- `role=user` 里可能包含用户输入，也可能包含工具返回的 `functionResponse`。
- `role=model` 里可能包含模型文本、`functionCall` 或 `thoughtSignature`。
- 多轮后 `contents` 不是“聊天文本列表”，而是带工具事件的上下文历史。

这里仍然要保持措辞谨慎：这只是这类 trace 中能观察到的增长模式，不代表 Gemini CLI 在所有会话、所有版本里都不会压缩或裁剪。

## Tools：functionDeclarations

Gemini CLI 会把本地能力以 Gemini `functionDeclarations` 暴露给模型。观察样本中每轮主请求都带同一组工具 schema，例如：

```text
read_file
write_file
replace
run_shell_command
read_background_output
list_background_processes
list_directory
grep_search
glob
web_fetch
google_web_search
enter_plan_mode
ask_user
invoke_agent
activate_skill
update_topic
```

读 trace 时重点看三件事：

1. 本轮 `functionDeclarations` 是否存在。
2. 模型 response 是否出现 `functionCall`。
3. 下一轮 `contents` 是否出现对应的 `functionResponse`。

如果工具没有被调用，不要先猜模型“不会用工具”；先确认工具 schema 是否真的传给了模型。

## Response：文本、thought 和工具调用

Gemini response 的主要结构是：

```json
{
  "candidates": [
    {
      "content": {
        "role": "model",
        "parts": []
      },
      "finishReason": "STOP"
    }
  ],
  "usageMetadata": {}
}
```

`parts` 里可能出现：

| part | 含义 |
| --- | --- |
| `text` | 模型输出文本 |
| `thought: true` + `text` | trace 中可观察到的思考/规划片段 |
| `thoughtSignature` | 用于延续模型内部思考状态的签名类字段 |
| `functionCall` | 模型请求调用工具 |
| `functionResponse` | 后续请求中回填的工具结果 |

这部分值得写进 wiki，因为它解释了 Gemini trace 为什么既像聊天记录，又像工具事件日志。读者即使没有具体 trace，也能知道应该在 `parts` 中找什么。

## 遥测：有价值，但不要原样公开

Gemini CLI 会向 `play.googleapis.com/log?format=json&hasfast=true` 发送大量遥测。观察样本里能看到这些 event 类型：

```text
api_request
api_response
api_error
tool_call
file_operation
model_routing
startup_stats
start_session
new_prompt
slash_command
approval_mode_switch
approval_mode_duration
edit_strategy
tool_output_truncated
```

这些信息有诊断价值：

- `startup_stats` 能解释启动慢在哪里。
- `model_routing` 能解释为什么某轮被路由到某个模型。
- `api_request` / `api_response` 能补充 token、模型和耗时信息。
- `tool_output_truncated` 能解释模型为什么只看到部分工具输出。

但遥测也可能包含账号、硬件、实验 ID、feature flag、项目和本地环境信息。公开分享 trace 或写 wiki 时，只总结类别，不贴原始 payload。

另外，某些 `/log` 请求返回 400 并不一定代表模型请求失败。判断 Gemini 是否正常工作，应优先看 `generateContent` / `streamGenerateContent` 的状态和 response。

## 如何实际阅读 Gemini Trace

推荐顺序：

1. **先按 host 过滤**：优先看 `cloudcode-pa.googleapis.com`。
2. **跳过初始化噪声**：`/token`、`/tokeninfo`、`loadCodeAssist`、`retrieveUserQuota` 只用于理解运行环境。
3. **定位真实模型请求**：找 `generateContent` 和 `streamGenerateContent`。
4. **看 `request.contents`**：确认用户输入、历史模型输出、工具结果是否进入上下文。
5. **看 `functionDeclarations`**：确认工具 schema 是否传给模型。
6. **看 response `parts`**：区分 text、thought、functionCall。
7. **用 telemetry 辅助解释**：必要时再看 `model_routing`、`tool_call`、`api_response` 等日志。

这个顺序比从 Turn 1 开始逐条读更有效，因为 Gemini trace 的前半部分经常是控制面和遥测，不是模型上下文。

## 对 claude-tap 的启发

这份 trace 也暴露出几个对 `claude-tap` 有价值的改进方向：

1. **Gemini streaming SSE 需要更强的结构化重组**
   `streamGenerateContent?alt=sse` 的响应里包含 `data:` 事件、`candidates`、`parts` 和 `usageMetadata`。如果 viewer 只把它当 raw text 展示，读者需要手动解析；更理想的是像 Anthropic / OpenAI SSE 一样重组成标准 response body。

2. **遥测记录需要更明确的隐私提示**
   `/log` payload 可能包含账号、设备、实验和功能配置。trace 分享前不能只依赖 header 脱敏，body 也需要人工检查。

3. **Gemini 页面应该强调过滤路径**
   Gemini trace 的噪声比 Claude Code / Codex 更高。viewer 如果能提供更好的 host/path 分组，读 Gemini 会更容易。

## 和 Claude Code、Codex 的关键差异

| 维度 | Claude Code | Codex CLI | Gemini CLI |
| --- | --- | --- | --- |
| 默认代理模式 | reverse | reverse | forward |
| 核心 API 风格 | Anthropic Messages | OpenAI Responses | Gemini `generateContent` |
| 上下文主体 | `system` + `messages` | `instructions` + typed `input` | `contents` + `parts` |
| 工具 schema | `tools` | `tools` | `functionDeclarations` |
| 工具调用 | `tool_use` / `tool_result` | `function_call` / `function_call_output` | `functionCall` / `functionResponse` |
| 外围流量 | 相对少 | models / responses / compact | 鉴权、配额、实验、遥测、版本检查 |
| 阅读重点 | messages 增长和 tool_result 回填 | previous_response_id、input items、compact | host/path 过滤、contents、functionDeclarations、telemetry |

## 小结

理解 Gemini CLI trace 的关键不是记住某个 turn，而是先分清三类流量：

1. **控制面**：鉴权、配额、tier、实验开关、管理员策略。
2. **模型面**：`generateContent` / `streamGenerateContent`，包含真正上下文、工具 schema 和 response parts。
3. **遥测面**：启动性能、模型路由、工具调用、文件操作和错误记录。

这样读 trace 时，读者即使没有拿到原始 `.jsonl`，也知道该如何定位“模型当时看到了什么”、工具为什么被调用、以及哪些外围请求不应该被误判为模型行为。
