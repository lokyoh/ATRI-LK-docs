---
layout: doc
title: 接入 QQ 平台
---

# 接入 QQ 平台

完成部署（[本地启动](./run.md)或 [Docker](./docker.md)）后，需要把 ATRI 接入 QQ 平台，机器人才有消息可处理。

ATRI 内置两套适配器：**OneBot v11**（配合 NapCatQQ 等协议端）与 **QQ 官方机器人**。可任选其一，也可在同一实例中并行接入。两者使用的账号不同：

- OneBot v11 使用**普通 QQ 号**（协议端登录的账号）
- QQ 官方机器人使用在 [QQ 开放平台](https://q.qq.com/)申请的**机器人账号**

## 方式一：OneBot v11（NapCatQQ）

新版部分功能依赖 [napcatAPI](https://napcat.apifox.cn/)，推荐使用 [NapCatQQ](https://napneko.github.io/) 作为协议端（安装与登录请参见其官方文档）。

### 1. 确认 ATRI 侧配置

打开项目根目录的 `config.yml`，关注 `BotConfig` 的三项：

- `host` / `port`：ATRI 监听地址与端口，示例配置为 `127.0.0.1:20000`
- `access_token`：与协议端通信的密钥

::: warning
NapCatQQ 与 ATRI 部署在同一台机器时，`host` 保持 `127.0.0.1` 即可；分开部署时改为 ATRI 所在机器的 IP，并**务必设置一个 `access_token`**。
:::

### 2. 配置 NapCatQQ 反向 WebSocket 连接

在 NapCatQQ 的网络配置中添加一条**反向 WebSocket 连接**：

- URL：`ws://(bot设置中的host:port)/onebot/v11/ws`
- Token：填写 `config.yml` 中 `BotConfig.access_token` 的值（两边都留空也可以）

### 3. 保存并启用

连接成功后，ATRI 控制台会出现 Bot 连接相关日志。

::: tip
其它 OneBot v11 实现（如 SnowLuma 等）理论上也可接入，但在非 NapCatQQ 环境下可能出现兼容性问题。
:::

## 方式二：QQ 官方机器人

### 1. 申请机器人

前往 [QQ 开放平台](https://q.qq.com/)创建机器人，获取 **AppID**（即机器人 id）与 **AppSecret**。使用群聊能力需按平台要求申请开通相应权限。

### 2. 配置 `.env.prod`

打开项目根目录的 `.env.prod`（初次启动后生成），添加 `QQ_BOTS` 配置（单行 JSON）：

```text
QQ_BOTS='[{"id": "你的AppID", "secret": "你的AppSecret", "use_websocket": true, "intent": {"group_members": true, "c2c_group_at_messages": true, "at_messages": true, "message_audit": true}}]'
```

字段说明：

- `id` / `secret`：开放平台的 AppID 与 AppSecret
- `use_websocket`：事件接收方式，默认 `true`
  - `true`：ATRI 主动连接官方 WebSocket 网关接收事件，**无需公网 IP 或域名**，本地部署推荐
  - `false`：改用 **Webhook 回调**模式，QQ 官方平台把事件推送到 ATRI 监听的 `/qq/webhook` 地址。此模式要求 ATRI 可被公网访问（公网 IP 或域名，并做好端口映射/反向代理），且需要在开放平台配置该回调地址；平台会对请求验签，请勿随意改动相关配置
- `intent`：事件订阅。仅 WebSocket 模式需要。群聊场景需开启 `group_members` 与 `c2c_group_at_messages`（默认关闭）；`message_audit` 保持开启，配合官方消息审核

::: warning 手改 `.env.prod` 后需重启
`.env.prod` 在启动时读取，修改后**重启 ATRI** 方可生效。
:::

### 3. 重启验证

重启 ATRI 后，控制台出现官方机器人连接日志即接入成功。

::: info
QQ 官方机器人适配器已覆盖部分功能，与 OneBot v11 适配器可同时运行，两套账号各自独立。
:::

## 下一步

接入成功后，进行[第一次对话](./helloworld.md)。接入过程中遇到问题，可查阅 [Q&A](./q_a.md)。
