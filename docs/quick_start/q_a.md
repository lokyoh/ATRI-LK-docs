# Q&A

部署与使用中的常见问题。更多问题可以加入QQ群:[ATRI-LK交流群](https://qm.qq.com/q/8Gx7UxXnA4)。

## 部署相关

### 启动时提示 Python 版本不符？

ATRI 要求 **Python >= 3.12**。请先升级 Python，再重新执行 `poetry install`。见[准备工作](./preparation.md)。

### 启动时报 `ModuleNotFoundError`？

大概率没有进入虚拟环境。每次启动前先执行 `poetry shell`，确认控制台出现类似 `(atri-lk-py3.12)` 的前缀再运行 ATRI。见[环境初始化](./env_setup.md)。

### 可以用 nb-cli 管理 ATRI 吗？

**不可以。** ATRI 不支持 nb-cli 控制，请勿使用 nb-cli 操作 ATRI。

## 接入与通信

### 机器人连上了但没有任何反应？

依次检查：

- 协议端的**反向 WebSocket 地址**是否为 `ws://(bot设置中的host:port)/onebot/v11/ws`；
- 协议端配置的 `access_token` 是否与 `config.yml` 中 `BotConfig.access_token` 一致；
- 协议端是否已登录并保持连接。

见[接入 QQ 平台](./connect.md)。新版部分功能依赖 [NapCatQQ](https://napneko.github.io/)，在其它 OneBot 实现下可能出现兼容性问题。

### 为什么把插件文件直接丢进 `plugins` 目录没有反应？

所有未经过 ATRI Service 注册的插件将不被 ATRI 认可（代码层面禁用）。扩展插件请通过[插件商店](../service/plugin_store.md)安装；自己开发的插件请遵循[插件开发](../develop/index.md)规范编写。

## 使用相关

### 输入命令后没有反应？

可能是当前所在的群聊被禁用、主人全局禁用了该服务，或该服务被代码层面禁用。详见[指南](../guide/index.md)。

### 出现「呜——出错了...请反馈维护者」怎么办？

普通用户可通过[反馈](../service/repo.md)服务向维护者报告；主人可使用 `追踪` 命令并提交报错中的**追踪ID**查看详细错误，仍无法解决时前往[仓库 Issues](https://github.com/lokyoh/ATRI-LK/issues)提交（请勿改动模板结构）。详见[主人指南](../guide/master.md)。

### 配置文件在哪里？

ATRI **初次启动**后会在项目根目录生成 `config.yml`（运行配置）与 `.env.prod`（NoneBot 插件配置）。各项含义见[ATRI 配置](../config.md)。

### 部分功能请求外部接口失败？

建议将 ATRI 部署在境外网络环境运行，或在 `config.yml` 的 `BotConfig.proxy` 中配置代理，格式参考：`proxy: "http://127.0.0.1:8000"`。见[ATRI 配置](../config.md)。
