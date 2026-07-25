---
name: documentation-and-adrs
description: 记录决策与文档。Use when making architectural decisions, changing public APIs, shipping features, or when you need to record context that future engineers and agents will need to understand the codebase.
---

# 文档与 ADR

## 概观

要记录的是决策，不只是代码。最有价值的文档捕捉的是*为什么*——导致某个决策的脉络、限制与取舍。代码呈现*做了什么*；文档解释*为什么这样做*以及*考虑过哪些替代方案*。这些脉络对未来在这个 codebase 工作的人和 agent 都不可或缺。

## 使用时机

- 做出重大架构决策
- 在多个相互竞争的做法之间抉择
- 添加或变更公开 API
- 出货一个改变用户可见行为的功能
- 让新团队成员（或 agent）上手项目
- 发现自己一再解释同一件事的时候

**不适用的时机：** 不要为显而易见的代码写文档。不要加只是复述代码的注释。不要为用完即丢的 prototype 写文档。

## 架构决策纪录（ADR）

ADR 记录重大技术决策背后的推理，是你能写的价值最高的文档。

### 何时该写 ADR

- 选择框架、程序库或重大依赖包
- 设计数据模型或数据库 schema
- 选定身分验证策略
- 决定 API 架构（REST vs. GraphQL vs. tRPC）
- 在 build 工具、托管平台或基础设施之间选择
- 任何反悔代价高昂的决策

### 先比照既有惯例

创建 ADR 前，先查看 repository 里可得的脉络，找出既定惯例——既有的 ADR、项目指示，以及 ADR 相关的设置或工具（例如 `.adr-dir` 文件）。既定惯例优先于下方的默认值。要比照：

- **位置与格式**——例如 `docs/adr/*.md`、`Documentation/Decisions/*.rst`、MADR 版型，或 `adr-tools` 的配置。沿用既有的目录、扩展名与标记语言（Markdown vs reStructuredText）。
- **编号与命名**——接续既有的序号与文件名模式（`ADR-004-Title.rst`、`0004-title.md`……）；不要从 001 重新开始，也不要引入第二套规则。
- **章节标题**——沿用项目既有的标题组合，不要硬套本模板的。

若手上的证据互相冲突，把冲突摊开来，不要默默引入另一套规则。只有在确定没有任何惯例可循时，才套用下方的默认值。

### ADR 模板

ADR 存放在 `docs/decisions/`，采循序编号（除非项目已使用其他位置——见上文）：

```markdown
# ADR-001：主数据库采用 PostgreSQL

## 状态
Accepted | Superseded by ADR-XXX | Deprecated

## 日期
2025-01-15

## 脉络
任务管理应用需要一个主数据库。关键需求：
- 关联式数据模型（用户、任务、团队及其关联）
- 任务状态变更需要 ACID 交易
- 支持任务内容的全文检索
- 有代管托管方案（团队小、维运量能有限）

## 决策
使用 PostgreSQL，搭配 Prisma ORM。

## 考虑过的替代方案

### MongoDB
- 优点：schema 弹性，容易起步
- 缺点：我们的数据本质上是关联式的；得手动管理关联
- 否决：把关联式数据放进文档型数据库，会导致复杂的 join 或数据重复

### SQLite
- 优点：零设置、内嵌式、读取快
- 缺点：并发写入支持有限，production 没有代管托管方案
- 否决：不适合 production 环境的多用户 web 应用

### MySQL
- 优点：成熟、支持广
- 缺点：PostgreSQL 的 JSON 支持、全文检索与生态系工具都更好
- 否决：就我们的功能需求而言，PostgreSQL 更合适

## 后果
- Prisma 提供类型安全的数据库访问与 migration 管理
- 可以用 PostgreSQL 的全文检索，不必另外加 Elasticsearch
- 团队需要 PostgreSQL 知识（常见技能，风险低）
- 托管于代管服务（Supabase、Neon 或 RDS）
```

### ADR 生命周期

```
PROPOSED → ACCEPTED →（SUPERSEDED 或 DEPRECATED）
```

- **不要删除旧 ADR。** 它们保存了历史脉络。
- 决策改变时，写一份新的 ADR 引用并取代（supersede）旧的那份。

## 行内文档

### 何时该写注释

注释要写*为什么*，不是*做什么*：

```typescript
// 坏：复述代码
// 计数器加 1
counter += 1;

// 好：解释不明显的意图
// rate limit 采滑动窗口——在窗口边界重置计数器，
// 而非固定调度，以防止在窗口交界处的突发攻击
if (now - windowStart > WINDOW_SIZE_MS) {
  counter = 0;
  windowStart = now;
}
```

