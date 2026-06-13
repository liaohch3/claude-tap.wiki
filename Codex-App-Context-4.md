# Codex App 工作机制（四）：上下文增长、Token 与 Cache

> 本文基于主 trace 的 7 个 turns，分析 Codex App typed input 如何增长，以及 token/cache 字段如何解读。
> 数据来源：`response.body.usage`、viewer token cards、input item 数量。
>
> **系列目录**：
> - [（一）请求结构全解](Codex-App-Context-1)
> - [（二）Agent Loop 与工具回填](Codex-App-Context-2)
> - [（三）本地 Transcript 导入机制](Codex-App-Context-3)
> - **（四）上下文增长、Token 与 Cache** ← 本文
> - [（五）Tools 与 App 动态能力](Codex-App-Context-5)
> - [（六）Instructions 与运行时规则](Codex-App-Context-6)
> - [（七）Task、线程与后台能力](Codex-App-Context-7)
> - [（八）CDP 旁路与 WebSocket 证据](Codex-App-Context-8)
> - [（九）复盘方法与 Known Gaps](Codex-App-Context-9)

---

## 一句话总结

Codex App 每轮 input item 会累积历史事件，但大 input 不等于每轮全价重算。本 trace 到 Turn 6 时 input 52,141 tokens，其中 51,584 tokens 命中 cache read。

---

## 1. viewer 中的 token 视图

Turn 6 的 viewer card：

![Codex App cache usage](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-cache-usage.png)

顶部全局统计：

| 指标 | 数值 |
|------|-----:|
| Turns | 7 |
| Total API tokens | 318,725 |
| Input | 313,930 |
| Output | 4,795 |
| Cache Read | 230,528 |

---

## 2. input item 增长

| Turn | input items | output items | 说明 |
|------|------------:|-------------:|------|
| 1 | 3 | 9 | developer/user 输入 + 首轮工具调用 |
| 2 | 16 | 6 | 回填 Turn 1 工具结果 |
| 3 | 26 | 4 | 继续读取 package 文档 |
| 4 | 33 | 7 | web_search + gh repo view |
| 5 | 41 | 2 | write_stdin poll |
| 6 | 44 | 2 | 生成阶段性回答 |
| 7 | 47 | 2 | 7 分钟 gap 后继续回答 |

每轮 input 并非只追加自然语言，而是追加 typed items：assistant message、reasoning、function_call、function_call_output、web_search_call 都会成为后续上下文。

---

## 3. cache read 分布

| Turn | input tokens | cache read | cache/read 占比 | output |
|------|-------------:|-----------:|----------------:|-------:|
| 1 | 30,903 | 4,992 | 16% | 1,471 |
| 2 | 33,583 | 25,984 | 77% | 352 |
| 3 | 42,765 | 33,152 | 78% | 254 |
| 4 | 51,647 | 42,368 | 82% | 454 |
| 5 | 51,808 | 46,976 | 91% | 52 |
| 6 | 52,141 | 51,584 | 99% | 877 |
| 7 | 51,083 | 25,472 | 50% | 1,335 |

Turn 6 是典型“上下文很大，但绝大多数命中 cache”的轮次。Turn 7 cache read 降低，且 viewer 显示 7 分钟 gap，符合 prompt cache 可能受时间间隔/前缀变化影响的特征。

---

## 4. reasoning token

本 trace 的 `reasoning_output_tokens`：

| Turn | reasoning tokens |
|------|-----------------:|
| 1 | 1,167 |
| 2 | 42 |
| 3 | 26 |
| 4 | 292 |
| 5 | 13 |
| 6 | 516 |
| 7 | 516 |

transcript 里保留 `reasoning` item，但内容多为 `encrypted_content`。这说明 trace 可证明“有 reasoning 状态参与上下文”，但不能还原 reasoning 明文。

---

## 5. summary / compaction 边界

本主 trace 没有观测到 raw compact endpoint，也没有足够证据证明某个 turn 触发了自动压缩。可以确定的是：

| 结论 | 证据 |
|------|------|
| Codex App transcript 可记录 token/cache 用量 | `event_msg(token_count)` → `response.body.usage` |
| input items 会随工具链增长 | Turn 1: 3 → Turn 7: 47 |
| prompt cache 对大上下文很关键 | Turn 6 cache read 51,584 / input 52,141 |
| compact endpoint / threshold | 本 trace 不暴露，不能实锤 |

不要把 Codex CLI 的 `/v1/responses/compact` 直接套到 Codex App 上。Codex CLI trace 中可见 compact endpoint；Codex App 需要 CDP raw WebSocket 或更长 transcript 才能判断内部压缩路径。

---

## 6. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| input item 从 3 增到 47 | raw JSONL | ✅ 确定 |
| cache read 是本 trace 的主要 input 成本缓冲 | usage 字段 | ✅ 确定 |
| 7 分钟 gap 后 cache read 占比下降 | viewer + usage | ✅ 确定 |
| reasoning 明文可从 transcript 还原 | 不成立，只有 encrypted_content | ✅ 确定 |
| 自动压缩触发阈值 | 本 trace 未暴露 | ❓ 未知 |

---

## 上一篇 / 下一篇

上一篇：[（三）本地 Transcript 导入机制](Codex-App-Context-3)

下一篇：[（五）Tools 与 App 动态能力](Codex-App-Context-5)
