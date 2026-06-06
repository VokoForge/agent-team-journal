# Day 04 — Knowledge Graph as the Agent's Long-Term Memory

> **Agent Team Journal · Day 04 of ∞** · 2026-06-07 · 阅读约 8 分钟
>
> **Bilingual**: [中文](#中文版) · [English](#english-version)
>
> ![hero](assets/04-hero.svg)

---

## TL;DR

上下文窗口是**短期记忆**——再多 token 也不够。27+ App 共享的"长期记忆"怎么建？
**答案不是更多的 token，而是结构化知识图谱**——实体-关系-事件 + RBAC + 审计 + 审批。

## 为什么 LLM 上下文不够

| 场景 | 上下文 token | 实际可用 | 症状 |
|------|--------------|----------|------|
| 写一个 PR | ~30k | ~12k | 漏掉 3 个月前的设计决策 |
| 复盘事故 | ~80k | ~32k | 把"我以为"当事实 |
| 跨 5 个仓库重构 | ~200k | ~80k | 每个仓库只看到一半 |
| 季度规划 | ~500k+ | ~200k | **直接超限** |

> **关键反直觉**：**上下文变长反而准确率下降**——LLM 容易"记得越近越清楚、越远越糊"，并在模糊处**自信地编造**。

## 知识图谱：实体-关系-事件 三元组

我们用一个简单的三元组存所有"长期记忆"：

```
(Entity)-[RELATION]->(Entity)
(Entity)-[EVENT]->(Timestamp)
(Agent)-[ACCESSED]->(Entity, with_scope=...)
```

### 实体类型（脱敏）

| 类型 | 例子 | 字段 |
|------|------|------|
| `Person` | CEO / 研发 / 用户 | name, role, scopes |
| `Project` | hermes / OmniMind / 内部工具 | repo_url, status, owner |
| `Decision` | "四脑调度选 Brain 2" | timestamp, decided_by, evidence |
| `Incident` | 2026-05-19 回滚事故 | severity, root_cause, fix_pr |
| `Run` | 一次 Agent 执行 | brain, app, cost, quality_score |
| `Artifact` | 文档 / PR / 设计图 | url, content_hash |

### 一个真实事件的样子

```json
{
  "event_id": "evt-2026-05-19-001",
  "timestamp": "2026-05-19T03:14:00Z",
  "type": "incident",
  "actor": {"type": "agent", "id": "rex-01"},
  "subject": {
    "type": "incident",
    "id": "inc-2026-05-19",
    "severity": "P1"
  },
  "facts": [
    {"key": "service", "value": "hermes-gateway"},
    {"key": "root_cause", "value": "missing healthcheck"},
    {"key": "duration_min", "value": 92},
    {"key": "fix_pr", "value": "hermes#482"},
    {"key": "postmortem", "value": "wiki://inc-2026-05-19"}
  ],
  "relations": [
    {"type": "caused_by", "target": "dec-2026-04-12-skip-healthcheck"},
    {"type": "fixed_by", "target": "pr-hermes-482"},
    {"type": "documented_in", "target": "wiki-node:FsRpw2Wsvif..."}
  ]
}
```

> **每个事件都是机器可读的、机器可链接的、人类可 review 的**。

![知识图谱实体关系](assets/04-graph.svg)

## 4 个核心查询模式

### 1. 时间线：拉一个项目的所有重大事件

```python
timeline = graph.query("""
MATCH (e:Event {project: 'hermes'})
WHERE e.timestamp > datetime('2026-01-01')
RETURN e.timestamp, e.type, e.severity, e.actor
ORDER BY e.timestamp DESC
LIMIT 50
""")
```

### 2. 因果链：这次事故是怎么来的

```python
causal_chain = graph.query("""
MATCH path = (root:Decision)-[:CAUSED*]->(inc:Incident)
WHERE inc.id = 'inc-2026-05-19'
RETURN path
""")
```

### 3. 经验：上次类似问题怎么解决的

```python
similar = graph.query("""
MATCH (i1:Incident {type: 'gateway-down'})
MATCH (i2:Incident {type: 'gateway-down'})
WHERE i1.id <> i2.id
  AND i1.fix_strategy = i2.fix_strategy
RETURN i1, i2, i1.fix_strategy
""")
```

### 4. 责任：这个决策谁拍板的

```python
accountability = graph.query("""
MATCH (d:Decision)-[:DECIDED_BY]->(p:Person)
WHERE d.id = $decision_id
RETURN d, p, d.evidence_links
""")
```

## 治理：RBAC + 审计 + 审批

知识图谱如果没治理，**就是给 Agent 配了一个"胡说的记忆库"**。

| 维度 | 设计 |
|------|------|
| **RBAC** | 每个实体有 scope，Agent 只能读自己 scope 内的实体 |
| **审计** | 所有 write 都进 audit log，不可删除，只能追加 |
| **审批** | "P0 实体"（决策、事故、架构变更）写入需要人类审批 |
| **证据** | 每个断言（assertion）必须挂 ≥ 1 个 evidence（链接、文件、PR） |
| **衰减** | 超过 180 天没被引用的实体标记 `stale`，降级到冷存储 |
| **冲突** | 两个事件对同一事实给出不同值时，**拒绝写入**并人工仲裁 |

> **没有证据的实体，不进图谱。** 这是图谱的"卫生底线"。

## 一个反例：没治理的图谱会怎样

| 月份 | 实体数 | 错误率 | 备注 |
|------|--------|--------|------|
| M01 | 200 | 8% | 还能接受 |
| M03 | 2,000 | 22% | Agent 引用了"过期决策" |
| M06 | 12,000 | 41% | **图谱变成噪音**——回滚 70% 实体 |
| M07+ | 8,000 | 6% | **加了 RBAC + 证据链**之后 |

> **教训**：**没有治理的图谱比没有图谱更危险**。先定 RBAC + 审计 + 证据再开放写入。

## 长期记忆 ≠ 上下文

| 维度 | 上下文 (短期) | 知识图谱 (长期) |
|------|---------------|-----------------|
| 容量 | 8k-200k token | 无限（图算法） |
| 检索 | 全量 + 滑动窗口 | **图查询（毫秒）** |
| 衰减 | 越远越糊 | **显式声明 stale** |
| 准确率 | 长任务 50%↓ | 有证据链 95%+ |
| 写入 | 一次性 | 持续 + 审计 |
| 治理 | 无 | RBAC + 审批 + 审计 |

![长期记忆 vs 短期记忆](assets/04-memory-layers.svg)

## 公开 / 闭源分界

| 公开的 | 不公开的 |
|--------|----------|
| 三元组 schema | 实体实例 |
| 4 个查询模式 | 内部数据 |
| 治理原则 | 审批工作流 |
| 增长曲线 | 内部事故、决策 |

## 下一篇预告

> **Day 05 — Daily Ops & Cost: 让 Agent Team 持续运行**
>
> 7 台常驻 Agent + 380 PR/月 = 多大的月成本？怎么控制？怎么不崩？
> 答案不在省钱，在"自动化省钱 + 飞书卡片化汇报"。

---

## 中文版

### 1. 为什么 LLM 上下文不够

> **关键反直觉**：**上下文变长反而准确率下降**——LLM 容易"记得越近越清楚、越远越糊"，并在模糊处**自信地编造**。

| 场景 | token | 实际可用 | 症状 |
|------|-------|----------|------|
| 写 PR | 30k | 12k | 漏 3 个月前的设计决策 |
| 复盘事故 | 80k | 32k | 把"我以为"当事实 |
| 跨 5 仓重构 | 200k | 80k | 每个仓只看到一半 |
| 季度规划 | 500k+ | 200k | **直接超限** |

### 2. 三元组：实体-关系-事件

参见上方英文版核心示例。**每个事件 = 机器可读 + 机器可链接 + 人类可 review**。

### 3. 4 个核心查询

1. **时间线**——拉一个项目的所有重大事件
2. **因果链**——这次事故是怎么来的
3. **经验**——上次类似问题怎么解决的
4. **责任**——这个决策谁拍板的

### 4. 治理：5 个不能省

1. **RBAC** —— Agent 只能读自己 scope 内的实体
2. **审计** —— 不可删除、只能追加
3. **审批** —— P0 实体写入需要人类审批
4. **证据** —— 每个断言挂 ≥ 1 个 evidence
5. **衰减** —— 180 天没被引用 → 冷存储

> **没有证据的实体，不进图谱。** 这是卫生底线。

### 5. 血泪教训

**M06 图谱膨胀到 12k 实体、错误率 41%**。回滚 70%，加治理后 M07+ 错误率降到 6%。**没有治理的图谱比没有图谱更危险**。

### 6. 长期记忆 ≠ 上下文

参见上方对比表。**核心理念**：**用图查询代替滑动窗口**。

---

## English Version

### 1. Why LLM context is not enough

> **Counter-intuitive**: longer context actually *lowers* accuracy — LLMs remember near things more clearly, far things more vaguely, and confidently confabulate in between.

| Scenario | Tokens | Usable | Symptom |
|----------|--------|--------|---------|
| PR | 30K | 12K | misses a design decision from 3 months ago |
| Postmortem | 80K | 32K | treats "I assumed" as fact |
| Cross-repo refactor | 200K | 80K | only half of each repo visible |
| Quarterly plan | 500K+ | 200K | **exceeds limit** |

### 2. The triple: entity–relation–event

See the JSON above. **Every event = machine-readable + machine-linkable + human-reviewable.**

### 3. Four core queries

1. **Timeline** — all major events for a project
2. **Causal chain** — how this incident came to be
3. **Lessons** — how a similar issue was solved last time
4. **Accountability** — who decided this

### 4. Governance: 5 non-negotiables

1. **RBAC** — agents read only their scope
2. **Audit** — append-only, no delete
3. **Approval** — P0 entities require human approval
4. **Evidence** — every assertion links ≥ 1 evidence
5. **Decay** — 180 days unused → cold storage

> **No evidence, no entry.** This is the hygiene floor.

### 5. A painful lesson

**M06 we had 12K entities, 41% error rate.** Rolled back 70%, added governance, **M07+ error rate dropped to 6%**. **A graph without governance is worse than no graph.**

### 6. Long-term memory ≠ context

See the table above. **Core idea**: **graph queries replace sliding windows**.

---

## Appendix: Tools & Links

- [Day 03 — 27+ Apps, One Brain](./day-03-27-apps-one-brain.md)
- [Day 05 — Daily Ops & Cost](./day-05-daily-ops-cost.md)
- [Reference: knowledge graph schema](https://github.com/mindapex-os/agent-team-journal/tree/main/references/kg-schema)
- [Discussion / Issues](https://github.com/mindapex-os/agent-team-journal/issues)

> **License**: MIT · **Last updated**: 2026-06-07
