# 更新

::: tip 说明
仅适用于 `git` 仓库部署。非 git 目录（如解压安装）会直接提示，不会执行任何
git 命令；Docker 镜像里带了 `.git`（`COPY . .`），所以容器内同样可以更新，
但**依赖的补装方式与普通部署不同**，见下文「Docker 部署」。
:::

## 服务信息
- **服务名**：更新
- **说明**：ATRI-LK的更新服务
- **权限限定**：主人

## 命令列表
- **/检查更新**：检查最新版本
- **/更新**：更新到当前通道的最新提交；可带分支名直接指定
- **/切换更新通道**：切换正式版（`main`）与测试版（`dev`），切换后立即同步

## 更新通道

正式版与测试版靠**分支**区分，不再是 Release tag：

| 通道 | 分支 | 内容 |
|---|---|---|
| 正式版 | `main` | 已发布的稳定版本 |
| 测试版 | `dev` | 最新提交，含未发布改动 |

通道保存在插件配置 `channel` 里（WebUI 的插件设置页可选），默认正式版。
两种切换方式等价：

- 命令：`/切换更新通道 dev`（改配置并立即同步到该分支）
- 配置页：把「更新通道」改成测试版后，下次 `/更新` 生效

`/更新` 不带参数时按配置通道走；也可以临时指定：`/更新 dev`、`/更新 main`。
无论哪种，都会**切到目标分支**并 `reset --hard origin/<分支>`，因此可以
在正式版与测试版之间来回切换。

> 目标分支不存在（例如远程没有 `dev`）时，会退回更新前的分支与版本，
> 不会把仓库留在半路。

## 页首更新提示

WebUI 页首会在**有新版本时**显示一个「可更新」徽标，形如「可更新 YHN-LK0-025」：

- 悬停显示当前版本、最新版本、发布时间与更新说明
- 点击弹出确认框，确认后调用 `/configure/update`，等同于 `/更新`
- 没有新版本时这块不占位

版本信息由 `/main/get_version_info` 提供。发布信息在服务端**缓存 10 分钟**
（`CheckUpdate.CACHE_TTL`），避免每次刷新页面都请求 GitHub API 触发限流；
拉取失败时沿用上一次成功的结果，页首提示不会因网络抖动闪没。

WebUI 更新接口是 POST `/configure/update`，带鉴权。

## 更新行为

执行顺序：

**备份本地改动 → `git fetch --all --tags -f` → 切到目标分支 → `git reset --hard origin/<分支>` → 按需装依赖**

切分支用 `checkout -B <分支> origin/<分支>`：本地没有该分支时会以远程分支为起点建出来。
任何一步失败都会退回更新前的**分支与 commit**，不会把仓库留在半路。

### 依赖会自动补齐

更新完成后会对比更新前后的 `pyproject.toml` 与 `poetry.lock`：

- **没变化**：跳过，不浪费时间
- **有变化**：执行 `poetry install --no-interaction --no-ansi --no-root --only main`
  （与 Dockerfile 参数一致，只装主依赖）
- 当前环境找不到 `poetry`：先**自举一份**再装（Docker 运行镜像里没有 poetry，
  它只在构建阶段用一次）
- `poetry.lock` 与 `pyproject.toml` 不同步（发布时漏了 `poetry lock`）：
  自动重新生成锁文件后重试一次

依赖一定会装进**正在运行的那个虚拟环境**：容器里 `VIRTUAL_ENV=/app/venv` 直接
沿用；普通部署若进程本身跑在 venv 里，会显式把 `VIRTUAL_ENV` 指向它，
避免 poetry 另建一个环境、装完仍 `import` 不到。

**依赖安装失败不会回滚代码。** 代码已更新到位，回滚会把已成功的更新也丢掉；
此时新版通常仍能运行（缺依赖才会报错），留给使用者判断更稳妥。回复里会明确写出
补救命令，并且**建议先别重启**——缺依赖就重启多半直接起不来。

### 本地改动会被自动备份

`git reset --hard` 会丢弃未提交的改动。更新前若检测到改动，会先执行
`git stash push --include-untracked`，并用 `atri-auto-<时间戳>` 作为标记。
更新完成后的回复里会带上 stash 名称：

```text
更新完成，请手动重新启动
本地改动已备份到 stash：atri-auto-20261105-054847（需要时用 git stash pop 恢复）
```

`config.yml`、`plugins/` 下的本地插件通常在 `.gitignore` 里，stash 不会带走
它们，不受影响；被保护的是版本库内文件上的本地修改。

### 成败判定与回滚

- **按 `git` 的退出码判断成败**，不看 stderr —— `git fetch` 在真实远程下会把
  进度写进 stderr（`From github.com:...`），成功也会有输出
- `fetch` 失败：直接返回错误，**不动工作区**
- `reset` 失败：自动 `reset --hard` 回到更新前的 commit，并在回复中说明
- 更新完成后需要手动重启才生效

> 更新不会自动处理依赖与配置迁移。若新版改了依赖，重启前请按更新说明手动处理。

## Docker 部署

镜像里**没有 poetry**：`Dockerfile` 只在构建阶段用它装依赖，最终镜像只拷贝了
`/app/venv`。所以容器内更新代码后，`poetry install` 这一步和普通部署不一样：

1. 找不到 `poetry` → 在 `data/tools/poetry` 建一个**独立**虚拟环境，把
   `poetry==2.3.2` 装进去（版本与 Dockerfile 的 `POETRY_VERSION` 一致）；
2. 用它执行 `poetry install --only main`，装进正在运行的 `/app/venv`。

放在 `data/` 下面是因为 docker-compose 把 `data/` 挂了卷：容器重建后不必重新
下载 poetry。也刻意**不装进应用自己的虚拟环境**——poetry 的依赖会把 requests、
urllib3 这类共享包抬到别的版本，正好砸在运行中的应用身上。

更新完成后的提示会带上容器内的重启方式：

```text
更新完成，请手动重新启动（容器内用 docker compose restart）
```

若依赖最终没装上，提示会改成「先别重启」，并给出正规做法：

```bash
docker compose build && docker compose up -d
```

> 运行时装上的依赖只存在于容器可写层。想让它成为镜像的一部分（`docker compose up`
> 重建容器后仍在），就在宿主机重新构建镜像；这也是容器部署更新版本最干净的方式。
