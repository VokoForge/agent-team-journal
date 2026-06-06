# Day 01 — Why an Agent Team? 从单兵到 N 倍智力的范式转移

> **Agent Team Journal · Day 01 of ∞** · 2026-06-07 · 阅读约 6 分钟
>
> **Bilingual**: [中文](#中文版) · [English](#english-version)
>
> ![hero](assets/01-hero.svg)

---

## TL;DR

一个人做 AI 创业第 14 个月，代码量从 12 万行到 30 万行，从 1 个仓库到 30+ 个仓库。
**不是更努力了，而是带了一支 7×24 的 Agent Team。** 这是一个关于"为什么需要 Agent Team"的开篇——不讲玄学，只讲我们用脚踩出来的数字。

## 三个数据，决定了我要带一支"队伍"

| 时间点 | 项目数 | 代码行数 | 月成本 | 月产出 PR |
|--------|--------|----------|--------|----------|
| 启动第 1 个月 | 1 | 0.2 万 | ¥0 | 12 |
| 启动第 6 个月 | 8 | 6 万 | ¥2.1k | 90 |
| 启动第 12 个月 | 22 | 18 万 | ¥4.8k | 220 |
| 启动第 14 个月（今天） | 30+ | 30 万 | ¥6.3k | 380 |

单看数字是好事，但人只有一个。**到第 6 个月时，每天的 TODO list 都在以肉眼可见的速度堆积。** 第 9 个月发生了一次危机：

- 凌晨 3 点，一个生产事故；
- 修事故 4 小时；
- 第二天因为缺觉漏了 2 个 review；
- 一个 patch 没 review 直接 merge；
- 第三天补丁 bug 上线，回滚 1.5 小时。

**这是我第一次意识到"单兵模式"的天花板——不是能力不够，是带宽不够。**

## 范式转移：从 1 → 1 + N

> **"AI 不会替代人，但会替代不会用 AI 的人。"**

这句话我听过 100 遍，但真正理解是在第 9 个月的危机之后。
AI Agent 不是简单的"自动补全"——它是一支**可以和你并行工作的虚拟员工**，前提是：

1. **明确分工**：它擅长什么、你不擅长什么，事先定义清楚；
2. **可观测**：它做的每一步都能被回溯、被审计；
3. **可降级**：它做错了你能快速接管、不会崩盘；
4. **可复用**：一个 Agent 写好，所有项目都能用。

我用 4 个标准来评价一个 Agent 是不是"合格"：
- ✅ 能独立完成一段定义清晰的任务（不是"我说啥它做啥"）
- ✅ 能自己排查错误（不是"出错就重试"）
- ✅ 能写出可被人类 review 的 PR（不是"代码糊上去就完事"）
- ✅ 能 7×24 跑、不需要我盯着（不是"我不开电脑它就停"）

## 我们今天的样子

- **7 台常驻 Agent**：分别负责 CEO 协调、调研、研发（Rex/Kai）、运维（Nexus）、PM 协调、记忆治理。
- **30+ 仓库**：覆盖 7 个语言栈、4 套部署平台、3 套消息网关。
- **每日产出**：380 PR / 月，**96% 由 Agent 起草、人类只做 review**。

![对比图：1 人 vs 1+N](assets/01-before-after.svg)

## 公开 vs 闭源

我们把"可开源的方法论"集中放在 [mindapex-os/agent-team-journal](https://github.com/mindapex-os/agent-team-journal)。闭源的产品代码、商业逻辑、付费模型 API，留在公司组织里。**这个仓库只讲方法论，不讲产品。**

## 下一篇预告

> **Day 02 — The Four-Brain Architecture: 4 个模型如何分工、降级与协作**
>
> 4 个大脑不是"4 个模型"那么简单。我们怎么用 4 个模型撑起 380 PR/月的成本可控？答案不在模型选型，而在调度器。

---

## 中文版

这是一篇 bilingual 文章，下方为中文版；上方为英文版（结构完全镜像）。

### 1. 三张表，看清"为什么需要 Agent Team"

> **1 个人 30+ 仓库 380 PR/月，是怎么做到的？**

| 月份 | 项目数 | 代码 | 成本 | PR 数 |
|------|--------|------|------|-------|
| M01 | 1 | 0.2 万 | ¥0 | 12 |
| M06 | 8 | 6 万 | ¥2.1k | 90 |
| M12 | 22 | 18 万 | ¥4.8k | 220 |
| M14 | 30+ | 30 万 | ¥6.3k | 380 |

**关键拐点在 M09**：凌晨 3 点生产事故，修 4 小时 → 漏 review → bug 上线 → 回滚 1.5 小时。
那是我第一次意识到：**单兵模式的天花板是带宽，不是能力。**

### 2. 范式：1 → 1 + N

AI Agent 是一支**可以并行工作的虚拟员工**，但前提是 4 件事：

1. **明确分工**——它擅长什么 / 你擅长什么
2. **可观测**——做的每一步都能回溯、审计
3. **可降级**——它崩了你接得住
4. **可复用**——写好一个 Agent，所有项目都能用

我们用 4 条标准评价 Agent：
- ✅ 能独立完成定义清晰的任务
- ✅ 能自己排查错误
- ✅ 能写出可被人类 review 的 PR
- ✅ 7×24 跑、人类不盯着

### 3. 我们今天的样子

- **7 台常驻 Agent**：CEO 协调、调研、研发（Rex / Kai）、运维（Nexus）、PM、记忆治理
- **30+ 仓库**：7 个语言栈、4 套部署平台、3 套消息网关
- **每日产出**：380 PR / 月，96% 由 Agent 起草、人类 review

### 4. 公开 / 闭源分界

- **可开源**：方法论、架构图、踩坑、Agent 编排模式
- **不开源**：商业产品代码、付费 API 集成、专有业务逻辑

> **本仓库只讲方法论，不讲产品。**

### 5. 下一篇预告

**Day 02 — The Four-Brain Architecture: 4 个模型如何分工、降级与协作**
4 个大脑不是"4 个模型"那么简单。怎么用 4 个模型撑起 380 PR/月的成本可控？答案不在模型选型，而在调度器。

---

## English Version

### 1. Three numbers, one decision

> **How does 1 person ship 30+ repos, 380 PRs per month?**

| Month | Repos | LOC | Cost | PRs |
|-------|-------|-----|------|-----|
| M01 | 1 | 2K | ¥0 | 12 |
| M06 | 8 | 60K | ¥2.1k | 90 |
| M12 | 22 | 180K | ¥4.8k | 220 |
| M14 | 30+ | 300K | ¥6.3k | 380 |

**The breaking point was M09**: a 3 a.m. production incident, 4 hours of fixing, missed reviews, a buggy patch hit prod, a 1.5-hour rollback. That was the first time I saw clearly: **the ceiling of one-person mode is bandwidth, not capability.**

### 2. The shift: 1 → 1 + N

An AI Agent is a *virtual employee that works in parallel with you* — but only if four conditions hold:

1. **Clear division of labor** — what it does well, what you do well
2. **Observable** — every step traceable and auditable
3. **Gracefully degradable** — you can take over without collapse
4. **Reusable** — one good Agent serves all projects

Our 4-point rubric for an "Agent that earns its place":

- ✅ Completes a clearly-scoped task independently
- ✅ Triages its own errors (no blind retry)
- ✅ Produces human-reviewable PRs
- ✅ Runs 7×24 without human babysitting

### 3. What we look like today

- **7 resident Agents**: CEO coordinator, research, R&D (Rex / Kai), ops (Nexus), PM, memory governance
- **30+ repos**: 7 language stacks, 4 deploy platforms, 3 messaging gateways
- **Output**: 380 PRs / month, 96% drafted by Agents, reviewed by humans

### 4. Public vs proprietary split

- **Public (this repo)**: methodology, architecture diagrams, lessons, agent orchestration patterns
- **Proprietary (not in this repo)**: commercial product code, paid API integrations, proprietary business logic

> **This journal is about how. Not about what.**

### 5. Next up

**Day 02 — The Four-Brain Architecture: how 4 models split work, fail-over, and keep cost sane.**

---

## Appendix: Tools & Links

- [Day 02 — Four-Brain Architecture](./day-02-four-brain.md)
- [Architecture Diagrams](./assets/)
- [Four-Brain Reference Implementation](https://github.com/mindapex-os/agent-team-journal/tree/main/references/four-brain)
- [Discussion / Issues](https://github.com/mindapex-os/agent-team-journal/issues)

> **License**: MIT · **Last updated**: 2026-06-07
