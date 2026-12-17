---
layout: project
title: AnkiMaker · 古籍 Anki 卡组生成器 · kingsir's Work
slug: ankimaker
permalink: /projects/ankimaker/
description: 浏览器内把道德经、唐诗三百首等 6 部古籍 1980 条笔记生成可导入的 .apkg，稳定 guid 让重新导入保留复习记录，整个过程不上传数据。
keywords: AnkiMaker, Anki, 古籍, 唐诗三百首, 宋词三百首, 道德经, 间隔重复, 开源项目, kingsir
cover_img: https://img.kingsir.work/i/20261018/project-ankimaker.webp
cover_alt: AnkiMaker 项目卡：把古籍做成 Anki 卡组
cover_w: 1200
cover_h: 630
---

## 它是什么

一个「古籍 → Anki 卡组」的生成器：选书、选卡型、实时预览，浏览器内建库打包，下载 `.apkg` 直接导入 Anki 就能复习。生成全程在浏览器完成（`sql.js` 建库 + `JSZip` 打包），没有后端、没有上传，文本全部内置，断网也能用。

![AnkiMaker 首页：选书与卡型、卡片实时预览、生成 .apkg 与模板编辑器](https://img.kingsir.work/i/20261217/project-ankimaker-shot.webp)
## 内置古籍

| 书 | 笔记数 | 拆分方式 |
|---|---|---|
| 道德经 | 554 | 81 整章赏析 + 473 条背诵句对 |
| 唐诗三百首 | 640 | 320 首 × 背诵 / 赏析双卡型 |
| 宋词三百首 | 566 | 283 首 × 背诵 / 赏析双卡型 |
| 金刚经 | 204 | 32 分则赏析 + 172 条背句 |
| 心经 | 9 | 1 条全文赏析 + 8 段背诵 |
| 逍遥游 | 7 | 按段落拆分，仅理解卡 |

合计 **6 部古籍、1980 条笔记**。

## 主要特性

- **双卡型设计**：背诵卡只问「上句 → 下句」，赏析卡只问「原文 → 译文/注释/赏析」，靠模板 `req` 控制出卡，互不串扰。
- **稳定 guid，增量更新不丢复习**：`guidSeed` 经 FNV-1a 64 位散列生成 8 字符 guid，重新导入新版只更新内容，保留复习记录。
- **牌组自动分层**：`书::模式::序号 标题`，每首诗 / 每一品独立成组，背诵与赏析分家。
- **逐条实时预览**：选书选条目即时渲染正反面，可切夜间模式验证排版。
- **模板可视化编辑**：正背面 HTML + CSS 直接在页面改，存 localStorage，生成时生效。
- **生成即自检**：下载前自动回读 `dconf` 结构，缓存了旧版核心就拒发并提示强刷。
- **配置导入导出**：模板与所选笔记导出 JSON，换机可恢复。

## 怎么用

在线打开：[kingsir.work/AnkiMaker/](https://kingsir.work/AnkiMaker/)，页面四步：选书与卡型 → 预览 → 生成 `.apkg` → 导入 Anki。无需安装，不联网也能用。

本地改数据才需要起服务，因为 `sql-wasm.wasm` 在 `file://` 下会被浏览器拦：

```bash
npm install
npm run build:site
bash tools/sync-site.sh
cd site && python3 -m http.server 8000
```

已在 Anki 26.9.3 实测导入；`guidSeed` 规则一旦发布不能改，否则 Anki 会当成新笔记。`docs/` 是 Pages 发布目录，改 `site/` 后必须跑同步脚本。

## 延伸阅读

- [把古籍做成 Anki 卡组，我顺手写了个生成器](/posts/5/) —— 稳定 guid 与双卡型的由来。