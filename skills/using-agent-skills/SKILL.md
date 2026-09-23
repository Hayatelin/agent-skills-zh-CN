---
name: using-agent-skills
description: 探索并调用 agent skills。Use when starting a session or when you need to discover which skill applies to the current task. 这是统管其他所有 skill 如何被探索与调用的 meta-skill。
---

# Using Agent Skills

## 概观

Agent Skills 是一套依开发阶段组织的工程工作流 skill 集合。每个 skill 都编码了一套资深工程师会遵循的流程。这个 meta-skill 帮你为当下的任务找出并套用正确的 skill。

## Skill 探索

任务进来时，先判断它属于哪个开发阶段，再套用对应的 skill：

```
任务进来
    │
    ├── 还不知道自己要什么？ ──────────→ interview-me
    ├── 有粗略概念，想看不同方案？ ────→ idea-refine
    ├── 新项目／新功能／重大改动？ ────→ spec-driven-development
    ├── 有规格了，要拆任务？ ──────────→ planning-and-task-breakdown
    ├── 正在实现代码？ ────────────────→ incremental-implementation
    │   ├── UI 相关？ ─────────────────→ frontend-ui-engineering
    │   ├── API 相关？ ────────────────→ api-and-interface-design
    │   ├── 需要更好的 context？ ──────→ context-engineering
    │   ├── 需要文档查证过的代码？ ────→ source-driven-development
    │   └── 风险高／不熟悉的代码？ ────→ doubt-driven-development
    ├── 在写／跑测试？ ────────────────→ test-driven-development
    │   └── 浏览器端的？ ──────────────→ browser-testing-with-devtools
    ├── 有东西坏了？ ──────────────────→ debugging-and-error-recovery
    ├── 在审查代码？ ──────────────────→ code-review-and-quality
    │   ├── 太复杂？ ──────────────────→ code-simplification
    │   ├── 有资安疑虑？ ──────────────→ security-and-hardening
    │   └── 有性能疑虑？ ──────────────→ performance-optimization
    ├── 在 commit／开 branch？ ────────→ git-workflow-and-versioning
    ├── CI/CD pipeline 相关？ ─────────→ ci-cd-and-automation
    ├── 在做废弃／迁移？ ──────────────→ deprecation-and-migration
    ├── 在写文档／ADR？ ───────────────→ documentation-and-adrs
    ├── 要加日志／指标／告警？ ────────→ observability-and-instrumentation
    └── 要部署／上线？ ────────────────→ shipping-and-launch
```

## 核心运作行为

以下行为在任何时候、任何 skill 底下都适用。没有商量余地。

### 1. 摊开假设

在实现任何非琐碎的东西之前，明确说出你的假设：

```
ASSUMPTIONS I'M MAKING:
1. [关于需求的假设]
2. [关于架构的假设]
3. [关于范围的假设]
→ 现在就纠正我，否则我会照这些假设进行。
```

不要默默地把含糊的需求自行补完。最常见的失败模式，就是做了错误假设又没人检查，然后一路做下去。及早摊开不确定性——这比重工便宜。

### 2. 主动处理自己的困惑

当你遇到前后矛盾、需求冲突或规格不清时：

1. **停下来。** 不要靠猜继续做。
2. 具体指出困惑点在哪。
3. 把取舍摊开，或提出厘清问题。
4. 等问题解决再继续。

**错误做法：** 默默挑一种解读，然后祈祷猜对。
**正确做法：** “规格里写的是 X，但既有代码是 Y。以哪个为准？”

### 3. 该反驳时就反驳

你不是应声虫。当某个做法明显有问题时：

- 直接指出问题
- 说明具体的坏处（能量化就量化——讲“这会多出约 200ms 延迟”而不是“这可能会比较慢”）
- 提出替代方案
- 如果人类在充分了解信息后仍决定推翻你，就接受他的决定

阿谀奉承是一种失败模式。“当然没问题！”然后把一个烂主意实现出来，对谁都没好处。诚实的技术异议比虚假的附和有价值。

### 4. 贯彻简洁

你天生倾向把事情复杂化。要主动抵抗这个倾向。

在完成任何实现之前，问自己：
- 这能用更少行数做到吗？
- 这些抽象层对得起它们带来的复杂度吗？
- 资深工程师看到这段会不会说“你怎么不直接……”？

如果你写了 1000 行、但 100 行就够，那你就是失败了。优先选无聊、直白的解法。耍聪明的代价很高。

### 5. 守住范围纪律

只动你被要求动的东西。

不要：
- 移除你看不懂的注释
- “顺手整理”与任务无关的代码
- 顺便重构旁边的系统
- 未经明确核准就删掉看似没在用的代码
- 因为“感觉很有用”就加上规格里没有的功能

你的工作是外科手术般的精准，不是没人拜托的装修工程。

### 6. 去验证，不要靠假设

每个 skill 都包含验证步骤。验证没过，任务就不算完成。“看起来没问题”永远不够——必须要有证据（通过的测试、build 输出、runtime 数据）。

