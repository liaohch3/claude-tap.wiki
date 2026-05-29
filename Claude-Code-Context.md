# Claude Code工作机制

如果把 Claude Code 想成“终端里套了一个聊天框”，很多现象都会显得很玄：它为什么能连续跑命令？为什么隔了很多轮还记得前面说过什么？为什么 token 一会儿很大，一会儿又只显示 `Input 1`？为什么它有时会坚定地排查一个方向，后来又被新的证据推翻？

真实 trace 给出的答案更朴素，也更有意思：Claude Code 像一位带着工具箱的调查员。每一轮，它都会把任务规则、对话历史、工具说明和刚刚拿到的证据整理成一份“案卷”发给模型。模型读完案卷后，要么继续调用工具，要么停下来把阶段性结论讲给你。

本文用一份真实排障 trace 解释这个机制。样本来自本地文件：

`/Users/youngcan/claude-tap/.traces/2026-05-23/trace_231138.jsonl`

这不是 Anthropic 或 Claude Code 的官方协议文档，而是 `claude-tap` 从真实 API 流量里观察到的工程笔记。想先理解 `claude-tap` 怎么拦截流量，可以看 [[观察机制详解|How-Claude-Code-Is-Observed]]；想学习通用读 trace 方法，可以看 [[如何阅读一份 Trace|Reading-Traces]]。

## 先给结论

Claude Code 的工作机制可以先压成五句话：

1. 它不是只把你最后一句话发给模型，而是发送 `system + messages + tools`。
2. `messages` 不是纯聊天记录，里面还会有工具调用、工具结果、图片、thinking block 等结构化内容。
3. 工具调用不是旁路动作，`tool_use` 和 `tool_result` 会变成下一轮上下文的一部分。
4. `stop_reason` 决定节奏：`tool_use` 表示继续干活，`end_turn` 表示把控制权还给用户。
5. Prompt Cache 让大段重复上下文以 `cache_read` 方式复用，所以“上下文很大”和“本轮新增输入很小”可以同时成立。

一句更像人话的版本是：

> 你在终端里看到的是一句回复；模型真正看到的是一整本不断增厚的工作案卷。

## 一场排障的切片

这份 trace 记录的是一次 TntCloud 节点超时排障。用户一开始说：同一网络下另一台电脑正常，账号和订阅也没问题，怀疑是这台 Mac 的环境问题。

从 trace 看，它不是一次“问答”，而是一串自动推进的 agent loop：

| 指标 | 这份 trace 里看到什么 |
| --- | --- |
| 可定位 API record | 55 条 |
| turn 范围 | 1 到 75，中间有缺号 |
| HTTP 状态 | 已记录的 55 条都是 `200` |
| 模型 | 1 次 `aws.claude-sonnet-4.6`，54 次 `aws.claude-opus-4.6` |
| stop_reason | 28 次 `end_turn`，27 次 `tool_use` |
| messages 增长 | 从 1 条增长到 91 条 |
| 工具 schema | 绝大多数请求都带 26 个工具定义 |
| 实际工具 | 全部是 `Bash` |
| token | `input_tokens` 486,065；`cache_read_input_tokens` 1,378,022；`cache_creation_input_tokens` 631,259；`output_tokens` 13,665 |

这些数字已经说明一件事：Claude Code 并不是“想起来”了之前发生什么，而是把越来越多的上下文和工具证据放进后续请求里。所谓记忆，更接近“每轮重读案卷”，再加上 prompt cache 复用前面重复的部分。

把这份 trace 放进 `claude-tap` viewer，第一眼看到的就是这种“案卷感”：左侧是一轮轮 API，右侧是 System、Messages、Response 和 Token Usage。它不是聊天截图，而是 Claude Code 每次真正发给模型的工作现场。

![claude-tap viewer 总览：左侧是 turn 列表，右侧是 System Prompt、Messages、Response 和 Token Usage](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/01-viewer-overview.png)

## 一轮请求长什么样

打开 trace 后，最重要的不是先读回复，而是先看 request。Claude Code 发给模型的核心结构通常长这样：

