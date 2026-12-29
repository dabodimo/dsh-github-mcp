# GitHub MCP

通过本地 stdio 进程运行官方 GitHub MCP Server，为 DSH 提供仓库、议题、拉取请求等 GitHub 工具。

## 认证

使用官方 GitHub MCP Server 2.4.2 的本地 stdio 进程（`github-mcp-server.exe stdio`）。首次调用需要认证的工具时，服务会在浏览器里发起 GitHub OAuth 登录；令牌只保留在该服务进程的内存中，不写入磁盘。服务重启后需要重新授权。

## 验证

插件启用后状态为「运行中」，新会话里会出现 `mcp__github__*` 工具。
