---
name: code-simplification
description: 为了可读性而简化代码。Use when refactoring code for clarity without changing behavior. Use when code works but is harder to read, maintain, or extend than it should be. Use when reviewing code that has accumulated unnecessary complexity.
---

# Code Simplification

> 灵感来自 [Claude Code Simplifier plugin](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-simplifier/agents/code-simplifier.md)。这里改写成不绑特定模型、以流程为主的 skill，适用于任何 AI coding agent。

## 概观

在完全保留行为的前提下降低复杂度，借此简化代码。目标不是行数变少——而是让代码更好读、更好懂、更好改、更好调试。每一次简化都必须通过一个简单的检验：“新进的团队成员看这一版，会比看原版更快看懂吗？”

## 使用时机

- 功能已经会动、测试也过了，但实现感觉比它该有的样子更笨重
- code review 中被标出可读性或复杂度问题时
- 遇到深层嵌套逻辑、超长函数或语意不清的命名时
- 重构在时间压力下赶出来的代码
- 把散落在多个文件的相关逻辑收拢起来时
- merge 完引入了重复或不一致的变更之后

**不适用时机：**

- 代码已经干净好读——不要为了简化而简化
- 你还不了解这段代码在做什么——先看懂，再简化
- 这段代码对性能很关键，而“比较简单”的版本会明显变慢
- 你即将整个重写这个模块——简化即将丢掉的代码是白费力气

## 五个原则

### 1. 完全保留行为

不要改变代码“做什么”——只改变它“怎么表达”。所有输入、输出、副作用、错误行为与边界情况都必须维持一模一样。如果你不确定某个简化是否保留了行为，就不要做。

```
ASK BEFORE EVERY CHANGE:
→ Does this produce the same output for every input?
→ Does this maintain the same error behavior?
→ Does this preserve the same side effects and ordering?
→ Do all existing tests still pass without modification?
```

### 2. 遵循项目惯例

简化的意思是让代码更贴近这个 codebase 的一致性，而不是把外来的偏好强加上去。简化之前：

```
1. Read CLAUDE.md / project conventions
2. Study how neighboring code handles similar patterns
3. Match the project's style for:
   - Import ordering and module system
   - Function declaration style
   - Naming conventions
   - Error handling patterns
   - Type annotation depth
```

破坏项目一致性的简化不是简化——那只是搅动（churn）。

### 3. 清楚优先于聪明

当简洁的版本需要让人停下来在脑中解析一下时，明确的代码就比简洁的代码好。

```typescript
// UNCLEAR: Dense ternary chain
const label = isNew ? 'New' : isUpdated ? 'Updated' : isArchived ? 'Archived' : 'Active';

// CLEAR: Readable mapping
function getStatusLabel(item: Item): string {
  if (item.isNew) return 'New';
  if (item.isUpdated) return 'Updated';
  if (item.isArchived) return 'Archived';
  return 'Active';
}
```

```typescript
// UNCLEAR: Chained reduces with inline logic
const result = items.reduce((acc, item) => ({
  ...acc,
  [item.id]: { ...acc[item.id], count: (acc[item.id]?.count ?? 0) + 1 }
}), {});

// CLEAR: Named intermediate step
const countById = new Map<string, number>();
for (const item of items) {
  countById.set(item.id, (countById.get(item.id) ?? 0) + 1);
}
```

### 4. 拿捏分寸

简化也有它的失效模式：过度简化。留意这些陷阱：

- **inline 得太凶**——把一个替概念命名的 helper 拿掉，反而让调用端更难读
- **把不相干的逻辑合并**——两个简单函数并成一个复杂函数，并没有比较简单
- **移除“没必要的”抽象**——有些抽象是为了可扩充性或可测试性而存在，不是复杂度
- **为行数做优化**——目标不是行数变少，而是更容易理解

### 5. 把范围限缩在有动到的地方

缺省只简化最近修改过的代码。除非有人明确要求扩大范围，否则不要顺手重构不相干的代码。没有范围限制的简化会让 diff 充满噪音，也有造成非预期 regression 的风险。

## 简化流程

### 步骤 1：动手前先看懂（Chesterton's Fence）

在改动或移除任何东西之前，先搞懂它为什么存在。这就是 Chesterton's Fence（切斯特顿的栅栏）：你在路中间看到一道栅栏却不明白它为何在那，就不要把它拆掉。先搞懂理由，再判断这个理由今天是否还成立。