```json
{
  "model": "aws.claude-opus-4.6",
  "system": "...",
  "messages": [
    { "role": "user", "content": "..." },
    { "role": "assistant", "content": [/* text, tool_use, thinking... */] },
    { "role": "user", "content": [/* tool_result... */] }
  ],
  "tools": [
    { "name": "Bash", "input_schema": "..." }
  ]
}
```

可以对照这几个证据文件看骨架和真实片段：

| 证据 | 用来观察什么 |
| --- | --- |
| [`jsonl-line-turn3-skeleton.json`](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/jsonl-line-turn3-skeleton.json) | 一条 API record 的外层结构 |
| [`messages-turn3-chain.json`](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/messages-turn3-chain.json) | `user -> assistant tool_use -> user tool_result` 怎么串起来 |
| [`excerpt-B-turn5.json`](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/excerpt-B-turn5.json) | 一个以 `end_turn` 收尾的回合 |
| [`excerpt-C-turn1.json`](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/excerpt-C-turn1.json) | `/resume` 后第一轮也可能带大量历史 messages |

在 viewer 里展开 Turn 3，会更直观：上面是固定的 System Prompt，中间是按时间排列的 Messages，下面是模型返回的 `tool_use`。这张图就是“Claude Code 一轮请求”的剖面图。

![Turn 3：System Prompt、Messages 和 tool_use 同屏展开](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/02-viewer-turn3-tool-use.png)

这里有三个层次最值得看。

第一层是 `system`。它像工作守则，告诉模型如何使用工具、如何处理安全边界、如何回复用户。

第二层是 `messages`。它像案卷正文，包含用户输入、模型上一轮输出、工具调用、工具结果，有时还有图片和 thinking 内容。

第三层是 `tools`。它像工具说明书，告诉模型当前能调用哪些工具、每个工具需要什么参数。在这份 trace 中，绝大多数请求都带着 26 个工具定义；真正反复使用的是 `Bash`。

## Agent Loop：不是一次回复，而是一串交接

Claude Code 最核心的循环可以画成这样：

```mermaid
flowchart LR
    User["用户输入"] --> Request["组装 system + messages + tools"]
    Request --> Model["模型推理"]
    Model --> Stop{"stop_reason"}
    Stop -->|"tool_use"| Tool["执行工具，比如 Bash"]
    Tool --> Result["把 tool_result 写回 messages"]
    Result --> Request
    Stop -->|"end_turn"| Reply["回复用户，等待下一句"]
```

所以，当你看到 Claude Code 说“我来看一下日志”，它通常不是说完就结束。模型返回的是一个 `tool_use`，客户端执行命令，再把命令输出作为 `tool_result` 放进下一轮 request。下一轮模型看到这个结果后，才会继续判断。

这也是为什么 trace 比终端输出更有价值。终端里你只看到“它跑了个命令”；trace 里能看到“它为什么要跑这个命令、命令结果是否进入了下一轮上下文、下一轮模型如何使用这个结果”。

## 工具结果会改变判断

这份 TntCloud 排障 trace 很适合说明“模型如何被证据推动”。

早期，用户只给出截图和描述：节点全超时，同网络另一台电脑正常。模型先从常见原因入手，怀疑 TUN、代理软件冲突、客户端配置残留。

到了 Turn 3，用户要求“把它卸载了吧，所有配置都要卸载”。模型开始调用 `Bash` 搜索应用、配置目录和残留进程。

到了 Turn 14，工具结果里出现 Clash Verge Rev 相关文件。模型于是形成一个阶段判断：可能有 Clash Verge 残留占用 TUN 虚拟网卡或端口。

到了 Turn 40，工具结果显示配置里有：

```yaml
proxies: []
proxy-groups:
  - name: PROXY
    type: select
    proxies:
      - DIRECT
rules:
  - MATCH,DIRECT
```

模型又调整判断：本地配置里没有节点，节点信息可能来自远程订阅或客户端动态下发。

到了 Turn 68 和 Turn 75，排查又转向路由、`utun`、Cisco AnyConnect、Kaspersky 等系统网络组件。

