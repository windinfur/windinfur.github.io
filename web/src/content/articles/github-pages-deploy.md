---
title: 从本地开发到 GitHub Pages 上线：个人博客部署指南
date: 2026-12-27
summary: 从创建仓库、配置本地项目、编写 Actions 工作流到推送上线，一套可复用的静态博客部署流程。
tags: [GitHub Pages, GitHub Actions, Astro, 部署]
---

个人博客通常只需要一个静态站点生成器、一个 GitHub 仓库和一套自动发布工作流。完成配置后，每次写完文章，只需要提交并推送代码。

下面以 Astro 为例，完整走一遍从本地开发到 GitHub Pages 上线的流程。其他静态框架也可以使用同样的思路，只需要替换构建命令和产物目录。

> 推送代码 → GitHub Actions 自动构建 → 上传静态产物 → GitHub Pages 发布

## 一、选择仓库类型

个人博客有两种常见方式：

| 方式 | 仓库名示例 | 最终地址 |
| --- | --- | --- |
| 个人主页仓库 | `你的用户名.github.io` | `https://你的用户名.github.io/` |
| 普通项目仓库 | `blog` | `https://你的用户名.github.io/blog/` |

个人博客建议优先使用 `你的用户名.github.io`。它对应站点根路径，不需要额外配置 `base`，链接和静态资源最省心。

如果使用普通项目仓库，站点会部署在子路径下。除了在 Astro 中设置 `base: '/blog'`，还要确保站内链接和静态资源路径都带上这个前缀，否则可能出现页面能打开但样式或链接失效的问题。

## 二、准备本地项目

### 1. 安装运行环境

先确保电脑已经安装：

- Node.js 22 和 npm
- Git
- 一个可用的 GitHub 账号

创建并启动一个 Astro 项目：

```bash
npm create astro@latest my-blog
cd my-blog
npm install
npm run dev
```

开发完成后，先检查生产构建是否正常：

```bash
npm run build
npm run preview
```

Astro 默认会把构建结果输出到 `dist/`。如果项目已经有代码，直接进入现有项目执行 `npm install` 和 `npm run build` 即可。

### 2. 设置站点地址

打开 `astro.config.mjs`，把 `site` 改成自己的 GitHub Pages 地址：

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  site: 'https://你的用户名.github.io',
  output: 'static',
  build: { format: 'directory' },
  devToolbar: { enabled: false },
});
```

这里的 `site` 会用于生成 canonical、RSS 和 sitemap 中的完整地址，上线前一定要改成自己的域名。

如果使用普通项目仓库，再增加仓库名前缀：

```js
base: '/blog',
```

## 三、创建 GitHub 仓库

在 GitHub 新建仓库，建议使用 `你的用户名.github.io` 作为仓库名。创建完成后，在本地项目根目录关联远程仓库：

```bash
git init
git add .
git commit -m "init blog"
git branch -M main
git remote add origin https://github.com/你的用户名/你的用户名.github.io.git
git push -u origin main
```

仓库里需要包含 `package.json`、站点源码和 `package-lock.json`。如果没有锁文件，先运行一次 `npm install`，再把生成的 `package-lock.json` 提交上去，因为自动部署会使用 `npm ci`。

## 四、添加自动部署工作流

在项目根目录新建 `.github/workflows/deploy.yml`：

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main, master]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build

      - name: Setup Pages
        uses: actions/configure-pages@v5

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: dist

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

这份工作流会在代码推送到 `main` 或 `master` 分支时自动运行，也支持在 GitHub Actions 页面手动触发。

如果你只使用其中一个分支，可以把 `branches` 改成自己的分支。如果代码不在仓库根目录，例如放在 `web/` 中，需要在构建任务里设置 `working-directory: web`，并把上传路径改成 `web/dist`。

## 五、开启 GitHub Pages

打开 GitHub 仓库的 **Settings → Pages → Build and deployment**，将 **Source** 设置为 **GitHub Actions**。

不需要再选择发布分支。之后每次推送代码，Actions 都会负责构建、上传和发布。

## 六、发布第一篇文章

文章通常放在 `src/content/articles/`。新增一个 Markdown 文件：

```md
---
title: 我的第一篇文章
date: 2026-12-27
summary: 用一两句话概括文章内容。
tags: [前端]
---

这里是正文。
```

本地确认页面没有问题后，提交并推送：

```bash
git add .
git commit -m "docs: publish first post"
git push
```

推送完成后打开仓库的 **Actions** 页面，等待 `Deploy to GitHub Pages` 执行成功，再访问线上的首页和文章页。

## 七、上线后检查

- GitHub Actions 的构建和部署步骤是否全部成功
- 首页、文章列表和文章详情能否正常打开
- 页面样式、图片和站内链接是否正常
- `/rss.xml`、`/sitemap-index.xml` 等附加路由是否可以访问
- 手机宽度下是否出现横向滚动

## 八、常见问题

- **推送后没有触发部署**：检查工作流中的分支名是否与当前分支一致。
- **Pages 没有更新**：确认 Pages 的 Source 已设置为 GitHub Actions。
- **页面 404**：使用普通项目仓库时，检查是否正确设置了 `base`，并确认仓库名与路径一致。
- **页面能打开但样式丢失**：常见原因是静态资源仍使用根路径；项目仓库需要带上仓库名前缀。
- **Actions 构建失败**：先在本地执行 `npm run build`，并确认 `package-lock.json` 已提交且 Node 版本一致。

完成以上配置后，日常写作流程就是：新增或修改 Markdown → 本地预览 → 提交并推送。构建和上线会自动完成。