```
BEFORE SIMPLIFYING, ANSWER:
- What is this code's responsibility?
- What calls it? What does it call?
- What are the edge cases and error paths?
- Are there tests that define the expected behavior?
- Why might it have been written this way? (Performance? Platform constraint? Historical reason?)
- Check git blame: what was the original context for this code?
```

如果你答不出这些问题，就还不到能简化的时候。先多读一些 context。

### 步骤 2：找出可简化的机会

扫描以下这些模式——每一项都是具体的信号，而不是模糊的“异味”：

**结构性复杂度：**

| 模式 | 信号 | 简化方式 |
|---------|--------|----------------|
| 深层嵌套（3 层以上） | 控制流程难以追踪 | 把条件抽成 guard clause 或 helper 函数 |
| 超长函数（50 行以上） | 责任不只一个 | 拆成职责集中、命名具描述性的函数 |
| 嵌套三元运算 | 需要在脑中堆栈才能解析 | 换成 if/else 串、switch 或查表对象 |
| 布尔参数旗标 | `doThing(true, false, true)` | 换成 options 对象或拆成不同函数 |
| 重复的条件判断 | 同一个 `if` 检查散落多处 | 抽成一个命名良好的述词函数 |

**命名与可读性：**

| 模式 | 信号 | 简化方式 |
|---------|--------|----------------|
| 过于泛用的名称 | `data`、`result`、`temp`、`val`、`item` | 改成描述内容的名称：`userProfile`、`validationErrors` |
| 缩写名称 | `usr`、`cfg`、`btn`、`evt` | 用完整单字，除非该缩写是通用的（`id`、`url`、`api`） |
| 有误导性的名称 | 叫 `get` 的函数却同时改动状态 | 改名以反映实际行为 |
| 解释“做了什么”的注释 | `count++` 上面写 `// increment counter` | 删掉注释——代码本身已经够清楚 |
| 解释“为什么”的注释 | `// Retry because the API is flaky under load` | 留着——它承载了代码无法表达的意图 |

**冗余：**

| 模式 | 信号 | 简化方式 |
|---------|--------|----------------|
| 重复的逻辑 | 同样的 5 行以上出现在多处 | 抽成共用函数 |
| 死码 | 到不了的分支、没用到的变量、被注释掉的区块 | 移除（先确认它真的是死的） |
| 没必要的抽象 | 不带任何价值的 wrapper | 把 wrapper inline 掉，直接调用底层函数 |
| 过度设计的模式 | 生产工厂的工厂、只有一个策略的 strategy | 换成简单直接的做法 |
| 多余的类型断言 | 对已经能推导出类型的东西做转型 | 移除该断言 |

### 步骤 3：渐进式套用变更

一次只做一项简化。每改一次就跑一次测试。**重构的变更要和功能或修 bug 的变更分开送出。** 一个既重构又加功能的 PR，其实是两个 PR——拆开它。

```
FOR EACH SIMPLIFICATION:
1. Make the change
2. Run the test suite
3. If tests pass → commit (or continue to next simplification)
4. If tests fail → revert and reconsider
```

不要把多项简化打包成一次没测过的变更。万一坏了，你必须知道是哪一项简化造成的。

**500 行法则：** 如果一次重构会动到超过 500 行，就该投资在自动化上（codemod、sed 脚本、AST 转换），而不是手动一个个改。到那个规模，手动编辑既容易出错，review 起来也很折磨人。

### 步骤 4：验证结果

所有简化做完之后，退一步从整体评估：

```
COMPARE BEFORE AND AFTER:
- Is the simplified version genuinely easier to understand?
- Did you introduce any new patterns inconsistent with the codebase?
- Is the diff clean and reviewable?
- Would a teammate approve this change?
```

如果“简化后”的版本反而更难懂或更难 review，就 revert。不是每一次简化尝试都会成功。

## 各语言的具体指引

### TypeScript / JavaScript

