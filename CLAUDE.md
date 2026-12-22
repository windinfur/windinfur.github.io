# 不可以已 · 个人博客

个人博客「不可以已」（学不可以已）。记录技术、分享自己写的小工具和 Demo。

- 线上地址：https://windinfur.github.io/
- 仓库：windinfur/windinfur.github.io（默认分支 master）
- 站点代码在 `web/`；旧版 Vue 站已于 2026-11-11 清理

## 技术栈

- Astro 7（静态输出，`output: 'static'`，`build.format: 'directory'`）
- `@astrojs/vue` + Vue 3（留给后续交互工具，目前页面不需要 JS 岛屿）
- Content Collections（`src/content.config.ts`，`astro/loaders` 的 glob loader）
- Shiki 代码高亮（Astro 内置）
- 原生 CSS + CSS 变量（`src/styles/tokens.css`）
- `@astrojs/rss`、`@astrojs/sitemap`

## 常用命令（在 `web/` 下执行）

```bash
cd web
npm install
npm run dev       # 本地开发
npm run build     # 构建到 web/dist
npm run preview   # 预览构建产物
```

## 内容模型

### 文章 `web/src/content/articles/*.md`

frontmatter：`title`、`date`、`summary`、`tags`（可选）、`draft`（可选，true 不发布）

- 文件名即 slug：`hello-blog.md` → `/articles/hello-blog/`
- 首页展示最新 3 篇，`/articles` 展示全部，按日期倒序

### 作品 `web/src/content/works/*.md`

`title`、`kind`（工具 / Demo / 软件）、`status`（可玩 / 开发中 / 计划中，可选）、`link`、`order`、`summary`

### 小游戏 `web/src/content/games/*.md`

`title`、`status`、`entry`（游戏地址）、`order`、`summary`

- 游戏 HTML 放在 `web/public/games/`，访问 `/games/<文件名>.html`
- 「修狗巨人」在 `web/public/game.html`，保持旧地址

## 目录结构

```
├── .github/workflows/deploy.yml   # 构建 web/ 并发布到 GitHub Pages
├── spec/                          # 需求 / 设计 / 技术方案文档、design.pen
└── web/                           # Astro 站点
    ├── astro.config.mjs           # site / vue / sitemap / 关闭 devToolbar
    ├── public/                    # favicon、hero.jpg、game.html、games/*.html
    └── src/
        ├── content.config.ts      # 三套集合的 schema
        ├── styles/tokens.css      # 设计令牌 + 全部样式
        ├── layouts/Base.astro     # 页头 + 页脚 + SEO 元信息
        ├── components/            # Header / Footer / RowList
        ├── content/               # articles / works / games
        └── pages/                 # index / works / articles / games / about / rss.xml / 404
```

## 部署

- 推送 `master` 自动触发 GitHub Actions：`working-directory: web`，`npm ci` + `npm run build`，上传 `web/dist`
- 仓库 Pages 的 Source 必须是 **GitHub Actions**，不要改回分支部署
- 静态生成每个页面都是独立 HTML，不再需要 404 兜底技巧

## 设计规范（摘要）

- 颜色：白底 `#fff`、主文字 `#111`、次级 `#555`、弱化 `#999`、分隔线 `#e9e9e9`、强调色 `#e45f48`
- 桌面画板 1920 / 内容列 1280；手机 390 / 内容 350
- 首页两屏：`.screen` 高度 `calc(100dvh - var(--header-h))`；下滑目标 `#below` 留出上边距
- 字体：系统字体栈（Noto Sans SC → PingFang / 雅黑），未引入 Google Fonts
- 首页插画目前是占位图 `web/public/hero.jpg`

## 注意事项

- Node 22（nvm 管理）
- `devToolbar` 已在 `astro.config.mjs` 关闭，本地不会再出现底部圆角工具栏
- 文档：`spec/需求文档.md`、`spec/设计文档.md`、`spec/技术方案文档.md`
- `web/.gitignore` 忽略 `node_modules/`、`dist/`、`.astro/`