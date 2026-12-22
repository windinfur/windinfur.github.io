# 不可以已

学不可以已 —— 一个前端程序员的技术笔记与工具箱。

线上地址：<https://windinfur.github.io/>

## 快速开始

站点在 `web/` 目录（Astro 7，静态生成，需要 Node 22）：

```bash
cd web
npm install
npm run dev      # 本地开发
npm run build    # 构建到 web/dist
npm run preview  # 预览构建产物
```

## 目录

```
web/      站点源码（Astro + Content Collections）
spec/     需求 / 设计 / 技术方案文档，设计稿 design.pen
.github/  自动部署工作流
```

## 写内容

- 文章：在 `web/src/content/articles/` 新建 `.md`，文件名即网址（`xxx.md` → `/articles/xxx/`）
- 作品：在 `web/src/content/works/` 新建 `.md`
- 小游戏：HTML 放到 `web/public/games/`，再在 `web/src/content/games/` 新建 `.md` 登记

字段格式见 [技术方案文档](spec/技术方案文档.md) 第 5 节「内容模型」。提交并推送 `master` 后自动构建上线。

## 部署

推送 `master` → GitHub Actions 构建 `web/` → 发布到 GitHub Pages。仓库 Settings → Pages 的 Source 需保持 **GitHub Actions**。

## 文档

- [需求文档](spec/需求文档.md)：目标、范围、功能、里程碑
- [设计文档](spec/设计文档.md)：设计令牌、组件、页面规范
- [技术方案文档](spec/技术方案文档.md)：技术选型、结构、内容模型、部署
- 设计稿：`spec/ui/design.pen`