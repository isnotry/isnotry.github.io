---
layout: project
title: DesignWorkbench · 圈选局部重绘的设计工作台 · kingsir's Work
slug: design-workbench
permalink: /projects/design-workbench/
description: 在图上圈出要改的地方、用一句中文说明想变成什么，工具自动改写成带坐标的英文提示词并只重绘这一块。Tauri 2 桌面工具，密钥与成图都留在本机。
keywords: DesignWorkbench, 设计工作台, 局部重绘, inpainting, Tauri, 图像编辑, 开源项目, kingsir
cover_img: https://img.kingsir.work/i/20261208/project-designworkbench.webp
cover_alt: DesignWorkbench 项目卡：涂抹局部、只重绘这一块
cover_w: 1200
cover_h: 630
---

## 它是什么

一个本地跑的 macOS 桌面小工具：载入一张图，用画笔涂抹或套索圈选局部，写清这块想改成什么，一键交给 `gpt-image-1` 的 `images/edits` 只重绘圈出来的区域，其余像素保持原样。

Tauri 2（Rust）做壳、React + Konva 做画布，提示词改写走视觉模型（默认 `gpt-4o-mini`）。API Key 与生成结果都只存本机，模型请求由 Rust 侧直发，WebView 里没有明文密钥。

![DesignWorkbench 工作台：画布上圈选两块区域并填写中文说明，右侧列出待改写提示词](https://img.kingsir.work/i/20261217/project-design-workbench-shot.webp)
## 主要特性

- **只改圈出来的地方**：笔迹与套索导出成遮罩，透明处才是可编辑区域，其余像素不动。
- **画完一笔就问**：松手就在区域旁弹出说明框，`⌘↵` 确认；不写说明，这一笔自动撤销。
- **套索闭合填充**：按 `L` 圈住物体，松手后整块填充成区域，比一点点涂更省力。
- **区域带编号和坐标**：每块区域有 `x/y/w/h`，画布上点编号可以回头改说明。
- **提示词自动专业化**：视觉模型看着带编号标注的预览图，把中文说明改写成英文 prompt，最终文本形如 `Region 1 at x=…, y=…, w=…, h=…: …`，方位可复核、可手改。
- **历史版本来回比**：每轮结果入栈，可切回任意一版继续涂，也可导出 PNG。
- **可换网关**：Base URL 填到 `/v1` 为止，兼容任意 OpenAI 协议的中转。

## 使用流程

1. 打开图片：原图等比铺满裁切到最接近的重绘规格（`1024×1024` / `1536×1024` / `1024×1536`）。
2. 用画笔涂一块，或按 `L` 用套索圈住物体，写一句「这块想改成什么」，`⌘↵` 确认。
3. 「优化提示词」：模型逐区域改写成英文，右侧能看到每块的中英文与坐标。
4. 「重新生图」：原图 + 遮罩 + 带坐标的提示词一起提交，结果进入历史版本，可基于新图继续涂。

## 快捷键

| 按键 | 作用 |
|---|---|
| `B` / `L` | 画笔 / 套索 |
| `[` / `]` | 笔刷直径 ×0.8 / ×1.25（6–200px） |
| `⌘Z` | 撤销上一笔 |
| `⌘↵` | 确认当前区域说明 |
| `Esc` | 取消当前这一笔，或关闭说明框 |

## 开发与隐私

要求 macOS 11+、Node.js 18+ 与 Rust 工具链：`npm install` 后 `npm run tauri dev` 开发，`npm run tauri build` 打包。

配置与生成结果写在 `~/Library/Application Support/work.kingsir.design-workbench/`，没有账号、统计和云端同步；唯一外发是发往你填的模型 Base URL 的请求。打包产物是 ad-hoc 签名，拷到别的机器首次打开需右键「打开」放行一次。

## 已知限制

- 单次重绘约 20–60 秒，网络不佳时更久。
- 重绘不保证掩码之外的像素完全不变，边缘可能有轻微变化；大图会先裁切再重绘。
- 批量生成、图层、局部放大镜还没做；Windows / Linux 未测。

## 延伸阅读

- [设计师不想学 prompt，我把「只改这一块」做成了圈一下、说一句话](/posts/10/) —— 坐标、遮罩、密钥隔离三个取舍。