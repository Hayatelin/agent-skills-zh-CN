---
name: code-review-and-quality
description: 运行多面向的 code review。Use before merging any change. Use when reviewing code written by yourself, another agent, or a human. Use when you need to assess code quality across multiple dimensions before it enters the main branch.
---

# Code Review and Quality

## 概观

带有质量关卡的多维度 code review。每一次变更在 merge 前都要经过 review——没有例外。review 涵盖五个面向：正确性、可读性、架构、安全性、性能。

**核准标准：** 只要一次变更确实改善了整体代码健康度，就该核准，即使它不完美。完美的代码并不存在——目标是持续改善。不要只因为“不是你会写的写法”就挡下变更。只要它让 codebase 变好、也遵循项目惯例，就核准。

## 使用时机

- merge 任何 PR 或变更之前
- 完成一个功能实现之后
- 另一个 agent 或模型产出了你需要评估的代码时
- 重构既有代码时
- 修完任何 bug 之后（同时 review 修正本身与 regression 测试）

## 五面向 review

每次 review 都要从以下维度评估代码：

### 1. 正确性

代码真的做到它宣称要做的事吗？

- 是否符合规格或任务需求？
- 边界情况是否处理了（null、空值、边界值）？
- 错误路径是否处理了（不只有 happy path）？
- 是否通过所有测试？这些测试真的在测对的东西吗？
- 有没有 off-by-one 错误、race condition 或状态不一致？

### 2. 可读性与简洁性

另一位工程师（或 agent）不靠作者解释，能看懂这段代码吗？

- 命名是否具描述性、且与项目惯例一致？（不要出现没有 context 的 `temp`、`data`、`result`）
- 控制流程是否直观（避免嵌套三元运算、深层 callback）？
- 代码组织是否合乎逻辑（相关代码集中、模块界线清楚）？
- 有没有该被简化的“炫技”写法？
- **这件事能不能用更少的行数做完？** （100 行就够却写了 1000 行，就是失败）
- **抽象层有没有值回它带来的复杂度？** （在第三个使用情境出现前不要急着泛化）
- 注释能不能帮忙厘清不明显的意图？（但不要替显而易见的代码写注释。）
- 有没有残留的死码：无作用的变量（`_unused`）、向后兼容的 shim，或 `// removed` 注释？
- **是不是把一个新的条件判断硬接在不相干的流程上？** 这是设计上的异味，不是小毛病——把逻辑推进它自己的 helper、state 或 policy，不要去缠绕既有路径。
- **有没有针对同一种形状重复出现的条件判断？** 那代表缺了一个模型或 dispatcher。“暂时性”的分支通常会变成永久的债。

### 3. 架构

这次变更符合系统的设计吗？

- 它遵循既有模式，还是引入了新模式？如果是新的，理由充分吗？
- 是否维持干净的模块界线？
- 有没有应该共用却重复的代码？
- 依赖方向是否正确（没有循环依赖）？
- 抽象层级是否恰当（没有过度设计、也没有过度耦合）？
- **这次重构是降低了复杂度，还是只是把它搬了个位置？** 数一数读者要同时记住几个概念才能看懂这次变更。如果“更干净”的版本让这个数字没变，那它就不算更干净——比起把同样的逻辑重新集中起来，优先选择能让整条分支、整个模式或整层直接消失的重组方式。删掉一个抽象，胜过把它擦得更亮。
- **有没有把特定功能的逻辑漏进共用或泛用模块？** 逻辑要留在它所属的那一层，重用既有的正规 helper 而不是写一个近乎重复的版本，也不要把架构漂移当成常态。
- **类型界线是否明确？** 质疑那些没必要的 `any`/`unknown`/optional／类型转换，以及用来掩盖模糊不变条件的静默 fallback——把界线讲清楚，往往能让周边的控制流程跟着变简单。

### 4. 安全性

详细的安全性指引请见 `security-and-hardening`。这次变更是否引入了漏洞？