这条线索很重要：trace 里的每个中间结论都只是“当时证据下的阶段判断”。真正读 trace 时，不要截一段 assistant 回复就当最终真相，要看它前面拿到了什么工具结果，后面有没有被新的证据修正。

## messages 为什么会越跑越长

Claude Code 的多轮不是“只保留摘要”。至少在这份样本里，后续请求会携带大量历史 messages。

开头时，request 里只有 1 条 message。到最后一个可还原 record，messages 已经增长到 91 条。增长的主要来源是：

| 内容 | 作用 |
| --- | --- |
| 用户输入 | 用户每次追加的新目标、新约束、新现象 |
| assistant text | 模型已经说过的阶段解释 |
| `tool_use` | 模型上一轮请求客户端执行的动作 |
| `tool_result` | Bash 输出、退出码、错误信息、截图识别结果等 |
| 图片 block | 用户发的截图 |
| thinking block | 某些回合中的思考内容块，是否回传要以实际 request 为准 |

这解释了一个常见错觉：你以为自己只是补了一句“继续”，但模型收到的不是“继续”两个字，而是“继续 + 前面整段案卷 + 工具结果 + 当前可用工具说明”。

## Prompt Cache：大上下文不等于每轮从零计算

这份 trace 里最能体现 prompt cache 的数字是：

| token 类型 | 数量 |
| --- | ---: |
| `input_tokens` | 486,065 |
| `cache_read_input_tokens` | 1,378,022 |
| `cache_creation_input_tokens` | 631,259 |
| `output_tokens` | 13,665 |

如果只看 `messages` 增长，会以为每轮成本都线性暴涨。但 Anthropic Messages API 有 prompt cache：前面重复的大段上下文可以命中 cache，以 `cache_read_input_tokens` 的形式出现。

所以你会在 trace 里看到一种很反直觉的情况：某一轮 `input_tokens` 可能只有 `1`，但 `cache_read_input_tokens` 却有几万。这不是“上下文没发”，而是重复前缀命中了缓存，本轮只新增了很小的尾部。

在 viewer 里看 token 时，建议同时看四个数：

| 字段 | 怎么理解 |
| --- | --- |
| `input_tokens` | 本轮没有从 cache 读取的输入部分 |
| `cache_read_input_tokens` | 命中的缓存输入 |
| `cache_creation_input_tokens` | 本轮新写入 cache 的输入 |
| `output_tokens` | 模型实际生成的输出 |

下面这张 Turn 5 截图很典型：顶栏里能同时看到 Input、Cache Read、Cache Create。它把“上下文很长，但新增输入很少”这件事可视化了。

![Turn 5：Token Usage 显示 Input、Cache Read、Cache Create 和 Output](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/03-viewer-turn5-end-turn.png)

## stop_reason：谁来决定下一步

`stop_reason` 是读 Claude Code trace 时的节奏开关。

| stop_reason | 说明 | 你在终端里看到什么 |
| --- | --- | --- |
| `tool_use` | 模型要求客户端执行工具 | Claude Code 自动跑命令、读文件、继续排查 |
| `end_turn` | 模型完成这一轮回复 | 终端光标回到用户，等你输入 |

这份 trace 中两者几乎各占一半：27 次 `tool_use`，28 次 `end_turn`。这说明一次看似连续的排障，其实由很多“模型决定继续动手”和“模型停下来汇报”的小回合拼起来。

## thinking 不是神秘记忆

在这份 trace 的历史 messages 里可以看到不少 `thinking` block。它们说明模型某些中间思考内容也可能作为结构化内容出现。

但读 trace 时要记住一条原则：不要把 thinking 当作一个额外的、永远存在的神秘记忆层。模型下一轮到底看到了什么，要以 request 里的 `messages` 为准。只要它出现在下一轮 request 里，它就是案卷的一部分；没有出现在 request 里，就不要假设模型还能凭空依赖它。

这也是 `claude-tap` 的价值：它让我们从“猜模型记得什么”变成“检查请求里实际带了什么”。

## 旧 JSONL 的小插曲

这份 `trace_231138.jsonl` 本身还有一个观察工具层面的坑。

