# SkyTower MCP Claw 插件

SkyTower 浏览器自动化平台的 Claw 插件，支持服务地址池。

## 快速开始

### 1. 配置服务地址池

编辑 `skytower.config.json`，填入你的 SkyTower 服务器信息：

```json
{
  "activeServer": "production",
  "servers": {
    "production": {
      "host": "https://your-server.com:9537",
      "apiKey": "your_api_key",
      "mcpUrl": "https://your-server.com:9537/api/v1/mcp/your_api_key/sse"
    }
  }
}
```

### 2. 在 MCP 客户端配置

将 `mcpUrl` 地址填入你的客户端（Claude Desktop / Cursor / Claw / Hermes）：

```json
{
  "mcpServers": {
    "skytower": {
      "url": "https://your-server.com:9537/api/v1/mcp/your_api_key/sse"
    }
  }
}
```

### 3. 切换服务器

修改 `skytower.config.json` 中的 `activeServer` 字段，更新 MCP 配置中的 `url`。

## 文件说明

| 文件 | 说明 |
|------|------|
| `SKILL.md` | Skill 定义（工具列表 + 使用指南） |
| `skytower.config.json` | 服务地址池配置模板 |
| `README.md` | 本文件 |

## 能力

- 21 个固定 MCP 工具（浏览器/系统/规则链）
- N 个 Public API 动态工具（资讯/金融/工具等 25+ 分类）
- 33 个渠道 RPC（19 AI 对话 + 14 社交渠道）
- 1000+ RuleGo 组件工具