- 用户输入是否经过验证与净化？
- 机密是否有排除在代码、日志与版本控制之外？
- 需要的地方是否有做身分验证／授权检查？
- SQL 查询是否使用参数化（不用字符串串接）？
- 输出是否有编码以防止 XSS？
- 依赖包是否来自可信来源、且没有已知漏洞？
- 来自外部来源的数据（API、日志、用户内容、配置文件）是否一律视为不可信？
- 外部数据流在进入逻辑或渲染之前，是否于系统边界做过验证？

### 5. 性能

详细的 profiling 与优化请见 `performance-optimization`。这次变更是否引入性能问题？

- 有没有 N+1 查询模式？
- 有没有无上限的循环或不受限的数据抓取？
- 有没有该改成异步的同步操作？
- UI 组件有没有不必要的重新渲染？
- 列表型 endpoint 有没有漏掉分页？
- 有没有在 hot path 创建大型对象？

## 结构性的补救方案

当你标出一个结构性问题时，要一并提出解法——而不是只丢出问题。只说“这里很复杂”的 review 会让作者无从下手。请直接指名一种重组手法：

- **把一串条件判断换成**具类型的模型或明确的 dispatcher。
- **把重复的分支收敛成**单一、更清楚的流程。
- **把 orchestration 与商业逻辑分开**，让两边各自都能独立读懂。
- **把特定功能的逻辑搬出**共用模块，移到拥有该概念的包里。
- **重用正规的 helper**，而不是自己刻一个近乎重复的版本。
- **把类型界线写明确**，让下游的分支判断自然消失。
- **删掉只是穿透用的 wrapper**——它只增加一层间接，并没有让 API 更清楚。
- **抽出 helper，或把大文件拆成**职责集中的模块。

在几种解法之间，优先选“减少活动零件”的那个，而不是把同样的复杂度摊到各处的那个。

## 变更规模

小而聚焦的变更比较好 review、merge 得比较快、部署也比较安全。目标规模如下：

```
~100 lines changed   → Good. Reviewable in one sitting.
~300 lines changed   → Acceptable if it's a single logical change.
~1000 lines changed  → Too large. Split it.
```

**要看文件大小，不能只看 diff 大小。** 一个小 diff 仍可能把文件推过健康的界线——单一文件*总*行数大约 1000 行（与上面 ~1000 *变更*行的门槛是两回事）通常是该查看的信号，而不是硬性上限。当一次变更让一个本来就很大的文件显著变大时，先问要不要*先*抽出 helper、子组件或模块，再往上叠东西。先拆解，再添加。

**什么算“一次变更”：** 一个自成一体的修改，只处理一件事，包含相关测试，而且送出后系统仍能正常运作。是一个功能的其中一部分——不是整个功能。

**变更过大时的拆分策略：**

| 策略 | 做法 | 适用时机 |
|----------|-----|------|
| **Stack（堆栈）** | 先送出一个小变更，下一个基于它继续做 | 有先后依赖关系 |
| **依文件群组** | 需要不同 reviewer 的文件群组拆成不同变更 | 横切性的关注点 |
| **水平切** | 先创建共用代码／stub，再做使用端 | 分层架构 |
| **垂直切** | 把功能切成较小的 full-stack 切片 | 功能开发 |

**什么情况下大变更可以接受：** 整个文件删除，以及自动化重构——这类情况 reviewer 只需要确认意图，不必逐行看。

**把重构和功能开发分开。** 一次同时重构既有代码又加入新行为的变更，其实是两次变更——分开送。小幅清理（例如变量改名）可由 reviewer 自行斟酌是否并入。

## 变更说明

每次变更都需要一段在版本控制历史中能独立成立的说明。

**第一行：** 简短、祈使句、可独立阅读。要写 "Delete the FizzBuzz RPC" 而不是 "Deleting the FizzBuzz RPC."。信息量必须足够让翻历史的人不看 diff 也能理解这次变更。

**内文：** 改了什么、为什么改。写入 context、决策，以及代码本身看不出来的推理过程。适当时附上 bug 编号、benchmark 结果或设计文档链接。做法有缺点时，就诚实承认。

