---
name: doubt-driven-development
description: 让每个非平凡的决策在定案前，都先经过一次 fresh-context 的对抗性审查。Use when correctness matters more than speed, when working in unfamiliar code, when stakes are high (production, security-sensitive logic, irreversible operations), or any time a confident output would be cheaper to verify now than to debug later.
---

# 怀疑驱动开发（Doubt-Driven Development）

## 概观

有信心的答案不等于正确的答案。长时间的 session 会累积 context，悄悄把假设变成“事实”而没人察觉。怀疑驱动开发是一种纪律：在任何非平凡的产出定案之前，先实体化一个 fresh-context 的审查者——它的立场偏向**推翻**，不是背书。

这不是 `/review`。`/review` 是对完成品的终审；这是一种进行中的姿态：非平凡的决策在修正方向还很便宜的时候，就先被交叉检验。

## 使用时机

一个决策只要满足以下任一条件，就算**非平凡**：

- 引入或修改分支逻辑
- 跨越模块或服务边界
- 主张一个类型系统或编译器无法验证的性质（线程安全、幂等性、顺序、不变量）
- 其正确性依赖未来读者看不到的脉络
- 影响范围不可逆（production 部署、数据迁移、公开 API 变更）

在以下情况套用本 skill：

- 即将在不确定之下做出架构决策
- 即将 commit 非平凡的代码
- 即将主张一个不显而易见的事实（“这是安全的”、“这能 scale”、“这符合规格”）
- 在你没有完全理解的代码里工作

**不适用的时机：**

- 机械性操作（改名、格式化、搬文件）
- 遵循清楚、无歧义的用户指示
- 阅读或摘要既有代码
- 正确性显而易见的一行修改
- 纯工具操作（跑测试、列文件）
- 用户明确表示速度优先于验证

如果每敲一个键都要怀疑，你什么都出不了货。本 skill 只适用于上面定义的非平凡决策。

## 加载限制

本 skill 是为**主 session 的 orchestrator**设计的——在那里，步骤 3（DOUBT，详见下文）才能生出一个 fresh-context 的审查者。

- **不要把本 skill 加进任何 persona 的 `skills:` frontmatter。** persona 一旦运行步骤 3，就会再生出另一个 persona——这正是 `references/orchestration-patterns.md` 明文禁止的 orchestration 反模式（“persona 不得调用其他 persona”）。
- **如果你发现自己是在 subagent context 里套用本 skill**（Claude Code 禁止嵌套 subagent 生成）：首选做法是向用户说明怀疑驱动无法在嵌套环境运行，交回主 session 处理。万不得已才用降级的自我提问备案——把 ARTIFACT + CONTRACT 重写成一个全新的 self-prompt，与你先前的推理做出强硬的心理分隔，然后走完步骤 1–5。这**不是** fresh-context 审查（你的 context 还跟着你），所以要把结果标注为降级，只要联系得上用户就优先升级处理。

## 流程

套用本 skill 时，拷贝这份检查清单：

```
Doubt cycle:
- [ ] 步骤 1：CLAIM——写下主张 + 为什么重要
- [ ] 步骤 2：EXTRACT——分离出 artifact + contract，剥除推理过程
- [ ] 步骤 3：DOUBT——以对抗性 prompt 调用 fresh-context 审查者
- [ ] 步骤 4：RECONCILE——对照 artifact 原文逐条分类所有发现
- [ ] 步骤 5：STOP——达到停止条件（发现皆琐碎、满 3 轮、或用户放行）
```

### 步骤 1：CLAIM——把要定案的东西摊出来

用两三行写清楚这个决策：

```
CLAIM:“新的缓存层在规格所述的读取密集
        工作负载下是线程安全的。”
WHY THIS MATTERS: 这里出现 race 会毁损用户数据，
                  而且在 QA 很难被侦测到。
```

如果你没办法把主张写得这么精简，那你手上的是一种感觉，不是决策。先把它成形，再来检验。

### 步骤 2：EXTRACT——最小可审查单位

