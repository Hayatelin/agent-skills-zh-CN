---
name: source-driven-development
description: 让每个实现决策都有官方文档为依据。Use when you want authoritative, source-cited code free from outdated patterns. Use when building with any framework or library where correctness matters.
---

# Source-Driven Development

## 概观

每个牵涉特定框架的代码决策，都必须有官方文档背书。不要凭记忆实现——去查证、附出处，让用户看得到你的来源。训练数据会过期、API 会被废弃、最佳实践会演进。这个 skill 确保用户拿到的代码值得信任，因为每个模式都能追溯到一个他们自己查得到的权威来源。

## 使用时机

- 用户希望代码遵循某个框架当前的最佳实践
- 在写样板程序、starter code，或会被整个项目拷贝沿用的模式
- 用户明确要求“有文档依据”、“已验证”或“正确”的实现
- 实现那些“框架建议做法很重要”的功能（表单、路由、数据抓取、状态管理、验证）
- 审查或改进使用了框架特定模式的代码
- 任何你正要凭记忆写出框架特定代码的时候

**不该用的时机：**

- 正确性不取决于特定版本（重命名变量、修错字、搬移文件）
- 跨版本行为都一样的纯逻辑（循环、条件判断、数据结构）
- 用户明确表示要速度不要查证（“先快速做一下就好”）

## 流程

```
DETECT ──→ FETCH ──→ IMPLEMENT ──→ CITE
  │          │           │            │
  ▼          ▼           ▼            ▼
 What       Get the    Follow the   Show your
 stack?     relevant   documented   sources
            docs       patterns
```

### 步骤 1：侦测技术栈与版本

读取项目的依赖包文件，找出确切版本：

```
package.json    → Node/React/Vue/Angular/Svelte
composer.json   → PHP/Symfony/Laravel
requirements.txt / pyproject.toml → Python/Django/Flask
go.mod          → Go
Cargo.toml      → Rust
Gemfile         → Ruby/Rails
```

明确讲出你查到什么：

```
STACK DETECTED:
- React 19.1.0（来自 package.json）
- Vite 6.2.0
- Tailwind CSS 4.0.3
→ 正在抓取相关模式的官方文档。
```

如果版本信息缺失或不明确，**就去问用户**。不要猜——版本决定了哪一种写法才是正确的。

### 步骤 2：抓取官方文档

抓取你正在实现的那个功能所对应的具体文档页面。不是首页，也不是整份文档——是相关的那一页。

**来源优先序（依权威性排列）：**

| 优先序 | 来源 | 范例 |
|----------|--------|---------|
| 1 | 官方文档 | react.dev、docs.djangoproject.com、symfony.com/doc |
| 2 | 官方博客 / changelog | react.dev/blog、nextjs.org/blog |
| 3 | Web 标准参考资料 | MDN、web.dev、html.spec.whatwg.org |
| 4 | 浏览器／runtime 兼容性 | caniuse.com、node.green |

**不具权威性——绝不可当成主要来源引用：**

- Stack Overflow 上的回答
- 博客文章或教学（就算很红也一样）
- AI 生成的文档或摘要
- 你自己的训练数据（这正是重点所在——去查证它）

**抓取时要精准：**

```
BAD:  抓 React 首页
GOOD: 抓 react.dev/reference/react/useActionState

BAD:  搜索 "django authentication best practices"
GOOD: 抓 docs.djangoproject.com/en/6.0/topics/auth/
```

抓完之后，把关键模式截取出来，并留意任何废弃警告或迁移指引。

当官方来源彼此冲突时（例如迁移指南和 API reference 讲的不一样），要把这个落差摊开给用户看，并针对侦测到的版本实际验证哪一种写法真的可行。

### 步骤 3：照文档记载的模式实现

写出来的代码要跟文档展示的一致：

- 使用文档里的 API 签章，不是凭记忆
- 如果文档展示了新做法，就用新做法
- 如果文档标示某个模式已废弃，就不要用那个废弃版本
- 如果文档没有涵盖某件事，就标记为未经查证