**反面模式：** "Fix bug"、"Fix build"、"Add patch"、"Moving code from A to B"、"Phase 1"、"Add convenience functions"。

## Review 流程

### 步骤 1：先理解 context

看代码之前，先弄懂意图：

```
- What is this change trying to accomplish?
- What spec or task does it implement?
- What is the expected behavior change?
```

### 步骤 2：先看测试

测试会透露意图与覆盖范围：

```
- Do tests exist for the change?
- Do they test behavior (not implementation details)?
- Are edge cases covered?
- Do tests have descriptive names?
- Would the tests catch a regression if the code changed?
```

### 步骤 3：再看实现

带着五个面向逐段走过代码：

```
For each file changed:
1. Correctness: Does this code do what the test says it should?
2. Readability: Can I understand this without help?
3. Architecture: Does this fit the system?
4. Security: Any vulnerabilities?
5. Performance: Any bottlenecks?
```

### 步骤 4：把发现分类

每则留言都标上严重度，让作者知道哪些必须改、哪些是选配：

| 前缀 | 意义 | 作者该做什么 |
|--------|---------|---------------|
| *（无前缀）* | 必要修改 | merge 前必须处理 |
| **Critical:** | 挡 merge | 安全漏洞、数据遗失、功能坏掉 |
| **Nit:** | 小事、选配 | 作者可以忽略——格式、风格偏好 |
| **Optional:** / **Consider:** | 建议 | 值得考虑但非必要 |
| **FYI** | 纯信息 | 不需行动——提供日后参考的 context |

这能避免作者把所有回馈都当成强制要求，在选配建议上浪费时间。

**先讲重要的。** 依杠杆效益排序你的发现：正确性与安全性排最前，其次是结构退化与错过的简化机会，最后才是其他。不要把真正的问题埋在一堆外观小毛病底下——几则高把握度的留言，胜过落落长的清单。如果你有一个结构性问题加十个 nit，那个结构性问题*就是*这次 review 的全部。

### 步骤 5：验证“验证本身”

检查作者的验证说法：

```
- What tests were run?
- Did the build pass?
- Was the change tested manually?
- Are there screenshots for UI changes?
- Is there a before/after comparison?
```

## 多模型 review 模式

用不同模型取得不同的 review 视角：

```
Model A writes the code
    │
    ▼
Model B reviews for correctness and architecture
    │
    ▼
Model A addresses the feedback
    │
    ▼
Human makes the final call
```

这能抓到单一模型可能漏掉的问题——不同模型有不同的盲点。

**给 review agent 的 prompt 范例：**
```
Review this code change for correctness, security, and adherence to
our project conventions. The spec says [X]. The change should [Y].
Flag any issues as Critical, Required, Optional, or Nit.
```

## 死码卫生

任何重构或实现变更之后，检查有没有变成孤儿的代码：

1. 找出现在已无法到达或不再被使用的代码
2. 明确列出来
3. **删之前先问：** “这些现在没人用的东西要移除吗：[清单]？”

不要让死码留在那里——它会误导日后的读者与 agent。但也不要把不确定的东西默默删掉。拿不准就问。

```
DEAD CODE IDENTIFIED:
- formatLegacyDate() in src/utils/date.ts — replaced by formatDate()
- OldTaskCard component in src/components/ — replaced by TaskCard
- LEGACY_API_URL constant in src/config.ts — no remaining references
→ Safe to remove these?
```

## Review 速度

慢的 review 会卡住整个团队。切换 context 去 review 的成本，低于你让别人干等所造成的成本。

- **一个工作日内回复**——这是上限，不是目标
- **理想节奏：** 收到 review 请求后不久就回复，除非正深陷在专注的 coding 中。一次典型的变更应该能在同一天内跑完多轮 review
- **优先“每一轮回得快”**，而不是“一次就核准完”。就算需要好几轮，快速回馈也能降低挫折感
- **大型变更：** 请作者拆开，而不是硬啃一整包巨大 changeset

