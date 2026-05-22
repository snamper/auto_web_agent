<div align="center">

# 🌐 Auto Web Agent

**专为 AI 打造的智能 Web 处理引擎**

*指纹浏览器 · MCP 协议 · 19 个 AI 对话平台 · 14 个社交渠道 · 25+ Public API · RuleGo 规则编排*

<br/>

[![Go](https://img.shields.io/badge/Go-1.24+-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://go.dev/)
[![Vue](https://img.shields.io/badge/Vue-3.5-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white)](https://vuejs.org/)
[![MCP](https://img.shields.io/badge/MCP-Protocol-8B5CF6?style=for-the-badge)](https://modelcontextprotocol.io/)
[![RuleGo](https://img.shields.io/badge/Powered_by-RuleGo-FF6B35?style=for-the-badge)](https://github.com/rulego/rulego)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue?style=for-the-badge)](LICENSE)

<p>
  <a href="README.md">English</a> · <a href="README_ZH.md">中文</a>
</p>

</div>

---

<div align="center">

### 🎯 让 AI Agent 拥有真实浏览器和全网数据能力

**一句话**：Auto Web Agent 是一个让 AI 像人一样操作浏览器、对话、采集、调用 API 的全栈 Web 处理引擎。

</div>

> **不是传统 RPA，不是简单爬虫，不是 API 网关。** Auto Web Agent 是第一个将 **指纹浏览器 + 规则引擎 + AI 对话聚合 + MCP 协议 + 社交渠道矩阵** 融为一体的 AI 专属 Web 处理平台。

---

<!-- 核心能力卡片 -->
<table>
<tr>
<td align="center">🛡️<br/><b>指纹浏览器</b><br/><sub>多引擎反检测</sub></td>
<td align="center">🧠<br/><b>19 个 AI 平台</b><br/><sub>无需 API Key</sub></td>
<td align="center">🌐<br/><b>15 个 MCP 工具</b><br/><sub>AI Agent 原生控制</sub></td>
<td align="center">📡<br/><b>14 个社交渠道</b><br/><sub>一键采集发布</sub></td>
</tr>
<tr>
<td align="center">🔌<br/><b>25+ Public API</b><br/><sub>资讯/金融/工具</sub></td>
<td align="center">⚡<br/><b>实时画面推流</b><br/><sub>WebSocket 毫秒级</sub></td>
<td align="center">🔗<br/><b>RuleGo 编排</b><br/><sub>零代码自动化</sub></td>
<td align="center">🏗️<br/><b>1000+ 组件</b><br/><sub>IoT/AI/ETL 即插即用</sub></td>
</tr>
</table>

---

## 📖 项目定位

**Auto Web Agent** 解决的核心问题是：**AI Agent 需要一个真实的、可控的、不被检测的浏览器环境来完成 Web 任务。**

传统方案的痛点：

| 痛点 | 传统方案 | Auto Web Agent |
|:-----|:---------|:---------------|
| 浏览器被检测 | Puppeteer/Playwright 被秒封 | ✅ 内置指纹浏览器，多引擎反检测 |
| AI 需要 API Key | 每个平台单独注册付费 | ✅ Web 登录复用，无需 API Key |
| 数据采集被封 | IP 封禁、验证码拦截 | ✅ 代理池 + 指纹轮换 + 行为模拟 |
| 工具太分散 | RPA + 爬虫 + API 各一套 | ✅ 统一引擎，一站式解决 |
| AI 无法控制浏览器 | 需要自建桥接层 | ✅ MCP 协议原生支持 |

---

## 🛡️ 指纹浏览器（核心特色）

Auto Web Agent 内置完整的**指纹浏览器**能力，这是与普通 RPA 工具的根本差异：

### 支持的指纹浏览器引擎

| 引擎 | 类型 | 特点 | 适用场景 |
|:-----|:-----|:-----|:---------|
| **内置 Stealth** | go-rod + 反检测注入 | 零配置、开箱即用、自动注入反指纹脚本 | 日常 AI 对话、轻量采集 |
| **AdsPower** | 商业指纹浏览器 | 独立浏览器配置文件、Canvas/WebGL/WebRTC 完整伪装 | 多账号矩阵、严格反检测 |
| **如意浏览器 (RuyiHub)** | 国产指纹浏览器 | 硬件级指纹伪装、一机多开 | 国内平台矩阵运营 |
| **自定义 CDP** | 任意 CDP 浏览器 | 对接任意支持 CDP 的浏览器或远程调试实例 | 已有浏览器环境复用 |
| **Browserless** | 云端无头浏览器 | 按需启动、弹性扩展 | 大规模并发任务 |
| **WebDriver BiDi** | W3C 标准协议 | 下一代浏览器自动化标准、双向通信 | 新一代浏览器（Chrome 130+）|

### 反检测能力

```
┌─────────────────────────────────────────────────────────┐
│                   反检测技术栈                            │
├─────────────────────────────────────────────────────────┤
│  ✅ Navigator 指纹伪装    ✅ Canvas 指纹随机化            │
│  ✅ WebGL 渲染器伪装      ✅ WebRTC IP 泄露防护           │
│  ✅ User-Agent 轮换池     ✅ 时区/语言/地理位置伪装        │
│  ✅ 屏幕分辨率随机化      ✅ 字体指纹混淆                  │
│  ✅ AudioContext 伪装     ✅ Battery API 模拟              │
│  ✅ CDP 检测绕过          ✅ Headless 特征消除              │
│  ✅ iframe 权限隔离       ✅ 鼠标轨迹人性化模拟            │
└─────────────────────────────────────────────────────────┘
```

### 代理池管理

- **多协议支持**: HTTP / HTTPS / SOCKS5
- **自动轮换**: 按会话 / 按请求 / 按时间策略切换
- **健康检测**: 自动检测代理可用性，淘汰失效节点
- **批量导入**: 支持 TXT / CSV / API 批量导入代理
- **速度测试**: 内置代理延迟和带宽测试
- **会话绑定**: 每个浏览器会话独立代理，互不干扰

---

## 🏗️ 系统架构

```mermaid
graph TB
    subgraph 客户端["🖥️ 客户端"]
        User["👤 用户 / Sky Tower 控制台"]
        Agent["🤖 AI Agent<br/>Claude / Cursor / Claw / Hermes"]
    end

    subgraph 接入层["🔌 接入层"]
        MCP["MCP SSE 协议"]
        HTTP["HTTP REST API"]
        WS["WebSocket 实时推流"]
    end

    subgraph 引擎["🦀 Auto Web Agent 引擎"]
        WebHub["🌐 WebHub 引擎<br/>多协议浏览器控制"]
        Fingerprint["🛡️ 指纹管理<br/>反检测 + 代理池"]
        RuleGo["🔗 RuleGo 引擎<br/>规则链编排"]
        MCPSvc["🔧 MCP 服务<br/>工具动态注册"]
        Matrix["📡 渠道矩阵<br/>AI + 社交聚合"]
        PublicAPI["🔌 Public API<br/>25+ 分类数据源"]
    end

    subgraph 外部["☁️ 外部服务"]
        Chrome["🌍 指纹浏览器集群<br/>Stealth / AdsPower / RuyiHub"]
        AIPlatform["🧠 19 个 AI 平台<br/>ChatGPT / DeepSeek / Kimi / 豆包..."]
        SocialPlatform["📱 14 个社交渠道<br/>小红书 / Twitter / 抖音..."]
        DataAPI["📊 Public API 数据源<br/>热搜 / 金融 / 安全..."]
    end

    User --> HTTP
    User --> WS
    Agent --> MCP
    Agent --> HTTP

    MCP --> MCPSvc
    HTTP --> RuleGo
    HTTP --> WebHub
    WS --> WebHub

    WebHub --> Fingerprint
    Fingerprint --> Chrome
    MCPSvc --> RuleGo
    Matrix --> AIPlatform
    Matrix --> SocialPlatform
    RuleGo --> PublicAPI
    PublicAPI --> DataAPI
```

---

## 🧠 AI 对话聚合（19 个平台）

**核心优势**：无需 API Key，通过 Web 登录复用各平台会话。AI Agent 可通过 MCP 或 RPC 调用任意平台。

| 平台 | 前缀 | 核心能力 | 模型切换 |
|:------|:-----|:---------|:--------:|
| **ChatGPT** | `chatgpt_` | 对话 / 新建会话 / 状态检测 | ✅ |
| **Claude** | `claude_` | 对话 / 新建会话 / 状态检测 | ✅ |
| **DeepSeek** | `deepseek_` | 对话 / 新建会话 / 深度思考 | ✅ |
| **Gemini** | `gemini_` | 对话 / 流式输出 / 新建会话 | ✅ |
| **豆包** | `doubao_` | 对话 / 会话管理 / 模型切换 | ✅ |
| **Kimi** | `kimi_` | 对话 / 长文本 / 搜索增强 | ✅ |
| **通义千问** | `qwen_` | 对话 / 代码 / 多模态 | ✅ |
| **文心一言** | `wenxin_` | 对话 / 创作 / 模型切换 | ✅ |
| **智谱清言** | `glm_` | 对话 / 知识库 / 模型切换 | ✅ |
| **Grok** | `grok_` | 对话 / 实时搜索 | - |
| **Perplexity** | `perplexity_` | 搜索式对话 / 引用溯源 | - |
| **讯飞星火** | `spark_` | 对话 / 语音 | - |
| **腾讯元宝** | `yuanbao_` | 对话 / 多模态 / 模型切换 | ✅ |
| **阶跃星辰** | `longcat_` | 对话 / 长上下文 | - |
| **小米 MiMo** | `xiaomimo_` | 对话 / 推理 / 模型切换 | ✅ |
| **Copilot** | `copilot_` | 对话 / 搜索增强 | - |
| **Coze** | `coze_` | 对话 / Bot 编排 | - |
| **MiniMax** | `minimax_` | 对话 / 音视频 | - |
| **百川** | `baichuan_` | 对话 / 知识增强 | - |

**统一调用接口**：

```javascript
// 通过 MCP exec_js 调用任意 AI 平台
browser_exec_js(session_id, "return await doubao_chat({message: '分析这段代码的性能问题'})")

// 所有平台共享相同的调用模式
<前缀>_chat({message})      // 发送对话
<前缀>_check_login()        // 检查登录状态
<前缀>_status()             // 获取运行状态
<前缀>_new_chat()           // 新建会话
```

---

## 📡 社交渠道矩阵（14 个渠道）

| 渠道 | 前缀 | 核心能力 |
|:-----|:-----|:---------|
| **小红书** | `xhs_` | 搜索 / 笔记详情 / 评论 / 个人主页 / 智能提取 / 人工互动模拟 |
| **Twitter / X** | `twitter_` | 内容获取 / 登录检测 / 状态监控 |
| **微博** | `weibo_` | 内容获取 / 热搜 / 登录检测 |
| **抖音** | `douyin_` | 视频数据 / 登录检测 / 状态监控 |
| **B站** | `bilibili_` | 视频信息 / 弹幕 / 登录检测 |
| **YouTube** | `youtube_` | 视频数据 / 频道信息 / 内容获取 |
| **LinkedIn** | `linkedin_` | 职位 / 人脉 / 内容获取 |
| **Reddit** | `reddit_` | 帖子 / 评论 / 社区数据 |
| **GitHub** | `github_` | 仓库 / Issue / PR / 趋势 |
| **微信公众号** | `wechat_` | 文章采集 / 登录检测 |
| **小宇宙** | `xiaoyuzhou_` | 播客数据 / 内容获取 |
| **Exa 搜索** | `exa_` | 语义搜索 / 内容提取 |
| **RSS** | `rss_` | 订阅源解析 / 内容获取 |
| **论坛/通用** | `forum_` | 通用网页内容提取 |

---

## 🔌 MCP 协议集成

AI Agent（Claude / Cursor / Claw / Hermes）通过 MCP SSE 协议连接后，获得 **21 个固定工具 + N 个动态工具**。

### 接入方式

```
MCP SSE:     http://<HOST>:9537/api/v1/mcp/<API_KEY>/sse
MCP Message: http://<HOST>:9537/api/v1/mcp/<API_KEY>/message
```

### 客户端配置

```json
{
  "mcpServers": {
    "auto-web-agent": {
      "url": "http://your-server:9537/api/v1/mcp/your-api-key/sse"
    }
  }
}
```

### 多服务器并行（服务地址池）

多个实例同时注册，AI Agent 可**并行调用所有服务器**：

```json
{
  "mcpServers": {
    "awa-ai":      { "url": "https://ai-server:9537/api/v1/mcp/key1/sse" },
    "awa-crawler": { "url": "https://crawler:9537/api/v1/mcp/key2/sse" },
    "awa-local":   { "url": "http://localhost:9537/api/v1/mcp/key3/sse" }
  }
}
```

### 工具总览

| 分类 | 数量 | 工具 |
|:-----|:----:|:-----|
| 浏览器会话 | 4 | list_sessions / session_info / create_session / stop_session |
| 页面操作 | 5 | navigate / screenshot / exec_js / get_dom / get_cookies |
| 交互操作 | 2 | click / input |
| 标签页管理 | 4 | list_tabs / open_tab / close_tab / focus_tab |
| 系统监控 | 2 | system_stats / health_check |
| 规则链管理 | 4 | listRuleChain / saveRuleChain / deleteRuleChain / executeRuleChain |
| Public API | N | `public_api_*` 规则链自动注册 |
| RuleGo 组件 | 1000+ | 所有组件自动注册（可配置排除） |

### 动态工具注册机制

```
规则链新建 → 自动注册为 MCP 工具 → AI Agent 立即可调用
规则链更新 → 自动更新工具定义 → 零停机
规则链删除 → 自动注销工具 → 实时生效
组件安装   → 自动注册新工具
组件卸载   → 自动注销工具
```

---

## 🔌 Public API（25+ 分类）

所有 `public_api_*` 前缀的规则链自动注册为 MCP 工具 + REST API，无需代码：

| 分类 | 说明 | 示例 |
|:-----|:-----|:-----|
| 📰 资讯热搜 | 各平台热榜 | 微博热搜 / 知乎热榜 / 百度热点 |
| 💰 金融行情 | 实时行情 | 股票报价 / 汇率 / 加密货币 |
| 🛠️ 开发工具 | 开发辅助 | IP 查询 / DNS / 端口扫描 / Whois |
| 🔒 安全漏洞 | 安全情报 | CVE 数据库 / 漏洞通告 |
| 🔍 搜索引擎 | 多源搜索 | 聚合搜索 / 学术搜索 |
| 🎨 设计素材 | 创意资源 | 图片 / 图标 / 配色方案 |
| 📚 知识学术 | 知识查询 | 百科 / 学术论文 / 翻译 |
| 🎬 娱乐影音 | 娱乐数据 | 音乐 / 电影 / 动漫 |
| 🍽️ 美食生活 | 生活服务 | 菜谱 / 营养 / 天气 |
| 🏛️ 政府数据 | 公开数据 | 统计数据 / 政策文件 |

**设计理念**：一个节点 + N 个规则链 JSON = N 个平台 API + N 个 MCP Tool + N 个 REST 接口。**新增平台只需新增一个规则链 JSON，零代码修改。**

---

## ⚡ 实时画面推流

WebSocket 推送实时浏览器画面到前端控制台，毫秒级同步：

- **帧缓存优先**：<3 秒内的缓存帧直接返回，零 CDP 开销
- **自适应帧率**：1-30 FPS 可配置，自动适配网络带宽
- **远程交互**：鼠标/键盘/滚轮事件实时转发到浏览器
- **多 Tab 切换**：支持实时切换观察不同标签页
- **录屏回放**：支持画面帧历史回放

---

## 🖥️ Sky Tower 管理控制台

基于 Vue 3 + Vite + TailwindCSS 4 的现代化管理界面：

| 功能模块 | 说明 |
|:---------|:-----|
| 📊 实例工作台 | 所有浏览器会话的统一管理、启停、监控 |
| 🖥️ 实时画面 | WebSocket 实时浏览器画面，支持远程鼠标/键盘操作 |
| 🔗 规则链编辑器 | 拖拽式可视化节点编排 |
| 🔌 MCP 工具中心 | 完整的工具文档 + 在线测试 |
| 🌐 Public API 中心 | 25+ 分类 API 卡片 + 参数表单 + 实时测试 |
| 🤖 AI 矩阵管理 | 19 个 AI 平台会话管理、一键启动 |
| 🛡️ 指纹环境管理 | 浏览器指纹配置文件、内核版本管理 |
| 🔄 代理池管理 | 代理导入/检测/轮换策略配置 |
| 👥 账号矩阵 | 多账号管理、凭证加密存储 |
| 📋 定时任务 | Cron 任务管理、手动触发 |
| 📊 事件日志 | WebSocket 实时日志 + 历史查询 |
| 🌍 EasyTier 组网 | P2P 虚拟网络组建、跨网段访问 |

---

## 🚀 快速开始

### 环境要求

| 依赖 | 版本 | 用途 |
|:-----|:-----|:-----|
| Go | 1.24+ | 后端编译 |
| Node.js | 18+ | 前端构建 |
| Chrome/Chromium | Latest | 浏览器自动化 |
| MySQL | 8.0+ | 数据存储（可选 SQLite） |

### 1. 编译后端

```bash
cd cmd/server

# 最小编译
go build .

# 全功能编译（含 AI / IoT / ETL 扩展组件）
go build -tags "with_extend,with_ai,with_ci,with_iot,with_etl" .
```

<details>
<summary>📋 编译标签说明</summary>

| 标签 | 说明 |
|:-----|:-----|
| `with_extend` | [rulego-components](https://github.com/rulego/rulego-components) 扩展组件 |
| `with_ai` | [rulego-components-ai](https://github.com/rulego/rulego-components-ai) AI 组件 |
| `with_ci` | [rulego-components-ci](https://github.com/rulego/rulego-components-ci) CI/CD 组件 |
| `with_iot` | [rulego-components-iot](https://github.com/rulego/rulego-components-iot) IoT 组件 |
| `with_etl` | [rulego-components-etl](https://github.com/rulego/rulego-components-etl) ETL 组件 |

</details>

### 2. 构建前端

```bash
cd sky_tower_vue
npm install
npm run build
```

### 3. 启动服务

```bash
./server -c="./config.conf"
```

| 服务 | 地址 |
|:-----|:-----|
| Sky Tower 控制台 | `http://localhost:9537/sky_tower/` |
| RuleGo 编辑器 | `http://localhost:9537/editor/` |
| MCP SSE 端点 | `http://localhost:9537/api/v1/mcp/<apiKey>/sse` |
| HTTP API | `http://localhost:9537/api/v1/` |

---

## ⚙️ 核心配置

<details>
<summary>📋 config.conf 完整配置说明</summary>

```ini
# ======== 基础配置 ========
data_dir = ./data
server = :9537
default_username = admin
debug = true

# ======== 浏览器引擎 ========
rod_data_dir = ./data/rod
rod_max_sessions = 10          # 最大并发会话数
rod_stealth = true             # 反指纹检测模式
rod_screencast_fps = 2         # 推流帧率
rod_screencast_quality = 50    # 推流质量
rod_heartbeat_interval = 30    # 心跳检测间隔(秒)
rod_max_auto_recovery = 3      # 崩溃自动恢复次数
rod_matrix_auto_launch = true  # 启动时自动启动 AI 矩阵

# ======== MCP 服务 ========
[mcp]
enable = true
load_components_as_tool = true  # 组件 → MCP 工具
load_chains_as_tool = true      # 规则链 → MCP 工具
load_apis_as_tool = true        # API → MCP 工具

# ======== 用户认证 ========
require_auth = false
jwt_secret_key = your-secret-key
jwt_expire_time = 43200000

[users]
admin = admin,your-api-key
```

</details>

---

## 🚢 部署方式

### Docker

```bash
docker run -d \
  --name auto-web-agent \
  -p 9537:9537 \
  -v ./data:/app/data \
  auto-web-agent:latest
```

### Systemd

```ini
[Unit]
Description=Auto Web Agent
After=network.target

[Service]
ExecStart=/opt/auto-web-agent/server -c=/opt/auto-web-agent/config.conf
WorkingDirectory=/opt/auto-web-agent
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Supervisor

```ini
[program:auto-web-agent]
command=/opt/auto-web-agent/server -c=/opt/auto-web-agent/config.conf
directory=/opt/auto-web-agent
autostart=true
autorestart=true
stdout_logfile=/var/log/auto-web-agent.log
```

---

## 🤔 与竞品对比

| 能力 | Auto Web Agent | 传统 RPA | Puppeteer/Playwright | API 网关 |
|:-----|:-:|:-:|:-:|:-:|
| 指纹浏览器 | ✅ 多引擎 | ❌ | ❌ | N/A |
| MCP 协议原生 | ✅ | ❌ | ❌ | ❌ |
| 19 个 AI 平台聚合 | ✅ 无需 Key | ❌ | ❌ | ⚠️ 需 Key |
| 反检测绕过 | ✅ 内置 | ❌ | ⚠️ 需插件 | N/A |
| 实时画面推流 | ✅ WebSocket | ⚠️ VNC | ❌ | N/A |
| Public API 自动注册 | ✅ 零代码 | ❌ | ❌ | ⚠️ 需开发 |
| 社交渠道矩阵 | ✅ 14 个 | ⚠️ 需定制 | ⚠️ 需脚本 | ❌ |
| 规则引擎编排 | ✅ RuleGo | ⚠️ 有限 | ❌ | ❌ |
| 1000+ 扩展组件 | ✅ | ⚠️ | ❌ | ❌ |
| 多租户隔离 | ✅ | ⚠️ | ❌ | ✅ |

---

## 🗺️ 路线图

- [x] WebHub 多协议浏览器引擎（go-rod + BiDi）
- [x] MCP 协议集成 + 工具动态注册
- [x] 19 个 AI 对话平台聚合
- [x] 14 个社交渠道矩阵
- [x] Public API 25+ 分类（1050+ 个接口）
- [x] 指纹浏览器多引擎支持
- [x] 实时画面推流 + 远程交互
- [x] 代理池管理 + 自动轮换
- [x] Sky Tower 管理控制台
- [ ] WebMCP 2.0（Chrome 150+）
- [ ] 插件市场 / Skill 商店
- [ ] 更多 AI 平台（Llama / Mistral）
- [ ] 分布式多节点集群
- [ ] 移动端 App

---

## 🤝 贡献指南

欢迎贡献！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'feat: 新增某某功能'`)
4. 推送分支 (`git push origin feature/amazing-feature`)
5. 创建 Pull Request

---

## 📚 完整文档

| 文档 | 说明 |
|:-----|:-----|
| 📖 [MCP 工具完整参考](docs/mcp-tools.md) | 21 个固定工具 + 动态工具注册，含参数/示例/返回值 |
| 🧠 [AI 对话平台集成](docs/ai-platforms.md) | 19 个 AI 平台的 RPC 接口、调用示例、模型列表 |
| 📡 [社交渠道矩阵](docs/social-channels.md) | 14 个社交渠道的采集/互动/发布接口详解 |
| 🔌 [Public API 目录](docs/public-api.md) | 25+ 分类 API、规则链创建指南、节点配置说明 |
| 🛡️ [指纹浏览器指南](docs/fingerprint-browser.md) | 6 种引擎、反检测技术栈、代理池管理 |
| 🔗 [HTTP REST API](docs/http-api.md) | 全部 API 端点索引（会话/RPC/标签页/代理/风控/媒体等） |
| 🚢 [部署运维手册](docs/deployment.md) | 编译/配置/部署/验证/故障排查/性能优化 |

### MCP Skill 包

| 包 | 说明 |
|:---|:-----|
| [skytower-mcp](skills/skytower-mcp/) | MCP 工具合集 Skill（供 AI Agent 引用） |
| [skytower-claw-plugin](skills/skytower-claw-plugin/) | Claw 插件包（含服务地址池配置） |

---

## 📜 许可证

基于 Apache License 2.0 开源。RuleGo Editor 仅用于学习，商用请联系授权。

---

## 📞 联系我们

<div align="center">

<img src="screenshots/qq-group-qrcode.jpg" width="280" alt="QQ 群二维码"/>

**QQ 群: 779187495** · **QQ: 76007400**

扫码或搜索群号加入 Auto Web Agent 交流群

</div>

---

<div align="center">

**[⬆ 回到顶部](#-auto-web-agent)**

Built with ❤️ by the Auto Web Agent Team

📧 QQ: 76007400

</div>