文件里能定位到 55 个 record 起点，但旧的逐行 JSONL 解析只能稳定读出前 28 条。后半段从 Turn 41 开始，某些 `tool_result` 里混入了未转义的控制字符和二进制样式内容，导致普通 `json.loads(line)` 报错。表现到 dashboard 上，就是 detail 页可能只能退回到原始 JSON 或 captured records，左侧轮次 UI 生成不出来。

这不是 Claude Code 没发上下文，也不是模型请求本身少了轮次，而是旧 JSONL 文件的记录格式被工具输出污染了。

当前分支引入 SQLite 后，新写入的 trace 会先把 record 作为 JSON 字符串存进 `records.payload_json`，导出 JSONL 时再统一 `json.dumps(...)`。也就是说，新 trace 不应该再因为原始工具输出里的控制字符把整行 JSONL 打坏。旧文件如果已经坏了，仍然需要 repair/import/export 才能变成干净 JSONL。

## 怎么读一份 Claude Code trace

读 Claude Code trace，可以按这个顺序来：

1. 先看 request path、model、status、duration，确认这是不是一次真正的模型请求。
2. 看 `system`，理解模型这一轮受什么规则约束。
3. 看 `messages` 的最后几条，尤其是最后一个 user message 和最近的 `tool_result`。
4. 看 `tools`，确认模型这一轮能调用哪些工具。
5. 看 response 的 `content`，区分 `text`、`tool_use`、`thinking`。
6. 看 `stop_reason`，判断它是要继续自动执行，还是已经回到用户。
7. 看 usage 和 cache，避免把 `input_tokens` 或 `cache_read` 单独误读。
8. 如果 turn 缺号，回到同目录 `.log` 查 upstream error，不要先怀疑 viewer 丢数据。
9. 如果结论前后变化，沿着 `tool_result` 往回看证据链。

最关键的是第 9 条。Agent trace 不是裁判文书，它更像现场录像。你能看到模型怎样形成判断，也能看到它怎样被新证据修正。

## 回到这次 TntCloud 案例

这份 trace 到 Turn 75 的阶段判断，集中在系统网络组件、TUN、Cisco AnyConnect、Kaspersky、旧代理软件残留等方向。它说明 Claude Code 的排查路径是“先从本机环境找冲突，再用命令结果缩小范围”。

但这不等于 Turn 75 的回复就是最终根因。后续如果继续排查，还应该结合 `curl -v --proxy`、`nc`、路由表、客户端日志和目标节点 IP/端口连通性一起看。真正可靠的结论不是某一句 assistant 回复，而是多条工具证据能否互相解释。

这也是为什么我们要看 trace，而不只看终端聊天记录。聊天记录告诉你“它说了什么”，trace 告诉你“它为什么这么说”。

## 附录：证据文件清单

| 文件 | 内容 |
| --- | --- |
| [`jsonl-line-turn3-skeleton.json`](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/jsonl-line-turn3-skeleton.json) | 一行 jsonl 的骨架和 Turn 3 response |
| [`messages-turn3-chain.json`](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/messages-turn3-chain.json) | Turn 3 的 messages 链路 |
| [`excerpt-B-turn3.json`](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/excerpt-B-turn3.json) | Turn 3 的局部请求和响应 |
| [`excerpt-B-turn5.json`](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/excerpt-B-turn5.json) | Turn 5：`end_turn` 和 cache usage |
| [`excerpt-C-turn1.json`](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/excerpt-C-turn1.json) | resume 后 Turn 1：大量历史 messages |
| [`excerpt-C-turn7.json`](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/excerpt-C-turn7.json) | resume 后后续回合 |
| [`log-dns-gap.txt`](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/log-dns-gap.txt) | turn 缺号时如何从 log 看 upstream 失败 |
| [`01-viewer-overview.png`](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/01-viewer-overview.png) | viewer 总览 |
| [`02-viewer-turn3-tool-use.png`](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/02-viewer-turn3-tool-use.png) | Turn 3 system 和 messages |
| [`03-viewer-turn5-end-turn.png`](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/03-viewer-turn5-end-turn.png) | Turn 5 token 和 cache |
