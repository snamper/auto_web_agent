<div align="center">

# 🌐 Auto Web Agent

**AI-Native Intelligent Web Processing Engine Powered by RuleGo**

*The first platform that unifies Rule Engine + Browser Automation + AI Aggregation + MCP Protocol*

<br/>

[![Go Version](https://img.shields.io/badge/Go-1.24+-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)
[![MCP Compatible](https://img.shields.io/badge/MCP-Compatible-8A2BE2?style=flat-square)](https://modelcontextprotocol.io/)
[![RuleGo](https://img.shields.io/badge/Built%20with-RuleGo-FF6B35?style=flat-square)](https://github.com/rulego/rulego)

<p>
  <a href="README.md">English</a> · <a href="README_ZH.md">中文</a>
</p>

</div>

---

<div align="center">

### 🎯 Give AI Agents Real Browser Power & Full-Spectrum Data Access

</div>

> **Auto Web Agent ≠ Traditional RPA**. It is the first intelligent automation platform that unifies **Rule Engine + Browser Automation + AI Conversation Aggregation + MCP Protocol** into a single, cohesive system.

---

<table>
<tr>
<td align="center"><b>🧠 19 AI Platforms</b><br/>One interface to rule them all</td>
<td align="center"><b>🌐 15 MCP Tools</b><br/>AI-native browser control</td>
<td align="center"><b>📡 14 Social Channels</b><br/>XHS / Twitter / Douyin in one click</td>
<td align="center"><b>🔌 25+ Public APIs</b><br/>Finance / News / Tools on demand</td>
</tr>
<tr>
<td align="center"><b>🛡️ Anti-Fingerprint</b><br/>Stealth mode bypasses bot detection</td>
<td align="center"><b>⚡ Live Screencasting</b><br/>WebSocket millisecond-level sync</td>
<td align="center"><b>🔗 RuleGo Orchestration</b><br/>Zero-code visual automation</td>
<td align="center"><b>🏗️ 1000+ Components</b><br/>IoT / AI / ETL plug & play</td>
</tr>
</table>

---

## 🏗️ Architecture

```mermaid
graph TB
    subgraph Clients["🖥️ Clients"]
        User["👤 User / Sky Tower UI"]
        Agent["🤖 AI Agent (Claude / Cursor / Claw)"]
    end

    subgraph Protocol["🔌 Protocol Layer"]
        MCP["MCP SSE"]
        HTTP["HTTP REST API"]
        WS["WebSocket Screencast"]
    end

    subgraph Server["🌐 Auto Web Agent Server"]
        WebHub["🌐 WebHub Engine<br/>Browser Automation"]
        RuleGo["🔗 RuleGo Engine<br/>Rule Chain Orchestration"]
        MCPSvc["🔧 MCP Service<br/>Tool Registry"]
        Matrix["📡 Channel Matrix<br/>Multi-Platform Aggregation"]
    end

    subgraph External["☁️ External Services"]
        Chrome["🌍 Chrome / Chromium"]
        AI["🧠 19 AI Platforms<br/>ChatGPT / DeepSeek / Kimi..."]
        Social["📱 14 Social Channels<br/>XHS / Twitter / Douyin..."]
        API["🔌 25+ Public APIs<br/>News / Finance / Tools..."]
    end

    User --> HTTP
    User --> WS
    Agent --> MCP
    Agent --> HTTP

    MCP --> MCPSvc
    HTTP --> RuleGo
    HTTP --> WebHub
    WS --> WebHub

    WebHub --> Chrome
    MCPSvc --> RuleGo
    Matrix --> AI
    Matrix --> Social
    RuleGo --> API
```

---

## 🤔 Why Auto Web Agent?

| Feature | Auto Web Agent | Traditional RPA | Browser Extensions | API Aggregators |
|:--------|:--------:|:---------------:|:------------------:|:---------------:|
| MCP Protocol Native | ✅ | ❌ | ❌ | ❌ |
| Rule Engine Orchestration | ✅ RuleGo | ⚠️ Limited | ❌ | ❌ |
| 19 AI Platform Aggregation | ✅ No API Key | ❌ | ⚠️ Single | ⚠️ API Key Required |
| Anti-Fingerprint Detection | ✅ Built-in | ❌ | ❌ | N/A |
| Live Browser Screencasting | ✅ WebSocket | ⚠️ VNC | ❌ | N/A |
| Public API → MCP Auto-Register | ✅ Zero-code | ❌ | ❌ | ❌ |
| 1000+ Extensible Components | ✅ | ⚠️ Limited | ❌ | ❌ |
| Multi-Tenant Isolation | ✅ | ⚠️ | ❌ | ⚠️ |

---

## 📸 Screenshots

<!-- TODO: Replace with actual screenshots after deployment -->
<!-- Recommended screenshots:
  1. Sky Tower Dashboard — Session management overview
  2. Live Screencast — Real-time browser view
  3. Rule Chain Editor — Visual workflow orchestration
  4. MCP Tools Center — Tool documentation & testing
  5. Public API Center — API catalog & online testing
  6. AI Channel Matrix — Multi-platform session management
-->

> 🖼️ Screenshots coming soon — Star ⭐ this repo to stay updated!

---

## ✨ Core Features

### 🤖 WebHub Browser Engine
- Headless/headed browser control powered by [go-rod](https://github.com/go-rod/rod) + WebDriver BiDi
- **Anti-detection**: Built-in stealth mode bypasses mainstream bot detection
- **Multi-session concurrency**: Run multiple independent browser instances simultaneously
- **Live screencasting**: Real-time browser screen streaming via WebSocket
- **Credential caching**: Automatic login state management with cookie persistence
- **Health monitoring**: Auto heartbeat detection + crash recovery
- **Proxy pool**: Per-session proxy assignment with rotation support

### 🔗 RPA Rule Chain Orchestration
- Visual **rule chain** orchestration based on RuleGo DSL
- **Cron jobs** and **event triggers** for automated execution
- Rich automation nodes: page navigation, element interaction, data extraction, screenshots
- **StreamSQL** real-time data stream processing
- **JavaScript scripting** for custom logic extension

### 🖥️ Sky Tower Management UI
- Modern admin dashboard built with Vue 3 + Vite + TailwindCSS
- **Instance Workstation**: Unified management for all browser sessions
- **Live Screencast Viewer**: Real-time browser observation with mouse/keyboard interaction
- **Visual Chain Editor**: Drag-and-drop node orchestration
- **MCP Tools Center**: Tool documentation with online testing
- **Public API Center**: 25+ categories with parameter forms and live testing
- **Account / Proxy / Vault Management**: Centralized resource management

### 🔌 MCP Protocol Integration
- Auto-registers components, chains, and APIs as **MCP tools**
- 15 browser automation tools + 6 system management tools
- Direct invocation from AI assistants (Claude, Cursor, Claw, Hermes, etc.)
- **Public API chains auto-register** as MCP tools — add a rule chain, gain an AI-callable tool
- Multi-server parallel support — connect multiple Auto Web Agent instances simultaneously

### 📡 AI Channel Matrix (19 Platforms)

| Platform | Status | Platform | Status |
|:---------|:------:|:---------|:------:|
| ChatGPT | ✅ | Claude | ✅ |
| DeepSeek | ✅ | Gemini | ✅ |
| 豆包 (Doubao) | ✅ | Kimi | ✅ |
| 通义千问 (Qwen) | ✅ | 文心一言 (Wenxin) | ✅ |
| 智谱清言 (GLM) | ✅ | Grok | ✅ |
| Perplexity | ✅ | 讯飞星火 (Spark) | ✅ |
| 腾讯元宝 (Yuanbao) | ✅ | 阶跃星辰 (LongCat) | ✅ |
| 小米 MiMo | ✅ | Copilot | ✅ |
| MiniMax | ✅ | 百川 (Baichuan) | ✅ |
| Coze | ✅ | | |

### 📱 Social Channel Matrix (14 Channels)

| Channel | Status | Channel | Status |
|:--------|:------:|:--------|:------:|
| 小红书 (XHS) | ✅ | Twitter / X | ✅ |
| 微博 (Weibo) | ✅ | 抖音 (Douyin) | ✅ |
| B站 (Bilibili) | ✅ | YouTube | ✅ |
| LinkedIn | ✅ | Reddit | ✅ |
| GitHub | ✅ | 微信公众号 (WeChat) | ✅ |
| 小宇宙 Podcast | ✅ | Exa Search | ✅ |
| RSS | ✅ | Forum / Generic Web | ✅ |

### 🔌 Public API Categories (25+)

| Category | Examples |
|:---------|:---------|
| 📰 Trending & News | Weibo Hot Search, Zhihu Trending, Baidu Hot |
| 💰 Finance & Markets | Stocks, Forex, Crypto prices |
| 🛠️ Developer Tools | IP Lookup, DNS, Port Scan, Whois |
| 🔒 Security Intel | CVE Database, Vulnerability Feeds |
| 🔍 Search Engines | Multi-source search aggregation |
| 🎨 Design Assets | Images, Icons, Color palettes |
| 📚 Knowledge & Academia | Wikipedia, Academic papers |
| 🎬 Entertainment | Music, Movies, Anime |
| 🍽️ Food & Lifestyle | Recipes, Nutrition, Daily tips |
| 🏛️ Government Data | Public statistics, Open data |

> All Public API chains (`public_api_*`) auto-register as MCP tools — AI agents can call them directly.

---

## 🔌 MCP Integration

### Connection

```
SSE Endpoint:     http://<HOST>:9537/api/v1/mcp/<API_KEY>/sse
Message Endpoint: http://<HOST>:9537/api/v1/mcp/<API_KEY>/message
```

### Single Server Config

```json
{
  "mcpServers": {
    "skytower": {
      "url": "http://your-server:9537/api/v1/mcp/your-api-key/sse"
    }
  }
}
```

### Multi-Server Parallel (Service Pool)

Multiple Auto Web Agent instances registered simultaneously — AI agents call tools from **all servers at once**:

```json
{
  "mcpServers": {
    "sky-ai": {
      "url": "https://ai-server:9537/api/v1/mcp/key1/sse"
    },
    "sky-crawler": {
      "url": "https://crawler-server:9537/api/v1/mcp/key2/sse"
    },
    "sky-local": {
      "url": "http://localhost:9537/api/v1/mcp/key3/sse"
    }
  }
}
```

### MCP Tools Overview

| Category | Count | Tools |
|:---------|:-----:|:------|
| Session Management | 4 | list / info / create / stop |
| Page Operations | 5 | navigate / screenshot / exec_js / get_dom / get_cookies |
| Interaction | 2 | click / input |
| Tab Management | 4 | list / open / close / focus |
| System Monitoring | 2 | stats / health_check |
| Rule Chain Mgmt | 4 | list / save / delete / execute |
| Public API | N | Auto-registered from `public_api_*` rule chains |
| RuleGo Components | 1000+ | Auto-registered (configurable) |

---

## 🚀 Quick Start

### Prerequisites

| Requirement | Version | Purpose |
|:------------|:--------|:--------|
| Go | 1.24+ | Backend compilation |
| Node.js | 18+ | Frontend build |
| Chrome/Chromium | Latest | Browser automation |

### 1. Build Backend

```bash
cd cmd/server

# Minimal build
go build .

# Full build (with AI, IoT, ETL extensions)
go build -tags "with_extend,with_ai,with_ci,with_iot,with_etl" .
```

<details>
<summary>📋 Available Build Tags</summary>

| Tag | Description |
|:----|:------------|
| `with_extend` | [rulego-components](https://github.com/rulego/rulego-components) extension components |
| `with_ai` | [rulego-components-ai](https://github.com/rulego/rulego-components-ai) AI components |
| `with_ci` | [rulego-components-ci](https://github.com/rulego/rulego-components-ci) CI/CD components |
| `with_iot` | [rulego-components-iot](https://github.com/rulego/rulego-components-iot) IoT components |
| `with_etl` | [rulego-components-etl](https://github.com/rulego/rulego-components-etl) ETL components |

</details>

### 2. Build Frontend

```bash
cd sky_tower_vue
npm install
npm run build
# Output → ../sky_tower_dist/
```

### 3. Start Server

```bash
./server -c="./config.conf"
```

| Service | URL |
|:--------|:----|
| Sky Tower UI | `http://localhost:9537/sky_tower/` |
| RuleGo Editor | `http://localhost:9537/editor/` |
| MCP SSE | `http://localhost:9537/api/v1/mcp/<apiKey>/sse` |

---

## 🚢 Deployment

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
Description=Auto Web Agent Server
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

## 🗺️ Roadmap

- [x] WebHub Browser Engine (go-rod + BiDi)
- [x] MCP Protocol Integration
- [x] 19 AI Platform Aggregation
- [x] 14 Social Channel Support
- [x] Public API Auto-Registration (1050+ APIs)
- [x] Live Screencasting via WebSocket
- [x] Anti-Fingerprint + Proxy Pool
- [ ] WebMCP 2.0 (Chrome 150+)
- [ ] Plugin Marketplace
- [ ] More AI Platforms (Llama, Mistral, etc.)
- [ ] Distributed Multi-Node Cluster
- [ ] Mobile App (React Native)

---

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📚 Documentation

| Doc | Description |
|:----|:------------|
| 📖 [MCP Tools Reference](docs/mcp-tools.md) | 21 fixed tools + dynamic registration |
| 🧠 [AI Platforms](docs/ai-platforms.md) | 19 AI platform RPC interfaces |
| 📡 [Social Channels](docs/social-channels.md) | 14 channel collection/interaction APIs |
| 🔌 [Public API Catalog](docs/public-api-catalog.md) | 1050+ API complete list |
| 🛡️ [Fingerprint Browser](docs/fingerprint-browser.md) | 6 engines + anti-detect stack |
| 🔗 [HTTP REST API](docs/http-api.md) | 190+ endpoint index |
| 🚢 [Deployment Guide](docs/deployment.md) | Build / Config / Deploy / Troubleshoot |

---

## 📜 License

This project is licensed under the Apache License 2.0 — see the [LICENSE](LICENSE) file for details.

RuleGo Editor is for learning purposes only — contact for commercial licensing.

---

## 📞 Contact

<div align="center">

<img src="screenshots/qq-group-qrcode.jpg" width="280" alt="QQ Group QR Code"/>

**QQ Group: 779187495** · **QQ: 76007400**

</div>

---

<div align="center">

**[⬆ Back to Top](#-auto-web-agent)**

Built with ❤️ by the Auto Web Agent Team

</div>
