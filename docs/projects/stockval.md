---
layout: project
title: StockVal · A 股全维估值体检 CLI · kingsir's Work
slug: stockval
permalink: /projects/stockval/
description: 输入一个 A 股代码，抓取七个维度的公开数据，离线生成自包含的单页估值报告与手机分享卡片。Python CLI，仅依赖 requests，数据只落在本机。
keywords: StockVal, A股, 估值, 估值报告, Python, CLI, 开源项目, kingsir
cover_img: https://img.kingsir.work/i/20261018/project-stockval.webp
cover_alt: StockVal 项目卡：A 股七维估值体检
cover_w: 1200
cover_h: 630
---

## 它是什么

给它一个股票代码，它把散落在三个公开数据源上的信息抓齐、算成结论，输出一份可以离线打开的单页报告。

- **形态**：Python CLI，抓取 → 落盘缓存 → 渲染 HTML，不需要数据库、不需要服务器。
- **产物**：每只股票一份自包含 HTML（样式与图表全部内联，双击即开），外加卡片网格导航页，按 PE(TTM) 从低到高排列。
- **结论**：顺着「贵不贵 / 筹码稳不稳 / 能不能拿」三个问题给出判断，而不是丢一堆原始数字。
- **数据源**：腾讯财经、东方财富、同花顺的公开接口。仅用于研究参考，不构成投资建议。

![StockVal 股票导航页：按 PE(TTM) 排序的估值体检卡片](https://img.kingsir.work/i/20261217/project-stockval-shot.webp)

![StockVal 手机分享卡片：单只股票的估值结论摘要](https://img.kingsir.work/i/20261217/project-stockval-share.webp)
## 七个数据维度

| 维度 | 内容 |
|---|---|
| 实时行情 | 现价、涨跌、PE(TTM)、PB、市值、换手率、52 周高低 |
| 前复权日 K 线 | 默认 80 个交易日，用于走势图 |
| 机构一致预期 | 预测机构家数、各年度 EPS 均值、前向 PE、PEG |
| 主力资金流 | 120 日主力净流入与近 20 日汇总 |
| 融资融券 | 60 条融资余额、区间变化与融资净买入 |
| 股东户数 | 最新股东户数与环比变化，判断筹码集中度 |
| 研报与分红 | 最近 8 篇研报评级、分红送转与 TTM 股息率 |

## 主要特性

- **零前端依赖**：走势图、柱状图都是渲染时现算的内联 SVG，不加载任何外部资源。
- **手机分享卡片**：报告右上角一键弹出竖版卡片，纯前端 canvas 现画，可保存或复制后直接发微信。
- **名称直接解析**：输「贵州茅台」或「茅台」都行，表外标的联网用东财搜索兜底。
- **缓存与降级**：24 小时内不重复抓取；单个数据源挂掉时按策略降级，并在报告里显式标注。
- **两层交互菜单**：无参运行进入菜单，方向键选指令；`remove` 带二次确认。

## 怎么用

在线预览成品：[kingsir.work/StockVal/](https://kingsir.work/StockVal/)。

本地运行（只需 Python 3.10+ 与 `requests`）：

```bash
pip install requests
git clone https://github.com/isnotry/StockVal.git
cd StockVal
python -m stockval add 600519      # 添加一只：抓取 + 渲染 + 重建导航
python -m stockval refresh         # 一键更新全部自选股
python -m stockval open            # 打开导航页
```

## 已知限制

- 三个数据源都不提供公开 API 承诺，字段或地址变动时以上游为准。
- 主力资金接口在部分网络会被封锁，此时自动降级为融资余额净买入并在报告里标注。
- 仅面向 A 股；北交所代码可用，但行情字段覆盖不如沪深主板完整。

## 数据与隐私

抓取的数据与生成的报告只落在本机 `output/` 目录，注册表 `registry.json` 同样不入库；报告零外部请求，断网也能打开，分享卡片由浏览器本地绘制。