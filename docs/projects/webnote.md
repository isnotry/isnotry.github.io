---
layout: project
title: WebNote · 免注册的在线记事本 · kingsir's Work
slug: webnote
permalink: /projects/webnote/
description: 免注册的在线记事本：打开就能写，一键生成含 UUID 的分享链接，笔记 7 天后自动删除。单文件 Express 后端，笔记以 JSON 文件落在自己服务器上。
keywords: WebNote, 在线记事本, 分享链接, 自托管, Express, Node.js, 开源项目, kingsir
cover_img: https://img.kingsir.work/i/20261018/project-webnote.webp
cover_alt: WebNote 项目卡：免注册的在线记事本
cover_w: 1200
cover_h: 630
---

## 它是什么

WebNote 把「随手记一段话，发个链接给对方」压到最短路径：打开首页就能写，点一下得到一条可分享的地址，不用注册、不用登录、不留账号。每条笔记以 JSON 文件落在服务器本地的 `notes/` 目录，不接数据库、不调用任何第三方服务，满 7 天由服务端自动删除。

前端是原生 HTML / CSS / JavaScript，没有任何打包步骤；后端只有一个 `server.js`，依赖只有 `express` 和 `uuid` 两个包。

![WebNote 编辑页：深色界面左侧标题「写下来。发出去。7天后消失。」，右侧输入框与黄色创建按钮](https://img.kingsir.work/i/20261221/project-webnote-shot-aaf7a5.webp)

## 主要特性

- **免注册**：没有账号体系，打开首页直接开写。
- **一键分享**：创建后立即得到一条含 UUID 的链接，复制即可发送；编辑区退场，只突出链接和剩余时间。
- **自动过期**：每条笔记写死 7 天寿命，到期即物理删除；需要长期留存的内容请自行另存。
- **深色海报式界面 + 双语**：近黑底、米白字，唯一黄色只用于标题高亮 / 创建按钮 / 成功后的链接条；中 / 英一键切换，页面不刷新；明暗主题在首帧由 `theme.js` 定下，不闪白。
- **三种状态**：编辑页、创建成功页（剩余时间 + 黄色链接条）、对方只读页（19px 正文 + 顶栏倒计时）统一风格；过期与不存在也有同风格空状态。
- **零构建前端**：改完 HTML 刷新即生效。
- **内容过滤**：前后端共用同一份 19 词违禁词表，前端先拦、后端兜底。
- **XSS 安全渲染**：详情页用 `textContent` 写入，含 `<script>` 的内容也只当纯文本显示。
- **自托管 + Docker 就绪**：仓库自带 `Dockerfile`，一条命令起服务。

## 怎么用

这是需要自己部署的服务，没有公共在线演示。

```bash
npm install
npm start          # 默认监听 8080，打开 http://localhost:8080
```

Docker 运行（把笔记目录挂到宿主机，才不会随容器一起消失）：

```bash
docker build -t webnote .
docker run -d -p 8080:8080 -v "$PWD/notes:/app/notes" --name webnote webnote
```

环境变量只有 `PORT`（默认 `8080`）。

## 接口与规则

- `POST /api/notes`，请求体 `{ "content": "笔记内容" }`，返回含 `id` / `url` / `expiresAt` 的 JSON。
- 违禁词表是 `content.includes(word)` 的子串匹配，命中即整条拒绝；没有分词，所以「非法人」这类词会被「非法」误拦。
- 请求体超过 100 KB 直接返回 413（`express.json()` 默认上限）。

## 数据与隐私

笔记落在服务器本地磁盘的 `notes/` 目录，不接数据库、不上传第三方；部署时自己控制端口与访问范围即可。