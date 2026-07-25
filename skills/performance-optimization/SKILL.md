---
name: performance-optimization
description: 对前端、后端、查询与数据库进行应用程序性能优化。Use when performance requirements exist, when you suspect performance regressions, when Core Web Vitals or load times need improvement, when N+1 query patterns need fixing, or when profiling reveals bottlenecks.
---

# 性能优化

## 概观

先量测，再优化。没有量测的性能工作就是在猜——而猜测导致过早优化：增加了复杂度，却没改善真正重要的东西。先 profile、找出真正的瓶颈、修掉它、再量一次。只优化量测证明重要的部分。

## 使用时机

- 规格中有性能需求（加载时间预算、回应时间 SLA）
- 用户或监控反馈变慢
- Core Web Vitals 分数低于门槛
- 你怀疑某个变更引入了性能退化
- 建置处理大型数据集或高流量的功能

**不适用时机：**在有问题的证据之前不要优化。过早优化增加的复杂度，比它换来的性能更贵。

## Core Web Vitals 目标

| 指标 | 良好 | 待改进 | 不佳 |
|--------|------|-------------------|------|
| **LCP**（Largest Contentful Paint） | ≤ 2.5s | ≤ 4.0s | > 4.0s |
| **INP**（Interaction to Next Paint） | ≤ 200ms | ≤ 500ms | > 500ms |
| **CLS**（Cumulative Layout Shift） | ≤ 0.1 | ≤ 0.25 | > 0.25 |

## 优化工作流程

```
1. MEASURE  → 用真实数据创建基准线
2. IDENTIFY → 找出真正的瓶颈（不是想当然的那个）
3. FIX      → 针对该特定瓶颈处理
4. VERIFY   → 再量一次，确认有改善
5. GUARD    → 加上监控或测试防止回归
```

### 步骤 1：量测

两种互补的方法——两者都要用：

- **合成量测（Lighthouse、DevTools Performance 分页）：**条件受控、可重现。最适合 CI 回归侦测与隔离特定问题。
- **RUM（web-vitals 函数库、CrUX）：**真实用户在真实条件下的数据。要验证修正确实改善了用户体验，非它不可。

**前端：**
```bash
# 合成量测：Chrome DevTools 的 Lighthouse（或 CI）
# Chrome DevTools → Performance 分页 → Record
# Chrome DevTools MCP → Performance trace

# RUM：代码中使用 Web Vitals 函数库
import { onLCP, onINP, onCLS } from 'web-vitals';

onLCP(console.log);
onINP(console.log);
onCLS(console.log);
```

**后端：**
```bash
# 回应时间日志
# 应用程序性能监控（APM）
# 带时间信息的数据库查询日志

# 简单计时
console.time('db-query');
const result = await db.query(...);
console.timeEnd('db-query');
```

### 从哪里开始量测

用症状决定先量什么：

```
什么变慢了？
├── 首次页面加载
│   ├── Bundle 太大？ --> 量 bundle 大小、检查 code splitting
│   ├── 服务器回应慢？ --> 在 DevTools Network waterfall 量 TTFB
│   │   ├── DNS 很久？ --> 为已知 origin 加 dns-prefetch / preconnect
│   │   ├── TCP/TLS 很久？ --> 激活 HTTP/2、检查 edge 部署、keep-alive
│   │   └── Waiting（服务器）很久？ --> profile 后端、检查查询与缓存
│   └── 阻挡渲染的资源？ --> 检查 network waterfall 中的 CSS/JS 阻挡
├── 交互感觉卡顿
│   ├── 点击时 UI 冻结？ --> profile 主线程，找 long task（>50ms）
│   ├── 表单输入延迟？ --> 检查 re-render、controlled component 的负担
│   └── 动画掉格？ --> 检查 layout thrashing、强制 reflow
├── 导航后的页面
│   ├── 数据加载中？ --> 量 API 回应时间、检查瀑布式请求链
│   └── 客户端渲染？ --> profile 组件渲染时间、检查 N+1 fetch
└── 后端 / API
    ├── 单一 endpoint 慢？ --> profile 数据库查询、检查索引
    ├── 所有 endpoint 都慢？ --> 检查连接池、内存、CPU
    └── 间歇性变慢？ --> 检查锁竞争、GC 暂停、外部依赖
```

