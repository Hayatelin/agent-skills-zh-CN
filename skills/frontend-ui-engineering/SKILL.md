---
name: frontend-ui-engineering
description: 打造 production 质量、无障碍、响应式的用户接口。适用于创建或修改接口与页面、创建组件、实现版面、符合 WCAG 无障碍要求、管理状态，或当产出需要具备 production 质感、而非一眼就看出是 AI 生成的时候。Use when building or modifying interfaces and pages, creating components, implementing layouts, meeting WCAG accessibility requirements, managing state, or when the output needs to look and feel production-quality rather than AI-generated.
---

# 前端 UI 工程

## 总览

打造无障碍、高性能、视觉上精致的 production 质量用户接口。目标是让 UI 看起来像一流公司里具备设计素养的工程师做出来的——而不是 AI 生成的。这代表要真正遵循设计系统、落实无障碍、细心设计交互模式，并且杜绝千篇一律的“AI 美学”。

## 使用时机

- 创建新的 UI 组件或页面
- 修改既有的用户接口
- 实现响应式版面
- 加入交互或状态管理
- 修复视觉或 UX 问题

## 组件架构

### 文件结构

与组件相关的东西全部放在一起（colocate）：

```
src/components/
  TaskList/
    TaskList.tsx          # 组件实现
    TaskList.test.tsx     # 测试
    TaskList.stories.tsx  # Storybook stories（如有使用）
    use-task-list.ts      # 自订 hook（状态较复杂时）
    types.ts              # 组件专属类型（需要时）
```

### 组件模式

**优先用组合（composition），不要堆设置（configuration）：**

```tsx
// 好：可组合
<Card>
  <CardHeader>
    <CardTitle>Tasks</CardTitle>
  </CardHeader>
  <CardBody>
    <TaskList tasks={tasks} />
  </CardBody>
</Card>

// 避免：过度设置
<Card
  title="Tasks"
  headerVariant="large"
  bodyPadding="md"
  content={<TaskList tasks={tasks} />}
/>
```

**让组件保持单一职责：**

```tsx
// 好：只做一件事
export function TaskItem({ task, onToggle, onDelete }: TaskItemProps) {
  return (
    <li className="flex items-center gap-3 p-3">
      <Checkbox checked={task.done} onChange={() => onToggle(task.id)} />
      <span className={task.done ? 'line-through text-muted' : ''}>{task.title}</span>
      <Button variant="ghost" size="sm" onClick={() => onDelete(task.id)}>
        <TrashIcon />
      </Button>
    </li>
  );
}
```

**把数据抓取和呈现分开：**

```tsx
// Container：负责数据
export function TaskListContainer() {
  const { tasks, isLoading, error } = useTasks();

  if (isLoading) return <TaskListSkeleton />;
  if (error) return <ErrorState message="Failed to load tasks" retry={refetch} />;
  if (tasks.length === 0) return <EmptyState message="No tasks yet" />;

  return <TaskList tasks={tasks} />;
}

// Presentation：负责渲染
export function TaskList({ tasks }: { tasks: Task[] }) {
  return (
    <ul role="list" className="divide-y">
      {tasks.map(task => <TaskItem key={task.id} task={task} />)}
    </ul>
  );
}
```

## 状态管理

**选择能解决问题的最简单做法：**

```
Local state (useState)           → 组件自身的 UI 状态
Lifted state                     → 2-3 个 sibling 组件之间共享
Context                          → 主题、auth、locale（读多写少）
URL state (searchParams)         → 筛选、分页、可分享的 UI 状态
Server state (React Query, SWR)  → 带缓存的远程数据
Global store (Zustand, Redux)    → 全 app 共享的复杂 client 状态
```

**避免 prop drilling 超过 3 层。** 如果 props 一路穿过根本用不到它们的组件，就该引入 context 或重整组件树。

## 遵循设计系统

### 避开 AI 美学

AI 生成的 UI 有一眼可辨的固定套路，全部都要避免：

| AI 缺省套路 | 为什么有问题 | Production 质量做法 |
|---|---|---|
| 什么都用紫色/靛蓝 | 模型缺省挑视觉上“安全”的色盘，让每个 app 长得一模一样 | 使用项目实际的色彩调色板 |
| 到处都是渐层 | 渐层增加视觉噪音，和多数设计系统相冲 | 平面色或符合设计系统的低调渐层 |
| 什么都圆角到底（rounded-2xl） | 圆角开到最大是在传达“友善”，却无视真实设计中圆角半径的层级 | 依设计系统使用一致的 border-radius |
| 制式 hero 区块 | 套模板的版面，和实际内容或用户需求毫无关联 | 内容优先的版面 |
| Lorem ipsum 式的文案 | 占位文本会掩盖真实内容才会暴露的版面问题（长度、换行、溢出） | 贴近真实的占位内容 |
| 到处塞超大 padding | 均一的大留白摧毁视觉层级，浪费屏幕空间 | 一致的间距尺度 |
| 罐头卡片网格 | 均一网格是版面上的偷懒，无视信息优先序与扫视动线 | 目的导向的版面 |
| 阴影堆满的设计 | 层层阴影堆出的立体感会和内容抢注意力，还拖慢低级设备的渲染 | 低调阴影或不用阴影，除非设计系统有规范 |

### 间距与版面

使用一致的间距尺度，不要自己发明数值：

```css
/* 依循尺度：0.25rem 为单位递增（或依项目规范） */
/* 好 */    padding: 1rem;      /* 16px */
/* 好 */    gap: 0.75rem;       /* 12px */
/* 不好 */  padding: 13px;      /* 不在任何尺度上 */
/* 不好 */  margin-top: 2.3rem; /* 不在任何尺度上 */
```

