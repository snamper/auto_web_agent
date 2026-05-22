<!--
  文件: http-api.md
  功能: Auto Web Agent HTTP API 完整接口文档
  涵盖: 所有 REST API 端点的完整列表，按模块分组
  数据来源: internal/router/http.go 和 internal/router/webhubrpa_http.go
  维护: 新增 API 路由后需同步更新本文档
  更新: 2026-05-22
-->

---
关键字: REST API, HTTP, 接口文档, sessions, tabs, rpc, screenshot, navigate, click, input, rules, components, mcp, proxy, risk, media, environments, cores, tasks, accounts, credentials, network, tunnel, events, webhook
---

<div align="center">

# 🔌 Auto Web Agent HTTP API

**完整接口文档 · RESTful 风格 · 按模块分组**

[![API Version](https://img.shields.io/badge/API-v1-00ADD8?style=flat-square)](.)
[![Port](https://img.shields.io/badge/Port-9537-FF6B35?style=flat-square)](.)
[![JSON](https://img.shields.io/badge/Format-JSON-8B5CF6?style=flat-square)](.)
[![Auth](https://img.shields.io/badge/Auth-JWT%20%7C%20API_Key-4285F4?style=flat-square)](.)

</div>

---

## 📖 目录

- [通用说明](#-通用说明)
- [认证方式](#-认证方式)
- [会话管理](#-会话管理-sessions)
- [JS RPC 远程调用](#-js-rpc-远程调用)
- [标签页管理](#-标签页管理-tabs)
- [Tab 保活池](#-tab-保活池-tab-pool)
- [页面检查](#-页面检查-inspect)
- [代理管理](#-代理管理-proxies)
- [风控中心](#-风控中心-risk)
- [媒体渠道](#-媒体渠道-media)
- [浏览器环境](#-浏览器环境-environments)
- [指纹内核](#-指纹内核-cores)
- [定时任务](#-定时任务-tasks)
- [账号矩阵](#-账号矩阵-accounts)
- [凭证管理](#-凭证管理-credentials)
- [虚拟组网](#-虚拟组网-network)
- [隧道管理](#-隧道管理-tunnel)
- [系统管理](#-系统管理-system)
- [事件日志](#-事件日志-events)
- [RuleGo 原生](#-rulego-原生)
- [MCP 协议](#-mcp-协议)
- [其他 API](#-其他-api)

---

## 📋 通用说明

### 基础信息

| 项目 | 值 |
|------|------|
| **基础路径** | `/api/v1` |
| **WebHubRPA 路径** | `/api/v1/webhubrpa` |
| **媒体路径** | `/api/v1/media` |
| **网络路径** | `/api/v1/network` |
| **隧道路径** | `/api/v1/tunnel` |
| **默认端口** | `9537` |
| **数据格式** | `application/json` |
| **字符编码** | `UTF-8` |

### API 架构

<!-- API 模块划分架构图 -->
```mermaid
graph LR
    subgraph 接入层["🔌 接入层"]
        HTTP["HTTP REST API<br/>:9537"]
        WS["WebSocket<br/>推流/事件"]
        MCP_EP["MCP SSE<br/>AI Agent"]
    end

    subgraph RuleGo原生["📦 RuleGo 原生 API"]
        Rules["规则链<br/>/rules"]
        Components["组件<br/>/components"]
        Logs["日志<br/>/logs"]
        Locales["国际化<br/>/locales"]
    end

    subgraph WebHubRPA["🤖 WebHubRPA API"]
        Sessions["会话<br/>/sessions"]
        Tabs["标签页<br/>/tabs"]
        RPC["RPC<br/>/rpc"]
        Proxies["代理<br/>/proxies"]
        Risk["风控<br/>/risk"]
        Media["媒体<br/>/media"]
        Tasks["任务<br/>/tasks"]
    end

    subgraph 基础设施["🏗️ 基础设施 API"]
        Env["环境<br/>/environments"]
        Cores["内核<br/>/cores"]
        Network["组网<br/>/network"]
        Tunnel["隧道<br/>/tunnel"]
        System["系统<br/>/system"]
    end

    HTTP --> RuleGo原生
    HTTP --> WebHubRPA
    HTTP --> 基础设施
    WS --> Sessions
    MCP_EP --> Rules
```

### 通用响应格式

```json
// 成功响应
{
  "code": 200,
  "msg": "success",
  "data": { ... }
}

// 错误响应
{
  "code": 400,
  "msg": "error message",
  "data": null
}
```

---

## 🔐 认证方式

### JWT Token 认证

```bash
# 1. 登录获取 Token
curl -X POST http://localhost:9537/api/v1/login \
  -H "Content-Type: application/json" \
  -m 10 \
  -d '{"username": "admin", "password": "admin"}'

# 2. 携带 Token 访问 API
curl http://localhost:9537/api/v1/webhubrpa/sessions \
  -H "Authorization: Bearer <token>" \
  -m 10
```

### API Key 认证

```bash
# 直接使用配置文件中的 apiKey
curl http://localhost:9537/api/v1/webhubrpa/sessions \
  -H "Authorization: Bearer 2af255ea5618467d914c67a8beeca31d" \
  -m 10
```

> 💡 当 `require_auth = false` 时，所有请求以默认用户（admin）身份操作，无需认证。

---

## 🖥️ 会话管理 /sessions

> **路径前缀**: `/api/v1/webhubrpa/sessions`
>
> 浏览器会话的完整生命周期管理，包括创建、启停、交互操作和屏幕捕获。

### 生命周期

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/sessions` | 创建新浏览器会话 |
| **GET** | `/sessions` | 获取所有会话列表 |
| **GET** | `/sessions/:sessionId` | 获取指定会话详情 |
| **DELETE** | `/sessions/:sessionId` | 销毁会话（释放资源） |
| **POST** | `/sessions/:sessionId/stop` | 暂停会话（保留状态） |
| **POST** | `/sessions/:sessionId/start` | 恢复已暂停的会话 |
| **POST** | `/sessions/:sessionId/restart` | 重启会话 |

### 页面交互

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/sessions/:sessionId/navigate` | 导航到指定 URL |
| **POST** | `/sessions/:sessionId/click` | 点击页面元素 |
| **POST** | `/sessions/:sessionId/drag` | 拖拽操作 |
| **POST** | `/sessions/:sessionId/input` | 输入文本 |
| **POST** | `/sessions/:sessionId/key` | 按键操作 |
| **POST** | `/sessions/:sessionId/keypress` | 按键操作（别名） |
| **POST** | `/sessions/:sessionId/action` | 复合动作执行 |

### 屏幕捕获

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/sessions/:sessionId/screenshot` | 截取当前页面截图 |
| **GET** | `/sessions/:sessionId/screenshot` | 截取当前页面截图（GET） |
| **GET** | `/sessions/:sessionId/screencast` | 实时画面推流（WebSocket 升级） |
| **GET** | `/sessions/:sessionId/cached-frame` | 获取缓存的最后一帧（零 CDP 调用） |
| **GET** | `/sessions/:sessionId/stream-diagnostics` | 帧流诊断（帧率/补帧比例） |

### RPA 触发

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/sessions/:sessionId/rpa/trigger` | 触发规则链执行 |

### Stealth 管理

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/sessions/:sessionId/reload-js` | 重载初始化 JS 脚本 |
| **POST** | `/sessions/:sessionId/reload-stealth` | 重载 Stealth 反检测脚本 |

### 会话配置

| 方法 | 路径 | 说明 |
|------|------|------|
| **PUT** | `/sessions/:sessionId/config` | 更新会话配置 |
| **POST** | `/sessions/:sessionId/config/patch` | 增量更新配置（支持已暂停会话） |
| **PUT** | `/sessions/:sessionId/sort-group` | 更新排序和分组 |

### 进程诊断

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/sessions/:sessionId/stderr` | 获取 stderr 尾部（崩溃诊断） |
| **GET** | `/stats` | 获取全局会话统计 |

### 指纹验证

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/sessions/:sessionId/fingerprint/validate` | 验证指纹伪装质量 |

### Cookie 管理

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/sessions/:sessionId/cookies` | 获取会话 Cookie |
| **GET** | `/sessions/:sessionId/cdp-cookies` | 获取 CDP 级 Cookie |
| **POST** | `/sessions/:sessionId/cdp-cookies` | 设置 CDP 级 Cookie |
| **DELETE** | `/sessions/:sessionId/cdp-cookies` | 清除 CDP 级 Cookie |
| **GET** | `/sessions/:sessionId/cdp-cookies/export` | 导出 Cookie |
| **POST** | `/sessions/:sessionId/cdp-cookies/import` | 导入 Cookie |
| **POST** | `/sessions/:sessionId/cdp-cookies/transfer` | Cookie 迁移（跨会话） |
| **POST** | `/sessions/:sessionId/cdp-cookies/snapshot` | Cookie 快照到代理池 |

### 会话克隆与搜索

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/sessions/:sessionId/clone` | 克隆会话 |
| **POST** | `/sessions/:sessionId/tags` | 设置会话标签 |
| **GET** | `/tags` | 获取所有标签列表 |
| **POST** | `/session-search` | 多维度搜索会话 |

### 认证状态

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/sessions/:sessionId/auth` | 获取会话认证状态 |

---

## ⚡ JS RPC 远程调用

> **路径前缀**: `/api/v1/webhubrpa/sessions/:sessionId/rpc`
>
> 通过 CDP 注入的 RPC 客户端，在浏览器页面内执行 JS 函数调用。

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/rpc/call` | 调用已注册的 JS 函数 |
| **POST** | `/rpc/execjs` | 执行任意 JS 代码 |
| **GET** | `/rpc/actions` | 获取已注册函数列表 |
| **POST** | `/rpc/inject` | 手动注入 RPC 客户端 |
| **GET** | `/rpc/pending` | JS 端 HTTP 轮询获取待执行命令 |
| **POST** | `/rpc/result` | JS 端 HTTP 回传执行结果 |

### 示例

```bash
# 执行任意 JS 代码
curl -X POST http://localhost:9537/api/v1/webhubrpa/sessions/SESSION_ID/rpc/execjs \
  -H "Content-Type: application/json" \
  -m 30 \
  -d '{
    "script": "return document.title"
  }'

# 调用已注册函数
curl -X POST http://localhost:9537/api/v1/webhubrpa/sessions/SESSION_ID/rpc/call \
  -H "Content-Type: application/json" \
  -m 30 \
  -d '{
    "action": "nami_chat",
    "params": {"message": "你好"}
  }'
```

---

## 📑 标签页管理 /tabs

> **路径前缀**: `/api/v1/webhubrpa/sessions/:sessionId/tabs`
>
> 管理会话内的多标签页。

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/tabs` | 获取会话所有标签页列表 |
| **POST** | `/tabs` | 新建标签页 |
| **DELETE** | `/tabs/:targetId` | 关闭指定标签页 |
| **PUT** | `/tabs/:targetId/focus` | 聚焦到指定标签页 |
| **PUT** | `/tabs/:targetId/activate` | 激活指定标签页 |

---

## 🏊 Tab 保活池 /tab-pool

> **路径前缀**: `/api/v1/webhubrpa/sessions/:sessionId/tab-pool`
>
> 预热标签页池，支持长期保活、批量管理和精确操作。

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/tab-pool` | 预热新 Tab（加入池） |
| **GET** | `/tab-pool` | 获取池中所有 Tab 列表 |
| **POST** | `/tab-pool/:alias/eval` | 在指定 Tab 执行 JS |
| **GET** | `/tab-pool/:alias/html` | 获取指定 Tab 页面 HTML |
| **POST** | `/tab-pool/:alias/reload` | 重载指定 Tab |
| **POST** | `/tab-pool/:alias/navigate` | Tab 级精确导航 |
| **DELETE** | `/tab-pool/:alias` | 关闭池中指定 Tab |
| **GET** | `/tab-pool/:alias/screenshot` | 指定 Tab 截图 |
| **POST** | `/tab-pool-cookies` | 向 Tab 注入 Cookie |
| **GET** | `/tab-pool/:alias/xhr` | 查询 XHR 捕获数据 |
| **POST** | `/tab-pool/:alias/inject-js` | 向 Tab 注入 JS 脚本 |
| **POST** | `/tab-pool/:alias/activate` | 激活池中 Tab |
| **POST** | `/tab-pool/:alias/restart` | 手动重启 Tab |
| **POST** | `/tab-pool-probe` | 手动触发 Tab 探活 |

---

## 🔍 页面检查 /inspect

> **路径前缀**: `/api/v1/webhubrpa/sessions/:sessionId`
>
> DOM 快照、网络流量捕获、XHR 自动拦截等页面级检查能力。

### DOM 与对话框

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/dom` | 获取 DOM 快照 |
| **POST** | `/dialog` | 处理页面对话框（确认/取消/输入） |

### 网络流量

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/network/start` | 开始网络流量捕获 |
| **POST** | `/network/stop` | 停止网络流量捕获 |
| **GET** | `/network/logs` | 获取网络请求日志 |
| **POST** | `/network/chat-patterns` | 设置聊天 API 响应拦截模式 |
| **GET** | `/network/chat-response` | 获取最后一条聊天响应 |
| **POST** | `/network/chat-response/clear` | 清除聊天响应缓存 |

### XHR/Fetch 自动捕获

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/xhr` | 查询 XHR 捕获数据（支持 url/regex 过滤） |
| **GET** | `/xhr/stats` | 获取 XHR 收集器统计 |
| **POST** | `/xhr/drain` | 取出并清空 XHR 缓冲区 |
| **POST** | `/xhr/start` | 手动启动 XHR 收集器 |
| **POST** | `/xhr/stop` | 手动停止 XHR 收集器 |

---

## 🌐 代理管理 /proxies

> **路径前缀**: `/api/v1/webhubrpa/proxies`
>
> 代理池的完整 CRUD、批量操作、健康检测和速度测试。

### 基础 CRUD

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/proxies` | 获取所有代理列表 |
| **POST** | `/proxies` | 添加/更新代理 |
| **DELETE** | `/proxies` | 删除代理 |

### 批量操作

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/proxies/batch` | 批量导入代理 |
| **POST** | `/proxies/status` | 批量更新代理状态 |
| **DELETE** | `/proxies/group` | 按分组批量清理 |

### 检测与统计

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/proxies/check` | 单个代理连通性检测 |
| **GET** | `/proxies/stats` | 代理池全局统计 |
| **GET** | `/proxies/groups` | 获取代理分组列表 |
| **POST** | `/proxies/speedtest` | 批量速度测试 |
| **POST** | `/proxies/iphealth` | IP 健康检测 |

### 代理桥接与协议转换

> **路径前缀**: `/api/v1/webhubrpa/proxy`

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/proxy/parse` | 代理协议解析 |
| **POST** | `/proxy/import/clash` | 导入 Clash 订阅 |
| **POST** | `/proxy/import/uri` | 导入 URI 格式代理 |
| **GET** | `/proxy/bridges` | 获取桥接列表 |
| **DELETE** | `/proxy/bridges/:bridgeId` | 关闭桥接 |
| **POST** | `/proxy/heal` | 代理绑定自愈 |
| **GET** | `/proxy/heal/status` | 自愈状态查询 |
| **GET** | `/proxy/bridge-binary/status` | Xray/sing-box 二进制状态 |
| **POST** | `/proxy/bridge-binary/download` | 下载桥接二进制 |

---

## 🛡️ 风控中心 /risk

> **路径前缀**: `/api/v1/webhubrpa`
>
> 多维度风控检测、认证探测、网络分析和代理健康。

### 会话级风控

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/sessions/:sessionId/risk/detect` | 运行风控检测 |
| **GET** | `/sessions/:sessionId/risk/status` | 获取风控状态 |
| **POST** | `/sessions/:sessionId/risk/auth-cascade` | 认证级联探测 |

### 会话级网络分析

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/sessions/:sessionId/risk/network/start` | 启动风控网络捕获 |
| **POST** | `/sessions/:sessionId/risk/network/stop` | 停止风控网络捕获 |
| **GET** | `/sessions/:sessionId/risk/network/live` | 实时网络流量 |

### 资源拦截

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/sessions/:sessionId/risk/resource-block` | 获取资源拦截配置 |
| **POST** | `/sessions/:sessionId/risk/resource-block` | 更新资源拦截配置 |

### 全局风控

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/risk/cdp-discover` | CDP 端点发现 |
| **POST** | `/risk/proxy-health` | 代理健康检测 |
| **GET** | `/risk/proxy-health/status` | 代理健康状态 |
| **GET** | `/risk/presets` | 获取风控预设列表 |
| **POST** | `/risk/presets` | 保存风控预设 |
| **DELETE** | `/risk/presets/:presetId` | 删除风控预设 |

---

## 📱 媒体渠道 /media

> **路径前缀**: `/api/v1/media`
>
> 多平台社交媒体统一管理：账号登录、互动操作、内容发布、数据查询。

### 平台管理

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/platforms` | 获取支持的媒体平台列表 |

### 账号登录

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/account/login` | 账号密码登录 |
| **POST** | `/account/qrlogin` | 扫码登录 |
| **GET** | `/account/check/:sessionId` | 检测登录状态 |
| **GET** | `/account/info/:sessionId` | 获取账号信息 |
| **GET** | `/account/stats/:sessionId` | 获取账号统计 |
| **GET** | `/account/captcha/:sessionId` | 检测验证码 |
| **GET** | `/account/cookies/:sessionId` | 导出 Cookie |

### 互动操作

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/interact` | 执行互动操作（点赞/评论/关注/转发） |

### 内容发布

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/publish` | 发布内容（图文/视频/文章） |

### 数据查询

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/works/:sessionId` | 获取作品列表 |
| **GET** | `/comments/:sessionId` | 获取评论列表 |
| **GET** | `/dashboard/:sessionId` | 获取数据面板 |

---

## 🌍 浏览器环境 /environments

> **路径前缀**: `/api/v1/webhubrpa`
>
> 浏览器提供商、环境库和驱动管理。

### 提供商管理

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/providers` | 获取所有浏览器提供商 |
| **POST** | `/providers` | 添加浏览器提供商 |
| **DELETE** | `/providers/:providerId` | 删除浏览器提供商 |
| **POST** | `/providers/detect` | 自动检测系统浏览器 |

### 环境管理

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/environments` | 获取所有浏览器环境 |
| **POST** | `/environments` | 创建浏览器环境 |
| **PUT** | `/environments/:envId` | 更新浏览器环境 |
| **DELETE** | `/environments/:envId` | 删除浏览器环境 |

### 驱动注册表

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/drivers` | 获取所有支持的浏览器驱动元信息 |

---

## 🔧 指纹内核 /cores

> **路径前缀**: `/api/v1/webhubrpa/cores` 和 `/api/v1/webhubrpa/cores-ops`
>
> 指纹浏览器内核的安装、扫描、下载和版本管理。

### 内核 CRUD

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/cores` | 获取已安装内核列表 |
| **POST** | `/cores` | 保存内核配置 |
| **DELETE** | `/cores/:coreId` | 删除内核 |
| **POST** | `/cores/:coreId/default` | 设为默认内核 |

### 内核操作（/cores-ops）

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/cores-ops/scan` | 自动扫描系统安装的内核 |
| **POST** | `/cores-ops/validate` | 验证内核路径有效性 |
| **GET** | `/cores-ops/releases` | 获取可下载版本列表 |
| **POST** | `/cores-ops/download` | 下载指定版本内核 |
| **GET** | `/cores-ops/sources` | 获取下载源列表 |

---

## ⏰ 定时任务 /tasks

> **路径前缀**: `/api/v1/webhubrpa/tasks`
>
> Cron 定时任务的创建、管理和执行日志。

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/tasks` | 获取所有定时任务 |
| **POST** | `/tasks` | 创建定时任务 |
| **PUT** | `/tasks/:taskId` | 更新定时任务 |
| **DELETE** | `/tasks/:taskId` | 删除定时任务 |
| **POST** | `/tasks/:taskId/trigger` | 手动触发执行 |
| **GET** | `/tasks/:taskId/logs` | 获取执行日志 |

---

## 👤 账号矩阵 /accounts

> **路径前缀**: `/api/v1/webhubrpa/accounts`
>
> 多账号矩阵管理。

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/accounts` | 获取所有账号 |
| **POST** | `/accounts` | 创建账号 |
| **PUT** | `/accounts/:accountId` | 更新账号 |
| **DELETE** | `/accounts/:accountId` | 删除账号 |

---

## 🔑 凭证管理 /credentials

> **路径前缀**: `/api/v1/webhubrpa/credentials`
>
> 会话登录凭证的缓存与管理。

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/credentials` | 获取所有凭证 |
| **POST** | `/credentials` | 添加/更新凭证 |
| **PUT** | `/credentials/:sessionId` | 更新指定会话凭证 |
| **DELETE** | `/credentials/:sessionId` | 删除指定会话凭证 |

---

## 🌐 虚拟组网 /network

> **路径前缀**: `/api/v1/network`
>
> EasyTier 虚拟组网管理，实现跨节点互联。

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/create` | 创建虚拟网络 |
| **POST** | `/update` | 更新网络配置 |
| **POST** | `/delete` | 删除虚拟网络 |
| **GET** | `/list` | 获取网络列表 |
| **GET** | `/detect` | 检测 EasyTier 安装状态 |
| **GET** | `/status` | 获取网络状态 |
| **POST** | `/download` | 下载 EasyTier 二进制 |
| **POST** | `/start` | 启动虚拟网络 |
| **POST** | `/stop` | 停止虚拟网络 |
| **POST** | `/restart` | 重启虚拟网络 |
| **POST** | `/auto-start` | 切换自动启动 |
| **GET** | `/peers` | 获取节点列表 |
| **GET** | `/health` | 健康检查 |

---

## 🔗 隧道管理 /tunnel

> **路径前缀**: `/api/v1/tunnel`
>
> Cloudflare Tunnel 隧道管理，实现安全的外网访问。

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/start` | 启动隧道 |
| **POST** | `/stop` | 停止隧道 |
| **GET** | `/status` | 获取隧道状态 |

---

## ⚙️ 系统管理 /system

> **路径前缀**: `/api/v1/webhubrpa`
>
> 系统级服务管理、健康监控和浏览器检测。

### 系统服务

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/system/service/status` | 获取系统服务状态 |
| **POST** | `/system/service/install` | 安装系统服务 |
| **POST** | `/system/service/start` | 启动系统服务 |
| **POST** | `/system/service/stop` | 停止系统服务 |
| **GET** | `/system/doctor` | 系统健康审计 |
| **GET** | `/system/log-switches` | 获取日志开关配置 |
| **PUT** | `/system/log-switches` | 更新日志开关 |

### 健康监控

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/supervisor/health` | Supervisor 健康状态 |
| **GET** | `/supervisor/loadguard` | 负载保护统计 |
| **GET** | `/health/sessions` | 所有会话健康检查 |

### 浏览器检测

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/browsers` | 获取已检测的浏览器列表 |
| **POST** | `/browsers/refresh` | 刷新浏览器检测 |

### 平台管理

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/platforms` | 获取平台配置列表 |
| **GET** | `/platforms/:platformId/scripts` | 获取平台脚本列表 |

### 窗口分组

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/groups` | 获取窗口分组列表 |
| **POST** | `/groups` | 创建分组 |
| **PUT** | `/groups/:groupName` | 更新分组 |
| **DELETE** | `/groups/:groupName` | 删除分组 |

---

## 📡 事件日志 /events

> **路径前缀**: `/api/v1/webhubrpa/events`
>
> 实时事件推送和历史日志查询。

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/events/ws` | WebSocket 实时事件推送 |
| **GET** | `/events` | 查询历史事件日志 |

---

## 📦 RuleGo 原生

> **路径前缀**: `/api/v1`
>
> RuleGo 框架原生的规则链、组件和日志管理 API。

### 组件管理

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/components` | 获取所有组件列表 |
| **GET** | `/shared-nodes` | 获取共享组件列表 |
| **GET** | `/marketplace/components` | 组件市场列表 |
| **GET** | `/marketplace/chains` | 规则链市场列表 |

### 动态组件

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/dynamic-components` | 获取自定义动态组件列表 |
| **GET** | `/dynamic-components/:id` | 获取动态组件 DSL |
| **POST** | `/dynamic-components/:id` | 安装/升级动态组件 |
| **DELETE** | `/dynamic-components/:id` | 卸载动态组件 |

### 规则链管理

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/rules` | 获取所有规则链列表 |
| **GET** | `/rules/:id` | 获取规则链 DSL |
| **GET** | `/rules/:id/latest` | 获取最新修改的规则链 |
| **POST** | `/rules/:id` | 保存/更新规则链 |
| **DELETE** | `/rules/:id` | 删除规则链 |
| **POST** | `/rules/:id/base` | 保存规则链附加信息 |
| **POST** | `/rules/:id/config/:varType` | 保存规则链配置 |

### 规则链执行

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/rules/:id/execute/:msgType` | 执行规则链（同步等待结果） |
| **POST** | `/rules/:id/notify/:msgType` | 上报数据到规则链（异步） |
| **POST** | `/rules/:id/operate/:type` | 部署/下线规则链 |

### 日志管理

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/logs/debug` | 获取节点调试日志 |
| **GET** | `/logs/runs` | 获取运行日志列表 |
| **DELETE** | `/logs/runs` | 删除运行日志 |

### 国际化

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/locales` | 获取语言包 |
| **POST** | `/locales` | 保存语言包 |

### 认证

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/login` | 用户登录（返回 JWT Token） |

---

## 🤖 MCP 协议

> **路径前缀**: `/api/v1/mcp/:apiKey`
>
> MCP (Model Context Protocol) SSE 端点，供 AI Agent 调用。

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/mcp/:apiKey/sse` | SSE 长连接（事件流） |
| **POST** | `/mcp/:apiKey/message` | 发送 MCP 消息 |

### MCP 配置

```ini
[mcp]
enable = true
load_components_as_tool = true   # 组件 → MCP 工具
load_chains_as_tool = true       # 规则链 → MCP 工具
load_apis_as_tool = true         # API → MCP 工具
```

### 连接示例

```
SSE 端点: http://localhost:9537/api/v1/mcp/2af255ea5618467d914c67a8beeca31d/sse
```

---

## 🔧 其他 API

### RPA HTTP 工作流

> **路径前缀**: `/api/v1/webhubrpa/rpa_http`

| 方法 | 路径 | 说明 |
|------|------|------|
| **POST** | `/rpa_http/execute` | 执行 RPA HTTP 工作流脚本 |
| **POST** | `/rpa_http/save` | 保存 RPA 计划 |

### RPA Agent 指挥

> **路径前缀**: `/api/v1/webhubrpa/rpa_agent`

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/rpa_agent/ws/:agentId` | WebSocket 代理（Agent 实时通信） |
| **POST** | `/rpa_agent/invoke` | 调用 Agent 执行任务 |

### 远控 PoC 实验

> **路径前缀**: `/api/v1/webhubrpa/sessions/:sessionId/remote-poc`

| 方法 | 路径 | 说明 |
|------|------|------|
| **GET** | `/remote-poc/state` | 获取远控状态 |
| **GET** | `/remote-poc/metrics` | 获取远控指标 |
| **POST** | `/remote-poc/reset` | 重置远控指标 |

---

## 📊 API 端点统计

<!-- 按模块统计 API 端点数量 -->

| 模块 | 端点数 | 说明 |
|------|:------:|------|
| 会话管理 | 30+ | 生命周期 + 交互 + 截图 + Cookie |
| JS RPC | 6 | 远程 JS 调用 |
| 标签页 | 5 | 多 Tab 管理 |
| Tab 保活池 | 14 | 预热池管理 |
| 页面检查 | 12 | DOM/网络/XHR |
| 代理管理 | 18 | 代理池 + 桥接 |
| 风控中心 | 12 | 检测/拦截/预设 |
| 媒体渠道 | 12 | 登录/互动/发布 |
| 浏览器环境 | 9 | 提供商/环境/驱动 |
| 指纹内核 | 9 | 内核 CRUD + 下载 |
| 定时任务 | 6 | CRUD + 触发 |
| 账号矩阵 | 4 | CRUD |
| 凭证管理 | 4 | CRUD |
| 虚拟组网 | 12 | EasyTier 管理 |
| 隧道管理 | 3 | Cloudflare Tunnel |
| 系统管理 | 12 | 服务/健康/检测 |
| 事件日志 | 2 | WebSocket + 历史 |
| RuleGo 原生 | 18 | 规则链/组件/日志 |
| MCP 协议 | 2 | SSE + 消息 |
| 其他 | 5 | RPA/Agent/PoC |
| **合计** | **~190** | — |

---

<div align="center">

**🔌 Auto Web Agent HTTP API — 190+ 端点，覆盖浏览器自动化的每一个细节**

</div>
