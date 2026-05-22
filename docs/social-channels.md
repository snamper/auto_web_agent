---
关键字: 小红书, XHS, RedNote, Twitter, X, 微博, Weibo, 抖音, Douyin, TikTok, B站, Bilibili, YouTube, LinkedIn, Reddit, GitHub, 微信公众号, WeChat, 小宇宙, Exa, RSS, 社交采集, 内容采集, 数据抓取, 社交矩阵, check_login, get_content, search, smart_extract
---

# 🌐 社交渠道 (Social Channels)

> Auto Web Agent 内置 **14 个社交渠道通道组件**，覆盖中国大陆、国际主流平台及垂直工具型渠道。
> 每个渠道以独立 JS 模块形式加载，通过 `window.RuleGoRpc.regAction()` 注册 RPC Hook，
> 由 Go 后端统一调度，实现跨平台数据采集与互动自动化。

---

## 📋 目录

- [架构概览](#架构概览)
- [通用 RPC 模式](#通用-rpc-模式)
- [渠道列表](#渠道列表)
  - [1. 小红书 (XHS)](#1-小红书-xhs)
  - [2. Twitter / X](#2-twitter--x)
  - [3. 微博 (Weibo)](#3-微博-weibo)
  - [4. 抖音 (Douyin)](#4-抖音-douyin)
  - [5. B站 (Bilibili)](#5-b站-bilibili)
  - [6. YouTube](#6-youtube)
  - [7. LinkedIn (领英)](#7-linkedin-领英)
  - [8. Reddit](#8-reddit)
  - [9. GitHub](#9-github)
  - [10. 微信公众号 (WeChat)](#10-微信公众号-wechat)
  - [11. 小宇宙 (Xiaoyuzhou)](#11-小宇宙-xiaoyuzhou)
  - [12. Exa (AI 搜索引擎)](#12-exa-ai-搜索引擎)
  - [13. RSS / Atom](#13-rss--atom)
  - [14. V2EX (Forum)](#14-v2ex-forum)
  - [15. 通用 Web (Web)](#15-通用-web-web)
- [注意事项总结](#注意事项总结)

---

## 架构概览

```mermaid
graph TB
    subgraph "Go 后端 (RuleGo Engine)"
        RPC["RPC 调度中心"]
        CHAIN["规则链 Workflow"]
        MCP["MCP Tool 接口"]
        REST["REST API 接口"]
    end

    subgraph "浏览器上下文 (Sky Tower Worker)"
        HUB["ChannelHub 注册中心"]
        XHS["xhs-channel.js"]
        TW["twitter-channel.js"]
        WB["weibo-channel.js"]
        DY["douyin-channel.js"]
        BL["bilibili-channel.js"]
        YT["youtube-channel.js"]
        LI["linkedin-channel.js"]
        RD["reddit-channel.js"]
        GH["github-channel.js"]
        WX["wechat-channel.js"]
        XYZ["xiaoyuzhou-channel.js"]
        EXA["exa-channel.js"]
        RSS["rss-channel.js"]
        FM["forum-channel.js"]
        WEB["web-channel.js"]
    end

    RPC -->|"regAction 注册"| HUB
    HUB --> XHS & TW & WB & DY & BL & YT & LI & RD & GH & WX & XYZ & EXA & RSS & FM & WEB
    CHAIN --> RPC
    MCP --> CHAIN
    REST --> CHAIN
```

---

## 通用 RPC 模式

所有渠道都遵循统一的 RPC 注册模式，每个渠道至少提供以下 **3 个标准 RPC Hook**：

| RPC Action 名称 | 功能说明 | 参数 | 返回值 |
|:---|:---|:---|:---|
| `{prefix}_check_login` | 检测当前页面登录状态 | 无 | `{ logged_in, url, is_site_page, has_credential, has_input }` |
| `{prefix}_status` | 获取渠道全局状态摘要 | 无 | `{ version, state, login, url, title }` |
| `{prefix}_get_content` | 获取页面核心内容 | 无 | `{ ok, title, url, content }` |

### RPC 注册机制说明

```javascript
// 1. 渠道 JS 模块加载后，调用 regAction 注册 RPC Hook
window.RuleGoRpc.regAction('渠道前缀_操作名', async (resolve, param) => {
    // param: Go 端传入的参数对象
    // resolve: 回调函数，将结果返回给 Go 端
    const result = await _channel.someMethod(param);
    resolve(JSON.stringify(result));
});

// 2. 注册到 ChannelHub（平台级管理）
our_huanban_ChannelHub.register('渠道名', _channel, { type: 'channel' });

// 3. 强制报告 actions 列表给 Go 端（绕过 200ms 去抖动机制）
window.RuleGoRpc._reportActions();
```

> **重要**: `regAction` 内部使用 200ms 去抖动机制减少 CDP 通道压力，
> 但 SPA 路由变化可能在 200ms 内重置 JS context，
> 因此每个渠道在最后一个 `regAction` 后**必须**直接调用 `_reportActions()` 同步上报。

---

## 渠道列表

---

### 1. 小红书 (XHS)

| 属性 | 值 |
|:---|:---|
| **渠道名** | 小红书 / Xiaohongshu / REDnote |
| **前缀** | `xhs` |
| **组件文件** | `xhs-channel.js` (65KB, v4.0.0) |
| **依赖** | `xhs-signer.js`（签名直调模块）、`xhs-sign-helper.js` |
| **官方网端** | https://www.xiaohongshu.com |
| **创作者中心** | https://creator.xiaohongshu.com |

#### ⭐ 4 层降级策略

小红书是系统中**最复杂**的渠道，采用 4 层降级策略确保在反爬对抗环境下稳定获取数据：

| 层级 | 策略名称 | 说明 | 优先级 |
|:---|:---|:---|:---|
| Layer 0 | 签名直调 API | 通过 `XhsSigner` 主动构造签名请求，成功率最高 | 🥇 最优先 |
| Layer 1 | 网络劫持缓存 | 被动拦截 XHR/Fetch 响应，缓存到本地 | 🥈 |
| Layer 2 | `__INITIAL_STATE__` | 解析页面 SSR 注入的状态树 | 🥉 |
| Layer 3 | URL 感知 DOM | 根据 URL 模式选择 DOM 选择器提取 | 🏅 兜底 |

#### RPC 函数清单

| RPC Action | 功能 | 参数 | 返回值 |
|:---|:---|:---|:---|
| `xhs_check_login` | 检测登录状态 | 无 | `{ logged_in, url, is_site_page, has_credential }` |
| `xhs_status` | 全局状态摘要（含签名模块状态） | 无 | `{ version, signer_ready, net_cache, page_type }` |
| `xhs_smart_extract` | **智能路由提取**（核心入口） | 无 | 根据 URL 自动判断类型并提取 |
| `xhs_get_note` | 获取当前页笔记详情 | 无 | `{ category: 'note_detail', data: {...} }` |
| `xhs_get_comments` | 获取笔记评论 | `{ noteId, cursor?, limit?, xsecToken? }` | `{ category: 'comments', data: [...], has_more }` |
| `xhs_get_profile` | 获取用户档案+作品 | 无 | `{ category: 'user_profile', data: { profile, notes } }` |
| `xhs_search` | 签名直调搜索 API | `{ keyword, page?, sort? }` | `{ category: 'search', data: [...] }` |
| `xhs_api_note` | 通过 noteId 获取任意笔记 | `{ noteId, xsecSource?, xsecToken? }` | `{ category: 'note_detail', data: {...} }` |
| `xhs_net_cache_status` | 查看网络劫持缓存状态 | 无 | 缓存状态信息 |
| `xhs_human_interact` | 真人仿真交互 | 无 | 随机执行平滑滚动/查看操作 |
| `xhs_get_cached_notes` | 获取缓存的笔记列表 | 无 | 缓存中的笔记数据 |

#### 调用示例

```json
// 1. 智能提取（推荐入口 — 自动判断页面类型）
{
    "action": "xhs_smart_extract",
    "param": {}
}

// 2. 搜索笔记
{
    "action": "xhs_search",
    "param": {
        "keyword": "ChatGPT 使用技巧",
        "page": 1,
        "sort": "general"
    }
}

// 3. 获取指定笔记评论
{
    "action": "xhs_get_comments",
    "param": {
        "noteId": "6712abcd1234567890",
        "limit": 20,
        "cursor": ""
    }
}

// 4. 通过 noteId 直调 API 获取笔记
{
    "action": "xhs_api_note",
    "param": {
        "noteId": "6712abcd1234567890",
        "xsecSource": "pc_search"
    }
}
```

#### 本地方法（_channel 对象）

| 方法名 | 功能 | 参数 |
|:---|:---|:---|
| `smartExtract()` | 智能路由提取（核心入口） | 无 |
| `getNoteInfo()` | 获取笔记详情（4层降级） | 无 |
| `getComments(limit)` | 获取评论列表 | `limit`: 条数 |
| `getUserProfile()` | 获取用户档案 | 无 |
| `getUserNotes(limit)` | 获取用户作品列表 | `limit`: 条数 |
| `getFeedList(limit)` | 获取首页信息流 | `limit`: 条数 |
| `getMediaList()` | 获取笔记媒体列表 | 无 |
| `getTopics()` | 获取热门话题 | 无 |
| `like()` | 点赞 | 无 |
| `collect()` | 收藏 | 无 |
| `follow()` | 关注 | 无 |
| `comment(text)` | 发表评论 | `text`: 评论内容 |
| `replyComment(text, idx)` | 回复指定评论 | `text`: 内容, `idx`: 楼层 |
| `search(query)` | 搜索笔记 | `query`: 关键词 |
| `publishNote(title, text)` | 发布笔记 | `title`, `text` |
| `copyContent()` | 复制笔记内容 | 无 |
| `shareNote()` | 分享笔记 | 无 |

#### 注意事项

- ⚠️ **必须先加载 `xhs-signer.js`**，否则签名直调（Layer 0）不可用
- ⚠️ 小红书反爬严格，Cookie 中的 `a1` 字段是签名必需的盐值
- ⚠️ `xhs_search` 和 `xhs_api_note` 依赖签名模块，签名模块不可用时会返回错误
- ⚠️ 搜索 `sort` 参数支持: `general`(综合), `time_descending`(最新), `popularity_descending`(热门)
- ⚠️ `xhs_human_interact` 用于反爬对抗场景，模拟真人浏览行为

---

### 2. Twitter / X

| 属性 | 值 |
|:---|:---|
| **渠道名** | Twitter / X |
| **前缀** | `twitter` |
| **组件文件** | `twitter-channel.js` (18.8KB, v2.0.0) |
| **官方网端** | https://x.com |

#### RPC 函数清单

| RPC Action | 功能 | 参数 | 返回值 |
|:---|:---|:---|:---|
| `twitter_check_login` | 检测登录状态 | 无 | `{ logged_in, url, is_site_page, has_credential }` |
| `twitter_status` | 全局状态摘要 | 无 | `{ version, state, login, url, title }` |
| `twitter_get_content` | 获取页面核心内容 | 无 | `{ ok, title, url, content }` |

#### 本地方法

| 方法名 | 功能 | 参数 |
|:---|:---|:---|
| `getTweetDetail()` | 获取推文详情 | 无 |
| `getTimeline(limit)` | 获取时间线推文 | `limit`: 条数 |
| `getUserProfile()` | 获取用户资料 | 无 |
| `search(query)` | 搜索推文 | `query`: 关键词 |
| `like()` | 点赞推文 | 无 |
| `retweet()` | 转推 | 无 |
| `reply(text)` | 回复推文 | `text`: 内容 |
| `follow()` | 关注用户 | 无 |
| `bookmark()` | 收藏推文 | 无 |
| `share()` | 分享推文 | 无 |
| `createTweet(text)` | 发布推文 | `text`: 内容 |

#### 调用示例

```json
{
    "action": "twitter_check_login",
    "param": {}
}
```

#### 注意事项

- ⚠️ 登录态通过 Cookie 中的 `ct0`、`twid` 字段检测
- ⚠️ X 的 DOM 结构频繁变更，选择器可能需要定期维护

---

### 3. 微博 (Weibo)

| 属性 | 值 |
|:---|:---|
| **渠道名** | 微博 / Weibo |
| **前缀** | `weibo` |
| **组件文件** | `weibo-channel.js` (17KB, v2.0.0) |
| **官方网端** | https://weibo.com |

#### RPC 函数清单

| RPC Action | 功能 | 参数 | 返回值 |
|:---|:---|:---|:---|
| `weibo_check_login` | 检测登录状态 | 无 | `{ logged_in, url, is_site_page, has_credential }` |
| `weibo_status` | 全局状态摘要 | 无 | `{ version, state, login, url, title }` |
| `weibo_get_content` | 获取页面核心内容 | 无 | `{ ok, title, url, content }` |

#### 本地方法

| 方法名 | 功能 | 参数 |
|:---|:---|:---|
| `getPostDetail()` | 获取微博详情 | 无 |
| `getTimeline(limit)` | 获取时间线微博 | `limit`: 条数 |
| `getUserProfile()` | 获取用户资料 | 无 |
| `getComments(limit)` | 获取评论列表 | `limit`: 条数 |
| `search(query)` | 搜索微博 | `query`: 关键词 |
| `like()` | 点赞 | 无 |
| `repost(text)` | 转发微博 | `text`: 附言 |
| `comment(text)` | 发表评论 | `text`: 内容 |
| `follow()` | 关注用户 | 无 |
| `share()` | 分享 | 无 |
| `getHotSearch()` | 获取热搜榜 | 无 |

#### 调用示例

```json
{
    "action": "weibo_get_content",
    "param": {}
}
```

#### 注意事项

- ⚠️ 登录态通过 Cookie 中的 `SUB`、`SUBP` 字段检测
- ⚠️ 微博热搜数据也可通过 Public API 获取（`public_api_weibo_hot`）

---

### 4. 抖音 (Douyin)

| 属性 | 值 |
|:---|:---|
| **渠道名** | 抖音 / Douyin |
| **前缀** | `douyin` |
| **组件文件** | `douyin-channel.js` (15.5KB, v2.0.0) |
| **官方网端** | https://www.douyin.com |
| **创作者中心** | https://creator.douyin.com |

#### RPC 函数清单

| RPC Action | 功能 | 参数 | 返回值 |
|:---|:---|:---|:---|
| `douyin_check_login` | 检测登录状态 | 无 | `{ logged_in, url, is_site_page, has_credential }` |
| `douyin_status` | 全局状态摘要 | 无 | `{ version, state, login, url, title }` |
| `douyin_get_content` | 获取页面核心内容 | 无 | `{ ok, title, url, content }` |

#### 本地方法

| 方法名 | 功能 | 参数 |
|:---|:---|:---|
| `getVideoInfo()` | 获取视频详情 | 无 |
| `getComments(limit)` | 获取评论列表 | `limit`: 条数 |
| `getUserProfile()` | 获取用户资料 | 无 |
| `getUserVideos(limit)` | 获取用户作品列表 | `limit`: 条数 |
| `search(query)` | 搜索视频 | `query`: 关键词 |
| `like()` | 点赞 | 无 |
| `comment(text)` | 发表评论 | `text`: 内容 |
| `follow()` | 关注 | 无 |
| `share()` | 分享 | 无 |
| `collect()` | 收藏 | 无 |

#### 调用示例

```json
{
    "action": "douyin_check_login",
    "param": {}
}
```

#### 注意事项

- ⚠️ 登录态通过 Cookie 中的 `sessionid`、`passport_csrf_token` 字段检测
- ⚠️ 抖音 Web 端 SPA 架构，页面状态变化不刷新 URL，需注意时序问题

---

### 5. B站 (Bilibili)

| 属性 | 值 |
|:---|:---|
| **渠道名** | B站 / Bilibili |
| **前缀** | `bilibili` |
| **组件文件** | `bilibili-channel.js` (15.8KB, v2.0.0) |
| **官方网端** | https://www.bilibili.com |
| **创作者中心** | https://member.bilibili.com |

#### RPC 函数清单

| RPC Action | 功能 | 参数 | 返回值 |
|:---|:---|:---|:---|
| `bilibili_check_login` | 检测登录状态 | 无 | `{ logged_in, url, is_site_page, has_credential }` |
| `bilibili_status` | 全局状态摘要 | 无 | `{ version, state, login, url, title }` |
| `bilibili_get_content` | 获取页面核心内容 | 无 | `{ ok, title, url, content }` |

#### 本地方法

| 方法名 | 功能 | 参数 |
|:---|:---|:---|
| `getVideoInfo()` | 获取视频详情（标题/UP主/播放量等） | 无 |
| `getComments(limit)` | 获取评论列表 | `limit`: 条数 |
| `getDanmaku()` | 获取弹幕列表 | 无 |
| `getUserProfile()` | 获取用户资料 | 无 |
| `getRecommendVideos(limit)` | 获取推荐视频 | `limit`: 条数 |
| `search(query)` | 搜索视频 | `query`: 关键词 |
| `like()` | 点赞 | 无 |
| `coin(num)` | 投币 | `num`: 数量 |
| `collect()` | 收藏 | 无 |
| `share()` | 分享 | 无 |
| `comment(text)` | 发表评论 | `text`: 内容 |
| `follow()` | 关注UP主 | 无 |

#### 调用示例

```json
{
    "action": "bilibili_get_content",
    "param": {}
}
```

#### 注意事项

- ⚠️ 登录态通过 Cookie 中的 `DedeUserID`、`SESSDATA` 字段检测
- ⚠️ B站视频的热门/排行榜数据也可通过 Public API 获取

---

### 6. YouTube

| 属性 | 值 |
|:---|:---|
| **渠道名** | YouTube |
| **前缀** | `youtube` |
| **组件文件** | `youtube-channel.js` (15.7KB, v2.0.0) |
| **官方网端** | https://www.youtube.com |
| **YouTube Studio** | https://studio.youtube.com |

#### RPC 函数清单

| RPC Action | 功能 | 参数 | 返回值 |
|:---|:---|:---|:---|
| `youtube_check_login` | 检测登录状态 | 无 | `{ logged_in, url, is_site_page, has_credential }` |
| `youtube_status` | 全局状态摘要 | 无 | `{ version, state, login, url, title }` |
| `youtube_get_content` | 获取页面核心内容 | 无 | `{ ok, title, url, content }` |

#### 本地方法

| 方法名 | 功能 | 参数 |
|:---|:---|:---|
| `getVideoInfo()` | 获取视频详情 | 无 |
| `getComments(limit)` | 获取评论列表 | `limit`: 条数 |
| `getChannelInfo()` | 获取频道信息 | 无 |
| `getPlaylistVideos(limit)` | 获取播放列表视频 | `limit`: 条数 |
| `search(query)` | 搜索视频 | `query`: 关键词 |
| `like()` | 点赞 | 无 |
| `subscribe()` | 订阅频道 | 无 |
| `comment(text)` | 发表评论 | `text`: 内容 |
| `share()` | 分享 | 无 |
| `save()` | 保存到播放列表 | 无 |
| `getTranscript()` | 获取视频字幕/文字稿 | 无 |

#### 调用示例

```json
{
    "action": "youtube_get_content",
    "param": {}
}
```

#### 注意事项

- ⚠️ 登录态通过 Cookie 中的 `SID`、`HSID` 字段检测
- ⚠️ YouTube 是 SPA 架构，通过 `ytInitialData` 获取 SSR 数据

---

### 7. LinkedIn (领英)

| 属性 | 值 |
|:---|:---|
| **渠道名** | LinkedIn / 领英 |
| **前缀** | `linkedin` |
| **组件文件** | `linkedin-channel.js` (17.5KB, v2.0.0) |
| **官方网端** | https://www.linkedin.com |

#### RPC 函数清单

| RPC Action | 功能 | 参数 | 返回值 |
|:---|:---|:---|:---|
| `linkedin_check_login` | 检测登录状态 | 无 | `{ logged_in, url, is_site_page, has_credential }` |
| `linkedin_status` | 全局状态摘要 | 无 | `{ version, state, login, url, title }` |
| `linkedin_get_content` | 获取页面核心内容 | 无 | `{ ok, title, url, content }` |

#### 本地方法

| 方法名 | 功能 | 参数 |
|:---|:---|:---|
| `getProfileInfo()` | 获取个人资料（含工作/教育经历） | 无 |
| `getFeedPosts(limit)` | 获取动态流帖子 | `limit`: 条数 |
| `getPostDetail()` | 获取帖子详情 | 无 |
| `getConnectionSuggestions(limit)` | 获取推荐连接 | `limit`: 条数 |
| `search(query, type)` | 搜索（人/公司/职位） | `query`, `type`: people/companies/jobs |
| `likePost()` | 点赞帖子 | 无 |
| `comment(text)` | 发表评论 | `text`: 内容 |
| `connect(note)` | 发送连接请求 | `note`: 附言（可选） |
| `follow()` | 关注 | 无 |
| `share()` | 分享帖子 | 无 |
| `createPost(text)` | 发布动态 | `text`: 内容 |
| `sendMessage(text)` | 发送消息 | `text`: 内容 |

#### 调用示例

```json
{
    "action": "linkedin_check_login",
    "param": {}
}
```

#### 注意事项

- ⚠️ 登录态通过 Cookie 中的 `li_at`、`JSESSIONID` 字段检测
- ⚠️ LinkedIn 搜索支持多类型: `people`(人), `companies`(公司), `jobs`(职位), `posts`(帖子)
- ⚠️ `connect()` 支持附言参数，LinkedIn 对连接请求有频率限制

---

### 8. Reddit

| 属性 | 值 |
|:---|:---|
| **渠道名** | Reddit |
| **前缀** | `reddit` |
| **组件文件** | `reddit-channel.js` (16.2KB, v2.0.0) |
| **官方网端** | https://www.reddit.com |

#### RPC 函数清单

| RPC Action | 功能 | 参数 | 返回值 |
|:---|:---|:---|:---|
| `reddit_check_login` | 检测登录状态 | 无 | `{ logged_in, url, is_site_page, has_credential }` |
| `reddit_status` | 全局状态摘要 | 无 | `{ version, state, login, url, title }` |
| `reddit_get_content` | 获取页面核心内容 | 无 | `{ ok, title, url, content }` |

#### 本地方法

| 方法名 | 功能 | 参数 |
|:---|:---|:---|
| `getPostDetail()` | 获取帖子详情 | 无 |
| `getComments(limit)` | 获取评论列表 | `limit`: 条数 |
| `getSubredditPosts(limit)` | 获取子版块帖子 | `limit`: 条数 |
| `getUserProfile()` | 获取用户资料 | 无 |
| `search(query)` | 搜索帖子 | `query`: 关键词 |
| `upvote()` | 点赞（Upvote） | 无 |
| `downvote()` | 踩（Downvote） | 无 |
| `comment(text)` | 发表评论 | `text`: 内容 |
| `share()` | 分享 | 无 |
| `save()` | 收藏 | 无 |
| `follow()` | 加入子版块 | 无 |

#### 注意事项

- ⚠️ 登录态通过 Cookie 中的 `reddit_session` 字段检测
- ⚠️ Reddit 新旧版 UI 并存（`old.reddit.com` vs `www.reddit.com`），DOM 选择器做了兼容

---

### 9. GitHub

| 属性 | 值 |
|:---|:---|
| **渠道名** | GitHub |
| **前缀** | `github` |
| **组件文件** | `github-channel.js` (16.2KB, v2.0.0) |
| **官方网端** | https://github.com |

#### RPC 函数清单

| RPC Action | 功能 | 参数 | 返回值 |
|:---|:---|:---|:---|
| `github_check_login` | 检测登录状态 | 无 | `{ logged_in, url, is_site_page, has_credential }` |
| `github_status` | 全局状态摘要 | 无 | `{ version, state, login, url, title }` |
| `github_get_content` | 获取页面核心内容 | 无 | `{ ok, title, url, content }` |

#### 本地方法

| 方法名 | 功能 | 参数 |
|:---|:---|:---|
| `getRepoInfo()` | 获取仓库信息（Stars/Forks/Issues等） | 无 |
| `getFileContent()` | 获取文件内容 | 无 |
| `getIssueDetail()` | 获取 Issue 详情 | 无 |
| `getPRDetail()` | 获取 Pull Request 详情 | 无 |
| `getUserProfile()` | 获取用户资料 | 无 |
| `getCommits(limit)` | 获取提交历史 | `limit`: 条数 |
| `search(query)` | 搜索仓库/代码 | `query`: 关键词 |
| `star()` | Star 仓库 | 无 |
| `fork()` | Fork 仓库 | 无 |
| `watch()` | Watch 仓库 | 无 |
| `follow()` | 关注用户 | 无 |

#### 注意事项

- ⚠️ 登录态通过 Cookie 中的 `user_session`、`logged_in` 字段检测
- ⚠️ GitHub 的 Trending 数据也可通过 Public API 获取

---

### 10. 微信公众号 (WeChat)

| 属性 | 值 |
|:---|:---|
| **渠道名** | 微信公众号 / WeChat |
| **前缀** | `wechat` |
| **组件文件** | `wechat-channel.js` (14.4KB, v2.0.0) |
| **公众平台** | https://mp.weixin.qq.com |
| **文章阅读** | https://weixin.qq.com |
| **微信读书** | https://weread.qq.com |

#### RPC 函数清单

| RPC Action | 功能 | 参数 | 返回值 |
|:---|:---|:---|:---|
| `wechat_check_login` | 检测登录状态 | 无 | `{ logged_in, url, is_site_page, has_credential }` |
| `wechat_status` | 全局状态摘要 | 无 | `{ version, state, login, url, title }` |
| `wechat_get_content` | 获取页面核心内容 | 无 | `{ ok, title, url, content }` |

#### 本地方法

| 方法名 | 功能 | 参数 |
|:---|:---|:---|
| `getArticleContent()` | 获取公众号文章完整内容 | 无 |
| `getArticleStats()` | 获取文章统计（阅读/点赞/在看） | 无 |
| `getComments(limit)` | 获取精选评论 | `limit`: 条数 |
| `getAccountInfo()` | 获取公众号信息 | 无 |
| `getRelatedArticles(limit)` | 获取相关文章推荐 | `limit`: 条数 |
| `getReadBookNotes()` | 获取微信读书笔记 | 无 |
| `search(query)` | 搜索文章（跳转搜狗微信搜索） | `query`: 关键词 |
| `likeArticle()` | 点赞 | 无 |
| `wowArticle()` | 在看 | 无 |
| `collectArticle()` | 收藏 | 无 |
| `shareArticle()` | 分享 | 无 |
| `comment(text)` | 发表评论 | `text`: 内容 |
| `followOfficialAccount()` | 关注公众号 | 无 |

#### 调用示例

```json
{
    "action": "wechat_get_content",
    "param": {}
}
```

#### 注意事项

- ⚠️ 登录态通过 Cookie 中的 `slave_sid`、`data_ticket` 字段检测
- ⚠️ 搜索功能跳转到搜狗微信搜索（`weixin.sogou.com`）
- ⚠️ 微信读书（`weread.qq.com`）的笔记提取需在微信读书页面调用
- ⚠️ 公众号文章页面 DOM 使用 `#js_content` 作为正文容器

---

### 11. 小宇宙 (Xiaoyuzhou)

| 属性 | 值 |
|:---|:---|
| **渠道名** | 小宇宙 / Xiaoyuzhou |
| **前缀** | `xiaoyuzhou` |
| **组件文件** | `xiaoyuzhou-channel.js` (15.9KB, v2.0.0) |
| **官方网端** | https://www.xiaoyuzhoufm.com |
| **创作者中心** | https://podcasters.xiaoyuzhoufm.com |

#### RPC 函数清单

| RPC Action | 功能 | 参数 | 返回值 |
|:---|:---|:---|:---|
| `xiaoyuzhou_check_login` | 检测登录状态 | 无 | `{ logged_in, url, is_site_page, has_credential }` |
| `xiaoyuzhou_status` | 全局状态摘要 | 无 | `{ version, state, login, url, title }` |
| `xiaoyuzhou_get_content` | 获取页面核心内容 | 无 | `{ ok, title, url, content }` |

#### 本地方法

| 方法名 | 功能 | 参数 |
|:---|:---|:---|
| `getEpisodeInfo()` | 获取单集详细信息 | 无 |
| `getPodcastInfo()` | 获取播客节目信息 | 无 |
| `getComments(limit)` | 获取评论列表 | `limit`: 条数 |
| `getTimeline()` | 获取时间轴标记（章节/时间戳） | 无 |
| `search(query)` | 搜索播客/单集 | `query`: 关键词 |
| `playAudio()` | 播放音频 | 无 |
| `pauseAudio()` | 暂停音频 | 无 |
| `seekTo(seconds)` | 跳转到指定时间 | `seconds`: 秒数 |
| `getPlayProgress()` | 获取播放进度 | 无 |
| `like()` | 点赞 | 无 |
| `comment(text)` | 发表评论 | `text`: 内容 |
| `subscribe()` | 订阅播客 | 无 |
| `share()` | 分享（复制链接） | 无 |

#### 注意事项

- ⚠️ 登录态通过 Cookie 中的 `xyz_token`、`xyz_session` 字段检测
- ⚠️ 支持直接控制 `<audio>` 元素进行播放控制
- ⚠️ 播客特有功能：时间轴标记、播放控制、播放进度获取

---

### 12. Exa (AI 搜索引擎)

| 属性 | 值 |
|:---|:---|
| **渠道名** | Exa / AI 搜索引擎 |
| **前缀** | `exa` |
| **组件文件** | `exa-channel.js` (11.7KB, v2.0.0) |
| **官方网端** | https://exa.ai |

#### RPC 函数清单

| RPC Action | 功能 | 参数 | 返回值 |
|:---|:---|:---|:---|
| `exa_check_login` | 检测登录状态 | 无 | `{ logged_in, url, is_site_page, has_credential }` |
| `exa_status` | 全局状态摘要 | 无 | `{ version, state, login, url, title }` |
| `exa_get_content` | 获取页面核心内容 | 无 | `{ ok, title, url, content }` |

#### 本地方法

| 方法名 | 功能 | 参数 |
|:---|:---|:---|
| `getSearchResults(limit)` | 获取搜索结果列表 | `limit`: 条数 |
| `getResultDetail()` | 获取结果详情 | 无 |
| `search(query)` | 执行搜索 | `query`: 关键词 |
| `extractContent()` | 提取当前页面内容 | 无 |

#### 注意事项

- ⚠️ Exa 是 AI 驱动的语义搜索引擎，适合深度研究场景
- ⚠️ 支持神经网络搜索和关键词搜索两种模式

---

### 13. RSS / Atom

| 属性 | 值 |
|:---|:---|
| **渠道名** | RSS / Atom 订阅源 |
| **前缀** | `rss` |
| **组件文件** | `rss-channel.js` (13.7KB, v2.0.0) |
| **类型** | 内容聚合器（content-aggregator） |

#### RPC 函数清单

| RPC Action | 功能 | 参数 | 返回值 |
|:---|:---|:---|:---|
| `rss_check_login` | 检测登录状态 | 无 | `{ logged_in: true }` (RSS 无需登录) |
| `rss_status` | 全局状态摘要 | 无 | `{ version, state, login, url, title }` |
| `rss_get_content` | 获取页面核心内容 | 无 | `{ ok, title, url, content }` |

#### 本地方法

| 方法名 | 功能 | 参数 |
|:---|:---|:---|
| `fetchFeed(url)` | 拉取并解析远程 Feed | `url`: Feed 地址 |
| `parseFeedXML(xmlString)` | 解析 XML 字符串为条目列表 | `xmlString`: XML 内容 |
| `getFeedItems(limit)` | 获取当前页的 Feed 条目 | `limit`: 条数 |
| `getFeedMetadata()` | 获取 Feed 元信息 | 无 |
| `detectFeedLinks()` | 检测页面中的 Feed 链接 | 无 |
| `exportOPML(feeds)` | 导出为 OPML 格式 | `feeds`: Feed 列表 |
| `searchFeeds(query)` | 在缓存中搜索 | `query`: 关键词 |
| `markAsRead(index)` | 标记条目为已读 | `index`: 索引 |
| `getUnreadCount()` | 获取未读计数 | 无 |
| `subscribeFeed(url, title)` | 订阅 Feed | `url`, `title` |

#### 注意事项

- ⚠️ RSS 渠道 `checkLogin()` 始终返回 `logged_in: true`（无需登录）
- ⚠️ 同时支持 RSS 2.0 和 Atom 格式解析
- ⚠️ 跨域 Feed 需要服务端代理
- ⚠️ OPML 导入/导出功能便于批量管理订阅源

---

### 14. V2EX (Forum)

| 属性 | 值 |
|:---|:---|
| **渠道名** | V2EX / 开发者论坛 |
| **前缀** | `forum` |
| **组件文件** | `forum-channel.js` (13.1KB, v2.0.0) |
| **官方网端** | https://v2ex.com |
| **API 文档** | https://v2ex.com/help/api |

#### RPC 函数清单

| RPC Action | 功能 | 参数 | 返回值 |
|:---|:---|:---|:---|
| `forum_check_login` | 检测登录状态 | 无 | `{ logged_in, url, is_site_page, has_credential }` |
| `forum_status` | 全局状态摘要 | 无 | `{ version, state, login, url, title }` |
| `forum_get_content` | 获取页面核心内容 | 无 | `{ ok, title, url, content }` |

#### 本地方法

| 方法名 | 功能 | 参数 |
|:---|:---|:---|
| `getLatestTopics(limit)` | 获取最新/热门主题列表 | `limit`: 条数 |
| `getTopicDetail()` | 获取当前主题详情 | 无 |
| `getNodeInfo(name)` | 获取节点信息 | `name`: 节点名称（可选） |
| `getHotTopics()` | 获取热门主题 | 无 |
| `getReplies(limit)` | 获取主题回复列表 | `limit`: 条数 |
| `replyTopic(text)` | 回复主题 | `text`: 内容 |
| `search(query)` | 搜索（跳转 Google） | `query`: 关键词 |
| `thankReply(index)` | 感谢回复 | `index`: 楼层索引 |
| `favoriteTopic()` | 收藏主题 | 无 |
| `followMember(username)` | 关注用户 | `username`: 用户名（可选） |
| `getUserProfile()` | 获取用户主页信息 | 无 |
| `getNodeList()` | 获取节点列表 | 无 |

#### 注意事项

- ⚠️ 登录态通过 Cookie 中的 `A2`、`PB3_SESSION` 字段检测
- ⚠️ V2EX 搜索跳转到 Google 自定义搜索（`site:v2ex.com/t`）
- ⚠️ V2EX 有请求频率限制（`rateLimitResetTime` 状态字段可用于判断）

---

### 15. 通用 Web (Web)

| 属性 | 值 |
|:---|:---|
| **渠道名** | 通用 Web 页面 |
| **前缀** | `web` |
| **组件文件** | `web-channel.js` (15.5KB, v2.0.0) |
| **适用范围** | 任意 Web 页面，无域名限制 |

#### RPC 函数清单

| RPC Action | 功能 | 参数 | 返回值 |
|:---|:---|:---|:---|
| `web_check_login` | 检测登录状态 | 无 | `{ logged_in: true }` (通用页面) |
| `web_status` | 全局状态摘要 | 无 | `{ version, state, login, url, title }` |
| `web_get_content` | 获取页面核心内容 | 无 | `{ ok, title, url, content }` |

#### 本地方法

| 方法名 | 功能 | 参数 |
|:---|:---|:---|
| `getPageMetadata()` | 获取页面元信息（title/meta/og） | 无 |
| `getMainContent()` | 提取页面正文主体内容 | 无 |
| `getLinks(limit)` | 提取页面链接列表 | `limit`: 条数 |
| `getImages(limit)` | 提取页面图片列表 | `limit`: 条数 |
| `getHeadings()` | 提取标题结构 | 无 |
| `getOpenGraphData()` | 提取 Open Graph 数据 | 无 |
| `getTableData(selector)` | 提取表格数据 | `selector`: CSS 选择器 |
| `fillForm(selector, data)` | 自动填充表单 | `selector`, `data` |
| `clickElement(selector)` | 点击指定元素 | `selector`: CSS 选择器 |
| `scrollTo(position)` | 滚动到指定位置 | `position`: 像素或 'top'/'bottom' |
| `scrollToBottom()` | 滚动到页面底部 | 无 |
| `waitForElement(sel, timeout)` | 等待元素出现 | `sel`, `timeout` (ms) |
| `injectScript(url)` | 注入外部脚本 | `url`: 脚本地址 |
| `getPerformanceMetrics()` | 获取性能指标 | 无 |
| `captureVisibleText()` | 捕获可见文本 | 无 |

#### 注意事项

- ⚠️ 通用 Web 渠道适用于**任意网页**，是其他渠道的兜底方案
- ⚠️ `getMainContent()` 使用启发式算法（候选选择器 + 最长文本块）提取正文
- ⚠️ `checkLogin()` 始终返回 `logged_in: true`
- ⚠️ `fillForm()` 支持通过 `name`、`id`、`class` 或 CSS 选择器定位表单字段

---

## 注意事项总结

### 🔒 登录态检测机制

所有渠道的 `checkLogin()` 遵循统一模式：

```javascript
{
    logged_in: isSitePage && (hasCred || hasInput),
    url: location.href,
    is_site_page: boolean,    // 是否在平台域名内
    has_credential: boolean,  // 是否存在登录 Cookie
    has_input: boolean        // 是否存在可编辑元素（辅助判断）
}
```

### 🔄 RPC 重试机制

所有渠道共享统一的 RPC 注册重试逻辑：

- 最多重试 **3 次**，每次间隔 **500ms**
- 如果 `window.RuleGoRpc` 在 3 次重试后仍不可用，跳过 RPC 注册
- 注册完成后**必须**调用 `_reportActions()` 同步上报

### ⚡ 各渠道登录 Cookie 速查

| 渠道 | 关键 Cookie 字段 |
|:---|:---|
| 小红书 | `a1` (签名盐值) |
| Twitter | `ct0`, `twid` |
| 微博 | `SUB`, `SUBP` |
| 抖音 | `sessionid`, `passport_csrf_token` |
| B站 | `DedeUserID`, `SESSDATA` |
| YouTube | `SID`, `HSID` |
| LinkedIn | `li_at`, `JSESSIONID` |
| Reddit | `reddit_session` |
| GitHub | `user_session`, `logged_in` |
| 微信 | `slave_sid`, `data_ticket` |
| 小宇宙 | `xyz_token`, `xyz_session` |
| V2EX | `A2`, `PB3_SESSION` |
| Exa | 无特定 Cookie |
| RSS | 无需登录 |
| Web | 无需登录 |

### 📂 文件位置

所有渠道组件文件位于：
```
sky_tower_dist/libs/channels/social/
├── xhs-channel.js          # 65KB (含 4 层降级策略)
├── xhs-signer.js           # 30KB (签名直调模块)
├── xhs-sign-helper.js      # 16KB (签名辅助)
├── twitter-channel.js      # 19KB
├── weibo-channel.js        # 17KB
├── douyin-channel.js       # 15KB
├── bilibili-channel.js     # 16KB
├── youtube-channel.js      # 16KB
├── linkedin-channel.js     # 18KB
├── reddit-channel.js       # 16KB
├── github-channel.js       # 16KB
├── wechat-channel.js       # 14KB
├── xiaoyuzhou-channel.js   # 16KB
├── exa-channel.js          # 12KB
├── rss-channel.js          # 14KB
├── forum-channel.js        # 13KB
└── web-channel.js          # 15KB
```
