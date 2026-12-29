# GitHub MCP for DeepSeek Harness

一个面向 [DeepSeek Harness (DSH)](https://github.com/deepseek-ai) 的配置型插件包：通过 **官方 GitHub MCP Server** 的本地 `stdio` 进程，把 GitHub 的仓库、议题、拉取请求等工具提供给 DSH 助手。

> 这是一个只包含配置的 DSH bundle，不需要构建，也没有额外运行时依赖；MCP 客户端由 DSH 0.3.0-rc.5 内置提供。

## 功能

- 使用 `@deepseek-ai/dsh-mcp-client` 连接 GitHub 官方 MCP Server。
- 工具以 `mcp__github__*` 命名注册给模型，例如 `mcp__github__get_me`、`mcp__github__search_repositories`。
- 通过官方二进制的 **GitHub OAuth 浏览器登录**授权，不需要在配置中保存 PAT。
- 提供中文/英文插件名称与描述、图标及详情页（`locale/`、`docs/`、`icon.svg`）。

## 环境要求

- 已在 **Windows x64 + DSH Desktop 0.3.0-rc.5 + GitHub MCP Server 2.4.2** 验证。
- 其他平台请下载对应平台的官方二进制，并确保配置文件里的 `command` 指向它。
- 本仓库不包含 GitHub MCP Server 可执行文件；请从 [github/github-mcp-server Releases](https://github.com/github/github-mcp-server/releases) 下载官方版本。

## 安装

1. 下载并解压官方 GitHub MCP Server，例如 Windows x64 的 `github-mcp-server_Windows_x86_64.zip`，并校验官方 `checksums.txt`。
2. 获取本仓库：
   ```sh
   git clone https://github.com/dabodimo/dsh-github-mcp.git
   ```
3. 编辑 [`cordis.patch.yml`](cordis.patch.yml)，把 `config.command` 改成你的 `github-mcp-server.exe`（或其他平台二进制）的绝对路径：
   ```yaml
   config:
     serverName: github
     transport: stdio
     command: 'C:/path/to/github-mcp-server'
     args: ['stdio']
     startupTimeoutMs: 180000
     toolCallTimeoutMs: 600000
     failOnStartupError: true
   ```
   > 仓库内默认的 `command` 指向作者本机路径；其他机器必须替换，或者把 `github-mcp-server` 加入 PATH 后直接写 `github-mcp-server`。
4. 打开 DSH Desktop → **插件** → **添加插件** → **安装第三方插件**，输入本仓库所在的本地目录并点击安装，然后在安装结果里点击 **立即启用**。
   - 也可以将仓库打成 `.tgz` 后安装，或在 DSH 中通过支持的方式安装本地 bundle。
5. 新建一个会话，发送：
   ```text
   请调用 GitHub MCP 的 get_me 工具，告诉我当前登录的 GitHub 用户名。
   ```
6. 第一次调用 GitHub 工具时，官方服务会打开浏览器发起 GitHub OAuth 授权；登录 GitHub 并点击 **Authorize / 授权**。
7. 回到 DSH，确认返回了你的 GitHub 用户名，并且插件详情中 MCP 客户端状态为「运行中」。

## 认证与安全

- 授权由官方 `github-mcp-server` 内置的 GitHub OAuth 应用完成。访问令牌只保存在该服务进程的内存中，不写入本仓库配置。
- 由于令牌仅在内存中，DSH 重启或插件重启后需要重新在浏览器中授权一次。
- 默认使用官方服务的默认工具集（`context, copilot, issues, pull_requests, repos, users`）。如果只需要只读能力，可在 `args` 中追加 `'--read-only'`，或通过 `'--toolsets'`、`'--exclude-tools'` 限制工具范围，例如：
  ```yaml
  args: ['stdio', '--read-only']
  ```
- 请只从官方 Releases 下载可执行文件，并自行校验 SHA-256。

## 工作原理

```yaml
# cordis.patch.yml（节选）
- insert:
    - id: github-mcp
      name: '@deepseek-ai/dsh-mcp-client'
      inject: [credentials]
      config:
        serverName: github
        transport: stdio
        command: 'C:/Users/Dabodimo/.dsh/tools/github-mcp-server/extracted/github-mcp-server.exe'
        args: ['stdio']
        startupTimeoutMs: 180000
        toolCallTimeoutMs: 600000
        failOnStartupError: true
```

`startupTimeoutMs` 为首次启动留出较长时间；`toolCallTimeoutMs` 让第一次触发浏览器 OAuth 授权的工具调用不会因默认的 60 秒限制而过早超时。

## 目录结构

```text
dsh-github-mcp/
├── cordis.patch.yml     # 插入 dsh-mcp-client 并连接 github stdio server
├── package.json         # DSH bundle 清单（配置型 bundle）
├── locale/              # 插件名称、描述（zh / en）
├── docs/                # 插件详情页与预览图
├── icon.svg
├── LICENSE
└── README.md
```

## 常见问题

- **插件显示「异常」并提示 `initial connection or tool synchronization failed`**：先确认 `command` 路径存在且二进制可执行，然后关闭再打开插件开关以重新加载。
- **浏览器没有弹出授权页**：确认已在新会话里真正调用了 GitHub 工具；只登录 GitHub 网站不会建立 MCP 授权。
- **服务重启后工具要求重新授权**：这是官方本地 OAuth 令牌只驻留内存的预期行为，重新在浏览器点一次授权即可。
- **想使用远程托管版 GitHub MCP Server**：DSH 也支持 `transport: streamable-http` + `https://api.githubcopilot.com/mcp/` + GitHub PAT 凭据，可参考 DSH 的 `dsh-mcp-client` 文档，本仓库不包含该配置。

## 许可证

MIT，详见 [LICENSE](LICENSE)。
