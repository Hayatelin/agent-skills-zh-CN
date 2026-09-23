---
name: git-workflow-and-versioning
description: 创建有纪律的 git 工作流程。任何代码变更都适用。适用于 commit、开分支、解冲突，或需要把工作组织成多条平行进行的工作流时。也适用于发版、决定语意化版本号要跳哪一级、打 tag 或撰写 changelog。Use when making any code change. Use when committing, branching, resolving conflicts, or when you need to organize work across multiple parallel streams. Use when cutting a release, choosing a semantic version bump, tagging, or writing a changelog.
---

# Git 工作流程与版本管理

## 总览

Git 是你的安全网。把 commit 当存盘点、branch 当沙盒、history 当文档。在 AI agent 高速产出代码的时代，有纪律的版本控制正是让变更保持可管理、可审查、可回复的机制。

## 使用时机

随时。每一次代码变更都要走 git。

## 核心原则

### 主干开发（Trunk-Based Development，建议采用）

让 `main` 随时可部署。在短命的 feature branch 上工作，1-3 天内就 merge 回去。长寿的开发分支是隐藏成本——它们会发散、制造 merge 冲突、拖延集成。DORA 的研究一再显示，主干开发与高绩效工程团队高度相关。

```
main ──●──●──●──●──●──●──●──●──●──  (随时可部署)
        ╲      ╱  ╲    ╱
         ●──●─╱    ●──╱    ← 短命 feature branch（1-3 天）
```

这是建议的缺省做法。采用 gitflow 或长寿分支的团队，可以把这些原则（原子化 commit、小变更、有意义的消息）套到自己的分支模型上——commit 纪律比具体的分支策略更重要。

- **开发分支是成本。** 分支每多活一天，就多累积一天的 merge 风险。
- **Release branch 可以接受。** 当你需要在 main 继续前进的同时稳定一个 release 时。
- **Feature flag 胜过长寿分支。** 未完成的功能宁可藏在 flag 后面部署出去，也不要在分支上放好几周。

### 1. 早 commit、常 commit

每完成一个小增量就 commit 一次。不要累积大量未 commit 的变更。

```
工作模式：
  实现一小块 → 测试 → 验证 → Commit → 下一块

而不是：
  全部做完 → 祈祷能动 → 一个巨型 commit
```

Commit 就是存盘点。如果下一个变更弄坏了东西，你可以立刻回到上一个已知良好的状态。

### 2. 原子化 commit

每个 commit 只做一件逻辑上完整的事：

```
# 好：每个 commit 各自独立完整
git log --oneline
a1b2c3d Add task creation endpoint with validation
d4e5f6g Add task creation form component
h7i8j9k Connect form to API and add loading state
m1n2o3p Add task creation tests (unit + integration)

# 不好：什么都混在一起
git log --oneline
x1y2z3a Add task feature, fix sidebar, update deps, refactor utils
```

### 3. 有意义的消息

Commit 消息要解释*为什么*，不只是*做了什么*：

```
# 好：解释意图
feat: add email validation to registration endpoint

Prevents invalid email formats from reaching the database.
Uses Zod schema validation at the route handler level,
consistent with existing validation patterns in auth.ts.

# 不好：只描述 diff 一看就知道的事
update auth.ts
```

**格式：**
```
<type>: <short description>

<optional body explaining why, not what>
```

**类型：**
- `feat` — 新功能
- `fix` — 修 bug
- `refactor` — 既不修 bug 也不加功能的代码变更
- `test` — 添加或更新测试
- `docs` — 纯文档
- `chore` — 工具、依赖包、设置

### 4. 关注点分离

不要把排版变更和行为变更混在一起，也不要把重构和新功能混在一起。每种变更都应该是独立的 commit——最好也是独立的 PR：

```
# 好：关注点分离
git commit -m "refactor: extract validation logic to shared utility"
git commit -m "feat: add phone number validation to registration"

# 不好：混在一起
git commit -m "refactor validation and add phone number field"
```

**重构和功能开发要分开。** 一个重构变更和一个功能变更是两个不同的变更——分开提交。这让每个变更都更容易审查、回复，也更容易在历史中理解。小型清理（例如改个变量名）可以视 reviewer 的裁量并入功能 commit。

### 5. 控制变更大小

以每个 commit/PR 约 100 行为目标。超过约 1000 行的变更应该拆分。拆分策略见 `code-review-and-quality` 中的说明。

```
~100 行   → 容易审查、容易回复
~300 行   → 单一逻辑变更可接受的上限
~1000 行  → 拆成更小的变更
```

## 分支策略

### Feature branch