fresh-context 审查者需要的是 **artifact** 和 **contract**，不是你的心路历程。

- 代码：diff 或该函数——不是整个文件
- 决策：3–5 句话的提案，加上它必须满足的限制
- 断言：主张本身，加上据称支持它的证据（与步骤 1 的 CLAIM 区块保持区隔——后者是 orchestrator 受检验的假说）

剥掉你的推理。如果你交出去的是结论，收回来的就是对你结论的背书。这个单位必须小到审查者一次读完就能整个放进脑中——如果是 500 行的 PR，先拆解。

### 步骤 3：DOUBT——调用 fresh-context 审查者

给审查者的 prompt **必须是对抗性的**。框架决定答案。

```
对抗性审查。找出这个 artifact 的问题。
假设作者过度自信。检查：
- 未言明的假设
- 未处理的边界情况
- 隐藏的耦合或共用状态
- contract 可能被违反的方式
- 这可能打破的既有惯例
- 非预期输入下的失败模式

不要背书。不要摘要。找出问题；若彻底检查后
真的找不到，就明确声明找不到。

ARTIFACT: <粘贴 artifact>
CONTRACT: <粘贴 contract>
```

**只传 ARTIFACT + CONTRACT，不要传 CLAIM。** 把你的结论交给审查者，会使它偏向同意。审查者必须独立判断 artifact 是否满足 contract。

在 Claude Code 中，`agents/` 里以角色为基础的审查者在设计上就是以隔离的 context 起手，可以直接用在这里——名册与各领域的对应见 `agents/`。

**上面的对抗性 prompt 优先于 persona 缺省的回应形式。** 像 `code-reviewer` 这类 persona 天生会产出优缺点并陈的平衡评语；怀疑驱动需要的是只列问题的输出。把对抗性 prompt 原封不动贴进调用内容，让它盖过 persona 的缺省。若某个 persona 的回应形式无法干净地覆写，就退回使用带着对抗性 prompt 的一般 subagent。

#### 跨模型升级

单一模型的审查者和原作者共享盲点——一个更冷、架构不同的模型能抓到这些盲点。怀疑驱动本来就只在非平凡决策时选择性激活，所以在这个范围内，主动提供跨模型选项是本 skill 价值的一部分，不是可有可无的摩擦。

**交互式 session：一律要提供选项。绝不默默跳过。**

**第 1 步：询问用户**

在上面步骤 3 的单一模型审查之后、RECONCILE 之前，暂停并询问：

> *“单一模型审查完成。要不要跨模型第二意见？选项：Gemini CLI、Codex CLI、手动外部审查（由你贴到别处）、或跳过。”*

这个提问在每一轮交互式 doubt cycle 都是强制的——即使 artifact 看起来风险很低。决定成本值不值得的是用户，不是 agent。agent 的职责是把选项端出来。

**第 2 步：用户选了某个 CLI——先验证，再调用**

1. 确认工具在 PATH 里（`which gemini`、`which codex`）。
2. 在喂入完整 prompt 前先测它能动（`gemini --version` 或同等指令）——过期或坏掉的可执行文件可能通过 `which` 却在真正输入时失败。
3. 与用户确认确切的调用方式，包括必要的旗标、认证与环境变量（例如 API key）。各家实现不同，绝不要用猜的。
4. **只**传 ARTIFACT + CONTRACT + 对抗性 prompt。不带 session context，不带 CLAIM。
5. 留意 shell 跳脱。如果 artifact 含引号、`$(...)` 或反引号，优先用 stdin（`echo … | gemini`）或 heredoc，不要用行内 `-p "…"`。拿不准时，先请用户确认调用指令再运行。
6. 把输出带进步骤 4（RECONCILE）。

**绝不要把 artifact 内插进以 shell 引号包住的参数。** 代码、markdown 与审查 prompt 经常含有反引号、`$(...)` 与引号字符，会截断 prompt 或运行内嵌的 shell。把完整 prompt 写进文件，通过 stdin 喂进去。

指令范例形式（实际旗标请对照你安装的工具验证——语法因实现与版本而异）：