### 字体排版

尊重文本层级：

```
h1 → 页面标题（每页只有一个）
h2 → 区段标题
h3 → 子区段标题
body → 缺省内文
small → 次要/辅助文本
```

不要跳过标题层级，也不要把标题样式套在非标题内容上。

### 色彩

- 使用语意化色彩 token：`text-primary`、`bg-surface`、`border-default`——不要直接写 hex 值
- 确保足够的对比度（一般文本 4.5:1，大字 3:1）
- 不要只靠颜色传达信息（同时使用图标、文本或纹理）

## 无障碍（WCAG 2.1 AA）

每个组件都必须符合以下标准：

### 键盘导览

```tsx
// 每个交互元素都必须可用键盘操作
<button onClick={handleClick}>Click me</button>        // ✓ 缺省即可 focus
<div onClick={handleClick}>Click me</div>               // ✗ 无法 focus
<div role="button" tabIndex={0} onClick={handleClick}    // ✓ 但优先用 <button>
     onKeyDown={e => {
       if (e.key === 'Enter') handleClick();
       if (e.key === ' ') e.preventDefault();
     }}
     onKeyUp={e => {
       if (e.key === ' ') handleClick();
     }}>
  Click me
</div>
```

### ARIA 标签

```tsx
// 为没有可见文本的交互元素加上标签
<button aria-label="Close dialog"><XIcon /></button>

// 为表单输入加上标签
<label htmlFor="email">Email</label>
<input id="email" type="email" />

// 没有可见 label 时改用 aria-label
<input aria-label="Search tasks" type="search" />
```

### Focus 管理

```tsx
// 内容变化时移动 focus
function Dialog({ isOpen, onClose }: DialogProps) {
  const closeRef = useRef<HTMLButtonElement>(null);

  useEffect(() => {
    if (isOpen) closeRef.current?.focus();
  }, [isOpen]);

  // 打开时把 focus 困在 dialog 内
  return (
    <dialog open={isOpen}>
      <button ref={closeRef} onClick={onClose}>Close</button>
      {/* dialog 内容 */}
    </dialog>
  );
}
```

### 有意义的空状态与错误状态

```tsx
// 不要显示空白界面
function TaskList({ tasks }: { tasks: Task[] }) {
  if (tasks.length === 0) {
    return (
      <div role="status" className="text-center py-12">
        <TasksEmptyIcon className="mx-auto h-12 w-12 text-muted" />
        <h3 className="mt-2 text-sm font-medium">No tasks</h3>
        <p className="mt-1 text-sm text-muted">Get started by creating a new task.</p>
        <Button className="mt-4" onClick={onCreateTask}>Create Task</Button>
      </div>
    );
  }

  return <ul role="list">...</ul>;
}
```

## 响应式设计

移动设备优先，再往上扩展：

```tsx
// Tailwind：mobile-first 响应式
<div className="
  grid grid-cols-1      /* Mobile：单栏 */
  sm:grid-cols-2        /* Small：2 栏 */
  lg:grid-cols-3        /* Large：3 栏 */
  gap-4
">
```

在这些断点测试：320px、768px、1024px、1440px。

## 加载与过场

```tsx
// Skeleton 加载（内容区不要用 spinner）
function TaskListSkeleton() {
  return (
    <div className="space-y-3" aria-busy="true" aria-label="Loading tasks">
      {Array.from({ length: 3 }).map((_, i) => (
        <div key={i} className="h-12 bg-muted animate-pulse rounded" />
      ))}
    </div>
  );
}

// Optimistic update 提升体感速度
function useToggleTask() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: toggleTask,
    onMutate: async (taskId) => {
      await queryClient.cancelQueries({ queryKey: ['tasks'] });
      const previous = queryClient.getQueryData(['tasks']);

      queryClient.setQueryData(['tasks'], (old: Task[]) =>
        old.map(t => t.id === taskId ? { ...t, done: !t.done } : t)
      );

      return { previous };
    },
    onError: (_err, _taskId, context) => {
      queryClient.setQueryData(['tasks'], context?.previous);
    },
  });
}
```

## 延伸阅读

详细的无障碍要求与测试工具，见 `references/accessibility-checklist.md`。

## 常见的合理化说词

| 合理化说词 | 现实 |
|---|---|
| “无障碍是加分项” | 在许多司法管辖区它是法律要求，同时也是工程质量标准。 |
| “响应式之后再做” | 事后补做响应式设计，难度是一开始就做的 3 倍。 |
| “设计还没定稿，先不管样式” | 用设计系统的默认值。没有样式的 UI 给 reviewer 的第一印象就是坏掉的。 |
| “这只是 prototype” | Prototype 终究会变成 production 代码。地基一开始就要打好。 |
| “AI 美学暂时先这样没关系” | 它传达的是低质量。从一开始就用项目实际的设计系统。 |

## 警讯

- 超过 200 行的组件（拆掉它）
- Inline style 或随意的像素值
- 缺少错误状态、加载状态或空状态
- 没有做键盘导览测试
- 只靠颜色表达状态（红/绿但没有文本或图标）
- 千篇一律的“AI 长相”（紫色渐层、超大卡片、罐头版面）

## 验证

UI 建好之后：

- [ ] 组件渲染时 console 没有错误
- [ ] 所有交互元素都能用键盘操作（用 Tab 走一遍整页）
- [ ] 屏幕阅读器能传达页面的内容与结构
- [ ] 响应式：在 320px、768px、1024px、1440px 都正常
- [ ] 加载、错误、空状态全都有处理
- [ ] 遵循项目的设计系统（间距、色彩、字体排版）
- [ ] 开发工具或 axe-core 没有无障碍警告
