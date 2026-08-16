# 使用 Q&A

## Trace 相关

### Q: Trace 里缺少预期的模型请求？

大概率是部分流量没经过代理。常见原因：

- **用了 reverse proxy，但客户端访问了多个上游。** Reverse proxy 只劫持一个 base URL 环境变量。如果客户端同时访问其他 endpoint（如 OAuth token endpoint、第二 provider），这些请求不会经过本地代理。
- **客户端用了 WebSocket，但你以为只有 HTTP。** 有些客户端（如 Codex OAuth）会 upgrade 到 WebSocket。如果 trace 里只有初始 HTTP 握手，说明 WebSocket 流量可能被漏掉了。管子本身见 [[流式传输入门：SSE 与 WebSocket|SSE-and-WebSocket]]。
- **子进程没继承 proxy 环境变量。** 比如 Hermes `gateway start` 会启动 daemon，daemon 不继承 `HTTPS_PROXY`。

**解法：** 切换到 forward proxy 模式（`--tap-proxy-mode forward`）。Forward proxy 通过 `HTTPS_PROXY` 覆盖更多出站 HTTPS 场景，不依赖单一 base URL；前提是客户端遵循 proxy env 并信任本地 CA。

### Q: Trace 文件在哪里？

主存储是本机 SQLite，默认路径：

```text
~/.local/share/claude-tap/traces.sqlite3
```

可用环境变量覆盖：

- `CLOUDTAP_DB=/path/to/traces.sqlite3`
- 或设置 `XDG_DATA_HOME`，则落在 `$XDG_DATA_HOME/claude-tap/traces.sqlite3`

日常查看用共享 Dashboard（默认 `http://127.0.0.1:19527`）。导出可用：

```bash
claude-tap export --session-id <id>                 # 默认 compact / .ctap
claude-tap export --session-id <id> --format html
```

工作目录下的 `.traces/` 是旧版 JSONL 目录，现仅作 legacy 一次性导入，不再是主写入路径。

### Q: Viewer 里只看到 request context，没有 response？

可能原因：

- 请求只是预检（如 `/models`）或健康检查，没有真正的模型响应。
- 客户端使用 `previous_response_id`（OpenAI Responses API），真实上下文在服务端状态里。
- Provider 返回的格式尚未被 viewer normalization 支持。

## Proxy 模式相关

### Q: 什么时候用 reverse proxy，什么时候用 forward proxy？

| 场景 | 推荐模式 |
| --- | --- |
| 单一 provider + 支持 base URL env | reverse |
| 多 provider 或多 endpoint | forward |
| 没有可靠的 base URL override | forward |
| OAuth / subscription backend | forward |
| Codex App 桌面端 | forward（仅支持 forward） |
| Cursor CLI / IDE | 不走代理：监听本地 `agent-transcripts` |
| 想精确控制路径映射 | reverse |

不确定时优先试 forward。它能覆盖更多多 endpoint 场景，但前提是客户端遵循 proxy env、信任本地 CA，并且真正发起模型请求的进程继承了这些环境变量。Cursor 没有代理模式可切，只用 `--tap-client cursor`。

### Q: Cursor 的 Dashboard 为什么没有账单级 Token？

Cursor 的对话来自本机 `agent-transcripts` JSONL，这份底稿没有 API 的 input / output / cache 用量。viewer 里能看到对话和工具步骤；模型名、上下文占用估计只有本机 Cursor 状态能解析到时才会出现。

### Q: Forward proxy 需要安装证书吗？

Forward 模式下 `claude-tap` 会自动生成本地 CA，并同时注入：

- `NODE_EXTRA_CA_CERTS`
- `SSL_CERT_FILE`
- `REQUESTS_CA_BUNDLE`
- `CODEX_CA_CERTIFICATE`

对 Go + macOS SystemCertPool 客户端（如 Antigravity、Codex App），还会尝试把 CA 写入用户 login keychain（`security add-trusted-cert`，无需 sudo）。若自动信任失败，可手动信任本地 CA。

### Q: Reverse proxy 模式下 agent 报连接错误？

检查：

- `claude-tap` 进程是否正常启动（看终端输出的端口号）。
- 客户端是否真的读了被改写的 base URL 环境变量。
- 如果 target 不是默认值，确认 `--tap-target` 参数指向的上游可达。

## 安全与隐私

### Q: Trace 里会记录我的 API key 吗？

不会明文记录。`Authorization` 和 `x-api-key` 会保留前 12 字符后截断（`sk-proj-xxxx...`），`Cookie`、`Set-Cookie` 和 Qoder/Cosy 运维 header 会完全替换为 `***`。

但请注意：请求 body、工具输出和 prompt 内容**不会**被脱敏。不要把 secret 写在 prompt 或脚本输出里。

### Q: 可以把 trace 分享给别人吗？

HTML viewer 是自包含静态文件，可以直接发给同事。但分享前请检查 trace 里是否包含敏感信息（如文件内容、环境变量值、内部 URL 等），这些不会被自动脱敏。