**当文档与项目既有代码冲突时：**

```
CONFLICT DETECTED:
既有 codebase 用 useState 处理表单的 loading 状态，
但 React 19 文档针对这个模式建议使用 useActionState。
（来源：react.dev/reference/react/useActionState）

Options:
A) 采用现代写法（useActionState）—— 与当前文档一致
B) 沿用既有代码（useState）—— 与 codebase 一致
→ 你偏好哪一种做法？
```

把冲突摊开来。不要默默挑一边。

### 步骤 4：附上你的出处

每个框架特定模式都要附引用。用户必须有办法查证每一个决策。

**写在代码注释里：**

```typescript
// React 19 的表单处理，使用 useActionState
// 来源：https://react.dev/reference/react/useActionState#usage
const [state, formAction, isPending] = useActionState(submitOrder, initialState);
```

**写在对话里：**

```
表单送出状态我用 useActionState，而不是手动的 useState。
React 19 已用这个 hook 取代了手动的
isPending/setIsPending 模式。

来源：https://react.dev/blog/2024/12/05/react-19#actions
"useTransition now supports async functions [...] to handle
pending states automatically"
```

**引用规则：**

- 用完整 URL，不要用短网址
- 尽可能用带 anchor 的深层链接（例如用 `/useActionState#usage` 而非 `/useActionState`）——文档改版重整时，anchor 比顶层页面更容易存活
- 当某个决策不是那么直觉时，把相关段落原文引出来佐证
- 推荐平台原生功能时，附上浏览器／runtime 支持度数据
- 如果你找不到某个模式的文档，就明讲：

```
UNVERIFIED: 我找不到这个模式的官方文档。
以下内容基于训练数据，可能已经过时。
上正式环境前请自行查证。
```

老实承认哪些没查证到，比虚假的自信有价值得多。

## 常见的自我合理化

| 自我合理化 | 现实 |
|---|---|
| “这个 API 我很有把握” | 有把握不等于有证据。训练数据里充满了看起来正确、但在当前版本会爆掉的过时写法。去查证。 |
| “抓文档很浪费 token” | 幻觉出一个 API 浪费得更多。用户调试一小时，才发现函数签章早就改了。抓一次文个文件可以省下好几小时的重工。 |
| “文档里不会有我要的东西” | 如果文档没涵盖，那本身就是有价值的信息——代表这个模式可能并非官方推荐做法。 |
| “我就顺便提一下它可能过时了” | 免责声明没有帮助。要嘛去查证并附出处，要嘛清楚标记为未经查证。含糊带过是最糟的选项。 |
| “这是简单任务，不用查” | 用错模式的简单任务会变成模板。用户会把你那个已废弃的表单处理器拷贝到十个组件里，然后才发现有现代做法。 |

## 危险信号

- 写框架特定代码却没有查该版本的文档
- 谈到某个 API 时说“我相信”或“我觉得”，而不是附上出处
- 实现某个模式却不知道它适用于哪个版本
- 引用 Stack Overflow 或博客文章，而非官方文档
- 因为训练数据里有，就使用已废弃的 API
- 实现前没有先读 `package.json` / 依赖包文件
- 交付的代码中，框架特定决策没有附上出处
- 只需要一页时却去抓整个文档网站

## 验证

用 source-driven development 实现完之后：

- [ ] 框架与函数库版本已从依赖包文件中确认
- [ ] 框架特定模式都已抓取官方文档
- [ ] 所有来源都是官方文档，不是博客文章或训练数据
- [ ] 代码遵循当前版本文档所展示的模式
- [ ] 非琐碎的决策都附有完整 URL 的出处引用
- [ ] 没有使用任何已废弃的 API（已对照迁移指南确认）
- [ ] 文档与既有代码之间的冲突都已摊开给用户
- [ ] 任何无法查证的内容都已明确标记为未经查证
