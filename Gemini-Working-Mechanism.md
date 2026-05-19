# Gemini CLI 工作机制：从一份真实 Trace 理解

本文用一份真实的 Gemini CLI 会话解释 Gemini 的工作机制。数据来自本地捕获的一份 trace：`.traces/2026-05-19/trace_172645.jsonl`。该 trace 包含了 Gemini 的初始化流程、遥测日志以及实际的模型推理请求。

如果你还没有理解 `claude-tap` 是怎么抓到这些请求的，先看 [[观察机制详解|How-Claude-Code-Is-Observed]]；如果你想对照其他工具的上下文方式，可以看 [[Claude Code 上下文管理|Claude-Code-Context]] 和 [[Codex 工作机制|Codex-Working-Mechanism]]。

## 先给一个整体结论

从这份 trace 看，Gemini CLI 的工作机制可以概括为：

> Gemini 深度集成了 Google Cloud 和 Gemini Code Assist 的生态。在进行任何模型请求之前，它会进行复杂的初始化（OAuth 鉴权、获取套餐层级、拉取实验开关和用户配额）。真正的对话通过发送 `contents` 数组到 `/v1internal:generateContent` 接口完成，同时会向 Google Play 节点发送丰富的遥测和性能日志。

与 Claude Code 和 Codex 的最大差异是：Gemini 更像是一个云端 IDE 插件的终端化版本。它高度依赖 Google 内部的 `cloudcode-pa.googleapis.com` API，拥有极强的权限管控和状态遥测设计。

## claude-tap 看到的 Gemini 链路

这份 trace 是 Gemini 的默认抓取模式。由于 Gemini CLI (Google OAuth / Code Assist 流量) 会向多个 Google 端点发送请求，`claude-tap` 默认对 Gemini 使用 **forward proxy（正向代理）** 模式。

在启动时，`claude-tap` 会注入代理相关的环境变量，使 Gemini CLI 中遵循 proxy env 且信任本地 CA 的 HTTPS 请求经过本地代理，从而截获：
*   `oauth2.googleapis.com` (鉴权)
*   `cloudcode-pa.googleapis.com` (核心服务与推理)
*   `play.googleapis.com` (遥测日志)

## 第一步：复杂的启动与鉴权握手

在实际发送你的 Prompt 之前，Gemini 会在后台执行一系列初始化请求：

1. **刷新 Token (`/token`)**:
   使用 `refresh_token` 换取新的 `access_token`。
2. **验证 Token (`/tokeninfo`)**:
   检查 Token 的有效性、绑定邮箱以及权限范围（如 `https://www.googleapis.com/auth/cloud-platform`）。
3. **加载服务层级 (`/v1internal:loadCodeAssist`)**:
   返回当前账号的订阅套餐。例如这份 trace 中显示了：
   `"id": "standard-tier", "name": "Gemini Code Assist"` 以及可选的付费层级 `"id": "g1-pro-tier", "name": "Gemini Code Assist in Google One AI Pro"`。
4. **获取用户配额 (`/v1internal:retrieveUserQuota`)**:
   返回不同模型的请求额度（如 `gemini-2.5-flash`, `gemini-3.1-pro-preview` 等），以便在客户端进行限流控制。
