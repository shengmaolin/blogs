# Cursor MCP 实战：以 GitHub 为例打通所有 MCP

以 GitHub 为实例，说明如何在 Cursor 里接入 MCP；文中的配置位置、接入方式与鉴权套路，**适用于所有 MCP**。

## 一、MCP 是什么

MCP（Model Context Protocol）让 Agent 通过标准化协议调用外部工具与数据源。在 Cursor 里，每个 MCP Server 会暴露一组 Tools，对话中可直接调用。

配置入口是 `mcp.json`。

## 二、通用配置（所有 MCP 通用）

### 1. 配置位置

| 范围 | 路径 | 说明 |
|:-----|:-----|:-----|
| 全局 | `~/.cursor/mcp.json` | 对本机所有项目生效 |
| 项目 | `.cursor/mcp.json` | 仅当前仓库；可提交给团队共享（勿提交真实密钥） |

两者会合并；同名 Server 时，**项目配置优先**。

### 2. 接入方式

本地进程用 `command`（stdio）；

**本地（CLI / Node / Python）：**

```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "mcp-server"],
      "env": {
        "API_KEY": "YOUR_TOKEN"
      }
    }
  }
}
```

远程服务用 `url`（HTTP / SSE）。

**远程：**

```json
{
  "mcpServers": {
    "server-name": {
      "url": "https://mcp.example.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN"
      }
    }
  }
}
```

### 3. 鉴权三套路

| 方式 | 适用场景 | 配置字段 |
|:-----|:---------|:---------|
| 环境变量 | 本地 `command` 进程 | `env` |
| HTTP Header | 远程 `url` + Token / API Key | `headers` |
| 静态 OAuth | 远程服务要求固定 Client ID / redirect | `auth` |

OAuth 示例（部分服务如 Figma、Linear 需要）：

```json
{
  "mcpServers": {
    "oauth-server": {
      "url": "https://api.example.com/mcp",
      "auth": {
        "CLIENT_ID": "your-oauth-client-id",
        "CLIENT_SECRET": "your-client-secret",
        "scopes": ["read", "write"]
      }
    }
  }
}
```

Cursor 桌面端常用 redirect：`http://localhost:8787/callback`；Web / Cloud Agents：`https://www.cursor.com/agents/mcp/oauth/callback`。

### 4. 变量插值（推荐）

用 `${env:XXX}` 引用环境变量，避免把真实密钥写进文件或仓库：

```json
{
  "mcpServers": {
    "github": {
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${env:GITHUB_PERSONAL_ACCESS_TOKEN}"
      }
    }
  }
}
```

### 5. 如何验证

1. 保存 `mcp.json` 后**重启** Cursor（或刷新 MCP）
2. Settings → Tools & Integrations → MCP Tools，确认对应 Server 为绿灯
3. 聊天 / Composer 中查看 Available Tools
4. 用一句只读请求试通（例如「列出我的仓库」）

## 三、实例：GitHub MCP

### 1. 推荐：Hosted 远程 + PAT

官方托管端点：`https://api.githubcopilot.com/mcp/`（需 Cursor 支持 Streamable HTTP，建议较新版本）。

写入全局或项目 `mcp.json`：

```json
{
  "mcpServers": {
    "github": {
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer YOUR_GITHUB_PAT"
      }
    }
  }
}
```

把 `YOUR_GITHUB_PAT` 换成真实 Personal Access Token（或改用上一节的 `${env:...}`）。

### 2. 备选：Cursor Plugin

1. Settings → Plugins，搜索 GitHub 并 Install；或在聊天里执行 `/add-plugin github`
2. 在插件配置中填入 GitHub PAT

插件侧 MCP 形态与 Hosted 一致，鉴权同样是 PAT。

### 3. 可选：Docker 本地

需本机已安装并运行 Docker。用官方镜像 `ghcr.io/github/github-mcp-server`：

**PAT：**

```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e",
        "GITHUB_PERSONAL_ACCESS_TOKEN",
        "ghcr.io/github/github-mcp-server"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "YOUR_GITHUB_PAT"
      }
    }
  }
}
```

**OAuth（浏览器登录，不写 PAT）：**

```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-p",
        "127.0.0.1:8085:8085",
        "-e",
        "GITHUB_OAUTH_CALLBACK_PORT",
        "ghcr.io/github/github-mcp-server"
      ],
      "env": {
        "GITHUB_OAUTH_CALLBACK_PORT": "8085"
      }
    }
  }
}
```

> 旧 npm 包 `@modelcontextprotocol/server-github` 已停用，请用上述官方镜像或 Hosted 端点。

### 4. PAT 权限建议

按需最小化授权。常见能力对应：

- Repositories / Contents：读/写代码与文件
- Issues：列、建、改 Issue
- Pull requests：列、审、管 PR
- Actions：查看工作流（可选）
- Metadata：Fine-grained token 通常必选

优先 Fine-grained、限定仓库；Classic `repo` 权限更大，需更谨慎。

**安全：** 不要把含真实 token 的 `mcp.json` 提交到 Git；泄露后立即在 GitHub Settings 撤销并轮换。

### 5. 验证

重启 Cursor → MCP Tools 绿灯 → 问一句：

> 列出我的 GitHub 仓库

若列表符合账号权限，说明 URL、Header / 环境变量与网络均正常。

## 四、套用到其他 MCP

换 Server 时，模式不变，只改接入点与鉴权字段：

| 类型 | 改什么 | 鉴权 |
|:-----|:-------|:-----|
| GitHub（Hosted） | `url` | `headers` + PAT |
| 多数本地 MCP | `command` / `args` | `env` |
| 需固定 OAuth 的远程服务 | `url` | `auth`（CLIENT_ID 等） |
| 带 API Key 的远程服务 | `url` | `headers` |

记住三点即可覆盖绝大多数 MCP：

1. 写进 `~/.cursor/mcp.json` 或 `.cursor/mcp.json`
2. 本地用 `command`，远程用 `url`
3. 密钥走 `env` / `headers` / `auth`，并用 `${env:...}` 避免入库

## 五、参考链接

- [Cursor MCP 文档](https://cursor.com/docs/mcp)
- [Cursor MCP 帮助：手动安装](https://cursor.com/help/customization/mcp)
- [GitHub MCP 安装（Cursor）](https://github.com/github/github-mcp-server/blob/main/docs/installation-guides/install-cursor.md)
- [GitHub MCP Server 文档](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/customize-copilot/extend-copilot-with-tools-and-context/set-up-the-github-mcp-server)


## 六、FAQ

### 如何获取 GitHub PAT？

1. 打开 [GitHub → Settings → Developer settings → Personal access tokens](https://github.com/settings/tokens)
2. 选择 **Tokens (classic)** 或 **Fine-grained tokens**（推荐后者，可限定仓库与权限）
3. 点击 **Generate new token**，按需勾选 scopes（如 `repo`、`workflow` 等，遵循最小权限）
4. 生成后**立刻复制** token（离开页面后无法再查看明文），填入 `mcp.json` 的 `Authorization: Bearer ...` 或环境变量

![GitHub Get Tokens](./GitHub%20Get%20Tokens.png)

> 上图为 classic token 列表示意。生产环境建议设置过期时间，并避免授予远超 MCP 所需的权限。
