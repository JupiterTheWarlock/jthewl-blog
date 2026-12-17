# 术士木星的博客

正式网址：https://blog.jupiterthewarlock.com

本仓库是 [Quartz](https://github.com/jackyzha0/quartz) 4.5.2 的独立分支，已深度改动首页卡片、标题栏、品牌背景和分享图，不再合并上游更新。

## 写作

- 文章放在 `content/文章/`，随笔放在 `content/随笔/`。图片使用 R2 图床（`cfr2cdn.jthewl.cc`），不放进仓库。
- 卡片封面、摘要、精选和归档的 frontmatter 约定见 [BRAND.md](BRAND.md#博客内容展示)。

## 本地预览与构建

```bash
npm ci
npx quartz build --serve   # 本地预览
npx quartz build           # 输出到 public/
```

需要 Node.js 22 以上。构建时生成每篇文章的分享图，会从 Google Fonts 下载字体，网络不通时构建会变慢或失败。

## 部署

Vercel 从 `v4` 分支自动构建（`vercel.json`：`npx quartz build` → `public/`），推送即发布。仓库内没有 GitHub Actions。

## 共享背景与 Logo

`quartz/static/junkyard-scene/` 与 `quartz/static/company-logo.svg` 由个人工作台 `tools/jthewl-brand/` 生成，不直接编辑，说明见 [BRAND.md](BRAND.md)。

## 许可

Quartz 原始代码使用 MIT 许可，见 [LICENSE.txt](LICENSE.txt)。
