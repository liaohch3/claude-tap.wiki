# Claude Code 工作机制（二）：Agent Loop 与运行时机制

> 本文基于一条真实 Claude Code 编码会话，观察客户端如何把一次用户请求拆成多轮模型调用、工具执行和结果回填。
>
> 样本环境：`claude-cli/2.1.233`、请求模型字段 `claude-opus-5`；数据由 [claude-tap](https://github.com/liaohch3/claude-tap) 捕获。会话经第三方兼容网关转发，因此本文把**请求侧结构**与**响应侧计量**严格分开。

**系列目录**：

- [（一）请求结构全解](Claude-Code-Context-1)
- **（二）Agent Loop 与运行时机制** ← 本文
- [（三）上下文压缩（Context Compaction）](Claude-Code-Context-3)
- [（四）Skills 技能系统](Claude-Code-Context-4)
- [（五）Memory 记忆系统](Claude-Code-Context-5)
- [（六）Task 任务与后台通知](Claude-Code-Context-6)
- [（七）Plan Mode 与用户确认](Claude-Code-Context-7)
- [（八）MCP 集成](Claude-Code-Context-8)
- [（九）Agent 子代理](Claude-Code-Context-9)

---

## 先给结论

Claude Code 不是“模型一次性生成答案”，而是一个由协议状态驱动的循环：

1. 客户端把 `system + tools + messages` 发给模型；
2. 模型返回文字、一个或多个 `tool_use`；
3. 客户端执行工具，把 `tool_result` 追加回消息历史；
4. 下一次请求携带更新后的历史继续推理；
5. 直到响应的 `stop_reason` 变成 `end_turn`，控制权才交还用户。

这个设计保留了明显的 coding-agent 基因：工具表很大、文件与命令操作是一等能力、长任务可以连续推进。它也带来代价：循环可能很深、上下文越来越重，而且“模型决定停止”不等于“任务已经被外部证据验证完成”。

本文只使用三种证据等级：

| 标记 | 含义 |
|------|------|
| **Trace 事实** | 能从捕获的 request / response 直接读出 |
| **官方语义** | 来自 Anthropic API 文档 |
| **行为模型** | 为解释协议而写的伪代码或图，不声称是 Claude Code 源码 |

---

## 1. Agent Loop：谁决定继续，谁负责执行

### 1.1 最小闭环

```mermaid
sequenceDiagram
    participant U as 用户
    participant C as Claude Code 客户端
    participant M as Claude API
    participant T as 本地 / MCP 工具

    U->>C: 提交任务
    C->>M: system + tools + messages
    M-->>C: text + tool_use<br/>stop_reason = tool_use
    C->>T: 执行一个或多个工具
    T-->>C: tool_result
    C->>M: 追加 tool_result 后再次请求
    M-->>C: 最终文字<br/>stop_reason = end_turn
    C-->>U: 交还控制权
```

真正控制循环的是两个角色：

- **模型决定下一步意图**：继续调用工具，还是结束本轮；
- **客户端掌握执行权**：校验权限、运行工具、收集结果、组装下一次请求。

所以 Claude Code 既不是纯聊天模型，也不是把完整流程写死的传统工作流。更准确的说法是：**模型负责动态规划，客户端负责受控执行。**

### 1.2 协议行为模型

下面是用于理解报文的伪代码，不是 Claude Code 源码还原：

```typescript
while (true) {
  const response = await messagesApi({ system, tools, messages })

  messages.push({ role: "assistant", content: response.content })

  if (response.stop_reason === "end_turn") break

  if (response.stop_reason === "tool_use") {
    const calls = response.content.filter(block => block.type === "tool_use")
    const results = await executeAllowedTools(calls)

    messages.push({ role: "user", content: results })
  }
}
```

它解释了三个容易混淆的点：

- 一次用户输入可以触发很多次 `/v1/messages` 请求；
- assistant 同一轮可以同时返回 `text` 和 `tool_use`；
- 工具不是模型内部运行的，模型只生成结构化调用，真正执行发生在客户端或 MCP 服务端。

### 1.3 多工具、配对与回填

一轮响应可以包含多个 `tool_use` block。每个调用都有唯一 `id`；结果使用同一个 `tool_use_id` 回填：

```jsonc
// assistant response
{
  "type": "tool_use",
  "id": "toolu_abc",
  "name": "Read",
  "input": {"file_path": "README.md"}
}

// next request: user content block
{
  "type": "tool_result",
  "tool_use_id": "toolu_abc",
  "content": "..."
}
```

`tool_use_id` 是这条链路的关联键。没有它，模型无法可靠地区分多个并行结果分别属于哪个调用。

下面这轮真实响应一次发出了 `WebSearch` 和 `Bash` 两个独立调用。截图只保留公开安全的响应区：

![同一轮响应中的 WebSearch 与 Bash 两个 tool_use](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/ch2-agent-loop-two-tools.png)

在本样本的 1,733 次主循环响应里：

| tool_use 数量 | 响应次数 |
|---------------|----------|
| 0 | 89 |
| 1 | 1,611 |
| 2 | 33 |

这说明**并行能力存在，但并行宽度由任务依赖关系决定**。编码任务经常是“先读结果，再决定下一步”，天然比独立检索更串行；不能把本例最宽为 2 当作产品上限。

### 1.4 失败和取消也是结果

工具结果至少要区分三种状态：

| 状态 | 典型形态 | 下一轮模型能看到什么 |
|------|----------|----------------------|
| 成功 | 正常 `content` | 命令输出、文件内容或结构化数据 |
| 执行失败 | `is_error: true` | 错误文本、退出码或服务错误 |
| 被取消 | `is_error: true` + cancelled 信息 | 调用没有完成 |

失败不会神秘地消失。它会作为历史的一部分进入下一轮，让模型选择重试、换工具、缩小范围或停止。

但这里有一个重要边界：**收到错误之后怎么恢复，是模型策略；工具是否真的成功，是外部事实。** 因此“模型说已经完成”不能替代测试、文件 diff、数据库行或部署状态等验收证据。

### 1.5 对话流里还会出现 `role: system`

顶层 `system` prompt 之外，当前请求的 `messages` 里还可能出现中途插入的 system 消息。例如本样本记录过一条日期切换通知：

```json
{
  "role": "system",
  "content": [
    {
      "type": "text",
      "text": "The date has changed. Today's date is now 2026-08-17. ...",
      "cache_control": {"type": "ephemeral"}
    }
  ]
}
```

这类消息来自运行时，不是用户输入，也不是工具结果。它对 Trace 解析器有直接影响：如果解析逻辑假设 `messages` 里只有 `user` 和 `assistant`，就可能把日期提醒、自动化通知或其他运行时状态错算成用户说过的话。

### 1.6 这种设计好在哪里，又贵在哪里

| 优点 | 对应代价 |
|------|----------|
| 根据新证据动态决定下一步，不必预先写死完整流程 | 路径不完全可预测，长任务可能产生很多往返 |
| 文件、Shell、搜索、MCP 都能接进同一协议 | 工具定义本身会占据大量上下文 |
| 多个独立调用可以同轮发出 | 有依赖关系的编码步骤仍然必须串行 |
| 每个调用和结果都有结构化 ID | 历史越来越长，需要缓存与压缩共同托底 |
| 权限检查留在客户端 | 权限、超时、取消和部分失败增加了状态复杂度 |

这也是 Claude Code 与通用聊天产品最明显的差别：它优先优化的是**持续完成任务**，不是用最少轮次给出一段自然语言回答。

---

## 2. Prompt Cache：缓存的是前缀，不是整场会话

### 2.1 三个请求侧断点

本样本的主循环请求里反复出现三个 `cache_control: {"type":"ephemeral"}` 标记：

```mermaid
flowchart LR
    A[system 0<br/>billing metadata] --> B[system 1<br/>identity]
    B --> C[system 2<br/>behavior rules]
    C --> D[tools<br/>142 definitions in this sample]
    D --> E[messages<br/>conversation history]

    BP1{{cache breakpoint 1}} -.-> B
    BP2{{cache breakpoint 2}} -.-> C
    BP3{{cache breakpoint 3}} -.-> E
```

这三个位置在本样本主循环中保持一致：

| 位置 | 观察 |
|------|------|
| `system[1]` | 固定断点 |
| `system[2]` | 固定断点 |
| `messages` 尾部附近 | 随对话增长向后滑动 |

工具定义没有逐个标记缓存。它们位于后续断点之前，因此会随前缀一起被纳入匹配范围。

这里最值得记住的不是“三”这个数字，而是**前缀缓存模型**：下一轮请求仍会发送完整结构；服务端尝试复用与之前 byte-identical 的前缀。请求内容、顺序或断点位置变化，都可能改变命中结果。

### 2.2 官方计量语义

按 [Anthropic Prompt Caching 文档](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)，输入 token 被拆成三个互不重叠的桶：

| 字段 | 官方含义 |
|------|----------|
| `cache_read_input_tokens` | 从已有缓存读取的前缀 |
| `cache_creation_input_tokens` | 本轮新写入缓存的前缀 |
| `input_tokens` | 不属于以上两类的输入 |

```text
本轮总输入
= cache_read_input_tokens
+ cache_creation_input_tokens
+ input_tokens
```

`ephemeral` 默认 TTL、缓存刷新方式和 lookback 限制都属于服务端语义，应该以官方文档为准，不能只看一次 Dashboard 数字反推。

### 2.3 为什么本样本不做成本结论

这条会话经第三方兼容网关转发。响应中的 `usage` 与官方三桶互斥语义不一致：`input_tokens` 看起来接近总输入，同时又额外返回了 cache read / creation 数值。

因此本文采用一个保守边界：

- **可以确认**：请求上有哪些缓存断点、断点放在哪里、前缀如何增长；
- **不能确认**：这条链路的真实缓存账单、冷启动次数和节省金额；
- **不要使用**：顶部费用汇总或 `cache_read = 0` 去推断产品级 TTL 行为。

如果要验证官方计价，应该使用直连官方端点的响应，并确认三桶相加与总输入口径一致。

---

## 3. Thinking：请求可见，推理正文不可见

### 3.1 自适应配置

本样本每次主循环请求都携带：

```json
{"thinking": {"type": "adaptive"}}
```

这表示客户端不再通过固定 `budget_tokens` 指定一个显式思考预算，而是请求自适应推理。

### 3.2 清理的是历史 thinking

同一批请求还携带：

```json
{
  "context_management": {
    "edits": [
      {"type": "clear_thinking_20251015", "keep": "all"}
    ]
  }
}
```

这条指令描述的是**历史上下文管理**：清除此前已经进入上下文的 thinking 内容，同时保留其余消息。它不能单独证明模型当前轮没有推理，也不能直接解释为什么响应里看不到 thinking。

### 3.3 当前响应能观察到什么

在本样本的主循环响应中，没有观察到 `thinking` 或 `redacted_thinking` content block。

能得出的结论只有：

- 请求侧启用了 `adaptive` thinking；
- 请求侧要求清理历史 thinking；
- 响应侧没有捕获到 thinking block。

至于 thinking 是由 beta 行为隐藏、由中转链路剥离，还是服务端采用了其他返回策略，这条 Trace 无法区分。**“看不见 thinking”不等于“模型没有推理”。**

---

## 4. 主循环之外：旁路请求各做一件小事

并非所有 `/v1/messages` 都属于主 Agent Loop。当前 Trace 还能看到三类形态更窄的请求。

### 4.1 标题预检

标题生成使用一条独立请求：`tools=0`、`messages=1`、thinking disabled，输出一个 JSON 标题。它不需要完整编码工具表。

![标题预检的单条输入与 JSON 输出](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/ch2-title-preflight.png)

这体现了一种很实用的调度原则：**小任务用窄上下文、明确输出格式，一次完成。** 标题生成不是“主 Agent 又走了一遍完整工具循环”。

### 4.2 WebSearch 执行请求

当主循环返回 `WebSearch` tool_use 后，Trace 中会出现更窄的执行请求：

```text
主循环：tools = 142（本样本）
    ↓ WebSearch tool_use
旁路：tools = [web_search]
      messages = 1
      thinking = disabled
    ↓ 检索结果
回填主循环：tool_result
```

本样本共观察到 8 次这种旁路请求。它们与主循环使用了相同的请求模型字段，但工具集合和上下文明显不同。

### 4.3 count_tokens 请求

Trace 还记录了 64 次 `POST /v1/messages/count_tokens`：请求体只保留计数所需字段，不执行工具。

这条第三方链路对该端点返回 404。它能证明两件事：

- 客户端确实发起了 token counting 形态的请求；
- 当前网关不支持这个端点。

但仅凭这批 404，不能继续推断 Claude Code 内部如何降级、是否“全部失败也绝不阻塞”或 count_tokens 在每个场景下的精确用途。那需要客户端日志或直连对照实验。

### 4.4 模型字段与版本字段的边界

这条 Trace 的 1,805 条请求里，request body 的 `model` 字段都为 `claude-opus-5`。这只能说明**捕获点看到的请求字段一致**，不能排除兼容网关在上游继续做路由或字段改写。

同理，billing header 中的构建后缀由 `.73d` 顺序切换为 `.8f7`，且没有交错。可以陈述“Trace 中发生了顺序切换”，但“客户端热更新”“A/B 分流”等具体原因都不是报文本身能证明的。

---

## 5. 把完整生命周期串起来

```mermaid
flowchart TD
    U[用户输入] --> A[组装主请求<br/>system + tools + messages]
    A --> M[POST /v1/messages]
    M --> R{stop_reason}

    R -->|tool_use| P[解析一个或多个 tool_use]
    P --> S{调用类型}
    S -->|本地 / MCP 工具| E[受权限约束地执行]
    S -->|WebSearch| W[窄化旁路请求]
    E --> TR[生成 tool_result]
    W --> TR
    TR --> H[追加到 messages]
    H --> C{上下文是否需要管理}
    C -->|继续| A
    C -->|压缩后继续| A

    R -->|end_turn| D[展示结果并等待用户]
    D --> U

    T[标题预检] -. 独立一次性请求 .-> D
    K[count_tokens] -. 计数旁路 .-> A
```

读这张图时要注意三条边界：

1. `stop_reason` 决定 API 回合是否继续，不代表业务验收通过；
2. Prompt Cache 优化重复前缀，Context Compaction 负责缩短历史，两者不是同一机制；
3. 标题、搜索和 token counting 可能都调用模型 API，但不等于它们共享主循环的完整上下文。

---

## 6. 哪些是结构，哪些只是这条会话的特征

### 6.1 本样本主循环中保持一致的结构

| 项目 | 观察 |
|------|------|
| 工具定义 | 每轮 142 个（数量取决于本地配置，不能外推） |
| thinking | `{"type":"adaptive"}` |
| context management | `clear_thinking_20251015` |
| 缓存断点 | 3 个请求侧断点 |
| beta header | 主循环内保持同一组 10 项 |
| 请求模型字段 | `claude-opus-5` |

### 6.2 只描述这条会话的统计

| 指标 | 数值 |
|------|------|
| 总请求数 | 1,805 |
| 主循环请求 | 1,733 |
| count_tokens | 64 |
| WebSearch 旁路 | 8 |
| `stop_reason = tool_use` | 1,644（94.9%） |
| `stop_reason = end_turn` | 89（5.1%） |
| 单轮最多 tool_use | 2 |

这些数字适合说明“这条长编码会话实际跑成什么样”，不适合写成 Claude Code 的产品常量。换一个任务、工具配置、权限模式或客户端版本，比例都可能改变。

---

## 7. 对实现者最有用的五条启示

如果你准备自己实现一个 coding agent，这份 Trace 最值得带走的是：

1. **循环状态要由协议字段驱动**：不要通过“响应里有没有文字”判断是否结束；
2. **tool_use 和 tool_result 必须稳定配对**：并行、失败和取消都依赖关联 ID；
3. **把执行权限留在宿主侧**：模型提出动作，客户端决定能不能执行；
4. **把主循环和小型旁路任务拆开**：标题、检索、计数不需要总是携带完整工具表；
5. **把模型声明与外部验收分开**：测试通过、文件落盘、服务健康才是完成证据。

这套设计的精髓并不复杂：**让模型拥有下一步的选择权，但不要让它独占事实判断权。**

---

## 附：本样本主循环的 Beta Headers

以下名称来自 Trace 中的 `anthropic-beta` header，仅表示本样本请求启用了这些标记；具体能力和稳定性应以官方文档为准。

| Feature |
|---------|
| `claude-code-20250219` |
| `interleaved-thinking-2025-05-14` |
| `redact-thinking-2026-02-12` |
| `thinking-token-count-2026-05-13` |
| `context-management-2025-06-27` |
| `prompt-caching-scope-2026-01-05` |
| `mid-conversation-system-2026-04-07` |
| `advisor-tool-2026-03-01` |
| `effort-2025-11-24` |
| `fallback-credit-2026-06-01` |

---

## 上一篇 / 下一篇 / 系列索引

- [（一）请求结构全解](Claude-Code-Context-1)
- [（三）上下文压缩（Context Compaction）](Claude-Code-Context-3)
- [系列索引](Claude-Code-Context-Index)
