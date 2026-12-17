---
layout: project
title: TaskToAgent · 人和 Agent 共用的本地任务看板 · kingsir's Work
slug: tasktoagent
permalink: /projects/tasktoagent/
description: 本地优先的任务看板：任务分七列流转，CLI、网页、MCP 三端共用一份 SQLite，支持原子认领、租约心跳、依赖 DAG 与 22 个 MCP 工具，数据不出本机。
keywords: TaskToAgent, 任务看板, 本地工具, CLI, MCP, SQLite, AI Agent, 开源项目, kingsir
cover_img: https://img.kingsir.work/i/20261018/project-tasktoagent.webp
cover_alt: TaskToAgent 项目卡：任务分发给 agent 的调度中枢
cover_w: 1200
cover_h: 630
---

## 它是什么

一个本地优先的任务看板：用 `t2a` 命令行快速增删改查，配合网页看板可视化操作，两端读写同一份 SQLite 数据库。零外部依赖，不联网、不登录，数据全在自己机器上。

它同时是「给 agent 用的任务接口」：认领、续租、写日志、交付产出全部有结构化接口，支持 MCP 的 agent 可以直接调用。

![TaskToAgent 网页看板：任务分七列流转，卡片带优先级、标签与负责人](https://img.kingsir.work/i/20261217/project-tasktoagent-shot.webp)
## 主要特性

- **七列看板**：灵感区 → 待办 → 进行中 → 阻塞 → 待验收 → 已完成 → 存档，面板内可直接添加、拖动。
- **原子认领**：`task next` 用单条 `UPDATE … WHERE` 完成认领，多个 agent 同时抢也不会拿到同一条任务。
- **租约心跳**：认领默认带 30 分钟租约，长任务 `heartbeat` 续租，到期自动回收并留系统日志。
- **依赖编排**：支持任务依赖 DAG，加边自动检测环，`ready` 只列出可开工任务。
- **结构化输出**：所有命令支持 `--json`，语义化退出码让 agent 不解析文本即可分支。
- **MCP Server**：`t2a mcp` 以 stdio JSON-RPC 暴露 22 个工具，覆盖项目、任务、日志、依赖与报告。
- **审计与备份**：所有写操作记入 `events` 审计流水，`t2a db backup` 做自包含快照。
- **中英双语界面**，命令行与网页读写同一份数据库，任一边改动另一边立即可见。

## 怎么用

要求 Node.js ≥ 22.13（用内置 `node:sqlite`）：

```bash
npm run web            # 网页看板，默认 http://127.0.0.1:3979
node bin/t2a doctor    # 环境自检
node bin/t2a help      # 命令行帮助
node bin/t2a mcp --print-config   # 打印 MCP 客户端配置
```

一个标准 agent 循环：

```bash
export T2A_AGENT=codebuddy
t2a task next --json
t2a task log 12 "定位到问题在 src/db.js:88"
t2a task heartbeat 12 --lease 30m
t2a task done 12 --result "已修复并补测试"
```

数据默认落在 `~/.t2a/t2a.db`（可用 `T2A_DB` 改路径）。网页服务默认只监听 `127.0.0.1`，**没有鉴权**，不要直接暴露到公网。

## 延伸阅读

- [我给 AI 造了个工具：TaskToAgent 的设计取舍](/posts/4/) —— 为什么让人和 agent 共用同一块看板。