### 步骤 2：找出瓶颈

依类别列出常见瓶颈：

**前端：**

| 症状 | 可能原因 | 调查方式 |
|---------|-------------|---------------|
| LCP 慢 | 大图、阻挡渲染的资源、服务器慢 | 检查 network waterfall、图片大小 |
| CLS 高 | 图片没设尺寸、晚加载的内容、字体位移 | 检查 layout shift attribution |
| INP 差 | 主线程上的重 JavaScript、大量 DOM 更新 | 检查 Performance trace 中的 long task |
| 初始加载慢 | Bundle 太大、网络请求太多 | 检查 bundle 大小、code splitting |

**后端：**

| 症状 | 可能原因 | 调查方式 |
|---------|-------------|---------------|
| API 回应慢 | N+1 查询、缺索引、未优化的查询 | 检查数据库查询日志 |
| 内存持续成长 | 泄漏的参照、无上限的缓存、过大的 payload | Heap snapshot 分析 |
| CPU 突波 | 同步的重运算、regex 回溯 | CPU profiling |
| 高延迟 | 缺缓存、重复运算、网络跳数 | 对整个堆栈做请求追踪 |

### 步骤 3：修正常见反模式

#### N+1 查询（后端）

```typescript
// 坏例子：N+1——每个 task 为了 owner 各查一次
const tasks = await db.tasks.findMany();
for (const task of tasks) {
  task.owner = await db.users.findUnique({ where: { id: task.ownerId } });
}

// 好例子：单一查询加 join/include
const tasks = await db.tasks.findMany({
  include: { owner: true },
});
```

#### 无上限的数据获取

```typescript
// 坏例子：捞出所有纪录
const allTasks = await db.tasks.findMany();

// 好例子：分页加上限
const tasks = await db.tasks.findMany({
  take: 20,
  skip: (page - 1) * 20,
  orderBy: { createdAt: 'desc' },
});
```

#### 缺少图片优化（前端）

```html
<!-- 坏例子：没有尺寸、没有格式优化 -->
<img src="/hero.jpg" />

<!-- 好例子：Hero / LCP 图片——art direction + 分辨率切换、高优先度 -->
<!--
  两种技巧并用：
  - Art direction（media）：每个 breakpoint 不同的裁切／构图
  - 分辨率切换（srcset + sizes）：依屏幕密度给对的文件大小
-->
<picture>
  <!-- 移动版：直式裁切（8:10） -->
  <source
    media="(max-width: 767px)"
    srcset="/hero-mobile-400.avif 400w, /hero-mobile-800.avif 800w"
    sizes="100vw"
    width="800"
    height="1000"
    type="image/avif"
  />
  <source
    media="(max-width: 767px)"
    srcset="/hero-mobile-400.webp 400w, /hero-mobile-800.webp 800w"
    sizes="100vw"
    width="800"
    height="1000"
    type="image/webp"
  />
  <!-- 桌面版：横式裁切（2:1） -->
  <source
    srcset="/hero-800.avif 800w, /hero-1200.avif 1200w, /hero-1600.avif 1600w"
    sizes="(max-width: 1200px) 100vw, 1200px"
    width="1200"
    height="600"
    type="image/avif"
  />
  <source
    srcset="/hero-800.webp 800w, /hero-1200.webp 1200w, /hero-1600.webp 1600w"
    sizes="(max-width: 1200px) 100vw, 1200px"
    width="1200"
    height="600"
    type="image/webp"
  />
  <img
    src="/hero-desktop.jpg"
    width="1200"
    height="600"
    fetchpriority="high"
    alt="Hero image description"
  />
</picture>

<!-- 好例子：首屏以下的图片——lazy load + 异步解码 -->
<img
  src="/content.webp"
  width="800"
  height="400"
  loading="lazy"
  decoding="async"
  alt="Content image description"
/>
```

#### 不必要的 re-render（React）

