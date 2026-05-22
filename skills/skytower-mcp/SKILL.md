---
name: SkyTower MCP 工具合集
description: |
  SkyTower 浏览器自动化平台 MCP 工具合集。AI Agent 通过 MCP SSE 协议连接后可直接：
  控制浏览器会话(创建/截图/导航)、调用 19 个 AI 平台对话(豆包/Kimi/DeepSeek/ChatGPT/Claude 等)、
  操作 14 个社交渠道(小红书/Twitter/抖音 等)、调用 Public API(资讯/金融/工具 等 25+ 分类)、
  执行 RPA 脚本、管理规则链。
  适用场景：需要浏览器自动化、AI 对话聚合、社交内容采集、Public API 调用、RPA 编排时引用此技能。
---

# SkyTower MCP 工具合集（AI Agent 参考手册）

> AI Agent 通过 MCP SSE 协议连接后，获得：21 个固定工具 + N 个 Public API 动态工具 + 33 个渠道 RPC + 完整 REST API。

---

## 1. 快速接入

### 1.1 MCP 端点

```
MCP SSE:     http://<HOST>:9537/api/v1/mcp/<API_KEY>/sse
MCP Message: http://<HOST>:9537/api/v1/mcp/<API_KEY>/message
HTTP API:    http://<HOST>:9537/api/v1/
```

### 1.2 客户端配置示例

**Claude Desktop / Cursor / Windsurf / Hermes / HuanbanClaw**:

```json
{
  "mcpServers": {
    "skytower": {
      "url": "http://<HOST>:9537/api/v1/mcp/<API_KEY>/sse"
    }
  }
}
```

**cURL 测试连接**:
```bash
curl -m 10 -N "http://<HOST>:9537/api/v1/mcp/<API_KEY>/sse"
```

---

## 2. 浏览器自动化工具 (15 个)

### 2.1 会话管理 (4 个)

| 工具名 | 描述 | 关键参数 |
|:--|:--|:--|
| `browser_list_sessions` | 列出所有活跃浏览器会话 | 无 |
| `browser_session_info` | 获取指定会话详细状态(URL/标签数/Cookie数等) | `session_id`(必填) |
| `browser_create_session` | 创建新浏览器会话 | `session_id`(必填), `target_url`, `headless`, `stealth`, `name` |
| `browser_stop_session` | 停止会话(配置保留) | `session_id`(必填) |

### 2.2 页面操作 (5 个)

| 工具名 | 描述 | 关键参数 |
|:--|:--|:--|
| `browser_navigate` | 导航到指定 URL | `session_id`(必填), `url`(必填) |
| `browser_screenshot` | 截图返回 base64 PNG | `session_id`(必填), `quality`(0-100, 默认80) |
| `browser_exec_js` | 通过 JS RPC 执行 JavaScript | `session_id`(必填), `script`(必填) |
| `browser_get_dom` | 获取 DOM 结构快照 | `session_id`(必填), `selector`(CSS选择器, 默认body) |
| `browser_get_cookies` | 获取当前页面所有 Cookie | `session_id`(必填) |

### 2.3 交互操作 (2 个)

| 工具名 | 描述 | 关键参数 |
|:--|:--|:--|
| `browser_click` | 鼠标点击指定坐标 | `session_id`(必填), `x`(必填), `y`(必填), `button`(left/right/middle) |
| `browser_input` | 键盘输入文本 | `session_id`(必填), `text`(必填) |

### 2.4 标签页管理 (4 个)

| 工具名 | 描述 | 关键参数 |
|:--|:--|:--|
| `browser_list_tabs` | 列出会话内所有标签页 | `session_id`(必填) |
| `browser_open_tab` | 打开新标签页 | `session_id`(必填), `url`(必填) |
| `browser_close_tab` | 关闭指定标签页 | `session_id`(必填), `target_id`(必填) |
| `browser_focus_tab` | 切换到指定标签页 | `session_id`(必填), `target_id`(必填) |

---

## 3. 系统管理工具 (6 个)

### 3.1 系统监控 (2 个)

| 工具名 | 描述 | 关键参数 |
|:--|:--|:--|
| `system_stats` | 系统统计(CPU/内存/协程/会话数), 读缓存 <1ms | 无 |
| `system_health_check` | 所有会话健康状态批量检查 | 无 |

### 3.2 规则链管理 (4 个)

| 工具名 | 描述 | 关键参数 |
|:--|:--|:--|
| `listRuleChain` | 列出规则链 | `keywords`, `root`, `disabled`, `page`, `size` |
| `saveRuleChain` | 保存/更新规则链 DSL | `id`(必填), `body`(必填, JSON DSL) |
| `deleteRuleChain` | 删除规则链 | `id`(必填) |
| `executeRuleChain` | 同步执行规则链并返回结果 | `id`(必填), `inMessage`(必填) |