5. **拉取实验开关 (`/v1internal:listExperiments`)**:
   返回一个庞大的实验性 ID 数组（A/B Test）以及 JSON 格式的客户端控制策略，例如允许执行的安全系统命令 (`system_allowlist`) 和被标记为危险的命令 (`dangerous_binaries`，如 `rm`, `sudo`, `docker run` 等）。
6. **获取管理员控制策略 (`/v1internal:fetchAdminControls`)**。

## 第二步：丰富的遥测与打点机制

在 trace 中，我们会看到请求发往 `play.googleapis.com/log?format=json&hasfast=true`。
Gemini 会详细记录自身的运行状态，例如：

*   **启动性能 (`startup_stats`)**: 精确记录从 `cli_startup`, `load_settings`, `authenticate` 到 `discover_tools` 每一步的 CPU 耗时（精确到微秒）。
*   **路由决策 (`model_routing`)**: 记录内部是如何选择模型的，例如 `[Score: 10 / Threshold: 95] The user is asking for a high-level summary...`。这表明 Gemini CLI 内部有一个路由引擎（如 `agent-router/NumericalClassifier`），会根据用户的 Prompt 动态决定使用哪个模型（如 `gemini-3-flash-preview`）。
*   **请求日志 (`api_request` 和 `api_response`)**: 记录每次请求的 token 消耗、缓存命中情况、使用的模型和持续时间。

## 第三步：真正的模型推理请求

实际的生成请求会发往：
```text
POST /v1internal:generateContent
Host: cloudcode-pa.googleapis.com
```

### Request 结构

以 Turn 12 为例，请求体的核心字段是：

```json
{
  "model": "gemini-2.5-flash-lite",
  "project": "inductive-hope-k2hmx",
  "user_prompt_id": "session-summary-generation",
  "request": {
    "contents": [
      {
        "role": "user",
        "parts": [
          { "text": "Summarize the user's primary intent or goal in this conversation..." }
        ]
      }
    ]
  },
  "generationConfig": {
    "temperature": 0,
    "topP": 1,
    "maxOutputTokens": 2000
  },
  "session_id": "13192480-4fbd-471b-aacc-8a131f65c468"
}
```

*   **`model`**: 动态指定的模型名称，由之前的 model routing 决定。
*   **`contents`**: 对话历史。使用 `role`（如 `user` 或 `model`）和 `parts`。如果有图片或文件引用，也会包含在 content 中。
*   **`session_id`**: 会话跟踪 ID。

### Response 结构

对应的响应会返回：

```json
{
  "candidates": [
    {
      "content": {
        "role": "model",
        "parts": [
          {
            "thoughtSignature": "AY89a1...",
            "text": "Upgrade and configure claude-tap to manage custom API targets and models."
          }
        ]
      },
      "finishReason": "STOP"
    }
  ],
  "usageMetadata": {
    "promptTokenCount": 1396,
    "candidatesTokenCount": 15,
    "totalTokenCount": 1411,
    "promptTokensDetails": [ ... ]
  }
}
```

*   **`candidates`**: 包含模型返回的内容。注意 `parts` 中可能会有 `thoughtSignature` 字段，这代表了模型思考过程的某种内部表示或加密签名。
*   **`usageMetadata`**: 详细记录了 token 使用情况。Gemini 同样支持 Prompt Caching（上下文缓存），在这里可以通过 `promptTokensDetails` 查看缓存命中的细节，节省多轮对话的 token 消耗。

## 和 Claude Code、Codex 的关键差异

| 维度 | Claude Code | Codex CLI | Gemini CLI |
| --- | --- | --- | --- |
| 代理模式 | Reverse Proxy | Reverse Proxy | **Forward Proxy** (由于多端点请求) |
| 核心 API | Anthropic Messages | OpenAI Responses | **Google Cloud Code API** (`generateContent`) |
| 状态保持 | Messages 回填 | `previous_response_id` 状态链 | 在这份 trace 中主要依靠 `contents` + `session_id` |
| 安全/工具控制| 通过 System Prompt 约束 | 在 `instructions` 和 Tool Schema 中定义 | 启动时拉取中心化的 `listExperiments` 策略（白名单/黑名单）|
| 遥测日志 | 无显式独立日志端点 | 无显式独立日志端点 | **大量的 `/log` 遥测到 Play 端点**，包含精确性能和路由日志 |
| 模型选择 | 用户显式指定 | 用户显式指定 | 内部包含智能 **`model_routing`** 引擎动态选择最佳模型 |

## 小结

阅读 Gemini 的 trace 时，你需要意识到：

1. **不要被前面的鉴权请求淹没**：前几个 Turn 通常全是 `/token`, `/tokeninfo`, `/v1internal:listExperiments` 等。这是 Gemini 特有的生态依赖。
2. **关注遥测打点**：Gemini 会通过 `/log` 接口暴露出很多客户端内部的决策（比如为什么自动切换到了 Flash 模型），这在其他 CLI 工具中是看不到的。
3. **真正的上下文在 `generateContent` 中**：去找 `request.contents`，这里才是真正带给模型的对话和文件。
4. **Token 缓存依然关键**：像 Claude 和 Codex 一样，Gemini 在多轮对话中会利用缓存机制，`usageMetadata` 是了解其成本的重点。

通过 `claude-tap` 的 trace，你能清晰地看到这个深度融合了 Google Cloud 能力的 CLI 是如何处理鉴权、决策模型以及构建最终提示词的。