```tsx
// 坏例子：每次 render 都创建新对象，导致子组件跟着 re-render
function TaskList() {
  return <TaskFilters options={{ sortBy: 'date', order: 'desc' }} />;
}

// 好例子：稳定的参照
const DEFAULT_OPTIONS = { sortBy: 'date', order: 'desc' } as const;
function TaskList() {
  return <TaskFilters options={DEFAULT_OPTIONS} />;
}

// 昂贵的组件用 React.memo
const TaskItem = React.memo(function TaskItem({ task }: Props) {
  return <div>{/* 昂贵的渲染 */}</div>;
});

// 昂贵的计算用 useMemo
function TaskStats({ tasks }: Props) {
  const stats = useMemo(() => calculateStats(tasks), [tasks]);
  return <div>{stats.completed} / {stats.total}</div>;
}
```

#### Bundle 太大

```typescript
// 现代 bundler（Vite、webpack 5+）会自动对 named import 做 tree-shaking，
// 前提是该依赖包出货 ESM 且在 package.json 标了 `sideEffects: false`。
// 改 import 写法前先 profile——真正的收益来自 splitting 和 lazy loading。

// 好例子：重量级、少用的功能用动态 import
const ChartLibrary = lazy(() => import('./ChartLibrary'));

// 好例子：以 Suspense 包住的 route 层级 code splitting
const SettingsPage = lazy(() => import('./pages/Settings'));

function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <SettingsPage />
    </Suspense>
  );
}
```

#### 缺少缓存（后端）

```typescript
// 缓存常读、少变的数据
const CACHE_TTL = 5 * 60 * 1000; // 5 分钟
let cachedConfig: AppConfig | null = null;
let cacheExpiry = 0;

async function getAppConfig(): Promise<AppConfig> {
  if (cachedConfig && Date.now() < cacheExpiry) {
    return cachedConfig;
  }
  cachedConfig = await db.config.findFirst();
  cacheExpiry = Date.now() + CACHE_TTL;
  return cachedConfig;
}

// 静态资产的 HTTP 缓存 header
app.use('/static', express.static('public', {
  maxAge: '1y',           // 缓存一年
  immutable: true,        // 永不重新验证（文件名要带 content hash）
}));

// API 回应的 Cache-Control
res.set('Cache-Control', 'public, max-age=300'); // 5 分钟
```

## 性能预算

设置预算并强制运行：

```
JavaScript bundle: < 200KB gzipped（初始加载）
CSS: < 50KB gzipped
Images: 每张 < 200KB（首屏内）
Fonts: 总计 < 100KB
API 回应时间: < 200ms（p95）
Time to Interactive: 4G 下 < 3.5s
Lighthouse Performance 分数: ≥ 90
```

**在 CI 强制运行：**
```bash
# Bundle 大小检查
npx bundlesize --config bundlesize.config.json

# Lighthouse CI
npx lhci autorun
```

## 延伸阅读

详细的性能检查清单、优化指令与反模式参考，见 `references/performance-checklist.md`。


## 常见的自我合理化

| 合理化说法 | 实际情况 |
|---|---|
| “之后再优化” | 性能债会复利成长。明显的反模式现在就修，微优化才延后。 |
| “在我机器上很快” | 你的机器不是用户的机器。在有代表性的硬件与网络上 profile。 |
| “这个优化很明显” | 没量测就是不知道。先 profile。 |
| “用户感觉不到 100ms” | 研究显示 100ms 的延迟会影响转换率。用户比你想的敏感。 |
| “框架会处理性能” | 框架能预防一些问题，但修不了 N+1 查询或过大的 bundle。 |

## 警讯

- 没有 profiling 数据佐证的优化
- 数据获取中的 N+1 查询模式
- 没有分页的列表 endpoint
- 没设尺寸、没 lazy loading、没响应式大小的图片
- Bundle 大小无人审查地持续成长
- 正式环境没有性能监控
- 到处都是 `React.memo` 和 `useMemo`（滥用和不用一样糟）

## 验证

任何性能相关变更之后：

- [ ] 有改动前后的量测数据（具体数字）
- [ ] 已找出并处理该特定瓶颈
- [ ] Core Web Vitals 落在“良好”门槛内
- [ ] Bundle 大小没有显著增加
- [ ] 新的数据获取代码没有 N+1 查询
- [ ] 性能预算在 CI 通过（若有设置）
- [ ] 既有测试仍通过（优化没有破坏行为）
