# Agent Skills 简体中文版（agent-skills-zh-CN）

## 版本说明

这里的翻译对应原版 commit [`ff2df4c`](https://github.com/addyosmani/agent-skills/commit/ff2df4c07e7836a092ed28e1e9b42f4d6009280c)（2026-07-24），之后原版的改动都没有收进来。最新内容请看原版 [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)。

使用前请留意：

- `security-and-hardening` 里的 OWASP 编号是旧版。例如不安全设计写成 A04，原版现在是 A06:2025；供应链写成 A06，原版现在是 A03:2025。
- 原版现在有 26 个 skill，这里是 24 个，少了 `constraint-driven-development` 和 `accessibility-engineering`。
- 部分 skill 会提到 `references/` 和 `agents/` 里的文件，这个 repo 没有收录，请到原版查看。

---

> 给 AI coding agent 的正式工程 skill 库，24 个，涵盖整个开发生命周期。

这是 [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) 的**简体中文本地化版本**。原项目作者 Addy Osmani 是 Google Chrome 团队的工程领导，把资深工程师实际在用的工作流程、质量关卡与最佳实践，写成 AI agent 看得懂、而且会一致遵守的 skill。

繁体中文版请看 [agent-skills-zh-TW](https://github.com/Hayatelin/agent-skills-zh-TW)。

---

## 这东西解决什么问题

AI coding agent 写程序的问题不是不会写，是**没有纪律**。它会跳过规格直接写、会为了通过测试而改测试、会在没量测的情况下乱做性能优化、会把三个不相干的改动塞进同一个 commit。

这 24 个 skill 就是把“资深工程师会怎么做”写成明确规则。装上去之后，agent 在设计 API 时会自动套用 API 设计规范、在写 UI 时套用前端工程规范、在 review 前套用五轴审查清单。

```
  定义            规划            构建            验证            审查            发布
 ┌──────┐      ┌──────┐      ┌──────┐      ┌──────┐      ┌──────┐      ┌──────┐
 │ 构想 │ ───▶ │ 规格 │ ───▶ │ 实现 │ ───▶ │ 测试 │ ───▶ │ 质量 │ ───▶ │ 上线 │
 │ 打磨 │      │ PRD  │      │ 程序 │      │ 调试 │      │ 关卡 │      │      │
 └──────┘      └──────┘      └──────┘      └──────┘      └──────┘      └──────┘
```

---

## 24 个 skill

**规划与定义**

| Skill | 做什么 |
|---|---|
| `idea-refine` | 把模糊的想法逼问成可运行的规格 |
| `interview-me` | 一次问一个问题，把需求挖出来 |
| `spec-driven-development` | 先有规格才有代码 |
| `planning-and-task-breakdown` | 拆成小的、原子性的任务 |

**构建**

| Skill | 做什么 |
|---|---|
| `incremental-implementation` | 一次只做一片，做完就验证 |
| `test-driven-development` | 红灯—绿灯—重构，强制运行 |
| `source-driven-development` | 从既有代码推导，不凭空想像 |
| `doubt-driven-development` | 对自己的假设保持怀疑 |
| `api-and-interface-design` | 接口设计规范 |
| `frontend-ui-engineering` | 前端工程实践 |
| `context-engineering` | 管理 agent 的上下文预算 |

**验证与审查**

| Skill | 做什么 |
|---|---|
| `code-review-and-quality` | 五轴审查，merge 前的质量关卡 |
| `code-simplification` | 清楚优先于聪明 |
| `debugging-and-error-recovery` | 系统化调试，不乱猜 |
| `browser-testing-with-devtools` | 用 DevTools 实测，不靠想像 |
| `performance-optimization` | 先量测，再优化 |
| `security-and-hardening` | 安全检查与加固 |
| `observability-and-instrumentation` | 可观测性与埋点 |

**发布与维护**

| Skill | 做什么 |
|---|---|
| `shipping-and-launch` | 更快发布反而更安全 |
| `ci-cd-and-automation` | CI/CD 与自动化 |
| `git-workflow-and-versioning` | Git 工作流与版本管理 |
| `deprecation-and-migration` | 弃用与迁移策略 |
| `documentation-and-adrs` | 文档与架构决策纪录 |
| `using-agent-skills` | 统管其他 skill 如何被调用的 meta-skill |

---

## 安装

### Claude Code

**方式一：plugin marketplace（最快）**

```
/plugin marketplace add Hayatelin/agent-skills-zh-CN
/plugin install agent-skills-zh-CN@agent-skills-zh-CN
```

**方式二：手动复制**

```bash
git clone https://github.com/Hayatelin/agent-skills-zh-CN.git
cp -r agent-skills-zh-CN/skills/* ~/.claude/skills/
```

Windows PowerShell：

```powershell
git clone https://github.com/Hayatelin/agent-skills-zh-CN.git
Copy-Item -Recurse agent-skills-zh-CN\skills\* $env:USERPROFILE\.claude\skills\
```

只想装其中几个？拷贝对应的文件夹就好，每个 skill 都是独立的：

```bash
cp -r agent-skills-zh-CN/skills/code-review-and-quality ~/.claude/skills/
cp -r agent-skills-zh-CN/skills/test-driven-development ~/.claude/skills/
```

### 其他 agent

| 工具 | 放置位置 |
|---|---|
| Cursor | `.cursor/skills/` |
| Codex | `~/.codex/skills/` |
| Gemini CLI | `~/.gemini/skills/` |
| Windsurf | `.windsurf/skills/` |
| GitHub Copilot | `.github/skills/` |
| Cline | `.clinerules/skills/` |

---

## 怎么用

大部分时候你不用做什么——skill 会依照你正在做的事自动触发。你说“帮我设计这个 API”，`api-and-interface-design` 就会启动；你说“这段要 review”，`code-review-and-quality` 就会接手。

想手动指定的话，直接讲 skill 名称：

```
用 test-driven-development 的方式做这个功能
按 code-review-and-quality 审查这个 PR
用 idea-refine 帮我把这个想法打磨清楚
```

---

## 关于这个简中版

**完整翻译，没有摘要。** 24 个 skill 共 27 个文件、约 7000 行，逐行对照翻译，章节数、表格数、代码区块数与原文完全一致。

**中英夹杂是刻意的。** 中文工程圈本来就这样讲话。“review 这个 PR”比“审查这个合并请求”自然，`commit`、`merge`、`deploy`、`lint`、`build` 这类词保留英文；“依赖包”、“重构”、“异步”这类有稳定中译的则用中文。全篇术语一致。

**要被拷贝使用的内容不翻。** 代码、YAML、指令、review checklist 模板、给 agent 的 prompt 范例——这些是要直接被拿去用的，翻了就坏了。只有代码里的说明性注释会翻成中文。

**触发词中英并存。** frontmatter 的 description 翻成中文，但原文的英文触发情境语句完整保留，两种语言都能触发。

**专有概念保留原文加注。** Chesterton's Fence（切斯特顿的栅栏）、The Beyoncé Rule（碧昂丝法则）、DAMP、Shift Left 这类有典故的词，保留英文并附中译，方便你进一步查资料。

---

## 授权与致谢

MIT License。

- 原项目：[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) © 2025 Addy Osmani — 所有工程方法论的内容都是他的功劳
- 简体中文本地化：© 2026 [VictorLin](https://github.com/Hayatelin)

觉得好用的话，请优先去给[原项目](https://github.com/addyosmani/agent-skills)一颗星。

翻译有问题、用词不顺、或发现漏译，欢迎开 issue 或送 PR。
