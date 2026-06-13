# Codex App 工作机制（四）：上下文续接、压缩与 Token

> 本文解释 Codex App 长会话里可观测的上下文续接信号、token_count 事件和 prompt cache 用量。
> 数据来源：真实 Codex App transcript 的 `turn_context.summary` 与 `event_msg(type=token_count)`。
>
> **系列目录**：
> - [（一）本地 Transcript 与运行时日志](Codex-App-Context-1)
> - [（二）Responses Typed Input](Codex-App-Context-2)
> - [（三）Agent Loop 与工具调用](Codex-App-Context-3)
> - **（四）上下文续接、压缩与 Token** ← 本文
> - [（五）Instructions、Skills、Memory 与线程](Codex-App-Context-5)
> - [（六）CDP WebSocket 旁路证据](Codex-App-Context-6)
> - [（七）用 claude-tap 复盘 Codex App](Codex-App-Context-7)

---

## 一句话总结

Codex App transcript 不一定暴露“压缩 API 调用”的完整内部过程，但会暴露两个关键结果：`turn_context.summary` 标记本轮是否处在自动摘要/续接状态，`token_count` 事件记录本轮 input、cached input、output 和 reasoning token。

---

## 1. `summary`: none 与 auto

真实 `turn_context` 中可见：

```json
{
  "type": "turn_context",
  "payload": {
    "model": "gpt-5.5",
    "cwd": "/path/to/workspace",
    "summary": "auto"
  }
}
```

对比短会话常见：

```json
{
  "summary": "none"
}
```

含义：

| 值 | 解读 |
|----|------|
| `none` | 当前 turn 没有自动摘要/续接状态 |
| `auto` | 当前 turn 处在自动摘要参与的上下文续接状态 |

这里要谨慎：`summary=auto` 直接证明“本轮有自动摘要状态”，但不直接证明“压缩阈值是多少”或“服务端具体调用了哪个 compact endpoint”。

---

## 2. token_count 事件

`event_msg(type=token_count)` 里有本轮 token usage：

```json
{
  "type": "token_count",
  "info": {
    "last_token_usage": {
      "input_tokens": 73495,
      "cached_input_tokens": 73088,
      "output_tokens": 297,
      "reasoning_output_tokens": 151,
      "total_tokens": 73792
    }
  }
}
```

`claude-tap` 会把字段映射成 Responses-style usage：

| transcript 字段 | trace usage 字段 |
|-----------------|------------------|
| `input_tokens` | `input_tokens` |
| `cached_input_tokens` | `cache_read_input_tokens` |
| `output_tokens` | `output_tokens` |
| `reasoning_output_tokens` | `reasoning_output_tokens` |
| `total_tokens` | `total_tokens` |

---

## 3. 大 input 不等于每轮全价重算

一个真实 Codex App 会话末段的 token_count 连续样本：

| input | cached input | output | reasoning | total |
|------:|-------------:|-------:|----------:|------:|
| 57,753 | 48,000 | 348 | 25 | 58,101 |
| 67,397 | 57,216 | 495 | 162 | 67,892 |
| 69,025 | 66,944 | 344 | 52 | 69,369 |
| 72,748 | 71,552 | 264 | 44 | 73,012 |
| 73,495 | 73,088 | 297 | 151 | 73,792 |

可以看到 cached input 很高。解释方式：

- `input_tokens` 表示本轮模型上下文规模。
- `cached_input_tokens` 表示其中命中 prompt cache 的部分。
- 成本和延迟判断不能只看 input 总量，还要看 cached input 占比。

---

## 4. 自动摘要在 transcript 中的表现

长会话续接时，transcript 里通常能看到：

1. `turn_context.summary` 从 `none` 变成 `auto`。
2. `response_item(type=reasoning)` 仍会继续出现，但明文可能为空或只有摘要数组。
3. token_count 的 cached input 仍然可能很高，说明摘要状态不等于完全冷启动。
4. typed input 中历史 item 数量和内容会发生变化，但 transcript 不一定保留“压缩前完整消息如何被替换”的所有中间步骤。

因此，Codex App 的压缩/续接分析要分两层：

| 层级 | 能否直接确认 | 证据 |
|------|--------------|------|
| 当前 turn 是否处在自动摘要状态 | 能 | `turn_context.summary=auto` |
| 本轮 token / cache 用量 | 能 | `event_msg.token_count` |
| 压缩触发阈值 | 不能直接确认 | 需要更多长会话样本或 raw CDP |
| 内部 compact endpoint / 算法 | transcript 不保证暴露 | 需要 CDP raw frame 或官方实现 |

---

## 5. 与 Codex CLI 的区别

Codex CLI 的 Responses trace 中可以直接看到 `/v1/responses/compact` 这种请求；Codex App transcript 更偏“运行时事件日志”，它稳定记录摘要状态和使用结果，不一定记录服务端 compact 调用本身。

所以写结论时应区分：

```text
Codex CLI trace 观测到 compact endpoint     ✅
Codex App transcript 观测到 summary=auto    ✅
Codex App 内部一定调用同一个 endpoint       ⚠️ 需要 CDP 证据
```

---

## 6. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| `turn_context.summary` 存在 `none/auto` 状态 | transcript 直接记录 | ✅ 确定 |
| token_count 包含 cached input | transcript 直接记录 | ✅ 确定 |
| 长会话会通过摘要状态续接上下文 | 多个 `summary=auto` turn | ✅ 确定 |
| 自动摘要的精确触发阈值 | 未直接暴露 | ❓ 未知 |
| App 内部 compact endpoint 与 CLI 完全相同 | 需 raw CDP 验证 | ⚠️ 高置信但未定论 |

---

## 上一篇 / 下一篇

上一篇：[（三）Agent Loop 与工具调用](Codex-App-Context-3)

下一篇：[（五）Instructions、Skills、Memory 与线程](Codex-App-Context-5)
