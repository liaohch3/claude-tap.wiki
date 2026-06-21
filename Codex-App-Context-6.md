# Codex App 工作机制（六）：Instructions 与运行时规则

> 本文讲 Codex App 的规则层如何进入模型上下文：`instructions`、developer message、workspace metadata、权限和仓库规则。
>
> 对应 Claude Code 的 system prompt 读法：先分清哪些是基础规则，哪些是运行时补充，哪些是用户输入。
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

Codex App 的“系统规则”不是一个 Claude Code 式 `system[]` block 数组。

它主要分三层：

```text
request.body.instructions   ← base instructions
request.body.input[]        ← developer/user typed messages
request.body.metadata       ← session/source/cwd
```

Turn 1 里：

| 层 | 主 trace 数值 |
|----|---------------|
| `instructions` | 21,459 chars |
| `input[0]` | developer message，7 个 content blocks |
| `input[1]` | user message，AGENTS.md instructions |
| `input[2]` | user message，用户需求 |
| `metadata.cwd` | `/Users/youngcan/claude-tap` |

![Codex App viewer 总览](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/codex-app-context/codex-app-viewer-overview.png)

---

## 1. instructions：基础规则

Turn 1 的 `request.body.instructions` 开头：

```text
You are Codex, a coding agent based on GPT-5.
You and the user share one workspace...
```

它包含：

| 模块 | 内容 |
|------|------|
| 身份 | Codex coding agent |
| 协作方式 | 主动实现、持续验证、最终简洁汇报 |
| 工程规则 | 先读代码、用 `rg`、遵循现有模式 |
| 编辑规则 | 不乱 revert、用 `apply_patch`、保护用户改动 |
| 前端规则 | 设计、截图、Playwright 验证等 |
| 输出规则 | final 格式、文件链接、不要啰嗦 |

viewer 有时把它显示成 System Prompt。这是展示层叫法。

raw Responses 风格里，它是：

```text
request.body.instructions
```

---

## 2. developer message：运行时补充层

Turn 1 的 `input[0]` 是 developer message。

它不是用户输入，而是 App / runtime 在当前会话里塞给模型的约束。

内容包括：

| 块 | 例子 |
|----|------|
| permissions | sandbox、network、approval policy |
| app context | Codex desktop 能力、图片、线程、git directives |
| collaboration mode | Default / Plan mode 规则 |
| skills/plugin context | 可用 skills、触发规则 |
| memory context | 何时查 memory、如何引用 |
| environment context | cwd、shell、日期、timezone、filesystem roots |
| AGENTS.md | 仓库维护规则 |

这解释了为什么模型会做很多“像本地工程师”的动作：

```text
先查 memory
看 git status
读 AGENTS.md / repo rules
用 apply_patch
跑测试或验证
最后提交/推送
```

这些不是用户一句话里写的，而是 developer/runtime context 共同约束出来的。

---

## 3. user message 不止一条

Turn 1 的 user role 有两条：

| input index | role | 内容 |
|------------:|------|------|
| 1 | `user` | AGENTS.md instructions |
| 2 | `user` | “基于master新建一个分支和pr...” |

这点容易误读。

用户真正输入的是 `input[2]`。`input[1]` 是 App 把 workspace 的 AGENTS.md 规则作为 user-role context 注入进来。

所以回答“Codex App 请求里有几个 role”时，要分两层：

| 层 | role |
|----|------|
| `input[]` raw messages | `developer`、`user`、后续还有 `assistant` |
| 用户实际打字 | 通常是某条 `role=user` message |

---

## 4. metadata：会话身份和工作目录

Turn 1 metadata：

```json
{
  "codex_app_session_id": "019e9fb9-c83a-75a0-844b-ed79fe506947",
  "codex_app_source": "vscode",
  "cwd": "/Users/youngcan/claude-tap"
}
```

headers：

```json
{
  "x-codex-app-session-id": "019e9fb9-c83a-75a0-844b-ed79fe506947",
  "x-codex-version": "0.137.0-alpha.4"
}
```

