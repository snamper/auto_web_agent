---
关键字: Public API, 公共API, 开放接口, 热搜, trending, 金融, finance, 股票, stock, IP查询, DNS, 安全漏洞, CVE, 天气, weather, 新闻, news, 交通, 铁路, train, 电商, 知识, 百科, MCP Tool, REST, x/publicApiClient, 规则链, workflow, 缓存策略, UA轮换, 代理, 正则提取
---

# 🔌 Public API（公共 API）

> Auto Web Agent 内置 **1050+ 个公共 API 工作流**，覆盖热搜聚合、金融股票、知识百科、安全漏洞、
> 交通出行、IP/DNS 查询、AI 开发等 25+ 个领域。
>
> 每个 API 都是一个独立的 RuleGo 规则链（JSON 配置文件），**零代码**即可新增平台。
> 所有 API 自动注册为 MCP Tool + REST 接口，支持缓存、UA 轮换、代理等企业级特性。

---

## 📋 目录

- [架构概览](#架构概览)
- [核心节点: x/publicApiClient](#核心节点-xpublicapiclient)
- [工作流模式](#工作流模式)
- [API 分类总览](#api-分类总览)
- [调用方式](#调用方式)
  - [MCP Tool 调用](#mcp-tool-调用)
  - [HTTP REST 调用](#http-rest-调用)
- [API 发现机制](#api-发现机制)
- [自定义创建新 API](#自定义创建新-api)
- [配置参数详解](#配置参数详解)
- [分类详情与示例](#分类详情与示例)
- [注意事项](#注意事项)

---

## 架构概览

```mermaid
graph TB
    subgraph "调用方 (Caller)"
        MCP["🤖 MCP Tool 调用"]
        REST["🌐 HTTP REST 接口"]
        CHAIN_REF["🔗 规则链子引用"]
    end

    subgraph "RuleGo 引擎"
        ROUTER["路由分发"]
        
        subgraph "Public API 规则链 (1050+)"
            W1["public_api_baidu_hot"]
            W2["public_api_alpha_vantage"]
            W3["public_api_cve"]
            WN["public_api_xxx..."]
        end
    end

    subgraph "规则链内部节点"
        FORCE["jsFilter<br/>强制刷新判断"]
        CACHE_GET["cacheGet<br/>检查缓存"]
        CACHE_EXT["jsTransform<br/>提取缓存值"]
        API["x/publicApiClient<br/>HTTP 请求节点"]
        NORM["jsTransform<br/>数据标准化"]
        CACHE_SET["cacheSet<br/>写入缓存"]
    end

    subgraph "外部 API 源"
        EXT1["百度热搜 API"]
        EXT2["Alpha Vantage API"]
        EXT3["NVD CVE API"]
        EXTN["其他公开 API..."]
    end

    MCP --> ROUTER
    REST --> ROUTER
    CHAIN_REF --> ROUTER
    ROUTER --> W1 & W2 & W3 & WN

    W1 --> FORCE
    FORCE -->|"force=true"| API
    FORCE -->|"force=false"| CACHE_GET
    CACHE_GET -->|"缓存命中"| CACHE_EXT
    CACHE_GET -->|"缓存未命中"| API
    API --> NORM
    NORM --> CACHE_SET

    API --> EXT1 & EXT2 & EXT3 & EXTN
```

---

## 核心节点: x/publicApiClient

`x/publicApiClient` 是整个 Public API 系统的核心引擎节点，由 Go 语言实现（`node_public_api_client.go`，627 行）。
它是一个纯 Go `net/http` 的 HTTP 客户端，**不依赖浏览器环境**。

### 与 webHubApiRequest 的分工

| 特性 | `x/publicApiClient` | `x/webHubApiRequest` |
|:---|:---|:---|
| **运行环境** | 纯 Go net/http | 浏览器内 fetch |
| **适用场景** | 不需要登录态/JS 签名的公开 API | 需要浏览器上下文的私有 API |
| **典型平台** | 百度、B站、Alpha Vantage | 知乎、微博、抖音 |
| **反爬能力** | UA 轮换 + 代理支持 | 浏览器原生 Cookie |
| **性能** | 高（直接 HTTP 请求） | 较低（需浏览器开销） |

### 配置参数

| 参数名 | 类型 | 默认值 | 说明 |
|:---|:---|:---|:---|
| `url` | string | **必填** | 请求 URL，支持 `${metadata.key}` 和 `${key:default}` 模板变量 |
| `method` | string | `GET` | HTTP 方法: GET / POST / PUT / DELETE |
| `headers` | string | 空 | 自定义 Headers JSON，支持模板变量 |
| `body` | string | 空 | 请求体，支持模板变量 |
| `response_type` | string | `text` | 响应解析类型: `json` / `html` / `text` |
| `ua_rotate` | bool | `true` | 是否启用 UA 轮换（覆盖 Chrome/Edge/Firefox/Safari × Win/Mac/Linux） |
| `cookie_session` | string | 空 | Cookie 会话标识（同标识共享 CookieJar） |
| `proxy` | string | 空 | 代理地址（如 `http://127.0.0.1:7890`） |
| `timeout_ms` | int | `15000` | 超时毫秒数 |
| `extract_pattern` | string | 空 | 正则提取模式（从响应中提取数据） |
| `extract_join` | bool | `false` | 是否拼接所有正则匹配项 |
| `follow_redirect` | bool | `true` | 是否跟随重定向 |
| `retry_count` | int | `0` | 失败自动重试次数（建议 1-3） |
| `retry_delay_ms` | int | `500` | 重试间隔（每次翻倍递增） |

### URL 模板变量语法

```
// 基本模板: 从 metadata 中获取变量值
${key}              → 读取 metadata["key"]

// 带默认值: 如果变量不存在，使用默认值
${key:default}       → metadata["key"] 不存在时使用 "default"

// 实际示例:
https://top.baidu.com/api/board?platform=${platform:wise}&tab=${tab:realtime}
// 如果 metadata 中没有 platform，使用 "wise"
// 如果 metadata 中没有 tab，使用 "realtime"
```

### 输入/输出

**输入:**
- `msg.Data` → 请求体（POST 时使用）
- `msg.Metadata` → 动态参数（用于 URL 模板变量替换）

**输出:**
- `msg.Data` → API 响应内容（或正则提取结果）
- `msg.Metadata["http_status"]` → HTTP 状态码
- `msg.Metadata["http_url"]` → 最终请求 URL
- `msg.Metadata["content_length"]` → 响应体长度

**路由:**
- Success → True 链
- Failure → False 链

---

## 工作流模式

所有 Public API 规则链遵循统一的 **6 节点标准工作流模式**：

```mermaid
graph LR
    A["jsFilter<br/>是否强制刷新"] -->|"force=true"| D["x/publicApiClient<br/>API 请求"]
    A -->|"force=false"| B["cacheGet<br/>检查缓存"]
    B -->|"缓存命中"| C["jsTransform<br/>提取缓存值"]
    B -->|"缓存未命中"| D
    D -->|"Success"| E["jsTransform<br/>数据标准化"]
    E -->|"Success"| F["cacheSet<br/>写入缓存"]
```

### 各节点说明

| 节点 | 类型 | 功能 | 配置要点 |
|:---|:---|:---|:---|
| **强制刷新** | `jsFilter` | 判断是否跳过缓存 | `metadata.force === 'true'` |
| **检查缓存** | `cacheGet` | 全局缓存读取 | `key: "hot:{api_id}"`, `level: "global"` |
| **提取缓存值** | `jsTransform` | 从缓存结构中提取数据 | 解析 cacheGet 的 Map 输出 |
| **API 请求** | `x/publicApiClient` | 执行 HTTP 请求 | URL + 方法 + UA 轮换 + 超时 |
| **数据标准化** | `jsTransform` | 将原始响应转为统一格式 | 自定义 JS 转换逻辑 |
| **写入缓存** | `cacheSet` | 缓存标准化后的数据 | `ttl: "5m"`, `value: "${msg}"` |

### 标准输出格式

所有 Public API 的 `jsTransform` 节点将原始响应标准化为统一格式：

```json
{
    "source": "baidu_hot",
    "source_name": "百度热搜",
    "category": "搜索",
    "items": [
        {
            "title": "标题",
            "description": "描述",
            "url": "链接",
            "image": "图片",
            "time": "时间",
            "author": "作者",
            "hot": "热度值",
            "rank": 1,
            "label": "标签",
            "comment_count": 0,
            "like_count": 0,
            "media_type": "topic",
            "tag": "",
            "duration": "",
            "id": ""
        }
    ],
    "total": 30,
    "update_time": "2026-05-22T01:00:00.000Z"
}
```

---

## API 分类总览

系统内置 **1050 个** Public API 工作流，分布在以下分类中：

| 分类 | 数量 | 典型 API 示例 |
|:---|:---:|:---|
| 🚄 **交通/铁路** | 861 | 12306 余票查询（覆盖全国站点组合） |
| 📰 **热搜/聚合** | ~50 | 百度热搜、微博热搜、知乎热榜、头条热榜、B站热门 |
| 💰 **金融/股票** | ~20 | Alpha Vantage 行情、A股实时、加密货币 |
| 📚 **知识/百科** | 20 | 维基百科、词典查询、历史今日 |
| 🛡️ **安全/漏洞** | ~10 | CVE 漏洞查询、NVD 搜索 |
| 🌐 **查询/IP** | 14 | IP 地理定位、自身 IP、Whois |
| 🔍 **查询/DNS** | 3 | DNS 解析记录 |
| 💻 **科技/GitHub** | 6 | GitHub Trending、仓库信息 |
| 🤖 **开发/AI** | 6 | AI 模型信息 |
| 🔧 **开发/CDN** | 3 | CDN 状态检测 |
| 🔧 **开发/MCP** | 2 | MCP 服务发现 |
| 📦 **开发/包管理** | ~5 | NPM、Python PyPI、Rust Crates |
| 🏛️ **政府/开放数据** | ~10 | 政府数据开放平台 |
| 😀 **设计/Emoji** | 2 | Emoji 搜索 |
| 😂 **趣味/Meme** | 1 | Meme 生成 |
| 🛒 **电商** | ~20 | Amazon 各区域站点 |
| 🌤️ **天气/环境** | ~10 | 天气预报、空气质量、北极冰层 |
| 🎬 **娱乐/媒体** | ~10 | AcFun 热门、APOD 天文图 |
| ✈️ **航空/交通** | ~5 | 航班追踪、机场信息 |
| 📖 **图书/存档** | ~5 | Archive.org、艺术学院 |
| 🎯 **实用工具** | ~10 | 名言、肯定语、年龄预测 |

> **注**: 交通/铁路分类数量多是因为每对站点组合各有一个工作流（如"北京→上海"、"上海→广州"等）。

---

## 调用方式

### MCP Tool 调用

每个 Public API 规则链自动注册为 MCP Tool，可直接通过 MCP 协议调用：

```json
// MCP Tool 调用 - 百度热搜
{
    "tool": "public_api_baidu_hot",
    "arguments": {
        "tab": "realtime",
        "force": "true"
    }
}

// MCP Tool 调用 - Alpha Vantage 股票行情
{
    "tool": "public_api_alpha_vantage",
    "arguments": {
        "symbol": "AAPL"
    }
}

// MCP Tool 调用 - CVE 漏洞查询
{
    "tool": "public_api_cve",
    "arguments": {
        "keyword": "log4j"
    }
}
```

### HTTP REST 调用

所有 API 也可通过 HTTP REST 接口访问：

```bash
# 百度热搜
curl -m 10 "http://localhost:PORT/api/v1/rule/public_api_baidu_hot?tab=realtime"

# Alpha Vantage 股票行情
curl -m 10 "http://localhost:PORT/api/v1/rule/public_api_alpha_vantage?symbol=AAPL"

# 强制刷新（跳过缓存）
curl -m 10 "http://localhost:PORT/api/v1/rule/public_api_baidu_hot?force=true"
```

---

## API 发现机制

### 文件命名规范

所有 Public API 工作流文件遵循统一命名：

```
data/workflows/admin/rules/public_api_{name}.json
```

例如：
- `public_api_baidu_hot.json` — 百度热搜
- `public_api_alpha_vantage.json` — Alpha Vantage 股票
- `public_api_cve.json` — CVE 漏洞查询
- `public_api_12306_train.json` — 12306 余票

### 规则链元数据

每个规则链的 `ruleChain.additionalInfo` 包含丰富的元数据：

```json
{
    "additionalInfo": {
        "apiUrl": "实际 API URL（含模板变量）",
        "category": "分类（如 热搜/聚合、金融/股票）",
        "description": "API 功能描述",
        "audited": true,
        "verified": true,
        "verifiedDate": "2026-04-27",
        "inputSchema": {
            "type": "object",
            "properties": {
                "param1": {
                    "type": "string",
                    "default": "默认值",
                    "description": "参数说明"
                }
            }
        },
        "outputHint": "统一格式: {source, source_name, category, items:[...], total, update_time}",
        "healthCheck": {
            "available": true,
            "avgLatencyMs": 127,
            "httpStatus": 200,
            "lastCheckTime": "2026-04-27T16:47:47"
        }
    }
}
```

### 健康检查

部分 API 内置健康检查机制（`healthCheck` 字段）：

| 字段 | 说明 |
|:---|:---|
| `available` | API 是否可用 |
| `httpStatus` | 最近一次 HTTP 状态码 |
| `avgLatencyMs` | 平均延迟（毫秒） |
| `lastLatencyMs` | 最近一次延迟 |
| `lastCheckTime` | 最近检查时间 |
| `errorMsg` | 错误信息 |
| `latencyHistory` | 延迟历史记录 |

---

## 自定义创建新 API

### 创建步骤

**步骤 1**: 创建 JSON 文件

在 `data/workflows/admin/rules/` 目录下创建新文件：

```
public_api_my_new_api.json
```

**步骤 2**: 编写规则链配置

以下是最简工作流模板（仅含 API 请求节点）：

```json
{
    "ruleChain": {
        "id": "public_api_my_new_api",
        "name": "我的新 API",
        "debugMode": false,
        "root": false,
        "disabled": false,
        "additionalInfo": {
            "category": "自定义",
            "description": "API 功能描述",
            "inputSchema": {
                "type": "object",
                "properties": {
                    "keyword": {
                        "type": "string",
                        "default": "test",
                        "description": "搜索关键词"
                    }
                }
            }
        }
    },
    "metadata": {
        "firstNodeIndex": 0,
        "nodes": [
            {
                "id": "node_1",
                "type": "x/publicApiClient",
                "name": "请求 API",
                "debugMode": false,
                "configuration": {
                    "method": "GET",
                    "timeout_ms": 10000,
                    "ua_rotate": true,
                    "response_type": "json",
                    "url": "https://api.example.com/search?q=${keyword:test}"
                }
            }
        ],
        "connections": []
    }
}
```

**步骤 3**: 添加完整工作流（含缓存）

参考百度热搜模板，加入 6 节点标准模式：

```json
{
    "ruleChain": {
        "id": "public_api_my_cached_api",
        "name": "带缓存的 API",
        "debugMode": false,
        "root": false,
        "disabled": false,
        "additionalInfo": {
            "category": "自定义",
            "description": "带缓存策略的 API"
        }
    },
    "metadata": {
        "firstNodeIndex": 0,
        "nodes": [
            {
                "id": "force_check",
                "type": "jsFilter",
                "name": "是否强制刷新",
                "configuration": {
                    "jsScript": "return metadata.force === 'true' || metadata.force === '1';"
                }
            },
            {
                "id": "cache_check",
                "type": "cacheGet",
                "name": "检查缓存",
                "configuration": {
                    "keys": [{"key": "custom:my_api", "level": "global"}],
                    "outputMode": 2
                }
            },
            {
                "id": "cache_extract",
                "type": "jsTransform",
                "name": "提取缓存值",
                "configuration": {
                    "jsScript": "var d=msg; if(d['custom:my_api']){msg=d['custom:my_api'];} return {'msg':msg,'metadata':metadata,'msgType':msgType};"
                }
            },
            {
                "id": "api_call",
                "type": "x/publicApiClient",
                "name": "请求 API",
                "configuration": {
                    "method": "GET",
                    "timeout_ms": 10000,
                    "ua_rotate": true,
                    "response_type": "json",
                    "url": "https://api.example.com/data?q=${keyword:default}"
                }
            },
            {
                "id": "normalize",
                "type": "jsTransform",
                "name": "数据标准化",
                "configuration": {
                    "jsScript": "try{var raw=msg,items=[];/* 自定义转换逻辑 */msg=JSON.stringify({source:'my_api',source_name:'我的API',category:'自定义',items:items,total:items.length,update_time:new Date().toISOString()});return {'msg':msg,'metadata':metadata,'msgType':msgType};}catch(e){msg=JSON.stringify({source:'my_api',error:e.toString(),items:[],total:0});return {'msg':msg,'metadata':metadata,'msgType':msgType};}"
                }
            },
            {
                "id": "cache_save",
                "type": "cacheSet",
                "name": "写入缓存",
                "configuration": {
                    "items": [{"key": "custom:my_api", "level": "global", "ttl": "5m", "value": "${msg}"}]
                }
            }
        ],
        "connections": [
            {"fromId": "force_check", "toId": "api_call", "type": "True"},
            {"fromId": "force_check", "toId": "cache_check", "type": "False"},
            {"fromId": "cache_check", "toId": "cache_extract", "type": "Success"},
            {"fromId": "cache_check", "toId": "api_call", "type": "Failure"},
            {"fromId": "api_call", "toId": "normalize", "type": "Success"},
            {"fromId": "normalize", "toId": "cache_save", "type": "Success"}
        ]
    }
}
```

### 设计原则

```
一个节点 + N 个规则链 = N 个平台 API + N 个 MCP Tool + N 个 REST 接口
新增平台 = 新增一个规则链 JSON 文件，零代码修改
```

---

## 配置参数详解

### UA 轮换池

`ua_rotate: true` 启用后，每次请求从内置 UA 池中随机选择：

| 浏览器 | 操作系统 |
|:---|:---|
| Chrome | Windows / macOS / Linux |
| Edge | Windows / macOS |
| Firefox | Windows / macOS / Linux |
| Safari | macOS |

UA 池实现在 `ua_generator.go` 中，通过 `RandomUA()` 获取。

### Cookie 会话管理

- `cookie_session` 参数用于跨请求保持 Cookie
- 同名 session 共享同一个 `CookieJar`
- 典型场景：搜狗微信搜索需要先搜索建立 `SNUID` Cookie，再跳转时带上
- 空值 = 每次请求新建独立 CookieJar

### 正则提取

`extract_pattern` 用于从 HTML/文本响应中提取特定数据：

```json
{
    "extract_pattern": "data-id=\"(\\d+)\"",
    "extract_join": false
}
```

- `extract_join: false` → 仅返回第一个匹配
- `extract_join: true` → 拼接所有匹配项

### 重试策略

```json
{
    "retry_count": 2,
    "retry_delay_ms": 500
}
```

- 每次重试间隔翻倍递增：500ms → 1000ms → 2000ms
- 建议对不稳定 API 设置 `retry_count: 1-3`

### 缓存策略

标准 TTL 建议：

| 数据类型 | 建议 TTL | 说明 |
|:---|:---|:---|
| 热搜数据 | `5m` | 5 分钟刷新一次 |
| 新闻资讯 | `10m` | 10 分钟 |
| 股票行情 | `1m` | 1 分钟（交易时段） |
| 百科知识 | `24h` | 24 小时 |
| 静态数据 | `72h` | 3 天 |

---

## 分类详情与示例

### 🔥 热搜/聚合类

| API ID | 名称 | 数据源 |
|:---|:---|:---|
| `public_api_baidu_hot` | 百度热搜 | top.baidu.com |
| `public_api_weibo_hot` | 微博热搜 | weibo.com |
| `public_api_zhihu_hot` | 知乎热榜 | zhihu.com |
| `public_api_toutiao_hot` | 头条热榜 | toutiao.com |
| `public_api_bilibili_hot` | B站热门 | bilibili.com |
| `public_api_douyin_hot` | 抖音热点 | douyin.com |
| `public_api_163news_hot` | 网易新闻热点 | 163.com |
| `public_api_360_hot` | 360 搜索热点 | so.com |
| `public_api_acfun_hot` | AcFun 热门 | acfun.cn |

### 💰 金融/股票类

| API ID | 名称 | 数据源 |
|:---|:---|:---|
| `public_api_alpha_vantage` | Alpha Vantage 每日行情 | alphavantage.co |
| `public_api_a_stock_*` | A股实时数据 | 沪深交易所 |

**调用示例（Alpha Vantage）:**

```json
{
    "tool": "public_api_alpha_vantage",
    "arguments": {
        "symbol": "MSFT"
    }
}
```

### 🛡️ 安全/漏洞类

| API ID | 名称 | 数据源 |
|:---|:---|:---|
| `public_api_cve` | CVE 漏洞信息查询 | cve.circl.lu |
| `public_api_cve_nvd` | CVE 安全漏洞搜索(NVD) | nvd.nist.gov |

**调用示例（CVE 查询）:**

```json
{
    "tool": "public_api_cve",
    "arguments": {
        "keyword": "CVE-2021-44228"
    }
}
```

### 🌐 IP/DNS 查询类

| API ID | 名称 | 数据源 |
|:---|:---|:---|
| `public_api_ip_*` | IP 地理位置查询 | 多数据源 |
| `public_api_dns_*` | DNS 解析记录 | 公开 DNS 服务 |

### 🚄 交通/铁路类

| API ID | 名称 | 数据源 |
|:---|:---|:---|
| `public_api_12306_train` | 12306 余票查询 | 12306.cn |
| `public_api_adsb_flights` | 航班追踪 | ADS-B Exchange |
| `public_api_airport_info` | 机场信息 | 公开航空数据 |

### 💻 科技/开发类

| API ID | 名称 | 数据源 |
|:---|:---|:---|
| `public_api_github_*` | GitHub Trending/仓库 | github.com |
| `public_api_npm_*` | NPM 包信息 | npmjs.com |
| `public_api_python_*` | PyPI 包查询 | pypi.org |
| `public_api_rust_*` | Rust Crates 信息 | crates.io |

### 🛒 电商类

| API ID | 名称 | 数据源 |
|:---|:---|:---|
| `public_api_amazon_us` | Amazon US | amazon.com |
| `public_api_amazon_jp` | Amazon JP | amazon.co.jp |
| `public_api_amazon_de` | Amazon DE | amazon.de |
| ... | 覆盖 14 个地区站点 | ... |

### 📚 知识/百科类

| API ID | 名称 | 数据源 |
|:---|:---|:---|
| `public_api_wikipedia_*` | 维基百科 | wikipedia.org |
| `public_api_advice` | 随机建议 | adviceslip.com |
| `public_api_affirmations` | 肯定语录 | affirmations.dev |

---

## 注意事项

### ⚠️ 频率限制

- 大部分公开 API 有请求频率限制
- 内置缓存机制（`cacheGet` / `cacheSet`）有效降低请求频率
- 对于敏感 API（如 Alpha Vantage demo key），建议控制调用频率

### ⚠️ 代理与网络

- 部分海外 API 可能需要配置 `proxy` 参数
- `follow_redirect: true` 是默认行为，某些场景需设为 `false`
- TLS 配置默认跳过证书验证（`InsecureSkipVerify: true`），适用于内网环境

### ⚠️ 数据标准化

- 推荐所有 API 输出都经过 `jsTransform` 标准化为统一格式
- 标准格式包含 `source`、`source_name`、`category`、`items`、`total`、`update_time`
- 未标准化的 API 将直接返回原始响应

### ⚠️ 错误处理

- 规则链内 `jsTransform` 使用 `try/catch` 包裹转换逻辑
- 失败时返回 `{ source, error, items: [], total: 0 }`
- `x/publicApiClient` 请求失败走 Failure 链

### 📂 文件位置

```
data/workflows/admin/rules/
├── public_api_baidu_hot.json         # 百度热搜（完整 6 节点模板）
├── public_api_alpha_vantage.json     # Alpha Vantage（精简模板）
├── public_api_cve.json               # CVE 漏洞查询
├── public_api_12306_train.json       # 12306 余票
├── public_api_amazon_*.json          # Amazon 各区域（14个）
├── ...
└── (共 1050+ 个工作流文件)

components/rpa/nodes/
├── node_public_api_client.go         # x/publicApiClient 核心实现 (627行)
└── ua_generator.go                   # UA 轮换池
```
