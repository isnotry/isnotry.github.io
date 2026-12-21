---
layout: project
title: SplitLedger · 一行一句话的记账与 AA 分摊 · kingsir's Work
slug: splitledger
permalink: /projects/splitledger/
description: 每行一句话加一个数字就记一笔账，自动识别金额、实时合计，一键算清 AA 谁该给谁，还能导出长图与 CSV。单文件网页，数据只存在本地浏览器里。
keywords: SplitLedger, 记账, AA分摊, 分账, 单文件, 网页工具, 开源项目, kingsir
cover_img: https://img.kingsir.work/i/20261018/project-splitledger.webp
cover_alt: SplitLedger 项目卡：一行一句话记一笔账
cover_w: 1200
cover_h: 630
---

## 它是什么

一个极简的记账 + AA 分摊小工具：不注册、不登录、不上传，数据只存在自己浏览器的 `localStorage` 里。网页端是一个单文件（`web/index.html`，HTML / CSS / JS 全部内联），零依赖、零构建、零后端，双击就能用。

![SplitLedger 记账页：左侧逐行记账、右侧实时合计，下方记录与 AA 结算](https://img.kingsir.work/i/20261221/project-splitledger-shot.webp)
## 主要特性

- **极简记账**：每行一条，像发消息一样写：`午饭 18`、`打车 23.5`、`报销到账 +120`。
- **智能识别**：取每行最后一个数字作为金额，其余文字当摘要；支持支出 `-6`、收入 `+120`、千分位 `1,200`、小数、全角数字，以及结尾的「元 / 块 / ¥」。
- **没数字的行不丢**：原样保留展示，只标注「不计入」合计。
- **实时统计**：合计（净额 = 收入 − 支出）、收入、支出、笔数、未识别行。
- **保存与记录**：一键把编辑区拆成逐条记录（新批在前），可单条删除、可清空。
- **AA 结算**：填上「TA 已付」，自动算清谁该给谁，并把四步算式摊开给你看。
- **两种导出**：长图（`⌘/Ctrl + S`）与 CSV（UTF-8 带 BOM，Excel 直接打开不乱码）。
- **中英双语 + 自动深色模式**，币种跟着语言走（`¥` / `$`）。

## 记账规则示例

| 你写的 | 识别为 |
|---|---|
| `午饭 18` | 支出 ¥18.00（无符号按设置算支出） |
| `打车 23.5` | 支出 ¥23.50 |
| `报销到账 +120` | 收入 ¥120.00 |
| `客户打款 +1,200` | 收入 ¥1,200.00 |
| `买菜 １２` | 支出 ¥12.00（支持全角数字） |
| `今天忘了带钱包` | 保留展示，标注「不计入」 |

## AA 结算怎么算

账本里记的是「我」付的钱，「TA 已付」手填；两者都算进共同开销，再按两人平摊：

```text
你的净垫付 mine = 支出 − 收入
合计已付   total = mine + TA 已付
每人应承担 each = total ÷ 2
差额       diff = each − TA 已付
```

`diff > 0` 是 TA 需付给你，`diff < 0` 是你需付给 TA，差值小于 0.005 视为两清。

## 怎么用

在线打开：[kingsir.work/SplitLedger/](https://kingsir.work/SplitLedger/) 。本地使用直接双击 `web/index.html` 或起静态服务即可。

账本按站点域名隔离，换入口就是换一本账；存储 key 前缀 `ledger-mini` 是故意保留的，改了等于老账本清零。

## 延伸阅读

- [一行一句话记一笔账：SplitLedger 的自动识别和 AA 结算](/posts/3/) —— 识别规则与浮点误差处理。