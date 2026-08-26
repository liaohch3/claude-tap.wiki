# Claude Code 工作机制（三）：上下文压缩（Context Compaction）

> 本文解释 Claude Code 如何在长任务中压缩旧对话、生成结构化交接摘要，并以较短的上下文继续 Agent Loop。
>
> 文中的请求形态来自 Claude Code 2.1.233 的一条脱敏长会话：1,805 次 API 请求、19 次上下文压缩。它能证明该样本里的真实行为，但不代表所有模型、平台和后续版本都使用完全相同的阈值或模板。

**系列目录**：

- [（一）请求结构全解](Claude-Code-Context-1)
- [（二）Agent Loop 与运行时机制](Claude-Code-Context-2)
- **（三）上下文压缩** ← 本文
- [（四）Skills 技能系统](Claude-Code-Context-4)
- [（五）Memory 记忆系统](Claude-Code-Context-5)
- [（六）Task 任务与后台通知](Claude-Code-Context-6)
- [（七）Plan Mode 与用户确认](Claude-Code-Context-7)
- [（八）MCP 集成](Claude-Code-Context-8)
- [（九）Agent 子代理](Claude-Code-Context-9)

---

## 先给结论

上下文压缩不是把最早的消息粗暴删掉，也不是模型提供商在窗口溢出后自动截断请求。当前样本显示，它是由 **Claude Code 客户端编排的一次摘要检查点**：

1. 正常 Agent Loop 累积了较长的 `messages`；
2. 客户端在最后一条 user 消息中追加一段只允许输出文本的压缩指令；
3. 模型返回 `<analysis>` 与 `<summary>` 两个文本区块；
4. 客户端只提取 Summary，并加上“从上一段对话继续”的续接说明；
5. 下一轮以较短的 continuation package 继续执行，而不是重新开始任务。

当前实现还有三个值得注意的变化：

- Summary 请求沿用主循环的完整 `system` 和 `tools`，不是独立的“小型 summarizer”；
- 压缩后不应再写死成 `messages → 1`，实测的后续请求可以包含摘要、工具调用结果和运行时 system 消息；
- `count_tokens` 即使连续失败，压缩仍然能够完成，说明它不是这条路径的硬依赖。

```mermaid
flowchart LR
    A[正常 Agent Loop<br/>messages 持续增长] --> B[客户端追加<br/>TEXT ONLY 压缩指令]
    B --> C[模型生成<br/>analysis + summary]
    C --> D[客户端提取 Summary<br/>添加 continuation 前缀]
    D --> E[重建较短上下文]
    E --> F[继续工具调用与推理]
    F -->|再次变长| B
```

---

## 1. 压缩解决的不是“存储”，而是下一轮可用上下文

Claude Code 的每一轮主循环都会把历史对话、工具调用和工具结果继续带给模型。长任务因此会遇到两个压力：

- **容量压力**：文件内容、Shell 输出和工具结果会快速扩大 `messages`；
- **注意力压力**：即使仍未达到窗口上限，过长的历史也会让模型更难抓住当前目标、已完成事项和未决问题。

压缩的目标，是把“逐条发生过什么”改写成“继续完成任务还需要知道什么”。它牺牲部分原始细节，换取一个可继续工作的短上下文。

### 用户侧看到什么

压缩发生时，终端会显示 `Compacting conversation...`。这是最直接、也最不依赖协议细节的用户侧信号：

![Claude Code 终端中的 Compacting conversation 状态](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-context-compaction-tui.png)

进度条表示客户端正在运行压缩子流程。它不等同于某一个 API 请求的精确服务端进度，旁边的耗时和 token 变化也不应直接拿来反推上下文窗口大小。

### 它何时触发

精确触发公式没有出现在请求字段中。当前样本的 19 次 Summary 请求，在压缩前分别携带 **77 到 329 条 messages**。跨度很大，足以排除“固定到某个消息条数就压缩”的简单解释。

也不应仅凭一次请求的 `usage` 反推“80% 的 200K 窗口”之类的阈值：网关、缓存计量、工具定义和模型窗口都可能影响这些数字。本章可以确认“客户端会在长上下文中启动压缩”，但不能从该样本确认其私有触发公式。

---

## 2. Summary 请求：仍然是一轮完整的 Claude Code 请求

