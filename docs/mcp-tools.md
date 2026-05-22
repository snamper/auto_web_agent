# 🔧 MCP 工具完整参考

```
关键字: MCP, Model Context Protocol, SSE, browser automation, 浏览器自动化, screenshot, navigate,
click, input, exec_js, get_dom, get_cookies, session, tab, system_stats, health_check, rulechain,
tool_call, AI Agent, Claude, Cursor, Claw, Hermes, Windsurf, Auto Web Agent, SkyTower, RuleGo, RPA,
自动化, 规则链, 规则引擎, 工具注册, 动态工具, 组件注册, 浏览器会话, 标签页管理, 系统监控, 健康检查
```

> **文档版本**: v1.0.0 | **最后更新**: 2026-05-22 | **适用版本**: Auto Web Agent 1.0+
>
> 本文档详细说明 Auto Web Agent 提供的所有 MCP (Model Context Protocol) 工具，包括连接配置、
> 浏览器自动化工具（15 个）、系统管理工具（6 个）、动态工具注册机制及典型工作流示例。

---

## 📑 目录

- [1. 连接配置](#1-连接配置)
  - [1.1 端点格式](#11-端点格式)
  - [1.2 认证方式](#12-认证方式)
  - [1.3 客户端配置示例](#13-客户端配置示例)
  - [1.4 多服务器并行配置](#14-多服务器并行配置)
- [2. 浏览器工具（15 个）](#2-浏览器工具15-个)
  - [2.1 会话管理（4 个）](#21-会话管理4-个)
  - [2.2 页面操作（5 个）](#22-页面操作5-个)
  - [2.3 交互操作（2 个）](#23-交互操作2-个)
  - [2.4 标签页管理（4 个）](#24-标签页管理4-个)
- [3. 系统管理工具（6 个）](#3-系统管理工具6-个)
  - [3.1 系统监控（2 个）](#31-系统监控2-个)
  - [3.2 规则链管理（4 个）](#32-规则链管理4-个)
- [4. 动态工具注册机制](#4-动态工具注册机制)
- [5. 典型工作流](#5-典型工作流)

---

## 1. 连接配置

### 1.1 端点格式

Auto Web Agent MCP 服务基于 **SSE (Server-Sent Events)** 传输协议，提供两个核心端点：

| 端点类型 | URL 格式 | HTTP 方法 | 说明 |
|:---------|:---------|:----------|:-----|
| **SSE 端点** | `http://<HOST>:9537/api/v1/mcp/<API_KEY>/sse` | `GET` | 建立 SSE 长连接，接收服务器推送消息 |
| **Message 端点** | `http://<HOST>:9537/api/v1/mcp/<API_KEY>/message` | `POST` | 发送工具调用请求（JSON-RPC 2.0 格式） |

> **端口说明**: 默认端口为 `9537`，可在 `config.conf` 中通过 `server` 字段修改。

### 1.2 认证方式

Auto Web Agent 使用 **apiKey URL 内嵌** 方式进行认证：

- apiKey 直接嵌入 SSE/Message 端点 URL 路径中
- 每个用户在 `config.conf` 的 `[users]` 段配置 apiKey
- 当 `require_auth = false` 时，未认证请求以默认用户（`admin`）身份操作
- 当 `require_auth = true` 时，必须提供有效 apiKey，否则返回 `401 Unauthorized`

**apiKey 配置示例**（`config.conf`）：

```ini
# 用户列表
# 格式: 用户名 = 密码,apiKey
[users]
admin = admin,2af255ea5618467d914c67a8beeca31d
user01 = user01,2af255ea5618467d914c67a8beeca51c
```

### 1.3 客户端配置示例

#### Claude Desktop

编辑 `~/Library/Application Support/Claude/claude_desktop_config.json`（macOS）或 `%APPDATA%\Claude\claude_desktop_config.json`（Windows）：

```json
{
  "mcpServers": {
    "auto-web-agent": {
      "url": "http://localhost:9537/api/v1/mcp/2af255ea5618467d914c67a8beeca31d/sse"
    }
  }
}
```

#### Cursor

编辑 `.cursor/mcp.json`（项目级）或全局 MCP 配置：

```json
{
  "mcpServers": {
    "auto-web-agent": {
      "url": "http://localhost:9537/api/v1/mcp/2af255ea5618467d914c67a8beeca31d/sse"
    }
  }
}
```

#### Windsurf

编辑 `~/.codeium/windsurf/mcp_config.json`：

```json
{
  "mcpServers": {
    "auto-web-agent": {
      "serverUrl": "http://localhost:9537/api/v1/mcp/2af255ea5618467d914c67a8beeca31d/sse"
    }
  }
}
```

#### Claw / Hermes（Auto Web Agent 内置 AI 客户端）

在 Sky Tower UI → 设置 → MCP 服务 中直接添加，或通过配置文件：

```json
{
  "mcpServers": {
    "auto-web-agent": {
      "url": "http://127.0.0.1:9537/api/v1/mcp/2af255ea5618467d914c67a8beeca31d/sse"
    }
  }
}
```

#### cURL（手动测试）

**建立 SSE 连接**（监听服务器推送）：

```bash
curl -N -m 30 "http://localhost:9537/api/v1/mcp/2af255ea5618467d914c67a8beeca31d/sse"
```

**发送工具调用请求**：

```bash
curl -m 10 -X POST \
  "http://localhost:9537/api/v1/mcp/2af255ea5618467d914c67a8beeca31d/message" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "browser_list_sessions",
      "arguments": {}
    }
  }'
```

### 1.4 多服务器并行配置

支持同时连接多个 Auto Web Agent 实例，AI Agent 可从所有服务器调用工具：

```json
{
  "mcpServers": {
    "sky-ai": {
      "url": "https://ai-server:9537/api/v1/mcp/key-ai/sse",
      "_comment": "AI 对话聚合专用实例"
    },
    "sky-crawler": {
      "url": "https://crawler-server:9537/api/v1/mcp/key-crawler/sse",
      "_comment": "爬虫/数据采集专用实例"
    },
    "sky-local": {
      "url": "http://localhost:9537/api/v1/mcp/key-local/sse",
      "_comment": "本地开发调试实例"
    }
  }
}
```

> **提示**: 多服务器场景下，每个实例注册的工具名称可能重复（如 `browser_list_sessions`），
> AI Agent 会根据 `mcpServers` 的 key 名称区分来源。

---

## 2. 浏览器工具（15 个）

所有浏览器工具通过全局 `webhub.Manager` 访问会话池，`session_id` 是核心标识参数。
AI 代理应先调用 `browser_list_sessions` 获取可用会话，再进行后续操作。

### 2.1 会话管理（4 个）

---

#### 🔹 `browser_list_sessions`

**描述**: 列出所有活跃的浏览器会话。返回会话 ID、名称、状态、目标 URL 等信息。AI 代理应先调用此工具获取可用的 session_id。

**参数**: 无

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "browser_list_sessions",
    "arguments": {}
  }
}
```

**返回值说明**:

```json
{
  "total": 2,
  "sessions": [
    {
      "session_id": "demo_session",
      "name": "测试会话",
      "status": "running",
      "target_url": "https://www.baidu.com",
      "headless": true,
      "created_at": "2026-05-22T09:00:00Z"
    }
  ]
}
```

| 字段 | 类型 | 说明 |
|:-----|:-----|:-----|
| `total` | number | 活跃会话总数 |
| `sessions` | array | 会话信息列表 |
| `sessions[].session_id` | string | 会话唯一标识 |
| `sessions[].name` | string | 会话名称 |
| `sessions[].status` | string | 会话状态（`running` / `stopped` / `crashed`） |

---

#### 🔹 `browser_session_info`

**描述**: 获取指定浏览器会话的详细信息，包括状态、当前 URL、配置等。

**参数**:

| 参数名 | 类型 | 必填 | 说明 |
|:-------|:-----|:----:|:-----|
| `session_id` | string | ✅ | 浏览器会话 ID |

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "browser_session_info",
    "arguments": {
      "session_id": "demo_session"
    }
  }
}
```

**返回值说明**:

返回该会话的完整信息快照，包含 `session_id`、`name`、`status`、`target_url`、`headless`、`stealth`、`user_data_dir` 等配置字段。

---

#### 🔹 `browser_create_session`

**描述**: 创建一个新的浏览器会话实例。返回会话详情。创建后可用 session_id 操作浏览器。

**参数**:

| 参数名 | 类型 | 必填 | 说明 |
|:-------|:-----|:----:|:-----|
| `session_id` | string | ✅ | 会话唯一标识（2~64位，仅允许字母、数字、下划线、短横线） |
| `target_url` | string | ❌ | 浏览器启动后自动导航到的 URL |
| `headless` | boolean | ❌ | 是否使用无头模式（默认 `true`，无界面） |
| `stealth` | boolean | ❌ | 是否启用反检测模式（默认 `true`） |
| `name` | string | ❌ | 会话名称/备注，便于管理识别 |

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "browser_create_session",
    "arguments": {
      "session_id": "my_crawler",
      "target_url": "https://www.baidu.com",
      "headless": true,
      "stealth": true,
      "name": "百度搜索爬虫"
    }
  }
}
```

**返回值说明**:

返回新创建会话的完整信息（同 `browser_session_info` 返回结构）。

> **注意**: MCP 创建的会话默认 `auto_start = false`，不会在服务重启后自动恢复。

---

#### 🔹 `browser_stop_session`

**描述**: 停止指定的浏览器会话。浏览器进程将被关闭，但配置保留在数据库中可重新启动。

**参数**:

| 参数名 | 类型 | 必填 | 说明 |
|:-------|:-----|:----:|:-----|
| `session_id` | string | ✅ | 要停止的浏览器会话 ID |

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "tools/call",
  "params": {
    "name": "browser_stop_session",
    "arguments": {
      "session_id": "my_crawler"
    }
  }
}
```

**返回值说明**:

```
会话 my_crawler 已停止（配置保留，可通过 API 重新启动）
```

---

### 2.2 页面操作（5 个）

---

#### 🔹 `browser_navigate`

**描述**: 控制指定浏览器会话导航到目标 URL。如果 URL 无效或页面加载超时，会返回错误。

**参数**:

| 参数名 | 类型 | 必填 | 说明 |
|:-------|:-----|:----:|:-----|
| `session_id` | string | ✅ | 浏览器会话 ID |
| `url` | string | ✅ | 目标 URL，如 `https://www.baidu.com` |

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "method": "tools/call",
  "params": {
    "name": "browser_navigate",
    "arguments": {
      "session_id": "demo_session",
      "url": "https://www.google.com"
    }
  }
}
```

**返回值说明**:

```
已导航到: https://www.google.com
```

---

#### 🔹 `browser_screenshot`

**描述**: 对指定浏览器会话的当前页面进行截图，返回 base64 编码的 PNG 图片。

**参数**:

| 参数名 | 类型 | 必填 | 说明 |
|:-------|:-----|:----:|:-----|
| `session_id` | string | ✅ | 浏览器会话 ID |

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 6,
  "method": "tools/call",
  "params": {
    "name": "browser_screenshot",
    "arguments": {
      "session_id": "demo_session"
    }
  }
}
```

**返回值说明**:

```json
{
  "format": "png",
  "data": "iVBORw0KGgoAAAANSUhEUgAA...(base64 编码的图片数据)",
  "size": 102400
}
```

| 字段 | 类型 | 说明 |
|:-----|:-----|:-----|
| `format` | string | 图片格式，固定为 `png` |
| `data` | string | base64 编码的 PNG 图片数据 |
| `size` | number | 原始图片字节数 |

---

#### 🔹 `browser_exec_js`

**描述**: 在指定浏览器会话中执行 JavaScript 代码。支持直接表达式（如 `document.title`）或完整函数体。需要先注入 RPC 客户端。

**参数**:

| 参数名 | 类型 | 必填 | 说明 |
|:-------|:-----|:----:|:-----|
| `session_id` | string | ✅ | 浏览器会话 ID |
| `code` | string | ✅ | 要执行的 JavaScript 代码。可以是表达式或语句块 |

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "name": "browser_exec_js",
    "arguments": {
      "session_id": "demo_session",
      "code": "document.title"
    }
  }
}
```

**返回值说明**:

返回 JavaScript 执行结果的字符串表示。例如：`"百度一下，你就知道"`。

> **注意**: 需要会话已注入 JS RPC 客户端，否则返回错误 `RPC 客户端尚未注入`。

---

#### 🔹 `browser_get_dom`

**描述**: 获取指定浏览器会话当前页面的 DOM 快照（HTML 源码）。返回完整的页面 HTML 结构。

**参数**:

| 参数名 | 类型 | 必填 | 说明 |
|:-------|:-----|:----:|:-----|
| `session_id` | string | ✅ | 浏览器会话 ID |

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 8,
  "method": "tools/call",
  "params": {
    "name": "browser_get_dom",
    "arguments": {
      "session_id": "demo_session"
    }
  }
}
```

**返回值说明**:

返回当前页面的完整 HTML 源码字符串。

---

#### 🔹 `browser_get_cookies`

**描述**: 获取指定浏览器会话当前页面的所有 Cookies。返回 JSON 格式的 Cookie 列表。

**参数**:

| 参数名 | 类型 | 必填 | 说明 |
|:-------|:-----|:----:|:-----|
| `session_id` | string | ✅ | 浏览器会话 ID |

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 9,
  "method": "tools/call",
  "params": {
    "name": "browser_get_cookies",
    "arguments": {
      "session_id": "demo_session"
    }
  }
}
```

**返回值说明**:

```json
[
  {
    "name": "BAIDUID",
    "value": "XXXX:FG=1",
    "domain": ".baidu.com",
    "path": "/",
    "expires": 1750000000,
    "httpOnly": false,
    "secure": false
  }
]
```

---

### 2.3 交互操作（2 个）

---

#### 🔹 `browser_click`

**描述**: 在指定浏览器会话中模拟鼠标点击。需提供 x/y 坐标定位点击位置。可结合 `browser_get_dom` 或 `browser_screenshot` 确定元素位置。

**参数**:

| 参数名 | 类型 | 必填 | 说明 |
|:-------|:-----|:----:|:-----|
| `session_id` | string | ✅ | 浏览器会话 ID |
| `x` | number | ✅ | 点击位置的 X 坐标 |
| `y` | number | ✅ | 点击位置的 Y 坐标 |
| `button` | string | ❌ | 鼠标按键：`left`（默认）、`right`、`middle` |

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 10,
  "method": "tools/call",
  "params": {
    "name": "browser_click",
    "arguments": {
      "session_id": "demo_session",
      "x": 500,
      "y": 300,
      "button": "left"
    }
  }
}
```

**返回值说明**:

```
已点击坐标 (500, 300)
```

---

#### 🔹 `browser_input`

**描述**: 在指定浏览器会话中模拟键盘输入文本。文本会逐字符输入到当前获得焦点的元素。

**参数**:

| 参数名 | 类型 | 必填 | 说明 |
|:-------|:-----|:----:|:-----|
| `session_id` | string | ✅ | 浏览器会话 ID |
| `text` | string | ✅ | 要输入的文本内容 |

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 11,
  "method": "tools/call",
  "params": {
    "name": "browser_input",
    "arguments": {
      "session_id": "demo_session",
      "text": "Auto Web Agent 浏览器自动化"
    }
  }
}
```

**返回值说明**:

```
已输入文本: Auto Web Agent 浏览器自动化
```

---

### 2.4 标签页管理（4 个）

---

#### 🔹 `browser_list_tabs`

**描述**: 列出指定浏览器会话的所有标签页。返回每个标签页的 ID、URL 和标题。

**参数**:

| 参数名 | 类型 | 必填 | 说明 |
|:-------|:-----|:----:|:-----|
| `session_id` | string | ✅ | 浏览器会话 ID |

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 12,
  "method": "tools/call",
  "params": {
    "name": "browser_list_tabs",
    "arguments": {
      "session_id": "demo_session"
    }
  }
}
```

**返回值说明**:

```json
{
  "total": 2,
  "tabs": [
    {
      "target_id": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
      "url": "https://www.baidu.com",
      "title": "百度一下，你就知道",
      "type": "page"
    },
    {
      "target_id": "YYYYYYYY-YYYY-YYYY-YYYY-YYYYYYYYYYYY",
      "url": "https://www.google.com",
      "title": "Google",
      "type": "page"
    }
  ]
}
```

| 字段 | 类型 | 说明 |
|:-----|:-----|:-----|
| `total` | number | 标签页总数 |
| `tabs[].target_id` | string | 标签页唯一标识（用于 close/focus 操作） |
| `tabs[].url` | string | 标签页当前 URL |
| `tabs[].title` | string | 标签页标题 |
| `tabs[].type` | string | 标签页类型（通常为 `page`） |

---

#### 🔹 `browser_open_tab`

**描述**: 在指定浏览器会话中打开一个新标签页。返回新标签页的 target_id。

**参数**:

| 参数名 | 类型 | 必填 | 说明 |
|:-------|:-----|:----:|:-----|
| `session_id` | string | ✅ | 浏览器会话 ID |
| `url` | string | ❌ | 新标签页打开的 URL（可选，为空则打开空白页） |

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 13,
  "method": "tools/call",
  "params": {
    "name": "browser_open_tab",
    "arguments": {
      "session_id": "demo_session",
      "url": "https://github.com"
    }
  }
}
```

**返回值说明**:

```json
{
  "target_id": "ZZZZZZZZ-ZZZZ-ZZZZ-ZZZZ-ZZZZZZZZZZZZ",
  "url": "https://github.com",
  "message": "标签页已打开"
}
```

---

#### 🔹 `browser_close_tab`

**描述**: 关闭指定浏览器会话中的某个标签页。请先用 `browser_list_tabs` 获取 `target_id`。

**参数**:

| 参数名 | 类型 | 必填 | 说明 |
|:-------|:-----|:----:|:-----|
| `session_id` | string | ✅ | 浏览器会话 ID |
| `target_id` | string | ✅ | 要关闭的标签页 ID（从 `browser_list_tabs` 获取） |

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 14,
  "method": "tools/call",
  "params": {
    "name": "browser_close_tab",
    "arguments": {
      "session_id": "demo_session",
      "target_id": "ZZZZZZZZ-ZZZZ-ZZZZ-ZZZZ-ZZZZZZZZZZZZ"
    }
  }
}
```

**返回值说明**:

```
标签页 ZZZZZZZZ-ZZZZ-ZZZZ-ZZZZ-ZZZZZZZZZZZZ 已关闭
```

---

#### 🔹 `browser_focus_tab`

**描述**: 将指定浏览器会话的焦点切换到某个标签页。后续的页面操作（截图、DOM、JS 执行等）将在此标签页上执行。

**参数**:

| 参数名 | 类型 | 必填 | 说明 |
|:-------|:-----|:----:|:-----|
| `session_id` | string | ✅ | 浏览器会话 ID |
| `target_id` | string | ✅ | 要切换到的标签页 ID（从 `browser_list_tabs` 获取） |

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 15,
  "method": "tools/call",
  "params": {
    "name": "browser_focus_tab",
    "arguments": {
      "session_id": "demo_session",
      "target_id": "YYYYYYYY-YYYY-YYYY-YYYY-YYYYYYYYYYYY"
    }
  }
}
```

**返回值说明**:

```
已切换焦点到标签页 YYYYYYYY-YYYY-YYYY-YYYY-YYYYYYYYYYYY
```

---

## 3. 系统管理工具（6 个）

### 3.1 系统监控（2 个）

---

#### 🔹 `system_stats`

**描述**: 获取 SkyTower 系统运行时统计信息。包括活跃会话数、系统资源使用（CPU/内存/协程数）、代理池状态、Cookie 池状态等。数据来自后台采集器缓存，响应极快（< 1ms）。

**参数**: 无

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 16,
  "method": "tools/call",
  "params": {
    "name": "system_stats",
    "arguments": {}
  }
}
```

**返回值说明**:

```json
{
  "sessions": {
    "total": 5,
    "running": 3,
    "stopped": 1,
    "crashed": 1
  },
  "system": {
    "cpu_percent": 12.5,
    "memory_used_mb": 1024,
    "goroutines": 156
  },
  "proxy_pool": {
    "total": 10,
    "available": 8
  },
  "cookie_pool": {
    "total": 25,
    "valid": 20
  }
}
```

| 字段 | 类型 | 说明 |
|:-----|:-----|:-----|
| `sessions` | object | 浏览器会话统计（总数/运行中/已停止/已崩溃） |
| `system` | object | 系统资源（CPU 使用率/内存占用/协程数） |
| `proxy_pool` | object | 代理池状态 |
| `cookie_pool` | object | Cookie 池状态 |

> **降级说明**: 当 `StatsCollector` 未初始化时，仅返回基础会话信息。

---

#### 🔹 `system_health_check`

**描述**: 检查所有运行中浏览器会话的健康状态。返回每个会话是否健康、诊断详情和泄漏的 goroutine 数量。可用于监控告警。

**参数**: 无

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 17,
  "method": "tools/call",
  "params": {
    "name": "system_health_check",
    "arguments": {}
  }
}
```

**返回值说明**:

```json
{
  "total": 3,
  "healthy": 2,
  "unhealthy": 1,
  "leaked_goroutines": 0,
  "sessions": [
    {
      "session_id": "demo_session",
      "name": "测试会话",
      "healthy": true,
      "detail": "心跳正常",
      "status": "running"
    },
    {
      "session_id": "broken_session",
      "name": "异常会话",
      "healthy": false,
      "detail": "浏览器进程无响应，连续 5 次心跳失败",
      "status": "crashed"
    }
  ]
}
```

| 字段 | 类型 | 说明 |
|:-----|:-----|:-----|
| `total` | number | 检查的会话总数 |
| `healthy` | number | 健康会话数 |
| `unhealthy` | number | 不健康会话数 |
| `leaked_goroutines` | number | 泄漏的协程数量（正常为 0） |
| `sessions[].healthy` | boolean | 该会话是否健康 |
| `sessions[].detail` | string | 健康检查诊断详情 |

---

### 3.2 规则链管理（4 个）

---

#### 🔹 `listRuleChain`

**描述**: 列出 RuleGo 规则链，支持关键字搜索和分页。

**参数**:

| 参数名 | 类型 | 必填 | 说明 |
|:-------|:-----|:----:|:-----|
| `keywords` | string | ❌ | 关键字筛选规则链 |
| `root` | boolean | ❌ | 是否为根规则链 |
| `disabled` | boolean | ❌ | 是否已禁用 |
| `page` | number | ❌ | 页码（默认 `1`） |
| `size` | number | ❌ | 每页条数（默认 `20`） |

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 18,
  "method": "tools/call",
  "params": {
    "name": "listRuleChain",
    "arguments": {
      "keywords": "public_api",
      "page": 1,
      "size": 10
    }
  }
}
```

**返回值说明**:

```json
{
  "total": 25,
  "page": 1,
  "size": 10,
  "items": [
    {
      "ruleChain": {
        "id": "public_api_weather",
        "name": "天气查询 API",
        "root": false,
        "disabled": false,
        "additionalInfo": {
          "description": "查询指定城市的天气信息"
        }
      }
    }
  ]
}
```

---

#### 🔹 `saveRuleChain`

**描述**: 保存或更新 RuleGo 规则链。

**参数**:

| 参数名 | 类型 | 必填 | 说明 |
|:-------|:-----|:----:|:-----|
| `id` | string | ✅ | 规则链 ID |
| `body` | object | ✅ | 完整的规则链 JSON 定义（RuleGo DSL 格式） |

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 19,
  "method": "tools/call",
  "params": {
    "name": "saveRuleChain",
    "arguments": {
      "id": "my_chain_01",
      "body": {
        "ruleChain": {
          "id": "my_chain_01",
          "name": "我的规则链",
          "root": false
        },
        "metadata": {
          "nodes": [],
          "connections": []
        }
      }
    }
  }
}
```

**返回值说明**:

```
save ok
```

---

#### 🔹 `deleteRuleChain`

**描述**: 删除指定的 RuleGo 规则链。

**参数**:

| 参数名 | 类型 | 必填 | 说明 |
|:-------|:-----|:----:|:-----|
| `id` | string | ✅ | 要删除的规则链 ID |

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 20,
  "method": "tools/call",
  "params": {
    "name": "deleteRuleChain",
    "arguments": {
      "id": "my_chain_01"
    }
  }
}
```

**返回值说明**:

```
delete ok
```

---

#### 🔹 `executeRuleChain`

**描述**: 通过规则链 ID 执行 RuleGo 规则链，传入输入消息并获取处理结果。

**参数**:

| 参数名 | 类型 | 必填 | 说明 |
|:-------|:-----|:----:|:-----|
| `id` | string | ✅ | 规则链 ID |
| `inMessage` | object | ✅ | 执行规则链的输入消息（JSON 格式） |

**JSON 调用示例**:

```json
{
  "jsonrpc": "2.0",
  "id": 21,
  "method": "tools/call",
  "params": {
    "name": "executeRuleChain",
    "arguments": {
      "id": "public_api_weather",
      "inMessage": {
        "city": "北京"
      }
    }
  }
}
```

**返回值说明**:

返回规则链处理后的输出消息文本（格式取决于规则链本身的设计）。

---

## 4. 动态工具注册机制

Auto Web Agent 的 MCP 服务支持三种动态工具注册方式，实现 **零代码扩展 AI 工具**：

### 4.1 `public_api_*` 规则链自动注册

当 `config.conf` 中 `load_chains_as_tool = true` 或 `load_apis_as_tool = true` 时：

1. **规则链加载时自动注册**: 所有部署中的规则链会自动注册为 MCP 工具
2. **以规则链 ID 作为工具名**: 例如规则链 `public_api_weather` → MCP 工具名 `public_api_weather`
3. **描述提取**: 优先从 `additionalInfo.description` 字段提取工具描述，其次使用规则链 `name`
4. **参数推导**: 
   - 优先从 `additionalInfo.inputSchema` 提取 JSON Schema（支持完整自定义）
   - 若无 inputSchema，则自动解析规则链中所有引用的 `${msg.xxx}` 变量，生成参数列表
   - 若无变量引用，则提供通用 `inMessage` 对象参数

**排除机制**: 通过 `exclude_chains` 配置排除不需要注册的规则链（支持通配符匹配）。

```mermaid
flowchart LR
    A["📝 创建/更新规则链"] --> B{"规则链是否启用?"}
    B -->|是| C["解析 description / inputSchema"]
    B -->|否| D["跳过注册"]
    C --> E{"有 inputSchema?"}
    E -->|是| F["使用自定义 Schema"]
    E -->|否| G["自动解析 msg.xxx 变量"]
    F --> H["🔧 注册为 MCP Tool"]
    G --> H
    H --> I["🤖 AI Agent 可调用"]
```

### 4.2 组件自动注册

当 `config.conf` 中 `load_components_as_tool = true` 时：

1. **自动注册所有组件**: RuleGo 组件注册器中的组件自动注册为 MCP 工具
2. **字段映射**: 组件的每个配置字段（`Fields`）映射为工具参数
3. **类型映射**:

| 组件字段类型 | MCP 参数类型 |
|:------------|:------------|
| `string` | `string` |
| `array` / `slice` | `array` |
| `map` / `object` / `struct` | `object` |
| `bool` / `boolean` | `boolean` |
| `int*` / `float*` | `number` |
| 其他 | `string`（默认） |

**排除机制**: 通过 `exclude_components` 配置排除组件（支持通配符），默认排除：

```ini
exclude_components = comment,iterator,delay,groupAction,ref,fork,join,for,*Filter
```

### 4.3 Callbacks 机制

当 `load_chains_as_tool = true` 时，MCP 服务会注册 Callbacks 到规则引擎池：

| 回调事件 | 触发时机 | MCP 操作 |
|:---------|:---------|:---------|
| `OnNew` | 新建规则链并加载到引擎池 | 自动注册为新 MCP 工具 |
| `OnUpdated` | 更新现有规则链 | 更新对应 MCP 工具定义 |
| `OnDeleted` | 删除规则链 | 删除对应 MCP 工具 |

**核心优势**: 规则链的增删改操作会 **实时同步** 到 MCP 工具列表，AI Agent 无需重连即可感知工具变化。

```mermaid
sequenceDiagram
    participant User as 👤 用户
    participant Editor as 📝 规则链编辑器
    participant Pool as 🔗 RuleGo 引擎池
    participant MCP as 🔧 Auto Web Agent MCP 服务
    participant Agent as 🤖 AI Agent

    User->>Editor: 创建规则链 public_api_stock
    Editor->>Pool: 部署规则链
    Pool->>MCP: OnNew 回调
    MCP->>MCP: AddToolsFromChain()
    Note over MCP: 工具 public_api_stock 已注册
    Agent->>MCP: tools/list（查询可用工具）
    MCP-->>Agent: 返回包含 public_api_stock 的工具列表
    Agent->>MCP: tools/call public_api_stock
    MCP->>Pool: 执行规则链
    Pool-->>MCP: 返回执行结果
    MCP-->>Agent: 返回工具调用结果
```

---

## 5. 典型工作流

### 📋 场景一：网页内容抓取与分析

**目标**: 打开目标网页 → 截图观察 → 提取 DOM → 分析内容

```mermaid
sequenceDiagram
    participant Agent as 🤖 AI Agent
    participant MCP as 🔧 Auto Web Agent MCP

    Agent->>MCP: browser_list_sessions
    MCP-->>Agent: 返回可用会话列表
    Agent->>MCP: browser_navigate(session_id, url)
    MCP-->>Agent: 已导航到目标 URL
    Agent->>MCP: browser_screenshot(session_id)
    MCP-->>Agent: 返回页面截图（base64 PNG）
    Agent->>MCP: browser_get_dom(session_id)
    MCP-->>Agent: 返回完整 HTML
    Note over Agent: 分析 DOM 结构，提取关键数据
```

**工具调用顺序**:

1. `browser_list_sessions` → 获取可用的 session_id
2. `browser_navigate` → 导航到目标页面
3. `browser_screenshot` → 截图确认页面加载完成
4. `browser_get_dom` → 获取 HTML 进行数据提取

---

### 📋 场景二：多标签页并行数据采集

**目标**: 在同一会话中打开多个页面，逐个切换并采集数据

```mermaid
sequenceDiagram
    participant Agent as 🤖 AI Agent
    participant MCP as 🔧 Auto Web Agent MCP

    Agent->>MCP: browser_open_tab(session_id, url_1)
    MCP-->>Agent: target_id_1
    Agent->>MCP: browser_open_tab(session_id, url_2)
    MCP-->>Agent: target_id_2
    Agent->>MCP: browser_focus_tab(session_id, target_id_1)
    MCP-->>Agent: 已切换焦点
    Agent->>MCP: browser_exec_js(session_id, "抓取数据脚本")
    MCP-->>Agent: 页面 1 数据
    Agent->>MCP: browser_focus_tab(session_id, target_id_2)
    MCP-->>Agent: 已切换焦点
    Agent->>MCP: browser_exec_js(session_id, "抓取数据脚本")
    MCP-->>Agent: 页面 2 数据
    Agent->>MCP: browser_close_tab(session_id, target_id_1)
    Agent->>MCP: browser_close_tab(session_id, target_id_2)
```

---

### 📋 场景三：自动化登录与 Cookie 提取

**目标**: 创建新会话 → 导航到登录页 → 输入凭证 → 提取 Cookie

```mermaid
sequenceDiagram
    participant Agent as 🤖 AI Agent
    participant MCP as 🔧 Auto Web Agent MCP

    Agent->>MCP: browser_create_session(id="login_task", headless=true, stealth=true)
    MCP-->>Agent: 会话已创建
    Agent->>MCP: browser_navigate(session_id, "https://example.com/login")
    MCP-->>Agent: 已导航
    Agent->>MCP: browser_screenshot(session_id)
    MCP-->>Agent: 登录页截图（确认页面结构）
    Agent->>MCP: browser_click(session_id, x=400, y=300)
    MCP-->>Agent: 已点击用户名输入框
    Agent->>MCP: browser_input(session_id, text="my_username")
    MCP-->>Agent: 已输入用户名
    Agent->>MCP: browser_click(session_id, x=400, y=360)
    MCP-->>Agent: 已点击密码输入框
    Agent->>MCP: browser_input(session_id, text="my_password")
    MCP-->>Agent: 已输入密码
    Agent->>MCP: browser_click(session_id, x=400, y=420)
    MCP-->>Agent: 已点击登录按钮
    Agent->>MCP: browser_get_cookies(session_id)
    MCP-->>Agent: 返回登录后的 Cookies
    Agent->>MCP: browser_stop_session(session_id)
    MCP-->>Agent: 会话已停止
```

---

### 📋 场景四：系统监控与告警

**目标**: 定期检查系统状态，发现异常会话自动处理

```mermaid
sequenceDiagram
    participant Agent as 🤖 AI Agent
    participant MCP as 🔧 Auto Web Agent MCP

    Agent->>MCP: system_stats
    MCP-->>Agent: 系统资源使用情况
    Note over Agent: 检查 CPU/内存是否过高
    Agent->>MCP: system_health_check
    MCP-->>Agent: 所有会话健康状态
    Note over Agent: 发现 unhealthy 会话
    Agent->>MCP: browser_stop_session(crashed_session_id)
    MCP-->>Agent: 已停止异常会话
    Agent->>MCP: browser_create_session(同参数重建)
    MCP-->>Agent: 新会话已创建
```

---

### 📋 场景五：规则链动态管理 + 工具自注册

**目标**: 通过 MCP 创建新的公共 API 规则链，并立即以 MCP 工具形式调用

```mermaid
sequenceDiagram
    participant Agent as 🤖 AI Agent
    participant MCP as 🔧 Auto Web Agent MCP

    Agent->>MCP: listRuleChain(keywords="public_api")
    MCP-->>Agent: 当前公共 API 列表
    Agent->>MCP: saveRuleChain(id="public_api_ip_lookup", body={规则链DSL})
    MCP-->>Agent: save ok
    Note over MCP: Callbacks.OnNew 自动触发<br/>public_api_ip_lookup 注册为 MCP 工具
    Agent->>MCP: executeRuleChain(id="public_api_ip_lookup", inMessage={ip:"8.8.8.8"})
    MCP-->>Agent: 返回 IP 查询结果
    Note over Agent: 也可直接用工具名调用：
    Agent->>MCP: public_api_ip_lookup(ip="1.1.1.1")
    MCP-->>Agent: 返回 IP 查询结果
```

---

## 📎 附录

### 工具速查表

| # | 工具名 | 分类 | 必要参数 | 说明 |
|:-:|:-------|:-----|:---------|:-----|
| 1 | `browser_list_sessions` | 会话管理 | 无 | 列出所有活跃会话 |
| 2 | `browser_session_info` | 会话管理 | `session_id` | 获取会话详情 |
| 3 | `browser_create_session` | 会话管理 | `session_id` | 创建新浏览器会话 |
| 4 | `browser_stop_session` | 会话管理 | `session_id` | 停止浏览器会话 |
| 5 | `browser_navigate` | 页面操作 | `session_id`, `url` | 导航到指定 URL |
| 6 | `browser_screenshot` | 页面操作 | `session_id` | 截取页面截图 |
| 7 | `browser_exec_js` | 页面操作 | `session_id`, `code` | 执行 JavaScript |
| 8 | `browser_get_dom` | 页面操作 | `session_id` | 获取 DOM 快照 |
| 9 | `browser_get_cookies` | 页面操作 | `session_id` | 获取页面 Cookies |
| 10 | `browser_click` | 交互操作 | `session_id`, `x`, `y` | 模拟鼠标点击 |
| 11 | `browser_input` | 交互操作 | `session_id`, `text` | 模拟键盘输入 |
| 12 | `browser_list_tabs` | 标签页 | `session_id` | 列出所有标签页 |
| 13 | `browser_open_tab` | 标签页 | `session_id` | 打开新标签页 |
| 14 | `browser_close_tab` | 标签页 | `session_id`, `target_id` | 关闭标签页 |
| 15 | `browser_focus_tab` | 标签页 | `session_id`, `target_id` | 切换标签页焦点 |
| 16 | `system_stats` | 系统监控 | 无 | 获取系统运行时统计 |
| 17 | `system_health_check` | 系统监控 | 无 | 检查会话健康状态 |
| 18 | `listRuleChain` | 规则链 | 无 | 列出规则链 |
| 19 | `saveRuleChain` | 规则链 | `id`, `body` | 保存/更新规则链 |
| 20 | `deleteRuleChain` | 规则链 | `id` | 删除规则链 |
| 21 | `executeRuleChain` | 规则链 | `id`, `inMessage` | 执行规则链 |
| N | `public_api_*` | 动态工具 | 视规则链定义而定 | 自动注册的公共 API |
| N | `<组件类型>` | 动态工具 | 视组件定义而定 | 自动注册的 RuleGo 组件 |

### 错误码参考

| 错误信息 | 原因 | 解决方案 |
|:---------|:-----|:---------|
| `浏览器管理器未初始化` | WebHubRPA 模块未启动 | 检查服务配置，确保 Rod 相关配置正确 |
| `session_id 不能为空` | 未提供会话 ID | 先调用 `browser_list_sessions` 获取可用 ID |
| `会话 xxx 不存在或已停止` | 会话已停止或未创建 | 调用 `browser_create_session` 创建新会话 |
| `RPC 客户端尚未注入` | 会话未启用 JS RPC | 确保会话配置启用了 JS RPC 功能 |
| `rule chain not found` | 规则链 ID 不存在 | 调用 `listRuleChain` 确认可用规则链 |
| `id is required` | 缺少必要的 ID 参数 | 检查请求参数完整性 |

---

> 📌 **文档来源**: 本文档基于 Auto Web Agent 源码分析生成
> ([mcp.go](../../internal/service/mcp.go),
> [mcp_browser_tools.go](../../internal/service/mcp_browser_tools.go),
> [mcp_system_tools.go](../../internal/service/mcp_system_tools.go))，
> 与实际代码保持同步。
