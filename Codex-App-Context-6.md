# Codex App 工作机制（六）：Instructions 与运行时规则

> 本文解释 Codex App 的规则层如何进入模型上下文：base instructions、developer message、workspace metadata 与权限策略。
> 数据来源：Turn 1 `request.body.instructions` 与 `request.body.input`。
>
> **系列目录**：
> - [（一）请求结构全解](Codex-App-Context-1)
> - [（二）Agent Loop 与工具回填](Codex-App-Context-2)
> - [（三）本地 Transcript 导入机制](Codex-App-Context-3)
> - [（四）上下文增长、Token 与 Cache](Codex-App-Context-4)
> - [（五）Tools 与 App 动态能力](Codex-App-Context-5)
> - **（六）Instructions 与运行时规则** ← 本文
> - [（七）Task、线程与后台能力](Codex-App-Context-7)
> - [（八）CDP 旁路与 WebSocket 证据](Codex-App-Context-8)
> - [（九）复盘方法与 Known Gaps](Codex-App-Context-9)

---

## 一句话总结

Codex App 的行为不是只由用户消息决定。每轮请求包含 21K+ 字符的 `instructions`，并在 `input[]` 里放入 developer/user messages、权限、App context 和 workspace metadata；这些共同决定模型如何使用工具。

---

## 1. instructions 在 Trace tab 中的位置

![Codex App trace input](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-trace-input.png)

viewer 的 Trace tab 把 `instructions` 展示为 `system` 字段。它不是 transcript 里的普通 user message，而是由 importer 从 `session_meta.base_instructions` 放入 Responses-style request body。

本 trace 的 `instructions` 特征：

| 字段 | 数值 / 内容 |
|------|-------------|
| 长度 | 21,459 chars |
| 开头 | `You are Codex, a coding agent based on GPT-5...` |
| 核心 | 工程协作、工具使用、文件编辑、验证、输出格式 |
| 可信度 | raw JSONL 直接可见 |

---

## 2. developer message：运行时补充层

Turn 1 的 input 有 3 条 message，其中至少一条 developer message。developer message 中包含：

| 内容类型 | 例子 |
|----------|------|
| permissions | sandbox、network、approval policy |
| app context | Codex desktop 特有能力 |
| workspace context | cwd、shell、日期、timezone |
| repo rules | AGENTS.md / maintainer workflow |

这些不是 UI 文案，而是模型每轮都能看到的约束。例如本 trace 的工具调用不会使用 `sandbox_permissions`，就是因为 developer context 明确禁止。

---

## 3. metadata：会话身份与工作目录

请求体 metadata：

```json
{
  "codex_app_session_id": "019e55e0-...",
  "codex_app_source": "vscode",
  "cwd": "/Users/youngcan/stock/pi"
}
```

请求 header：

```json
{
  "x-codex-app-session-id": "019e55e0-...",
  "x-codex-version": "0.133.0-alpha.1"
}
```

这些字段让 trace 能回答三个问题：

1. 这是哪个 App session？
2. 任务从哪个 Codex App surface 发起？
3. 当时模型认为自己在哪个 workspace？

---

## 4. 与 Claude Code system prompt 的差异

| 维度 | Claude Code | Codex App |
|------|-------------|-----------|
| 主规则字段 | `system[]` blocks | `instructions` |
| 动态上下文 | `messages[]` | typed `input[]` |
| 工具定义 | `tools[]` | `tools[]` + runtime item plane |
| 环境注入 | system-reminder / CLAUDE.md | developer/user typed messages + metadata |
| reasoning | 常见 thinking block | `reasoning` item，多为 encrypted_content |

所以 Codex App 的“system prompt”不要按 Claude Code 的 block 分层照搬。它在 viewer 里被归一化为 system，但 raw shape 是 Responses instructions。

---

## 5. Skills / Memory 的证据边界

本 trace 的 Codex App version 是 `0.133.0-alpha.1`，`instructions` 中未观测到当前 Codex 桌面运行时常见的完整 Skills / Memory 章节。因此本文只对本 trace 可见的 instructions / developer context 下结论。

更高版本 Codex App 的 Skills / Memory 行为应另取 trace 验证，不能把当前运行时 prompt 直接反向写入这份旧 trace。

---

## 6. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| `instructions` 是 21K+ 字符的基础规则 | raw JSONL | ✅ 确定 |
| developer message 承载权限和 App context | Turn 1 input | ✅ 确定 |
| metadata 记录 session/source/cwd | Turn 1-7 request body | ✅ 确定 |
| Codex App rules 与 Claude Code system blocks 完全同构 | 不成立 | ✅ 确定 |
| 本 trace 能证明新版 Skills / Memory 完整机制 | 不能；需要新版 trace | ❓ 未知 |

---

## 上一篇 / 下一篇

上一篇：[（五）Tools 与 App 动态能力](Codex-App-Context-5)

下一篇：[（七）Task、线程与后台能力](Codex-App-Context-7)