当前版本最容易被旧资料误导的地方，是 Summary 请求的外形。

在第一次压缩前后的相邻两次请求中，以下部分完全相同：

| 字段 | 正常主循环请求 | Summary 请求 |
|------|----------------|--------------|
| `system` | 3 个 block | 相同的 3 个 block |
| system block 长度 | 70 / 57 / 9,943 字符 | 完全相同 |
| `tools` | 142 个完整工具定义 | 相同的 142 个工具定义 |
| `messages` | 141 条 | 仍为 141 条 |
| `max_tokens` | 64,000 | 64,000 |
| `thinking` | `{"type":"adaptive"}` | 相同 |
| `context_management` | 仅 `clear_thinking` | 相同 |

真正的差异集中在**最后一条 user 消息**：客户端保留原有 block，再追加第二个 text block，要求模型只生成压缩摘要、禁止调用工具。

![当前 Summary 请求的结构](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/ch3-summary-request.svg)

这说明当前压缩不是切换到一套独立的 system prompt 和极小工具集，而是在主请求外壳里临时改变本轮任务。完整工具表虽然仍被发送，但追加指令明确要求不要使用它们。

### 追加指令的关键约束

压缩指令开头是：

```text
CRITICAL: Respond with TEXT ONLY. Do NOT call any tools.
```

它随后要求响应使用固定外壳：

```text
<analysis>...</analysis>
<summary>...</summary>
```

这里的 `<analysis>` 是压缩模板要求模型输出的文本区块；本文只讨论它在协议中的存在，不把其中内容当作可依赖的产品接口。真正进入下一段会话的是 `<summary>`。

### 不要混淆两种 context management

同一请求中还能看到：

```json
{
  "context_management": {
    "edits": [
      {"type": "clear_thinking_20251015", "keep": "all"}
    ]
  }
}
```

这个字段描述的是 thinking block 的上下文编辑策略。它与客户端发起的“把整段会话总结成 Summary”不是同一层机制。仅凭字段名就把自动压缩归因于 `context_management`，会把服务端上下文编辑和客户端会话摘要混在一起。

---

## 3. 模型输出之后，客户端还会做一次后处理

当前样本里的 19 次 Summary 请求全部以 `stop_reason = end_turn` 正常结束，响应都只有一个 text block，长度大约为 **24K–34K 字符**。

模型原始输出的形态是：

```text
<analysis>
压缩前对任务、变更和剩余工作的整理过程
</analysis>
<summary>
用于后续上下文的结构化交接摘要
</summary>
```

客户端不会把这段文本原封不动地塞回历史。它会提取 `<summary>`，去掉 XML 外壳，并添加标准续接说明：

```text
This session is being continued from a previous conversation that ran out of context.
The summary below covers the earlier portion of the conversation.
```

后面才是 `Summary:` 正文。由此可以把压缩明确拆成两层：

| 层次 | 负责方 | 作用 |
|------|--------|------|
| 语义压缩 | 模型 | 从长历史中提炼目标、关键事实、已完成工作和下一步 |
| 协议重建 | Claude Code 客户端 | 验证输出、提取 Summary、添加续接前缀并重组 `messages` |

这种分层很重要：模型负责“写什么”，客户端负责“怎样让下一轮继续”。

---

## 4. 压缩后不是清空历史，而是重建 continuation package

旧版样本里曾出现过“压缩后首次请求只有 1 条 user message”。但这不是可以写进协议的恒定规则。

在当前样本第一次压缩后的首个可观察请求里，`messages` 已经是 4 条：

1. `user`：运行时 reminder + Summary；
2. `assistant`：文本 + 一个 `Bash` tool_use；
3. `user`：对应的 tool_result；
4. `system`：Claude Code 运行时插入的 system message。

![压缩后的 continuation package](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/ch3-continuation-package.svg)

这组结构说明两件事：

- Summary 是新上下文的**锚点**，但不是新上下文中唯一允许存在的消息；
- 压缩不会改变第二章介绍的 Agent Loop，工具调用、tool_result 和运行时 system turn 仍按原协议继续累积。

这里应谨慎区分“压缩刚落地时客户端内部的最小状态”和“下一次能够观察到的 API 请求”。当前记录只能确认后者包含 4 条消息，不能据此还原两者之间所有未暴露的客户端步骤。

### 为什么保留短期连续性

