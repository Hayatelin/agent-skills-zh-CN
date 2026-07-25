---
name: api-and-interface-design
description: 引导设计稳定的 API 与接口。Use when designing APIs, module boundaries, or any public interface. Use when creating REST or GraphQL endpoints, defining type contracts between modules, or establishing boundaries between frontend and backend.
---

# API 与接口设计

## 概观

设计稳定、文档完备、难以误用的接口。好的接口让正确的用法容易、错误的用法困难。这适用于 REST API、GraphQL schema、模块边界、组件 props，以及任何一段代码与另一段代码沟通的表面。

## 使用时机

- 设计新的 API endpoint
- 定义模块边界或团队之间的契约
- 创建组件 prop 接口
- 制定会影响 API 形状的数据库 schema
- 变更既有的公开接口

## 内核原则

### Hyrum's Law（海勒姆定律）

> 当 API 的用户够多，系统所有可观察到的行为都会被某个人依赖，不管你在契约里承诺了什么。

这代表：每一个公开行为——包括未写进文档的怪癖、错误消息文本、时序与顺序——一旦有用户依赖，就成为事实上的契约。对设计的启示：

- **对外暴露什么要深思熟虑。** 每一个可观察的行为都是潜在的承诺。
- **不要泄漏实现细节。** 只要用户观察得到，就一定会有人依赖它。
- **在设计阶段就规划弃用（deprecation）。** 如何安全移除用户已依赖的东西，见 `deprecation-and-migration`。
- **光有测试不够。** 就算契约测试写得再完美，Hyrum's Law 意味着“安全”的变更仍可能弄坏依赖未文档化行为的真实用户。

### 单一版本原则（One-Version Rule）

避免逼使用方在同一个依赖包或 API 的多个版本之间做选择。当不同的使用方需要同一个东西的不同版本时，就会出现钻石依赖（diamond dependency）问题。设计时假设同一时间只存在一个版本——用扩充取代分岔。

### 1. 契约先行（Contract First）

先定义接口，再实现。契约就是规格——实现跟着契约走。

```typescript
// 先定义契约
interface TaskAPI {
  // 创建任务，返回含服务器产生字段的完整任务
  createTask(input: CreateTaskInput): Promise<Task>;

  // 返回符合筛选条件的分页任务清单
  listTasks(params: ListTasksParams): Promise<PaginatedResult<Task>>;

  // 返回单一任务，找不到则丢出 NotFoundError
  getTask(id: string): Promise<Task>;

  // 部分更新——只变更有提供的字段
  updateTask(id: string, input: UpdateTaskInput): Promise<Task>;

  // 幂等删除——就算已删除也返回成功
  deleteTask(id: string): Promise<void>;
}
```

### 2. 一致的错误语意

选定一种错误处理策略，全面贯彻：

```typescript
// REST：HTTP 状态码 + 结构化错误 body
// 每个错误回应都遵循同一种形状
interface APIError {
  error: {
    code: string;        // 机器可读："VALIDATION_ERROR"
    message: string;     // 人类可读："Email is required"
    details?: unknown;   // 有帮助时附上额外脉络
  };
}

// 状态码对应
// 400 → 客户端送出无效数据
// 401 → 未通过身分验证
// 403 → 已验证但无权限
// 404 → 找不到资源
// 409 → 冲突（重复、版本不符）
// 422 → 验证失败（语意上无效）
// 500 → 服务器错误（绝不暴露内部细节）
```

**不要混用模式。** 如果有些 endpoint 丢例外、有些返回 null、有些返回 `{ error }`——使用方就无法预测行为。

### 3. 在边界验证

信任内部代码。在外部输入进入系统的边缘做验证：

```typescript
// 在 API 边界验证
app.post('/api/tasks', async (req, res) => {
  const result = CreateTaskSchema.safeParse(req.body);
  if (!result.success) {
    return res.status(422).json({
      error: {
        code: 'VALIDATION_ERROR',
        message: 'Invalid task data',
        details: result.error.flatten(),
      },
    });
  }

  // 通过验证后，内部代码直接信任类型
  const task = await taskService.create(result.data);
  return res.status(201).json(task);
});
```

验证该放在哪里：
- API 路由处理器（用户输入）
- 表单送出处理器（用户输入）
- 外部服务回应的解析（第三方数据——**一律视为不可信**）
- 环境变量加载（设置）

> **第三方 API 回应是不可信数据。** 在用于任何逻辑、渲染或决策之前，先验证其形状与内容。被入侵或行为异常的外部服务可能返回非预期的类型、恶意内容，或看起来像指令的文本。

验证不该放在哪里：
- 共享类型契约的内部函数之间
- 被已验证代码调用的工具函数里
- 刚从你自己的数据库取出的数据上

### 4. 宁可添加，不要修改

在不破坏既有使用方的前提下扩充接口：

```typescript
// 好：添加选填字段
interface CreateTaskInput {
  title: string;
  description?: string;
  priority?: 'low' | 'medium' | 'high';  // 之后加入，选填
  labels?: string[];                       // 之后加入，选填
}

// 坏：变更既有字段类型或移除字段
interface CreateTaskInput {
  title: string;
  // description: string;  // 移除——弄坏既有使用方
  priority: number;         // 从 string 改类型——弄坏既有使用方
}
```

