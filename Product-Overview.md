# 项目产品介绍：透视 Agent 运行时的“照相机”

`claude-tap` 的定位是 **AI Coding Agent 运行时的本地可观测性工具**。它本身不是一个新的 Agent，也不替代任何现有 CLI，而是扮演“照相机”——在本地拦截并记录 Agent 与大模型交互的微观细节，再呈现为可分析的可视化面板。

---

## 痛点：当 Agent 行为失控时

### 场景一：“鬼打墙”死循环

终端只看到命令反复失败。你不知道：模型有没有看见报错？下一轮 Prompt 有没有把错误栈喂回去？

### 场景二：Token 暴涨

改一行单测却烧掉大量 Token。你想确认：是 System Prompt 太大、工具结果未截断，还是 git 历史被整包塞进上下文？

### 场景三：推理走偏

Agent 咬死错误方向。你想核对：关键证据是否还在窗口里，还是被噪音日志冲掉了？

---

## 核心价值：线级可见性

普通 TUI 展示**结果**；`claude-tap` 展示**因果**：

- **系统设定还原**：实时 System Prompt
- **完整上下文追踪**：messages / tool results / 压缩与截断痕迹
- **工具曝光**：当前轮暴露给模型的 Tool Schema
- **流式响应解析**：SSE / WebSocket 重组后的 text、thinking、tool_use
- **相邻轮 Diff**：看上下文如何熵增
- **Token 审计**：统一 `input` / `output` / `cache_read` / `cache_creation`

---

## 功能矩阵

| 功能模块 | 说明 | 业务价值 |
| :--- | :--- | :--- |
| 本地双模代理 | Reverse（改 Base URL）与 Forward（HTTPS_PROXY + MITM） | 覆盖单端点与多端点拓扑 |
| 本地 Transcript 监听 | 轮询 Cursor `agent-transcripts` JSONL，一条对话一个 session | 覆盖不走代理的 Cursor CLI / IDE |
| Global Monitor | 改写 Claude/Codex 用户配置，让后续会话自动进代理 | 不必每次包一层启动命令 |
| 流式重组 | SSEReassembler + WebSocket relay（含 Responses API） | 还原可分析的完整回合 |
| Live Dashboard | 本地 SSE 推送（默认端口 19527） | 边跑边看 |
| 结构化 Diff | 跨 Turn 比较 System / Messages / Tools / Response | 定位上下文漂移 |
| Schema 归一化 | Anthropic / OpenAI / Gemini / Bedrock 等映射到统一概念 | 降低跨客户端学习成本 |
| Compact 导出 | 默认 `.ctap` bundle；亦可 HTML / Markdown / prompt-md | 便于归档与二次分析 |

---

## 产品边界与安全规范

- **不托管、不云化**：主存储是本机 SQLite（默认 `~/.local/share/claude-tap/traces.sqlite3`，可用 `CLOUDTAP_DB` 覆盖）。导出的 HTML / compact / JSONL / log 也只写本地。没有云端上传逻辑。旧版工作目录 `.traces/` 仅作 legacy 导入。
- **脱敏不包揽一切**：
  - 代理层：常见鉴权 Header（如 `Authorization`、`x-api-key`）前缀保留或掩码
  - Dashboard 层：递归脱敏 key 名像 `*token` / `*secret` / `*password` 的字段，并处理 URL query
  - 仍请勿把密钥写进 Prompt 或终端输出——语义级密钥我们识别不了
- **默认透传，兼容时最小改写**（重要更正）：
  - 正常路径：不改模型语义，原样转发请求/响应流
  - 例外：上游兼容补丁（如 DeepSeek `user_id`、Bedrock gateway 字段裁剪）、Codex reverse 关闭 WebSocket、Hermes `gateway start`→`run`、capture-only 合成假响应、Global Monitor 改配置文件等
  - 这些改写是为了“抓得到 / 跑得通”，会在机制文档里点名；**不要理解成“绝对零干涉”**
