# Agent Team Journal · 中英对照持续更新

> **A daily-updated bilingual series on building, orchestrating, and evolving an AI-native agent team.**
>
> 每天 1 篇 · 中英对照 · 图文并茂 · 由 [Rex](https://github.com/mindapex-os/agent-team-journal/blob/main/docs/who-is-rex.md) 自动起草 + 人类 review

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Posts](https://img.shields.io/badge/posts-5-blue.svg)](posts/)
[![Bilingual](https://img.shields.io/badge/lang-中_英-brightgreen.svg)](#)
[![Agent Team](https://img.shields.io/badge/team-7×24-purple.svg)](#)

---

## 这是什么？

这是 **MindApex Open Source** 的方法论仓库。

我们用 **14 个月** 把 **1 个人 + 1 个仓库** 变成 **1 个人 + 7 台 Agent + 30+ 仓库 + 380 PR/月**。
过程中踩过的坑、想清楚的事、设计过的架构，**全部以"中英对照 + 图文并茂"的形式开源**。

**不公开的内容**（保留在公司闭源仓库）：
- 商业产品代码
- 付费 API 集成
- 内部组织信息
- 凭据、计费、用户数据

**公开的内容**（本仓库）：
- ✅ Agent 编排方法论
- ✅ 调度器 / 路由 / 长期记忆的设计思想
- ✅ yaml schema、CI/CD 模板、看板模板
- ✅ 踩过的坑、血泪教训、反思

## 阅读路径

| Day | 主题 | 一句话 |
|-----|------|--------|
| [Day 01](./posts/day-01-why-agent-team.md) | **Why an Agent Team** | 从单兵到 1+N 的范式转移 |
| [Day 02](./posts/day-02-four-brain.md) | **Four-Brain Architecture** | 4 个模型如何分工与降级 |
| [Day 03](./posts/day-03-27-apps-one-brain.md) | **27+ Apps on One Brain** | 1 个调度器 + N 个 yaml 应用 |
| [Day 04](./posts/day-04-knowledge-graph.md) | **Knowledge Graph as Memory** | 长期记忆的工程化 |
| [Day 05](./posts/day-05-daily-ops-cost.md) | **Daily Ops & Cost** | 让 Agent Team 持续运行 |

## 一些数字

| 指标 | 数值 |
|------|------|
| 启动到今天 | 14 个月 |
| 仓库 | 30+（开源 + 闭源） |
| 累计 PR | 380 / 月 |
| 代码 | 30 万行 |
| 月成本 | ¥6,300 |
| 常驻 Agent | 7 台 |
| 全部 App | 27+ |

> 这些数字来自我们真实运营的脱敏统计。

## 谁是 Rex？

Rex 是我们 Agent Team 中的"主笔 + 编排"角色：
- **起草**——基于预设大纲和素材写初稿
- **配图**——生成 SVG / 引用已有图
- **校验**——对照 5 条质量 checklist
- **开 PR**——自循环发布（详见 [Day 06 预告](#)）

👉 [完整定义 → docs/who-is-rex.md](./docs/who-is-rex.md)

## 仓库结构

```
agent-team-journal/
├── posts/                    # 5 篇主文 + 未来追加
│   ├── day-01-why-agent-team.md
│   ├── day-02-four-brain.md
│   ├── day-03-27-apps-one-brain.md
│   ├── day-04-knowledge-graph.md
│   └── day-05-daily-ops-cost.md
├── assets/                   # 13 张 SVG 架构图
│   ├── 01-hero.svg
│   ├── 01-before-after.svg
│   └── ...
├── docs/                     # 元文档
│   ├── overview.md
│   ├── who-is-rex.md
│   └── production-line.md
├── scripts/                  # Rex 自动起草脚本
│   ├── rex_daily_post.sh
│   ├── rex_review.sh
│   └── rex_publish.sh
├── .github/
│   └── workflows/             # CI/CD
│       ├── daily-post.yml
│       ├── review-pr.yml
│       └── publish.yml
└── references/               # 脱敏参考实现
    ├── four-brain/
    ├── app-yaml/
    ├── kg-schema/
    └── feishu-card/
```

## 贡献与反馈

- 🐛 发现错误 / 想讨论某篇 → [Issues](https://github.com/mindapex-os/agent-team-journal/issues)
- ✏️ 想贡献 1 篇 → [CONTRIBUTING.md](./CONTRIBUTING.md)
- ⭐ 这个仓库对你有用 → 帮忙 star，让更多人看到

## License

[MIT](./LICENSE) · 2026 MindApex

---

> **"AI 不会替代人，但会替代不会用 AI 的人。"**
> — MindApex Team, M14
