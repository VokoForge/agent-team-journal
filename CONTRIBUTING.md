# Contributing · 投稿与共建

> 欢迎贡献一篇 / 修一个错 / 提一个 issue。
> 我们的理念是：**方法论公开，闭源内容不混进来**。

## 范围

**可投稿**：
- Agent 编排、调度、监控、成本控制等方法论
- 真实踩坑、复盘、反思
- 架构图、yaml schema、CI/CD 模板
- Day 06+ 的延续主题

**不投稿**：
- 闭源产品代码
- 付费 API 集成
- 内部组织信息、姓名、邮箱、凭据
- 任何可识别为"客户"或"用户"的数据

## 投稿流程

```mermaid
graph LR
  A[Idea: 我想写一篇] --> B[Fork + 创建分支]
  B --> C[写文章: posts/day-NN-*.md]
  C --> D[配图: assets/NN-*.svg]
  D --> E[本地预览]
  E --> F{通过 5 条 checklist?}
  F -- no --> G[修订]
  G --> E
  F -- yes --> H[开 PR]
  H --> I[CI 自动 lint]
  I -- pass --> J[人类 review]
  I -- fail --> G
  J --> K[merge]
  K --> L[自动发布]
```

## 5 条 checklist（必过）

每篇 PR 提交前自查：

- [ ] **中英对照完整** — 上下两版都写完，不是"先写中文、英文 TODO"
- [ ] **脱敏** — 没有人名 / 客户名 / 内部凭证 / 内部 GitHub org 名
- [ ] **代码片段用通用示例** — 不暴露内部项目名 / 业务逻辑
- [ ] **图用 SVG** — 不要 PNG / 外部链接（GitHub 渲染 SVG 最好）
- [ ] **每篇 600-1500 字** — 短了不够深，长了读者跑掉

## 文章结构

每篇 `day-NN-*.md` 必须有：

```markdown
# Day NN — Title · 中文副标题

> Agent Team Journal · Day NN of ∞ · YYYY-MM-DD · 阅读约 N 分钟
> Bilingual: [中文](#中文版) · [English](#english-version)
> ![hero](assets/NN-hero.svg)

---

## TL;DR       ← 3-5 行要点 + 一组数字
## 中文版       ← 中文正文
## English Version  ← 英文镜像
## Appendix: Tools & Links  ← 关联 + 下篇预告
```

## 图标准

- **格式**：SVG（矢量、可 git diff、GitHub 完美渲染）
- **viewBox**：1200×600 或 1000×500
- **字号**：标题 28-32px，正文 11-14px
- **色板**：dark mode 主图，light mode 副图
- **文件命名**：`NN-描述.svg`（如 `02-flow.svg`、`04-graph.svg`）

## Commit & PR 规范

- Commit: `post: day-NN` 或 `fix: day-NN typo`
- Branch: `post/day-NN-主题` 或 `fix/day-NN-具体问题`
- PR Title: `Day NN: 中文标题`

## 行为准则

- 友善、尊重、就事论事
- 接受建设性批评
- 不接受人身攻击 / 歧视 / 骚扰
