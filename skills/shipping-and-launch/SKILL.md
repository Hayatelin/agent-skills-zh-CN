---
name: shipping-and-launch
description: 为正式上线做好准备。适用于准备部署到 production、需要上线前检查清单、建置监控、规划分阶段发布，或需要回滚策略的时候。Use when preparing to deploy to production. Use when you need a pre-launch checklist, when setting up monitoring, when planning a staged rollout, or when you need a rollback strategy.
---

# 出货与上线（Shipping and Launch）

## 概观

有信心地出货。目标不只是把东西部署上去——而是安全地部署：监控就位、回滚方案备妥、清楚知道成功长什么样子。每一次上线都应该是可逆的、可观测的、渐进的。

## 适用时机

- 第一次把功能部署到 production
- 对用户发布重大变更
- 迁移数据或基础设施
- 开放 beta 或早期访问计划
- 任何带有风险的部署（其实每一次都是）

## 上线前检查清单

### 代码质量

- [ ] 所有测试通过（unit、integration、e2e）
- [ ] build 成功且没有警告
- [ ] lint 与类型检查通过
- [ ] 代码已审查并核准
- [ ] 没有应该在上线前解决的 TODO 注释
- [ ] production 代码中没有残留 `console.log` 调试语句
- [ ] 错误处理涵盖可预期的失败模式

### 资安

- [ ] 代码与版本控制中没有任何 secret
- [ ] `npm audit` 没有 critical 或 high 等级的弱点
- [ ] 所有面向用户的 endpoint 都有输入验证
- [ ] 身分验证（authentication）与授权（authorization）检查已就位
- [ ] 资安标头已设置（CSP、HSTS 等）
- [ ] 身分验证相关 endpoint 有 rate limiting
- [ ] CORS 设置为特定来源（不是通配符）

### 性能

- [ ] Core Web Vitals 落在“Good”门槛内
- [ ] 关键路径上没有 N+1 查询
- [ ] 图片已优化（压缩、响应式尺寸、lazy loading）
- [ ] bundle 大小在预算内
- [ ] 数据库查询有适当的索引
- [ ] 静态资源与重复查询已设置缓存

### 无障碍

- [ ] 所有交互元素都能用键盘操作
- [ ] 屏幕阅读器能正确传达页面内容与结构
- [ ] 色彩对比符合 WCAG 2.1 AA（文本 4.5:1）
- [ ] modal 与动态内容的焦点管理正确
- [ ] 错误消息描述清楚，且与表单字段正确关联
- [ ] axe-core 或 Lighthouse 没有无障碍警告

### 基础设施

- [ ] production 的环境变量已设置
- [ ] 数据库 migration 已套用（或准备好套用）
- [ ] DNS 与 SSL 已设置
- [ ] 静态资源已设置 CDN
- [ ] 日志与错误反馈已设置
- [ ] health check endpoint 存在且有回应

### 文档

- [ ] README 已更新任何新的环境建置需求
- [ ] API 文档为最新状态
- [ ] 架构决策都已写成 ADR
- [ ] Changelog 已更新
- [ ] 面向用户的文档已更新（如适用）

## Feature Flag 策略

把功能藏在 feature flag 后面出货，让“部署”与“发布”脱钩：

```typescript
// 检查 feature flag
const flags = await getFeatureFlags(userId);

if (flags.taskSharing) {
  // 新功能：任务分享
  return <TaskSharingPanel task={task} />;
}

// 缺省：维持既有行为
return null;
```

**Feature flag 生命周期：**

```
1. DEPLOY（flag 关闭）       → 代码已在 production，但尚未激活
2. ENABLE（团队/beta）       → 在 production 环境做内部测试
3. GRADUAL ROLLOUT          → 5% → 25% → 50% → 100% 的用户
4. MONITOR（每个阶段）       → 观察错误率、性能、用户回馈
5. CLEAN UP                 → 全量发布后移除 flag 与失效的程序路径
```

**规则：**
- 每个 feature flag 都要有负责人与到期日
- 全量发布后两周内把 flag 清掉
- 不要嵌套使用 feature flag（组合数会指数成长）
- CI 要同时测试 flag 开与关两种状态

## 分阶段发布

### 发布顺序

```
1. DEPLOY 到 staging
   └── 在 staging 环境跑完整测试包
   └── 手动 smoke test 关键流程

2. DEPLOY 到 production（feature flag 关闭）
   └── 确认部署成功（health check）
   └── 检查错误监控（没有新错误）

3. ENABLE 给团队（对内部用户打开 flag）
   └── 团队在 production 实际使用该功能
   └── 24 小时监控窗口

4. CANARY 金丝雀发布（对 5% 用户打开 flag）
   └── 监控错误率、延迟、用户行为
   └── 比较指标：canary vs. 基准线
   └── 24-48 小时监控窗口
   └── 所有门槛都通过才前进（见下表）

5. GRADUAL 逐步扩大（25% -> 50% -> 100%）
   └── 每一步做同样的监控
   └── 随时可以退回前一个百分比

6. FULL 全量发布（对所有用户打开 flag）
   └── 监控一周
   └── 清理 feature flag
```

### 发布决策门槛

用这些门槛决定每个阶段要前进、暂停还是回滚：