---

## 4. Public API 动态工具（25+ 分类, 自动注册）

> **核心能力**: 所有 `public_api_*` 前缀的规则链会自动注册为 MCP 工具，AI Agent 连接后可直接调用。

### 4.1 工作原理

```
规则链 ID 以 public_api_ 开头
  → MCP 服务自动注册为可调用工具
  → AI Agent 通过 MCP tool_call 直接调用
  → RuleGo 引擎执行规则链 → 返回结果
```

### 4.2 发现可用的 Public API

```json
// 方法1: 通过 MCP 工具查询
{"name": "listRuleChain", "arguments": {"keywords": "public_api_"}}

// 方法2: 通过 HTTP API 查询
// GET /api/v1/rules?page=1&size=100
// 过滤 id 以 public_api_ 开头的
```

### 4.3 分类一览

| 分类 | 典型工具 ID 示例 | 说明 |
|:--|:--|:--|
| 资讯热搜 | `public_api_trending_*` | 各平台热搜/热榜 |
| 金融行情 | `public_api_finance_*` | 股票/汇率/加密货币行情 |
| 开发工具 | `public_api_dev_*` | IP查询/域名/DNS/端口扫描 |
| 安全漏洞 | `public_api_security_*` | CVE/漏洞情报 |
| 搜索引擎 | `public_api_search_*` | 多源搜索聚合 |
| 科技探索 | `public_api_tech_*` | NASA/天文/科学数据 |
| 工具 | `public_api_tool_*` | 文本/图片/格式转换 |
| 设计素材 | `public_api_design_*` | 图片/图标/配色 |
| 知识学术 | `public_api_knowledge_*` | 百科/学术论文 |
| 娱乐影音 | `public_api_media_*` | 音乐/电影/动漫 |
| 趣味随机 | `public_api_fun_*` | 随机段子/名言/每日一句 |
| 美食生活 | `public_api_food_*` | 菜谱/营养/生活 |
| 社交平台 | `public_api_social_*` | 社交数据接口 |
| 电商 | `public_api_ecommerce_*` | 商品/价格/比价 |
| 政府数据 | `public_api_gov_*` | 公开数据/统计 |
| 其他 | `public_api_*` | 未分类 |

### 4.4 调用示例

```json
// 调用某个 Public API 工具（工具名 = 规则链 ID）
{"name": "public_api_trending_weibo", "arguments": {"count": "10"}}
// 返回：微博热搜 Top 10 JSON 数据
```

### 4.5 自定义 Public API

通过 `saveRuleChain` 工具可以创建新的 Public API：
```json
{
  "name": "saveRuleChain",
  "arguments": {
    "id": "public_api_my_tool",
    "body": "{\"ruleChain\":{\"id\":\"public_api_my_tool\",\"name\":\"我的自定义API\",\"root\":true},\"metadata\":{\"nodes\":[...]}}"
  }
}
```
保存后自动注册为 MCP 工具，无需重启。

---

## 5. 渠道 RPC 能力 (33 个渠道)

> **调用方式**: 通过 MCP `browser_exec_js` 或 HTTP RPC API 调用已注入 Session 的渠道函数。

```
MCP:  browser_exec_js(session_id, "return await <action>(参数)")
HTTP: POST /api/v1/webhubrpa/sessions/:sessionId/rpc/call {"action":"<action>","args":{...}}
查询: GET /api/v1/webhubrpa/sessions/:sessionId/rpc/actions
```

### 5.1 AI 对话渠道 (19 个)

所有 AI 渠道共享统一接口: `<prefix>_chat`, `<prefix>_check_login`, `<prefix>_status`, `<prefix>_new_chat`。

