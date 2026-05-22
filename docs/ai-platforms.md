# 🤖 Auto Web Agent AI 对话平台集成指南

<!--
关键字: AI对话, ChatGPT, Claude, DeepSeek, Gemini, 豆包, Doubao, Kimi, 通义千问, Qwen, 文心一言, Wenxin, 智谱清言, GLM, Grok, Perplexity, 讯飞星火, Spark, 腾讯元宝, Yuanbao, 阶跃星辰, LongCat, 小米MiMo, Copilot, Coze, MiniMax, 百川, Baichuan, RPC, chat, check_login, new_chat, status, AI聚合, 多平台, 纳米, Nami, 360纳米, 通义千问国内, 智谱国际

文档版本: v2.0
最后更新: 2026-05-22
-->

---

## 📋 目录

- [1. 概述](#1-概述)
- [2. 统一接口规范](#2-统一接口规范)
- [3. 逐平台详细文档](#3-逐平台详细文档)
  - [3.1 ChatGPT (OpenAI)](#31-chatgpt-openai)
  - [3.2 Claude (Anthropic)](#32-claude-anthropic)
  - [3.3 DeepSeek](#33-deepseek)
  - [3.4 Gemini (Google)](#34-gemini-google)
  - [3.5 豆包 Doubao (字节跳动)](#35-豆包-doubao-字节跳动)
  - [3.6 Kimi (月之暗面)](#36-kimi-月之暗面)
  - [3.7 通义千问 Qwen (阿里云)](#37-通义千问-qwen-阿里云)
  - [3.8 通义千问国内 Qwen CN](#38-通义千问国内-qwen-cn)
  - [3.9 文心一言 Wenxin (百度)](#39-文心一言-wenxin-百度)
  - [3.10 智谱清言 GLM (智谱AI)](#310-智谱清言-glm-智谱ai)
  - [3.11 智谱国际 GLM International](#311-智谱国际-glm-international)
  - [3.12 Grok (xAI)](#312-grok-xai)
  - [3.13 Perplexity](#313-perplexity)
  - [3.14 讯飞星火 Spark (科大讯飞)](#314-讯飞星火-spark-科大讯飞)
  - [3.15 腾讯元宝 Yuanbao (腾讯)](#315-腾讯元宝-yuanbao-腾讯)
  - [3.16 阶跃星辰 LongCat (StepFun)](#316-阶跃星辰-longcat-stepfun)
  - [3.17 小米MiMo](#317-小米mimo)
  - [3.18 Copilot (Microsoft)](#318-copilot-microsoft)
  - [3.19 Coze (字节跳动)](#319-coze-字节跳动)
- [4. 通用纳米接口](#4-通用纳米接口)
- [5. 矩阵管理](#5-矩阵管理)

---

## 1. 概述

Auto Web Agent 提供**无需 API Key** 的 AI 对话聚合能力。通过浏览器自动化（CDP + DOM 注入 + RPC）接管各 AI 平台的 Web 端，实现统一的对话调用接口。

### 🎯 核心优势

| 特性 | 说明 |
|------|------|
| 🔑 **零 Token 消耗** | 复用浏览器登录态，无需申请任何 API Key |
| 🔌 **统一接口** | 所有平台对齐 `_chat` / `_check_login` / `_status` 三件套 |
| 📡 **双通道数据** | DOM 提取 + SSE/XHR 拦截器，确保数据完整性 |
| 🧩 **独立封装** | 每个平台独立 `*-channel.js`，互不干扰 |
| 🌐 **19+ 平台** | 覆盖国内外主流 AI 对话平台 |

### 🏗️ 架构总览

```mermaid
graph LR
    subgraph 客户端
        A[Python / cURL / MCP] -->|HTTP RPC| B[SkyTower API<br/>端口 9094/9537]
    end

    subgraph SkyTower 引擎
        B -->|RPC 调度| C[RuleGoRpc 路由]
        C -->|CDP 注入| D1[chatgpt-channel.js]
        C -->|CDP 注入| D2[claude-channel.js]
        C -->|CDP 注入| D3[deepseek-channel.js]
        C -->|CDP 注入| D4[gemini-channel.js]
        C -->|CDP 注入| DN[...更多 channel]
    end

    subgraph AI 平台 Web 端
        D1 -->|浏览器上下文| E1[chatgpt.com]
        D2 -->|浏览器上下文| E2[claude.ai]
        D3 -->|浏览器上下文| E3[chat.deepseek.com]
        D4 -->|浏览器上下文| E4[gemini.google.com]
        DN -->|浏览器上下文| EN[各平台 Web]
    end
```

### 📊 平台支持矩阵

| # | 平台 | RPC 前缀 | 对话 | 登录检测 | 状态 | 新建对话 | 模型列表 | 特殊功能 |
|---|------|----------|------|----------|------|----------|----------|----------|
| 1 | ChatGPT | `chatgpt_` | ✅ | ✅ | ✅ | ✅ | ✅ | Canvas、联网搜索 |
| 2 | Claude | `claude_` | ✅ | ✅ | ✅ | ✅ | ✅ | API 直调、Artifacts |
| 3 | DeepSeek | `deepseek_` | ✅ | ✅ | ✅ | ✅ | ✅ | 深度思考(R1)、PoW |
| 4 | Gemini | `gemini_` | ✅ | ✅ | ✅ | ✅ | - | SSE 流数据 |
| 5 | 豆包 | `doubao_` | ✅ | ✅ | ✅ | ✅ | ✅ | 对话列表 |
| 6 | Kimi | `kimi_` | ✅ | ✅ | ✅ | ✅ | ✅ | 长文本 |
| 7 | 通义千问 | `qwen_` | ✅ | ✅ | ✅ | ✅ | - | 国际版 |
| 8 | 通义千问国内 | `qwen_cn_` | ✅ | ✅ | ✅ | ✅ | - | 停止生成、获取回答 |
| 9 | 文心一言 | `wenxin_` | ✅ | ✅ | ✅ | ✅ | ✅ | API 直调 |
| 10 | 智谱清言 | `glm_` | ✅ | ✅ | ✅ | ✅ | ✅ | - |
| 11 | 智谱国际 | `glm_intl_` | ✅ | ✅ | ✅ | ✅ | - | 英文界面 |
| 12 | Grok | `grok_` | ✅ | ✅ | ✅ | ✅ | - | - |
| 13 | Perplexity | `perplexity_` | ✅ | ✅ | ✅ | ✅ | - | 搜索增强 |
| 14 | 讯飞星火 | `spark_` | ✅ | ✅ | ✅ | ✅ | - | 工作台导航 |
| 15 | 腾讯元宝 | `yuanbao_` | ✅ | ✅ | ✅ | ✅ | ✅ | API 状态、获取回答 |
| 16 | 阶跃星辰 | `longcat_` | ✅ | ✅ | ✅ | ✅ | - | 获取回答 |
| 17 | 小米MiMo | `xiaomimo_` | ✅ | ✅ | ✅ | ✅ | ✅ | - |
| 18 | Copilot | `copilot_` | 🚧 | 🚧 | 🚧 | 🚧 | - | 规划中 |
| 19 | Coze | `coze_` | 🚧 | 🚧 | 🚧 | 🚧 | - | 规划中 |

> ✅ 已实现 &nbsp; 🚧 规划中

---

## 2. 统一接口规范

所有已实现平台都遵循统一的 RPC 接口规范。通过 `{prefix}_` 前缀区分不同平台。

### 📌 标准 RPC 接口

每个平台必须实现以下**核心四件套**：

| RPC Action | 功能 | 参数 | 返回值 |
|------------|------|------|--------|
| `{prefix}_chat` | 发送消息并获取回复 | `{ question: string }` | `{ ok, content, thinking?, raw? }` |
| `{prefix}_check_login` | 检测登录状态 | 无 | `{ logged_in, url, is_chat_page, has_credential }` |
| `{prefix}_status` | 获取全局状态 | 无 | `{ version, state, login, url, generating }` |
| `{prefix}_new_chat` | 创建新对话 | 无 | `{ ok, message }` |

### 📌 可选扩展接口

| RPC Action | 功能 | 说明 |
|------------|------|------|
| `{prefix}_models` | 获取模型列表 | 返回可用模型数组 |
| `{prefix}_conversations` | 获取对话列表 | 返回历史对话数组 |
| `{prefix}_get_answer` | 获取最新回答 | 适用于 CDP 输入场景 |
| `{prefix}_stream_data` | 获取流数据 | 适用于 SSE 拦截场景 |
| `{prefix}_stop` | 停止生成 | 中断 AI 回答生成 |

### 🔗 HTTP RPC 调用方式

所有 RPC 通过统一的 HTTP 接口调用：

```
POST /api/v1/webhubrpa/sessions/{session_id}/rpc/call
Content-Type: application/json

{
  "action": "{prefix}_{method}",
  "param": "{\"question\": \"你好\"}"
}
```

**基础 URL 格式**:

```
http://127.0.0.1:{port}/api/v1/webhubrpa/sessions/{session_id}/rpc/call
```

- `port`: SkyTower 服务端口（默认 9094 或 9537）
- `session_id`: 浏览器会话标识（如 `chatgpt_session`、`deepseek_session`）

### 📌 MCP exec_js 调用方式

通过 MCP（Model Context Protocol）的 `exec_js` 工具直接在浏览器上下文执行：

```javascript
// MCP exec_js 方式 — 直接调用 channel 对象
await window.__chatgptChannel.ask("你好")
```

```javascript
// MCP exec_js 方式 — 通过 RPC 注册的 action
window.RuleGoRpc.call("{prefix}_chat", JSON.stringify({ question: "你好" }))
```

### 📌 通用响应格式

**对话响应** (`_chat`):

```json
{
  "ok": true,
  "content": "AI 的回答文本...",
  "thinking": "思维链/推理过程（如支持）",
  "raw": "原始 SSE 文本（可选）",
  "http_status": 200,
  "request_url": "https://...",
  "request_body": "{...}",
  "request_headers": {},
  "response_headers": "...",
  "cookie": "..."
}
```

**登录状态响应** (`_check_login`):

```json
{
  "logged_in": true,
  "url": "https://chatgpt.com",
  "is_chat_page": true,
  "has_credential": true,
  "has_input": true
}
```

**全局状态响应** (`_status`):

```json
{
  "version": "3.0.0",
  "state": {
    "lastQuery": "...",
    "model": "gpt-4o",
    "messageCount": 3,
    "conversationId": "..."
  },
  "login": { "logged_in": true },
  "url": "https://chatgpt.com/c/xxx",
  "generating": false
}
```

---

## 3. 逐平台详细文档

### 3.1 ChatGPT (OpenAI)

| 属性 | 值 |
|------|-----|
| **平台名称** | ChatGPT (OpenAI) |
| **RPC 前缀** | `chatgpt_` |
| **Channel 文件** | `chatgpt-channel.js` v2.0.0 |
| **官方地址** | https://chatgpt.com |
| **Session ID** | `chatgpt_session` |

#### RPC 函数列表

| RPC Action | 参数 | 返回值 | 说明 |
|------------|------|--------|------|
| `chatgpt_ask` | `{ question: string }` | `{ ok: boolean, message: string }` | DOM 模拟发送消息 |
| `chatgpt_get_answer` | 无 | `{ ok, content, reasoning, hasCanvas, webResults }` | 获取最新回答（含思维链和 Canvas 检测） |
| `chatgpt_check_login` | 无 | `{ logged_in, url, is_chat_page, has_credential, has_input }` | 检测登录状态（Cookie: `__Secure-next-auth.session-token`） |
| `chatgpt_status` | 无 | `{ version, state, login, url, generating }` | 全局状态（含生成中检测） |
| `chatgpt_new_chat` | 无 | `{ ok, message }` | 重置对话状态 |

#### 调用示例

**HTTP RPC 方式** — 发送对话：

```bash
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/chatgpt_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 30 \
  -d '{"action": "chatgpt_ask", "param": "{\"question\": \"请用一句话介绍 Python\"}"}'
```

**HTTP RPC 方式** — 获取回答：

```bash
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/chatgpt_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 15 \
  -d '{"action": "chatgpt_get_answer", "param": "{}"}'
```

**MCP exec_js 方式**：

```javascript
// 发送提问
await window.__chatgptChannel.ask("请用一句话介绍 Python")

// 获取回答
const answer = await window.__chatgptChannel.getAnswer()
// 返回: { content: "...", reasoning: null, hasCanvas: false, webResults: [] }
```

#### 特殊功能

- **Canvas 代码编辑**：`getCanvasContent()` 获取 Canvas 中的代码内容
- **联网搜索**：`toggleWebSearch()` 切换联网搜索开关
- **模型切换**：`switchModel("gpt-4o")` / `getModelList()`
- **文件上传**：`uploadFile()` 触发文件上传对话框

#### 支持的模型

| 模型 | 说明 |
|------|------|
| gpt-4o | GPT-4o 多模态旗舰模型 |
| o1 | OpenAI o1 推理模型 |
| o3 | OpenAI o3 高级推理模型 |
| gpt-4o-mini | GPT-4o 轻量版 |

---

### 3.2 Claude (Anthropic)

| 属性 | 值 |
|------|-----|
| **平台名称** | Claude (Anthropic) |
| **RPC 前缀** | `claude_` |
| **Channel 文件** | `claude-channel.js` v3.0.0 |
| **官方地址** | https://claude.ai |
| **Session ID** | `claude_session` |

#### RPC 函数列表

| RPC Action | 参数 | 返回值 | 说明 |
|------------|------|--------|------|
| `claude_chat` | `{ question: string }` | `{ ok, content, raw, http_status, request_url, request_body, request_headers, cookie, response_headers }` | **API 直调**发送消息（绕过 Cloudflare） |
| `claude_check_login` | 无 | `{ logged_in, url, is_chat_page, has_credential, has_input }` | 检测登录状态（Cookie: `sessionKey`） |
| `claude_status` | 无 | `{ version, state, login, url, generating }` | 全局状态 |
| `claude_new_chat` | 无 | `{ ok, message }` | 重置对话状态 |

#### 调用示例

**HTTP RPC 方式**：

```bash
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/claude_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"action": "claude_chat", "param": "{\"question\": \"你好，请用一句话介绍自己\"}"}'
```

**MCP exec_js 方式**：

```javascript
// API 直调（推荐，绕过 Cloudflare）
const result = await window.__claudeChannel.askViaAPI("你好")
// 返回: { ok: true, content: "...", raw: "SSE原始数据..." }

// DOM 模拟方式
await window.__claudeChannel.ask("你好")
```

#### 特殊功能

- **API 直调**：`askViaAPI(prompt)` 在浏览器上下文内调用 Claude API，利用已有 Cookie 绕过 Cloudflare 反爬
- **Artifacts 提取**：`getArtifacts()` 获取 Claude Artifacts 内容（代码、文档、React 组件）
- **组织发现**：`discoverOrganization()` 自动发现 organizationId
- **对话创建**：`createConversation()` 通过 API 创建新对话获取 UUID
- **思维链检测**：`getAnswer()` 返回 `thinking` 字段（扩展思维内容）
- **ProseMirror 兼容**：输入框支持 ProseMirror 编辑器段落包裹

#### 支持的模型

| 模型 ID | 名称 | 上下文窗口 |
|---------|------|-----------|
| claude-sonnet-4-6 | Claude Sonnet 4.6 | 200K |
| claude-opus-4-6 | Claude Opus 4.6 | 200K |
| claude-haiku-4-6 | Claude Haiku 4.6 | 200K |

---

### 3.3 DeepSeek

| 属性 | 值 |
|------|-----|
| **平台名称** | DeepSeek (深度求索) |
| **RPC 前缀** | `deepseek_` |
| **Channel 文件** | `deepseek-channel.js` v3.1.0 |
| **官方地址** | https://chat.deepseek.com |
| **Session ID** | `deepseek_session` |

#### RPC 函数列表

| RPC Action | 参数 | 返回值 | 说明 |
|------------|------|--------|------|
| `deepseek_chat` | `{ question: string }` | `{ ok, content, thought, searchResults, request_url, request_body, request_headers, response_headers, cookie, http_status }` | DOM 模拟 + XHR 拦截获取完整回复 |
| `deepseek_check_login` | 无 | `{ logged_in, url, is_chat_page, has_credential, has_input }` | 检测登录状态 |
| `deepseek_status` | 无 | `{ version, state, login, url, generating }` | 全局状态 |
| `deepseek_new_chat` | 无 | `{ ok, message }` | 重置对话 |
| `deepseek_models` | 无 | `Array<{ id, name }>` | 获取可用模型列表（三级策略） |

#### 调用示例

**HTTP RPC 方式**：

```bash
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/deepseek_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"action": "deepseek_chat", "param": "{\"question\": \"什么是量子计算？\"}"}'
```

**MCP exec_js 方式**：

```javascript
// DOM 模拟 + 轮询获取完整回复
const result = await window.__deepseekChannel.askViaDOM("什么是量子计算？")

// API 直调
const result = await window.__deepseekChannel.askViaAPI("你好", { model: "deepseek_chat" })
```

#### 特殊功能

- **深度思考 (R1)**：`toggleDeepThink()` 切换深度思考模式
- **联网搜索**：`toggleWebSearch()` 切换联网搜索
- **XHR 拦截器**：自动拦截 `/api/v0/chat/completion` 请求，解析 JSON Patch 格式 SSE 流
- **PoW 验证**：内置 SHA3/Keccak WASM 模块，自动处理 DeepSeek 的工作量证明挑战
- **思维链提取**：`getThoughtProcess()` 获取 R1 完整推理过程
- **三级模型发现**：API 查询 → DOM 提取 → 硬编码兜底

#### 支持的模型

| 模型 | 说明 |
|------|------|
| DeepSeek-V3 | V3 标准对话模型 |
| DeepSeek-R1 | R1 推理模型（含深度思考） |

---

### 3.4 Gemini (Google)

| 属性 | 值 |
|------|-----|
| **平台名称** | Gemini (Google) |
| **RPC 前缀** | `gemini_` |
| **Channel 文件** | `gemini-channel.js` |
| **官方地址** | https://gemini.google.com |
| **Session ID** | `gemini_session` |

#### RPC 函数列表

| RPC Action | 参数 | 返回值 | 说明 |
|------------|------|--------|------|
| `gemini_chat` | `{ question: string }` | `{ ok, content, ... }` | 发送消息获取回复 |
| `gemini_check_login` | 无 | `{ logged_in, ... }` | 检测 Google 登录状态 |
| `gemini_status` | 无 | `{ version, state, login, url, generating }` | 全局状态 |
| `gemini_new_chat` | 无 | `{ ok, message }` | 创建新对话 |
| `gemini_stream_data` | 无 | `{ ... }` | 获取 SSE 流拦截数据 |

#### 调用示例

**HTTP RPC 方式**：

```bash
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/gemini_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"action": "gemini_chat", "param": "{\"question\": \"解释一下机器学习\"}"}'
```

**MCP exec_js 方式**：

```javascript
const result = await window.__geminiChannel.askViaAPI("解释一下机器学习")
```

#### 特殊功能

- **SSE 流数据**：`gemini_stream_data` 获取拦截到的流式响应原始数据
- **Google 登录态**：复用 Google 账号的浏览器登录 Cookie

---

### 3.5 豆包 Doubao (字节跳动)

| 属性 | 值 |
|------|-----|
| **平台名称** | 豆包 Doubao (字节跳动) |
| **RPC 前缀** | `doubao_` |
| **Channel 文件** | `doubao-channel.js` |
| **官方地址** | https://www.doubao.com |
| **Session ID** | `doubao_session` |

#### RPC 函数列表

| RPC Action | 参数 | 返回值 | 说明 |
|------------|------|--------|------|
| `doubao_chat` | `{ question: string }` | `{ ok, content, ... }` | 发送消息获取回复 |
| `doubao_check_login` | 无 | `{ logged_in, ... }` | 检测登录状态 |
| `doubao_status` | 无 | `{ version, state, login, url, generating }` | 全局状态 |
| `doubao_new_chat` | 无 | `{ ok, message }` | 创建新对话 |
| `doubao_conversations` | 无 | `Array<{ title, url }>` | 获取对话列表 |
| `doubao_models` | 无 | `Array<{ id, name }>` | 获取可用模型列表 |

#### 调用示例

**HTTP RPC 方式**：

```bash
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/doubao_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"action": "doubao_chat", "param": "{\"question\": \"帮我写一首关于春天的诗\"}"}'
```

**MCP exec_js 方式**：

```javascript
const result = await window.__doubaoChannel.askViaDOM("帮我写一首关于春天的诗")
```

#### 特殊功能

- **对话列表管理**：`doubao_conversations` 获取历史对话列表
- **模型列表**：`doubao_models` 动态获取可用模型
- **字节登录态**：复用字节跳动账号体系

---

### 3.6 Kimi (月之暗面)

| 属性 | 值 |
|------|-----|
| **平台名称** | Kimi (月之暗面 / Moonshot AI) |
| **RPC 前缀** | `kimi_` |
| **Channel 文件** | `kimi-channel.js` |
| **官方地址** | https://kimi.moonshot.cn |
| **Session ID** | `kimi_session` |

#### RPC 函数列表

| RPC Action | 参数 | 返回值 | 说明 |
|------------|------|--------|------|
| `kimi_chat` | `{ question: string }` | `{ ok, content, ... }` | 发送消息获取回复 |
| `kimi_check_login` | 无 | `{ logged_in, ... }` | 检测登录状态 |
| `kimi_status` | 无 | `{ version, state, login, url, generating }` | 全局状态 |
| `kimi_new_chat` | 无 | `{ ok, message }` | 创建新对话 |
| `kimi_models` | 无 | `Array<{ id, name }>` | 获取模型列表 |

#### 调用示例

**HTTP RPC 方式**：

```bash
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/kimi_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"action": "kimi_chat", "param": "{\"question\": \"总结这篇文章的要点\"}"}'
```

**MCP exec_js 方式**：

```javascript
const result = await window.__kimiChannel.askViaDOM("总结这篇文章的要点")
```

#### 特殊功能

- **超长文本**：Kimi 支持 200K+ token 上下文窗口
- **文件分析**：支持上传文件进行分析和总结

---

### 3.7 通义千问 Qwen (阿里云)

| 属性 | 值 |
|------|-----|
| **平台名称** | 通义千问 Qwen (阿里云) — 国际版 |
| **RPC 前缀** | `qwen_` |
| **Channel 文件** | `qwen-channel.js` |
| **官方地址** | https://chat.qwen.ai |
| **Session ID** | `qwen_session` |

#### RPC 函数列表

| RPC Action | 参数 | 返回值 | 说明 |
|------------|------|--------|------|
| `qwen_chat` | `{ question: string }` | `{ ok, content, ... }` | 发送消息获取回复 |
| `qwen_check_login` | 无 | `{ logged_in, ... }` | 检测登录状态 |
| `qwen_status` | 无 | `{ version, state, login, url, generating }` | 全局状态 |
| `qwen_new_chat` | 无 | `{ ok, message }` | 创建新对话 |

#### 调用示例

**HTTP RPC 方式**：

```bash
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/qwen_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"action": "qwen_chat", "param": "{\"question\": \"用 Python 写一个冒泡排序\"}"}'
```

---

### 3.8 通义千问国内 Qwen CN

| 属性 | 值 |
|------|-----|
| **平台名称** | 通义千问国内版 |
| **RPC 前缀** | `qwen_cn_` |
| **Channel 文件** | `qwen-cn-channel.js` |
| **官方地址** | https://tongyi.aliyun.com |
| **Session ID** | `qwen_cn_session` |

#### RPC 函数列表

| RPC Action | 参数 | 返回值 | 说明 |
|------------|------|--------|------|
| `qwen_cn_chat` | `{ question: string }` | `{ ok, content, ... }` | 发送消息获取回复 |
| `qwen_cn_check_login` | 无 | `{ logged_in, ... }` | 检测阿里云登录状态 |
| `qwen_cn_status` | 无 | `{ version, state, login, url, generating }` | 全局状态 |
| `qwen_cn_new_chat` | 无 | `{ ok, message }` | 创建新对话 |
| `qwen_cn_stop` | 无 | `{ ok, message }` | 停止生成 |
| `qwen_cn_get_answer` | 无 | `{ ok, content, ... }` | 获取最新回答 |

#### 调用示例

**HTTP RPC 方式**：

```bash
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/qwen_cn_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"action": "qwen_cn_chat", "param": "{\"question\": \"用 Python 写一个冒泡排序\"}"}'
```

#### 特殊功能

- **停止生成**：`qwen_cn_stop` 中断回答生成
- **获取回答**：`qwen_cn_get_answer` 主动获取最新回答（适用于 CDP 输入场景）
- **阿里云登录**：使用阿里云国内账号登录

---

### 3.9 文心一言 Wenxin (百度)

| 属性 | 值 |
|------|-----|
| **平台名称** | 文心一言 Wenxin (百度) |
| **RPC 前缀** | `wenxin_` |
| **Channel 文件** | `wenxin-channel.js` |
| **官方地址** | https://yiyan.baidu.com |
| **Session ID** | `wenxin_session` |

#### RPC 函数列表

| RPC Action | 参数 | 返回值 | 说明 |
|------------|------|--------|------|
| `wenxin_chat` | `{ question: string }` | `{ ok, content, request_url, request_body, request_headers, response_headers, cookie, http_status }` | 发送消息获取回复（含网络元数据） |
| `wenxin_check_login` | 无 | `{ logged_in, ... }` | 检测百度登录状态 |
| `wenxin_status` | 无 | `{ version, state, login, url, generating }` | 全局状态 |
| `wenxin_new_chat` | 无 | `{ ok, message }` | 创建新对话 |
| `wenxin_models` | 无 | `Array<{ id, name }>` | 获取可用模型列表 |

#### 调用示例

**HTTP RPC 方式**：

```bash
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/wenxin_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"action": "wenxin_chat", "param": "{\"question\": \"介绍一下百度文心大模型\"}"}'
```

#### 特殊功能

- **API 直调**：浏览器上下文内调用文心一言 API
- **百度登录态**：复用百度账号 Cookie（BDUSS 等）
- **网络元数据**：返回完整的请求/响应头、Cookie、HTTP 状态码

---

### 3.10 智谱清言 GLM (智谱AI)

| 属性 | 值 |
|------|-----|
| **平台名称** | 智谱清言 GLM (智谱AI / Zhipu) |
| **RPC 前缀** | `glm_` |
| **Channel 文件** | `glm-channel.js` |
| **官方地址** | https://chatglm.cn |
| **Session ID** | `glm_session` |

#### RPC 函数列表

| RPC Action | 参数 | 返回值 | 说明 |
|------------|------|--------|------|
| `glm_chat` | `{ question: string }` | `{ ok, content, ... }` | 发送消息获取回复 |
| `glm_check_login` | 无 | `{ logged_in, ... }` | 检测登录状态 |
| `glm_status` | 无 | `{ version, state, login, url, generating }` | 全局状态 |
| `glm_new_chat` | 无 | `{ ok, message }` | 创建新对话 |
| `glm_models` | 无 | `Array<{ id, name }>` | 获取模型列表 |

#### 调用示例

**HTTP RPC 方式**：

```bash
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/glm_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"action": "glm_chat", "param": "{\"question\": \"什么是大语言模型？\"}"}'
```

---

### 3.11 智谱国际 GLM International

| 属性 | 值 |
|------|-----|
| **平台名称** | 智谱国际 GLM International |
| **RPC 前缀** | `glm_intl_` |
| **Channel 文件** | `glm-intl-channel.js` |
| **官方地址** | https://chatglm.ai (国际版) |
| **Session ID** | `glm_intl_session` |

#### RPC 函数列表

| RPC Action | 参数 | 返回值 | 说明 |
|------------|------|--------|------|
| `glm_intl_chat` | `{ question: string }` | `{ ok, content, ... }` | 发送消息获取回复 |
| `glm_intl_check_login` | 无 | `{ logged_in, ... }` | 检测登录状态 |
| `glm_intl_status` | 无 | `{ version, state, login, url, generating }` | 全局状态 |
| `glm_intl_new_chat` | 无 | `{ ok, message }` | 创建新对话 |

#### 调用示例

**HTTP RPC 方式**：

```bash
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/glm_intl_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"action": "glm_intl_chat", "param": "{\"question\": \"What is deep learning?\"}"}'
```

#### 特殊功能

- **英文界面**：面向国际用户的 GLM 版本
- **独立账号体系**：与国内版 `glm_` 使用不同的登录系统

---

### 3.12 Grok (xAI)

| 属性 | 值 |
|------|-----|
| **平台名称** | Grok (xAI / Elon Musk) |
| **RPC 前缀** | `grok_` |
| **Channel 文件** | `grok-channel.js` |
| **官方地址** | https://grok.x.ai |
| **Session ID** | `grok_session` |

#### RPC 函数列表

| RPC Action | 参数 | 返回值 | 说明 |
|------------|------|--------|------|
| `grok_chat` | `{ question: string }` | `{ ok, content, ... }` | 发送消息获取回复 |
| `grok_check_login` | 无 | `{ logged_in, ... }` | 检测 X/Twitter 登录状态 |
| `grok_status` | 无 | `{ version, state, login, url, generating }` | 全局状态 |
| `grok_new_chat` | 无 | `{ ok, message }` | 创建新对话 |

#### 调用示例

**HTTP RPC 方式**：

```bash
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/grok_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"action": "grok_chat", "param": "{\"question\": \"Tell me a joke\"}"}'
```

#### 特殊功能

- **X/Twitter 集成**：通过 X 账号登录使用 Grok

---

### 3.13 Perplexity

| 属性 | 值 |
|------|-----|
| **平台名称** | Perplexity AI |
| **RPC 前缀** | `perplexity_` |
| **Channel 文件** | `perplexity-channel.js` |
| **官方地址** | https://www.perplexity.ai |
| **Session ID** | `perplexity_session` |

#### RPC 函数列表

| RPC Action | 参数 | 返回值 | 说明 |
|------------|------|--------|------|
| `perplexity_chat` | `{ question: string }` | `{ ok, content, ... }` | 发送消息获取回复 |
| `perplexity_check_login` | 无 | `{ logged_in, ... }` | 检测登录状态 |
| `perplexity_status` | 无 | `{ version, state, login, url, generating }` | 全局状态 |
| `perplexity_new_chat` | 无 | `{ ok, message }` | 创建新对话 |

#### 调用示例

**HTTP RPC 方式**：

```bash
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/perplexity_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"action": "perplexity_chat", "param": "{\"question\": \"最新的 AI 新闻有哪些？\"}"}'
```

#### 特殊功能

- **搜索增强**：Perplexity 以搜索增强生成（RAG）为核心，回答自带引用来源
- **实时信息**：支持获取互联网最新信息

---

### 3.14 讯飞星火 Spark (科大讯飞)

| 属性 | 值 |
|------|-----|
| **平台名称** | 讯飞星火 Spark (科大讯飞 / iFLYTEK) |
| **RPC 前缀** | `spark_` |
| **Channel 文件** | `spark-channel.js` |
| **官方地址** | https://xinghuo.xfyun.cn |
| **Session ID** | `spark_session` |

#### RPC 函数列表

| RPC Action | 参数 | 返回值 | 说明 |
|------------|------|--------|------|
| `spark_chat` | `{ question: string }` | `{ ok, content, ... }` | 发送消息获取回复 |
| `spark_check_login` | 无 | `{ logged_in, ... }` | 检测讯飞登录状态 |
| `spark_status` | 无 | `{ version, state, login, url, generating }` | 全局状态 |
| `spark_new_chat` | 无 | `{ ok, message }` | 创建新对话 |
| `spark_get_answer` | 无 | `{ ok, content, ... }` | 获取最新回答 |
| `spark_navigate_desk` | 无 | `{ ok, ... }` | 导航到星火工作台 |

#### 调用示例

**HTTP RPC 方式**：

```bash
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/spark_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"action": "spark_chat", "param": "{\"question\": \"讯飞星火和其他大模型有什么区别？\"}"}'
```

#### 特殊功能

- **工作台导航**：`spark_navigate_desk` 跳转到星火工作台页面
- **获取回答**：`spark_get_answer` 主动拉取最新回答（适用于异步场景）

---

### 3.15 腾讯元宝 Yuanbao (腾讯)

| 属性 | 值 |
|------|-----|
| **平台名称** | 腾讯元宝 Yuanbao (腾讯) |
| **RPC 前缀** | `yuanbao_` |
| **Channel 文件** | `yuanbao-channel.js` |
| **官方地址** | https://yuanbao.tencent.com |
| **Session ID** | `yuanbao_session` |

#### RPC 函数列表

| RPC Action | 参数 | 返回值 | 说明 |
|------------|------|--------|------|
| `yuanbao_chat` | `{ question: string }` | `{ ok, content, ... }` | 发送消息获取回复 |
| `yuanbao_check_login` | 无 | `{ logged_in, ... }` | 检测 QQ/微信登录状态 |
| `yuanbao_status` | 无 | `{ version, state, login, url, generating }` | 全局状态 |
| `yuanbao_new_chat` | 无 | `{ ok, message }` | 创建新对话 |
| `yuanbao_get_answer` | 无 | `{ ok, content, ... }` | 获取最新回答 |
| `yuanbao_api_status` | 无 | `{ ... }` | API 连接状态 |
| `yuanbao_models` | 无 | `Array<{ id, name }>` | 获取模型列表 |

#### 调用示例

**HTTP RPC 方式**：

```bash
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/yuanbao_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"action": "yuanbao_chat", "param": "{\"question\": \"用 Go 实现一个 HTTP 服务器\"}"}'
```

#### 特殊功能

- **QQ/微信登录**：支持腾讯 QQ 或微信扫码登录
- **API 状态检测**：`yuanbao_api_status` 检查 API 连通性
- **模型列表**：`yuanbao_models` 获取混元等可用模型

---

### 3.16 阶跃星辰 LongCat (StepFun)

| 属性 | 值 |
|------|-----|
| **平台名称** | 阶跃星辰 LongCat (StepFun) |
| **RPC 前缀** | `longcat_` |
| **Channel 文件** | `longcat-channel.js` |
| **官方地址** | https://yuewen.cn |
| **Session ID** | `longcat_session` |

#### RPC 函数列表

| RPC Action | 参数 | 返回值 | 说明 |
|------------|------|--------|------|
| `longcat_chat` | `{ question: string }` | `{ ok, content, ... }` | 发送消息获取回复 |
| `longcat_check_login` | 无 | `{ logged_in, ... }` | 检测登录状态 |
| `longcat_status` | 无 | `{ version, state, login, url, generating }` | 全局状态 |
| `longcat_new_chat` | 无 | `{ ok, message }` | 创建新对话 |
| `longcat_get_answer` | 无 | `{ ok, content, ... }` | 获取最新回答 |

#### 调用示例

**HTTP RPC 方式**：

```bash
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/longcat_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"action": "longcat_chat", "param": "{\"question\": \"推荐一些好看的科幻小说\"}"}'
```

#### 特殊功能

- **超长文本**：阶跃星辰以超长上下文处理为特色
- **获取回答**：`longcat_get_answer` 主动获取最新回答

---

### 3.17 小米MiMo

| 属性 | 值 |
|------|-----|
| **平台名称** | 小米MiMo |
| **RPC 前缀** | `xiaomimo_` |
| **Channel 文件** | `xiaomimo-channel.js` |
| **官方地址** | https://mimo.xiaomi.com |
| **Session ID** | `xiaomimo_session` |

#### RPC 函数列表

| RPC Action | 参数 | 返回值 | 说明 |
|------------|------|--------|------|
| `xiaomimo_chat` | `{ question: string }` | `{ ok, content, ... }` | 发送消息获取回复 |
| `xiaomimo_check_login` | 无 | `{ logged_in, ... }` | 检测小米登录状态 |
| `xiaomimo_status` | 无 | `{ version, state, login, url, generating }` | 全局状态 |
| `xiaomimo_new_chat` | 无 | `{ ok, message }` | 创建新对话 |
| `xiaomimo_models` | 无 | `Array<{ id, name }>` | 获取模型列表 |

#### 调用示例

**HTTP RPC 方式**：

```bash
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/xiaomimo_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"action": "xiaomimo_chat", "param": "{\"question\": \"小米 MiMo 有什么特色？\"}"}'
```

#### 特殊功能

- **小米生态**：集成小米账号登录体系
- **模型列表**：`xiaomimo_models` 获取 MiMo 可用模型

---

### 3.18 Copilot (Microsoft)

| 属性 | 值 |
|------|-----|
| **平台名称** | Microsoft Copilot |
| **RPC 前缀** | `copilot_` |
| **Channel 文件** | `copilot-channel.js` (规划中) |
| **官方地址** | https://copilot.microsoft.com |
| **Session ID** | `copilot_session` |

> ⚠️ **状态**：规划中，Channel JS 尚未实现

#### 预期接口

| RPC Action | 说明 |
|------------|------|
| `copilot_chat` | 发送消息获取回复 |
| `copilot_check_login` | 检测 Microsoft 登录状态 |
| `copilot_status` | 全局状态 |
| `copilot_new_chat` | 创建新对话 |

---

### 3.19 Coze (字节跳动)

| 属性 | 值 |
|------|-----|
| **平台名称** | Coze (字节跳动) |
| **RPC 前缀** | `coze_` |
| **Channel 文件** | `coze-channel.js` (规划中) |
| **官方地址** | https://www.coze.com |
| **Session ID** | `coze_session` |

> ⚠️ **状态**：规划中，Channel JS 尚未实现

#### 预期接口

| RPC Action | 说明 |
|------------|------|
| `coze_chat` | 发送消息获取回复 |
| `coze_check_login` | 检测登录状态 |
| `coze_status` | 全局状态 |
| `coze_new_chat` | 创建新对话 |

---

## 4. 通用纳米接口

### 📡 360 纳米搜索 (Nami)

| 属性 | 值 |
|------|-----|
| **平台名称** | 360 纳米搜索 Nami (360 集团) |
| **RPC 前缀** | `nami_` |
| **Channel 文件** | `nami-channel.js` v1.0.0 |
| **官方地址** | https://www.n.cn |
| **Session ID** | `nami_session` |

纳米搜索是 360 推出的 AI 搜索引擎，集成 DeepSeek、智脑、通义千问等多个大模型。通过 `nami_` 前缀即可调用。

#### RPC 函数列表

| RPC Action | 参数 | 返回值 | 说明 |
|------------|------|--------|------|
| `nami_chat` | `{ question: string }` | `{ ok, content, thinking, references, model, usage, conversationId, msgId, rawSSE, request_url, request_body, request_headers, cookie }` | 完整对话（含 SSE 拦截数据和网络元数据） |
| `nami_fill` | `{ text: string }` | `{ ok, ... }` | 仅填入文字到输入框（不发送） |
| `nami_wait` | `{ seconds: number }` | `{ ... }` | 等待回复完成 |
| `nami_check_login` | 无 | `{ logged_in, url, is_chat_page, has_auth, has_input, has_avatar, has_login_btn, has_send_btn }` | 检测 360 QUC 登录状态 |
| `nami_status` | 无 | `{ version, state, login, url, generating }` | 全局状态 |
| `nami_new_chat` | 无 | `{ ok, message }` | 创建新对话 |
| `nami_get_answer` | 无 | `{ ok, content, thinking, references, model, usage, eventCount, conversationId, rawSSE }` | 获取最新回答（优先 SSE 拦截，降级 DOM） |

#### 调用示例

**HTTP RPC 方式**：

```bash
# 发送对话
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/nami_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 60 \
  -d '{"action": "nami_chat", "param": "{\"question\": \"推荐3个青岛必去景点\"}"}'
```

```bash
# 检查登录状态
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/nami_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 15 \
  -d '{"action": "nami_check_login", "param": "{}"}'
```

**CDP 三步编排**（推荐，绕过 React 受控组件限制）：

```bash
# 步骤 1：CDP 逐字符键盘输入
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/nami_session/input \
  -H "Content-Type: application/json" \
  -m 15 \
  -d '{"text": "推荐3个青岛必去景点"}'

# 步骤 2：CDP 发送 Enter 键
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/nami_session/keypress \
  -H "Content-Type: application/json" \
  -m 15 \
  -d '{"key": "Enter"}'

# 步骤 3：等待后获取回答
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions/nami_session/rpc/call \
  -H "Content-Type: application/json" \
  -m 15 \
  -d '{"action": "nami_get_answer", "param": "{}"}'
```

**Python 调用示例**：

```python
import requests
import json
import time

BASE_URL = "http://127.0.0.1:9094"
SESSION_ID = "nami_session"
CALL_API = f"{BASE_URL}/api/v1/webhubrpa/sessions/{SESSION_ID}/rpc/call"

# 发送对话
result = requests.post(CALL_API, json={
    "action": "nami_chat",
    "param": json.dumps({"question": "推荐3个青岛必去景点"}, ensure_ascii=False)
}, timeout=60)

data = result.json()
if data.get("success"):
    answer = json.loads(data["data"])
    print(f"回答: {answer.get('content', '')[:200]}")
    print(f"模型: {answer.get('model', '')}")
    print(f"Token: {answer.get('usage', {})}")
```

#### 特殊功能

- **三重拦截器**：fetch + XHR + EventSource 全覆盖，确保 SSE 流不遗漏
- **结构化 SSE 解析**：解析纳米专有的 event:102 JSON 结构化推送格式
- **CDP 三步编排**：通过 CDP 真实键盘事件绕过 React contenteditable 受控组件
- **完整网络元数据**：返回原始请求 URL、请求体、请求头、Cookie、响应头
- **思考过程提取**：捕获 `agentThink` 类型的思考过程
- **引用链接提取**：自动提取搜索引用和参考来源
- **Token 消耗统计**：解析 `convertFinalSummary` 中的 token 使用量

---

## 5. 矩阵管理

### 🎛️ 一键启停所有 AI 会话

SkyTower 提供 `manager.sh` 管理脚本，支持全栈服务的启动、停止、重启和监控。

#### 服务管理命令

```bash
# 启动全栈服务（编译 + 后端 + 前端）
./manager.sh start

# 停止所有服务
./manager.sh stop

# 重启
./manager.sh restart

# 查看状态
./manager.sh status

# 查看日志
./manager.sh logs 100
```

#### 会话管理 API

```bash
# 获取所有活跃会话
curl -m 10 http://127.0.0.1:9094/api/v1/webhubrpa/sessions

# 启动指定 AI 会话
curl -X POST http://127.0.0.1:9094/api/v1/webhubrpa/sessions \
  -H "Content-Type: application/json" \
  -m 15 \
  -d '{"session_id": "chatgpt_session", "url": "https://chatgpt.com"}'

# 查看会话状态
curl -m 10 http://127.0.0.1:9094/api/v1/webhubrpa/sessions/chatgpt_session

# 关闭指定会话
curl -X DELETE -m 10 http://127.0.0.1:9094/api/v1/webhubrpa/sessions/chatgpt_session
```

#### 批量会话配置

在 `config.conf` 中配置需要自动启动的 AI 会话：

```ini
# AI 对话会话配置
[sessions.chatgpt]
url = https://chatgpt.com
channel = chatgpt-channel.js

[sessions.claude]
url = https://claude.ai
channel = claude-channel.js

[sessions.deepseek]
url = https://chat.deepseek.com
channel = deepseek-channel.js
```

#### 监控架构

```mermaid
graph TB
    subgraph 管理层
        M[manager.sh] -->|start/stop| B[SkyTower 后端]
        M -->|start/stop| F[前端 UI]
    end

    subgraph 会话层
        B -->|管理| S1[chatgpt_session]
        B -->|管理| S2[claude_session]
        B -->|管理| S3[deepseek_session]
        B -->|管理| SN[...更多会话]
    end

    subgraph 监控
        B -->|状态| API[/api/v1/webhubrpa/sessions]
        API -->|JSON| MON[监控面板 / 报警]
    end

    F -->|HTTP| B
```

#### 会话健康检查

使用 `_check_login` 接口进行会话健康检查：

```bash
# 检查所有 AI 平台登录状态
for session in chatgpt claude deepseek gemini doubao kimi qwen wenxin glm grok perplexity spark yuanbao longcat xiaomimo nami; do
  echo "--- ${session} ---"
  curl -s -m 10 http://127.0.0.1:9094/api/v1/webhubrpa/sessions/${session}_session/rpc/call \
    -H "Content-Type: application/json" \
    -d "{\"action\": \"${session}_check_login\", \"param\": \"{}\"}"
  echo ""
done
```

---

## 📚 参考资料

- 📂 Channel 源码: `sky_tower_dist/libs/channels/ai/`
- 📂 调用示例: `docs/examples/ai/`
- 📂 渠道索引: `channels_index.md`
- 🔗 SkyTower API: `http://127.0.0.1:9094`
- 🖥️ 工作台 UI: `http://127.0.0.1:9094/sky_tower/`
