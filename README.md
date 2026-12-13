# 思想实验室 · 个人博客 (winjin.github.io)

生活记录、科技资讯、经济观察 — 基于 Astro 的静态个人博客，文章同步发布到微信公众号草稿箱。

## 功能

- 文章分类（生活 / 科技 / 经济）
- 深色模式
- Pagefind 站内搜索
- RSS 订阅（`/rss.xml`）
- Giscus 评论（需配置）
- Umami 访问统计（需配置）
- 推送到 `master` 后自动将新文章发布到微信公众号草稿箱（GitHub Actions）

## 本地开发

```bash
cd ~/Documents/winjin.github.io
npm install
npm run dev
```

浏览器打开 http://localhost:4321

## 写作

在 `src/content/posts/` 新建 `.mdx` 文件，命名 `YYYY-MM-DD-tech-daily.mdx`：

```yaml
---
title: "文章标题"
description: "摘要（也用作公众号 digest，≤120 字）"
category: life   # life | tech | economy
tags: [标签1, 标签2]
date: 2025-05-23
draft: false
cover: "https://..."   # 必填，微信草稿必须有封面图
---
```

正文使用 Markdown 语法。`draft: true` 的文章不会构建/发布。

## 环境变量

复制 `.env.example` 为 `.env`，按需填写：

| 变量 | 说明 |
|------|------|
| `SITE` | 站点 URL（部署后更新） |
| `PUBLIC_GISCUS_*` | [Giscus](https://giscus.app) 评论配置 |
| `PUBLIC_UMAMI_*` | [Umami](https://umami.is) 统计配置 |
| `AppID` | 微信公众号 AppID（敏感，仅本地 `.env` 或 GitHub Secrets） |
| `AppSecret` | 微信公众号 AppSecret（敏感，仅本地 `.env` 或 GitHub Secrets） |

`.env` 已在 `.gitignore` 中忽略，**绝不提交**。

## 公众号发布（已修复）

原发布依赖已到期服务器 `115.190.175.160`，现已改为在 GitHub Actions 中直接运行：

- 推送到 `master` 后，`.github/workflows/publish-wechat.yml` 会自动运行 `node scripts/publish-wechat.mjs --new`
- 脚本仅发布发布账本（`.wechat-published.json`）中未记录的新文章，**绝不重发**
- 账本缺失时会先「播种基线」而非全量误发
- 需在 GitHub 仓库 Settings → Secrets and variables → Actions 中添加 `APPID`、`APPSECRET`

手动发布：

```bash
node scripts/publish-wechat.mjs src/content/posts/2026-06-06-tech-daily.mdx
node scripts/publish-wechat.mjs --new   # 仅发布账本里没有的新文章
```

## 部署到 GitHub Pages

```bash
git init
git add .
git commit -m "feat: initial blog setup"
gh repo create winjin.github.io --public --source=. --push
```

启用仓库 Settings → Pages → Build and deployment source: GitHub Actions，或使用 Astro 官方 Pages 部署。

## 项目结构

```
src/
├── content/posts/    # 文章（Markdown/MDX）
├── content.config.ts # 内容集合 Schema
├── components/       # 组件
├── layouts/          # 页面布局
├── pages/            # 路由页面
└── styles/           # 全局样式
scripts/
├── publish-wechat.mjs # 微信公众号发布脚本
.github/
└── workflows/
    └── publish-wechat.yml # CI：推送后自动发布公众号草稿
```

## 常用命令

```bash
npm run dev      # 本地开发
npm run build    # 构建 + 生成搜索索引
npm run preview  # 预览构建结果
```
