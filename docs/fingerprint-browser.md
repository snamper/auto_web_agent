<!--
  文件: fingerprint-browser.md
  功能: Auto Web Agent 指纹浏览器模块完整技术文档
  涵盖: 浏览器引擎接入、反检测技术栈、代理池管理、指纹环境配置、内核版本管理
  维护: 与 internal/webhub/ 下的源码保持同步
  更新: 2026-05-22
-->

---
关键字: 指纹浏览器, fingerprint, anti-detect, 反检测, stealth, AdsPower, RuyiHub, 如意浏览器, Browserless, CDP, WebDriver BiDi, Canvas, WebGL, WebRTC, User-Agent, 代理池, proxy pool, SOCKS5, 多开, 多账号, 反爬, bot detection, headless
---

<div align="center">

# 🛡️ Auto Web Agent 指纹浏览器

**多引擎 · 内核级反检测 · 代理池管理 · 指纹环境编排**

[![Go Version](https://img.shields.io/badge/Go-1.24+-00ADD8?style=flat-square&logo=go)](https://go.dev/)
[![Chrome](https://img.shields.io/badge/Chrome-146+-4285F4?style=flat-square&logo=google-chrome)](https://www.google.com/chrome/)
[![CDP](https://img.shields.io/badge/CDP-1.3-FF6B35?style=flat-square)](https://chromedevtools.github.io/devtools-protocol/)
[![BiDi](https://img.shields.io/badge/WebDriver_BiDi-0.6-8B5CF6?style=flat-square)](https://w3c.github.io/webdriver-bidi/)

</div>

---

## 📖 目录

- [架构概览](#-架构概览)
- [浏览器引擎](#-浏览器引擎)
- [反检测技术栈](#-反检测技术栈)
- [代理池管理](#-代理池管理)
- [指纹环境配置](#-指纹环境配置)
- [内核版本管理](#-内核版本管理)
- [最佳实践](#-最佳实践)

---

## 🏗️ 架构概览

<!-- Mermaid 架构图：指纹浏览器模块整体架构 -->
```mermaid
graph TB
    subgraph 客户端["🖥️ 客户端"]
        API["HTTP API"]
        MCP["MCP 协议"]
        WS["WebSocket 推流"]
    end

    subgraph 引擎层["🔧 浏览器引擎层"]
        Rod["go-rod 引擎<br/>CDP 协议"]
        BiDi["WebDriver BiDi<br/>Firefox/RuyiPage"]
        AdsPower["AdsPower API<br/>商业指纹浏览器"]
        Browserless["Browserless<br/>云端浏览器池"]
        CustomCDP["自定义 CDP<br/>任意 Chromium"]
    end

    subgraph 反检测层["🛡️ 反检测层"]
        Stealth["Stealth JS 注入<br/>12 项伪装"]
        KernelFP["内核级指纹<br/>C++ 57 项补丁"]
        FPConfig["指纹环境配置<br/>UA/Canvas/WebGL"]
        AutoIP["IP 自动编排<br/>时区/语言推导"]
    end

    subgraph 代理层["🌐 代理管理层"]
        ProxyPool["代理池<br/>多协议轮换"]
        HealthCheck["健康检测<br/>延迟/可用性"]
        Bridge["代理桥接<br/>Xray/sing-box"]
        Binding["会话绑定<br/>IP 一致性"]
    end

    subgraph 浏览器["🌍 浏览器实例"]
        Chrome["Chrome/Chromium"]
        Cloak["CloakBrowser<br/>指纹浏览器"]
        RuyiPage["RuyiPage<br/>Firefox 定制"]
        Remote["远程 CDP 实例"]
    end

    API --> Rod
    API --> BiDi
    MCP --> Rod
    WS --> Rod

    Rod --> Stealth
    Rod --> Chrome
    Rod --> Cloak
    Rod --> CustomCDP
    BiDi --> RuyiPage
    AdsPower --> Remote

    Stealth --> Chrome
    KernelFP --> Cloak
    FPConfig --> RuyiPage
    AutoIP --> FPConfig

    ProxyPool --> Chrome
    ProxyPool --> Cloak
    ProxyPool --> RuyiPage
    HealthCheck --> ProxyPool
    Bridge --> ProxyPool
    Binding --> ProxyPool
```

---

## 🔧 浏览器引擎

Auto Web Agent 支持 **6 种浏览器引擎**，覆盖从基础自动化到高强度反检测的全场景需求。

### 引擎对比总览

<!-- 六种引擎的能力对比矩阵 -->

| 特性 | 内置 Stealth | CloakBrowser | RuyiPage | 自定义 CDP | AdsPower | Browserless |
|------|:---:|:---:|:---:|:---:|:---:|:---:|
| **协议** | CDP | CDP | BiDi | CDP | API+CDP | CDP |
| **指纹级别** | JS 注入 | C++ 内核 | C++ 内核 | JS 注入 | 内核级 | 无 |
| **反检测强度** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐ |
| **推流** | ✅ CDP 事件 | ✅ CDP 事件 | ⚠️ 截图轮询 | ✅ CDP 事件 | ⚠️ API | ✅ CDP 事件 |
| **多 Tab** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **自动下载** | — | ✅ GitHub | ✅ GitHub | — | ❌ 商业 | ❌ 云端 |
| **适用场景** | 基础爬虫 | 多账号管理 | Firefox 指纹 | 已有浏览器 | 团队协作 | 大规模并发 |
| **成本** | 免费 | 免费开源 | 免费开源 | 免费 | 付费订阅 | 付费/自建 |

---

### 1️⃣ 内置 Stealth 模式

> **定位**: 默认引擎，零配置即可使用，适合大多数自动化场景

<!-- 内置 Stealth：基于 go-rod + 增强型 JS 注入的反检测方案 -->

**技术原理**: 使用本地 Chrome/Chromium 浏览器，通过 `page.EvalOnNewDocument()` 在页面加载前注入 12 项反检测 JS 脚本（详见 [反检测技术栈](#-反检测技术栈)）。

**配置方式**:

```ini
# config.conf — 启用内置 Stealth
rod_stealth = true
```

**创建会话**:

```bash
# 使用默认 Stealth 模式创建会话
curl -X POST http://localhost:9537/api/v1/webhubrpa/sessions \
  -H "Content-Type: application/json" \
  -m 30 \
  -d '{
    "name": "stealth-session",
    "stealth": true,
    "headless": false
  }'
```

**适用场景**:
- 通用网页数据采集
- 中低强度反爬平台（百度、今日头条等）
- 开发调试与功能测试

**局限性**:
- JS 层面伪装可被高级指纹检测识别（如 fingerprint.com 深度检测）
- Canvas/WebGL 只做了渲染器字符串伪装，未修改实际渲染管线

---

### 2️⃣ CloakBrowser（fingerprint-chromium）

> **定位**: 开源内核级指纹浏览器，适合高强度反检测场景

<!-- CloakBrowser: 基于 Chromium 源码修改的 C++ 级指纹浏览器 -->

**技术原理**: 基于 Chromium 146 源码深度定制，在 C++ 层面修改了 **57 项**指纹相关 API，包括 Canvas 渲染管线、WebGL 着色器、AudioContext 采样等。核心特性：

- **确定性指纹种子**: `--fingerprint=<seed>` 参数控制，同 seed 生成完全相同的设备身份
- **平台伪装**: `--fingerprint-platform=windows` 在 Linux 服务器上伪装 Windows 环境
- **自动下载**: 支持从 GitHub Releases 一键下载安装

**配置方式**:

```json
// 创建会话时指定 CloakBrowser 驱动
{
  "name": "cloak-session",
  "driver": "cloakbrowser",
  "fingerprint_core": {
    "seed": "my-unique-seed",
    "platform": "windows",
    "lang": "en-US",
    "timezone": "America/New_York"
  }
}
```

**自动下载安装**:

```bash
# 扫描已安装的内核
curl -X POST http://localhost:9537/api/v1/webhubrpa/cores-ops/scan -m 30

# 获取可用版本列表
curl http://localhost:9537/api/v1/webhubrpa/cores-ops/releases -m 30

# 一键下载指定版本
curl -X POST http://localhost:9537/api/v1/webhubrpa/cores-ops/download \
  -H "Content-Type: application/json" \
  -m 120 \
  -d '{"tag": "v146.0.7680.153"}'
```

**默认安装路径**:

| 平台 | 路径 |
|------|------|
| Linux | `/opt/AntlerCloakBrowser/CloakBrowser` |
| macOS | `/Applications/CloakBrowser.app/Contents/MacOS/CloakBrowser` |
| Windows | `C:\Program Files\AntlerCloakBrowser\CloakBrowser.exe` |

---

### 3️⃣ RuyiPage（如意浏览器）

> **定位**: 基于 Firefox 定制的指纹浏览器，使用 WebDriver BiDi 协议

<!-- RuyiPage: Firefox 内核的 BiDi 协议指纹浏览器 -->

**技术原理**: 基于 Firefox 源码修改，通过 WebDriver BiDi 协议控制。与 Chromium 系指纹浏览器互补，提供不同的浏览器指纹特征。

**配置方式**:

```json
{
  "name": "ruyi-session",
  "driver": "ruyipage",
  "env_props": {
    "fingerprint_config": {
      "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:151.0) Gecko/20100101 Firefox/151.0",
      "timezone": "Asia/Shanghai",
      "language": "zh-CN",
      "canvas_noise": true,
      "disable_webrtc": true
    },
    "launch_config": {
      "headless": false,
      "load_mode": "eager"
    }
  }
}
```

**注意事项**:
- BiDi 协议推流使用截图轮询模式，延迟略高于 CDP 事件驱动
- 部分 CDP 特有功能（如 Network.requestIntercepted）在 BiDi 中不可用
- 适合需要 Firefox 指纹特征的场景（某些平台对 Chrome 指纹检测更严格）

---

### 4️⃣ 自定义 CDP 连接

> **定位**: 连接任意已运行的 Chromium 实例，适合已有浏览器环境

<!-- 自定义 CDP: 通过 WebSocket 连接任意 Chromium 远程调试端口 -->

**配置方式**:

```json
{
  "name": "custom-cdp-session",
  "driver": "custom_cdp",
  "env_props": {
    "ws_endpoint": "ws://127.0.0.1:9222/devtools/browser/xxx-xxx"
  }
}
```

**使用场景**:
- 连接 Docker 容器内的 Chromium
- 复用已有的 Chrome 远程调试实例
- 连接第三方浏览器管理平台

---

### 5️⃣ AdsPower 集成

> **定位**: 商业指纹浏览器，适合团队协作和大规模多账号管理

<!-- AdsPower: 通过 HTTP API 管理浏览器实例，获取 CDP 连接 -->

**配置方式**:

```json
{
  "name": "adspower-session",
  "driver": "adspower",
  "provider_config": {
    "api_url": "http://127.0.0.1:50325",
    "profile_id": "jxxxxxx"
  }
}
```

**工作流程**:
1. 调用 AdsPower API 启动指定 Profile 的浏览器实例
2. 获取返回的 CDP WebSocket 地址
3. 通过 CDP 协议接管控制

---

### 6️⃣ Browserless 云端浏览器

> **定位**: 云端浏览器池，适合大规模并发和无状态任务

<!-- Browserless: 远程无头浏览器即服务 -->

**配置方式**:

```json
{
  "name": "browserless-session",
  "driver": "browserless",
  "provider_config": {
    "api_url": "https://chrome.browserless.io",
    "api_key": "your-api-key"
  }
}
```

---

## 🛡️ 反检测技术栈

Auto Web Agent 提供 **15+ 项**反检测技术，分为 **JS 注入级**和**内核级**两个层次。

### 反检测技术矩阵

<!-- 反检测技术的完整覆盖列表，对应 stealth_enhanced.go 中的 12 项 + 内核级补丁 -->

| # | 检测项 | JS 注入 (Stealth) | 内核级 (CloakBrowser) | 说明 |
|---|--------|:---:|:---:|------|
| 1 | `navigator.webdriver` | ✅ | ✅ | 隐藏自动化标志 |
| 2 | `chrome.runtime` | ✅ | ✅ | 伪装 Chrome 扩展 API |
| 3 | `navigator.plugins` | ✅ | ✅ | 5 个真实 Chrome 内置插件 |
| 4 | `navigator.mimeTypes` | ✅ | ✅ | PDF 相关 MIME 类型 |
| 5 | `navigator.languages` | ✅ | ✅ | 可配置语言环境 |
| 6 | `Permissions.query` | ✅ | ✅ | 与 Notification.permission 一致 |
| 7 | WebGL 渲染器 | ⚠️ 字符串伪装 | ✅ 管线修改 | WebGL Vendor/Renderer |
| 8 | `cdc_` 属性清理 | ✅ | ✅ | ChromeDriver 通信指纹 |
| 9 | `hardwareConcurrency` | ✅ | ✅ | CPU 核数伪装 |
| 10 | `deviceMemory` | ✅ | ✅ | 设备内存伪装 |
| 11 | iframe contentWindow | ✅ | ✅ | 子框架环境一致性 |
| 12 | `Function.toString` | ✅ | ✅ | 原生函数签名防护 |
| 13 | Canvas 指纹 | ❌ | ✅ | 渲染管线级噪音注入 |
| 14 | AudioContext 指纹 | ❌ | ✅ | 音频采样噪音注入 |
| 15 | WebRTC IP 泄露 | ⚠️ 策略配置 | ✅ | 内网 IP 泄露防护 |
| 16 | 字体指纹 | ❌ | ✅ | 可枚举字体列表伪装 |
| 17 | 地理位置 | ✅ CDP 覆盖 | ✅ | 经纬度伪装 |

### Stealth 配置细粒度控制

<!-- StealthConfig 结构体允许按需启用/禁用每项伪装 -->

Auto Web Agent 的 Stealth JS 支持**按项开关**，可根据目标平台的检测机制精确配置：

```json
{
  "stealth_config": {
    "hide_webdriver": true,
    "fake_chrome_runtime": true,
    "fake_plugins": true,
    "fake_mime_types": true,
    "fake_languages": true,
    "languages": ["en-US", "en"],
    "fix_permissions": true,
    "fake_webgl": true,
    "webgl_vendor": "Intel Inc.",
    "webgl_renderer": "Intel Iris OpenGL Engine",
    "clean_cdc": true,
    "fake_hardware": true,
    "hardware_concurrency": 8,
    "device_memory": 8,
    "fix_iframe": true,
    "fix_to_string": true
  }
}
```

### 指纹参数自动编排

<!-- fingerprint_params.go: 基于代理 IP 地理信息的自动参数推导 -->

Auto Web Agent 支持根据代理出口 IP 的地理信息**自动推导**一致的指纹参数：

```mermaid
graph LR
    A["代理出口 IP"] --> B["IP 地理定位"]
    B --> C{"国家代码"}
    C --> D["时区推导<br/>US → America/New_York"]
    C --> E["语言推导<br/>US → en-US"]
    C --> F["Accept-Language<br/>en-US,en;q=0.9"]
    D --> G["一致性指纹配置"]
    E --> G
    F --> G
    G --> H["浏览器实例"]
```

**自动编排规则**:

| 国家 | 时区 | 语言 | Accept-Language |
|------|------|------|-----------------|
| 🇨🇳 CN | Asia/Shanghai | zh-CN | zh-CN,zh;q=0.9 |
| 🇺🇸 US | America/New_York | en-US | en-US,en;q=0.9 |
| 🇯🇵 JP | Asia/Tokyo | ja-JP | ja-JP,ja;q=0.9 |
| 🇰🇷 KR | Asia/Seoul | ko-KR | ko-KR,ko;q=0.9 |
| 🇩🇪 DE | Europe/Berlin | de-DE | de-DE,de;q=0.9 |
| 🇧🇷 BR | America/Sao_Paulo | pt-BR | pt-BR,pt;q=0.9 |

> 💡 支持 **47 个国家**的自动推导，完整映射表见 `internal/webhub/fingerprint_params.go`

---

## 🌐 代理池管理

Auto Web Agent 内置完整的代理池管理系统，支持多协议、智能轮换、健康检测和批量导入。

### 代理池架构

<!-- 代理池的完整管理流程 -->

```mermaid
graph TB
    subgraph 导入["📥 代理导入"]
        Manual["手动添加"]
        Batch["批量导入"]
        Clash["Clash 订阅"]
        URI["URI 格式"]
    end

    subgraph 管理["📊 代理管理"]
        Pool["代理池<br/>分组/标签"]
        Health["健康检测<br/>延迟/可用性"]
        Speed["速度测试<br/>带宽/吞吐"]
        Stats["统计面板<br/>成功率/用量"]
    end

    subgraph 分配["🔄 代理分配"]
        Round["轮换策略<br/>随机/顺序/粘性"]
        Session_Bind["会话绑定<br/>IP 一致性"]
        Bridge_Mgr["桥接管理<br/>Xray/sing-box"]
        Heal["自愈机制<br/>自动切换"]
    end

    subgraph 协议["📡 协议支持"]
        HTTP_P["HTTP/HTTPS"]
        SOCKS5_P["SOCKS5"]
        SS["Shadowsocks"]
        VMess["VMess/VLESS"]
    end

    Manual --> Pool
    Batch --> Pool
    Clash --> Pool
    URI --> Pool

    Pool --> Health
    Pool --> Speed
    Pool --> Stats

    Pool --> Round
    Round --> Session_Bind
    Session_Bind --> Bridge_Mgr
    Bridge_Mgr --> Heal

    Bridge_Mgr --> HTTP_P
    Bridge_Mgr --> SOCKS5_P
    Bridge_Mgr --> SS
    Bridge_Mgr --> VMess
```

### 支持的代理协议

| 协议 | 格式 | 认证方式 | 说明 |
|------|------|----------|------|
| HTTP | `http://host:port` | 用户名/密码 | 最通用，兼容性好 |
| HTTPS | `https://host:port` | 用户名/密码 | 加密传输 |
| SOCKS5 | `socks5://host:port` | 用户名/密码 | 支持 UDP，适合 WebRTC |
| Shadowsocks | `ss://method:pass@host:port` | 加密方式 | 需要 Xray 桥接 |
| VMess | `vmess://base64config` | UUID | 需要 Xray 桥接 |
| VLESS | `vless://uuid@host:port` | UUID | 需要 Xray 桥接 |

### 代理池 API

```bash
# 获取所有代理
curl http://localhost:9537/api/v1/webhubrpa/proxies -m 10

# 批量导入代理
curl -X POST http://localhost:9537/api/v1/webhubrpa/proxies/batch \
  -H "Content-Type: application/json" \
  -m 30 \
  -d '{
    "proxies": [
      {"url": "socks5://user:pass@1.2.3.4:1080", "group": "us-pool"},
      {"url": "http://user:pass@5.6.7.8:8080", "group": "jp-pool"}
    ]
  }'

# 健康检测
curl -X POST http://localhost:9537/api/v1/webhubrpa/proxies/check \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"proxy_url": "socks5://user:pass@1.2.3.4:1080"}'

# 速度测试
curl -X POST http://localhost:9537/api/v1/webhubrpa/proxies/speedtest \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"group": "us-pool"}'

# 代理统计
curl http://localhost:9537/api/v1/webhubrpa/proxies/stats -m 10

# 代理分组
curl http://localhost:9537/api/v1/webhubrpa/proxies/groups -m 10

# IP 健康检测
curl -X POST http://localhost:9537/api/v1/webhubrpa/proxies/iphealth \
  -H "Content-Type: application/json" \
  -m 30 \
  -d '{"proxy_url": "socks5://user:pass@1.2.3.4:1080"}'

# 导入 Clash 订阅
curl -X POST http://localhost:9537/api/v1/webhubrpa/proxy/import/clash \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"subscription_url": "https://example.com/clash/sub"}'
```

### 会话绑定与轮换策略

```json
// 创建会话时绑定代理
{
  "name": "us-session",
  "proxy": "socks5://user:pass@1.2.3.4:1080",
  "proxy_group": "us-pool",
  "proxy_rotate": false
}
```

| 策略 | 说明 | 适用场景 |
|------|------|----------|
| **固定绑定** | 会话生命周期内使用同一代理 | 账号登录、保持 IP 一致性 |
| **随机轮换** | 每次导航切换不同代理 | 大规模数据采集 |
| **分组轮换** | 在指定分组内轮换 | 按地区/ISP 分配 |
| **自愈切换** | 代理失效时自动切换备用 | 长时间运行任务 |

---

## 📋 指纹环境配置

### 配置文件结构

<!-- EnvPropsJSON 结构体的完整字段说明 -->

指纹环境配置存储在 `BrowserEnvRecord.PropsJSON` 字段中，采用 JSON 格式：

```json
{
  "ws_endpoint": "ws://127.0.0.1:9222",
  "fingerprint_config": {
    "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 ...",
    "timezone": "America/New_York",
    "language": "en-US",
    "languages": ["en-US", "en"],
    "screen_width": 1920,
    "screen_height": 1080,
    "screen_color_depth": 24,
    "device_pixel_ratio": 1.0,
    "hardware_concurrency": 8,
    "device_memory": 8,
    "webgl_vendor": "Google Inc. (Intel Inc.)",
    "webgl_renderer": "ANGLE (Intel, Mesa Intel(R) UHD Graphics)",
    "canvas_noise": true,
    "canvas_seed": "my-stable-seed",
    "audio_noise": true,
    "disable_webrtc": true,
    "webrtc_policy": "disable_non_proxied_udp",
    "geolocation": {
      "latitude": 40.7128,
      "longitude": -74.0060,
      "accuracy": 100
    },
    "font_list": ["Arial", "Helvetica", "Times New Roman", "Microsoft YaHei"],
    "auto_ip_detect": true,
    "do_not_track": false,
    "platform": "Win32"
  },
  "launch_config": {
    "headless": false,
    "private_mode": false,
    "window_width": 1440,
    "window_height": 900,
    "load_mode": "eager",
    "extra_args": ["--disable-blink-features=AutomationControlled"],
    "extra_prefs": {
      "dom.webdriver.enabled": false
    }
  }
}
```

### 配置字段详解

#### 指纹配置（fingerprint_config）

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `user_agent` | string | 浏览器默认 | 自定义 User-Agent 字符串 |
| `timezone` | string | 系统时区 | IANA 时区标识（如 `Asia/Shanghai`） |
| `language` | string | 系统语言 | 浏览器主语言 |
| `languages` | string[] | 自动生成 | 语言优先级列表 |
| `screen_width` | int | 1920 | 屏幕宽度（px） |
| `screen_height` | int | 1080 | 屏幕高度（px） |
| `screen_color_depth` | int | 24 | 屏幕色深 |
| `device_pixel_ratio` | float | 1.0 | 设备像素比 |
| `hardware_concurrency` | int | 8 | CPU 逻辑核数 |
| `device_memory` | int | 8 | 设备内存（GB） |
| `webgl_vendor` | string | 浏览器默认 | WebGL 厂商字符串 |
| `webgl_renderer` | string | 浏览器默认 | WebGL 渲染器字符串 |
| `canvas_noise` | bool | false | Canvas 画布哈希噪音 |
| `canvas_seed` | string | 自动生成 | Canvas 指纹种子 |
| `audio_noise` | bool | false | AudioContext 噪音 |
| `disable_webrtc` | bool | false | 禁用 WebRTC |
| `webrtc_policy` | string | 浏览器默认 | WebRTC IP 处理策略 |
| `geolocation` | object | nil | 地理位置伪装 |
| `font_list` | string[] | 浏览器默认 | 自定义字体列表 |
| `auto_ip_detect` | bool | false | 基于 IP 自动推导参数 |
| `do_not_track` | bool | false | DNT 标记 |
| `platform` | string | 浏览器默认 | 平台标识 |

#### 启动配置（launch_config）

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `headless` | bool | nil | 无头模式（nil 继承 Session 配置） |
| `private_mode` | bool | false | 隐私/无痕模式 |
| `window_width` | int | 1440 | 初始窗口宽度 |
| `window_height` | int | 900 | 初始窗口高度 |
| `load_mode` | string | normal | 页面加载策略 |
| `extra_args` | string[] | [] | 额外浏览器启动参数 |
| `extra_prefs` | object | {} | 额外浏览器首选项 |

**load_mode 可选值**:

| 值 | 说明 | 适用场景 |
|---|------|----------|
| `normal` | 等待所有资源加载完成 | 需要完整页面渲染 |
| `eager` | DOM 就绪即可 | 大多数自动化操作 |
| `none` | 不等待任何加载 | 仅需 JS 执行环境 |

---

## 🔧 内核版本管理

Auto Web Agent 提供完整的指纹浏览器内核版本管理能力，支持多版本共存、一键下载、自动扫描。

### 内核管理 API

```bash
# 列出已安装内核
curl http://localhost:9537/api/v1/webhubrpa/cores -m 10

# 保存内核配置
curl -X POST http://localhost:9537/api/v1/webhubrpa/cores \
  -H "Content-Type: application/json" \
  -m 30 \
  -d '{
    "name": "CloakBrowser v146",
    "driver": "cloakbrowser",
    "path": "/opt/AntlerCloakBrowser/CloakBrowser",
    "version": "146.0.7680.153"
  }'

# 设为默认内核
curl -X POST http://localhost:9537/api/v1/webhubrpa/cores/core-001/default -m 10

# 自动扫描系统安装的内核
curl -X POST http://localhost:9537/api/v1/webhubrpa/cores-ops/scan -m 30

# 验证内核路径有效性
curl -X POST http://localhost:9537/api/v1/webhubrpa/cores-ops/validate \
  -H "Content-Type: application/json" \
  -m 10 \
  -d '{"path": "/opt/AntlerCloakBrowser/CloakBrowser"}'

# 获取可下载版本列表
curl http://localhost:9537/api/v1/webhubrpa/cores-ops/releases -m 30

# 下载指定版本
curl -X POST http://localhost:9537/api/v1/webhubrpa/cores-ops/download \
  -H "Content-Type: application/json" \
  -m 120 \
  -d '{"tag": "v146.0.7680.153", "driver": "cloakbrowser"}'

# 查看下载源列表
curl http://localhost:9537/api/v1/webhubrpa/cores-ops/sources -m 10
```

### 版本适配策略

<!-- fingerprint_params.go 中的版本适配逻辑 -->

不同 Chromium 版本的指纹参数有差异，系统自动适配：

| 版本范围 | 差异 | 自动处理 |
|----------|------|----------|
| Chrome < 131 | 不支持 `--fingerprint-brand` | 跳过品牌伪装参数 |
| Chrome 131-138 | 支持基础指纹参数 | 启用所有标准参数 |
| Chrome 139-143 | 新增 GPU 自动指纹 | 启用 GPU 伪装 |
| Chrome 144+ | 移除旧版 GPU 参数 | 自动清理 GPU Vendor/Device/DriverVersion |

---

## ✅ 最佳实践

### 场景一：多账号管理

```json
{
  "name": "account-001",
  "driver": "cloakbrowser",
  "fingerprint_core": {
    "seed": "account-001-stable-seed",
    "platform": "windows"
  },
  "proxy": "socks5://user:pass@us-proxy-1:1080",
  "proxy_rotate": false,
  "stealth": false
}
```

**要点**:
- ✅ 使用 CloakBrowser 内核级指纹
- ✅ 固定种子保证指纹稳定性
- ✅ 固定代理保证 IP 一致性
- ✅ 关闭 Stealth JS（内核级已覆盖）

### 场景二：大规模数据采集

```json
{
  "name": "crawler-batch",
  "driver": "local",
  "stealth": true,
  "headless": true,
  "proxy_group": "rotate-pool",
  "proxy_rotate": true
}
```

**要点**:
- ✅ 使用内置 Stealth（轻量高效）
- ✅ 无头模式节省资源
- ✅ 代理池轮换避免 IP 封禁

### 场景三：高安全平台（小红书/Twitter）

```json
{
  "name": "xhs-session",
  "driver": "cloakbrowser",
  "fingerprint_core": {
    "seed": "xhs-001",
    "platform": "mac"
  },
  "env_props": {
    "fingerprint_config": {
      "canvas_noise": true,
      "audio_noise": true,
      "disable_webrtc": true,
      "auto_ip_detect": true
    }
  },
  "proxy": "socks5://user:pass@cn-proxy:1080"
}
```

**要点**:
- ✅ 内核级指纹 + Canvas/Audio 噪音双重防护
- ✅ 禁用 WebRTC 防止 IP 泄露
- ✅ 自动 IP 检测保证参数一致性
- ✅ 使用对应地区代理

### 指纹验证

创建会话后，建议运行指纹验证：

```bash
# 验证指纹质量
curl -X POST http://localhost:9537/api/v1/webhubrpa/sessions/SESSION_ID/fingerprint/validate \
  -m 30
```

验证项包括：
- Canvas 指纹唯一性
- WebGL 参数一致性
- WebRTC IP 泄露检测
- User-Agent 与 Platform 匹配度
- 时区/语言与 IP 地理一致性

### 常见检测网站

| 网站 | 分类 | 说明 |
|------|------|------|
| [fingerprint.com](https://fingerprint.com/) | 综合指纹 | 行业标准指纹检测 |
| [CreepJS](https://abrahamjuliot.github.io/creepjs/) | 综合指纹 | 开源深度检测 |
| [BrowserLeaks](https://browserleaks.com/) | 综合检测 | WebRTC/Canvas/WebGL |
| [Bot.sannysoft.com](https://bot.sannysoft.com/) | Bot 检测 | 自动化检测 |
| [whoer.net](https://whoer.net/) | IP/代理 | IP 匿名度检测 |
| [amiunique.org](https://amiunique.org/) | 指纹唯一性 | 指纹碰撞率分析 |

---

<div align="center">

**🛡️ Auto Web Agent 指纹浏览器 — 让每个浏览器实例都像真实用户**

</div>