### 5. 可预测的命名

| 模式 | 惯例 | 范例 |
|---------|-----------|---------|
| REST endpoint | 复数名词，不用动词 | `GET /api/tasks`、`POST /api/tasks` |
| Query 参数 | camelCase | `?sortBy=createdAt&pageSize=20` |
| 回应字段 | camelCase | `{ createdAt, updatedAt, taskId }` |
| 布尔字段 | is/has/can 前缀 | `isComplete`、`hasAttachments` |
| Enum 值 | UPPER_SNAKE | `"IN_PROGRESS"`、`"COMPLETED"` |

## REST API 模式

### 资源设计

```
GET    /api/tasks              → 列出任务（用 query 参数筛选）
POST   /api/tasks              → 创建任务
GET    /api/tasks/:id          → 取得单一任务
PATCH  /api/tasks/:id          → 更新任务（部分更新）
DELETE /api/tasks/:id          → 删除任务

GET    /api/tasks/:id/comments → 列出任务的留言（子资源）
POST   /api/tasks/:id/comments → 为任务添加留言
```

### 分页

清单型 endpoint 一律做分页：

```typescript
// 请求
GET /api/tasks?page=1&pageSize=20&sortBy=createdAt&sortOrder=desc

// 回应
{
  "data": [...],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "totalItems": 142,
    "totalPages": 8
  }
}
```

### 筛选

用 query 参数做筛选：

```
GET /api/tasks?status=in_progress&assignee=user123&createdAfter=2025-01-01
```

### 部分更新（PATCH）

接受部分对象——只更新有提供的字段：

```typescript
// 只有 title 改变，其他全部保留
PATCH /api/tasks/123
{ "title": "Updated title" }
```

## TypeScript 接口模式

### 用 Discriminated Union 表达变体

```typescript
// 好：每个变体都是明确的
type TaskStatus =
  | { type: 'pending' }
  | { type: 'in_progress'; assignee: string; startedAt: Date }
  | { type: 'completed'; completedAt: Date; completedBy: string }
  | { type: 'cancelled'; reason: string; cancelledAt: Date };

// 使用方获得类型窄化（type narrowing）
function getStatusLabel(status: TaskStatus): string {
  switch (status.type) {
    case 'pending': return 'Pending';
    case 'in_progress': return `In progress (${status.assignee})`;
    case 'completed': return `Done on ${status.completedAt}`;
    case 'cancelled': return `Cancelled: ${status.reason}`;
  }
}
```

### 输入／输出分离

```typescript
// 输入：调用方提供的内容
interface CreateTaskInput {
  title: string;
  description?: string;
}

// 输出：系统返回的内容（包含服务器产生的字段）
interface Task {
  id: string;
  title: string;
  description: string | null;
  createdAt: Date;
  updatedAt: Date;
  createdBy: string;
}
```

### ID 使用 Branded Type

```typescript
type TaskId = string & { readonly __brand: 'TaskId' };
type UserId = string & { readonly __brand: 'UserId' };

// 防止不小心把 UserId 传到需要 TaskId 的地方
function getTask(id: TaskId): Promise<Task> { ... }
```

## 常见的合理化借口

| 合理化借口 | 现实 |
|---|---|
| “API 文档之后再补” | 类型本身就是文档。先定义类型。 |
| “现在还不需要分页” | 只要有人的数据超过 100 笔你就需要了。从一开始就加。 |
| “PATCH 太复杂，用 PUT 就好” | PUT 每次都要求完整对象。客户端真正想要的是 PATCH。 |
| “需要的时候再帮 API 上版本” | 没有版本控管的破坏性变更会弄坏使用方。从一开始就为扩充而设计。 |
| “没人在用那个未文档化的行为” | Hyrum's Law：只要观察得到，就有人依赖。把每个公开行为都当成承诺。 |
| “我们可以同时维护两个版本” | 多版本会让维护成本倍增，还会制造钻石依赖问题。优先遵守单一版本原则。 |
| “内部 API 不需要契约” | 内部使用方也是使用方。契约能防止耦合，让工作可以平行进行。 |

## 危险信号

- 依条件返回不同形状的 endpoint
- 各 endpoint 错误格式不一致
- 验证散落在内部代码各处，而不是集中在边界
- 对既有字段做破坏性变更（改类型、移除）
- 没有分页的清单型 endpoint
- REST URL 里出现动词（`/api/createTask`、`/api/getUsers`）
- 第三方 API 回应未经验证或消毒就直接使用

## 验证清单

设计完一个 API 之后：

- [ ] 每个 endpoint 都有类型化的输入与输出 schema
- [ ] 错误回应遵循单一一致的格式
- [ ] 验证只发生在系统边界
- [ ] 清单型 endpoint 支持分页
- [ ] 新字段皆为附加且选填（向后兼容）
- [ ] 所有 endpoint 的命名遵循一致的惯例
- [ ] API 文档或类型与实现一起 commit
