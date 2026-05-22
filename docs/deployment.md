<!--
  文件: deployment.md
  功能: Auto Web Agent 部署运维完整指南
  涵盖: 系统要求、安装方式、配置详解、启停管理、监控告警、故障排查
  数据来源: Makefile, manager.sh, config.conf, Dockerfile, docker-compose.yml
  维护: 配置项变更或部署方式更新后需同步更新
  更新: 2026-05-22
-->

---
关键字: 部署, 运维, deployment, docker, docker-compose, systemd, 编译, 构建, 配置, 监控, 日志, 故障排查, 性能优化, 升级, 备份, 证书, HTTPS, TLS, 负载均衡, 高可用
---

<div align="center">

# 🚀 Auto Web Agent 部署运维指南

**多平台部署 · 容器化 · 系统服务 · 监控告警 · 故障排查**

[![Linux](https://img.shields.io/badge/Linux-x86__64%20%7C%20arm64-FCC624?style=flat-square&logo=linux)](.)
[![macOS](https://img.shields.io/badge/macOS-x86__64%20%7C%20arm64-000000?style=flat-square&logo=apple)](.)
[![Windows](https://img.shields.io/badge/Windows-x86__64-0078D6?style=flat-square&logo=windows)](.)
[![Docker](https://img.shields.io/badge/Docker-24+-2496ED?style=flat-square&logo=docker)](.)
[![Go](https://img.shields.io/badge/Go-1.24+-00ADD8?style=flat-square&logo=go)](.)

</div>

---

## 📖 目录

- [系统要求](#-系统要求)
- [安装方式](#-安装方式)
- [配置详解](#-配置详解)
- [启停管理](#-启停管理)
- [监控与日志](#-监控与日志)
- [安全加固](#-安全加固)
- [升级与备份](#-升级与备份)
- [性能优化](#-性能优化)
- [故障排查](#-故障排查)
- [FAQ](#-faq)

---

## 💻 系统要求

### 硬件要求

| 规模 | CPU | 内存 | 磁盘 | 说明 |
|------|-----|------|------|------|
| **开发** | 2 核 | 4 GB | 10 GB | 单会话调试 |
| **标准** | 4 核 | 8 GB | 50 GB | 10-20 并发会话 |
| **生产** | 8 核 | 16 GB | 100 GB | 50-100 并发会话 |
| **大规模** | 16+ 核 | 32+ GB | 200+ GB | 100+ 并发会话 |

> ⚠️ 每个浏览器实例约占用 150-300 MB 内存，无头模式约占 100-200 MB

### 软件依赖

| 组件 | 版本要求 | 用途 | 必要性 |
|------|----------|------|--------|
| **Go** | 1.24+ | 源码编译 | 编译必要 |
| **Chrome/Chromium** | 131+ | 默认浏览器内核 | 运行必要 |
| **Docker** | 24+ | 容器部署 | 可选 |
| **Docker Compose** | 2.0+ | 容器编排 | 可选 |
| **Xray** | 1.8+ | 代理协议桥接 | 可选 |
| **EasyTier** | 最新 | 虚拟组网 | 可选 |
| **Cloudflare Tunnel** | 最新 | 安全隧道 | 可选 |

### 操作系统兼容性

| 平台 | 架构 | 构建支持 | 运行支持 |
|------|------|:---:|:---:|
| Linux | x86_64 | ✅ | ✅ |
| Linux | arm64 | ✅ | ✅ |
| macOS | x86_64 (Intel) | ✅ | ✅ |
| macOS | arm64 (Apple Silicon) | ✅ | ✅ |
| Windows | x86_64 | ✅ | ✅ |

---

## 📦 安装方式

### 部署方式总览

<!-- 三种部署方式的决策流程 -->
```mermaid
graph TD
    A{"选择部署方式"} --> B["源码编译"]
    A --> C["Docker 容器"]
    A --> D["二进制下载"]

    B --> B1["go build"]
    B --> B2["Makefile<br/>多平台交叉编译"]
    B --> B3["manager.sh<br/>一键构建"]

    C --> C1["Dockerfile<br/>单容器"]
    C --> C2["docker-compose<br/>完整栈"]

    D --> D1["GitHub Releases<br/>预编译二进制"]

    B1 --> E["运行"]
    B2 --> E
    B3 --> E
    C1 --> E
    C2 --> E
    D1 --> E
```

---

### 方式一：源码编译

#### 1. 获取源码

```bash
git clone https://github.com/your-org/auto-web-agent.git
```

```bash
cd auto-web-agent/auto_web_agent
```

#### 2. 安装 Go 依赖

```bash
go mod download
```

#### 3. 编译

**简单编译**:

```bash
go build -o auto_web_agent main.go
```

**使用 Makefile（推荐，支持多平台）**:

```bash
# 编译当前平台
make build
```

```bash
# 交叉编译 Linux x86_64
make linux
```

```bash
# 交叉编译 Linux arm64
make linux-arm64
```

```bash
# 交叉编译 Windows
make windows
```

```bash
# 编译所有平台
make all
```

```bash
# 创建发布包（含前端资源 + 配置文件）
make release
```

**使用 manager.sh**:

```bash
# 一键构建
bash manager.sh build
```

#### 4. 前端资源

编译后需确保以下目录结构：

```
auto_web_agent/
├── auto_web_agent         # 编译产物
├── config.conf            # 配置文件
├── data/                  # 数据目录（自动创建）
├── rules/                 # 规则链 DSL 目录
└── editor/                # 前端资源目录
    ├── dist/              # 编辑器 SPA
    └── web_client_dist/   # Web 客户端
```

---

### 方式二：Docker 部署

#### Dockerfile 构建

```bash
docker build -t auto-web-agent:latest .
```

#### Docker 运行

```bash
docker run -d \
  --name auto-web-agent \
  -p 9537:9537 \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/rules:/app/rules \
  -v $(pwd)/config.conf:/app/config.conf \
  --shm-size=2g \
  auto-web-agent:latest
```

> ⚠️ `--shm-size=2g` 是必须的，Chrome 默认使用 `/dev/shm` 共享内存，空间不足会导致崩溃

#### docker-compose 部署（推荐）

```bash
docker-compose up -d
```

**docker-compose.yml 关键配置**:

```yaml
version: '3.8'
services:
  auto-web-agent:
    build: .
    ports:
      - "9537:9537"
    volumes:
      - ./data:/app/data           # 持久化数据
      - ./rules:/app/rules         # 规则链 DSL
      - ./config.conf:/app/config.conf  # 配置文件
    shm_size: '2g'                 # Chrome 共享内存
    restart: unless-stopped
    environment:
      - TZ=Asia/Shanghai
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9537/api/v1/health"]
      interval: 30s
      timeout: 10s
      retries: 3
```

---

### 方式三：二进制部署

从 GitHub Releases 下载预编译二进制：

```bash
# 下载
wget https://github.com/your-org/auto-web-agent/releases/latest/download/auto-web-agent-linux-amd64.tar.gz
```

```bash
# 解压
tar -xzf auto-web-agent-linux-amd64.tar.gz
```

```bash
# 运行
./auto_web_agent
```

---

## ⚙️ 配置详解

### 配置文件位置

默认配置文件为 `config.conf`，与可执行文件同目录。

### 完整配置参考

<!-- 基于实际 config.conf 的完整配置参考 -->

```ini
# ============================================
# Auto Web Agent 运行时配置文件
# ============================================

# --- 服务器配置 ---
# HTTP 服务监听端口
port = 9537
# 数据目录路径
data_dir = ./data
# 日志文件路径
log_file = ./data/auto_web_agent.log
# 日志级别: DEBUG | INFO | WARN | ERROR
log_level = INFO

# --- 认证配置 ---
# 是否启用认证（关闭后所有请求以 admin 身份操作）
require_auth = false
# API 密钥（同时用于 MCP SSE 端点）
apiKey = 2af255ea5618467d914c67a8beeca31d
# 默认管理员密码
default_password = admin

# --- 浏览器默认配置 ---
# 是否启用 Stealth 反检测
rod_stealth = true
# 是否启用 CDP 页面事件
rod_page_events = true
# 是否启用 WebSocket 端口分配
rod_ws_port_allocator = true
# 是否使用自带 Chromium（设为 true 则自动下载）
rod_bin = false
# 自定义浏览器路径（留空使用系统默认）
rod_browser_path =
# 浏览器用户数据目录
rod_user_data_dir = ./data/browser_profiles

# --- 推流配置 ---
# 帧率 (FPS)
screencast_fps = 10
# 画质 (0-100)
screencast_quality = 80
# 推流分辨率宽度
screencast_max_width = 1280
# 推流分辨率高度
screencast_max_height = 900

# --- 代理配置 ---
# 全局代理（所有会话默认使用）
proxy =
# 代理桥接模式: direct | xray | sing-box
proxy_bridge_mode = direct

# --- MCP 配置 ---
[mcp]
# 是否启用 MCP SSE 端点
enable = true
# 组件映射为 MCP 工具
load_components_as_tool = true
# 规则链映射为 MCP 工具
load_chains_as_tool = true
# API 映射为 MCP 工具
load_apis_as_tool = true

# --- 虚拟组网 ---
[easytier]
# 是否启用 EasyTier 虚拟组网
enable = false
# EasyTier 二进制路径
binary_path = /usr/local/bin/easytier-core
# 网络名称
network_name = auto-web-agent-net
# 网络密钥
network_secret = your-secret-key

# --- 隧道配置 ---
[tunnel]
# 是否启用 Cloudflare Tunnel
enable = false
# Tunnel Token
token = your-tunnel-token
```

### 配置优先级

```mermaid
graph LR
    A["命令行参数"] --> B["环境变量"]
    B --> C["config.conf"]
    C --> D["代码默认值"]
    style A fill:#e74c3c,color:#fff
    style B fill:#f39c12,color:#fff
    style C fill:#27ae60,color:#fff
    style D fill:#3498db,color:#fff
```

> 优先级从高到低：命令行参数 > 环境变量 > 配置文件 > 代码默认值

### 关键配置说明

#### 数据目录结构

```
data/
├── auto_web_agent.log           # 运行日志
├── browser_profiles/            # 浏览器用户数据
│   ├── session-001/             # 会话隔离的用户数据
│   └── session-002/
├── rules/                       # 规则链 DSL (JSON)
├── db/                          # SQLite 数据库
│   └── auto_web_agent.db              # 主数据库（会话/代理/账号/凭证等）
├── cores/                       # 指纹浏览器内核
│   ├── cloakbrowser/
│   └── ruyipage/
└── xray/                        # 代理桥接
    ├── xray                     # Xray 二进制
    └── config/                  # 动态配置
```

---

## 🎮 启停管理

### manager.sh 管理工具

`manager.sh` 是推荐的服务管理方式，提供一键构建、启停和状态查看：

```bash
# 构建
bash manager.sh build
```

```bash
# 启动（后台运行）
bash manager.sh start
```

```bash
# 停止
bash manager.sh stop
```

```bash
# 重启
bash manager.sh restart
```

```bash
# 查看状态
bash manager.sh status
```

### 直接运行

```bash
# 前台运行
./auto_web_agent
```

```bash
# 后台运行（nohup）
nohup ./auto_web_agent > /dev/null 2>&1 &
```

### Systemd 服务（生产推荐）

#### 创建 systemd 服务文件

```ini
# /etc/systemd/system/auto-web-agent.service
[Unit]
Description=Auto Web Agent
After=network.target

[Service]
Type=simple
User=auto-web-agent
Group=auto-web-agent
WorkingDirectory=/opt/auto-web-agent
ExecStart=/opt/auto-web-agent/auto_web_agent
Restart=always
RestartSec=10
LimitNOFILE=65536
Environment=TZ=Asia/Shanghai

[Install]
WantedBy=multi-user.target
```

#### 管理命令

```bash
# 重载配置
sudo systemctl daemon-reload
```

```bash
# 启用自动启动
sudo systemctl enable auto-web-agent
```

```bash
# 启动
sudo systemctl start auto-web-agent
```

```bash
# 查看状态
sudo systemctl status auto-web-agent
```

```bash
# 查看日志
sudo journalctl -u auto-web-agent -f -n 100
```

### 通过 API 管理系统服务

```bash
# 安装系统服务
curl -X POST http://localhost:9537/api/v1/webhubrpa/system/service/install -m 30

# 查看服务状态
curl http://localhost:9537/api/v1/webhubrpa/system/service/status -m 10

# 启动服务
curl -X POST http://localhost:9537/api/v1/webhubrpa/system/service/start -m 10

# 停止服务
curl -X POST http://localhost:9537/api/v1/webhubrpa/system/service/stop -m 10
```

### Docker 管理

```bash
# 启动
docker-compose up -d
```

```bash
# 停止
docker-compose down
```

```bash
# 查看日志
docker-compose logs -f --tail 100 auto-web-agent
```

```bash
# 重启
docker-compose restart
```

---

## 📊 监控与日志

### 健康检查

```bash
# 基础健康检查
curl http://localhost:9537/api/v1/webhubrpa/supervisor/health -m 10

# 系统诊断
curl http://localhost:9537/api/v1/webhubrpa/system/doctor -m 30

# 全量会话健康
curl http://localhost:9537/api/v1/webhubrpa/health/sessions -m 30

# 全局统计
curl http://localhost:9537/api/v1/webhubrpa/stats -m 10

# 负载保护统计
curl http://localhost:9537/api/v1/webhubrpa/supervisor/loadguard -m 10
```

### 日志管理

#### 日志级别

| 级别 | 说明 | 适用场景 |
|------|------|----------|
| `DEBUG` | 详细调试信息 | 开发调试 |
| `INFO` | 常规运行信息 | 生产标准 |
| `WARN` | 警告信息 | 生产监控 |
| `ERROR` | 错误信息 | 最小日志 |

#### 运行时调整日志开关

```bash
# 获取当前日志开关
curl http://localhost:9537/api/v1/webhubrpa/system/log-switches -m 10

# 更新日志开关
curl -X PUT http://localhost:9537/api/v1/webhubrpa/system/log-switches \
  -H "Content-Type: application/json" \
  -m 10 \
  -d '{
    "debug_mode": true,
    "log_cdp": false,
    "log_stealth": true
  }'
```

#### 日志轮转

推荐使用 `logrotate` 管理日志文件：

```
# /etc/logrotate.d/auto-web-agent
/opt/auto-web-agent/data/auto_web_agent.log {
    daily
    rotate 30
    compress
    delaycompress
    missingok
    notifempty
    create 0644 auto-web-agent auto-web-agent
    postrotate
        systemctl reload auto-web-agent || true
    endscript
}
```

### 监控架构

<!-- 生产级监控方案 -->
```mermaid
graph TB
    subgraph AWA["🤖 Auto Web Agent"]
        Health["健康检查<br/>/supervisor/health"]
        Stats["统计数据<br/>/stats"]
        Doctor["系统诊断<br/>/system/doctor"]
        Log["运行日志<br/>auto_web_agent.log"]
    end

    subgraph 监控栈["📊 监控栈"]
        Cron["crontab<br/>定时检查"]
        Script["告警脚本<br/>webhook/邮件"]
        Grafana["Grafana<br/>可视化(可选)"]
    end

    subgraph 告警["🔔 告警渠道"]
        WeCom["企业微信"]
        DingTalk["钉钉"]
        Email["邮件"]
        Slack["Slack"]
    end

    Health --> Cron
    Stats --> Cron
    Doctor --> Cron
    Log --> Script

    Cron --> Script
    Script --> WeCom
    Script --> DingTalk
    Script --> Email
    Script --> Slack
```

### 监控脚本示例

```bash
#!/bin/bash
# 文件名: monitor.sh
# 功能: Auto Web Agent 健康监控脚本（建议 crontab 每分钟执行）

HEALTH_URL="http://localhost:9537/api/v1/webhubrpa/supervisor/health"
WEBHOOK_URL="https://your-webhook-url"

# 检查服务健康
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" -m 10 "$HEALTH_URL")

if [ "$HTTP_CODE" != "200" ]; then
    # 发送告警
    curl -X POST "$WEBHOOK_URL" \
      -H "Content-Type: application/json" \
      -m 10 \
      -d "{\"msg\": \"Auto Web Agent 健康检查失败: HTTP $HTTP_CODE\"}"
fi
```

---

## 🔒 安全加固

### 认证配置

```ini
# 生产环境务必启用认证
require_auth = true
# 更换默认 API Key
apiKey = <生成的强随机字符串>
# 更换默认密码
default_password = <强密码>
```

### HTTPS / TLS

推荐使用反向代理（Nginx/Caddy）提供 TLS 终端：

**Nginx 配置**:

```nginx
server {
    listen 443 ssl http2;
    server_name auto-web-agent.example.com;

    ssl_certificate     /etc/ssl/certs/auto-web-agent.pem;
    ssl_certificate_key /etc/ssl/private/auto-web-agent.key;

    # WebSocket 支持
    location / {
        proxy_pass http://127.0.0.1:9537;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # SSE 支持
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 86400s;
    }
}
```

**Caddy 配置（更简单）**:

```
auto-web-agent.example.com {
    reverse_proxy localhost:9537
}
```

### 网络隔离

```bash
# 仅监听本地（配合反向代理使用）
# 修改 config.conf
port = 127.0.0.1:9537
```

### 防火墙

```bash
# 仅允许必要端口
sudo ufw allow 443/tcp
sudo ufw allow 22/tcp
sudo ufw deny 9537/tcp
```

---

## 📦 升级与备份

### 备份策略

| 目录/文件 | 重要性 | 说明 |
|-----------|:------:|------|
| `config.conf` | ⭐⭐⭐ | 运行时配置 |
| `data/db/` | ⭐⭐⭐ | 主数据库（会话/代理/账号） |
| `data/browser_profiles/` | ⭐⭐ | 浏览器用户数据（Cookie/Storage） |
| `rules/` | ⭐⭐⭐ | 规则链 DSL |
| `data/cores/` | ⭐ | 指纹浏览器内核（可重新下载） |

### 备份脚本

```bash
#!/bin/bash
# 文件名: backup.sh
# 功能: Auto Web Agent 数据备份

BACKUP_DIR="/backup/auto-web-agent/$(date +%Y%m%d)"
APP_DIR="/opt/auto-web-agent"

mkdir -p "$BACKUP_DIR"

# 备份配置和数据库
cp "$APP_DIR/config.conf" "$BACKUP_DIR/"
cp -r "$APP_DIR/data/db" "$BACKUP_DIR/"
cp -r "$APP_DIR/rules" "$BACKUP_DIR/"

# 可选：备份浏览器配置文件
# cp -r "$APP_DIR/data/browser_profiles" "$BACKUP_DIR/"

echo "备份完成: $BACKUP_DIR"
```

### 升级流程

```mermaid
graph LR
    A["停止服务"] --> B["备份数据"]
    B --> C["替换二进制"]
    C --> D["检查配置兼容性"]
    D --> E["启动服务"]
    E --> F["验证健康"]
    F --> G{"通过?"}
    G -->|✅| H["完成"]
    G -->|❌| I["回滚"]
    I --> J["恢复备份"]
    J --> K["启动旧版本"]
```

**升级步骤**:

```bash
# 1. 停止服务
bash manager.sh stop
```

```bash
# 2. 备份
bash backup.sh
```

```bash
# 3. 替换二进制（或重新编译）
make build
```

```bash
# 4. 启动
bash manager.sh start
```

```bash
# 5. 验证
curl http://localhost:9537/api/v1/webhubrpa/supervisor/health -m 10
```

---

## ⚡ 性能优化

### 操作系统调优

#### 文件描述符限制

```bash
# 查看当前限制
ulimit -n
```

```bash
# 临时调整
ulimit -n 65536
```

**永久调整** — 编辑 `/etc/security/limits.conf`：

```
auto-web-agent soft nofile 65536
auto-web-agent hard nofile 65536
```

#### 共享内存（Docker 必须）

```bash
# Docker 运行时设置
# --shm-size=2g

# 或挂载 tmpfs
# --mount type=tmpfs,destination=/dev/shm,tmpfs-size=2147483648
```

### 浏览器资源优化

| 配置 | 默认值 | 建议值 | 说明 |
|------|--------|--------|------|
| `headless` | false | true | 无头模式节省 30-50% 内存 |
| `screencast_fps` | 10 | 5 | 降低帧率减少 CPU 占用 |
| `screencast_quality` | 80 | 60 | 降低画质减少带宽 |
| `load_mode` | normal | eager | 不等待所有资源加载 |

### 并发会话管理

```bash
# 查看负载保护配置
curl http://localhost:9537/api/v1/webhubrpa/supervisor/loadguard -m 10
```

负载保护机制会在以下情况触发：
- 内存使用超过阈值
- CPU 负载持续过高
- 并发会话超过限制
- 文件描述符接近上限

### 代理性能

| 优化项 | 说明 |
|--------|------|
| 使用 SOCKS5 | 比 HTTP 代理性能更好 |
| 就近部署代理 | 减少网络延迟 |
| 连接池复用 | 避免频繁建立连接 |
| 健康检测 | 及时剔除慢代理 |

---

## 🔧 故障排查

### 常见问题速查

#### 1. 服务启动失败

| 症状 | 可能原因 | 解决方案 |
|------|----------|----------|
| 端口被占用 | 其他进程占用 9537 | `lsof -i :9537` 查找并处理 |
| 配置文件错误 | config.conf 语法错误 | 检查配置文件格式 |
| 权限不足 | 数据目录无写权限 | `chmod -R 755 data/` |
| 依赖缺失 | Chrome 未安装 | 安装 Chrome/Chromium |

#### 2. 浏览器无法启动

| 症状 | 可能原因 | 解决方案 |
|------|----------|----------|
| Chrome not found | 浏览器未安装 | 安装 Chrome 或设置 `rod_browser_path` |
| Failed to launch | 缺少系统库 | 安装 Chrome 依赖库 |
| Shared memory | Docker 内 /dev/shm 不足 | 设置 `--shm-size=2g` |
| Session crashed | 内存不足 | 减少并发会话或增加内存 |

```bash
# Linux 安装 Chrome 依赖库
sudo apt-get install -y \
  libnss3 libatk1.0-0 libatk-bridge2.0-0 \
  libcups2 libdrm2 libgbm1 libgtk-3-0 \
  libxss1 libasound2 libxshmfence1
```

#### 3. 代理连接失败

```bash
# 检测代理连通性
curl -X POST http://localhost:9537/api/v1/webhubrpa/proxies/check \
  -H "Content-Type: application/json" \
  -m 30 \
  -d '{"proxy_url": "socks5://user:pass@proxy:1080"}'

# 查看代理桥接状态
curl http://localhost:9537/api/v1/webhubrpa/proxy/bridges -m 10

# Xray 二进制状态
curl http://localhost:9537/api/v1/webhubrpa/proxy/bridge-binary/status -m 10
```

#### 4. 会话崩溃诊断

```bash
# 查看会话 stderr（最后 100 行）
curl "http://localhost:9537/api/v1/webhubrpa/sessions/SESSION_ID/stderr?lines=100" -m 10

# 查看推流诊断
curl http://localhost:9537/api/v1/webhubrpa/sessions/SESSION_ID/stream-diagnostics -m 10

# 系统诊断
curl http://localhost:9537/api/v1/webhubrpa/system/doctor -m 30
```

#### 5. 内存泄漏排查

```bash
# 检查会话资源占用
curl http://localhost:9537/api/v1/webhubrpa/stats -m 10

# 检查所有会话健康
curl http://localhost:9537/api/v1/webhubrpa/health/sessions -m 30

# 清理僵尸会话
# 1. 列出所有会话
curl http://localhost:9537/api/v1/webhubrpa/sessions -m 10

# 2. 删除无响应会话
curl -X DELETE http://localhost:9537/api/v1/webhubrpa/sessions/ZOMBIE_SESSION_ID -m 10
```

### 诊断流程

```mermaid
graph TD
    A["🔴 问题发现"] --> B{"服务存活?"}
    B -->|否| C["检查进程<br/>ps aux"]
    B -->|是| D{"API 响应?"}

    C --> C1["检查端口"]
    C --> C2["检查日志"]
    C --> C3["检查权限"]

    D -->|否| E["检查网络<br/>防火墙"]
    D -->|是| F{"功能正常?"}

    F -->|否| G["系统诊断<br/>/system/doctor"]
    F -->|是| H["✅ 服务正常"]

    G --> G1["浏览器状态"]
    G --> G2["代理状态"]
    G --> G3["资源状态"]

    C1 --> I["🔧 修复"]
    C2 --> I
    C3 --> I
    E --> I
    G1 --> I
    G2 --> I
    G3 --> I
    I --> J["重启验证"]
```

---

## ❓ FAQ

### Q: 支持哪些操作系统？
**A**: Linux (x86_64/arm64)、macOS (Intel/Apple Silicon)、Windows (x86_64)。生产环境推荐 Linux x86_64。

### Q: 单机最大支持多少个并发会话？
**A**: 取决于硬件配置。每个浏览器实例约占 150-300 MB 内存。8 核 16G 内存的机器通常支持 50-80 个并发会话。

### Q: Docker 部署 Chrome 崩溃怎么办？
**A**: 确保设置了 `--shm-size=2g`（或更大）。Docker 默认的 64MB 共享内存不足以运行 Chrome。

### Q: 如何在无桌面的 Linux 服务器运行？
**A**: 设置 `headless = true` 或使用 Xvfb 虚拟显示器。推荐使用无头模式。

### Q: 数据如何备份？
**A**: 备份 `config.conf`、`data/db/`、`rules/` 目录即可。浏览器配置文件按需备份。

### Q: 如何实现高可用？
**A**: 多实例部署 + 负载均衡 + 共享存储。会话是有状态的，同一会话的请求需路由到同一实例（粘性会话）。

### Q: 升级会影响现有数据吗？
**A**: 数据库格式变更时会自动迁移。建议升级前备份，升级后验证。

---

<div align="center">

**🚀 Auto Web Agent 部署运维 — 从开发到生产的完整指南**

</div>