如果压缩后只剩一份抽象 Summary，模型可能知道总体目标，却丢掉刚刚发起的工具调用、最新错误或运行时状态。把摘要与最近的未总结消息一起组成 continuation package，可以同时保留：

- **长期语义**：任务目的、重要决策、已改文件、剩余工作；
- **短期因果链**：刚刚调用了什么、结果是什么、运行时发生了什么。

这也是“上下文压缩”比“清空对话后粘贴一段总结”更准确的原因。

---

## 5. `count_tokens`：存在于流程附近，但失败不是硬阻塞

第一次 Summary 请求完成后，客户端连续尝试了 5 次：

```text
POST /v1/messages/count_tokens
```

这 5 次都返回同一个错误：

```text
invalid_request_error:
Invalid URL (POST /v1/messages/count_tokens)
```

整条会话里共有 64 次 `count_tokens`，全部失败；但 19 次压缩仍然全部完成，Agent Loop 也继续运行。

```mermaid
sequenceDiagram
    participant C as Claude Code 客户端
    participant M as Messages API
    participant T as count_tokens

    C->>M: 完整历史 + TEXT ONLY 压缩指令
    M-->>C: analysis + summary / end_turn
    loop 多次尝试
        C->>T: POST /v1/messages/count_tokens
        T-->>C: Invalid URL
    end
    Note over C: 使用回退路径完成上下文重建
    C->>M: 较短 continuation package
    M-->>C: 继续 text / tool_use
```

可以确定的是：

- `count_tokens` 会出现在部分压缩附近；
- 当前网关不支持该端点；
- 失败没有中断 Summary 生成和后续续接。

不能确定的是：客户端原本打算用这些计数做附件内联、预算分配还是其他判断。旧样本中“约 5K token 决定是否内联文件”的说法只有相关性，没有足够证据证明因果关系；在当前样本里，这些请求全部失败，更不能把它写成稳定规则。

这个行为对兼容网关很有启发：实现 `messages` 但未实现 `count_tokens`，未必会让 Claude Code 完全不可用；不过会触发额外错误和回退路径，兼容性与效率仍可能受影响。

---

## 6. 19 次重复压缩说明了什么

本次长会话识别到的 Summary 请求位于以下请求序号：

```text
69, 141, 267, 320, 392, 488, 535, 625, 728,
886, 1017, 1127, 1250, 1329, 1400, 1568,
1609, 1670, 1748
```

把这些事件放在一起看，比只研究一次压缩更能说明机制：

| 观察 | 19 次样本中的结果 | 能说明什么 |
|------|------------------|------------|
| Summary 是否完成 | 全部 `end_turn` | 当前样本没有依赖自动重试才能成功 |
| 压缩前 messages 数 | 77–329 | 触发条件不是固定消息条数 |
| Summary 输出长度 | 约 24K–34K 字符 | 摘要本身也可能相当长 |
| Prompt Cache | Summary 请求可命中缓存 | 不能再说压缩调用必然全价读取全部前缀 |
| `count_tokens` | 64 次全部失败 | 客户端存在可继续执行的回退路径 |
| 是否可再次压缩 | 可以，连续发生 19 次 | Summary 会成为后续历史的一部分，并可再次被改写 |

### 多次压缩不是增量日志

第二次及后续压缩并不是简单在旧 Summary 后面追加一段“自上次以来的变化”。模型看到的是当前仍在窗口里的完整 continuation context，其中可能已经包含上一次 Summary，然后重新生成一份新的结构化摘要。

这有两个后果：

- 摘要可以吸收后续的新目标、修复和错误，持续保持为一份最新交接文档；
- 早期细节可能在反复改写中逐渐淡化，错误概括也可能被继承。

因此，代码、测试结果、提交记录和外部系统状态仍应由工具重新验证，不能因为 Summary 写着“已经完成”就把它当作最终事实。

---

## 7. 从 2026 年 5 月样本到当前版本：实现发生了什么变化

旧版文章的结论并非凭空出现，它们确实对应过一个更早的样本；问题在于不能继续把它们描述成当前 Claude Code 的固定机制。

