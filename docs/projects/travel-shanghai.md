---
layout: project
title: TravelShanghai · 中英双语上海旅行指南 · kingsir's Work
slug: travel-shanghai
permalink: /projects/travel-shanghai/
description: 上海 58 个景点的实用旅行指南：门票、开放时间、地铁口、闭馆日一屏查完，附 3 条现成行程与避坑清单。中英双版各写各的，纯静态零依赖。
keywords: TravelShanghai, 上海旅游, 上海攻略, 旅行指南, 中英双语, 静态网站, 开源项目, kingsir
cover_img: https://img.kingsir.work/i/20261026/project-travelshanghai.webp
cover_alt: TravelShanghai 项目卡：58 个上海景点中英双语指南
cover_w: 1200
cover_h: 630
---

## 它是什么

一份给真实行程用的上海旅行指南，不是景点介绍合集。58 个景点，每个都写清四件事：门票多少、开放到几点、建议留多久、从哪个地铁口出来。形态是三个静态 HTML + 原生 CSS/JS，没有 npm、没有框架、没有后端，双击 `index.html` 就能跑。

中英两版**不是互译**：中文版写给国内读者（地铁、抢票、天气穿搭、避坑），英文版写给入境游客（240 小时过境免签、支付、网络）。同一个景点有两套文案，两版还各有自己的配色与排版。

![TravelShanghai 中文版首页：欢迎来上海主视觉与行前须知](https://img.kingsir.work/i/20261217/project-travel-shanghai-shot.webp)

![TravelShanghai 英文版首页：英文读者视角的上海指南](https://img.kingsir.work/i/20261217/project-travel-shanghai-shot-en.webp)
## 主要特性

- **58 个景点，7 个分类**：城市地标、园林古镇、博物馆、艺术街区、演出娱乐、亲子乐园、寺庙古建。
- **闭馆日是第一等公民**：20 个带闭馆信息的场馆，顶部通栏提醒加卡片红色标签，另有 `周一可去` 一键筛掉周一闭馆的。
- **搜索同时吃两种语言**：中文界面里输 `Bund` 也能命中外滩；名称、简介、地铁站、分类名都在索引里。
- **收藏与详情弹层**：卡片星标收藏（只存本机），点开看最佳机位、几点去人少等贴士。
- **3 条现成行程**：经典 3 日、亲子 5 日、深度 7 日，顺序按各自闭馆日排过。
- **不只是景点**：6 张行前须知、10 条避坑清单、9 道本帮味道、6 个紧急电话、6 条生活常识、7 个必装 App。
- **两套视觉**：中文版是暖米黄 + 朱红印章 + 宋体；英文版是深色影院感 + Georgia 的杂志风。

## 怎么用

在线打开：[kingsir.work/travel-shanghai/](https://kingsir.work/travel-shanghai/)。入口是语言选择页，中文版在 `/zh/`，英文版在 `/en/`。

本地运行：直接 `open index.html`，或 `python3 -m http.server 8080`。内容都在 `assets/js/data.js` 和 `assets/js/content.js`，改完刷新即可，没有编译步骤。

## 数据与隐私

没有后端、没有埋点、没有 cookie、没有第三方请求，58 张景点配图均为 AI 生成并同源打包，断网也能打开。只用到两个 `localStorage` key：`shanghai-lang`（记住上次语言，不自动跳转）与 `shanghai-favs`（收藏列表）。

票价与开放时间都是参考值，页面底部统一声明「以景区官方渠道当日公示为准」。

## 延伸阅读

- [给来中国玩的外国朋友，我做了本中英双语的上海手册](/posts/6/) —— 为什么中英两版要各写各的。