| 渠道 | 前缀 | 核心 RPC 函数 |
|:--|:--|:--|
| **纳米通用** (豆包/Kimi等) | `nami_` | `nami_chat`, `nami_fill`, `nami_wait`, `nami_check_login`, `nami_status`, `nami_new_chat`, `nami_get_answer` |
| **豆包** | `doubao_` | `doubao_chat`, `doubao_check_login`, `doubao_status`, `doubao_new_chat`, `doubao_conversations`, `doubao_models` |
| **DeepSeek** | `deepseek_` | `deepseek_chat`, `deepseek_check_login`, `deepseek_status`, `deepseek_new_chat`, `deepseek_models` |
| **Kimi** | `kimi_` | `kimi_chat`, `kimi_check_login`, `kimi_status`, `kimi_new_chat`, `kimi_models` |
| **ChatGPT** | `chatgpt_` | `chatgpt_ask`, `chatgpt_get_answer`, `chatgpt_check_login`, `chatgpt_status`, `chatgpt_new_chat` |
| **Claude** | `claude_` | `claude_chat`, `claude_check_login`, `claude_status`, `claude_new_chat` |
| **Gemini** | `gemini_` | `gemini_chat`, `gemini_check_login`, `gemini_status`, `gemini_new_chat`, `gemini_stream_data` |
| **通义千问** | `qwen_` | `qwen_chat`, `qwen_check_login`, `qwen_status`, `qwen_new_chat` |
| **通义千问(国内)** | `qwen_cn_` | `qwen_cn_chat`, `qwen_cn_check_login`, `qwen_cn_status`, `qwen_cn_new_chat`, `qwen_cn_stop`, `qwen_cn_get_answer` |
| **文心一言** | `wenxin_` | `wenxin_chat`, `wenxin_check_login`, `wenxin_status`, `wenxin_new_chat`, `wenxin_models` |
| **智谱清言** | `glm_` | `glm_chat`, `glm_check_login`, `glm_status`, `glm_new_chat`, `glm_models` |
| **智谱国际** | `glm_intl_` | `glm_intl_chat`, `glm_intl_check_login`, `glm_intl_status`, `glm_intl_new_chat` |
| **Grok** | `grok_` | `grok_chat`, `grok_check_login`, `grok_status`, `grok_new_chat` |
| **Perplexity** | `perplexity_` | `perplexity_chat`, `perplexity_check_login`, `perplexity_status`, `perplexity_new_chat` |
| **讯飞星火** | `spark_` | `spark_chat`, `spark_check_login`, `spark_status`, `spark_new_chat` |
| **腾讯元宝** | `yuanbao_` | `yuanbao_chat`, `yuanbao_check_login`, `yuanbao_status`, `yuanbao_new_chat`, `yuanbao_get_answer`, `yuanbao_api_status`, `yuanbao_models` |
| **长猫(阶跃星辰)** | `longcat_` | `longcat_chat`, `longcat_check_login`, `longcat_status`, `longcat_new_chat`, `longcat_get_answer` |
| **小米MiMo** | `xiaomimo_` | `xiaomimo_chat`, `xiaomimo_check_login`, `xiaomimo_status`, `xiaomimo_new_chat`, `xiaomimo_models` |

### 5.2 社交/内容渠道 (14 个)

所有社交渠道共享统一接口: `<prefix>_check_login`, `<prefix>_status`, `<prefix>_get_content`。

| 渠道 | 前缀 | 核心 RPC 函数 |
|:--|:--|:--|
| **小红书** | `xhs_` | `xhs_search`, `xhs_get_note`, `xhs_get_comments`, `xhs_get_profile`, `xhs_smart_extract`, `xhs_api_note`, `xhs_human_interact`, `xhs_status`, `xhs_net_cache_status` |
| **Twitter/X** | `twitter_` | `twitter_check_login`, `twitter_status`, `twitter_get_content` |
| **微博** | `weibo_` | `weibo_check_login`, `weibo_status`, `weibo_get_content` |
| **抖音** | `douyin_` | `douyin_check_login`, `douyin_status`, `douyin_get_content` |
| **B站** | `bilibili_` | `bilibili_check_login`, `bilibili_status`, `bilibili_get_content` |
| **YouTube** | `youtube_` | `youtube_check_login`, `youtube_status`, `youtube_get_content` |
| **LinkedIn** | `linkedin_` | `linkedin_check_login`, `linkedin_status`, `linkedin_get_content` |
| **Reddit** | `reddit_` | `reddit_check_login`, `reddit_status`, `reddit_get_content` |
| **GitHub** | `github_` | `github_check_login`, `github_status`, `github_get_content` |
| **微信公众号** | `wechat_` | `wechat_check_login`, `wechat_status`, `wechat_get_content` |
| **小宇宙** | `xiaoyuzhou_` | `xiaoyuzhou_check_login`, `xiaoyuzhou_status`, `xiaoyuzhou_get_content` |
| **Exa搜索** | `exa_` | `exa_check_login`, `exa_status`, `exa_get_content` |
| **RSS** | `rss_` | `rss_check_login`, `rss_status`, `rss_get_content` |
| **论坛/通用** | `forum_`/`web_` | `forum_check_login`, `forum_status`, `forum_get_content` |

---

## 6. RuleGo 动态组件工具（1000+, 按需启用）

当配置 `load_components_as_tool: true` 时，所有 RuleGo 注册组件自动注册为 MCP 工具。

