# Claude Code 发了什么给模型？

> **这篇文档是什么**：用 claude-tap 抓到的**真实 JSON**，带你看 Claude Code 每一轮 API 到底发了什么、回了什么。  
> **不需要**先懂 Anthropic API；跟着走读即可。  
> **证据文件**都在本 wiki 仓库的 [`assets/claude-code-context/`](assets/claude-code-context/) 目录，可点开对照。

前置阅读：[[观察机制详解|How-Claude-Code-Is-Observed]] · [[如何阅读一份 Trace|Reading-Traces]]

---

## 先建立直觉：你在终端里说一句话，背后发生了什么

```
你在终端输入
    │
    ▼
Claude Code 组装 request（system + 全部历史 messages + 26 个 tools）
    │
    ▼
POST /v1/messages  ──►  模型返回 response
    │
    ├─ stop_reason = tool_use  → 本地跑 Bash/Read… → 结果写回 messages → 再 POST（不等你）
    └─ stop_reason = end_turn    → 把文字显示给你 → 等你下一句
```

claude-tap 把每次 POST 记成 **jsonl 里的一行**。一行就是一轮 API。

---

## 本文用的三份真实样本

下面所有截图和 JSON 都来自这三份 trace（claude-tap 本地 `.traces/` 目录）。

| 文件 | 你在干什么 | 为什么拿它当例子 |
| --- | --- | --- |
| [`trace_231138.jsonl`](https://github.com/liaohch3/claude-tap) | TntCloud 节点超时，后来卸载、排查代理 | 有截图输入、连续 Bash、cache、tool 链 |
| [`trace_030150.jsonl`](https://github.com/liaohch3/claude-tap) | `/resume` 恢复上面的会话，重启后仍超时 | 看 resume 后 95 条历史怎么一次性塞回 request |
| `trace_205814.jsonl` | 用 Claude Code 读 claude-tap 源码、写 wiki | 长会话 + Read/Write；本文不展开，结构与前两份相同 |

**读法**：正文讲通用规则 → 灰色「📎 证据」框贴 JSON 或截图 → 完整文件见 `assets/claude-code-context/`。

---

## 第 1 步：打开 jsonl，认识「一行」

jsonl = 每行一个 JSON 对象。顶层结构始终类似：

📎 **证据**：[`jsonl-line-turn3-skeleton.json`](assets/claude-code-context/jsonl-line-turn3-skeleton.json)（从 `trace_231138` Turn 3 抽出，去掉 26 个 tools 和 27KB system 正文）

```json
{
  "turn": 3,
  "timestamp": "2026-05-23T15:25:29.869958+00:00",
  "request": {
    "method": "POST",
    "path": "/v1/messages?beta=true",
    "body": {
      "model": "aws.claude-opus-4.6",
      "system": "[3 个 block，约 27KB，见第 2 步]",
      "messages": "[见第 3 步]",
      "tools": "[26 个，每轮全量发送]",
      "stream": true
    }
  },
  "response": {
    "status": 200,
    "body": {
      "stop_reason": "tool_use",
      "usage": {
        "input_tokens": 5298,
        "output_tokens": 357,
        "cache_read_input_tokens": 20068,
        "cache_creation_input_tokens": 6190
      },
      "content": [ "..." ]
    }
  }
}
```

**四个你要会看的字段**：

| 字段 | 含义 |
| --- | --- |
| `turn` | Claude Code 内部的 API 序号（含失败请求，所以可能跳号） |
| `request.body.messages` | 模型本轮看到的**全部**对话历史 |
| `response.body.stop_reason` | `tool_use` = 还要自动跑工具；`end_turn` = 这轮结束，等你输入 |
| `response.body.usage` | 计费用 token；cache 读写在 `cache_read_*` / `cache_creation_*` |

### 在 viewer 里长什么样

用 claude-tap 打开 jsonl 会生成 HTML viewer。左侧是 turn 列表，右侧是 System / Messages / Response：

![claude-tap viewer 总览：左侧 Turn 列表，右侧 System Prompt 与 Messages](assets/claude-code-context/01-viewer-overview.png)

---

## 第 2 步：System Prompt — 几乎不变的三层「开机设定」

每一轮 request 都带着同一份 system，分 3 个 block：

| Block | 内容 | 是否参与 cache |
| --- | --- | --- |
| `[0]` | `x-anthropic-billing-header: cc_version=…; cc_entrypoint=cli` | 否 |
| `[1]` | `You are Claude Code, Anthropic's official CLI for Claude.` | 是（`cache_control: ephemeral`） |
| `[2]` | 约 27KB 行为规则（安全、工具、Git、风格…） | 是 |

📎 **证据**：viewer 截图里 System Prompt 展开（Block [1] 开头可见）

![Turn 3：System Prompt 展开，可见 billing header 与 Claude Code 角色声明](assets/claude-code-context/02-viewer-turn3-tool-use.png)

**要点**：同一会话里 system **通常不变**；变的是 `messages`。

---

## 第 3 步：Messages — 你的原话藏在哪里

`messages` 是一个数组，按时间排列。`role` 只有两种：`user` / `assistant`。

### 3.1 首条 user message：不全是你说的话

Claude Code 把 Skills、CLAUDE.md 等塞进 **`<system-reminder>`**，放在**第一条 user message 的前几个 text block** 里。你真正输入的文字往往在最后一个 block。

📎 **证据**：`trace_231138` Turn 3 的 3 条 messages（[`messages-turn3-chain.json`](assets/claude-code-context/messages-turn3-chain.json)）

```json
[
  {
    "role": "user",
    "content": [
      { "type": "text", "text": "<system-reminder>\nThe following skills are available..." },
      { "type": "text", "text": "<system-reminder>\nAs you answer the user's questions..." },
      { "type": "text", "text": "[Image #1] 我本地的tntcloude的节点都是超时为什么呢？..." },
      { "type": "text", "text": "[Image: source: .../image-cache/79e04e11-.../1.png]" }
    ]
  },
  {
    "role": "assistant",
    "content": [
      { "type": "text", "text": "这不是代码相关的问题，但我可以帮你排查一下..." }
    ]
  },
  {
    "role": "user",
    "content": [
      { "type": "text", "text": "你把它卸载了吧 所有配置都要卸载" }
    ]
  }
]
```

读法：

1. 前两个 block → **系统注入**，不是你在终端打的字  
2. 带 `[Image #1]` 的 block → 你的问题 + 截图  
3. 最后一条 user → **本轮新指令**（「全部卸载」）

### 3.2 工具跑完后：messages 怎么变长

模型如果调了工具，下一轮 request 会 **+2 条**：

```
assistant:  { text + tool_use }
user:       { tool_result }
```

你在终端仍是一句话，jsonl 里可能已有 Turn 3、4、5 三个 API。

---

## 第 4 步：Response — 模型回了什么

`response.body.content` 是 block 数组，常见三种：

| type | 会写进下一轮 messages 吗 | 例子 |
| --- | --- | --- |
| `thinking` | **否** | 内部推理，viewer 能看到，下轮不带 |
| `text` | 是 | 「我来查找并卸载 TntCloud…」 |
| `tool_use` | 是 | `name: Bash`, `command: find /Applications …` |

📎 **证据**：Turn 3 真实 response（[`jsonl-line-turn3-skeleton.json`](assets/claude-code-context/jsonl-line-turn3-skeleton.json) 下半部分）

```json
"stop_reason": "tool_use",
"content": [
  { "type": "thinking", "thinking": "The user wants me to uninstall TntCloud..." },
  { "type": "text", "text": "我来查找并卸载 TntCloud 及其所有配置文件。" },
  {
    "type": "tool_use",
    "name": "Bash",
    "input": {
      "command": "find /Applications -maxdepth 1 -iname \"*tnt*\" ...",
      "description": "Search for TntCloud app and config files"
    }
  },
  {
    "type": "tool_use",
    "name": "Bash",
    "input": {
      "command": "mdfind \"kMDItemDisplayName == '*tnt*'c\" ...",
      "description": "Use Spotlight to find TntCloud related files"
    }
  }
]
```

因为 `stop_reason` 是 **`tool_use`**，Claude Code **不会停**，会去跑这两个 Bash，把输出作为 `tool_result` 追加到 messages，然后立刻发 Turn 4。

### 4.1 什么时候停下来？

Turn 5 跑完工具后，模型只回复文字、不再调工具：

📎 **证据**：Turn 5 response（[`excerpt-B-turn5.json`](assets/claude-code-context/excerpt-B-turn5.json)）

```json
"stop_reason": "end_turn",
"content": [
  {
    "type": "text",
    "text": "应用没在运行。以下是我找到的所有 TntCloud 相关文件，准备删除：\n\n- `/Applications/TnTCloud机场.app` — 应用本体\n- `~/Library/Application Support/net.tntclient.app/` — 配置数据\n..."
  }
]
```

`end_turn` → 终端显示这段话 → **等你确认或下一条指令**。

![Turn 5：stop_reason=end_turn，Input 仅 1 token，Cache Read 20,068](assets/claude-code-context/03-viewer-turn5-end-turn.png)

---

## 第 5 步：Prompt Cache — 为什么 Input 可以是 1

`usage` 里四个数要一起看：

```json
"usage": {
  "input_tokens": 1,
  "output_tokens": 145,
  "cache_read_input_tokens": 20068,
  "cache_creation_input_tokens": 12739
}
```

| 字段 | 含义 |
| --- | --- |
| `input_tokens` | **没命中 cache** 的新增 input（所以可以是 1） |
| `cache_read_input_tokens` | 从 cache **读**的前缀 token |
| `cache_creation_input_tokens` | 本轮 **写入** cache 的前缀 token |

**谁决定 cache？** Claude Code 在 request 里标 `cache_control: { "type": "ephemeral" }`（通常在 system block [1][2] 和对话末尾 block）。**模型不知道 cache 存在**。

Turn 5 viewer 顶栏：`Input 1 · Cache Read 20,068 · Cache Create 12,739` —— 绝大部分上下文走 cache，只有末尾增量按全价算。

---

## 第 6 步：`/resume` — 旧对话怎么回来

`/resume` 不是翻聊天记录，而是把**本地保存的完整 transcript** 重新打进 `messages`，然后继续调 API。

📎 **证据**：`trace_030150` resume 后 Turn 1（[`excerpt-C-turn1.json`](assets/claude-code-context/excerpt-C-turn1.json)）

```json
"messages_count": 95,
"messages_last": {
  "role": "user",
  "content": [
    { "type": "text", "text": "<system-reminder>\nThe following skills are available..." },
    { "type": "text", "text": "我重启电脑了 咋还不行呢 也没开tun模式" }
  ]
},
"stop_reason": "tool_use",
"content_preview": [
  { "type": "text", "text": "重启后还不行，让我重新排查。" },
  { "type": "tool_use", "name": "Bash", "input": { "command": "ifconfig | grep -A 3 \"utun\"" } },
  { "type": "tool_use", "name": "Bash", "input": { "command": "netstat -rn | grep \"utun\" | head -20" } }
]
```

说明：

1. **95 条 messages** = 卸载、重装、截图等**整段历史**都在，不是摘要  
2. 这份样本 **没有 RECAP**（「The user stepped away…」）；你直接说话也会触发 API  
3. 任务没结束 → 首轮就是 **`tool_use`**，不是先 `end_turn` 聊天  
4. `cache_read: 20068` → resume 后 **仍可能命中** 部分 cache，不是从零计费

---

## 第 7 步：jsonl 缺 turn — 不是 viewer 丢了，是 upstream 失败了

jsonl **只记成功的 API**。失败时 turn 计数器仍涨，但 jsonl 没有那一行。

📎 **证据**：`trace_030150.log`（[`log-dns-gap.txt`](assets/claude-code-context/log-dns-gap.txt)）

```
03:05:24 [Turn 3] ← 200 stream done (9106ms, in=43007 out=172 ...)
03:05:29 [Turn 4] upstream error ... Cannot connect to host aigc.sankuai.com:443 ... nodename nor servname provided
03:05:29 [Turn 5] upstream error ... (同上)
03:05:30 [Turn 6] upstream error ... (同上)
03:05:41 [Turn 7] ← 200 stream done ...
```

jsonl 里 Turn 3 后面直接是 Turn 7。**排查顺序**：先看 `.log` 错误 → 再看最后一个成功 turn 在干什么。

---

## 附录 A：和 Claude Code 终端的对应关系

| 你在终端看到的 | jsonl 里对应什么 |
| --- | --- |
| 你输入一句话 | 新的 `user` message（可能带 `<system-reminder>`） |
| Claude 回复文字 | `assistant` + `text` block |
| Claude 跑命令 / 读文件 | `tool_use` → 下轮 `tool_result` |
| 命令跑完自动继续 | 多个 turn，`stop_reason: tool_use` 链 |
| 回复后光标等你 | `stop_reason: end_turn` |
| `/resume` 后继续聊 | 新 jsonl 文件 Turn 1 就有几十/上百条 messages |

---

## 附录 B：证据文件清单

| 文件 | 内容 |
| --- | --- |
| [`jsonl-line-turn3-skeleton.json`](assets/claude-code-context/jsonl-line-turn3-skeleton.json) | 一行 jsonl 的骨架 + Turn 3 response |
| [`messages-turn3-chain.json`](assets/claude-code-context/messages-turn3-chain.json) | Turn 3 的 3 条 messages 全文 |
| [`excerpt-B-turn5.json`](assets/claude-code-context/excerpt-B-turn5.json) | Turn 5：`end_turn` + cache usage |
| [`excerpt-C-turn1.json`](assets/claude-code-context/excerpt-C-turn1.json) | resume 后 Turn 1：95 messages + tool_use |
| [`log-dns-gap.txt`](assets/claude-code-context/log-dns-gap.txt) | Turn 4–6 DNS 失败 |
| `01-viewer-overview.png` | viewer 总览 |
| `02-viewer-turn3-tool-use.png` | Turn 3 system + messages |
| `03-viewer-turn5-end-turn.png` | Turn 5 token / cache |

---

## 附录 C：自己复现 viewer 截图

```bash
# 从 jsonl 生成 HTML（示例：取 trace 里 Turn 3 和 5）
claude-tap dashboard   # 或直接用 viewer 模块
# 打开生成的 .html，即可看到与本文相同的 System / Messages / Token Usage 面板
```

更完整的抓包流程见 [[观察机制详解|How-Claude-Code-Is-Observed]]。
