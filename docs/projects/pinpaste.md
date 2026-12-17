---
layout: project
title: PinPaste · macOS 剪贴板管理器 · kingsir's Work
slug: pinpaste
permalink: /projects/pinpaste/
description: macOS 剪贴板历史工具：自动记录文本与图片、标记来源与收藏，⌘⇧V 随时呼出、搜索，Enter 直接贴回光标处。Tauri 2 桌面应用，数据只存本机 SQLite。
keywords: PinPaste, 剪贴板, 剪贴板管理器, macOS, Tauri, Rust, React, 开源项目, kingsir
cover_img: https://img.kingsir.work/i/20261018/project-pinpaste.webp
cover_alt: PinPaste 项目卡：macOS 剪贴板管理器
cover_w: 1200
cover_h: 630
---

## 它是什么

PinPaste 是一款 macOS 桌面剪贴板历史工具：后台常驻并记录你复制过的文本与图片，随时呼出、搜索、收藏、粘贴回去。

形态是 Tauri 2 壳（Rust 后端 + React 前端），没有服务端、没有账号、不联网 —— 全部数据落在本机的一个 SQLite 文件里，窗口默认 440 × 620，用完即隐。

![PinPaste 主窗口：剪贴板历史列表，左侧按来源 App 筛选，顶部搜索框](https://img.kingsir.work/i/20261217/project-pinpaste-shot.webp)
## 主要特性

- **自动记录**：后台线程每 700 ms 轮询一次剪贴板，文本与图片都存，同内容不重复入库。
- **粘贴回光标处**：选中条目按 Enter，写回剪贴板后模拟一次 ⌘ + V，直接落在当前输入框。
- **来源标记**：每条记录自动带上复制时的前台 App（如 Safari、VS Code），可按来源筛选。
- **收藏与分组**：星标收藏永不自动清理，收藏项可归入带颜色的分组。
- **即时搜索**：空格分词 AND 匹配、大小写不敏感，同时匹配内容与名称。
- **图片历史**：图片以 PNG 存盘，列表显示缩略图，点击看大图。
- **自动清理**：按 1 / 7 / 30 天清理未收藏的旧条目，总量超过 1000 条时从最旧的未收藏项开始丢。
- **轻量常驻**：菜单栏托盘常驻，全局快捷键 `⌘ + ⇧ + V` 呼出 / 隐藏，失焦自动隐藏。
- **中英双语界面**，支持跟随系统、浅色、深色主题。

## 快捷键

| 按键 | 效果 |
|---|---|
| `⌘ + ⇧ + V`（全局） | 呼出 / 隐藏窗口 |
| `↑` / `↓` | 在列表里上下移动选中项 |
| `Enter` | 把选中条目粘贴到当前输入位置 |
| `Backspace` | 删除选中条目（搜索框为空时生效） |
| `Esc` | 关闭设置 / 编辑弹窗，否则隐藏窗口 |
| 双击条目 | 复制该条目内容到剪贴板 |

## 怎么用

从 [Releases](https://github.com/isnotry/PinPaste/releases) 下载现成 dmg（未做 Apple 开发者签名，首次打开需在「系统设置 → 隐私与安全性」里点「仍要打开」）。

从源码运行需要 Node.js 22+、Rust stable 与 Xcode Command Line Tools：

```bash
npm install
npm run tauri dev      # 启动完整桌面应用
npm run tauri build    # 打包安装包
```

首次使用「粘贴」功能时，macOS 会弹窗请求辅助功能权限 —— 允许后才能模拟 ⌘ + V；读取剪贴板本身不需要权限。

## 数据与隐私

不联网、无账号、无埋点：数据只写进本机 `app_data_dir`（SQLite 库 `pinpaste.db` 与图片目录 `images/`），卸载即随目录删除。来源 App 识别目前仅在 macOS 上完整支持。

## 开发说明

前端源码在 `src/`，Rust 命令、监听线程与 SQLite 读写集中在 `src-tauri/src/lib.rs`。常用脚本：`npm run test`（Vitest 单元测试）、`npm run lint`、`npm run typecheck`、`npm run dev`（浏览器里看界面，用演示数据）。