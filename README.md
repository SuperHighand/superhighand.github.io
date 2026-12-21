# 小站笔记

[阅读博客](https://superhighand.github.io/) · [Hexo 文档](https://hexo.io/zh-cn/docs/) · [Fluid 主题](https://hexo.fluid-dev.com/docs/)

## 写文章

文章存放在 `source/_posts/`，可以在 GitHub 网页端直接编辑 Markdown。
新建文章时用单独的英文文件名，例如 `weekend.md`，文件名决定文章的固定地址。文件可按下面的格式编写。

```markdown
---
title: 周末笔记
categories: 随笔
tags: [生活]
---

写下开头，这段会显示在首页。

<!-- more -->

接着写正文。
```

推送到 main 后，GitHub Actions 会构建并发布静态网页。仓库公开可读，请将私人草稿保存在仓库之外。

## 本地预览

使用 Node.js 22，在项目目录运行以下命令。

```sh
npm ci
npm start
```

打开 <http://127.0.0.1:4000/>。按 Ctrl+C 结束预览。使用 `npm run build` 生成 public 目录。

在 `_config.yml` 设置站点信息，在 `_config.fluid.yml` 调整主题和导航，在 `source/about/index.md` 编辑关于页。