```
main (随时可部署)
  │
  ├── feature/task-creation    ← 一个分支一个功能
  ├── feature/user-settings    ← 平行工作
  └── fix/duplicate-tasks      ← 修 bug
```

- 从 `main`（或团队的缺省分支）开分支
- 让分支保持短命（1-3 天内 merge）——长寿分支是隐藏成本
- Merge 后删除分支
- 未完成的功能优先用 feature flag，不要养长寿分支

### 分支命名

```
feature/<short-description>   → feature/task-creation
fix/<short-description>       → fix/duplicate-tasks
chore/<short-description>     → chore/update-deps
refactor/<short-description>  → refactor/auth-module
```

## 使用 Worktree

要让多个 AI agent 平行工作，用 git worktree 同时跑多个分支：

```bash
# 为 feature branch 创建 worktree
git worktree add ../project-feature-a feature/task-creation
git worktree add ../project-feature-b feature/user-settings

# 每个 worktree 是一个独立目录，各自挂着自己的分支
# 多个 agent 可以平行工作互不干扰
ls ../
  project/              ← main branch
  project-feature-a/    ← task-creation branch
  project-feature-b/    ← user-settings branch

# 完成后 merge 并清理
git worktree remove ../project-feature-a
```

好处：
- 多个 agent 可以同时做不同功能
- 不需要切换分支（每个目录自带分支）
- 某个实验失败，删掉 worktree 就好——什么都不会损失
- 变更在明确 merge 之前都是隔离的

## 存盘点模式

```
Agent 开始工作
    │
    ├── 做一个变更
    │   ├── 测试通过？ → Commit → 继续
    │   └── 测试失败？ → 回复到上一个 commit → 调查
    │
    ├── 再做一个变更
    │   ├── 测试通过？ → Commit → 继续
    │   └── 测试失败？ → 回复到上一个 commit → 调查
    │
    └── 功能完成 → 所有 commit 构成干净的历史
```

这个模式保证你最多只损失一个增量的工作。如果 agent 开始暴走，`git reset --hard HEAD` 就能带你回到上一个成功状态。

## 变更摘要

每次修改之后，提供一份结构化摘要。这让审查更容易、记录范围纪律，也让意料之外的变更浮上台面：

```
CHANGES MADE:
- src/routes/tasks.ts: Added validation middleware to POST endpoint
- src/lib/validation.ts: Added TaskCreateSchema using Zod

THINGS I DIDN'T TOUCH (intentionally):
- src/routes/auth.ts: Has similar validation gap but out of scope
- src/middleware/error.ts: Error format could be improved (separate task)

POTENTIAL CONCERNS:
- The Zod schema is strict — rejects extra fields. Confirm this is desired.
- Added zod as a dependency (72KB gzipped) — already in package.json
```

这个模式能及早抓到错误假设，并给 reviewer 一张清楚的变更地图。“DIDN'T TOUCH”那一节尤其重要——它证明你守住了范围纪律，没有擅自展开大翻修。

## Commit 前检查

每次 commit 之前：

```bash
# 1. 检查你即将 commit 的内容
git diff --staged

# 2. 确保没有机密信息
git diff --staged | grep -i "password\|secret\|api_key\|token"

# 3. 跑测试
npm test

# 4. 跑 lint
npm run lint

# 5. 跑类型检查
npx tsc --noEmit
```

用 git hook 把这些自动化：

```json
// package.json（使用 lint-staged + husky）
{
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,md}": ["prettier --write"]
  }
}
```

## 处理生成文件

- **只在项目预期时 commit 生成文件**（例如 `package-lock.json`、Prisma migrations）
- **不要 commit** build 产物（`dist/`、`.next/`）、环境文件（`.env`）、IDE 设置（`.vscode/settings.json`，除非是团队共用）
- **要有 `.gitignore`**，至少涵盖：`node_modules/`、`dist/`、`.env`、`.env.local`、`*.pem`

## 用 Git 调试

```bash
# 找出哪个 commit 引入了 bug
git bisect start
git bisect bad HEAD
git bisect good <known-good-commit>
# Git 会 checkout 中间点；在每个点跑测试逐步缩小范围

# 查看最近改了什么
git log --oneline -20
git diff HEAD~5..HEAD -- src/

# 找出某一行最后是谁改的
git blame src/services/task.ts

# 用关键字搜索 commit 消息
git log --grep="validation" --oneline
```

## 发版与版本管理

Commit 是*你*追踪变更的方式；**版本**是你的*使用方*追踪变更的方式。一旦有任何东西依赖你的代码——另一个团队、一个发布出去的包、一个已部署的 client——“main 上最新的”就不再足以回答“我现在跑的是什么？升级安全吗？”。版本号和 changelog 正是回答这个问题的契约。

