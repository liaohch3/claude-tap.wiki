# Claude Code 工作机制（四）：Skills 技能系统

> 本文拆解 Claude Code 中 Skills（技能）系统的完整工作机制——从文件定义到运行时注入到模型调用。
> 数据来源：[claude-tap](https://github.com/liaohch3/claude-tap) 抓取的 JSONL 日志（多项目会话；[WyckoffAgent](https://github.com/YoungCan-Wang/WyckoffTradingAgent) 开发相关样例见 [（五）](Claude-Code-Context-5)、[（八）](Claude-Code-Context-8)）。
>
> **系列目录**：
> - [（一）请求结构全解](Claude-Code-Context-1)
> - [（二）Agent Loop 与运行时机制](Claude-Code-Context-2)
> - [（三）上下文压缩](Claude-Code-Context-3)
> - **（四）Skills 技能系统** ← 本文
> - [（五）Memory 记忆系统](Claude-Code-Context-5)
> - [（六）Task 任务与后台通知](Claude-Code-Context-6)
> - [（七）Plan Mode 与用户确认](Claude-Code-Context-7)
> - [（八）MCP 集成](Claude-Code-Context-8)
> - [（九）Agent 子代理](Claude-Code-Context-9)

---

## 一句话总结

Skill = 一个 Markdown 文件，通过 system-reminder 把"菜单"注入每轮请求，模型读到匹配项后调用 `Skill` tool，客户端再把完整 SKILL.md 内容注入对话——本质是 **prompt 的延迟加载**。

---

## 1. Skill 是什么

Skill 是 Claude Code 的扩展机制，允许用户用一个 Markdown 文件定义一段可复用的指令集（prompt），以 `/skill-name` 斜杠命令的形式触发。

与硬编码在 CLI 二进制中的内置命令（如 `/compact`、`/model`）不同，Skill 完全是 **prompt-driven**——它的"能力"来自注入到对话中的文本，不涉及任何特殊代码路径。

```
┌─────────────────────────────────────────────────────────┐
│                    能力扩展方式对比                        │
├──────────────┬──────────────────┬───────────────────────┤
│              │ 内置命令          │ Skill                 │
├──────────────┼──────────────────┼───────────────────────┤
│ 实现方式      │ TypeScript 代码   │ Markdown 文件         │
│ 触发方式      │ CLI 解析 /xxx    │ Skill tool 调用       │
│ 执行者        │ 客户端直接执行    │ 模型按 prompt 行动    │
│ 用户可创建    │ ✗                │ ✓                     │
│ 需要重启生效  │ 需要升级 CLI      │ 热加载，即改即用       │
└──────────────┴──────────────────┴───────────────────────┘
```

---

## 2. SKILL.md 文件格式

每个 Skill 是一个目录，包含一个 `SKILL.md` 文件：

```
.claude/skills/
└── my-skill/
    └── SKILL.md
```

文件结构：

```markdown
---
name: my-skill
description: 一句话描述，会出现在模型看到的技能列表中
user_invocable: true
---

# My Skill

这里是 Skill 的完整内容。
当 Skill 被触发时，整段 Markdown 会被注入到对话中。
模型会按照这里的指令行事。
```

### Frontmatter 字段

| 字段 | 作用 | 默认值 |
|------|------|--------|
| `name` | 技能名称（即 `/name` 命令） | 目录名 |
| `description` | 描述文本，注入到每轮的 skill 列表中供模型判断是否匹配 | 必填 |
| `user_invocable` | 用户能否手动输入 `/name` 触发 | `false` |
| `disable-model-invocation` | 设为 `true` 则模型无法主动调用（只能用户触发） | `false` |
| `context` | `fork` 时以独立子 agent 执行，不污染主对话 | 内联注入 |
| `agent` | `context: fork` 时使用的子 agent 类型 | — |

---

## 3. 目录扫描与发现

Claude Code 启动时扫描以下路径，合并形成当前会话的可用 skill 列表：

```
优先级从高到低：

1. 企业级（Enterprise managed settings）
2. 个人级：~/.claude/skills/<name>/SKILL.md
3. 项目级：.claude/skills/<name>/SKILL.md（向上递归到仓库根）
4. --add-dir 附加目录中的 .claude/skills/
5. 安装的 Plugin 中的 skills/
6. CC 自带的 bundled skills（安装目录内）
7. 兼容路径：.claude/commands/<name>.md（旧格式）
```

**热加载**：Claude Code 监听 `~/.claude/skills/` 和 `.claude/skills/` 的文件变动，新增/修改/删除 Skill 在当前会话中即时生效，无需重启。

**命名规则**：

- 目录名即命令名：`skills/deploy-prod/SKILL.md` → `/deploy-prod`
- Plugin 技能带命名空间：`plugin-name:skill-name` → `/plugin-name:skill-name`

---

## 4. 运行时机制：从文件到 API 请求

### 4.1 注入 Skill 列表（每轮请求）

每一轮 API 请求，Claude Code 客户端都会在 messages 的**首条 user 消息**头部插入一个 `<system-reminder>` text block，列出所有可用 skill 的名称和描述：

![Skill 列表注入 — user 首条 content block](https://raw.githubusercontent.com/wiki/liaohch3/claude-tap/assets/claude-code-context/claude-code-skill-list-injection.png)

```json
{
  "type": "text",
  "text": "<system-reminder>\nThe following skills are available for use with the Skill tool:\n\n- smart-search: 基于 opencli 命令的智能搜索路由器...\n- code-review: Review the current diff for correctness bugs...\n- verify: Verify that a code change actually does what it's supposed to...\n...\n</system-reminder>"
}
```

从 trace 观察到的数据：

| 指标 | 值 |
|------|-----|
| 注入位置 | 首条 user 消息的 content[0] |
| 注入频率 | 每轮都注入（本次 trace 54/54 轮） |
| 列表内容 | 完全相同（skill 列表在会话中未变化） |
| 文本长度 | 7,590 字符 |
| skill 数量 | 32 个（含 CC 内置 + 项目自定义 + 插件） |
| 每个 skill | `- name: description`（描述截断上限 1,536 字符） |

> **为什么每轮都重复注入？** Skill 列表被缓存在 prompt cache 的固定前缀中（参见[第二章 · Prompt Cache](Claude-Code-Context-2)），实际只收取 `cache_read` 费用，不会重复计算输入 token。

### 4.2 Skill Tool 定义

在 tools 数组中，有一个专门的 `Skill` tool：

```json
{
  "name": "Skill",
  "description": "Execute a skill within the main conversation...",
  "input_schema": {
    "type": "object",
    "properties": {
      "skill": { "type": "string", "description": "The name of a skill from the available-skills list." },
      "args": { "type": "string", "description": "Optional arguments for the skill" }
    },
    "required": ["skill"]
  }
}
```

模型看到的关键约束（写在 tool description 中）：

- **BLOCKING REQUIREMENT**：当 skill 匹配用户请求时，必须先调用 Skill tool 再做其他回复
- 禁止猜测 skill 名称，只能用列表中出现的
- 如果看到 `<command-name>` 标签说明 skill 已加载，不要重复调用

### 4.3 调用与内容注入

Skill 的完整生命周期：

```
用户输入 "/code-review"
         │
         ▼
┌─────────────────────────────────┐
│ 1. 客户端识别为 skill 命令         │
│    (或模型自主判断需要某 skill)     │
├─────────────────────────────────┤
│ 2. 模型输出 tool_use:             │
│    Skill({ "skill": "code-review" })│
├─────────────────────────────────┤
│ 3. 客户端读取 SKILL.md 文件        │
│    执行 shell 预处理（!`cmd`）     │
│    替换变量（$ARGUMENTS 等）       │
├─────────────────────────────────┤
│ 4. 渲染后的完整内容作为            │
│    tool_result 注入对话            │
├─────────────────────────────────┤
│ 5. 模型按 SKILL.md 中的指令行动    │
│    （执行步骤、调用工具等）         │
└─────────────────────────────────┘
```

**变量替换**（在注入前执行）：

| 变量 | 替换为 |
|------|--------|
| `$ARGUMENTS` | 用户传入的全部参数文本 |
| `$ARGUMENTS[0]`, `$1` | 按空格分割的第 N 个参数 |
| `${CLAUDE_SESSION_ID}` | 当前会话 ID |
| `${CLAUDE_EFFORT}` | 当前 effort 设置 |
| `${CLAUDE_SKILL_DIR}` | skill 所在目录的绝对路径 |

**Shell 预处理**：SKILL.md 中 `` !`command` `` 格式的内联命令会被客户端直接执行，输出替换到文本中。这发生在模型看到内容之前。

### 4.4 Compaction 后的重新注入

当上下文压缩触发时，Claude Code 会将最近调用过的 skill 内容重新注入到压缩后的上下文中：

- 每个 skill 最多保留前 5,000 tokens
- 所有重新注入的 skill 总计不超过 25,000 tokens
- 按最近调用时间排序，最近的优先

---

## 5. CC 预置 Skills 一览

从 trace 的 skill 列表中可以区分出两类：Claude Code 自带的**内置 skill** 和用户/项目自定义的 skill。

### 5.1 内置 Skills（CC 安装自带）

这些 skill 随 Claude Code 安装包分发，所有用户都可用：

| Skill 名称 | 触发场景 | 功能 |
|------------|----------|------|
| `init` | `/init` | 为当前项目生成 CLAUDE.md 文件（生成后由 [（一）§4.4.1](Claude-Code-Context-1#441-claudemd-指令claudemd) 的 `# claudeMd` 块 inline 进每轮请求） |
| `code-review` | `/code-review` 或模型判断需要审查代码 | 审查当前 diff 的正确性 bug，支持 effort 级别和 `--comment` 发 PR 评论 |
| `review` | 代码审查 | 通用代码审查 |
| `security-review` | 安全审查 | 专注安全漏洞的代码审查 |
| `verify` | `/verify` 或需要确认改动生效 | 构建并运行应用，验证改动是否如预期工作 |
| `run` | `/run` 或启动应用 | 启动项目应用并观察运行状态 |
| `loop` | `/loop 5m /foo` | 按间隔重复执行 prompt 或命令 |
| `fewer-permission-prompts` | 减少权限弹窗 | 扫描使用记录，自动生成 settings.json 白名单 |
| `claude-api` | 涉及 Claude API/SDK 代码 | 加载 API 参考资料，辅助构建和调试 Claude 应用 |
| `update-config` | 配置 hooks/settings | 操作 settings.json，配置自动化行为和权限 |
| `keybindings-help` | 自定义快捷键 | 修改 `~/.claude/keybindings.json` |
| `find-skills` | "有没有 skill 能..." | 帮用户发现和安装社区 skill |

### 5.2 第三方/插件 Skills（作者自己添加的）

| Skill 名称 | 来源 | 功能 |
|------------|------|------|
| `smart-search` | 用户安装 | 基于 opencli 的智能搜索路由器 |
| `opencli-oneshot` | 用户安装 | 单命令生成 OpenCLI adapter |
| `opencli-explorer` | 用户安装 | 从零探索网站 API 并创建 adapter |
| `opencli-usage` | 用户安装 | 运行已有的 73+ 个 opencli adapter |
| `opencli-operate` | 用户安装 | 用 Chrome 操控网页 |
| `doko` | 用户安装 | 用真实 Chrome 读取任意网页内容 |
| `frontend-design` | 用户安装 | 生成高质量前端 UI 代码 |
| `vercel-react-best-practices` | 用户安装 | React/Next.js 性能优化指南 |

### 5.3 项目级 Skills（.claude/skills/ 中定义）

| Skill 名称 | 功能 |
|------------|------|
| `e2e-test` | 运行 claude-tap E2E 测试 |
| `real-e2e-test` | 真实环境 E2E 测试（pytest + tmux） |
| `codex-e2e-test` | Codex CLI E2E 测试 |
| `pr-preflight` | PR 合并前全面检查 |
| `push-release` | 推送并触发 PyPI 发布 |
| `translate-i18n` | 自动填充缺失的 i18n 翻译 |
| `js-in-html-testing` | HTML 内嵌 JS 的两层测试 |
| `legibility-check` | 校验文档结构和标准一致性 |
| `demo-video` | 从 E2E 运行生成 GIF/MP4 |
| `screenshot-validation` | 截图验证 |
| `playwright-screen-recording` | Playwright 录屏 |

---

## 6. 两种触发路径

### 6.1 用户主动触发

用户在聊天中输入 `/skill-name`，Claude Code 客户端直接识别为 skill 命令。

此时不需要模型"判断"——客户端拦截输入，读取 SKILL.md，将渲染后内容注入为下一轮的 user 消息（带 `<command-name>` 标签），模型直接按指令执行。

### 6.2 模型自主触发

模型在处理用户请求时，参考 system-reminder 中的 skill 列表，判断某个 skill 匹配当前任务，输出：

```json
{ "type": "tool_use", "name": "Skill", "input": { "skill": "code-review", "args": "--comment" } }
```

客户端收到后：
1. 查找对应 SKILL.md 文件
2. 执行 shell 预处理和变量替换
3. 将内容作为 `tool_result` 返回
4. 模型在下一个 thinking block 中消化 skill 内容，然后按指令执行

> **关键区别**：用户触发时 skill 内容在同一轮生效（注入到 user 消息）；模型触发时需要一个额外的 tool_use → tool_result 往返。

---

## 7. 设计洞察

### 为什么 Skill 不放在 System Prompt 里？

System Prompt 在会话开始时就固定了，而且体积有限。Skill 内容可能很长（一个 SKILL.md 可达数千字），如果把所有 skill 的完整内容都放在 system prompt 中，会：

1. 浪费 token——大部分 skill 在一次会话中永远不会被触发
2. 挤占有效上下文

所以 Claude Code 选择了**延迟加载**：system-reminder 里只放"菜单"（名称 + 一句话描述），真正的"食材"在点单后才送上来。

### 为什么每轮都重复注入列表？

Prompt cache 使得重复注入几乎零成本。只要 skill 列表文本不变，它就一直在缓存前缀中，只产生 `cache_read` token 费用（比 input token 便宜 10 倍）。

### Skill vs MCP Server vs Hooks

```
┌──────────┬───────────────┬────────────────┬──────────────┐
│          │ Skill         │ MCP Server     │ Hook         │
├──────────┼───────────────┼────────────────┼──────────────┤
│ 本质      │ 注入的 prompt │ 额外的 tool    │ 客户端脚本   │
│ 执行者    │ 模型         │ 模型调用→服务端│ 客户端自动   │
│ 触发      │ 用户/模型    │ 模型 tool_use  │ 事件驱动     │
│ 能力边界  │ 模型能做的事  │ 服务端能做的事 │ shell 能做的 │
│ 上手门槛  │ 写 Markdown  │ 写服务端代码   │ 写 shell     │
│ 适用场景  │ 工作流/指令集 │ 外部数据/能力  │ 自动化触发器 │
└──────────┴───────────────┴────────────────┴──────────────┘
```

---

## 8. 实例：一个 Skill 从定义到执行的完整 trace

以本项目的 `e2e-test` skill 为例：

**文件定义**（`.claude/skills/e2e-test/SKILL.md`）：

```markdown
---
name: e2e-test
description: Run claude-tap end-to-end tests with pytest
user_invocable: true
---

# claude-tap E2E Test

Run this skill after modifying core logic...

## Steps

1. Run the full test suite:
   uv run pytest tests/test_e2e.py -v --timeout=120

2. Read the output...
3. If tests fail, check: ...
```

**运行时呈现**：

1. **每轮注入的 skill 列表中**（7,590 字符文本的一行）：
   ```
   - e2e-test: Run claude-tap end-to-end tests with pytest
   ```

2. **用户输入 `/e2e-test` 后**，完整 SKILL.md 内容（不含 frontmatter）注入为 user 消息

3. **模型行为**：读取 SKILL.md 中的 steps，依次调用 Bash tool 执行 pytest 命令

---

## 9. 可观测事实 vs 推断

| 结论 | 可信度 |
|------|--------|
| Skill 列表每轮注入 user 首条 content block | ✅ trace_231138 54/54 轮 |
| 列表长度 7,590 字符、32 个 skill | ✅ |
| `Skill` tool 在 tools 数组中定义 | ✅ |
| 模型从未主动调用 `Skill` tool | ✅ 全部 trace 无实例 |
| Skill 列表走 Prompt Cache（cache_read） | ✅ 固定前缀 |
| SKILL.md 遵循 agentskills.io 格式 | ✅ 文件内容可验证 |
| `Skill` tool 调用后的 tool_result 格式 | ❓ 无调用实例 |

---

## 附：开放标准

Claude Code 的 Skill 格式遵循 [agentskills.io](https://agentskills.io) 开放标准，其他 AI 编码工具（如 Cursor）也在采纳相同格式。这意味着一个 SKILL.md 文件可以在多个 agent 工具间复用。

MCP 在 trace 中的形态见 [（八）MCP 集成](Claude-Code-Context-8)。

---

## 上一篇 / 下一篇 / 系列索引

- [（三）上下文压缩](Claude-Code-Context-3)
- [（五）Memory 记忆系统](Claude-Code-Context-5)
- [系列索引](Claude-Code-Context-Index)
