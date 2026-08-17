# Claude Code 工作机制（二）：Agent Loop 与运行时机制

> 本文基于**一条真实的 Claude Code 编码会话**拆解运行时行为：客户端 `claude-cli/2.1.233`、模型 `claude-opus-5`。
> 数据来源：[claude-tap](https://github.com/liaohch3/claude-tap) 实时捕获的会话 `d4944d46`（Dashboard 里可直接翻阅每一轮的 request/response）。
>
> **关于引用方式**：本文描述的是**协议结构**——缓存断点的位置、请求的组装方式、旁路子请求的形态。这些在会话里每一次请求都相同，不随会话长短变化，因此正文用「每一次请求都是」这类表述，并指向**具体某一轮**作为例证，不以总轮次为依据。
>
> 反过来，凡是取决于「这条会话具体在做什么活」的数字（各工具被调用多少次、写了多少文件），只反映这一个 case 的任务形态，不是 Claude Code 的普遍特征。这类数字在本文中会明确标注其局限。
>
> **计价数据的重要限制**：本批 trace 经第三方中转（`upstream_base_url = https://llm.fantacy.live`，响应头带 `x-new-api-version` / `x-oneapi-request-id`），网关回填的 `usage` **不符合 Anthropic 官方语义**——`input_tokens` 被填成"本轮总输入"而非"最后断点之后的 suffix"，与 `cache_read_input_tokens` 重复计算（详见 §2.4）。因此本文 §2 只讲**断点结构**（请求侧，可实锤）与**官方计价语义**（来自官方文档），不用这批 usage 反推成本。
>
> **系列目录**：
> - [（一）请求结构全解](Claude-Code-Context-1)
> - **（二）Agent Loop 与运行时机制** ← 本文
> - [（三）上下文压缩（Context Compaction）](Claude-Code-Context-3)
> - [（四）Skills 技能系统](Claude-Code-Context-4)
> - [（五）Memory 记忆系统](Claude-Code-Context-5)
> - [（六）Task 任务与后台通知](Claude-Code-Context-6)
> - [（七）Plan Mode 与用户确认](Claude-Code-Context-7)
> - [（八）MCP 集成](Claude-Code-Context-8)
> - [（九）Agent 子代理](Claude-Code-Context-9)

---

## 1. Agent Loop：stop_reason 驱动的 while 循环

Claude Code 的核心运行机制可以用一句话概括：**客户端是一个极简 while 循环，模型通过 `stop_reason` 字段决定继续还是停止。**

与传统 agent 框架的对比：

| | 传统 agent | Claude Code |
|--|-----------|-------------|
| 流程控制 | 客户端写死（固定 N 步、if/else 路由） | 模型每轮自主决定 |
| 停止条件 | 硬编码规则 | `stop_reason: "end_turn"` |
| 下一步做什么 | 客户端逻辑 | 模型选择工具 |

### 循环结构与伪代码

![Agent Loop 时序图](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-agent-loop.png)

```typescript
// QueryEngine.ts（基于源码文件结构 + trace 行为推断）
async function runLoop(messages: Message[], tools: Tool[]) {
  while (true) {
    const response = await client.postMessages({
      model, system, tools, messages, stream: true
    });

    messages.push({ role: 'assistant', content: response.content });

    if (response.stop_reason === 'end_turn') {
      break;  // → 控制权交还用户
    }

    // stop_reason === 'tool_use' → 执行工具，继续循环
    const toolResults = await executeToolsInParallel(response.content);
    messages.push({ role: 'user', content: toolResults });

    if (shouldCompact(messages)) {
      messages = await compact(messages);
    }
  }
}
```

这条会话的 stop_reason 分布高度倾斜：**约 95% 是 `tool_use`，只有约 5% 是 `end_turn`**。换算下来，平均每次用户输入要触发 **约 19 轮** API 往返才回到用户手里——长会话里循环远比想象中深，绝大多数请求都不是"回答用户"，而是"接着干活"。

这个比例在会话从数百轮增长到上千轮的过程中保持稳定，说明它反映的是 Agent Loop 的固有形态，不是某个阶段的偶然。

> **一个必要的区分**：会话里"哪个工具被调用了多少次"是**任务特征，不是产品特征**。本例是一条以调试和验证为主的会话，`Bash` 占了全部 tool_use 的三分之二以上，`Edit` 与 `Read` 合计约四分之一，其余工具都在个位数到十几次。但这个分布会随任务类型剧烈变化——同一个 Claude Code 拿去写新模块，`Write` 和 `Edit` 的占比会完全不同。读者不应把某一条会话的工具分布当作 Claude Code 的普遍行为。真正稳定的是上面那个 tool_use / end_turn 的比例。

### 并行工具调用与取消

一轮响应的 `content` 可以包含**多个** `tool_use` block，客户端并行执行后将所有结果打包为一条 `user` 消息。

并行**宽度取决于任务**，不是固定能力：本例这条编码会话里，带工具的响应绝大多数（约 98%）只发 1 个 `tool_use`，其余发 2 个，**没有出现更宽的扇出**。原因是编码任务的步骤天然串行——读文件要等 grep 结果，改代码要等读完。下面这个 10 路实例来自另一条网络排查会话，同类可并行的独立探测才会触发宽扇出：

```
response.content = [
  { type: "thinking", ... },
  { type: "text", text: "帮你测试一下常见外网的连通性。" },
  { type: "tool_use", name: "Bash", input: { command: "curl ... google.com" } },
  { type: "tool_use", name: "Bash", input: { command: "curl ... youtube.com" } },
  ...共 10 个 tool_use
]
```

返回的 `tool_result` 有三种状态：

| 状态 | 标识 | 示例 |
|------|------|------|
| 成功 | `content` 正常值 | `"200 2.019s"` |
| 执行失败 | `is_error: true` + exit code | `"Exit code 28\n000 10.005s"` |
| 被取消 | `is_error: true` + `<tool_use_error>Cancelled` | 用户 Ctrl+C 或超时触发 |

模型在下一轮能看到每个工具的执行结果，据此判断是否需要重试。

### 补充细节

- **`text` 和 `tool_use` 同轮共存**：模型先输出文字给用户看，再发工具调用。循环是否继续只看 `stop_reason`，与有无文字无关。
- **用户新输入复用同一循环**：`end_turn` 后用户再说话，追加到 `messages` 末尾，重新进入 while 循环。
- **`stop_reason` 是 API 标准字段**：这不是 Claude Code 私有约定，任何 Anthropic Messages API 客户端都可以用同样的模式构建 agent。
- **`messages` 里存在第三种 role**：除 `user` / `assistant` 外，当前版本还会插入 **`role: "system"`** 的条目，且出现在**几乎每一次请求**里（本例中除 8 次 WebSearch 旁路外全部包含）。这与「system prompt 放在顶层 `system` 字段」是两件事——它是**混在对话流里的运行时通告**：

  | 载荷 | 例 |
  |------|-----|
  | 日期变更 | `The date has changed. Today's date is now 2026-08-16. DO NOT mention this to the user explicitly…` |
  | 自动化通知 | `[SYSTEM NOTIFICATION - NOT USER INPUT]` |
  | 压缩后的文件占位 | `Note: <path> was read before the last conversation was summarized, but the contents are too large to include.` |
  | 子代理清单 | `Available agent types for the Agent tool:`（见 §4.2） |

  `content` 绝大多数是裸字符串，少数是 block 数组，两种形态都要处理。

  **这一点对解析 Claude Code 报文的人有实际影响**：如果按「对话流里只有 user 和 assistant」的假设写解析器，这些运行时通告会被错归为用户输入——用户看起来"说过"一些他从没说过的话。统计用户轮次、还原对话、做会话摘要时都会偏。

### 客户端实现架构

> **来源说明**：综合自 trace 观察 + [instructkr/claude-code](https://github.com/instructkr/claude-code) 保留的 TS 文件结构元数据。Claude Code 未开源，细节可能有偏差。

```
启动阶段（bootstrap_graph）
├── prefetch + 环境检测 + CLI 参数解析
├── setup() + 工具/命令并行加载
├── 模式路由：local / remote / ssh / teleport / direct-connect / deep-link
└── 进入 QueryEngine submit loop  ← Agent Loop 入口
```

核心文件：

| 文件 | 职责 |
|------|------|
| `QueryEngine.ts` | Agent Loop 主循环，管理 messages 和 turn 提交 |
| `query.ts` | 单次请求组装和发送 |
| `tools.ts` / `Tool.ts` | 工具注册、基类定义 |
| `context.ts` | system prompt + 环境信息组装 |
| `services/api/client.ts` | SSE 流式响应处理 |

工具执行层（以 BashTool 为例）：

```
tools/BashTool/
├── BashTool.tsx              # 执行命令、超时管理
├── bashPermissions.ts        # 是否需要用户确认
├── bashSecurity.ts           # 危险命令拦截
├── commandSemantics.ts       # 读/写/删除 语义判断
└── destructiveCommandWarning.ts
```

### 证据分级

本文对每条结论标注来源。**报文实锤**指该结论可以从 trace 的请求或响应体直接读出，与实现无关；**结构推断**来自泄露的源码文件树，可信但未经运行时验证；**未知**表示没有可用证据。

| 结论 | 来源 | 分级 |
|------|------|--------|
| stop_reason 驱动循环 | 请求/响应体直接观察 | ✅ 报文实锤 |
| tool_result 通过 tool_use_id 配对 | 请求/响应体直接观察 | ✅ 报文实锤 |
| 并行 tool_use 打包在同一条 user message | 请求/响应体直接观察 | ✅ 报文实锤 |
| 取消机制（`<tool_use_error>Cancelled`） | 请求/响应体直接观察 | ✅ 报文实锤 |
| `QueryEngine.ts` 是主循环入口 | 源码文件结构元数据 | ⚠️ 结构推断 |
| BashTool 有权限/安全/语义子模块 | 源码文件结构元数据 | ⚠️ 结构推断 |
| 具体并行策略（`Promise.all` vs 队列） | 无直接证据 | ❓ 未知 |

上一节的伪代码属于**结构推断**：循环的输入输出行为由报文确证，但控制流的具体写法是根据文件结构还原的，与真实实现可能有差异。

---

## 2. Prompt Cache：三个断点与计价语义

每轮 API 请求都携带完整上下文（system + tools + messages）。这条会话里单个请求 body 的中位数约 **370KB**，压缩触发前的峰值超过 **5MB**；如果没有缓存，这些内容每轮全按原价重算。Prompt Cache 通过在 content block 上标记 `cache_control` 断点，让 API 对 byte-identical 前缀复用 KV cache。

### 2.1 三个缓存断点（请求侧实锤）

逐个扫描每次主循环请求里 `cache_control` 标记的位置，结果**无一例外**——从会话第一轮到最后一轮，断点数量和位置完全相同：

| 位置 | 是否带 `cache_control` |
|------|----------------------|
| `system[0]`（billing header） | ✗ |
| `system[1]`（identity，57 chars） | ✓ 断点 1 |
| `system[2]`（行为规则，9,943 chars） | ✓ 断点 2 |
| `tools[*]`（142 个定义） | ✗ 全部无标记 |
| `messages` 末尾 | ✓ 断点 3 |

```
请求 token 序列（从左到右）：

┌────────────────────────────────────────────────────────────────────────────┐
│ system[0]  │ system[1] ⚡ │ system[2] ⚡ │ tools[0..141] │ messages... ⚡ │
│  70 chars  │  57 chars    │  9,943 chars │  29 内置+113 MCP │   变长      │
│  billing   │  identity    │  rules       │   工具定义      │  对话历史    │
└────────────────────────────────────────────────────────────────────────────┘
                 ↑ 断点1         ↑ 断点2                          ↑ 断点3

⚡ = cache_control: {"type": "ephemeral"}
```

**tools 自身从不带标记**，靠断点 3 **向前包裹**连同 system 一起纳入缓存前缀。这一点在整条会话里没有例外，与旧版本行为一致。

### 2.2 断点 3 的滑动位置

断点 3 绝大多数落在 messages 的**最后一条**消息上，少数落在**倒数第二条**（约占 2%）。

效果：下一轮请求时，本轮标记点之前的全部内容都成为"旧前缀"，可被缓存命中。断点每轮向后滑动一格，缓存前缀随对话一起增长。

### 2.3 官方计价语义

按 [Anthropic 官方定义](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)，API 把 input 拆成三个**互不重叠**的计价桶：

| 字段 | 含义 | 计价 |
|------|------|------|
| `cache_read_input_tokens` | 最后一个断点**之前**、且**已有**缓存 entry 的前缀 | 原价 × 10% |
| `cache_creation_input_tokens` | 最后一个断点**之前**、但**本轮新写入**缓存的前缀 | 原价 × 125% |
| `input_tokens` | 最后一个断点**之后**的 suffix（不在缓存前缀内） | 原价 × 100% |

三者相加应等于本轮实际总输入：

```text
total_input_tokens = cache_read_input_tokens + cache_creation_input_tokens + input_tokens
```

在这套语义下，连续 tool_use 循环中 `input_tokens` 会非常小（新增的 tool_result 位于断点**之前**，归入 `cache_creation`），`ephemeral` 缓存 TTL 为 5 分钟。

### 2.4 为什么本批 trace 不能用来验证计价

本例的 usage 数字与上述语义**不符**。取会话最初几轮，把响应 usage 与请求体积并排看：

| Turn | Content-Length | `input_tokens` | `cache_read` | `cache_creation` | 三桶合计 | 按 body 估算 token |
|------|---------------|---------------|--------------|-----------------|---------|------------------|
| 1 | 230,545 | 57,847 | 0 | 35,115 | 92,962 | ≈57,600 |
| 2 | 232,535 | 57,493 | 34,905 | 718 | 93,116 | ≈58,100 |
| 7 | 284,002 | 57,138 | 57,255 | 645 | 115,038 | ≈71,000 |
| 10 | 294,209 | 58,502 | 62,628 | 803 | 121,933 | ≈73,600 |

Turn 1 在 Dashboard 里的原始形态（`Cache Read 0` / `Cache Create 35,115`，冷启动首轮写入缓存）：

![Turn 1 的 usage：Cache Read 0、Cache Create 35,115](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/ch2-cache-create-turn1.png)

两个矛盾点：

1. **`input_tokens` ≈ 本轮总输入**（57.8K ≈ 230KB/4），而不是"断点之后的 suffix"。官方语义下它应该只有几十到几百。
2. **三桶合计远超实际输入**（93K vs 58K）——`cache_read` 被**额外**加了一遍，而非从总量中切分。

对照证据：官方语义下 `input_tokens` 在连续 tool_use 循环里会掉到极小值（典型是 1），而这条会话**从头到尾一次都没出现过**这个现象。

原因是这条链路经第三方中转（`upstream_base_url = https://llm.fantacy.live`，响应头带 `x-new-api-version`、`x-oneapi-request-id`，是 new-api / one-api 网关特征）。网关按自己的口径回填 usage，把 `input_tokens` 当"总输入"用。

> **给读者的实操提醒**：用 claude-tap 观察缓存行为时，**请求侧**（断点位置、前缀结构、body 体积）是客户端真实行为，任何链路都可信；**响应侧 usage** 取决于谁在回这个字段。若要复核计价，需直连 `api.anthropic.com`。Dashboard 顶部的费用估算同样基于响应 usage，经中转时只反映网关口径。

### 2.5 冷启动与 Lookback

即便 usage 的**绝对数值**不可用于计价，`cache_read = 0` 这个**布尔信号**仍能反映"本轮没有命中任何前缀"。这条会话里它只出现在极少数轮次上（约占 2%），且全部散落在**长时间间隔之后**——符合 `ephemeral` 缓存 5 分钟 TTL 过期后冷启动的预期。

这个现象在实操上很值钱：**会话中断超过 5 分钟再回来，第一轮请求要按原价重写整个前缀**。本例中 system + tools 部分就有约 5.7 万 token，每次冷启动都得重付一遍。连续工作反而比断断续续便宜。

> **Lookback 限制**：官方文档规定，每个断点最多向后查找 **20 个 block** 内的 cache entry。Claude Code 在 system 层放置两个固定断点，部分缓解长对话中的 lookback miss；若单次 append 超过 20 个 block，仍可能 miss。

### 关键机制总结

| 机制 | 观察 | 可信度 |
|------|------|--------|
| 断点数量与位置 | system[1]、system[2]、messages 尾部，共 3 个，全会话无例外 | ✅ 请求侧实锤 |
| tools 缓存方式 | 142 个定义全部无自身标记，靠 messages 断点**向前包裹** | ✅ 请求侧实锤 |
| 滑动断点 | 第 3 断点每轮移到 messages 末尾，约 2% 落在倒数第二条 | ✅ 请求侧实锤 |
| 缓存粒度 | 匹配按 prefix hash；`cache_control` 标记在具体 content block 上 | 官方文档 |
| TTL | 5 分钟（ephemeral，使用时刷新） | 官方文档 |
| Lookback | 每个断点最多向后查找 20 个 block 内的 cache entry | 官方文档 |
| 三桶计价语义 | read / creation / input 互不重叠，相加等于总输入 | 官方文档（本批 trace 无法验证，见 §2.4） |
| 冷启动信号 | `cache_read = 0` 仅出现在长间隔之后（约 2% 的轮次） | ⚠️ 布尔信号可用，数值不可用 |
| Beta feature | `prompt-caching-scope-2026-01-05`（可能控制 tools 是否纳入缓存作用域） | ❓ 作用未实锤 |

---

## 3. Thinking 的运行时形态：从「档位」到「自适应 + 剥离」

> thinking block 的结构、配置、签名机制等见 [（一）Response 结构详解](Claude-Code-Context-1#thinking)。

当前版本有两处变化，直接改写了旧的观察结论。

### 3.1 请求侧：`thinking` 变成自适应

每一次主循环请求的 `thinking` 配置都是同一个值：

```json
{"type": "adaptive"}
```

不再是旧版按 `budget_tokens` 指定预算的形态——模型自行决定投入多少推理。唯一的例外是 WebSearch 旁路子请求，它们用 `{"type": "disabled"}` 显式关闭推理（见 §4.1）。

### 3.2 请求侧：`context_management` 主动剥离 thinking

同样每次主循环请求都携带，无一例外：

```json
{"edits": [{"keep": "all", "type": "clear_thinking_20251015"}]}
```

客户端**显式要求服务端清除历史 thinking**（`keep: "all"` 指保留其余内容）。这解释了下面的观察。

### 3.3 响应侧：本批 trace 中 thinking block 出现 0 次

扫描整条会话所有响应，按上一轮 `stop_reason` 分组统计其中是否含 `thinking` / `redacted_thinking` block，结果是**两组都为零**：无论这一轮是用户新输入触发的，还是工具结果返回触发的，响应体里都没有任何 thinking block。

**旧版本记录的「用户新输入 → 必定 think；工具结果 → 从不 think」这条规律，在当前版本无法复现**——不是规律变了，而是观测不到：一个 thinking block 都没有回传。

成因有两个，本批 trace 无法区分：

1. `redact-thinking-2026-02-12` beta（对用户隐藏 thinking 内容）；
2. `clear_thinking_20251015` 的 context management 指令。

加上本链路经中转（§2.4），也不排除网关在转发时丢弃了 thinking block。

> **修订说明**：这是本章相对旧版本改动最大的结论。旧版基于 thinking 明文可见的 trace 得出「thinking 与 stop_reason 强相关」，当前版本下该现象不可观测。**不代表模型不再推理**——`thinking-token-count-2026-05-13` beta 仍在启用，只是内容不再回传。若要观察 thinking 明文，需要直连官方端点并关闭 redact beta。

---

## 4. 完整生命周期一览

把以上机制串起来，一次 Claude Code 会话的完整流程。

### 4.1 单模型 + 旁路子请求

这条会话里 `model` 字段**只有一个值**：`claude-opus-5`。旧版本记录的多模型分层（主循环 Opus + 旁路 Sonnet）在当前版本**塌缩成了单模型**：旁路子请求仍然存在、形态也没变，只是都跑在 `claude-opus-5` 上。

主循环之外仍有**旁路子请求**，它们的特征是 tools 数组被大幅裁剪、messages 只有 1 条、不进入主 session 历史：

| 场景 | tools | messages | thinking | 用途 |
|------|-------|----------|----------|------|
| 主循环 | **142**（29 内置 + 113 MCP） | 递增 | `adaptive` | 实际编码任务 |
| WebSearch 子请求 | **1**（`web_search`） | 1 | `disabled` | 单条检索 |
| count_tokens 预检 | 0 | 1 | — | 上下文测量（见 §4.3） |

一个值得单独指出的观察：**旁路子请求的次数与会话长度无关**。这条会话从数百轮增长到上千轮的过程中，WebSearch 旁路始终是那几次，一次都没有增加——它们由具体的工具调用触发，不随循环深度累积。标题预检更是只在会话开头发生一次。

WebSearch 子请求的形态：

```
model=claude-opus-5
tools=[{"name": "web_search"}]
thinking={"type": "disabled"}
messages=1  →  "Perform a web search for the query: <关键词>"
stop_reason=end_turn
```

它用**同一个模型**、关闭 thinking、只挂一个 `web_search` 工具，是主循环里 `WebSearch` tool_use 的实际执行路径。

**标题预检仍然存在**——`0ad4a3b3` 完整抓到了它，只是模型换成了 `claude-opus-5`：

```
POST /v1/messages?beta=true       model=claude-opus-5
tools=0   msgs=1   thinking={"type":"disabled"}   max_tokens=64000
cc_version=2.1.233.0ce            ← 独立于主循环的构建号
system = [billing header(70) , "You are Claude Code…"(57) , 标题指令(1190)]
system[2]: "Generate a concise, sentence-case title (3-7 words) that captures
            the main topic or goal of this coding session…"
msg0:      "<session>看一下PR 436是干什么的。</session>\n\nWrite the title in the
            predominant language of the session…"
响应:      {"title": "查看 PR 436 的内容"}      stop_reason=end_turn
```

值得注意的是它**要求用会话主语言输出标题**，且明确交代「个别外语词或代码 token 不算」——所以中文会话得到中文标题。

> **修订说明**：旧版本把这套预检记为「Sonnet 层」。当前 trace 表明**机制没变、模型变了**：预检、WebSearch 旁路都还在，全部跑 `claude-opus-5`。同时 `Agent` 工具的 `model` 枚举仍保留 `sonnet`（§4.2），说明多模型能力并未移除，只是不再由客户端固定分层，而是按需在子代理上指定。另外本链路经中转（§2.4），网关是否改写过 `model` 字段无法证伪。

### 4.2 Agent 工具与可选 agent 类型

本批 trace 里 `Agent` tool_use 出现 **0 次**，但这**不是版本变化**：被抓取的这条会话的 system prompt 里明确写着 `Do not call the AgentTool unless the user requested it`，用户没请求，模型就不会调。0 次是指令约束的结果。

真正能从新 trace 读出来的是**定义侧**，而且信息量比调用计数大。142 个工具的数组里 `Agent` 的 schema 是：

```json
{
  "name": "Agent",
  "input_schema": {
    "properties": {
      "description":   {"type": "string"},
      "prompt":        {"type": "string"},
      "subagent_type": {"type": "string"},
      "model":         {"enum": ["sonnet", "opus", "haiku", "fable"]},
      "isolation":     {"enum": ["worktree", "remote"]}
    },
    "required": ["description", "prompt"]
  }
}
```

`model` 枚举的存在说明**多模型能力仍在**，只是由调用方按需指定，而非旧版本那种由客户端固定分层。`isolation` 是新增的：`worktree` 让子代理在独立 git worktree 里跑（改动不冲突，无改动时自动回收），`remote` 走云端环境。

可选的 subagent 类型不在工具定义里，而是由客户端作为 system-reminder 注入到 messages 中，当前会话给出 6 种：

| subagent_type | 可用工具 |
|---------------|----------|
| `claude` | `*`（全部） |
| `general-purpose` | `*`（全部） |
| `Explore` | 除 `Agent` `Artifact` `ExitPlanMode` `Edit` `Write` `NotebookEdit` 外全部 |
| `Plan` | 同上 |
| `claude-code-guide` | `Bash` `Read` `WebFetch` `WebSearch` |
| `statusline-setup` | `Read` `Edit` |

这张表本身就是一条结构性证据：**子代理的权限是按类型收窄的**——`Explore` 和 `Plan` 被剥掉了所有写工具和再次 fan-out 的 `Agent`，只读扫描不可能顺手改文件。`claude-code-guide` 收得更狠，只留检索。

子循环内部的报文形态（精简 tools、tool_result 折叠、双 Agent 并行交错）见 [（九）Agent 子代理](Claude-Code-Context-9)。要在当前版本复现，需要在没有上述指令约束的会话里显式请求子代理。

### 4.3 count_tokens 预检

会话中散布着若干次 `POST /v1/messages/count_tokens`，body 只含 `model` / `messages` / `tools` 三个键，无 `system`。

值得注意的是，本链路上它们**无一成功，全部返回 HTTP 404**：

```json
{"error": {"message": "Invalid URL (POST /v1/messages/count_tokens)",
           "type": "invalid_request_error"}}
```

中转网关未实现该端点。但**客户端仍照常发送，主循环也照常继续**——这说明 count_tokens 是**尽力而为**的预检，拿不到结果不阻塞任何事。在 Dashboard 里这些请求以 0 token、极短耗时的形式夹在正常轮次之间（下图 Turn 5 那条标红项，312ms、0 tok）：

![count_tokens 预检返回 404，夹在正常轮次之间](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/ch2-count-tokens-404.png)

它们的 beta header 也与主循环不同（多 `token-counting-2024-11-01`，少 thinking 相关项）——预检只测体积，不需要推理相关能力。

### 4.4 客户端版本在会话中途变化

一个容易忽略的细节：`system[0]` 的 billing header 里带客户端构建号，本会话观测到**多个不同值**：

```
cc_version=2.1.233.73d   ← 主循环，会话前段
cc_version=2.1.233.8f7   ← 主循环，会话后段直到末尾
cc_version=2.1.233.40a   ← 仅 WebSearch 旁路子请求
（count_tokens 请求无 system 字段，故不带此标记）
```

按请求顺序排列后，两个主循环后缀**完全不交错**——`.73d` 覆盖开头连续一段，之后全部是 `.8f7`，中间没有任何回跳：

```
.73d  会话起始一段        2026-08-15T16:06Z 起
.8f7  其后直到末尾         2026-08-16T00:30Z 起
交错检查：.8f7 出现后再见到 .73d = 0 次;.73d 结束前出现 .8f7 = 0 次
```

这个「零交错」是关键——它排除了 A/B 分流或随机取值的可能，说明主循环的两个值是**真正的版本切换**：会话跨夜进行，中途客户端换了构建。

`.40a` 的性质完全不同：它全部落在 WebSearch 旁路上，与时间无关，前后段都出现。所以它标记的不是版本，而是**发起路径**。

同时 `User-Agent` 始终是 `claude-cli/2.1.233 (external, cli)`，`X-Claude-Code-Session-Id` 也始终是同一个。可见 `2.1.233` 之后的后缀比 UA 粒度更细：**UA 只到语义版本，billing header 的后缀能区分构建与发起路径**。

### 4.5 调度小结

```
会话首轮
    → 标题预检（tools=0，msgs=1，thinking=disabled，cc_version .0ce）
用户输入
    → Opus-5 主 Agent Loop（tools=142，thinking=adaptive）
         ├─（尽力而为）count_tokens 预检（tools=0，msgs=1；本链路 404 全失败）
         ├─（可选）WebSearch 子请求（tools=1，thinking=disabled，msgs=1，cc_version .40a）
         ├─（可选）Agent 子代理（6 种 subagent_type，权限按类型收窄；本批 0 次，见 §4.2）
         └─ tool_use → 执行 → tool_result 追加 → 继续循环
    → end_turn 交还用户
```

对比旧版本的关键差异：**分层塌缩成单模型**。预检与旁路的调用结构一个都没少，但都跑在 `claude-opus-5` 上，不再有独立的 Sonnet 层。

### 状态图

> 下图对应本批 trace 观测到的单模型形态；模型分层的变化见 §4.1 修订说明。

```mermaid
stateDiagram-v2
    [*] --> AgentLoop: 用户输入

    state AgentLoop {
        [*] --> Assemble: 组装 system + tools(142) + messages
        Assemble --> Precheck: count_tokens 预检（尽力而为）
        Precheck --> API: POST /v1/messages (opus-5)
        API --> CheckStop: 解析 response

        state CheckStop <<choice>>
        CheckStop --> SideCall: WebSearch 等旁路
        CheckStop --> ToolExec: stop_reason = tool_use
        CheckStop --> Display: stop_reason = end_turn

        state SideCall {
            [*] --> Single: 同模型单次请求\ntools=1, thinking=disabled
            Single --> [*]: 结果回主 loop
        }
        SideCall --> Assemble

        ToolExec --> Parallel: 并行执行 tool_use blocks
        Parallel --> Append: tool_result 追加到 messages
        Append --> Compact: messages 过长?

        state Compact <<choice>>
        Compact --> Assemble: 无需压缩
        Compact --> Compaction: 需要压缩
        Compaction --> Assemble: 压缩后继续
    }

    Display --> WaitUser: 展示结果
    WaitUser --> AgentLoop: 用户追加新输入
    WaitUser --> [*]: 用户退出会话

    note right of AgentLoop: 全程 3 个缓存断点\n末位断点随 messages 滑动
```

---

## 5. 数据速查表

基于会话 `d4944d46`（claude-tap 实时捕获）。下表分两部分：**结构常量**在整条会话里逐轮一致，可作为当前版本的协议特征引用；**本例特征**只描述这一条会话。

### 结构常量（每一次请求都相同）

| 指标 | 数值 |
|------|------|
| 客户端 | `claude-cli/2.1.233 (external, cli)` |
| 模型 | `claude-opus-5`（单一;标题预检、WebSearch 旁路同模型） |
| 工具定义数 | **142**（29 内置 + 113 MCP） |
| `max_tokens` | 64,000 |
| thinking 配置 | `{"type":"adaptive"}` |
| context_management | `clear_thinking_20251015` |
| 缓存断点 | 3 个：system[1]、system[2]、messages 尾部 |
| system 三段大小 | 70 / 57 / 9,943 chars |
| `messages` 中的 role | `user` / `assistant` / **`system`**（三种，见 §1） |
| 可选 subagent_type | 6 种，权限按类型收窄（§4.2） |
| 响应中 thinking block | **从未出现**（见 §3.3） |
| 上游 | 第三方中转，usage 不可用于计价（§2.4） |

### 本例特征（随任务与会话长度变化）

| 指标 | 观察 |
|------|------|
| stop_reason 构成 | 约 95% `tool_use` / 约 5% `end_turn`（比例稳定） |
| 平均每次用户输入的往返数 | ≈19 |
| 单轮 tool_use 宽度 | 约 98% 为 1 个，其余 2 个;**本例最宽 2** |
| 工具调用分布 | `Bash` 占三分之二以上——**任务特征，非产品特征**（见 §1） |
| 单请求 body | 中位约 370KB，峰值超过 5MB |
| 冷启动（`cache_read = 0`） | 约 2% 的轮次，全部在长间隔之后 |
| count_tokens 预检 | 本链路全部 404，不影响主循环（§4.3） |

> 旧版此表有"总缓存读取 / 总模型输出"两行，已**整体删除**：本链路的 usage 由网关回填，加总没有意义（§2.4）。

---

## 附：Beta Features 清单

`/v1/messages` 请求启用的 beta 特性（`anthropic-beta` header，主循环与 WebSearch 旁路完全相同，逐字节一致）：

| Feature | 作用 |
|---------|------|
| `claude-code-20250219` | Claude Code 专属能力集 |
| `interleaved-thinking-2025-05-14` | 允许 thinking 块穿插在工具调用之间 |
| `redact-thinking-2026-02-12` | 对用户隐藏 thinking 内容 |
| `thinking-token-count-2026-05-13` | 统计 thinking 消耗的 token |
| `context-management-2025-06-27` | 上下文管理（本会话用于 `clear_thinking`） |
| `prompt-caching-scope-2026-01-05` | Prompt Cache 作用域控制 |
| `mid-conversation-system-2026-04-07` | 会话中途注入 system 消息 |
| `advisor-tool-2026-03-01` | Advisor 工具支持 |
| `effort-2025-11-24` | 推理投入控制（对应 `thinking.type=adaptive`） |
| `fallback-credit-2026-06-01` | 额度回退 |

count_tokens 子请求的 beta 集合不同，只有 4 项：`claude-code-20250219`、`interleaved-thinking-2025-05-14`、`context-management-2025-06-27`、`token-counting-2024-11-01`。少了 `redact-thinking` / `thinking-token-count` / `prompt-caching-scope` 等——预检只测体积，不需要它们。

相对旧版本（7 项）新增 3 项：`mid-conversation-system-2026-04-07`、`effort-2025-11-24`、`fallback-credit-2026-06-01`。第一项对应 CLI 中途注入 system 提醒的能力，第二项对应 `thinking.type=adaptive`。

---

## 上一篇 / 下一篇 / 系列索引

- [（一）请求结构全解](Claude-Code-Context-1)
- [（三）上下文压缩（Context Compaction）](Claude-Code-Context-3)
- [系列索引](Claude-Code-Context-Index)
