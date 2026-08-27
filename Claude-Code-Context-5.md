# Claude Code 工作机制（五）：Agent 子代理——触发、隔离与结果回填

> 本文以 Claude Code 2.1.246 的 `Agent` / `Skill` 工具定义、[官方 Subagents 文档](https://code.claude.com/docs/en/sub-agents)和系列历史 API 请求为依据，说明子代理如何启动、获得上下文、独立运行并把结果交还主对话。
>
> **系列目录**：
> - [（一）请求结构全解](Claude-Code-Context-1)
> - [（二）Agent Loop 与运行时机制](Claude-Code-Context-2)
> - [（三）上下文压缩](Claude-Code-Context-3)
> - [（四）Skills 技能系统](Claude-Code-Context-4)
> - **（五）Agent 子代理** ← 本文
> - [（六）Memory 记忆系统](Claude-Code-Context-6)
> - [（七）Task 任务与后台通知](Claude-Code-Context-7)
> - [（八）Plan Mode 与用户确认](Claude-Code-Context-8)
> - [（九）MCP 集成](Claude-Code-Context-9)

---

## 本章如何标记证据

子代理同时涉及公开产品能力和客户端内部调度。为了避免把“产品支持”写成“本次聊天已经发生”，本章把依据分成三类：

| 标记 | 含义 |
|------|------|
| **官方文档** | Anthropic 公开说明的产品行为 |
| **当前工具契约** | Claude Code 2.1.246 实际发给模型的 `Agent` / `Skill` 描述与参数 Schema |
| **Trace 实测** | 系列历史请求中真正出现过的 tool call、子循环和结果回填 |

只有第三类能够证明某条路径在样本中实际运行过。工具定义出现一个参数，只能证明客户端向模型提供了该能力，不能证明当前会话已经使用它。

---

## 一句话总结

子代理不是主模型的一次“更长思考”，而是由 Claude Code 启动的另一条 Agent Loop：它有自己的上下文、模型与工具集合，独立运行后只把结果交回主对话。主对话保留结论，不必吞下子循环读取过的全部文件和中间步骤；相应地，系统也把一部分上下文成本转换成了结果验证成本。

```text
主 Agent Loop
    │
    ├── Agent tool_use ───────────────┐
    │                                │
    └── Skill context: fork ──────┐  │
                                  ▼  ▼
                             独立子 Agent Loop
                                  │
                         前台结果或后台通知
                                  │
                                  ▼
                             回到主 Agent Loop
```

---

## 1. 哪些路径会启动子代理

### 1.1 模型直接调用 `Agent`

**当前工具契约**：当任务匹配某个 Agent 类型、需要跨多处搜索，或存在可独立并行的工作时，主模型可以输出 `Agent` tool call：

```json
{
  "type": "tool_use",
  "name": "Agent",
  "input": {
    "description": "Inspect authentication flow",
    "prompt": "Trace the authentication flow from request entry to token validation, and return the relevant files and conclusions.",
    "subagent_type": "Explore"
  }
}
```

**Trace 实测**：系列历史样本中出现过单个 Agent、同一响应内两个 Agent 并行，以及子代理结束后回填主循环。它们能够证明直接 `Agent` 调度路径，但不能证明 Skill fork。

### 1.2 Skill 声明 `context: fork`

**官方文档 / 当前工具契约**：Skill 可以在 Frontmatter 中声明独立执行上下文。客户端解析 Skill 后，直接把正文送进子代理，而不是先把正文加载到主对话再等待模型调用 `Agent`。

```yaml
---
name: dependency-audit
context: fork
agent: Explore
background: false
---
```

这里描述的是 **Claude Code 客户端扩展**，不是 Agent Skills 开放规范的通用字段。把同一份 Skill 复制到其他 Agent，并不能保证对方识别 `context: fork` 或采用相同的子代理语义；字段边界与版本演进见[第四章 §2.3](Claude-Code-Context-4#23-开放标准与-claude-code-扩展不是一回事)。

**本文 Trace 状态**：未实测。第四章的 2.1.246 最小样本只验证了 inline Skill；历史 Agent 样本也没有证据表明其来源是 `context: fork`。

### 1.3 inline Skill 或模型随后主动委派

如果 Skill 使用 `context: inline`，正文会先进入主对话。之后可能发生两件事：

1. Skill 正文明确要求模型调用 Agent；
2. Skill 没有要求，但模型自行判断任务适合委派。

两者最终都会产生普通的 `Agent` tool call，属于模型调度，不属于 Skill 自身的 fork 模式。这个边界见[第四章 §6.4](Claude-Code-Context-4#64-不要把-skill-fork-与模型调用-agent-混为一谈)。

---

## 2. `Agent` tool call 决定什么

### 2.1 当前参数面

2.1.246 的 `Agent` Schema 暴露以下主要参数：

| 参数 | 作用 | 证据 |
|------|------|------|
| `description` | 3–5 个词的任务摘要，供运行时和界面识别 | 当前工具契约 |
| `prompt` | 交给子代理的具体任务 | 当前工具契约 |
| `subagent_type` | 选择某个内置或自定义 Agent 类型 | 当前工具契约 |
| `model` | 可选模型覆盖；未指定时由 Agent 定义或父会话决定 | 当前工具契约 |
| `run_in_background` | 决定主循环是否等待；当前描述默认后台 | 当前工具契约 |
| `isolation` | 可选择独立 worktree；部分环境还支持受控远程隔离 | 当前工具契约 |

这里没有“子代理固定用 Sonnet”这条规则。模型、effort、工具集合来自 Agent 定义与调用参数；没有覆盖时还可能继承父会话设置。

### 2.2 Agent 类型定义执行边界

**官方文档**：自定义 Agent 可以通过 `.claude/agents/*.md` 定义自己的说明、工具、模型、权限与相关运行设置。Claude Code 还会向模型公布当前可用 Agent 类型及其用途。

因此，`subagent_type: "Explore"` 不只是一个显示标签。它选择的是一套执行配置：子代理收到怎样的系统说明、能使用哪些工具、适合完成什么类型的任务，都可能与主代理不同。

历史样本曾观测到 Explore 子代理只有 17 个工具、另一个专用 Agent 只有 4 个工具。它们是那些样本的具体配置，不是当前版本的固定数量。

---

## 3. 子代理到底继承多少上下文

### 3.1 新 Agent 调用默认是一条新任务

**当前工具契约**明确要求 `prompt` 描述子代理要完成的任务，并说明新的 `Agent` 调用会启动新的 Agent；继续已有 Agent 应使用消息机制，而不是再创建一个同名 Agent。

所以编写 Agent prompt 时，不能默认它自然知道主对话刚刚讨论的文件、约束和目标。真正影响任务的输入应写进 prompt，或由所选 Agent 类型明确提供。

### 3.2 “子代理永远看不到主历史”也不准确

不同启动路径可以有不同的继承策略。普通专用 Agent 通常以任务 prompt 和自身配置开始；fork 类型则可能继承父会话上下文和模型。恢复或继续一个已经存在的 Agent，也会保留该 Agent 自己此前积累的上下文。

因此，当前能写成稳定规则的是：

- 子代理拥有独立上下文窗口；
- 新的普通 Agent 调用不应依赖未写入 prompt 的隐含对话；
- 是否复制父上下文取决于具体 Agent 类型和启动路径；
- 继续已有 Agent 与重新创建 Agent 不是同一件事。

旧文章把“prompt 必须自包含”扩大成“所有子代理都绝对看不到主历史”，范围过大。本章不再沿用这个绝对结论。

---

## 4. 前台与后台是调度方式，不是两种 Agent

### 4.1 前台等待

当 `run_in_background: false`，主流程的下一步依赖子代理结果时，客户端可以等待子代理完成，再把结果带回主循环。

**Trace 实测**：历史样本中的 Agent 调用表现为主循环暂停、子循环连续运行、最终结果作为与原 tool call 配对的 `tool_result` 回到主 messages。

### 4.2 后台运行

**当前工具契约**：2.1.246 的 Agent 描述把后台设为默认选择。调用首先返回 Agent 身份，完成后再通过运行时通知告知主对话；主模型不能提前编造结果，也不应重复启动同一任务。

后台只改变“主循环是否等待”，不改变子代理拥有独立上下文这一事实。主模型可以继续处理其他独立工作，用户也可以在 Agent 运行期间插入新消息。

### 4.3 继续已有 Agent

**当前工具契约**：要让同一 Agent 接着调查，应向已有 Agent 发送后续消息。新的 `Agent` tool call 会创建新任务，不会自动恢复之前的子代理上下文。

这使子代理具备两种生命周期：

```text
一次性任务：Agent → 完成 → 返回结果
持续任务：  Agent → 中间结果 → 后续消息 → 继续原上下文
```

---

## 5. Trace 中实际看到了什么

### 5.1 启动：主模型输出 `Agent` tool call

历史样本中，主循环响应包含：

```json
{
  "name": "Agent",
  "input": {
    "subagent_type": "Explore",
    "description": "Inspect decision path",
    "prompt": "Find the files and call chain that determine this decision, then return a concise report."
  }
}
```

![Agent 启动：主循环输出 Agent tool call](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-agent-launch.png)

这张图只能证明主模型直接调用了 Agent。它不能证明调用来自 Skill，也不能把当时选中的模型视为当前固定策略。

### 5.2 子循环拥有独立 messages

一个历史 Explore 样本中，子循环的 messages 按 `1 → 3 → 5 → … → 25` 增长，持续执行 Read、Bash、Grep 等工具；主循环的 messages 没有同步吸收这些中间往返。

这组请求直接支持两个结论：

1. 子代理运行的是独立 Agent Loop；
2. 子循环中间历史不会逐条并入主历史。

当时样本使用 Sonnet 和 17 个工具，只能作为该会话配置的事实，不能推广成产品常量。

### 5.3 返回：主循环只接收最终结果

![子循环结束前：独立 messages 持续增长](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-agent-fold-turn15.png)
![主循环恢复：只接收 Agent 最终结果](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-agent-fold-turn16.png)

历史样本的子循环结束后，主循环收到一条与 Agent tool call 配对的 `tool_result`。子代理二十多条内部 messages 没有被复制回来，回来的只是最终报告。

这说明“上下文隔离”并不是完全不交换信息，而是改变交换粒度：主代理拿到结论，而不是子代理探索过程中的全部读取和尝试。

### 5.4 并行：多个 Agent 各自维护消息链

另一个历史样本中，主模型在同一响应里发起两个 `Agent` tool call。客户端建立两条独立子循环，两边的 messages 分别增长，最终各自返回结果，并通过不同的 `tool_use_id` 与主循环配对。

![双 Agent 的独立子循环交错运行](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-dual-agent-left.png)

**当前工具契约**也要求：若多个任务相互独立，应在同一响应中发起多个 Agent，而不是串行等待后再启动下一个。

---

## 6. 上下文隔离把成本转移到验证

子代理是控制主 Agent 上下文膨胀的重要机制，但它没有消灭复杂度。§5 的 Trace 展示了这个交换：子循环积累二十多条 messages，主循环最终只收到一条结果报告。

```text
子代理：文件读取 → 搜索 → 工具结果 → 失败与修正 → 最终报告
                                                │
                                                ▼
主代理：任务说明 ───────────────────────────> 最终报告 → 后续决策
```

这是一条有损的信息边界。协议可以保证最终结果回到了正确的 `tool_use_id`，却不能保证报告没有漏掉文件、误读调用链，或者在概括时丢失关键反例。**结果已返回**与**结论可相信**是两件事。

### 6.1 主 Agent 面临的三种选择

| 处理方式 | 上下文与时间成本 | 风险 |
|----------|------------------|------|
| 直接接受子代理结论 | 最低 | 错误可能无检查地进入主决策 |
| 重走完整调查过程 | 接近主 Agent 自己完成 | 委派节省的成本基本消失 |
| 验证任务边界上的关键证据 | 通常低于重做 | 依赖返回结果是否携带可检查证据 |

第三种是子代理真正产生工程收益的前提。委派是否划算，可以近似写成：

```text
委派成本 + 验证成本 < 主 Agent 自行完成的成本
```

如果验证一份报告必须把所有文件重新读一遍、把每条搜索路径重新走一遍，那么上下文虽然被隔离，认知工作并没有减少。

### 6.2 不信任结论，验证可检查的产物

不同任务的验证成本差异很大：

| 子代理任务 | 更适合返回什么 | 主 Agent 如何低成本验证 |
|------------|----------------|--------------------------|
| 大范围代码搜索 | 文件、行号、调用链和未覆盖范围 | 抽查关键位置与反例 |
| 实现一个局部改动 | Diff、目标测试和剩余风险 | 查看 Diff，重新执行关键测试 |
| 数据或日志调查 | 查询条件、原始记录和时间范围 | 重跑关键查询，核对边界样本 |
| 外部资料研究 | 原始来源、摘录和相互冲突的证据 | 打开核心来源，核对关键论点 |
| 开放式架构判断 | 主要假设、备选方案和反证 | 验证成本较高，不宜只接收一句结论 |

因此，高质量的委派 Prompt 不应只要求“调查后给我答案”，还应明确要求返回：

1. 结论；
2. 支撑结论的文件、行号、原始来源或可复现命令；
3. 实际检查过什么、没有检查什么；
4. 仍然存在的不确定性；
5. 主 Agent 可以执行的最小验证步骤。

主 Agent 不需要把子循环完整复制回来，也不需要无条件相信一段自然语言总结。它需要的是一份**携带证据、能够抽查的结果**。

### 6.3 常见补强机制仍不是正确性证明

| 方法 | 能缓解什么 | 仍然解决不了什么 |
|------|------------|------------------|
| 再启动一个 verifier Agent | 发现部分遗漏和独立错误 | 两个模型可能共享同一种误解 |
| 多 Agent 投票或互相批判 | 扩大搜索与反例覆盖 | 多数意见不等于事实正确 |
| 保留完整子代理 Trace | 出现疑问时可以追溯 | 全量回看会重新引入上下文成本 |
| 测试、类型检查、CI 或形式化验证 | 对可机器检查的属性提供强证据 | 只能证明被编码进检查器的性质 |

当前 Claude Code 的 Agent 机制提供的是**启动、隔离、调度和结果回填**，不是自动化的信任链。验证策略仍然要由主 Agent 的委派 Prompt、后续抽查和外部验证工具共同完成。

---

## 7. 隔离的不只是消息历史

子代理的隔离可以发生在多个层次：

| 层次 | 可独立配置的内容 | 证据 |
|------|------------------|------|
| 对话上下文 | 独立 messages 与上下文窗口 | 官方文档；Trace 实测 |
| 指令 | Agent 类型自己的系统说明 | 官方文档；当前工具契约 |
| 工具 | 只暴露适合该任务的工具集合 | 官方文档；Trace 实测 |
| 模型与 effort | Agent 定义、调用覆盖或父会话继承 | 当前工具契约 |
| 文件工作区 | `isolation: "worktree"` 创建独立 Git worktree | 当前工具契约 |
| 时间 | 后台运行，不阻塞主循环继续处理独立工作 | 当前工具契约 |

这些隔离维度彼此独立。使用后台 Agent 不等于使用 worktree；选择 worktree 也不意味着模型或工具一定改变。

---

## 8. 与 Skill、Task、Plan Mode 的边界

| 机制 | 它决定什么 | 是否启动独立 Agent Loop |
|------|------------|--------------------------|
| Skill `context: inline` | 把能力说明加载进主对话 | 否；之后模型仍可能主动调用 Agent |
| Skill `context: fork` | 把 Skill 正文直接送入子代理 | 是 |
| `Agent` tool call | 主模型委派一个独立任务 | 是 |
| Task checklist | 在主会话记录待办与状态 | 否 |
| Plan Mode | 改变主会话的规划与审批流程 | 本身不等于子代理；模型可在其中调用 Agent 调研 |

因此，“出现 Agent”不能自动推出“是 Skill 启动的”，“处于 Plan Mode”也不能自动推出“一定开了子代理”。判断触发来源必须回到请求中的 tool call、Skill Frontmatter 和消息顺序。

---

## 9. 哪些结论已经被证实

| 结论 | 证据等级 |
|------|----------|
| Claude Code 支持内置与自定义子代理 | 官方文档 |
| `Agent` 支持类型、模型、前后台与 worktree 隔离等参数 | 2.1.246 当前工具契约 |
| Skill 可以通过 `context: fork` 进入子代理 | 官方文档与当前 `Skill` 工具契约；本文未实测 |
| 主模型能够直接输出 `Agent` tool call | 历史 Trace 实测 |
| 子循环拥有独立 messages，最终结果折叠回主循环 | 历史 Trace 实测 |
| 同一响应可以启动多个独立 Agent | 历史 Trace 实测；当前工具契约支持 |
| `tool_use_id` 配对和结果回填能够证明子代理结论正确 | 不成立；协议只证明调用与返回的归属关系 |
| 子代理固定使用 Sonnet | 仅特定历史样本成立，不是当前规则 |
| 所有子代理固定拥有 17 个工具 | 仅特定 Explore 样本成立，不是当前规则 |
| 所有子代理都完全看不到父会话 | 不成立；取决于 Agent 类型与启动路径 |
| 当前聊天已经实测 Skill 前台 fork 和后台 fork | 没有；当前 Skill 样本只验证 inline |

---

## 参考资料

- [Claude Code：Create custom subagents](https://code.claude.com/docs/en/sub-agents)
- [Claude Code：Extend Claude with skills](https://code.claude.com/docs/en/skills)
- 本文当前工具契约：Claude Code 2.1.246，`Agent` 与 `Skill` tool definitions
- 本文运行证据：系列历史 `Agent` 请求、独立子循环与结果回填截图

---

## 上一篇 / 下一篇 / 系列索引

- [（四）Skills 技能系统](Claude-Code-Context-4)
- [（六）Memory 记忆系统](Claude-Code-Context-6)
- [系列索引](Claude-Code-Context-Index)