这些字段回答三个问题：

1. 这是哪个 Codex App session？
2. 请求来自哪个 App surface？
3. 模型当时在哪个 workspace 干活？

对 wiki 很有用：写机制文章时先把 session/source/cwd 讲清楚，读者就知道证据来自哪条线。

---

## 5. permissions 如何影响工具调用

developer context 里会出现类似：

```text
Filesystem sandboxing defines which files can be read or written.
sandbox_mode is danger-full-access.
Network access is enabled.
Approval policy is currently never.
Do not provide sandbox_permissions for any reason...
```

这会直接影响工具调用参数。

例如当前环境禁止提供 `sandbox_permissions`，模型后续调用 shell 时就不应该带这个字段。

读 trace 时可以这样检查：

```text
developer message 里有什么权限规则
  ↓
function_call arguments 是否遵守
  ↓
工具结果是否报权限/审批错误
```

---

## 6. repo rules 如何进入上下文

本主 trace 的任务在 `/Users/youngcan/claude-tap`。

Turn 1 input 里有 AGENTS.md instructions，里面包含：

| 规则 | 影响 |
|------|------|
| docs 公共/内部边界 | wiki/docs 改动要注意位置 |
| commit 前 gate | 代码改动要跑 ruff/pytest |
| UI evidence | UI 改动要截图 |
| 不留下本地改动 | 需要 commit/push |
| PR workflow | 需要 gh pr create |

所以后续 agent loop 里出现：

```text
git status
git remote
rg pre-work / pre-PR
read standards
run tests
create PR
```

这些都不是偶然，是 repo rules 进入 `input[]` 后产生的运行时行为。

---

## 7. 和 Claude Code system prompt 的差异

| 维度 | Claude Code | Codex App |
|------|-------------|-----------|
| 基础规则字段 | top-level `system[]` | `request.body.instructions` |
| 动态上下文 | `messages[]` / system-reminder | typed `input[]` |
| repo 文件注入 | CLAUDE.md / system-reminder 等 | AGENTS.md 作为 user/developer context |
| 工具定义 | `tools[]` | `tools[]` |
| 工具调用 | `tool_use` content block | `function_call` output item |
| reasoning | thinking block | `reasoning` item，常见 encrypted content |

最重要的一点：

```text
Codex App 的 instructions 不等于 Claude Code 的 system[]。
viewer 可以统一显示成 System Prompt，但 raw shape 不同。
```

---

## 8. Skills / Memory 读法

现代 Codex App developer context 里可能包含 Skills、Plugins、Memory 等大段运行时说明。

读这类内容时不要混成一坨“系统提示词”。建议分开：

| 类型 | 怎么判断 |
|------|----------|
| base instructions | `request.body.instructions` |
| skill list | developer message 中的 `<skills_instructions>` 或类似块 |
| memory policy | developer message 中的 Memory section |
| repo rules | AGENTS.md 注入内容 |
| user demand | 用户真正输入的 `role=user` message |

如果某个 trace 的 instructions 没有 Skills / Memory，不要反向套用另一个版本的 Codex App。

版本差异要看：

```text
x-codex-version
codex_app_source
timestamp
```

---

## 9. 读 rules 层的顺序

直接按这个顺序：

1. 看 `request.body.instructions`，确认基础 agent 规则。
2. 看 `input[]` 里第一批 developer message。
3. 看 user role 里哪些是 workspace 注入，哪些是用户原话。
4. 看 `metadata.cwd`。
5. 看 `headers.x-codex-version`。
6. 再回头解释模型为什么调用某些工具。

一句话：

```text
Codex App 的行为不是由用户消息单独决定的。
instructions + developer context + workspace rules + metadata 一起决定 agent 怎么行动。
```

---

## 上一篇 / 下一篇

上一篇：[（五）Tools 与 App 动态能力](Codex-App-Context-5)

下一篇：[（七）Task、线程与后台能力](Codex-App-Context-7)

回到 [系列索引](Codex-App-Context-Index)。