## 处理歧见

解决 review 争议时，套用这个优先级：

1. **技术事实与数据**胜过意见与偏好
2. **Style guide** 在风格问题上是绝对权威
3. **软件设计**必须以工程原则评估，而不是个人喜好
4. **与 codebase 一致**在不损害整体健康度的前提下是可接受的

**不要接受“我之后会清干净”。** 经验显示延后的清理很少真的发生。除非真的是紧急状况，否则要求送出前就清干净。如果周边问题无法在这次变更中处理，就要求开一张 bug 并指派给自己。

## Review 中的诚实

review 代码时——不论是你自己、另一个 agent 还是人类写的：

- **不要盖橡皮图章。** 没有 review 证据的 "LGTM" 对谁都没帮助。
- **不要淡化真正的问题。** 明明是会打到 production 的 bug，却说“这可能是个小顾虑”，是不诚实。
- **尽量把问题量化。** “这个 N+1 查询会让列表中每一项多花约 50ms”比“这可能会慢”好得多。
- **对明显有问题的做法要直接反对。** 逢迎在 review 中是一种失效模式。实现有问题就直说，并提出替代方案。
- **被推翻时要优雅接受。** 如果作者掌握完整 context 而且不同意你，就尊重他的判断。评论代码，不要评论人——把针对个人的批评改写成针对代码本身。

## 依赖包纪律

code review 有一部分就是依赖包的 review：

**加入任何依赖包之前：**
1. 现有技术栈能解决吗？（通常可以。）
2. 这个包有多大？（检查对 bundle 的影响。）
3. 它有在积极维护吗？（看最后一次 commit、open issue。）
4. 有已知漏洞吗？（`npm audit`）
5. 授权条款是什么？（必须与项目兼容。）

**规则：** 优先用标准函数库与既有工具函数，而不是添加依赖包。每一个依赖包都是一份负债。

**升级既有依赖包**和其他代码变更一样是一次变更，而风险最高的升级，正是那种用 "bump deps" 这种消息批量 merge 进去的。请用同样的纪律 review：

1. **读 changelog，不要只看版号。** semver 是维护者不见得守住的承诺——一个 "patch" 也可能夹带行为变更。遇到 major 升级，读 migration notes，找出哪里会坏。
2. **一次变更只升一个包。** 一个一个升、一个一个 merge（或以小的相关群组为单位）。批量升版把 build 弄坏时，你已经无从得知是哪个包害的；单一包的变更则让成因一目了然、revert 也干净。
3. **让测试来裁决。** 升级的验收标准是升级*前后*测试都全绿，而不是“它装起来了”。如果该包行为周边的覆盖率很薄，那个缺口才是真正的发现——先补一个测试。
4. **注意 transitive 依赖图。** 大部分安装的包都不是谁直接选的。要 review lockfile 的 diff，不是只看 `package.json`；单一个直接升版可能连带拉进数十个间接变更。
5. **保持 lockfile 诚实。** 把它 commit 进去、review 它的 diff，而且绝不手动编辑。lockfile 才是真正钉住“实际发布内容”的东西。

关于 `npm audit` 发现的分流以及供应链风险（typosquatting、维护者帐号被入侵），请依循 `security-and-hardening` skill——本节谈的是升级*流程*，那边谈的是安全性的判定。

## Review 检查清单

