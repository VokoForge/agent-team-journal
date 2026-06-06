# Day 05 — Daily Ops & Cost: 让 Agent Team 持续运行

> **Agent Team Journal · Day 05 of ∞** · 2026-06-07 · 阅读约 7 分钟
>
> **Bilingual**: [中文](#中文版) · [English](#english-version)
>
> ![hero](assets/05-hero.svg)

---

## TL;DR

7 台常驻 Agent + 30+ 仓库 + 380 PR/月 = **多大盘子 + 多大成本**？
- 月成本 ¥6,300（混合四脑 + 免费模型占 62%）
- 持续运行靠 3 件事：**成本看板 + 飞书卡片汇报 + 自动化省钱**
- 关键不是"省钱"，是"**让钱花得可见、花得可解释、花得可降级**"

## 成本结构（M14 当月）

| 类别 | 月成本 | 占比 | 备注 |
|------|--------|------|------|
| **模型 API** | ¥4,180 | 66% | 主脑 38% + 快脑 24% + 深脑 18% + 高脑 20% |
| **服务器** | ¥1,520 | 24% | 海外 1 + 国内 2 + 沙箱 1 |
| **存储 / 监控** | ¥420 | 7% | 知识图谱 + 日志 + 指标 |
| **其他** | ¥180 | 3% | 域名 / 备份 / 杂项 |
| **总计** | **¥6,300** | 100% | 比 1 个工程师月薪还低 |

> **关键观察**：**62% 的请求走的是免费或低价模型**——四脑调度的核心收益之一就是"用最便宜的脑完成能完成的任务"。

![成本结构饼图](assets/05-cost-pie.svg)

## 3 个让 Agent Team 持续运行的工程实践

### 1. 实时成本看板（每小时刷新）

我们有一个内部服务，每 60 秒从模型网关拉取一次数据：

```python
# 脱敏示例
class CostWatch:
    def __init__(self, gateway):
        self.gateway = gateway
        self.budgets = load_budgets()  # 每日 / 每周 / 每月

    def tick(self):
        spend = self.gateway.spend_last_hour()
        for scope in self.budgets:
            if spend[scope] > self.budgets[scope].limit * 0.8:
                alert(scope, "approaching 80% budget")
            if spend[scope] > self.budgets[scope].limit * 1.0:
                # 自动降级：把 Brain 1/3 切到 Brain 2
                self.gateway.pin_to(Brain.BRAIN_2)
                alert(scope, "budget exceeded, auto-downgraded to Brain 2")
```

> **关键设计**：**预算超限会自动降级到 Brain 2（快脑）**，而不是拒绝服务——这样能保证业务继续跑。

### 2. 飞书卡片化汇报

**我们不允许"在终端 print 一行"算汇报**。所有 Agent 输出都要走飞书卡片：

```
┌─────────────────────────────────────────┐
│ 📊 MindApex 日报 · 2026-06-07              │
├─────────────────────────────────────────┤
│ 进展: [3 个 PR 合并] [1 个生产事故已修]  │
│ 负责人: Rex                            │
│ 协助 Agent: Kai (review)               │
│ 模型版本: Brain 2 / kimi-k1.6           │
│ 耗时: 4m22s                             │
│ 成本: ¥0.83                             │
├─────────────────────────────────────────┤
│ 关键事件:                              │
│   ✓ hermes: 修复 flaky test (PR #493)  │
│   ⚠️ hermes-gateway: 1 次 5xx (已恢复)  │
├─────────────────────────────────────────┤
│ 下一步:                                │
│   → 给 hermes 加 healthcheck 必填      │
│   → 给 4 个 yaml 模板升级 v1.5         │
├─────────────────────────────────────────┤
│ 成本分析:                              │
│   Brain 1: ¥0.42 (50%)                  │
│   Brain 2: ¥0.18 (22%)                  │
│   Brain 3: ¥0.12 (14%)                  │
│   Brain 4: ¥0.11 (14%)                  │
└─────────────────────────────────────────┘
```

> **为什么强制卡片化**：(1) 人类 3 秒看完；(2) 飞书存档 = 知识图谱的"事件"来源；(3) 卡片自带 emoji 视觉差异，便于扫描。

### 3. 自动化省钱：3 个开关

| 开关 | 默认 | 触发 | 效果 |
|------|------|------|------|
| **预算降级** | 开启 | 预算 ≥ 80% | 自动 pin 到 Brain 2 |
| **任务缓存** | 开启 | 同一 task hash 出现 ≥ 3 次 | 命中缓存、0 成本 |
| **夜间静默** | 开启 | 22:00 - 08:00 | Brain 4 改 Brain 2 |
| **周末降级** | 关闭 | 周末 | 全部任务降一级脑 |

> **教训**：**3 个开关救不了糟糕的 prompt，但能救糟糕的预算超支**。

## 持续发布流水线

![CI/CD 流水线](assets/05-cicd.svg)

```
[Agent 写 PR]
     │
     ▼
[lint + typecheck]  ←  30s
     │
     ▼
[test]  ←  3min
     │
     ▼
[自动 review]  ←  Brain 2 / 1min
     │
     ▼
[人工 review 抽样]  ←  20% 抽样
     │
     ▼
[merge] → [auto deploy staging]  ←  5min
     │
     ▼
[smoke test]  ←  2min
     │
     ▼
[人工 promote to prod]
```

> **关键数字**：**从 PR 创建到 staging 平均 12 分钟**。人类 review 抽样 20%（按风险分），其余 80% 走自动 review。

## 1 次事故的真实复盘（脱敏）

> **2026-05-19 03:14 UTC · P1 事故 · 92 分钟恢复**

| 阶段 | 时间 | 负责人 | 行动 |
|------|------|--------|------|
| 0. 发现 | 03:14 | 监控告警 | gateway 5xx 暴增 |
| 1. 止血 | 03:18 | Rex | 回滚上一个 PR |
| 2. 验证 | 03:35 | Rex | 5xx 恢复，保留事故态 |
| 3. 复盘 | 04:30 | Rex + Kai | 根因：healthcheck 被改成 optional |
| 4. 修复 | 04:50 | Kai | 写修复 PR + 加回 healthcheck |
| 5. 上线 | 05:46 | Rex | 部署 + 烟测 |
| 6. 文档化 | 06:30 | Kai | 写 postmortem，进知识图谱 |

**关键反思**：

1. **第 1 阶段用了 4 分钟发现**——监控告警是命门，不能省
2. **第 2 阶段 17 分钟止血**——Rex 当时在"该休息时段"，但被叫醒后**4 分钟内**回滚——7×24 跑不只是"开着"
3. **第 3 阶段是知识图谱发挥作用的地方**——"上次类似问题"在 30 秒内被检索出来
4. **第 6 阶段不能省**——不写进图谱的下次还会犯

## 4 个持续运行的"卫生指标"

每天早上 9 点，自动跑一遍：

| 指标 | 阈值 | 失败动作 |
|------|------|----------|
| 昨日 cost / 预算 | ≤ 80% | 飞书告警 |
| 昨日 PR 失败率 | ≤ 10% | 强制 Brain 4 review |
| 知识图谱错误率 | ≤ 8% | 触发 KG 治理 |
| 4 个脑的可用性 | ≥ 99% | 自动故障切换 |

> **这 4 个指标是 Agent Team 的"血压"**——任何一个长期异常，背后都是系统性问题。

## 给同行的 3 条建议

1. **别从"最强模型"开始**——从"调度器 + 快脑"开始。70% 的任务不需要最强模型
2. **成本看板不是事后总结，是实时控制**——超预算要自动降级，不是发个通知
3. **把"汇报"工程化**——飞书卡片模板化，让 Agent 自己生成汇报，不是人类写

## 下一篇预告

> **Day 06 — 把"5 篇"变成"60 篇"：如何让 Agent Team 自我写稿**
>
> 这 5 篇不是终点。下一轮我们要让 Rex 每天自己起草 1 篇、自己 review、自己发 PR。**Rex 的"R"代表"自循环"**——这是 Agent Team 的下一站。

---

## 中文版

### 1. 成本结构（M14 当月）

| 类别 | 月成本 | 占比 |
|------|--------|------|
| 模型 API | ¥4,180 | 66% |
| 服务器 | ¥1,520 | 24% |
| 存储 / 监控 | ¥420 | 7% |
| 其他 | ¥180 | 3% |
| **总计** | **¥6,300** | **100%** |

> **62% 的请求走免费或低价模型**——四脑调度的核心收益之一。

### 2. 3 个持续运行的工程实践

#### 1. 实时成本看板（每小时刷新）

每小时从模型网关拉数据。**预算 ≥ 80% 自动降级到 Brain 2**，不拒绝服务。

#### 2. 飞书卡片化汇报

不允许"在终端 print 一行"算汇报。所有 Agent 输出走飞书卡片，**3 秒看完 + 自动入图谱**。

#### 3. 自动化省钱：3 个开关

- **预算降级**（预算 ≥ 80%）
- **任务缓存**（同 task hash 出现 3+ 次）
- **夜间静默**（22:00-08:00 Brain 4 → Brain 2）

### 3. 持续发布流水线

参见上方 ASCII 流程。**关键数字**：**PR → staging 平均 12 分钟**，人类 review 抽样 20%。

### 4. 1 次事故的真实复盘（2026-05-19 · P1 · 92 分钟恢复）

- **04:18 止血** —— 监控告警是命门
- **17 分钟回滚** —— 7×24 不只是"开着"
- **30 秒检索相似事故** —— 知识图谱的价值
- **文档化必须** —— 不写进图谱还会再犯

### 5. 4 个卫生指标

每天 9 点自动跑：

1. 昨日 cost / 预算 ≤ 80%
2. 昨日 PR 失败率 ≤ 10%
3. 知识图谱错误率 ≤ 8%
4. 4 脑可用性 ≥ 99%

> **这是 Agent Team 的"血压"**——任一长期异常 = 系统性问题。

### 6. 给同行的 3 条建议

1. **别从最强模型开始** —— 从调度器 + 快脑开始，70% 任务不需要最强
2. **成本看板是实时控制** —— 超预算自动降级，不是发通知
3. **汇报工程化** —— 飞书卡片模板化，Agent 自己生成

---

## English Version

### 1. Cost structure (M14)

| Category | Monthly | Share |
|----------|---------|-------|
| Model API | ¥4,180 | 66% |
| Servers | ¥1,520 | 24% |
| Storage / monitoring | ¥420 | 7% |
| Other | ¥180 | 3% |
| **Total** | **¥6,300** | **100%** |

> **62% of requests go to free or low-cost models** — one of the headline gains of four-brain scheduling.

### 2. Three practices that keep the team running

#### 1. Real-time cost dashboard (refreshed hourly)

Pulls data from the model gateway. **Budget ≥ 80% auto-downgrades to Brain 2**, never just refuses service.

#### 2. Feishu card reporting

"Print a line in a terminal" is not a report. Every agent output is a Feishu card: **3 seconds to scan, auto-fed to the knowledge graph**.

#### 3. Three cost-saver switches

- **Budget downgrade** (budget ≥ 80%)
- **Task cache** (same task hash ≥ 3 times)
- **Night quiet** (22:00-08:00: Brain 4 → Brain 2)

### 3. Continuous delivery pipeline

See the ASCII flow above. **Headline number**: **PR → staging averages 12 minutes**; humans sample-review 20% of PRs.

### 4. One real incident postmortem (2026-05-19 · P1 · 92-min recovery)

- **T+4 min detection** — alerts are the lifeline
- **17 min to rollback** — 7×24 means *being there*, not just being on
- **30s to surface similar incidents** — the knowledge graph's payoff
- **Documentation is mandatory** — un-recorded incidents repeat

### 5. Four health metrics

Run every morning at 9:

1. Yesterday cost / budget ≤ 80%
2. Yesterday PR failure rate ≤ 10%
3. Knowledge-graph error rate ≤ 8%
4. Four-brain availability ≥ 99%

> **These are the Agent Team's "blood pressure."** Any sustained anomaly = a systemic problem.

### 6. Three tips for peers

1. **Don't start with the strongest model** — start with a scheduler + fast brain. 70% of tasks don't need the strongest.
2. **Cost dashboards are real-time control** — auto-downgrade on overrun, not just notify.
3. **Engineer your reporting** — Feishu card templates; the agent drafts the report, not a human.

---

## Appendix: Tools & Links

- [Day 01 — Why an Agent Team](./day-01-why-agent-team.md)
- [Day 02 — Four-Brain Architecture](./day-02-four-brain.md)
- [Day 03 — 27+ Apps, One Brain](./day-03-27-apps-one-brain.md)
- [Day 04 — Knowledge Graph as Memory](./day-04-knowledge-graph.md)
- [Reference: cost-watch service](https://github.com/mindapex-os/agent-team-journal/tree/main/references/cost-watch)
- [Reference: feishu card template](https://github.com/mindapex-os/agent-team-journal/tree/main/references/feishu-card)
- [Discussion / Issues](https://github.com/mindapex-os/agent-team-journal/issues)

> **License**: MIT · **Last updated**: 2026-06-07
