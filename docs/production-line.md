# Production Line · 持续生产线

> 怎么让 Rex 每天稳定产 1 篇、并通过 5 条 checklist 校验、再开 PR？

## 4 步流水线

```
┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│  Step 1     │   │  Step 2     │   │  Step 3     │   │  Step 4     │
│  拉素材     │ → │  起草+配图  │ → │  5条check   │ → │  开PR       │
│             │   │             │   │             │   │             │
│ • 飞书 Wiki │   │ • Brain 2   │   │ • lint      │   │ • gh pr     │
│ • 内部代码  │   │ • 模板渲染  │   │ • 脱敏检查  │   │ • @人类     │
│ • 踩坑log   │   │ • SVG 引用  │   │ • 字数检查  │   │             │
└─────────────┘   └─────────────┘   └─────────────┘   └─────────────┘
```

## Step 1: 拉素材

每天 UTC 02:00 触发，从以下源拉取"已脱敏"素材：

```yaml
sources:
  - name: feishu-wiki
    type: docx
    scope: "[已脱敏]方法论/*"
    filter: 公开 OK 的标签
  - name: 内部踩坑 log
    type: jsonl
    path: ~/.opencode/logs/pitfalls.jsonl
    filter: severity >= 3 (高严重度)
  - name: 已发布 PR 的反思
    type: git
    range: last 7 days
    filter: self-reflection comments
```

## Step 2: 起草 + 配图

```bash
scripts/rex_daily_post.sh --day=NN --topic="..."
```

- 读取 `references/templates/day-NN.md.tmpl`
- 调用 Brain 2 生成中英双版初稿
- 配图：引用 `assets/NN-*.svg` 已有图；新图用 Inkscape / 手工 SVG
- 输出：`posts/day-NN-主题.md`（草稿）

## Step 3: 5 条 checklist 自动校验

```bash
scripts/rex_review.sh posts/day-NN-主题.md
```

5 条规则：

1. **中英对照** — 上下两版是否都存在且都 ≥ 600 字
2. **脱敏** — 扫描敏感词（公司组织名 / 网关工具名 / 内部人名 / token 前缀等）
3. **代码片段** — 是否用通用示例（不含项目名 / 业务逻辑）
4. **图** — 是否全部 SVG（无 PNG / 外部链接）
5. **字数** — 总字数 600-1500

通过 → 允许开 PR；不通过 → 阻塞 + 列出哪条不过。

## Step 4: 开 PR

```bash
scripts/rex_publish.sh posts/day-NN-主题.md
```

- git commit: `post: day-NN 主题`
- branch: `post/day-NN-主题`
- gh pr create:
  - title: `Day NN: 中文标题`
  - body: 含 5 条 checklist 自查 + 关联素材
  - reviewer: 自动选 20% 抽样 reviewer（按风险分）

## 调度

- **频率**：每天 UTC 02:00
- **并发**：1（避免多篇同时冲突）
- **超时**：30 分钟
- **失败重试**：1 次（24h 后）
- **失败升级**：1 周连续失败 → @CEO

## 监控指标

每天 9:00（北京时间）自动跑：

| 指标 | 阈值 | 失败动作 |
|------|------|----------|
| 昨日发布数 | ≥ 1 | 0 → 飞书告警 |
| 5 条 checklist 通过率 | 100% | 不通过 → 拒收 |
| 人类 review 周期 | ≤ 24h | 超 → 重新指派 |
| 文章 star 数 | 趋势向上 | 降 → 反思选题 |

## 安全边界

- Rex 只能推送到 `posts/` 和 `assets/` 两个目录
- Rex 不会修改 `docs/`、`scripts/`、`.github/workflows/`
- Rex 不会触碰任何 secret / token
- 任何对 `.github/workflows/` 的修改都需要人类 review
