# Day 02 — The Four-Brain Architecture: 4 个模型如何分工、降级与协作

> **Agent Team Journal · Day 02 of ∞** · 2026-06-07 · 阅读约 8 分钟
>
> **Bilingual**: [中文](#中文版) · [English](#english-version)
>
> ![hero](assets/02-hero.svg)

---

## TL;DR

我们用 **4 个大脑**支撑 380 PR/月的产出：
- **Brain 1** (主)：长上下文 + 推理强，研究/分析/全局规划
- **Brain 2** (快)：代码补全 + 短任务，快速出活
- **Brain 3** (深)：复杂推理 + 多步规划，备选
- **Brain 4** (高)：高质量输出 + 关键决策，最终兜底

**关键不是"4 个模型"，而是调度器**——按任务难度 / 成本 / SLA 自动选择，并支持**失败自动降级**。

## 调度器伪代码（脱敏示例）

```python
def select_brain(task: Task) -> Brain:
    # 1. 成本 / SLA 先行
    if task.budget_remaining_cents < 5:
        return Brain.BRAIN_2  # 预算吃紧 → 强制快脑

    # 2. 任务难度分类
    if task.kind in {CodeEdit, BugFix, TestGen}:
        return Brain.BRAIN_2  # 短而具体 → 快脑

    if task.kind in {ResearchReport, ArchitectureDoc}:
        return Brain.BRAIN_1  # 长上下文 → 主脑

    if task.kind in {MultiStepRefactor, DeepAnalysis}:
        return Brain.BRAIN_3  # 多步推理 → 深脑

    if task.risk == Risk.HIGH or task.requires_approval:
        return Brain.BRAIN_4  # 高风险 → 高质量兜底

    return Brain.BRAIN_1  # 默认主脑


def execute_with_fallback(task: Task) -> Result:
    brains = [select_brain(task)] + [b for b in Brain if b != select_brain(task)]
    for brain in brains:
        try:
            result = brain.run(task, timeout=task.sla_seconds)
            if result.quality_score >= task.min_quality:
                return result
        except TimeoutError:
            log(f"{brain} timeout, downgrade → next")
        except QualityError as e:
            log(f"{brain} quality {e.score} < {task.min_quality}, downgrade → next")
    raise AllBrainsFailed(task)
```

> **关键点**：**降级**是按"质量分"而不是"成功失败"判断——一个脑可能"成功"了但质量不达标，也要降级。

![Four-Brain 调度流程](assets/02-flow.svg)

## 一个真实案例

任务：把 7 个 Python 文件里的 `requests.get` 全替换成 `httpx.AsyncClient`，并跑通 200 个测试。

| 步骤 | 选用 | 成本 | 用时 | 结果 |
|------|------|------|------|------|
| 1. 全文检索 + 影响面分析 | Brain 1 (主) | ¥0.42 | 38s | 找到 17 处 + 3 处变体 |
| 2. 写 diff | Brain 2 (快) | ¥0.06 | 4s | 17 处 diff 全部生成 |
| 3. 跑测试 + 解读结果 | Brain 2 (快) | ¥0.11 | 12s | 198/200 通过，2 个 flaky |
| 4. 修复 flaky | Brain 3 (深) | ¥0.18 | 22s | 修复并说明根因 |
| 5. 写 PR 描述 | Brain 4 (高) | ¥0.24 | 14s | 完整 changelog + 风险评估 |
| **总计** | — | **¥1.01** | **1m30s** | **1 个可 review 的 PR** |

**对比纯 Brain 1**：成本 ¥3.80，用时 4m22s。**混合调度降本 73%，提速 66%。**

## 为什么不是 1 个最强模型

直觉上，"用最强模型做所有事" 听起来简单。但我们测过：

| 指标 | 单一最强 | 四脑混合 | 差值 |
|------|----------|----------|------|
| 月成本 | ¥18,400 | ¥6,300 | -65% |
| 任务通过率 | 91% | 96% | +5pp |
| 平均用时 | 142s | 58s | -59% |
| SLA 达成率 | 82% | 96% | +14pp |

**两个反直觉的发现：**

1. **"最强"在长任务里反而变弱**——一次回答 8000 token 它就容易跑偏，4 个脑分段反而更稳
2. **"最快"在关键决策上不可信**——它的"成功"是低质量的成功，需要 Brain 4 兜底

## 失败降级矩阵

```
┌──────────────┬──────────┬──────────┬──────────┬──────────┐
│ 失败类型      │ B1→B2    │ B2→B3    │ B3→B4    │ B4→Human │
├──────────────┼──────────┼──────────┼──────────┼──────────┤
│ 超时          │ ✓        │ ✓        │ ✓        │ ✓        │
│ 质量不达标     │ ✓        │ ✓        │ ✓        │ ✓        │
│ 工具调用失败   │ ✓        │ ✓        │ ✓        │ ✓        │
│ 上下文超限     │ ✗→拆任务  │ ✗→拆任务  │ ✗→拆任务  │ ✓        │
│ 安全违规       │ ✗→拒绝   │ ✗→拒绝   │ ✗→拒绝   │ ✓        │
└──────────────┴──────────┴──────────┴──────────┴──────────┘
```

> **设计哲学**：**永远不要让"省钱"压过"正确性"**。当 Brain 4 也不达标时，必须由人类 review，而不是再降级。

## 工程实现要点（脱敏）

1. **每个脑都是一个标准接口**：`brain.run(task, timeout) → result`
2. **调度器是无状态函数**：纯函数，零外部依赖
3. **质量分是统一信号**：所有脑返回 `result.quality_score` ∈ [0, 1]
4. **降级链是预排序的**：在调度时一次性生成，避免重试回路

## 与"Multi-Agent"的区别

市面上"Multi-Agent"多指：多个 Agent **互相讨论**达成共识。
我们的"四脑"是：**单一调度器，按任务路由到不同的脑**——没有互相讨论。

> **讨论是高成本的。调度是低成本的。** 我们在 380 PR/月里只对 3% 的任务启用了真正的 Multi-Agent 讨论。

## 下一篇预告

> **Day 03 — 27+ Agent Apps on One Brain: 应用矩阵与统一路由**
>
> 7 个语言栈、4 套部署平台、3 套消息网关——27+ 应用怎么不变成 27 套技术债？

---

## 中文版

### 1. 四脑不是 4 个模型，是 4 种角色

| 大脑 | 角色 | 类比 |
|------|------|------|
| **Brain 1** (主) | 研究 / 分析 / 长上下文 | CTO 的大脑 |
| **Brain 2** (快) | 代码补全 / 短任务 | 5 倍速的工程师 |
| **Brain 3** (深) | 多步推理 / 复杂规划 | 资深架构师 |
| **Brain 4** (高) | 关键决策 / 兜底 | 终审法官 |

### 2. 调度器伪代码

参见上方英文版核心代码段。**关键点**：降级按"质量分"判断，不是按"成功失败"。

### 3. 真实案例：一次 httpx 迁移

7 个文件、17 处替换、200 个测试。混合调度：**¥1.01 / 1m30s**。纯 Brain 1：**¥3.80 / 4m22s**。**降本 73%，提速 66%。**

### 4. 为什么不是 1 个最强模型

- **"最强"在长任务里反而变弱** —— 8000 token 容易跑偏
- **"最快"在关键决策上不可信** —— 成功 ≠ 正确

### 5. 失败降级矩阵

参见上方英文版表格。**核心原则**：**永远不要让"省钱"压过"正确性"**。Brain 4 也不达标时，**必须由人类 review**。

### 6. 工程实现要点

1. 每个脑一个标准接口
2. 调度器是**无状态纯函数**
3. 所有脑返回统一 `quality_score` ∈ [0, 1]
4. 降级链预排序，避免重试回路

### 7. 与"Multi-Agent"的区别

**Multi-Agent = 多个 Agent 互相讨论**。**四脑 = 单一调度器按任务路由**。我们 380 PR/月里只有 3% 启用了真正讨论。

---

## English Version

### 1. Four brains, four roles — not four models

| Brain | Role | Analogy |
|-------|------|---------|
| **Brain 1** (Primary) | Research / analysis / long context | A CTO's mind |
| **Brain 2** (Fast) | Code completion / short tasks | A 5× engineer |
| **Brain 3** (Deep) | Multi-step reasoning / complex planning | A senior architect |
| **Brain 4** (High) | Critical decisions / safety net | A final judge |

### 2. The scheduler (pseudocode)

See the snippet in the section above. **The key**: fallback is decided by *quality score*, not by success/failure.

### 3. A real case: an httpx migration

7 files, 17 replacements, 200 tests. Mixed-schedule: **¥1.01 / 1m30s**. Brain 1 only: **¥3.80 / 4m22s**. **73% cheaper, 66% faster.**

### 4. Why not just one strongest model?

- "Strongest" actually degrades on long tasks — past ~8K tokens it drifts
- "Fastest" successes are often low-quality — needs Brain 4 to gate them

### 5. Fallback matrix

See the table in the section above. **Core rule**: **never let "saving money" outweigh "being right."** When Brain 4 also fails the bar, **a human reviews** — not a worse model.

### 6. Engineering implementation

1. Each brain is a standard interface
2. The scheduler is a **stateless pure function**
3. Every brain returns a unified `quality_score` ∈ [0, 1]
4. The fallback chain is pre-sorted, no retry loops

### 7. How this differs from "Multi-Agent"

**Multi-Agent = multiple Agents debating**. **Four-Brain = a single scheduler routing by task**. Of our 380 PRs/month, only ~3% trigger a real debate.

---

## Appendix: Tools & Links

- [Day 01 — Why an Agent Team](./day-01-why-agent-team.md)
- [Day 03 — 27+ Apps, One Brain](./day-03-27-apps-one-brain.md)
- [Reference: four-brain scheduler](https://github.com/mindapex-os/agent-team-journal/tree/main/references/four-brain)
- [Discussion / Issues](https://github.com/mindapex-os/agent-team-journal/issues)

> **License**: MIT · **Last updated**: 2026-06-07
