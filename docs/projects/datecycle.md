---
layout: project
title: DateCycle · 公历农历节气假期对照表 · kingsir's Work
slug: datecycle
permalink: /projects/datecycle/
description: 选好起止日期，一键生成公历 / 农历 / 星期 / 节气 / 中国假期对照表并导出 CSV。73,048 天农历数据随仓库分发，零依赖零构建的纯静态工具。
keywords: DateCycle, 农历, 节气, 法定假期, 日期对照表, CSV, 纯静态, 开源项目, kingsir
cover_img: https://img.kingsir.work/i/20261018/project-datecycle.webp
cover_alt: DateCycle 项目卡：公历 · 农历 · 节气 · 假期对照
cover_w: 1200
cover_h: 630
---

## 它是什么

一个纯前端的日期对照表工具：选好起止日期，生成「公历日期 / 农历日期 / 星期 / 节气 / 中国假期」对照表，并可导出 CSV。

没有后端、没有构建步骤、没有第三方依赖 —— `index.html` + `script.js` + `database/` 就是全部。换算数据以 JSON 形式随仓库分发，页面运行时只读同源静态文件，不联网、不注册、不上报。

![DateCycle 日期对照表：起止日期、选项与生成结果表格](https://img.kingsir.work/i/20261217/project-datecycle-shot.webp)
## 主要特性

- **73,048 天农历数据**：1901-01-01 到 2100-12-31，含干支纪年、生肖与闰月标记。
- **二十四节气**：节气当天单列显示，繁体字自动转简体。
- **中国法定假期**：2007～2027 逐年数据，区分放假「（休）」与调休上班「（班）」。
- **范围可调**：日期选择器支持 2000-01-01 ～ 2100-12-31。
- **两列可隐藏**：「隐藏农历年份」只留月日，「隐藏星期」整列移除，表格与 CSV 同步。
- **一键导出 CSV**：导出当前范围，文件名带起止日期。
- **查表走索引**：加载后对 73,048 天建一次日期索引，换算从线性扫描变成 O(1)；假期按年预取，每年只请求一次。
- **多种数据格式**：全量 `all.json` / `all.csv` / `all.bin`，逐年 `json` / `min` / `zip` 随仓库附带。
- **Docker 一键部署**：附带 `Dockerfile` 与 `docker-compose.yml`。

## 数据口径

| 数据 | 规模与来源 |
|---|---|
| `database/all.json` | 73,048 天（1901～2100），干支 + 农历月日 + 闰月 + 节气 + 生肖，约 11 MB |
| `database/holidays/{年份}.json` | 2007～2027 共 677 条假期记录 |

假期后缀由 `isOffDay` 决定：`true` 显示「（休）」，`false` 显示「（班）」。2031 年之后的假期列留空，因为 `holidays/` 只覆盖到 2027 年。

## 怎么用

在线使用：[kingsir.work/DateCycle/](https://kingsir.work/DateCycle/) 。

本地必须用 HTTP 服务打开（`file://` 下浏览器会拦截 `fetch`）：

```bash
cd DateCycle
python3 -m http.server 8000
# 打开 http://localhost:8000
```

或者 `docker compose up -d` 后访问 `http://localhost:8080`。