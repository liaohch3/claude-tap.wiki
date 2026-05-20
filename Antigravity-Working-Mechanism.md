# Antigravity CLI 工作机制：观察视角导读

本文从 `claude-tap` 的 trace 视角说明 Antigravity CLI 的启动链路、模型请求、工具上下文和常见诊断点。这里的结论来自本地真实 trace 和 `claude-tap` 源码观察，不是 Google、Anthropic 或 Antigravity 的官方协议文档。

如果你还不了解 `claude-tap` 的代理模式，先看 [[观察机制详解|How-Claude-Code-Is-Observed]]；如果你想对比 Google Code Assist 风格的上下文，可以先看 [[Gemini 工作机制|Gemini-Working-Mechanism]]。

## 先给一个整体结论

Antigravity CLI 和 Gemini CLI 很接近，但有一个关键差异：它的 Code Assist 模型链路不完全依赖普通 `HTTPS_PROXY`。在观察样本中，CLI 的启动、鉴权和 feature flag 请求可以通过 forward proxy 捕获；真正的模型请求需要额外通过 `CLOUD_CODE_URL` 指回本地代理。

因此 `claude-tap` 对 `agy` 的集成策略是：

```text
HTTPS_PROXY=http://127.0.0.1:<tap-port>
CLOUD_CODE_URL=http://127.0.0.1:<tap-port>
target=https://daily-cloudcode-pa.googleapis.com
```

用户不需要手动设置这些变量。正常运行命令仍然是：

```bash
claude-tap --tap-client agy --tap-live
```

在 macOS 上，`agy` 的 Go TLS 栈可能不读取进程级 CA 环境变量。`claude-tap` 会把本地 CA 自动信任到当前用户 login keychain，不使用 `sudo`，也不写 System keychain。

## 启动阶段有哪些流量

Antigravity CLI 启动时会先访问一批控制面和账号相关接口。常见路径包括：

| 路径 | 作用 | 阅读方式 |
| --- | --- | --- |
| `/api/client/register` | 注册 Unleash / feature flag client | 启动噪声，不是模型上下文 |
| `/api/client/features` | 拉取功能开关 | 周期性出现，通常可折叠 |
| `/oauth2/v2/userinfo` | 读取 Google OAuth 用户信息 | 鉴权确认 |
| `/manifests/darwin_arm64.json` | 检查 Antigravity CLI 更新 | 版本检查 |
| `/token` | OAuth token 刷新 | 鉴权流 |

这些记录解释了为什么 Antigravity 必须默认使用 forward proxy：它不是只请求一个模型 API endpoint，而是先和 Google OAuth、Unleash、自动更新和 Code Assist backend 建立运行环境。

## Code Assist 控制面

模型请求前后还会出现一组 `/v1internal:*` 控制面调用：

| 路径 | 作用 |
| --- | --- |
| `/v1internal:loadCodeAssist` | 初始化 Code Assist 配置、tier 和项目上下文 |
| `/v1internal:fetchAvailableModels` | 获取可用模型列表 |
| `/v1internal:fetchUserInfo` | 获取 Code Assist 用户信息 |
| `/v1internal:fetchAdminControls` | 获取管理员策略 |
| `/v1internal:listExperiments` | 获取实验配置 |
| `/v1internal:recordCodeAssistMetrics` | 记录模型调用指标 |
| `/v1internal:recordTrajectoryAnalytics` | 记录 agent 轨迹分析 |

这些请求会让 trace 的 turn 编号看起来很“碎”。例如模型请求之间夹着 metrics、experiments 和 features 请求时，viewer 里只过滤 `streamGenerateContent` 会看到 turn 14、24、26、28 这样的跳号。这不是模型轮次丢失，而是被过滤掉的辅助请求仍然占用了全局 turn 编号。

## 真正的模型请求

Antigravity 的主对话请求通常是：

```text
POST /v1internal:streamGenerateContent?alt=sse
```

请求体是 Gemini / Code Assist 风格：

| 字段 | 含义 |
| --- | --- |
| `model` | 实际使用的模型，例如 `claude-sonnet-4-6` 或 `gemini-3.1-flash-lite` |
| `request.systemInstruction` | 系统提示词 |
| `request.contents` | 对话历史、工具调用和工具结果 |
| `request.tools[].functionDeclarations` | 暴露给模型的工具 schema |
| `generationConfig` | 生成参数 |

