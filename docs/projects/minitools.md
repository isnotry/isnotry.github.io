---
layout: project
title: MiniTools · 双击即用的单文件网页小工具集 · kingsir's Work
slug: minitools
permalink: /projects/minitools/
description: 11 个纯前端网页小工具：图片切图、批处理、水印、打码、拼图、抠图，JSON 格式化、Mermaid、HTML 转 PDF、表格合并与条码。每个都是单文件 HTML，断网可用。
keywords: MiniTools, 网页工具, 图片切图, 图片压缩, JSON格式化, Mermaid, 单文件, 开源项目, kingsir
cover_img: https://img.kingsir.work/i/20261018/project-minitools.webp
cover_alt: MiniTools 项目卡：双击即用的一组单文件小工具
cover_w: 1200
cover_h: 630
---

## 它是什么

一组不用安装、不用联网、也不用起服务的网页小工具。每个工具独占一个目录，核心只有一个 `index.html`（HTML、CSS、JavaScript 全部内联）；用到的第三方库全部放进各自的 `vendor/` 目录 —— 从打开到导出，一次网络请求都不会发出。

![MiniTools 首页：工具卡片网格，右上角可切换语言与主题](https://img.kingsir.work/i/20261217/project-minitools-shot.webp)
## 11 个工具

| 工具 | 说明 |
|---|---|
| 图片裁切 | 网格切图 / 智能切图 / 智能裁剪 / 选框裁切，打包 ZIP |
| 图片批处理 | 批量格式转换（HEIC / JPG / PNG / WebP）、缩放、压缩，最多 99 张 |
| 图片加水印 | 文字 / 图片水印平铺或定位，透明度、大小、旋转、间距可调 |
| 图片涂抹打码 | 鼠标涂抹局部马赛克 / 模糊 / 纯色遮挡，支持撤销重做 |
| 图片拼图 | 多张图自动等分排布，列数 / 画幅 / 间距 / 背景可调，拖拽排序 |
| 图片抠图 | 自动识别背景色一键去背，容差 / 羽化可调，橡皮擦修整，导出透明 PNG |
| JSON 格式化 | 校验 / 格式化 / 压缩，自动定位错误行列，支持排序与下载 |
| 流程图编辑器 | 基于 Mermaid，实时预览，导出 PNG / SVG |
| HTML 转 PDF | 粘贴或上传 HTML，实时预览后一键导出 PDF |
| 表格合并 | 上传两张表格，按全 / 内 / 左 / 右连接合并，导出 xlsx |
| 条码生成器 | 批量生成一维条码，导出 PNG / 打包 ZIP |

## 主要特性

- **零安装、零构建**：没有 Node、没有 npm、没有打包步骤，双击就跑。
- **断网可用**：Mermaid / SheetJS / JSZip / JsBarcode / Vue 3 / heic2any / html2pdf 全部本地引入。
- **数据不出浏览器**：图片、表格、JSON 都在本地内存中处理，没有上传接口，也没有后端。
- **深浅双主题 + 中英双语**：默认跟随系统，右上角按钮可手动切换并记住偏好。
- **响应式**：卡片栅格在窄屏自动降为单列，手机上同样可用。

## 怎么用

在线打开：[kingsir.work/MiniTools/](https://kingsir.work/MiniTools/) 。

本地使用：下载仓库后直接 `open MiniTools/index.html`；也可以只取其中某一个工具目录，它本身是自包含的。

## 延伸阅读

- [十一个工具，零网络请求：MiniTools 的离线思路](/posts/2/) —— 为什么不用 CDN，以及本地化依赖的体积代价。