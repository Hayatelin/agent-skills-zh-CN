---
name: observability-and-instrumentation
description: 为代码加上仪器化，让正式环境的行为可见、可诊断。Use when adding logging, metrics, tracing, or alerting. Use when shipping any feature that runs in production and you need evidence it works. Use when production issues are reported but you can't tell what happened from the available data.
---

# 可观测性与仪器化

## 概观

无法观测的代码，就是无法维运的代码。可观测性（observability）是从外部、通过代码发出的遥测数据（telemetry）回答“系统正在做什么、为什么”的能力。仪器化（instrumentation）不是上线后的附加品——它和功能一起写，就像测试一样。功能上线时没带遥测，第一个用户反馈的 bug 就会变成考古挖掘，而不是一句查询。

## 使用时机

- 建置任何会跑在正式环境的功能
- 添加 service、endpoint、背景工作或外部集成
- 某次 production incident 花了太久才诊断出来（“我们看不出发生了什么”）
- 创建或审查告警规则
- 审查一个添加了 I/O、重试、队列或跨服务调用的 PR

**不适用于：**
- 诊断当下正在发生的故障——用 `debugging-and-error-recovery` skill（可观测性是让那个 skill 下次变快的东西）
- 对已量测到的缓慢做 profiling 与优化——用 `performance-optimization` skill
- 上线日的监控检查清单与 rollback 触发条件——见 `shipping-and-launch` skill；本 skill 涵盖的是喂给它们的仪器化

## 流程

### 1. 仪器化之前，先定义什么叫“正常运作”

没有问题意识的遥测就是噪音。加任何仪器化之前，先写下 2–4 个 on-call 工程师会对这个功能问的问题：

```
FEATURE: checkout payment retry
QUESTIONS ON-CALL WILL ASK:
1. 首次尝试就成功 vs 重试后才成功的付款比例是多少？
2. 付款永久失败时，原因是什么？（provider 错误？逾时？验证失败？）
3. 付款 provider 是不是比平常慢？
→ 下面每个信号都必须能帮忙回答其中一题。
```

如果你说不出这些问题，就还没准备好做仪器化——你会什么都记，却什么都学不到。

### 2. 为每个问题挑对信号

| 信号 | 回答的问题 | 成本轮廓 | 范例 |
|---|---|---|---|
| **结构化日志** | “这个特定案例发生了什么？” | 逐事件；随流量成长 | 带 provider 错误码的 `payment_failed` |
| **Metric** | “整体上多常发生／多快？” | 每个 series 固定成本；查询便宜 | provider 调用的 p99 延迟 |
| **Trace** | “时间花在哪些服务上？” | 逐请求；通常有采样 | 一笔慢的 checkout，逐跳（hop）拆解 |

经验法则：metrics 告诉你**有**问题，traces 告诉你问题在**哪**，logs 告诉你**为什么**。

### 3. 结构化日志

记事件，不要写散文。每行日志都是一个 JSON 对象，带有稳定的事件名称与机器可读的字段：

```typescript
// 坏例子：字符串插值——无法查询、格式不一致
logger.info(`Payment ${id} failed for user ${userId} after ${n} retries`);

// 好例子：稳定的事件名称 + 结构化字段
logger.warn({
  event: 'payment_failed',
  paymentId: id,
  provider: 'stripe',
  errorCode: err.code,
  attempt: n,
}, 'payment failed');
```

**日志层级——用得一致：**

| 层级 | 意义 | on-call 动作 |
|---|---|---|
| `error` | 不变量被打破；可能需要有人处理 | 调查 |
| `warn` | 已劣化但有处理（重试成功、用了 fallback） | 观察趋势 |
| `info` | 重要的业务事件（下单、工作完成） | 无 |
| `debug` | 诊断细节 | 正式环境缺省关闭 |

**Correlation ID 是强制的。**在系统边界产生（或接受）一个 request ID，附加到每一行日志、每个 span、每次对外调用。没有它，你无法从交错的日志中重建出单一请求：

```typescript
// Express：每个请求一个 child logger，ID 向下游传递
app.use((req, res, next) => {
  req.id = req.headers['x-request-id'] ?? crypto.randomUUID();
  req.log = logger.child({ requestId: req.id });
  res.setHeader('x-request-id', req.id);
  next();
});
```

**绝不记录 secret、token、密码或完整 PII。**这是 `security-and-hardening` skill 的硬规则——遥测管线是经典的数据外泄路径。用字段 allowlist；不要整包 request body 都记。

### 4. Metrics

对请求驱动的服务，在每个 endpoint 与每个外部依赖上仪器化 **RED**：**R**ate（每秒请求数）、**E**rrors（失败率）、**D**uration（延迟直方图，不是平均值）。对资源（队列、pool、主机）则用 **USE**：**U**tilization（使用率）、**S**aturation（饱和度）、**E**rrors（错误）。

和 tracing 一样，供应商中立的路线是 OpenTelemetry metrics API（与步骤 5 同一套 SDK 与 context）。下面的范例用 Prometheus 的 `prom-client`——这是一种常见的后端选择，不是唯一；无论用哪套，RED/USE 与 cardinality 规则都一样。

```typescript
import { Histogram } from 'prom-client';

const httpDuration = new Histogram({
  name: 'http_request_duration_seconds',
  help: 'HTTP request duration',
  labelNames: ['method', 'route', 'status_class'],  // '2xx'，不是 '200'
  buckets: [0.05, 0.1, 0.25, 0.5, 1, 2.5, 5],
});
```

