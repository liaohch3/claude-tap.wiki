# Codex App 工作机制（五）：Instructions、Skills、Memory 与线程

> 本文解释 Codex App 运行时的“规则层”：基础指令、developer/user 消息、Skill 发现、Memory 注入、Goal 状态和线程工具。
> 数据来源：真实 Codex App transcript 的 `session_meta.base_instructions`、`response_item(message)` 和 `session_meta.dynamic_tools`。
>
> **系列目录**：
> - [（一）本地 Transcript 与运行时日志](Codex-App-Context-1)
> - [（二）Responses Typed Input](Codex-App-Context-2)
> - [（三）Agent Loop 与工具调用](Codex-App-Context-3)
> - [（四）上下文续接、压缩与 Token](Codex-App-Context-4)
> - **（五）Instructions、Skills、Memory 与线程** ← 本文
> - [（六）CDP WebSocket 旁路证据](Codex-App-Context-6)
> - [（七）用 claude-tap 复盘 Codex App](Codex-App-Context-7)

---

## 一句话总结

Codex App 的行为不是模型“自由发挥”。每个会话开头都有 `base_instructions`，每轮 input 里还有 developer/user 消息、workspace 环境、Skill 和 Memory 规则；App 还会通过 dynamic tools 暴露线程、自动化和工作区能力。

---

## 1. instruction 层级

Codex App transcript 里可以看到至少三层指令：

| 层级 | transcript 位置 | 作用 |
|------|-----------------|------|
| 基础指令 | `session_meta.base_instructions` | Codex 身份、工程行为、工具规则、输出风格、上下文管理 |
| developer message | `response_item(type=message, role=developer)` | 当前线程、仓库、App、插件、skill 等会话级约束 |
| user message | `response_item(type=message, role=user)` | 用户这一次真正要求做的事 |

重建为 Responses-style record 后，`base_instructions` 会进入 `request.body.instructions`，developer/user message 会进入 `request.body.input[]`。

这意味着：如果你想解释“为什么 Codex 没有直接改文件，而是先读 AGENTS.md”，答案通常不在 assistant text，而在 instruction 层。

---

## 2. AGENTS.md 与仓库规则

Codex App 会把当前 workspace 的规则作为 developer/user context 注入。例如：

| 规则来源 | 典型内容 |
|----------|----------|
| `AGENTS.md` | 代码风格、验证 gate、commit / PR 要求、文档边界 |
| environment context | cwd、shell、日期、时区、sandbox、approval |
| app context | Codex desktop 特有工具、线程协调、文件显示方式 |

这些规则不是“建议文本”，而是模型每轮决策时会看到的上下文。因此，trace 里看到模型先跑 `git diff --stat`、不碰冲突文件、避免 destructive command，往往都是 instruction 层直接约束的结果。

---

## 3. Skills：按需读取，不是全量塞入

Codex App runtime 中的 Skill 机制更像“可发现的本地执行指南”：

```text
Skill index / available skills
  ↓ 用户请求命中 skill 描述
读取对应 SKILL.md
  ↓ 如有需要，再读取 references/scripts/assets
按 skill 指令执行任务
```

关键约束：

- Skill 的入口是 `SKILL.md`。
- 触发后要完整读取该 `SKILL.md`。
- 相对路径要相对于 skill 目录解析。
- 脚本和模板优先复用，不手抄大段逻辑。
- 没触发的 skill 不应全部读入上下文。

这和 Claude Code 的 Skills 系统类似，但 Codex App transcript 的证据重点是：Skill 规则出现在 instructions / developer context 中，具体执行痕迹表现为后续文件读取、命令执行和工具调用。

---

## 4. Memory：索引先行，按需展开

Codex App 会把记忆系统作为 runtime guidance 注入。常见模式：

```text
memory_summary.md       -> 快速摘要
MEMORY.md               -> 可搜索 registry
rollout_summaries/*.md  -> 历史会话证据
skills/<skill-name>/    -> skill 相关记忆
```

工作方式不是“把所有记忆全文塞进 prompt”，而是：

1. 先看 summary，判断是否相关。
2. 用关键词搜索 MEMORY.md。
3. 必要时只打开 1-2 个相关 rollout summary。
4. 如果使用了 memory，最终回答带 memory citation。

所以 Memory 的作用是降低重复探索成本，而不是替代当前验证。容易漂移的事实仍需要重新查当前 repo、当前 trace 或当前线上状态。

---

## 5. Goal、Plan 与线程工具

Codex App 的 dynamic tools 里能看到线程和 App 状态管理能力，例如：

```text
codex_app.create_thread
codex_app.read_thread
codex_app.send_message_to_thread
codex_app.fork_thread
codex_app.handoff_thread
codex_app.set_thread_pinned
codex_app.set_thread_archived
codex_app.load_workspace_dependencies
codex_app.read_thread_terminal
codex_app.automation_update
```

这些工具说明 Codex App runtime 不只是一个单线程聊天框。它能：

| 能力 | 作用 |
|------|------|
| thread coordination | 创建、读取、转交、归档线程 |
| workspace dependency loading | 获取 App 打包的 Node/Python/文档处理依赖 |
| terminal reading | 读取当前 App terminal 输出 |
| automation | 创建或管理提醒、监控、周期任务 |

Goal / Plan 相关工具则让模型把长期任务状态显式记录下来，而不是只靠自然语言记忆。

---

## 6. 可观测事实 vs 推断

| 结论 | 来源 | 可信度 |
|------|------|--------|
| `base_instructions` 会进入运行时上下文 | transcript 直接记录 | ✅ 确定 |
| developer/user message 是 typed input 的一部分 | transcript 直接记录 | ✅ 确定 |
| dynamic tools 暴露 App 线程和 workspace 能力 | `session_meta.dynamic_tools` | ✅ 确定 |
| Skill 采用按需读取 `SKILL.md` 的执行模式 | instructions / 实际工具调用痕迹 | ✅ 确定 |
| Memory 全量常驻模型上下文 | 不成立，实际是 summary + registry + 按需读取 | ✅ 确定 |
| App 内部线程调度队列实现 | 未暴露 | ❓ 未知 |

---

## 上一篇 / 下一篇

上一篇：[（四）上下文续接、压缩与 Token](Codex-App-Context-4)

下一篇：[（六）CDP WebSocket 旁路证据](Codex-App-Context-6)
