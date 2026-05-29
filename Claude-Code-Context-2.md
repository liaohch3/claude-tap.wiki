# Claude Code 工作机制（二）：Agent Loop 与运行时机制

> 本文基于一条真实的 API trace（55 次请求，75 轮对话）拆解 Claude Code 的运行时行为。
> 数据来源：[claude-tap](https://github.com/liaohch3/claude-tap) 抓取的 JSONL 日志（主统计：`trace_231138.jsonl`）。
> 文中引用的 `trace_200510`、`trace_172109` 等为使用 Claude Code 开发 [WyckoffAgent](https://github.com/YoungCan-Wang/WyckoffTradingAgent) 时的会话。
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

本次 trace（55 次 API 调用）的 stop_reason 分布：32 次 `tool_use`、23 次 `end_turn`。平均每次用户输入触发 2.4 轮 API 往返才到达 `end_turn`。

### 并行工具调用与取消

一轮响应的 `content` 可以包含**多个** `tool_use` block，客户端并行执行后将所有结果打包为一条 `user` 消息。Turn 21 的实例——模型一次发出 10 个 curl 测试不同网站：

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

### 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| stop_reason 驱动循环 | trace 直接观察 | ✅ 确定 |
| tool_result 通过 tool_use_id 配对 | trace 直接观察 | ✅ 确定 |
| 并行 tool_use 打包在同一条 user message | trace 直接观察 | ✅ 确定 |
| 取消机制（`<tool_use_error>Cancelled`） | trace 直接观察 | ✅ 确定 |
| QueryEngine.ts 是主循环入口 | 源码文件结构 | ⚠️ 高置信推断 |
| BashTool 有权限/安全/语义子模块 | 源码文件结构 | ⚠️ 高置信推断 |
| 具体并行策略（Promise.all vs 队列） | 无直接证据 | ❓ 未知 |

---

## 2. Prompt Cache：三个断点、四层前缀与 TTL 策略

每轮 API 请求都携带完整上下文（system + tools + messages），55 轮对话累计发送了 **250 万 tokens** 的输入。如果没有缓存，这些全按原价计算。Prompt Cache 通过在 content block 上标记 `cache_control` 断点，让 API 对 byte-identical 前缀复用 KV cache；命中部分以 **cache read** 计价（约为正常 input 的 **10%**）。

### 三个缓存断点

Claude Code 在每次请求中放置 **3 个 `cache_control` 标记**，形成分层缓存结构：

```
请求 token 序列（从左到右）：

┌─────────────────────────────────────────────────────────────────────────┐
│ system[0]  │ system[1] ⚡ │ system[2] ⚡ │ tools[0..25] │ messages... ⚡ │
│  81 chars  │  57 chars    │  27KB       │   78KB       │   变长        │
│  billing   │  identity    │  rules      │  26个工具     │  对话历史     │
└─────────────────────────────────────────────────────────────────────────┘
                 ↑ 断点1         ↑ 断点2                       ↑ 断点3

⚡ = cache_control: {"type": "ephemeral"}
```

从 trace 中可以精确还原每层的 token 大小：

| 缓存层 | 内容 | Token 数 | 如何得出 |
|--------|------|----------|----------|
| Layer 1+2 | system（3 blocks） | **20,068** | trace 中 `cache_read` 的最小非零值 |
| Layer 3 | tools（26 个定义） | **6,190** | 26,258 − 20,068 |
| Layer 4 | messages 前缀 | **变长**（6K → 37K） | `cache_read` − 26,258（当 > 26,258 时） |
| 合计固定前缀 | system + tools | **26,258** | trace 中最频繁出现的 `cache_read` 值（23 次） |

> **为什么 tools 变动时 `cache_read` 会退回 20,068？**
> 缓存匹配是严格的前缀比对。当工具集因动态调整（Claude Code 会根据环境状态增删工具）导致 token 序列改变时，变动点之后的前缀 hash 不再匹配。API 仍能向前匹配到完全一致的 System 前缀（20,068），而变动点之后的 Tools 则退化为 `cache_creation`（重新写入 6,190 tokens）。

### `input_tokens = 1` 现象

在 54 次 Opus 调用中，有 **26 次**（48%）的 `input_tokens` 仅为 **1**。这不是说请求几乎免费，而是说**全价 input 桶几乎为空**——除最后一个断点之后的 suffix 外，其余 input 都落在 `cache_read` 或 `cache_creation` 中。

按 [Anthropic 官方定义](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)，API 将 input 拆成三个互不重叠的计价桶：

| 字段 | 含义 | 计价 |
|------|------|------|
| `cache_read_input_tokens` | 最后一个断点**之前**、且**已有**缓存 entry 的前缀 | 原价 × 10% |
| `cache_creation_input_tokens` | 最后一个断点**之前**、但**本轮新写入**缓存的前缀 | 原价 × 125% |
| `input_tokens` | 最后一个断点**之后**的 suffix（不在缓存前缀内） | 原价 × 100% |

总 input 量：

```text
total_input_tokens = cache_read_input_tokens + cache_creation_input_tokens + input_tokens
```

`input_tokens = 1` 意味着：断点打在本轮最后一条 content block 上，断点之后几乎没有内容；旧前缀走 `cache_read`，本轮新增的 assistant / tool_result 走 `cache_creation`。

这 26 次**全部**发生在上一轮 `stop_reason: tool_use` 之后。具体流转：

```
Turn N 请求：[system + tools + messages_old]  ← cache_control 标记在 messages 末尾
Turn N+1 请求：[system + tools + messages_old + assistant_response + tool_result_new ⚡]

分流结果（⚡ = 本轮最后一个 cache_control 断点）：
  system + tools + messages_old           →  cache_read（匹配 Turn N 写入的缓存）
  assistant_response + tool_result_new    →  cache_creation（断点前的新增内容，写入缓存备下轮用）
  断点之后的 suffix（≈1 token）          →  input_tokens
```

**关键理解**：messages 确实变了（多了 tool_result），但新增内容位于断点**之前**，归入 `cache_creation` 而非 `input_tokens`。`cache_control` 标记的是**缓存断点**——服务端据此计算前缀 hash、决定 read/write；三个 usage 字段只是对应的计费分类。

```json
// Turn 10 的 usage（典型场景）
{
  "input_tokens": 1,                        // 唯一的全价 token
  "cache_read_input_tokens": 33163,         // 旧前缀命中缓存（~$0.0005）
  "cache_creation_input_tokens": 452,       // 新增 tool_result 写入缓存（~$0.00008）
  "output_tokens": 31
}
// 同等内容若无缓存：(33163 + 452) × $15/M = $0.50 → 实际仅 $0.057（节省 89%）
```

### 缓存失效与 TTL

`ephemeral` 类型的缓存有 **5 分钟 TTL**。从 trace 时间戳可以观察到明确的失效模式：

**Tools 层频繁失效**：tools 本身没有 `cache_control` 标记，而是靠其后方断点（messages 头部的断点 3）**向前包裹**，连同 System 一起纳入缓存前缀。当工具集发生动态调整或 TTL 到期时，Tools 部分需要重新写入缓存（`cache_creation = 6190`）。

```
T17: gap=110min → cache_read=20068 (系统命中), cache_create=6190 (tools 重建)
T21: gap=4min   → cache_read=20068 (系统命中), cache_create=6190 (tools 重建)
T38: gap=?      → cache_read=0 (全部失效，冷启动), cache_create=26258
```

**缓存状态分布**（54 次 Opus 调用）：

| 缓存状态 | 次数 | 占比 | 含义 |
|----------|------|------|------|
| 深度命中（sys+tools+msgs） | 10 | 19% | 连续 tool_use 循环中，messages 前缀也命中 |
| 标准命中（sys+tools） | 23 | 43% | 固定前缀全部命中，仅 messages 尾部是新的 |
| 部分命中（sys only） | 14 | 26% | tools 层 TTL 过期，需要重建 |
| 冷启动（nothing cached） | 7 | 13% | 长时间闲置后全部过期 |

### 断点 3 的滑动策略

Claude Code 在每轮请求中把第 3 个 `cache_control` 标记放在 **messages 的最后一条消息的最后一个 content block** 上。这个断点每轮都在"滑动"：

```
Turn  2: cache_control → msg[0][4]   (用户第一条消息末尾)
Turn  4: cache_control → msg[4][1]   (第 2 个 tool_result 末尾)
Turn 11: cache_control → msg[15][0]  (assistant 回复末尾)
Turn 43: cache_control → msg[44][0]  (用户新输入末尾)
Turn 75: cache_control → msg[90][2]  (最后一个 tool_result)
```

效果：下一轮请求时，前面所有已标记的内容都是"旧前缀"，可以被缓存命中。断点**之前**新增的 assistant 回复或 tool_result 计入 `cache_creation`；断点**之后**的 suffix 才计入 `input_tokens`。

> **Lookback 限制**：官方文档规定，每个断点最多向后查找 **20 个 block** 内的 cache entry。Claude Code 在 system 层放置固定断点，部分缓解长对话中的 lookback miss；若单次 append 超过 20 个 block，仍可能出现 cache miss。

### 成本计算

基于 Opus 定价（input $15/M, output $75/M, cache read $1.5/M, cache write $18.75/M）：

| 项目 | Token 数 | 单价 | 费用 |
|------|----------|------|------|
| Input（全价） | 486,065 | $15/M | $7.29 |
| Cache read（90% off） | 1,378,022 | $1.5/M | $2.07 |
| Cache creation（+25%） | 631,259 | $18.75/M | $11.84 |
| Output | 13,665 | $75/M | $1.02 |
| **实际总计** | | | **$22.22** |
| 无缓存假设 | 2,495,346 input | $15/M | $38.46 |

**缓存节省了 42% 的费用**（$16.24）。如果会话节奏更紧凑（减少 TTL 过期），节省比例还能更高。

### 关键机制总结

| 机制 | 观察 |
|------|------|
| 缓存粒度 | 匹配按 prefix hash；`cache_control` 标记在具体 content block 上 |
| 标记位置 | system[1]、system[2]、messages 尾部（3 个断点） |
| TTL | 5 分钟（ephemeral，使用时刷新）；trace 中 system 层似乎存活更久（待更多 trace 验证，非官方承诺） |
| tools 缓存方式 | 无自身独立标记，靠后方断点（messages 头部）**向前包裹**连同 System 一起纳入缓存前缀，6190 tokens |
| 滑动断点 | 第 3 断点每轮移到 messages 末尾，保证下轮最大化命中 |
| Lookback | 每个断点最多向后查找 20 个 block 内的 cache entry |
| 最佳场景 | 连续 tool_use 循环：`input_tokens≈1`（全价 input 近乎为零，但 cache read/create 仍有成本） |
| 最差场景 | 长时间空闲后冷启动：cache_read=0，全部重建 |
| Beta feature | `prompt-caching-scope-2026-01-05`（可能控制 tools 是否纳入缓存作用域） |

---

## 3. Extended Thinking 的运行时规律

> thinking block 的结构、配置、签名机制等见 [（一）Response 结构详解](Claude-Code-Context-1#thinking)。

本次 trace 中，27/54 次 Opus 调用（50%）包含 thinking，分布与上一轮的 `stop_reason` 完美相关：

| 上一轮 stop_reason | 有 thinking | 无 thinking |
|-------------------|------------|------------|
| `end_turn`（用户新输入） | **27** | **0** |
| `tool_use`（工具结果返回） | **0** | **27** |

规律：**用户新输入 → 必定 think（理解意图、规划策略）；工具结果返回 → 从不 think，直接行动。**

thinking 在响应中始终位于最前面，后接 text / tool_use：

```
thinking → text → tool_use × N     （说明后执行）
thinking → tool_use × N            （直接执行）
thinking → text                    （纯回复，end_turn）
```

本次 trace 每轮最多 1 个 thinking block（虽然 interleaved-thinking beta 允许多个穿插）。

---

## 4. 完整生命周期一览

把以上机制串起来，一次 Claude Code 会话的完整流程。

### 多模型调度：不止 Turn 1 的 Sonnet

`trace_231138` 里 **只有 Turn 1 是 Sonnet**（会话标题预检），容易误以为「一场会话 = 1× Sonnet + N× Opus」。更长会话里 Sonnet 还会出现 **WebFetch 前置抓取**、**Agent 子循环**、**轻量 metadata** 等场景——它们都是 **独立的 HTTP 请求**，多数 **不进入主 session 的 messages 历史**。

| 场景 | 典型 trace | Sonnet turn | tools | messages | 是否回到主 loop |
|------|-----------|-------------|-------|----------|----------------|
| 会话标题预检 | 231138、153613、200510 | **1** | **0** | 1（用户首条 `<session>`） | 下一 turn 起 Opus |
| WebFetch 网页抓取 | 153613 | 3、33 | **0** | **1**（`Web page content:`） | 主 loop messages **不变**（见 [（三）§4](Claude-Code-Context-3#4-如何与非压缩现象区分)） |
| Agent 子循环 | 200510、153613 | 3–15、237–250 等 | **17 或 4** | 1→3→5… 递增 | 结束后 Opus **msgs 跳回**（如 25→3），子 loop 细节不保留 |
| 轻量 metadata | 172109 | 208 | **0** | 1 | 返回 JSON 名称（会话中途重命名） |

#### A. Preflight：会话标题（Turn 1）

![Turn 列表 - Sonnet vs Opus](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-turn-list.png)

进入主循环前，客户端用 **Sonnet** 生成侧边栏会话标题：

| | Turn 1（Preflight） | Turn 2+（主循环） |
|--|---------------------|-------------------|
| 模型 | `aws.claude-sonnet-4.6` | `aws.claude-opus-4.6` |
| 耗时 | ~2–3s | 19s+ |
| Token | ~350 input / ~20 output | 5000+ input |
| tools | `[]` | 26 个完整工具集 |
| 用途 | `{"title": "TNTCloud节点连接超时排查"}` 等 JSON | 实际编码任务 |

`trace_231138` Turn 1 响应示例：`{"title":"TNTCloud节点连接超时排查"}`。

#### B. WebFetch 前置：Sonnet + 单条网页

主 loop 里 Opus 调用 `WebFetch` 之前，客户端往往先发 **一次 Sonnet 请求**拉取 HTML 并转成 markdown，再注入后续上下文。特征（`trace_153613` Turn 3）：

```
model=aws.claude-sonnet-4.6
tools=[]
messages=1  →  "Web page content:\n---\n... Claude Code Context · GitHub Wiki ..."
```

这与 compaction 的「messages 211→1」不同：WebFetch 前置 **不改变** 主 session 的 messages 数组；下一轮 Opus 仍从原来的 3、5、7… 条继续。详见 [（三）§4](Claude-Code-Context-3#4-如何与非压缩现象区分)。

#### C. Agent 子循环：Sonnet + 精简 tools

Opus 在主 loop 发出 `Agent` tool_use 后，子 agent 在 **单独一串 Sonnet 请求**里运行（`trace_200510`）：

```
Turn 2  Opus   msgs=1   tools=26  →  tool_use: Agent { subagent_type: Explore, ... }
Turn 3  Sonnet msgs=1   tools=17  →  子 loop 开始
Turn 4  Sonnet msgs=3   tools=17
...
Turn 15 Sonnet msgs=25  tools=17  →  子 loop 结束（end_turn）
Turn 16 Opus   msgs=3   tools=26  →  主 loop 恢复（仅含 Agent 的 tool_result 摘要，不含 25 条子对话）
```

要点：

- 子 loop 使用 **Sonnet + 精简 tool 集**，工具数视 `subagent_type` 而定：
  - `Explore`（只读搜索）→ 17 个工具（`trace_200510` Turn 3–15、32–39）
  - `claude-code-guide`（文档查询）→ 4 个工具：Bash、Read、WebFetch、WebSearch（`trace_153613` Turn 237–250）
- messages 在子 loop 内正常递增（1→3→5→…），但 **合并回主 loop 时被折叠**——Turn 16 的 `msgs=3` 相对 Turn 15 的 `msgs=25` 是断崖式回落。
- 子 agent 有独立的 system prompt（如 Explore 的 `"You are a file search specialist... READ-ONLY MODE"`），不复用主 loop 的 27KB 行为规则。

> Agent / Plan / Task 等工具的 **语义与触发条件** 见 [（六）](Claude-Code-Context-6)–[（九）](Claude-Code-Context-9)；本篇只记录 **多模型调度** 在 trace 里的形态。

#### D. 轻量 metadata 调用

`trace_172109` Turn 208：Sonnet、`tools=[]`、`messages=1`，system 指令为 `"Generate a short kebab-case name (2-4 words) that captures the main topic of this conversation."`，输出 `{"name": "anthropic-api-compatibility"}` JSON——形态与 Turn 1 标题预检类似，但出现在会话中途。推断为客户端在会话上下文发生重大转变后重新命名。

#### 调度小结

```
用户首条输入
    → Sonnet Preflight（标题，tools=0，msgs=1）
    → Opus 主 Agent Loop（tools=26）
         ├─（可选）Sonnet WebFetch 前置（单次，tools=0，msgs=1）
         ├─（可选）Sonnet Agent 子循环（多轮，tools=17/4，msgs 递增）→ 摘要回 Opus
         └─（可选）Sonnet metadata 重命名（单次，tools=0，msgs=1）
```

**不要**用「整场只有 1 次 Sonnet」来估算成本——`trace_200510`（108 条）有 **22 次** Sonnet，`trace_153613`（398 条）有 **15 次**。

### 状态图

```mermaid
stateDiagram-v2
    [*] --> Preflight: 用户首次输入

    state Preflight {
        [*] --> Sonnet: 生成会话标题
        Sonnet --> [*]: 返回 JSON title
    }

    Preflight --> AgentLoop: 进入主循环 (Opus)

    state AgentLoop {
        [*] --> Assemble: 组装 system + tools + messages
        Assemble --> API: POST /v1/messages
        API --> CheckStop: 解析 response

        state CheckStop <<choice>>
        CheckStop --> SonnetSide: Agent / WebFetch 等
        CheckStop --> ToolExec: stop_reason = tool_use
        CheckStop --> Display: stop_reason = end_turn

        state SonnetSide {
            [*] --> SonnetCall: Sonnet 独立请求链
            SonnetCall --> [*]: 摘要回主 loop
        }
        SonnetSide --> Assemble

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

    note right of AgentLoop: 全程 Prompt Cache\n重复前缀以 cache read 低价计费
```

---

## 5. 数据速查表

基于本次 trace (`trace_231138.jsonl`) 的统计：

| 指标 | 数值 |
|------|------|
| API 调用次数 | 55 |
| 对话轮次 | 75 |
| 最终 messages 数 | 91 |
| 工具定义数 | 26 |
| 并行工具调用最大数 | 10（单轮） |
| System prompt 大小 | ~27KB |
| Tools 定义大小 | ~75KB |
| 总缓存读取 | 1,378,022 tokens |
| 总模型输出 | 13,665 tokens |
| 模型（231138） | 1× Sonnet（仅 Preflight）+ 54× Opus |
| 模型（长会话参考） | 153613：**15× Sonnet** + 383× Opus；200510：**22× Sonnet** + 86× Opus |
| Beta features | 7 个 |

---

## 附：Beta Features 清单

本次 trace 启用的 beta 特性（通过 `anthropic-beta` header 传递）：

| Feature | 作用 |
|---------|------|
| `claude-code-20250219` | Claude Code 专属能力集 |
| `interleaved-thinking-2025-05-14` | 允许 thinking 块穿插在工具调用之间 |
| `redact-thinking-2026-02-12` | 对用户隐藏 thinking 内容 |
| `thinking-token-count-2026-05-13` | 统计 thinking 消耗的 token |
| `context-management-2025-06-27` | 上下文自动压缩 |
| `prompt-caching-scope-2026-01-05` | Prompt Cache 作用域控制 |
| `advisor-tool-2026-03-01` | Advisor 工具支持 |

---

## 上一篇 / 下一篇 / 系列索引

- [（一）请求结构全解](Claude-Code-Context-1)
- [（三）上下文压缩（Context Compaction）](Claude-Code-Context-3)
- [系列索引](Claude-Code-Context-Index)
