---
name: skytower-browser-automation
description: |
  SkyTower 浏览器自动化 MCP 工具。连接后可控制浏览器会话、调用 19 个 AI 对话平台、
  操作 14 个社交渠道、调用 Public API（25+ 分类）、执行 RPA 脚本。
  支持多服务地址池配置，可在多个 SkyTower 实例间切换。
metadata:
  env:
    SKYTOWER_API_KEY:
      description: "SkyTower API 密钥（在系统设置中获取）"
      required: true
    SKYTOWER_HOST:
      description: "SkyTower 服务地址（默认使用服务池中的第一个）"
      required: false
      default: "http://localhost:9537"
---

# SkyTower 浏览器自动化 MCP 工具

> 连接 SkyTower 平台，获得浏览器控制 + AI 对话 + 社交渠道 + Public API 全部能力。

## 安装与配置

### 方式一：单服务器配置

```json
{
  "mcpServers": {
    "skytower": {
      "url": "${SKYTOWER_HOST}/api/v1/mcp/${SKYTOWER_API_KEY}/sse"
    }
  }
}
```

### 方式二：多服务器并行（服务地址池）

多个 SkyTower 实例同时注册为独立 MCP Server，AI Agent 可**同时调用所有服务器**的工具：

```json
{
  "mcpServers": {
    "sky-prod": {
      "url": "https://prod.example.com:9537/api/v1/mcp/prod_api_key/sse"
    },
    "sky-crawler": {
      "url": "https://crawler.example.com:9537/api/v1/mcp/crawler_api_key/sse"
    },
    "sky-local": {
      "url": "http://localhost:9537/api/v1/mcp/local_api_key/sse"
    }
  }
}
```

**使用场景举例**：
- `sky-prod` 专门跑 AI 对话（豆包/Kimi/DeepSeek 等 6 个会话）
- `sky-crawler` 专门跑社交采集（小红书/微博/抖音）
- `sky-local` 本地开发调试

AI Agent 调用时会自动区分不同服务器的工具（每个服务器的工具名带服务器前缀），可以在一次对话中同时操作多台服务器。

服务地址池配置模板见: `skytower.config.json`

---

## 快速验证连接

连接成功后，执行以下步骤验证：

1. 调用 `system_stats` — 确认服务在线，查看 CPU/内存/会话数
2. 调用 `browser_list_sessions` — 列出所有活跃会话
3. 调用 `browser_screenshot` — 对任一会话截图确认画面正常

---

## 能力总览

### 固定工具 (21 个)

| 分类 | 数量 | 说明 |
|:--|:--|:--|
| 浏览器会话管理 | 4 | list/info/create/stop |
| 页面操作 | 5 | navigate/screenshot/exec_js/get_dom/get_cookies |
| 交互操作 | 2 | click/input |
| 标签页管理 | 4 | list/open/close/focus |
| 系统监控 | 2 | stats/health_check |
| 规则链管理 | 4 | list/save/delete/execute |

### 动态工具

| 类型 | 说明 |
|:--|:--|
| Public API | `public_api_*` 规则链自动注册，通过 `listRuleChain` 发现 |
| RuleGo 组件 | 1000+ 组件自动注册为工具（可配置排除） |
| 用户规则链 | 用户创建的规则链自动注册 |

### 渠道 RPC (33 个)

通过 `browser_exec_js` 调用已注入 Session 的渠道函数：

- **AI 对话** (19): 豆包/Kimi/DeepSeek/ChatGPT/Claude/Gemini/通义千问/文心一言/智谱清言/Grok/Perplexity 等
- **社交渠道** (14): 小红书/Twitter/微博/抖音/B站/YouTube/LinkedIn/GitHub 等

---

## 典型使用场景

### 场景一：AI 对话聚合

```
1. browser_list_sessions        → 找到含 AI 平台的会话
2. browser_exec_js              → doubao_chat({message:"分析这段代码"})
3. 等待回复
4. browser_screenshot           → 截图确认结果
```

### 场景二：Public API 数据获取

```
1. listRuleChain(keywords="public_api_")  → 发现可用 API
2. public_api_trending_weibo(count="10")  → 获取热搜
```

### 场景三：小红书采集

```
1. browser_list_sessions                  → 找到小红书会话
2. browser_exec_js → xhs_search({keyword:"护肤品",count:10})
3. browser_exec_js → xhs_get_note({noteId:"xxx"})
```

### 场景四：多服务器并行调用

同时操作多台 SkyTower 实例：
```
// 在 sky-prod 上调用 AI 对话
1. [sky-prod] browser_list_sessions → 找到豆包会话
2. [sky-prod] browser_exec_js → doubao_chat({message:"总结今日热点"})

// 同时在 sky-crawler 上采集数据
3. [sky-crawler] browser_list_sessions → 找到小红书会话
4. [sky-crawler] browser_exec_js → xhs_search({keyword:"护肤品"})

// 本地调试
5. [sky-local] listRuleChain → 查看本地规则链
```

---

## 注意事项

- AI 对话 `_chat` 函数超时 ~30 秒
- 所有渠道函数通过 `GET /rpc/actions` 动态查询
- MCP 端点通过 `apiKey` 鉴权
- Public API 工具动态注册：规则链新建/更新/删除时自动同步
- 建议生产环境通过 HTTPS 或 EasyTier 组网暴露