### 语意化版本（Semantic Versioning）

只要有使用方，就用 `MAJOR.MINOR.PATCH` 标版本，让数字自己说话：

```
  MAJOR  破坏性变更 — 使用方必须改代码才能升级
  MINOR  新功能、向后兼容 — 可以安全升级
  PATCH  修 bug、向后兼容 — 可以安全升级
```

版本号是一个承诺，所以代码要配得上它。一个改变了使用方所依赖行为的“patch”，其实是伪装成小修的 major 变更（Hyrum's Law——见 `api-and-interface-design` skill）。不确定一个变更算不算破坏性时，就当它是；一次出乎意料的 major，远比弄坏使用方便宜。

### 为 release 打 tag，让 tag 成为唯一事实来源

Release 是历史上一个不可变的点，不是一个会移动的分支。打上 tag，让它永远可以重现：

```bash
git tag -a v1.4.0 -m "Release 1.4.0"
git push origin v1.4.0
```

版本号应从 tag 推导，而不是散落在各文件里手动改，这样 artifact、tag 和 changelog 才永远不会互相矛盾。

### 维护一份写给人看的 changelog

Changelog 不是 `git log`。它是经过整理、面向使用方的回答：“改了什么？我需要在意吗？”——按 `Added / Changed / Fixed / Deprecated / Removed / Security` 分组，最新的放最上面，每一条都围绕用户影响来写，而不是内部机制。

```markdown
## [1.4.0] - 2025-06-12
### Added
- Bulk task import via CSV
### Fixed
- Timezone drift in recurring task due dates
### Deprecated
- `GET /v1/tasks/all` — use the paginated `GET /v1/tasks` (removal in 2.0)
```

在做出变更的同一个变更里顺手写下条目，趁影响还记忆犹新——不要等到发版时才从 commit 里考古重建。破坏性变更要附上迁移说明和弃用缓冲期（遵循 `deprecation-and-migration` skill）；把 release 实际发出去是 `shipping-and-launch` skill 的工作——本节是喂给它的版本契约。

## 常见的合理化说词

| 合理化说词 | 现实 |
|---|---|
| “功能做完我再 commit” | 一个巨型 commit 无法审查、无法调试、无法回复。每完成一块就 commit。 |
| “消息不重要” | 消息就是文档。未来的你（和未来的 agent）需要知道改了什么、为什么改。 |
| “之后再整个 squash” | Squash 会摧毁开发脉络。从一开始就维持干净的增量 commit。 |
| “开分支很麻烦” | 短命分支零成本，还能避免互相冲突的工作撞在一起。有问题的是长寿分支——1-3 天内 merge。 |
| “这个变更之后再拆” | 大变更更难审查、部署风险更高、更难回复。提交前拆，不是提交后。 |
| “我不需要 .gitignore” | 直到装着 production 机密的 `.env` 被 commit 进去为止。立刻设好。 |
| “只是小修，跳个 patch 就好” | 看使用方能观察到什么。他们依赖的行为变了就是 major，跟 diff 大小无关。 |
| “changelog 就是 commit log” | Commit 是给你看的；changelog 是给使用方看的，按影响整理过。直接从原始 commit 生成只会把重点埋掉。 |
| “发版时再写 changelog” | 到那时影响只能凭记忆重建，一半都不见了。条目要跟着变更一起写。 |

## 警讯

- 大量未 commit 的变更持续累积
- Commit 消息只写“fix”、“update”、“misc”
- 排版变更和行为变更混在一起
- 项目没有 `.gitignore`
- Commit 了 `node_modules/`、`.env` 或 build 产物
- 长寿分支与 main 严重发散
- 对共享分支 force push
- 破坏性变更以 minor 或 patch 版本号发布
- Release 没打 tag，或版本号手动改到和 tag 不同步
- 面向用户的 release 没有 changelog 条目，或 changelog 只是倾倒的 commit 消息

## 验证

每个 commit：

- [ ] Commit 只做一件逻辑上完整的事
- [ ] 消息解释为什么，并遵循类型惯例
- [ ] Commit 前测试已通过
- [ ] Diff 中没有机密信息
- [ ] 没有纯排版变更混入行为变更
- [ ] `.gitignore` 涵盖标准排除项

每个 release（任何有使用方的东西）：

- [ ] 版本跳级符合变更性质：破坏性 → major、添加功能 → minor、修 bug → patch
- [ ] Release 已打 tag，且版本号由 tag 推导、没有手动改到不同步
- [ ] Changelog 有一条为此版本整理过、按影响分组、写给人看的条目