### 何时不该写注释

```typescript
// 不要为不言自明的代码写注释
function calculateTotal(items: CartItem[]): number {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0);
}

// 不要为“现在就该做掉”的事留 TODO 注释
// TODO: add error handling  ← 直接加上去

// 不要留下注释掉的代码
// const oldImplementation = () => { ... }  ← 删掉，git 有历史纪录
```

### 记录已知地雷

```typescript
/**
 * 重要：此函数必须在第一次 render 之前调用。
 * 若在 hydration 之后才调用，会出现一瞬间的无样式内容，
 * 因为 SSR 期间拿不到 theme context。
 *
 * 完整设计理由见 ADR-003。
 */
export function initializeTheme(theme: Theme): void {
  // ...
}
```

## API 文档

公开 API（REST、GraphQL、程序库接口）的做法：

### 与类型并存的行内文档（TypeScript 首选）

```typescript
/**
 * 创建新任务。
 *
 * @param input - 任务创建数据（title 必填，description 选填）
 * @returns 创建完成的任务，含服务器产生的 ID 与时间戳
 * @throws {ValidationError} 当 title 为空或超过 200 字符
 * @throws {AuthenticationError} 当用户未通过身分验证
 *
 * @example
 * const task = await createTask({ title: 'Buy groceries' });
 * console.log(task.id); // "task_abc123"
 */
export async function createTask(input: CreateTaskInput): Promise<Task> {
  // ...
}
```

### REST API 用 OpenAPI / Swagger

```yaml
paths:
  /api/tasks:
    post:
      summary: Create a task
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateTaskInput'
      responses:
        '201':
          description: Task created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Task'
        '422':
          description: Validation error
```

## README 结构

每个项目都该有一份涵盖以下内容的 README：

```markdown
# 项目名称

一段话说明这个项目在做什么。

## 快速开始
1. clone 这个 repo
2. 安装依赖包：`npm install`
3. 设置环境：`cp .env.example .env`
4. 启动开发服务器：`npm run dev`

## 指令
| 指令 | 说明 |
|---------|-------------|
| `npm run dev` | 启动开发服务器 |
| `npm test` | 运行测试 |
| `npm run build` | production build |
| `npm run lint` | 运行 linter |

## 架构
项目结构与关键设计决策的简要概观。
细节链接到 ADR。

## 贡献指南
如何贡献、代码规范、PR 流程。
```

## Changelog 维护

已出货的功能：

```markdown
# Changelog

## [1.2.0] - 2025-01-20
### Added
- 任务分享：用户可以与团队成员分享任务（#123）
- 任务指派的 email 通知（#124）

### Fixed
- 快速连点创建按钮时出现重复任务（#125）

### Changed
- 任务清单改为每页加载 50 笔（原为 20 笔），改善 UX（#126）
```

## 给 agent 的文档

针对 AI agent 的 context，需要特别考量：

- **CLAUDE.md / 规则文件**——把项目惯例写下来，agent 才会遵循
- **规格文件**——保持规格最新，agent 才会做出对的东西
- **ADR**——帮助 agent 理解过去为何这样决策（避免重新决策一次）
- **行内地雷注记**——防止 agent 掉进已知的坑

## 常见的自我合理化

| 合理化说法 | 现实 |
|---|---|
| “代码会自我说明” | 代码呈现的是“什么”。它不会说明“为什么”、否决了哪些替代方案、或受哪些限制约束。 |
| “等 API 稳定再写文档” | 有文档的 API 稳定得更快。文档是对设计的第一个测试。 |
| “没人看文档” | agent 会看。未来的工程师会看。三个月后的你自己也会看。 |
| “ADR 是额外负担” | 花 10 分钟写的 ADR，能省下六个月后为同一个决策吵两小时。 |
| “注释会过时” | 写“为什么”的注释很稳定。写“什么”的注释才会过时——所以只写前者。 |

## 警讯

- 架构决策没有留下书面理由
- 公开 API 没有文档或类型
- README 没有说明项目怎么跑起来
- 用注释掉的代码代替删除
- 放了好几周的 TODO 注释
- 有重大架构选择的项目却没有任何 ADR
- 文档只是复述代码，而非解释意图

## 验证

完成文档后：

- [ ] 所有重大架构决策都有 ADR
- [ ] README 涵盖快速开始、指令与架构概观
- [ ] API 函数有参数与返回类型的文档
- [ ] 已知地雷在关键位置有行内注记
- [ ] 没有残留注释掉的代码
- [ ] 规则文件（CLAUDE.md 等）保持最新且准确