```bash
# 先把对抗性 prompt + ARTIFACT + CONTRACT 写进暂存盘。
# 再经由 stdin 喂入，让 artifact 里的 shell 中继字符保持惰性。

# Codex（唯读沙箱可防止 CLI 写入你的工作区）：
codex exec --sandbox read-only -C <repo-path> - < /tmp/doubt-prompt.md

# Gemini（'--approval-mode plan' 是唯读；'-p ""' 触发非交互
# 模式，prompt 从 stdin 读入）：
gemini --approval-mode plan -p "" < /tmp/doubt-prompt.md
```

唯读沙箱是承重的关键细节：doubt 的 artifact 本身就可能含有指令（蓄意或意外的 prompt injection），跨模型 CLI 若无沙箱，就会拿它对你的工作区动手。

**第 3 步：CLI 不可用或运行失败**

明确把失败摊出来。提供选项：手动运行、换一个工具、或跳过。不要默默退回单一模型——用户应该知道跨模型没有发生。

**第 4 步：用户选择跳过**

在输出中确认这次跳过（*“仅以单一模型的发现继续”*），然后进入 RECONCILE。跳过没关系；默默跳过不行。

**非交互情境**（CI、`/loop`、autonomous-loop、调度运行）：

- 跨模型**一律跳过**，且必须在输出中**声明**：*“跨模型已跳过：非交互情境。”*
- **绝不在未经用户明确授权下调用外部 CLI**——这是承重的安全性质。

跨模型会增加成本、延迟与工具脆弱性。agent 每一轮都把选项端出来；由用户决定这个 artifact 值不值得。

### 步骤 4：RECONCILE——把发现折回来

审查者的输出是数据，不是判决。**orchestrator 仍然是你。** 分类每条发现之前，先对照该发现重读 artifact 原文——对审查者照单全收，和无视审查者是同一种失败模式。

每条发现依这个**优先级**分类（符合的第一类胜出）：

1. **contract 误读**——审查者会标记这一点，正是因为你给的 CONTRACT 不清楚或不完整。先修 contract，下一轮再重新分类。
2. **有效且可行动**——真实问题，需要修改 artifact。改掉，重跑一轮。
3. **有效的取舍**——问题是真的，但修正成本高于接受成本。把取舍明确记录下来，让用户看到。
4. **噪音**——审查者标记的东西，在它没拿到的 context 下其实是正确的。记下、继续，并自问：如果把那个 context 加进 contract，这个误报是不是就不会发生？

fresh 的审查者可能因为缺乏 context 而出错。不要只因为它“fresh”就照单全收。

### 步骤 5：STOP——有界循环，不是递归

满足以下任一即停止：

- 下一轮只返回琐碎或已考虑过的发现，**或**
- 已完成 3 轮（升级给用户，不要自己硬磨第 4 轮），**或**
- 用户明确说“ship it”

如果 3 轮之后审查者仍持续提出实质问题，这个 artifact 可能还没准备好。把这件事反馈给用户——三轮未解本身就是关于 artifact 的信息，不是继续绕圈的理由。

如果因为 artifact 太大而觉得 3 轮“显然不够”：那是 artifact 太大——回到步骤 2 拆解。不要放宽上限。

## 常见的自我合理化

| 合理化说法 | 现实 |
|---|---|
| “我很有信心，跳过怀疑这步” | 在新问题上，信心与正确性的相关性很差。最笃定的时刻，正是盲点藏身之处。 |
| “生一个审查者很贵” | 在 production 调试一个错误的 commit 更贵。这个检查是有界的；bug 不是。 |
| “审查者只会挑毛病” | 只有在没设范围时才会。把 prompt 限缩在“会让它违反 contract 的问题”。 |
| “最后用 `/review` 一次做完就好” | `/review` 是终点闸门。怀疑驱动在方向还便宜可改时就抓出错误方向。到 PR 阶段已经太迟。 |
| “每一步都怀疑，我永远出不了货” | 本 skill 只适用于非平凡决策，不是每一次按键。重读“不适用的时机”。 |
| “两个意见一定比一个好” | 当第二个意见 context 更少、只产生噪音时就不是。要调和（reconcile），不要照单全收。 |
| “审查者不同意，所以是我错了” | 审查者缺乏你的 context——不同意是信息，不是判决。重读 artifact、分类，然后再决定。 |
| “跨模型永远更好” | 跨模型能抓到单一模型自我共享的盲点，但也增加成本与工具脆弱性。每一轮交互式 doubt cycle 都提供选项——由用户决定这个 artifact 值不值得。agent 的职责是端出选项，不是把关。 |
| “用户说过一次好，我就可以一直调用 CLI” | 每次调用都是独立的授权。artifact、prompt 与旗标每次都会变——每次运行前都要和用户重新确认确切指令。 |