**已集成的组件包**:

| 组件包 | 典型能力 |
|:--|:--|
| `rulego` 内置 | JS 过滤、模板转换、HTTP 请求、MQTT、数据库、日志、延迟 |
| `rulego-components` | Kafka、Redis、MongoDB、RabbitMQ、gRPC、Lua |
| `rulego-components-ai` | LLM 调用、AI Endpoint |
| `rulego-components-iot` | Modbus、OPC-UA、串口 |
| `rulego-components-ci` | CI/CD 动作 |
| `rulego-components-etl` | MySQL CDC 变更捕获 |

获取完整组件列表: `GET /api/v1/components`

---

## 7. HTTP REST API 完整索引

### 7.1 会话管理 `/api/v1/webhubrpa/sessions`

| 方法 | 路径 | 描述 |
|:--|:--|:--|
| `POST` | `/sessions` | 创建会话 |
| `GET` | `/sessions` | 列出所有会话 |
| `GET` | `/sessions/:sessionId` | 获取会话详情 |
| `DELETE` | `/sessions/:sessionId` | 停止并删除会话 |
| `POST` | `/sessions/:sessionId/stop` | 暂停会话 |
| `POST` | `/sessions/:sessionId/start` | 启动会话 |
| `POST` | `/sessions/:sessionId/restart` | 重启会话 |
| `POST` | `/sessions/:sessionId/reload-js` | 重新注入 JS |
| `POST` | `/sessions/:sessionId/screenshot` | 截图 |
| `GET` | `/sessions/:sessionId/screencast` | WebSocket 实时画面 |
| `POST` | `/sessions/:sessionId/navigate` | 导航 |
| `POST` | `/sessions/:sessionId/click` | 点击 |
| `POST` | `/sessions/:sessionId/drag` | 拖拽 |
| `POST` | `/sessions/:sessionId/input` | 输入文本 |
| `POST` | `/sessions/:sessionId/key` | 按键 |
| `POST` | `/sessions/:sessionId/action` | 页面动作 |
| `POST` | `/sessions/:sessionId/rpa/trigger` | 触发规则链 |

### 7.2 JS RPC `/api/v1/webhubrpa/sessions/:sessionId/rpc`

| 方法 | 路径 | 描述 |
|:--|:--|:--|
| `POST` | `/rpc/call` | 调用已注册 JS 函数 |
| `POST` | `/rpc/execjs` | 执行任意 JS 代码 |
| `GET` | `/rpc/actions` | 获取已注册函数列表 |
| `POST` | `/rpc/inject` | 手动注入 RPC 客户端 |

### 7.3 标签页 `/api/v1/webhubrpa/sessions/:sessionId/tabs`

| 方法 | 路径 | 描述 |
|:--|:--|:--|
| `GET` | `/tabs` | 列出标签页 |
| `POST` | `/tabs` | 打开新标签页 |
| `DELETE` | `/tabs/:targetId` | 关闭标签页 |
| `PUT` | `/tabs/:targetId/focus` | 切换焦点 |

### 7.4 Tab 池管理 `/api/v1/webhubrpa/sessions/:sessionId/tab-pool`

| 方法 | 路径 | 描述 |
|:--|:--|:--|
| `GET` | `/tab-pool` | Tab 池状态 |
| `POST` | `/tab-pool/warmup` | 启动预热 |
| `POST` | `/tab-pool/:alias/eval` | 在指定 Tab 执行 JS |
| `GET` | `/tab-pool/:alias/html` | 获取 Tab HTML |
| `POST` | `/tab-pool/:alias/reload` | 刷新 Tab |
| `POST` | `/tab-pool/:alias/navigate` | Tab 导航 |
| `POST` | `/tab-pool/:alias/screenshot` | Tab 截图 |
| `GET` | `/tab-pool/:alias/cookies` | Tab Cookie |
| `GET` | `/tab-pool/:alias/xhr` | XHR 捕获数据 |
| `POST` | `/tab-pool/:alias/inject` | 注入 JS |
| `PUT` | `/tab-pool/:alias/activate` | 激活 Tab |
| `POST` | `/tab-pool/:alias/restart` | 重启 Tab |

### 7.5 代理管理 `/api/v1/webhubrpa/proxies`

| 方法 | 路径 | 描述 |
|:--|:--|:--|
| `GET` | `/proxies` | 列出代理 |
| `POST` | `/proxies` | 保存代理 |
| `DELETE` | `/proxies` | 删除代理 |
| `POST` | `/proxies/batch` | 批量导入 |
| `POST` | `/proxies/check` | 检测可用性 |
| `GET` | `/proxies/stats` | 代理池统计 |
| `POST` | `/proxies/speedtest` | 代理速测 |