| 观察维度 | 2026 年 5 月旧样本 | Claude Code 2.1.233 当前样本 |
|----------|--------------------|------------------------------|
| system prompt | 独立 summarizer 身份 | 沿用主循环完整 system |
| tools | 仅 1 个 Read | 完整 142 个工具定义，但指令禁止调用 |
| `max_tokens` | 20,000 | 64,000 |
| thinking | 旧式配置 | adaptive thinking |
| Prompt Cache | 样本中未命中 | Summary 请求可以命中 |
| Summary 成功率 | 出现一次流中断后重试 | 19 次均以 `end_turn` 完成 |
| 压缩后消息 | 曾观察到 1 条 user | 当前后续请求可见 4 条 continuation messages |
| `count_tokens` | 请求成功，可观察返回值 | 64 次全部失败但压缩继续 |

最明显的设计方向是：**压缩子流程正在向主 Agent Loop 的请求外壳收敛**。身份、工具、thinking 和 token 上限不再切换成另一套极简配置，只通过最后追加的任务指令约束本轮输出。

这样做能减少两套 prompt/tool 配置漂移，但也意味着 Summary 请求携带的上下文更重。表中的差异只能证明两个样本不同；它们可能同时受客户端版本、模型、部署入口和网关能力影响，不能据此承诺版本兼容性。

---

## 8. 这个设计好在哪里，又付出了什么代价

### 优点

| 设计 | 收益 |
|------|------|
| 用结构化 Summary 代替简单截断 | 目标、决策、错误和待办比原始尾部截断更容易保留下来 |
| Summary 与最近消息共同续接 | 同时保留长期任务语义和短期工具因果链 |
| 沿用主循环请求外壳 | 减少独立 summarizer 与主 Agent 配置不一致的问题 |
| 支持反复压缩 | 超长任务不必在一次窗口用完后强制结束 |
| `count_tokens` 失败仍可继续 | 对端点缺失和网关差异具有一定容错性 |
| TUI 显示压缩状态 | 用户能知道 Agent Loop 为什么暂时停顿 |

### 代价与风险

| 代价 | 具体表现 |
|------|----------|
| 额外延迟和 token 成本 | Summary 请求仍携带很长的历史、完整 system 与工具表 |
| 有损信息压缩 | 原始措辞、局部错误和细粒度工具输出可能被省略 |
| 摘要漂移 | 多次重写可能强化早期误解或淡化旧约束 |
| 调试复杂 | 用户看到的是一段连续会话，底层却经历了多次上下文重建 |
| 网关兼容差异 | `count_tokens` 等辅助端点缺失会触发错误和回退 |
| 协议不是稳定 API | 模板、消息数量和工具策略都可能随客户端版本变化 |

从 coding agent 的角度看，这个取舍是合理的：它优先保证“任务还能继续做”，而不是完整保存每一句历史。但对于高风险变更，摘要永远不能替代重新读取文件、运行测试和核对外部状态。

---

## 9. 事实、推断与未知边界

| 结论 | 证据级别 |
|------|----------|
| 客户端在最后一条 user 消息追加 TEXT ONLY 压缩指令 | **可观察事实** |
| 当前 Summary 请求沿用完整 system、142 个 tools 和 64K `max_tokens` | **可观察事实** |
| 模型返回 analysis + summary，客户端只把 Summary 注入续接上下文 | **可观察事实** |
| 当前样本共 19 次压缩，压缩前为 77–329 条 messages | **可观察事实** |
| 压缩后的可观察请求可以包含 4 条 messages | **可观察事实** |
| `count_tokens` 全部失败但压缩完成 | **可观察事实** |
| 精确触发公式和窗口占比 | **未知** |
| `count_tokens` 原本参与哪一种客户端决策 | **未知** |
| 压缩刚落地与下一次可观察请求之间的全部内部步骤 | **未知** |
| 不同平台、模型和未来版本是否保持相同模板 | **未知** |

这一章最重要的方法论不是记住“142 个工具”或“19 次”这些样本数字，而是识别稳定边界：**Claude Code 用模型生成语义摘要，用客户端重建协议上下文，再让原来的 Agent Loop 继续运行。** 至于触发阈值、模板长度和重建后的消息数量，都应视为可能演进的实现细节。

---

## 上一篇 / 下一篇 / 系列索引

- [（二）Agent Loop 与运行时机制](Claude-Code-Context-2)
- [（四）Skills 技能系统](Claude-Code-Context-4)
- [系列索引](Claude-Code-Context-Index)