```typescript
// SIMPLIFY: Unnecessary async wrapper
// Before
async function getUser(id: string): Promise<User> {
  return await userService.findById(id);
}
// After
function getUser(id: string): Promise<User> {
  return userService.findById(id);
}

// SIMPLIFY: Verbose conditional assignment
// Before
let displayName: string;
if (user.nickname) {
  displayName = user.nickname;
} else {
  displayName = user.fullName;
}
// After
const displayName = user.nickname || user.fullName;

// SIMPLIFY: Manual array building
// Before
const activeUsers: User[] = [];
for (const user of users) {
  if (user.isActive) {
    activeUsers.push(user);
  }
}
// After
const activeUsers = users.filter((user) => user.isActive);

// SIMPLIFY: Redundant boolean return
// Before
function isValid(input: string): boolean {
  if (input.length > 0 && input.length < 100) {
    return true;
  }
  return false;
}
// After
function isValid(input: string): boolean {
  return input.length > 0 && input.length < 100;
}
```

### Python

```python
# SIMPLIFY: Verbose dictionary building
# Before
result = {}
for item in items:
    result[item.id] = item.name
# After
result = {item.id: item.name for item in items}

# SIMPLIFY: Nested conditionals with early return
# Before
def process(data):
    if data is not None:
        if data.is_valid():
            if data.has_permission():
                return do_work(data)
            else:
                raise PermissionError("No permission")
        else:
            raise ValueError("Invalid data")
    else:
        raise TypeError("Data is None")
# After
def process(data):
    if data is None:
        raise TypeError("Data is None")
    if not data.is_valid():
        raise ValueError("Invalid data")
    if not data.has_permission():
        raise PermissionError("No permission")
    return do_work(data)
```

### React / JSX

```tsx
// SIMPLIFY: Verbose conditional rendering
// Before
function UserBadge({ user }: Props) {
  if (user.isAdmin) {
    return <Badge variant="admin">Admin</Badge>;
  } else {
    return <Badge variant="default">User</Badge>;
  }
}
// After
function UserBadge({ user }: Props) {
  const variant = user.isAdmin ? 'admin' : 'default';
  const label = user.isAdmin ? 'Admin' : 'User';
  return <Badge variant={variant}>{label}</Badge>;
}

// SIMPLIFY: Prop drilling through intermediate components
// Before — 先考虑用 context 或 composition 是不是更好的解法。
// 这是需要判断的情况——把它标示出来，不要自动重构。
```

## 常见的自我合理化

| 自我合理化 | 现实 |
|---|---|
| “它会动，不用去碰它” | 会动但难读的代码，坏掉时也会很难修。现在简化，能省下未来每一次变更的时间。 |
| “行数越少一定越简单” | 一行的嵌套三元运算并不比五行的 if/else 简单。简洁讲的是理解速度，不是行数。 |
| “顺手把这段不相干的也简化一下” | 没有范围限制的简化会产生噪音 diff，也会在你原本没打算改的代码里埋下 regression。专注在范围内。 |
| “类型已经让它自我说明了” | 类型说明的是结构，不是意图。命名良好的函数解释*为什么*，比类型签章解释*是什么*更有价值。 |
| “这个抽象之后可能用得到” | 不要保留臆测性的抽象。现在没人用，它就是没有价值的复杂度。删掉，需要时再加回来。 |
| “原作者一定有他的理由” | 也许吧。去看 git blame——套用 Chesterton's Fence。但累积下来的复杂度往往没有理由，它只是压力下不断迭代留下的残渣。 |
| “我顺便在加功能时重构” | 把重构和功能开发分开。混在一起的变更更难 review、更难 revert，在历史纪录里也更难理解。 |

## 危险信号

- 需要改测试才能过的简化（你八成改到行为了）
- “简化后”的代码比原版更长、更难跟
- 依你个人偏好而非项目惯例来改名
- 因为“这样代码比较干净”就把错误处理拿掉
- 简化你并未完全理解的代码
- 把大量简化打包成一次又大又难 review 的 commit
- 没人要求，却去重构当前任务范围以外的代码

## 验证

完成一轮简化之后：

- [ ] 所有既有测试在未经修改的情况下通过
- [ ] build 成功且没有新的 warning
- [ ] linter／formatter 通过（没有风格上的退步）
- [ ] 每一项简化都是可 review 的渐进式变更
- [ ] diff 干净——没有混入不相干的变更
- [ ] 简化后的代码遵循项目惯例（已对照 CLAUDE.md 或等效文档检查）
- [ ] 没有移除或削弱任何错误处理
- [ ] 没有留下死码（未使用的 import、到不了的分支）
- [ ] 团队成员或 review agent 会认定这次变更是净改善并予以核准