| 指标 | 前进（绿灯） | 暂停并调查（黄灯） | 回滚（红灯） |
|--------|-----------------|-------------------------------|-----------------|
| 错误率 | 与基准线相差 10% 以内 | 高于基准线 10-100% | 超过基准线 2 倍 |
| P95 延迟 | 与基准线相差 20% 以内 | 高于基准线 20-50% | 高于基准线 50% 以上 |
| 前端 JS 错误 | 没有新的错误类型 | 新错误出现在 <0.1% 的 session | 新错误出现在 >0.1% 的 session |
| 业务指标 | 持平或正向 | 下降 <5%（可能只是噪音） | 下降 >5% |

### 何时回滚

出现以下任一情况，立即回滚：
- 错误率超过基准线 2 倍
- P95 延迟增加超过 50%
- 用户反馈的问题暴增
- 侦测到数据完整性问题
- 发现资安弱点

## 监控与可观测性

### 要监控什么

```
应用程序指标：
├── 错误率（总体与各 endpoint）
├── 回应时间（p50、p95、p99）
├── 请求量
├── 活跃用户
└── 关键业务指标（转换率、参与度）

基础设施指标：
├── CPU 与内存使用率
├── 数据库连接池使用量
├── 磁盘空间
├── 网络延迟
└── 队列深度（如适用）

前端指标：
├── Core Web Vitals（LCP、INP、CLS）
├── JavaScript 错误
├── 从前端视角看到的 API 错误率
└── 页面加载时间
```

### 错误反馈

```typescript
// 设置带反馈功能的 error boundary
class ErrorBoundary extends React.Component {
  componentDidCatch(error: Error, info: React.ErrorInfo) {
    // 反馈到错误追踪服务
    reportError(error, {
      componentStack: info.componentStack,
      userId: getCurrentUser()?.id,
      page: window.location.pathname,
    });
  }

  render() {
    if (this.state.hasError) {
      return <ErrorFallback onRetry={() => this.setState({ hasError: false })} />;
    }
    return this.props.children;
  }
}

// 服务器端错误反馈
app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
  reportError(err, {
    method: req.method,
    url: req.url,
    userId: req.user?.id,
  });

  // 不要把内部细节暴露给用户
  res.status(500).json({
    error: { code: 'INTERNAL_ERROR', message: 'Something went wrong' },
  });
});
```

### 上线后验证

上线后的第一个小时内：

```
1. 确认 health endpoint 返回 200
2. 检查错误监控仪表板（没有新的错误类型）
3. 检查延迟仪表板（没有性能退化）
4. 手动测试关键用户流程
5. 确认日志有正常流入且可读
6. 确认回滚机制可用（可以的话做一次演练）
```

## 回滚策略

每一次部署，都要在部署之前准备好回滚方案：

```markdown
## [功能/版本] 的回滚方案

### 触发条件
- 错误率 > 基准线 2 倍
- P95 延迟 > [X]ms
- 用户反馈 [特定问题]

### 回滚步骤
1. 关闭 feature flag（如适用）
   或
1. 部署前一个版本：`git revert <commit> && git push`
2. 验证回滚结果：health check、错误监控
3. 沟通：通知团队已回滚

### 数据库注意事项
- Migration [X] 有对应的回滚方式：`npx prisma migrate rollback`
- 新功能写入的数据：[保留 / 清除]

### 回滚所需时间
- Feature flag：< 1 分钟
- 重新部署前一版：< 5 分钟
- 数据库回滚：< 15 分钟
```
## 延伸阅读

- 每个变更在进入本清单前都必须先通过的全项目 Definition of Done，见 `references/definition-of-done.md`
- 上线前资安检查，见 `references/security-checklist.md`
- 上线前性能检查清单，见 `references/performance-checklist.md`
- 上线前无障碍验证，见 `references/accessibility-checklist.md`

## 常见的自我合理化

| 借口 | 现实 |
|---|---|
| “staging 都没问题，production 也会没问题” | production 的数据、流量模式与边界情况都不一样。部署后一定要监控。 |
| “这个功能不需要 feature flag” | 每个功能都值得有一个开关（kill switch）。就算是“简单”的变更也可能出事。 |
| “监控是额外负担” | 没有监控，代表你是从用户的抱怨、而不是从仪表板发现问题。 |
| “监控之后再补” | 上线前就要加。看不到的东西你无法调试。 |
| “回滚等于承认失败” | 回滚是负责任的工程作法。把坏掉的功能硬推出去才是失败。 |

## 警讯

- 没有回滚方案就部署
- production 没有监控、没有错误反馈
- 大爆炸式发布（一次全上、没有 staging）
- feature flag 没有到期日也没有负责人
- 部署后的第一个小时没有人盯着
- production 环境设置靠记忆而不是靠代码管理
- “今天是周五下午，上了吧”

## 验证

部署前：

- [ ] 上线前检查清单全部完成（各区块全绿）
- [ ] feature flag 已设置（如适用）
- [ ] 回滚方案已写成文档
- [ ] 监控仪表板已建好
- [ ] 已通知团队即将部署

部署后：

- [ ] health check 返回 200
- [ ] 错误率正常
- [ ] 延迟正常
- [ ] 关键用户流程正常运作
- [ ] 日志正常流入
- [ ] 回滚已测试过或确认随时可用
