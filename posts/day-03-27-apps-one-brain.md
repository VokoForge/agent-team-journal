# Day 03 — 27+ Agent Apps on One Brain: 应用矩阵与统一路由

> **Agent Team Journal · Day 03 of ∞** · 2026-06-07 · 阅读约 7 分钟
>
> **Bilingual**: [中文](#中文版) · [English](#english-version)
>
> ![hero](assets/03-hero.svg)

---

## TL;DR

一个大脑 + 27+ 应用 = 一个"AI 操作系统"。
- **大脑**：四脑调度器（见 Day 02）
- **应用**：每个应用是"垂直场景 + 专属工具 + 专属 prompt"
- **路由**：识别意图 → 派发到对应 App
- **关键**：**应用不是"AI 复制品"**，而是"AI 友好的工具组合"

## 1 个大脑 = 1 个 CLI = 27+ Apps

我们对外的入口是**一个 CLI**（和一个 Web 控制台）。**27+ Apps 是这个 CLI 的子命令**：

```
$ myagent run --app=code-review \
              --brain=auto \
              --target=repo/hermes \
              --staged-changes

$ myagent run --app=incident-postmortem \
              --brain=4 \
              --input=incident-2026-06-05.json

$ myagent run --app=daily-standup \
              --brain=2 \
              --output-format=feishu-card
```

> 用户**不需要知道**底层用了哪个脑、哪个工具集、哪个 prompt——这是 App 的封装责任。

![App 矩阵分层](assets/03-stack.svg)

## App 的标准结构（脱敏）

```yaml
# apps/code-review/app.yaml
id: code-review
version: 1.4.0
description: |
  Review staged changes against repo conventions,
  detect regressions, suggest refactors.

trigger_keywords: ["review", "code review", "code-review"]
default_brain: brain-2   # 短而具体 → 快脑
fallback_brain: brain-4  # 关键 review → 高质量兜底

inputs:
  target: {type: repo, required: true}
  staged_changes: {type: git_diff, required: false}
  base_branch: {type: branch, default: "main"}

tools:
  - git.diff
  - git.log
  - repo.lint_runner
  - test.runner
  - comment.pr_poster

quality_thresholds:
  min_score: 0.85
  must_run_tools: [test.runner]
  must_human_review_if:
    - changes_lines > 500
    - touches: ["migrations/", "auth/"]

cost_budget_per_run_cents: 25
sla_seconds: 90
```

**每个 App 都是一份 yaml**——这是我们对抗"27 套技术债"的核心武器。

## 27+ Apps 怎么不变成 27 套技术债

| 反模式 | 我们怎么防 |
|--------|-----------|
| 27 套 prompt 各自维护 | App 的 prompt 在 yaml 顶部，所有变更走 git diff review |
| 27 套工具链不互通 | **所有 App 共用同一组 50+ tools**，差异在 yaml 声明 |
| 27 套日志格式 | 强制走 **structlog + JSON schema**，下游自动归一化 |
| 27 套凭据管理 | 所有 secret 走 **同一凭据库**，App 启动时按 ID 申请 |
| 27 套部署方式 | **唯一部署入口**：CLI 启动 + 飞书卡片通知 |

> **1 个大脑 + N 个 App 的关系，类似"1 个 kernel + N 个 syscall"。**

## 路由：识别意图 → 派发 App

```python
def route(user_input: str, context: Session) -> App:
    # 1. 显式指定最快
    if app := parse_explicit_app_flag(user_input):
        return app

    # 2. 关键词匹配（yaml 中声明的 trigger_keywords）
    candidates = match_keywords(user_input, all_apps)
    if len(candidates) == 1:
        return candidates[0]

    # 3. 多 App 候选 → 让 Brain 1 选
    if len(candidates) > 1:
        chosen = Brain.BRAIN_1.pick_best_app(user_input, candidates, context)
        if chosen.confidence > 0.8:
            return chosen

    # 4. 兜底：通用 chat
    return App.GENERAL_CHAT
```

> **4 步走**——前两步是确定性逻辑（毫秒级），第三步才调用脑（秒级）。99% 的请求在前两步就完成了。

## App 数量增长曲线

![App 增长曲线](assets/03-growth.svg)

| 阶段 | App 数 | 关键变化 |
|------|--------|----------|
| M01-M03 | 1-3 | 全手写 prompt，无 App 概念 |
| M04-M06 | 4-8 | 第一个 yaml 出现 |
| M07-M09 | 9-15 | **App 模板化**，30 分钟搭一个新 App |
| M10-M12 | 16-22 | App marketplace 雏形 |
| M13-M14 | 23-27+ | **App 互相组合**（code-review + test-gen + doc-gen） |

## 一个 App 的完整生命周期

```mermaid
graph LR
  A[Idea: 我想自动化 X] --> B[写 app.yaml]
  B --> C[在沙箱跑 50 个 case]
  C --> D{通过率 ≥ 90%?}
  D -- no --> E[调 yaml / 加工具]
  E --> C
  D -- yes --> F[提交 PR → review]
  F --> G[合并到 App registry]
  G --> H[对所有 session 生效]
  H --> I[收集真实使用数据]
  I --> J{成本/质量不达标?}
  J -- yes --> B
  J -- no --> K[稳定运行]
```

> **关键纪律**：**一个 App 没有 yaml 就不存在**。我们淘汰过 11 个"prompt-only App"，因为它们没有可演进的载体。

## 公开与不开源的分界

| 公开的（在本仓库） | 不公开的（在公司仓库） |
|--------------------|------------------------|
| App 的 yaml schema | 具体的 App 业务实现 |
| 路由算法 | 内部 prompt 模板 |
| 增长曲线方法论 | 业务数据 |
| 反模式清单 | 凭据、计费、付费 API 集成 |

## 下一篇预告

> **Day 04 — Knowledge Graph as the Agent's Long-Term Memory**
>
> 上下文窗口是短期记忆——再多也不够。27+ 个 App 共享的"长期记忆"怎么建？答案不是更多的 token，而是**结构化知识图谱**。

---

## 中文版

### 1. 1 个大脑 + 27+ App = 1 个 AI 操作系统

- **大脑**：四脑调度器（Day 02）
- **应用**：每个 App = 垂直场景 + 专属工具 + 专属 prompt
- **路由**：识别意图 → 派发到对应 App

### 2. App 的 yaml 结构

参见上方英文版 yaml 示例。**每个 App 是一份 yaml**——这是对抗 27 套技术债的核心武器。

### 3. 27+ Apps 怎么不崩

| 反模式 | 防法 |
|--------|------|
| 27 套 prompt | yaml 顶部声明，git diff review |
| 27 套工具链 | 50+ tools 共用，差异在 yaml |
| 27 套日志 | structlog + JSON schema 强制 |
| 27 套凭据 | 同一凭据库，App 启动申请 |
| 27 套部署 | CLI 启动 + 飞书卡片 |

### 4. 路由算法

**4 步走**——关键词匹配（ms 级）→ Brain 1 选择（s 级）→ 兜底通用 chat。**99% 在前两步完成。**

### 5. App 增长曲线

参见上方英文版表格。**关键拐点 M07**：App 模板化后，**30 分钟搭一个新 App**。

### 6. 完整生命周期

参见上方 mermaid 图。**关键纪律**：**没有 yaml 的 App 不存在**。我们淘汰过 11 个 prompt-only App。

---

## English Version

### 1. 1 brain + 27+ apps = 1 AI operating system

- **Brain**: four-brain scheduler (Day 02)
- **Apps**: each app = vertical scenario + dedicated tools + dedicated prompt
- **Router**: detect intent → dispatch to app

### 2. The yaml structure

See the snippet above. **Every app is a yaml file** — this is how we fight 27 stacks of tech debt.

### 3. How 27+ apps don't collapse

| Anti-pattern | Defense |
|--------------|---------|
| 27 prompts | Declared at the top of yaml, reviewed via git diff |
| 27 toolchains | Shared 50+ tools, differences declared in yaml |
| 27 log formats | structlog + JSON schema enforced |
| 27 secrets | Single secret store, apps apply at startup |
| 27 deploys | CLI launcher + Feishu card |

### 4. Routing algorithm

**4 steps** — keyword match (ms) → Brain 1 picks (s) → fallback to general chat. **99% of requests finish in the first two steps.**

### 5. App growth curve

See the table above. **The M07 turning point**: after app templating, **30 minutes to scaffold a new app**.

### 6. Full lifecycle

See the mermaid diagram above. **Key discipline**: **an app without yaml does not exist**. We've killed 11 "prompt-only" apps.

---

## Appendix: Tools & Links

- [Day 02 — Four-Brain Architecture](./day-02-four-brain.md)
- [Day 04 — Knowledge Graph as Memory](./day-04-knowledge-graph.md)
- [Reference: app yaml schema](https://github.com/mindapex-os/agent-team-journal/tree/main/references/app-yaml)
- [Discussion / Issues](https://github.com/mindapex-os/agent-team-journal/issues)

> **License**: MIT · **Last updated**: 2026-06-07
