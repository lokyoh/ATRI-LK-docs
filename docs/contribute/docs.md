# 为文档做贡献

[项目文档仓库](https://github.com/lokyoh/ATRI-LK-docs)

文档站基于 [VitePress](https://vitepress.dev/) 构建，页面源文件位于 `docs` 目录。

## 本地环境

需要先安装 [Node.js](https://nodejs.org/)（建议 LTS 版本）。

```shell
git clone https://github.com/lokyoh/ATRI-LK-docs.git
cd ATRI-LK-docs
npm install
```

本地预览：

```shell
npm run docs:dev
```

构建验证（提交前请确认构建通过）：

```shell
npm run docs:build
```

## 目录结构

| 目录 | 内容 |
| --- | --- |
| `docs/quick_start/` | 部署入门 |
| `docs/guide/` | 使用指南 |
| `docs/service/` | 服务（插件）说明 |
| `docs/config.md` | 配置解析 |
| `docs/develop/` | 开发文档 |
| `docs/contribute/` | 贡献指南 |
| `docs/.vitepress/config.mts` | 站点配置（导航与侧边栏） |

## 新增页面

1. 在对应目录创建 `.md` 文件，并在文首补充 frontmatter：

   ```yaml
   ---
   layout: doc
   title: 页面标题
   ---
   ```

2. 在 `docs/.vitepress/config.mts` 中注册：**nav（顶部导航）与 sidebar（侧边栏）两处都需要添加**，链接以 `/` 开头（如 `/service/xxx.md`）。

3. 服务类页面请遵循[文档服务帮助格式](../service/index.md)。

## 提交改动

1. Fork 仓库并新建分支；
2. 提交前运行 `npm run docs:build` 确认无死链、构建通过；
3. 向主仓库提交 Pull Request，描述改动内容与原因。

文档遵循 CC-BY-SA-4.0 协议。