一个 Antigravity 会话里可能同时出现 Anthropic 模型名和 Gemini 模型名。它们仍走同一种 Code Assist `streamGenerateContent` 协议，所以 viewer 应该按协议结构读，而不是只按模型供应商名称判断。

## Tools 和上下文结构

Antigravity 暴露给模型的工具会出现在 `functionDeclarations` 中。观察样本中可以看到类似这些本地工程能力：

```text
list_dir
view_file
```

后续版本或不同模式下工具列表可能更多。阅读 trace 时重点看三点：

1. `functionDeclarations` 是否存在，说明本轮模型能看到哪些工具。
2. response `parts` 里是否出现 `functionCall`。
3. 下一轮 `request.contents` 是否回填对应 `functionResponse`。

这和 Claude Code 的 `tool_use` / `tool_result`、Codex 的 typed input / output 是同一类概念，只是 wire format 不同。

## Response 和 thinking

Antigravity 的 SSE response 可以包含：

| part | 含义 |
| --- | --- |
| `thought: true` + `text` | 可观察到的 thinking / planning 片段 |
| `text` | 最终输出文本 |
| `functionCall` | 请求调用工具 |
| `usageMetadata` | token 用量 |

`claude-tap` viewer 会把这些转换成通用的 Response、Tools、System Prompt、Messages 和 Usage 视图。看到 `thinking` block 并不代表它是最终回答；最终回答通常是后面的普通 `text` part。

## 为什么会看到 turn 跳号

trace 中的 `turn` 是全局请求编号，不是“用户对话轮次”。Antigravity 会并发发起请求，且很多辅助请求会被 viewer 的路径过滤折叠掉，所以常见三种现象：

1. **写入顺序和 turn 顺序不同**：并发请求按完成时间写 JSONL，可能先写 turn 2，再写 turn 1。
2. **过滤后看起来跳号**：只看 `/v1internal:streamGenerateContent` 时，中间的 metrics、features、experiments 被隐藏。
3. **上游连接失败会形成缺口**：旧版本 forward proxy 在 upstream connect error 时只写 log，不写 JSONL；修复后会记录一条 `502` trace record，避免真正的编号缺口。

判断是否真的丢记录，不能只看 sidebar 的 visible turns；应该同时看 trace log：

```text
[Turn N] -> ...
[Turn N] <- ...
[Turn N] upstream error: ...
```

如果 log 里有 `upstream error` 但 JSONL 里没有对应 turn，说明是代理记录层的问题，不是 Antigravity 模型上下文丢了。

## 阅读 Antigravity Trace 的推荐顺序

1. 先过滤 `/v1internal:streamGenerateContent`，定位真实模型请求。
2. 看 `model`，确认本轮实际路由到 Sonnet 还是 Gemini。
3. 展开 `System Prompt`、`Messages`、`Tools` 和 `Response`。
4. 再回头看相邻的 `recordCodeAssistMetrics`、`recordTrajectoryAnalytics` 和 `listExperiments`。
5. 如果 turn 有缺口，打开 `.log` 文件确认是否是上游连接失败。

这个顺序比从 turn 1 顺序读更有效，因为 Antigravity 的启动和后台轮询流量很多。

## 和 Gemini CLI 的关键差异

| 维度 | Gemini CLI | Antigravity CLI |
| --- | --- | --- |
| 默认代理模式 | forward | forward |
| 模型 API 捕获 | 主要依赖 proxy env | 需要 `CLOUD_CODE_URL` bridge |
| 核心路径 | `/v1internal:streamGenerateContent` | `/v1internal:streamGenerateContent` |
| 上游 target | Google Generative Language / Code Assist 相关 endpoint | `daily-cloudcode-pa.googleapis.com` |
| macOS CA | 通常可通过 env 覆盖 | 需要用户 login keychain trust |
| viewer 解析 | Gemini contents / parts | 同样按 Gemini contents / parts 解析 |

所以 Antigravity 的特殊点不是 response schema 全新，而是“模型链路如何被导入本地代理”。`CLOUD_CODE_URL` bridge 是当前集成的关键。
