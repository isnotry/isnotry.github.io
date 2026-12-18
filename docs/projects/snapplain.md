---
layout: project
title: SnapPlain · 截图与纯文本工具 · kingsir's Work
slug: snapplain
permalink: /projects/snapplain/
description: macOS 菜单栏小工具：⌥⇧S 框选截图，松手即复制到剪贴板；⌥⇧O 框选识别文字；⌥⇧V 把剪贴板里的富文本剥成纯文本并直接粘贴到当前应用。纯原生 Swift、零第三方依赖、不联网，安装包约 2 MB。
keywords: SnapPlain, 截图工具, 清除文字格式, 纯文本粘贴, macOS, Swift, 菜单栏应用, 开源项目, kingsir
cover_img: https://img.kingsir.work/i/20261217/project-snapplain.webp
cover_alt: SnapPlain 项目卡：框选截图 · 清除文字格式
cover_w: 1200
cover_h: 630
---

## 它是什么

SnapPlain 是一个 macOS 菜单栏常驻小工具，只做三件高频小事，都走全局快捷键：

- **框选截图**：按 `⌥⇧S`，屏幕冻结、拖一个框，松手就把这一块像素写进剪贴板（可选同时存盘）。
- **文字识别**：按 `⌥⇧O`，框选屏幕上任意区域（图片、视频、扫描件、截图都行），用系统 Vision 框架本地识别中英文文字，直接复制到剪贴板。
- **粘贴为纯文本**：按 `⌥⇧V`，把从网页、Word、微信复制来的富文本洗成干净的纯文本，并自动粘贴到当前光标处，不用再手动 `⌘V`。

技术栈是纯原生 Swift（ScreenCaptureKit + Vision + AppKit + Carbon 热键），**没有任何第三方依赖**，不用 Electron、不用 WebView —— 不联网、无账号、无遥测，安装包约 2 MB，常驻内存几十 MB。

## 主要特性

- **全局热键**：`⌥⇧S` 截图、`⌥⇧O` 文字识别、`⌥⇧V` 一键粘贴为纯文本，在哪个 App 里都能按。
- **多屏 + Retina**：每块屏幕盖一层遮罩，按像素倍率精确裁剪，选区角标实时显示像素尺寸。
- **松手即复制**：PNG + TIFF 同时写入剪贴板，`Esc` 取消不留痕。
- **简易文字 OCR**：`⌥⇧O` 框选后本地识别中英文，按行从上到下排序、自动清理后复制到剪贴板（不联网）。
- **一键粘贴为纯文本**：清洗剪贴板后自动模拟 `⌘V` 贴进当前光标处（需辅助功能权限）。
- **文本清洗**：统一换行、去零宽字符、不换行空格归普通空格、每行去首尾空白、连续空行合并。
- **可选自动存盘**：菜单一键开关，存到 `~/Pictures/SnapPlain/Snap-YYYY-MM-DD-HHmmss.png`。
- **登录时启动**：走系统 `SMAppService`，不需要额外守护进程。
- **设置窗口**：菜单栏「设置…」里可以自定义三个全局热键（支持一键重置）、切换界面语言（跟随系统 / 简体中文 / English）、更改截图保存文件夹。
- **权限引导清楚**：首次截图弹窗说明怎么打开「屏幕录制」开关，不静默失败。

## 快捷键

| 按键 | 效果 |
|---|---|
| `⌥⇧S`（全局） | 框选截图：拖出选区 → 松手复制到剪贴板 |
| `Esc` | 取消当前截图 |
| `⌥⇧O`（全局） | 框选文字识别：拖出选区 → 本地 OCR → 识别结果复制到剪贴板（自己再 `⌘V`） |
| `⌥⇧V`（全局） | 把剪贴板里的富文本剥成纯文本，并直接粘贴到当前应用（自己先 `⌘C` 复制好） |

三个全局热键都可以在「设置…」里自行修改。

## 怎么用

从 [Releases](https://github.com/isnotry/SnapPlain/releases) 下载 zip，解压把 `SnapPlain.app` 拖进「应用程序」（未做 Apple 开发者签名，首次打开需右键 → 打开）。

首次截图或文字识别时 macOS 会要求**屏幕录制**权限；首次按 `⌥⇧V` 会要求**辅助功能**权限（用来模拟 `⌘V` 自动粘贴）。两项都在「系统设置 → 隐私与安全性」里勾选 SnapPlain，授权后如未生效，退出重开一次即可。

从源码构建需要 macOS 14+ 与 Xcode Command Line Tools：

```bash
swift build                       # 编译
swift run SnapPlainCoreTests      # 跑文本清洗自检
./scripts/build-app.sh            # 生成 dist/SnapPlain.app 与 zip
```

## 边界说明

只做「截图 + 文字识别 + 纯文本」三件小事：不做剪贴板历史（那是 [PinPaste](/projects/pinpaste/) 的事）、不做云上传、不做长截图、不引第三方库。已实现 `⌥⇧O` 本地文字识别、`⌥⇧V` 一键粘贴为纯文本，以及可自定义热键 / 语言 / 截图文件夹的设置窗口；路线图里还有截图后标注条与窗口截图。