```markdown
## Review: [PR/Change title]

### Context
- [ ] I understand what this change does and why

### Correctness
- [ ] Change matches spec/task requirements
- [ ] Edge cases handled
- [ ] Error paths handled
- [ ] Tests cover the change adequately

### Readability
- [ ] Names are clear and consistent
- [ ] Logic is straightforward
- [ ] No unnecessary complexity

### Architecture
- [ ] Follows existing patterns
- [ ] No unnecessary coupling or dependencies
- [ ] Appropriate abstraction level
- [ ] Refactors reduce complexity rather than relocate it
- [ ] No feature logic in shared modules; file stays within a healthy size

### Security
- [ ] No secrets in code
- [ ] Input validated at boundaries
- [ ] No injection vulnerabilities
- [ ] Auth checks in place
- [ ] External data sources treated as untrusted

### Performance
- [ ] No N+1 patterns
- [ ] No unbounded operations
- [ ] Pagination on list endpoints

### Verification
- [ ] Tests pass
- [ ] Build succeeds
- [ ] Manual verification done (if applicable)

### Verdict
- [ ] **Approve** — Ready to merge
- [ ] **Request changes** — Issues must be addressed
```
## 延伸阅读

- 详细的安全性 review 指引，见 `references/security-checklist.md`
- 性能 review 的检查项目，见 `references/performance-checklist.md`

## 常见的自我合理化

| 自我合理化 | 现实 |
|---|---|
| “它会动，这样就够好了” | 会动但难读、不安全或架构错误的代码，会制造出会复利累积的债。 |
| “我写的，我知道它是对的” | 作者看不见自己的假设。每次变更都值得多一双眼睛。 |
| “我们之后再清干净” | “之后”永远不会来。review 就是质量关卡——用它。要求 merge 前清干净，不是 merge 后。 |
| “AI 产的代码应该没问题吧” | AI 产的代码需要更严格的查看，而不是更宽松。它就算错，也错得很自信、很像样。 |
| “测试都过了，所以没问题” | 测试是必要条件，但不是充分条件。它抓不到架构问题、安全问题或可读性问题。 |
| “这次重构让它更干净了” | 搬移复杂度不等于降低复杂度。如果读者要记的概念数量没变，结构就没有变好——去找那个能让分支消失的版本。 |
| “只是在这个文件里加一点点而已” | 小 diff 一样会把文件推过健康的大小，也一样会把分支硬接到不相干的流程上。要看的是变更后的结构，不是 diff 大小。 |
| “只是升个版而已” | 升版是一次“不是你写的”行为变更。去读 changelog；semver 不保证不会坏。 |
| “我一个 PR 全部升完比较省时间” | 批量升版一旦弄坏 build，就看不出是哪个包害的。一次变更只升一个包，成因与 revert 都干净。 |

## 危险信号

- PR 没有经过任何 review 就 merge
- review 只确认测试有没有过（忽略其他面向）
- 没有实际 review 证据的 "LGTM"
- 涉及安全性的变更没有以安全性为重点的 review
- “大到没办法好好 review”的大 PR（拆开它）
- 修 bug 的 PR 没有附 regression 测试
- review 留言没有标严重度——让人搞不清楚哪些必要、哪些选配
- 接受“我之后会修”——那永远不会发生
- 只是把代码搬来搬去、却没有减少读者必须记住的概念数量的重构
- 让一个本来就很大的文件继续变大、而不去拆解它的变更
- 新的条件判断被散落到不相干的代码路径（代表缺了一层抽象）
- 自己刻的 helper 重复了既有的正规版本，或把功能逻辑放进共用模块
- 一个没 review changelog、也没逐包隔离的批量 "bump dependencies" PR
- 被手动编辑、没 commit，或没 review diff 就 merge 的 lockfile 变更

## 验证

review 完成之后：

- [ ] 所有 Critical 问题都已解决
- [ ] 所有 Required（无前缀）的修改都已解决，或明确附理由延后
- [ ] 测试通过
- [ ] build 成功
- [ ] 验证的来龙去脉已记录（改了什么、如何验证的）
- [ ] 依赖包升级已对照 changelog review 过、逐包隔离，并以全绿测试与已 review 的 lockfile diff 验证

**推定的挡关项目：** 以下每一项都要主动提出并给出更简单的设计方案；只有当变更确实让结构变糟时，才升级为 Required：搬移而非降低复杂度的重构；让文件越过大小界线却不做拆解的变更；把功能逻辑加进共用模块；与既有正规 helper 几乎重复的实现；掩盖模糊不变条件的静默 fallback。
