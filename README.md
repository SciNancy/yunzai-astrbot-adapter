# Yunzai AstrBot 适配器

Yunzai-Bot（Miao-Yunzai）端插件，通过 WebSocket 接收 AstrBot 转发的消息，驱动 miao-plugin 等插件处理并返回结果。

## 配套组件

| 组件 | 仓库 | 说明 |
|------|------|------|
| **Yunzai 端** | 本仓库 | WebSocket 服务器，处理 AstrBot 发来的消息 |
| **AstrBot 端** | [astrbot_plugin_yunzai-adapter](https://github.com/SciNancy/astrbot_plugin_yunzai-adapter) | WebSocket 客户端，转发消息给 Yunzai |

## 安装

将本仓库克隆到 Yunzai 的 `plugins/` 目录下：

```bash
cd /path/to/Miao-Yunzai/plugins
git clone https://github.com/SciNancy/yunzai-astrbot-adapter.git
```

进入目录安装依赖：

```bash
cd yunzai-astrbot-adapter
npm install
```

## 配置

### 1. 启用 skip_login 模式

编辑 `Miao-Yunzai/config/config/bot.yaml`：

```yaml
skip_login: true
```

此模式跳过 QQ 登录，直接加载插件，适合与 AstrBot 配合使用的场景。

### 2. 配置 Redis

编辑 `Miao-Yunzai/config/config/redis.yaml`：

```yaml
host: redis
port: 6379
```

根据实际环境修改 Redis 地址。

### 3. 环境变量（Docker 场景）

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `ASTRBOT_WS_HOST` | `0.0.0.0` | WebSocket 监听地址 |
| `ASTRBOT_WS_PORT` | `8766` | WebSocket 监听端口 |

## 启动

```bash
cd /path/to/Miao-Yunzai
node .
```

日志中应出现：

```
[AstrBotAdapter] WebSocket 服务器已启动: ws://0.0.0.0:8766
```

## 文件说明

| 文件 | 职责 |
|------|------|
| `index.js` | 插件入口，加载时启动 WebSocket 服务器 |
| `ws-server.js` | WebSocket 服务器，接收 AstrBot 消息并返回回复 |
| `event-builder.js` | 从 AstrBot 消息构造 icqq 风格事件对象 |
| `mock-bot.js` | 模拟 Bot/群/好友对象，提供插件需要的基础 API |

## 常见问题

**提示 "未找到 e.runtime，请升级至最新版 Yunzai"**

这是 miao-plugin 的提示，不影响功能。`Runtime.init(e)` 在 `deal(e)` 中已被调用。

**图片无法显示**

确保环境中安装了 Chromium。Docker 场景参考以下环境变量：

```
PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=true
PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium
```

## 许可证

MIT
