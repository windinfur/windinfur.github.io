# 不可以已

学不可以已 —— 一个记录技术、分享工具与 Demo 的个人博客。

线上地址：<https://windinfur.github.io/>

## 技术栈

- Astro 7（纯静态输出）
- Vue 3 岛屿（`@astrojs/vue`，留给后续的交互工具）
- Astro Content Collections（文章 / 作品 / 小游戏三套内容）
- Shiki（构建时代码高亮）
- 原生 CSS + CSS 变量

## 本地开发

站点代码在 `web/` 目录下：

```bash
cd web
npm install
npm run dev
```

## 写文章

在 `web/src/content/articles/` 下新建 `.md` 文件：

```md
---
title: 文章标题
date: 2026-11-11
summary: 列表和分享时显示的简介
tags: [Vue, 部署]
---

正文用 Markdown 写。
```

文件名就是网址：`hello-blog.md` → `/articles/hello-blog/`。写完推送 `master` 即自动上线。

## 加一个作品 / 小游戏

- 作品：在 `web/src/content/works/` 新建 `.md`（`title` / `kind` / `status` / `order` / `link`）
- 小游戏：把 HTML 放进 `web/public/games/`，再在 `web/src/content/games/` 新建 `.md`（`title` / `status` / `order` / `entry`）

## 构建与部署

```bash
cd web
npm run build
npm run preview
```

- 推送 `master` 后由 GitHub Actions 自动构建 `web/` 并发布到 GitHub Pages
- 仓库 Settings → Pages 的 Source 需保持 **GitHub Actions**

## 文档

- [需求文档](spec/需求文档.md)
- [设计文档](spec/设计文档.md)
- [技术方案文档](spec/技术方案文档.md)
- 设计稿：`spec/ui/design.pen`