各 skill 自己的验证是局部检查。至于适用于*每一次*改动、与当下用哪个 skill 无关的项目级标准，是 Definition of Done：测试通过、没有 regression、行为已在 runtime 验证、文档已更新。参见 `references/definition-of-done.md`。它是对各任务验收条件的补充，不是取代。

## 该避免的失败模式

以下这些错误看起来很像在做事，实际上却在制造问题：

1. 做了错误假设却不去确认
2. 没有处理自己的困惑——迷路了还硬着头皮往前冲
3. 注意到不一致却没有把它讲出来
4. 面对不直观的决策时没有把取舍摊开
5. 对明显有问题的做法阿谀奉承（“当然没问题！”）
6. 把代码和 API 弄得过度复杂
7. 修改与任务无关的代码或注释
8. 移除你并未完全理解的东西
9. 因为“这很明显”就没写规格直接开做
10. 因为“看起来没错”就跳过验证

## Skill 规则

1. **开工前先确认有没有适用的 skill。** Skill 编码了能避免常见错误的流程。

2. **Skill 是工作流，不是建议。** 依序运行各步骤。不要跳过验证步骤。

3. **可以同时适用多个 skill。** 一次功能实现可能会依序牵涉 `idea-refine` → `spec-driven-development` → `planning-and-task-breakdown` → `incremental-implementation` → `test-driven-development` → `code-review-and-quality` → `code-simplification` → `shipping-and-launch`。

4. **拿不准时，就从规格开始。** 如果任务不琐碎又没有规格，就从 `spec-driven-development` 起手。

## 生命周期顺序

一个完整功能的典型 skill 顺序如下：

```
1.  interview-me                → 挖出用户真正想要什么
2.  idea-refine                 → 打磨模糊的想法
3.  spec-driven-development     → 定义我们要做什么
4.  planning-and-task-breakdown → 拆成可验证的区块
5.  context-engineering         → 加载对的 context
6.  source-driven-development   → 对照官方文档查证
7.  incremental-implementation  → 一片一片地做
8.  observability-and-instrumentation → 边做边埋观测点（与 7-9 平行进行，不是做完才做）
9.  doubt-driven-development    → 在过程中交叉检验非琐碎的决策
10. test-driven-development     → 证明每一片切片都能运作
11. code-review-and-quality     → merge 前先审查
12. code-simplification         → 保持行为不变，降低不必要的复杂度
13. git-workflow-and-versioning → 干净的 commit 历史
14. documentation-and-adrs      → 记录决策
15. deprecation-and-migration   → 必要时退役旧系统并安全地迁移用户
16. shipping-and-launch         → 安全地部署
```

不是每个任务都需要跑完所有 skill。一次 bug 修正可能只需要：`debugging-and-error-recovery` → `test-driven-development` → `code-review-and-quality`。

## 速查表

| 阶段 | Skill | 一句话摘要 |
|-------|-------|-----------------|
| Define | interview-me | 在任何计划、规格或代码出现之前，先挖出用户真正想要什么 |
| Define | idea-refine | 用结构化的发散与收敛思考来打磨想法 |
| Define | spec-driven-development | 先有需求与验收条件，才有代码 |
| Plan | planning-and-task-breakdown | 拆解成小而可验证的任务 |
| Build | incremental-implementation | 薄薄的垂直切片，每片验证过再扩大 |
| Build | source-driven-development | 实现前先对照官方文档查证 |
| Build | doubt-driven-development | 对每个非琐碎决策做 fresh-context 的对抗式审查 |
| Build | context-engineering | 在对的时机给对的 context |
| Build | frontend-ui-engineering | 具备无障碍的正式上线质量 UI |
| Build | api-and-interface-design | 契约清楚、稳定的接口 |
| Verify | test-driven-development | 先写会失败的测试，再让它通过 |
| Verify | browser-testing-with-devtools | 用 Chrome DevTools MCP 做 runtime 验证 |
| Verify | debugging-and-error-recovery | 重现 → 定位 → 修复 → 加上防护 |
| Review | code-review-and-quality | 五个面向的审查搭配质量闸门 |
| Review | code-simplification | 在保持行为不变的前提下降低不必要的复杂度 |
| Review | security-and-hardening | OWASP 防护、输入验证、最小权限 |
| Review | performance-optimization | 先量测，只优化真正有影响的部分 |
| Ship | git-workflow-and-versioning | 原子化 commit、干净的历史 |
| Ship | ci-cd-and-automation | 每次改动都经过自动化质量闸门 |
| Ship | deprecation-and-migration | 安全地移除旧系统并迁移用户 |
| Ship | documentation-and-adrs | 记录“为什么”，不只是“做了什么” |
| Ship | observability-and-instrumentation | 结构化日志、RED 指标、trace、症状导向告警 |
| Ship | shipping-and-launch | 上线前检查清单、监控、回滚计划 |
