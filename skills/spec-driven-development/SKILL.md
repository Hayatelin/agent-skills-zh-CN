---
name: spec-driven-development
description: 先写规格再写程序。Use when starting a new project, feature, or significant change and no specification exists yet. Use when requirements are unclear, ambiguous, or only exist as a vague idea.
---

# Spec-Driven Development

## 概观

在写任何代码之前，先写一份结构化的规格。规格是你与人类工程师之间共享的唯一真实来源（source of truth）——它定义了我们要做什么、为什么要做，以及怎样才算做完。没有规格就写程序，等于在猜。

## 使用时机

- 开始一个新项目或新功能
- 需求含糊或不完整
- 这次改动会动到多个文件或模块
- 你正要做出一个架构决策
- 这个任务实现起来会超过 30 分钟

**不该用的时机：** 单行修正、错字订正，或需求本身毫无歧义且自成一体的改动。

## 带闸门的工作流

Spec-driven development 有四个阶段。目前阶段没通过验证前，不要推进到下一阶段。

```
SPECIFY ──→ PLAN ──→ TASKS ──→ IMPLEMENT
   │          │        │          │
   ▼          ▼        ▼          ▼
 Human      Human    Human      Human
 reviews    reviews  reviews    reviews
```

### 阶段 1：Specify（订规格）

从高层次的愿景开始。持续向人类提出厘清问题，直到需求具体为止。

**立刻摊开你的假设。** 在写任何规格内容之前，先列出你正在假设什么：

```
ASSUMPTIONS I'M MAKING:
1. 这是一个 web 应用程序（不是原生移动 app）
2. 身分验证使用 session-based cookies（不是 JWT）
3. 数据库是 PostgreSQL（根据既有的 Prisma schema 推断）
4. 只支持现代浏览器（不含 IE11）
→ 现在就纠正我，否则我会照这些假设进行。
```

不要默默地把含糊的需求自行补完。规格存在的全部目的，就是在代码写下去*之前*把误解摊开来——而假设正是最危险的一种误解。

**规格文档要涵盖以下六大内核区块：**

1. **目标（Objective）** —— 我们在做什么、为什么做？用户是谁？成功长什么样子？

2. **指令（Commands）** —— 完整可运行的指令连同 flag，不是只写工具名称。
   ```
   Build: npm run build
   Test: npm test -- --coverage
   Lint: npm run lint --fix
   Dev: npm run dev
   ```

3. **项目结构（Project Structure）** —— 源代码放哪、测试放哪、文档放哪。
   ```
   src/           → 应用程序源代码
   src/components → React 组件
   src/lib        → 共用工具函数
   tests/         → 单元测试与集成测试
   e2e/           → 端对端测试
   docs/          → 文档
   ```

4. **程序风格（Code Style）** —— 一段真实的代码片段展示你的风格，胜过三段文本描述。要包含命名惯例、格式规则，以及良好输出的范例。

5. **测试策略（Testing Strategy）** —— 用什么框架、测试放在哪、覆盖率期望、哪一层测试负责哪类问题。

6. **边界（Boundaries）** —— 三层制：
   - **一律照做：** commit 前跑测试、遵循命名惯例、验证输入
   - **先问再做：** 数据库 schema 变更、添加依赖包、修改 CI 设置
   - **绝不能做：** commit 机密信息、修改 vendor 目录、未经核准就移除失败的测试

**规格模板：**

```markdown
# Spec: [Project/Feature Name]

## Objective
[我们要做什么、为什么做。用户故事或验收条件。]

## Tech Stack
[框架、语言、关键依赖包与版本]

## Commands
[Build、test、lint、dev —— 完整指令]

## Project Structure
[目录结构与说明]

## Code Style
[范例片段 + 关键惯例]

## Testing Strategy
[框架、测试位置、覆盖率要求、测试层级]

## Boundaries
- Always: [...]
- Ask first: [...]
- Never: [...]

## Success Criteria
[怎样才算做完 —— 具体、可测试的条件]

## Open Questions
[任何尚未解决、需要人类拍板的事项]
```

**把指示重新表述成成功条件。** 收到含糊的需求时，把它翻译成具体条件：