### 7.6 风控中心

| 方法 | 路径 | 描述 |
|:--|:--|:--|
| `POST` | `/sessions/:sessionId/risk/detect` | 风控检测 |
| `GET` | `/sessions/:sessionId/risk/status` | 风控状态 |
| `POST` | `/sessions/:sessionId/risk/auth-cascade` | 认证探测 |
| `POST` | `/risk/cdp-discover` | CDP 发现 |
| `POST` | `/risk/proxy-health` | 代理健康 |

### 7.7 媒体渠道 `/api/v1/media`

| 方法 | 路径 | 描述 |
|:--|:--|:--|
| `GET` | `/platforms` | 列出支持平台 |
| `POST` | `/account/login` | 渠道登录 |
| `POST` | `/account/qrlogin` | 扫码登录 |
| `GET` | `/account/check/:sessionId` | 检查登录状态 |
| `POST` | `/interact` | 互动操作(点赞/关注) |
| `POST` | `/publish` | 内容发布 |
| `GET` | `/works/:sessionId` | 查询作品 |

### 7.8 其他模块

| 模块 | 路径前缀 | 操作 |
|:--|:--|:--|
| 浏览器环境 | `/environments` | CRUD |
| 指纹内核 | `/cores` + `/cores-ops` | CRUD + 扫描/验证/下载 |
| 定时任务 | `/tasks` | CRUD + 手动触发 |
| 账号矩阵 | `/accounts` | CRUD |
| 凭证管理 | `/credentials` | CRUD |
| EasyTier 组网 | `/network` | CRUD + 启停 + 节点管理 |
| Tunnel 隧道 | `/tunnel` | 启停 + 状态 |
| 系统管理 | `/system/service` | 安装/启停/审计 |
| 事件日志 | `/events` | WebSocket 实时 + 历史 |

### 7.9 RuleGo 原生 API

| 方法 | 路径 | 描述 |
|:--|:--|:--|
| `GET` | `/api/v1/components` | 获取全部组件列表 |
| `GET` | `/api/v1/rules` | 列出规则链 |
| `GET` | `/api/v1/rules/:id` | 获取规则链 DSL |
| `POST` | `/api/v1/rules/:id` | 保存规则链 |
| `DELETE` | `/api/v1/rules/:id` | 删除规则链 |
| `POST` | `/api/v1/rules/:id/execute/:msgType` | 同步执行规则链 |
| `POST` | `/api/v1/rules/:id/notify/:msgType` | 异步触发规则链 |

---

## 8. 典型工作流

### 8.1 通过 MCP 调用 Public API 获取资讯

```
1. listRuleChain(keywords="public_api_")  → 发现所有 Public API 工具
2. public_api_trending_weibo(count="10")   → 直接调用获取微博热搜
3. public_api_finance_stock(code="AAPL")   → 查询股票行情
```

### 8.2 通过 MCP 控制浏览器 + AI 对话

```
1. browser_list_sessions               → 找到含 AI 平台的 Session
2. browser_exec_js(session_id, "return await doubao_chat({message:'你好'})")
3. 等待 AI 回复
4. browser_screenshot(session_id)       → 截图确认结果
```

### 8.3 小红书内容采集

```
1. browser_list_sessions               → 找到小红书 Session
2. browser_exec_js(session_id, "return await xhs_search({keyword:'护肤品',count:10})")
3. browser_exec_js(session_id, "return await xhs_get_note({noteId:'xxx'})")
4. browser_exec_js(session_id, "return await xhs_get_comments({noteId:'xxx'})")
```

### 8.4 系统监控与维护

```
1. system_stats                        → CPU/内存/会话数
2. system_health_check                 → 不健康会话列表
3. browser_stop_session(session_id)    → 清理异常会话
```

### 8.5 创建新 Public API 并立即调用

```
1. saveRuleChain(id="public_api_my_tool", body="...")  → 创建规则链
   // 保存后自动注册为 MCP 工具，无需重启
2. public_api_my_tool(param1="value")                  → 立即可调用
```

---

## 9. 注意事项

- `system_stats` 读缓存，响应 < 1ms
- AI 对话 `_chat` 函数超时 ~30s（Go 端自动重试）
- 所有渠道函数通过 `GET /rpc/actions` 动态查询
- MCP 端点通过 `apiKey` 鉴权
- Public API 工具**动态注册**: 新建/更新/删除规则链时自动同步
- 组件工具可通过配置 `exclude_components` 排除不需要暴露的组件
- 建议生产环境通过 Tunnel 或 EasyTier 组网暴露
