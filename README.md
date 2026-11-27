# 中医古籍库 · 701 部在线阅读

中医药古籍全文本 701 部，约 8200 万字，静态站点，可直接用 GitHub Pages 托管。

在线地址：https://mygcool.github.io/tcm-ancient-books/

## 结构

```
index.html      书目首页（书名/作者检索 + 分类筛选）
search.html     篇目检索（14.3 万个篇名，可跳转到原文位置）
books/          701 部书的阅读页（按原书篇名分篇，含目录、字号调节、上下部翻页）
assets/         tcm.css、sections.js（篇目索引）
.nojekyll       关闭 Jekyll 处理
```

## 使用

直接访问在线地址即可；本地查看可用 `python3 -m http.server`。注意 `file://` 打开时篇目检索无法加载数据（浏览器安全限制），书目与阅读页可正常使用。

## 数据来源

文本来自开源项目 [xiaopangxia/TCM-Ancient-Books](https://github.com/xiaopangxia/TCM-Ancient-Books)，本项目做的是转码（GBK→UTF-8）、按篇名结构化、排版与检索索引，文本内容未改动。

## 说明

- 原文为网络流传电子文本，存在个别讹字、缺字、段落错简。
- **学术引用请以善本或权威点校核本为准**，本站仅供检索与通读。
- 篇名切分依据原文 `<篇名>` 标记，与原书目录一致。