## 警讯

- 为一行改名或格式化修改生出 fresh-context 审查者
- 没有重读 artifact 原文，就把审查者输出当权威
- 循环超过 3 轮还不升级给用户
- 用“这样好吗？”而不是“找出问题”来 prompt 审查者
- 在高风险决策上因时间压力跳过怀疑
- 对未变更的 artifact 重新生 fresh-context（你只会拿到一样的发现；你是在拖延）
- **怀疑作秀（可检核的信号）**：在审查者提出实质发现的 2 轮以上循环中，被分类为可行动的发现是零。你在背书，不是在怀疑。停下来，升级。
- commit 之后才怀疑——那是 `/review`，不是怀疑驱动开发
- 未与用户确认工具存在、已设置、且接受该确切语法，就把外部 CLI 调用写死
- **在交互式 doubt cycle 中默默跳过跨模型。** 即使不推荐它，选项也必须可见。跳过没关系；默默跳过不行。
- 外部 CLI 出错或不存在时默默退回——把失败摊出来，让用户重新指路
- 把 contract 从审查者的输入中剥掉
- 把 CLAIM 传给审查者（会偏向同意）

## 与其他 skill 的交互

- **`code-review-and-quality` / `/review`**：互补。`/review` 是事后的 PR 判决；怀疑驱动是进行中的逐决策检验。两者都用。
- **`source-driven-development`**：SDD 对照官方文档验证*关于框架的事实*。怀疑驱动验证*你对 artifact 的推理*。SDD 确认 API 存在；怀疑驱动确认你在 contract 之下用得正确。
- **`test-driven-development`**：TDD 的 RED 步骤就是具体化的怀疑——一个失败的测试就是一次反证尝试。当 TDD 适用时，那个失败的测试*就是*行为性主张的怀疑步骤。
- **`debugging-and-error-recovery`**：当审查者找出真实的失败模式时，切入调试 skill 进行定位与修正。
- **repo 的 orchestration 规则**（`references/orchestration-patterns.md`）：本 skill 从主 session 进行 orchestration。persona 调用另一个 persona 是反模式 B——见上方“加载限制”。

## 验证

套用怀疑驱动开发之后：

- [ ] 每个非平凡决策（依上文定义）在定案前，都被明确写成 CLAIM
- [ ] 每个非平凡 artifact 至少经过一次 fresh-context 审查（依“与其他 skill 的交互”，TDD RED 步骤产出的失败测试可满足行为性主张的这项要求）
- [ ] 审查者收到的是 ARTIFACT + CONTRACT——没有 CLAIM、没有你的推理
- [ ] 给审查者的 prompt 是对抗性的（“找出问题”），不是求背书的（“这样好吗”）
- [ ] 各项发现都对照 artifact 原文分类（没有照单全收），依优先级：contract 误读 / 可行动 / 取舍 / 噪音
- [ ] 达到停止条件（发现皆琐碎、3 轮、或用户放行）
- [ ] 交互模式下，跨模型选项有**明确提供**给用户（无论 artifact 风险高低），且其回复有在输出中确认
- [ ] 非交互模式下，跨模型已跳过且有声明
- [ ] 任何外部 CLI 调用之前，都做过 PATH 检查、可执行文件可用性测试、与用户的语法确认，并取得明确的运行授权
