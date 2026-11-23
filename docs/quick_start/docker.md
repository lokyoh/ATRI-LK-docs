---
layout: doc
title: Docker 部署
---

# Docker 部署

不想在宿主机配置 Python 与 Poetry 时，可以使用 Docker 部署。项目根目录自带 `Dockerfile` 与 `docker-compose.yml`。

## 镜像设计说明

镜像只提供**运行环境**：Python 依赖、Playwright 浏览器（内置中文字体）、启动脚本与依赖对齐用的 poetry，全部位于容器的 `/opt` 下。业务代码与数据（代码、`data/`、`plugins/`、`config.yml` 等）由 docker-compose 把**宿主机仓库整体挂载**到 `/app`。

因此日常使用有如下特点：

- **更新代码不用重建镜像**：代码在挂载目录里，容器内即时可见
- **依赖变化不用重建镜像**：每次启动时，启动脚本会按 `poetry.lock` 自动对齐依赖
- **只有系统层变化才需要重建**：系统包、Python 版本、Playwright 或启动脚本变化时，执行 `docker compose build`

## 首次部署

前置要求：安装 [Docker](https://docs.docker.com/get-docker/)（含 Docker Compose）。

```shell
git clone https://github.com/lokyoh/ATRI-LK.git
cd ATRI-LK
docker compose up -d
```

首次执行会构建镜像，耗时取决于网络。启动后初次运行会在**宿主机仓库目录**内生成 `config.yml` 等文件，可直接编辑，重启容器后生效。

查看运行日志：

```shell
docker logs -f ATRI-LK
```

## 常用操作

| 操作 | 命令 |
| --- | --- |
| 启动 | `docker compose up -d` |
| 停止 | `docker compose down` |
| 重启（代码 / 配置变更后） | `docker compose restart` |
| 重建镜像（系统层变更后） | `docker compose build` |
| 查看日志 | `docker logs -f ATRI-LK` |

## 更新

- 机器人运行中：向 ATRI 发送 `/更新` 后 `/重启`，见服务 [更新](../service/update.md) 与 [重启](../service/restart.md)
- 宿主机操作：`git pull` 后执行 `docker compose restart`，重启时启动脚本会按新的 `poetry.lock` 自动补齐依赖

## 端口与接入

`docker-compose.yml` 默认映射 `20000:20000`（对应 `config.yml` 中 `BotConfig.port`），时区 `Asia/Shanghai`。修改端口时需同步调整 ports 映射与 `config.yml`。

::: warning 容器内监听地址
容器部署时，`config.yml` 的 `BotConfig.host` 应填 `0.0.0.0`，否则端口映射无法把宿主机流量转发进容器。
:::

接入 QQ 平台的方式见[接入 QQ 平台](./connect.md)。以 NapCatQQ 部署在宿主机为例，反向 WebSocket 地址填 `ws://宿主机IP:20000/onebot/v11/ws`。

::: tip
镜像内置了 Chromium 与中文字体，浏览器相关功能开箱即用，无需额外安装。
:::