```
REQUIREMENT：“把 dashboard 变快一点”

REFRAMED SUCCESS CRITERIA:
- 4G 连接下 dashboard 的 LCP < 2.5s
- 初始数据加载在 500ms 内完成
- 加载过程没有版面位移（CLS < 0.1）
→ 这些是正确的目标吗？
```

这样你才能朝着明确目标反复迭代、重试、解决问题，而不是在猜“更快”到底是什么意思。

### 阶段 2：Plan（规划）

拿着通过验证的规格，产出一份技术实现计划：

1. 找出主要组件以及它们之间的依赖关系
2. 决定实现顺序（什么必须先做出来）
3. 记下风险与缓解策略
4. 分辨哪些可以平行进行、哪些必须依序处理
5. 定义各阶段之间的验证检查点

> 上述步骤背后的依赖图绘制与垂直切片手法，请遵循 `planning-and-task-breakdown`，那份才是正式来源。上面的条列只是轻量摘要；两者若有出入，以 `planning-and-task-breakdown` 为准。
>
> **输出惯例：** 依照 `/plan` 指令的惯例，把计划存到 `tasks/plan.md`、任务清单存到 `tasks/todo.md`。若 `tasks/` 不存在就创建它。下游指令（`/build` 等）预期会用到这些路径。

计划必须是可审查的：人类读完后能够说“对，方向没错”或“不对，把 X 改掉”。

### 阶段 3：Tasks（拆任务）

把计划拆成离散、可实现的任务：

- 每个任务应能在一次专注的 session 内完成
- 每个任务都有明确的验收条件
- 每个任务都包含一个验证步骤（测试、build、人工检查）
- 任务依依赖关系排序，不是依主观认定的重要性
- 任何任务都不该需要改动超过约 5 个文件

> 完整的任务规模拿捏与依赖排序手法请遵循 `planning-and-task-breakdown`，那份才是正式来源。下面的模板只是轻量的内嵌版本；两者若有出入，以 `planning-and-task-breakdown` 为准。

**任务模板：**
```markdown
- [ ] Task: [描述]
  - Acceptance: [完成时必须成立的条件]
  - Verify: [如何确认 —— 测试指令、build、人工检查]
  - Files: [会动到哪些文件]
```

### 阶段 4：Implement（实现）

一次运行一个任务，遵循 `skills/incremental-implementation/SKILL.md`（`incremental-implementation`）与 `skills/test-driven-development/SKILL.md`（`test-driven-development`）。用 `skills/context-engineering/SKILL.md`（`context-engineering`）在每个步骤加载对的规格章节与源代码文件，而不是把整份规格灌进 agent。

## 让规格保持活着

规格是活文档，不是一次性的产出物：

- **决策改变时就更新** —— 如果你发现数据模型需要调整，先更新规格，再实现。
- **范围改变时就更新** —— 添加或砍掉的功能都要反映到规格里。
- **把规格 commit 进去** —— 规格应该和代码一起进版本控制。
- **在 PR 里引用规格** —— 每个 PR 都连回它所实现的那个规格章节。

## 常见的自我合理化

| 自我合理化 | 现实 |
|---|---|
| “这很简单，不需要规格” | 简单任务不需要*长*规格，但仍然需要验收条件。两行的规格也是规格。 |
| “我写完程序再补规格” | 那叫文档，不叫规格。规格的价值在于强迫你在写程序*之前*就想清楚。 |
| “写规格会拖慢进度” | 花 15 分钟写规格，可以省下好几小时的重工。花 15 分钟走瀑布式，胜过花 15 小时调试。 |
| “反正需求本来就会变” | 所以规格才是活文档。过时的规格仍然胜过没有规格。 |
| “用户知道自己要什么” | 就算是讲得很清楚的需求，也藏着隐含假设。规格的作用就是把这些假设摊开。 |

## 危险信号

- 没有任何书面需求就开始写程序
- 在厘清“做完”的定义之前就问“我可以直接开始做了吗？”
- 实现任何规格或任务清单里都没提到的功能
- 做出架构决策却没有留下文档
- 因为“要做什么很明显”而跳过规格

## 验证

进入实现阶段之前，确认：

- [ ] 规格涵盖了全部六大内核区块
- [ ] 人类已经审查并核准规格
- [ ] 成功条件具体且可测试
- [ ] 边界（一律照做／先问再做／绝不能做）已定义
- [ ] 规格已存成 repo 里的文件
