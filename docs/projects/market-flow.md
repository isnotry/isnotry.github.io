---
layout: project
title: MarketFlow · 本地行情跟踪仪表盘 · kingsir's Work
slug: market-flow
permalink: /projects/market-flow/
description: 只在自己电脑上跑的行情跟踪仪表盘：14 个面板、30 条指标每日从交易所、外汇局等公开数据源抓取入库，历史越用越全，数据只落本地 SQLite。
keywords: MarketFlow, 行情仪表盘, 本地工具, 行情跟踪, ETF份额, 期货价格, 开源项目, kingsir
cover_img: https://img.kingsir.work/i/20261129/project-marketflow.webp
cover_alt: MarketFlow 项目卡：本地行情跟踪仪表盘
cover_w: 1200
cover_h: 630
---

## 它是什么

一个本地优先的行情面板：FastAPI 提供 JSON 接口，原生 JS + Chart.js 画图，所有历史落在一个 SQLite 文件里。每天收盘后自动增量采集一次，直接对接交易所、外汇管理局、航交所等公开数据源，不经过第三方聚合服务，也不需要账号或 API Key。

**没有云端部署，也没有在线演示** —— 它天生是单机工具。

![MarketFlow 行情仪表盘：沪深 300 ETF 面板的份额走势与每日净申购柱状图](https://img.kingsir.work/i/20261217/project-market-flow-shot.webp)
## 主要特性

- **14 个面板 / 30 条序列**：指数 ETF、融资融券、煤炭、铝、铜、碳酸锂、黄金储备、集运运价、长江电力、三峡水位，左侧导航分三组。
- **每日自动采集**：工作日 18:30 运行，启动时也会补采一次；关机或睡眠错过时间点，下次启动自动补上。
- **六档区间切换**：1 月 / 3 月 / 6 月 / 1 年 / 3 年 / 全部，按面板最新数据日往前回推。
- **分轴对比**：同一面板内序列量级相差 8 倍以上时，提供左右两条 Y 轴。
- **幂等入库**：`(series_key, date)` 作主键覆盖写，重复采集不会把数据翻倍。
- **数据只在本机**：默认只监听 `127.0.0.1`，没有账号体系、不上传、无第三方统计。

## 跟踪内容

| 分组 | 指标 |
|---|---|
| 指数 ETF | 沪深 300 ETF、中证 500 ETF 总份额 |
| 融资融券 | 融资余额、融券余额、融资买入额 |
| 大宗商品 | 煤炭、电解铝 / 氧化铝、铝锭库存、电解铜、铜库存、碳酸锂现货与仓单 |
| 宏观与高频 | 黄金储备、SCFI 集运运价、长江电力发电量、三峡水库水位 |

口径上的取舍：期货统一取持仓量最大的合约拼主力连续，避免换月跳空；仓单只统计仓库部分；三峡水位官方只给实时值，本站每天采一点逐日累积成历史。

## 怎么用

```bash
git clone git@github.com:isnotry/market-flow.git
cd market-flow
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python run.py       # 首次运行自动回填约一年历史并启动网站
```

浏览器打开 `http://127.0.0.1:8848`。常用参数：`--full` 强制回填 400 天、`--collect` 只采集、`--port 9000` 换端口；想常驻运行用 `pm2 start ecosystem.config.js`。

## 已知限制

- 布局按 1280px 以上宽度设计，移动端没有专门适配。
- 页面固定浅色，深色模式暂未实现。
- 接口面向公开数据源，上游改版时需要跟着改采集器。

## 延伸阅读

- [长辈天天看行情，却记不住去年的数，我做了个每天存一份数据的网页](/posts/9/) —— 每个数字是什么意思、怎么装、以及它做不到什么。