**Cardinality 是这里的失败模式。**每个独特的标签组合都是一条独立的 time series。标签必须来自小而固定的集合（route template、status class、provider 名称）。绝不要拿 user ID、原始 URL、错误消息这类没有上界的值当标签——那些属于 logs 和 traces。

```
OK as label:    route="/api/tasks/:id"   status_class="5xx"   provider="stripe"
NEVER a label:  user_id, email, request_id, full URL, error message text
```

平均值永远不要追，百分位数永远要追：平均值会把那 1% 体验极差的用户藏起来。用直方图，看 p50/p95/p99。

### 5. 分布式 tracing

用 OpenTelemetry——它是供应商中立的标准，auto-instrumentation 几乎零代码就涵盖 HTTP、gRPC 与常见的 DB client：

```typescript
// tracing.ts——必须在其他所有东西之前 import
import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';

const sdk = new NodeSDK({
  serviceName: 'checkout-service',
  instrumentations: [getNodeAutoInstrumentations()],
});
sdk.start();
```

只在有意义的内部工作单位（例如 `applyDiscounts`、`chargeProvider`）加手动 span，并附上 on-call 会用来过滤的属性。跨每一个异步边界传递 context——HTTP header、队列消息的 metadata——否则 trace 会在缺口处断掉。缺省用低采样率的 head-based sampling；若后端支持 tail sampling，错误保留 100%。

### 6. 告警

对**用户感受得到的症状**告警，而不是对原因：

```
SYMPTOM (page-worthy):           CAUSE (dashboard, not a page):
error rate > 1% for 5 min        CPU at 85%
p99 latency > 2s                 one pod restarted
queue age > 10 min               disk at 70%
```

基于原因的告警会在没事时乱响，却漏掉你没预测到的故障。基于症状的告警恰好在用户受害时响起，无论原因为何。

每创建一个告警都要遵守：

1. **必须可行动。**如果回应是“不用理，它会自己好”，就删掉这个告警。
2. **链接到 runbook**——就算只有三行：这代表什么、第一个要跑的查询、升级（escalation）路径。
3. **阈值与持续时间**要有 SLO 或历史数据背书，不是凭感觉。
4. 只用两种严重度：**page**（影响用户，立刻处理）与 **ticket**（劣化，本周处理）。第三层会变成噪音，训练大家忽略一切。

### 7. 验证遥测本身

仪器化也是代码；它也会写错。声明完工之前，先触发那些路径、看实际输出：

- 在 staging 强制制造一个错误 → 用 `requestId` 在日志中找到它，确认字段是结构化的（不是 `[object Object]`）
- 送测试流量 → 确认 metric series 有出现、标签如预期、数值合理
- 在 tracing UI 中跟完一个跨服务请求 → 没有断掉的 span
- 每个新告警都实际触发一次（暂时调低阈值）→ 确认它送达正确频道、runbook 链接有效

## 常见的自我合理化

| 合理化说法 | 实际情况 |
|---|---|
| “等它会动了我再加 logging” | “之后”会变成“第一次 incident 之后”，那是发现自己什么都看不见的最贵时刻。边建边仪器化。 |
| “log 越多 = 可观测性越好” | 非结构化的噪音让 incident 处理更慢，不是更快。三个可查询的事件胜过三百行散文。 |
| “先用 console.log 就好” | 非结构化输出无法过滤、关联或触发告警。改用结构化 logger 只多花五分钟，一次到位。 |
| “坏掉时看 dashboard 就好” | 没有先定义问题就建的 dashboard 什么都给你看，就是不给答案。从 on-call 的问题出发。 |
| “重要的都先告警，之后再调” | 吵闹的 pager 会训练大家忽略它。“之后再调”永远不会发生；漏接的真警报会。 |
| “用 user ID 当 metric 标签比较好调试” | 它也会让你的 metrics 后端倒掉。高 cardinality 的查找属于 logs 和 traces。 |
| “我们才两个服务，tracing 太重了” | 两个服务就已经有 logs 回答不了的跨服务延迟问题。auto-instrumentation 让成本微不足道。 |

## 警讯

- 带重试、队列或外部调用的功能 PR，却没有任何新遥测
- 用字符串插值而非结构化字段组出来的日志
- 没有 correlation/request ID——每行日志都是孤儿
- metric 标签里有 user ID、原始 URL 或错误消息文本（cardinality 炸弹）
- 延迟只追平均值、没有百分位数
- 每天都响、被 acknowledge 掉却没人行动的告警
- 对原因（CPU、内存）page 真人，用户面向的错误率却没人监控
- 日志里出现 secret、token 或完整 request body
- “在我机器上会动”是正式环境功能健康的唯一证据

## 验证

仪器化一个功能后，确认：

- [ ] 这个功能的 on-call 问题已写下，且每个信号都对应其中一题
- [ ] 所有日志输出都是结构化的（JSON），事件名称稳定、每行都有 correlation ID
- [ ] 任何日志行都没有 secret、token 或未遮罩的 PII（抽查实际输出）
- [ ] 每个新 endpoint、每个外部依赖都有 RED metrics，且标签集合有上界
- [ ] 延迟是直方图；p95/p99 可查询
- [ ] 单一请求能在 tracing UI 中端对端追完、没有断掉的 span
- [ ] 每个新告警都是症状导向、附 runbook 链接、且实际触发测试过一次
- [ ] 在 staging 诱发的故障能只靠遥测定位，不必读源代码

想看本清单的速览版（含上线前的仪器化把关），见 `references/observability-checklist.md`。
