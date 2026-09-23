---
name: security-and-hardening
description: 强化代码以抵御漏洞。Use when handling user input, authentication, data storage, or external integrations. Use when building any feature that accepts untrusted data, manages user sessions, or interacts with third-party services.
---

# 安全性与强化

## 概观

Web 应用程序的安全优先开发实践。把每一笔外部输入当成恶意的、每一个 secret 当成神圣不可泄漏的、每一个授权检查当成强制的。安全不是一个阶段——它是对每一行接触用户数据、身分验证或外部系统的代码的约束。

## 使用时机

- 构建任何接受用户输入的东西
- 实现身分验证（authentication）或授权（authorization）
- 保存或传输敏感数据
- 集成外部 API 或服务
- 加入文件上传、webhook 或 callback
- 处理金流或 PII 数据

## 流程：先做威胁建模

没有威胁模型就硬上的控制措施只是猜测。开始强化之前，花五分钟用攻击者的脑袋想：

1. **画出信任边界。**不受信任的数据从哪里进入你的系统？HTTP 请求、表单字段、文件上传、webhook、第三方 API、消息队列，还有 **LLM 输出**。每一个边界都是攻击面。
2. **点名资产。**什么东西值得偷、值得破坏？凭证、PII、金流数据、管理员操作、资金移动。
3. **对每个边界跑一遍 STRIDE**——这是快速的查看镜头，不是仪式：

| 威胁 | 要问的问题 | 典型缓解措施 |
|---|---|---|
| **S**poofing（冒充） | 有人能冒充用户或服务吗？ | 身分验证、签章验证 |
| **T**ampering（窜改） | 数据在传输或保存时能被改吗？ | 完整性检查、参数化查询、HTTPS |
| **R**epudiation（否认） | 操作事后能被否认吗？ | 安全事件的审计日志 |
| **I**nformation disclosure（信息泄漏） | 数据会外泄吗？ | 加密、字段 allowlist、一般化的错误消息 |
| **D**enial of service（阻断服务） | 它能被打爆吗？ | 速率限制、输入大小上限、逾时 |
| **E**levation of privilege（权限提升） | 用户能取得不该有的权限吗？ | 授权检查、最小权限 |

4. **在 use case 旁边写 abuse case。**每个功能都问“我会怎么滥用它？”——然后把那当成你的第一个测试。

如果你说不出一个功能的信任边界，你就还没准备好保护它。这就是 OWASP **A04: Insecure Design**——多数资安事件始于设计，不是代码。

## 三层边界系统

### 永远要做（没有例外）

- 在系统边界（API route、表单 handler）**验证所有外部输入**
- **所有数据库查询都参数化**——绝不把用户输入串接进 SQL
- **对输出做编码**以防 XSS（用框架的自动跳脱，不要绕过它）
- 所有对外通信都**使用 HTTPS**
- **密码要哈希**，用 bcrypt/scrypt/argon2（绝不存明文）
- **设置安全 header**（CSP、HSTS、X-Frame-Options、X-Content-Type-Options）
- Session **使用 httpOnly、secure、sameSite 的 cookie**
- 每次发布前，**用侦测到的包管理器原生 audit** 对已 commit 的 lockfile 扫一次

### 先问再做（需要人核准）

- 添加身分验证流程或改动 auth 逻辑
- 保存新类别的敏感数据（PII、金流信息）
- 添加外部服务集成
- 变更 CORS 设置
- 添加文件上传 handler
- 修改速率限制或节流
- 授予更高的权限或角色

### 绝对不做

- **绝不把 secret commit 进版本控制**（API key、密码、token）
- **绝不记录敏感数据**（密码、token、完整信用卡号）
- **绝不把客户端验证当成安全边界**
- **绝不为了方便停用安全 header**
- **绝不对用户提供的数据使用 `eval()` 或 `innerHTML`**
- **绝不把 session 存在客户端可访问的保存**（用 localStorage 放 auth token）
- **绝不向用户曝露 stack trace** 或内部错误细节

## OWASP Top 10 防范模式

这些是防范模式，不是排名。2021 年的排序见 `references/security-checklist.md` 的速查表。

### Injection（SQL、NoSQL、OS 指令）

```typescript
// 坏例子：字符串串接造成 SQL injection
const query = `SELECT * FROM users WHERE id = '${userId}'`;

// 好例子：参数化查询
const user = await db.query('SELECT * FROM users WHERE id = $1', [userId]);

// 好例子：带参数化输入的 ORM
const user = await prisma.user.findUnique({ where: { id: userId } });
```

### 失效的身分验证

```typescript
// 密码哈希
import { hash, compare } from 'bcrypt';

const SALT_ROUNDS = 12;
const hashedPassword = await hash(plaintext, SALT_ROUNDS);
const isValid = await compare(plaintext, hashedPassword);

// Session 管理
app.use(session({
  secret: process.env.SESSION_SECRET,  // 来自环境变量，不是写死在代码里
  resave: false,
  saveUninitialized: false,
  cookie: {
    httpOnly: true,     // JavaScript 无法访问
    secure: true,       // 仅限 HTTPS
    sameSite: 'lax',    // CSRF 防护
    maxAge: 24 * 60 * 60 * 1000,  // 24 小时
  },
}));
```

### 跨站脚本（XSS）

```typescript
// 坏例子：把用户输入当 HTML 渲染
element.innerHTML = userInput;

// 好例子：用框架的自动跳脱（React 缺省就会）
return <div>{userInput}</div>;

// 如果非渲染 HTML 不可，先消毒
import DOMPurify from 'dompurify';
const clean = DOMPurify.sanitize(userInput);
```

### 失效的访问控制

```typescript
// 永远要检查授权，不能只检查身分
app.patch('/api/tasks/:id', authenticate, async (req, res) => {
  const task = await taskService.findById(req.params.id);

  // 确认已通过验证的用户确实拥有这个资源
  if (task.ownerId !== req.user.id) {
    return res.status(403).json({
      error: { code: 'FORBIDDEN', message: 'Not authorized to modify this task' }
    });
  }

  // 继续进行更新
  const updated = await taskService.update(req.params.id, req.body);
  return res.json(updated);
});
```

### 安全设置错误

```typescript
// 安全 header（Express 用 helmet）
import helmet from 'helmet';
app.use(helmet());

// Content Security Policy
app.use(helmet.contentSecurityPolicy({
  directives: {
    defaultSrc: ["'self'"],
    scriptSrc: ["'self'"],
    styleSrc: ["'self'", "'unsafe-inline'"],  // 可以的话再收紧
    imgSrc: ["'self'", 'data:', 'https:'],
    connectSrc: ["'self'"],
  },
}));

// CORS——限制在已知的 origin
app.use(cors({
  origin: process.env.ALLOWED_ORIGINS?.split(',') || 'http://localhost:3000',
  credentials: true,
}));
```

### 敏感数据外泄

```typescript
// 绝不在 API 回应中返回敏感字段
function sanitizeUser(user: UserRecord): PublicUser {
  const { passwordHash, resetToken, ...publicFields } = user;
  return publicFields;
}

// secret 用环境变量
const API_KEY = process.env.STRIPE_API_KEY;
if (!API_KEY) throw new Error('STRIPE_API_KEY not configured');
```

### 服务器端请求伪造（SSRF）

只要服务器会抓取用户能影响的 URL——webhook、“从 URL 导入”、图片代理、链接预览——攻击者就能把它对准内部服务（云端 metadata、`localhost`、私有 IP）。

```typescript
// 坏例子：用户给什么就抓什么
await fetch(req.body.webhookUrl);

// 好例子：allowlist scheme + host，只要有任一解析出的 IP 是私有地址就拒绝，并禁止重导
import { lookup } from 'node:dns/promises';
import ipaddr from 'ipaddr.js';

const ALLOWED_HOSTS = new Set(['hooks.example.com']);

async function assertSafeUrl(raw: string): Promise<URL> {
  const url = new URL(raw);
  if (url.protocol !== 'https:') throw new Error('https only');
  if (!ALLOWED_HOSTS.has(url.hostname)) throw new Error('host not allowed');
  // 解析全部纪录；只要有一个私有／保留地址就不通过。
  const addrs = await lookup(url.hostname, { all: true });
  if (addrs.some((a) => ipaddr.parse(a.address).range() !== 'unicast')) {
    throw new Error('private/reserved IP');
  }
  return url;
}

await fetch(await assertSafeUrl(req.body.webhookUrl), { redirect: 'error' });
```

`range() !== 'unicast'` 这个检查涵盖了 IPv4 与 IPv6 的 loopback、link-local `169.254.169.254`（云端 metadata，SSRF 的头号目标）、私有与 unique-local 范围。

**注意——这仍有 TOCTOU 缺口。**`fetch` 在检查后会再解析一次 DNS，攻击者用短 TTL 纪录就能在验证与连接之间重新绑定到内部 IP。对高风险面，解析一次后直接连到钉住的 IP，或在前面挡一层过滤 agent（`request-filtering-agent` / `ssrf-req-filter`）。

## 输入验证模式

### 在边界做 schema 验证

```typescript
import { z } from 'zod';

const CreateTaskSchema = z.object({
  title: z.string().min(1).max(200).trim(),
  description: z.string().max(2000).optional(),
  priority: z.enum(['low', 'medium', 'high']).default('medium'),
  dueDate: z.string().datetime().optional(),
});

// 在 route handler 验证
app.post('/api/tasks', async (req, res) => {
  const result = CreateTaskSchema.safeParse(req.body);
  if (!result.success) {
    return res.status(422).json({
      error: {
        code: 'VALIDATION_ERROR',
        message: 'Invalid input',
        details: result.error.flatten(),
      },
    });
  }
  // result.data 此时已通过验证且有类型
  const task = await taskService.create(result.data);
  return res.status(201).json(task);
});
```

### 文件上传安全

```typescript
// 限制文件类型与大小
const ALLOWED_TYPES = ['image/jpeg', 'image/png', 'image/webp'];
const MAX_SIZE = 5 * 1024 * 1024; // 5MB

function validateUpload(file: UploadedFile) {
  if (!ALLOWED_TYPES.includes(file.mimetype)) {
    throw new ValidationError('File type not allowed');
  }
  if (file.size > MAX_SIZE) {
    throw new ValidationError('File too large (max 5MB)');
  }
  // 不要相信扩展名——关键场景要检查 magic bytes
}
```

## 处理依赖包审计结果

包管理器的 audit 反馈的是已知的安全通报；它不能证明包可信，也不能证明有漏洞的代码真的会被运行到。用这个决策树：

```
原生包管理器 audit 反馈了一个漏洞
├── 严重度：critical 或 high
│   ├── 有漏洞的代码在 runtime、build、测试或部署路径中会被运行到吗？
│   │   ├── 会 --> 立刻修（更新、patch 或替换该依赖包）
│   │   └── 不会（已确认上述路径皆未用到） --> 尽快修，但不是 blocker
│   └── 有修补版本吗？
│       ├── 有 --> 更新到修补后的版本
│       └── 没有 --> 找 workaround、考虑替换包，或加进 allowlist 并设置审视日期
├── 严重度：moderate
│   ├── 正式环境会运行到？ --> 在下个 release 周期修
│   └── 仅开发环境？ --> 有空再修，记进 backlog
└── 严重度：low
    └── 追踪，在例行依赖包更新时修
```

**关键问题：**
- 有漏洞的函数真的在你的程序路径中被调用吗？
- 这个依赖是 runtime 依赖还是 dev-only？
- 就你的部署情境而言，这个漏洞可被利用吗（例如纯客户端 app 里的服务器端漏洞）？

延后修复时，记下原因并设置审视日期。

### 供应链卫生

不要假设就是 npm，也不要把最近的 manifest 当成安装根。依这个顺序：

1. **找出安装边界与管理器。**以拥有 lockfile 的 workspace root 为准；只有位于该 workspace 之外的独立嵌套项目才另计。在那里交叉核对 `packageManager`（若有）、lockfile 与 CI；出现矛盾或多份互相竞争的 lockfile 就停下来。锁定管理器版本，并使用 `references/security-checklist.md` 的对照表。
2. **在第一次运行前就挡下依赖包的 script。**以停用 script 或一套书面的 fail-closed 政策进行 bootstrap，查看待运行的 script 源代码，只核准最少必要的包，把政策 commit 起来，再用干净的 frozen/immutable 安装验证。绝不整批核准 script。

Audit 只能找到已知通报；它抓不到刚转为恶意的包或 typosquat 包。因此：

- **绝不自动套用强制的 audit 修复**（`npm audit fix --force` 或同等指令）。先预览修复内容、读 changelog、测试每个因此产生的升级；强制修复可能跨越声明的依赖范围。
- **在支持之处验证 registry 签章与 provenance**（`npm audit signatures`、`pnpm audit signatures`），把“缺签章”视为需要调查的信号，而不是被入侵的自动证据。
- **把新依赖、lockfile diff 与 script 政策变更放在一起审**——拥有者、维护状况、发布时间、provenance、传递依赖图，以及 `cross-env` vs `crossenv` 这类 typosquat（OWASP **A06**、**LLM03**）。

## 速率限制

```typescript
import rateLimit from 'express-rate-limit';

// 一般 API 速率限制
app.use('/api/', rateLimit({
  windowMs: 15 * 60 * 1000, // 15 分钟
  max: 100,                   // 每个时间窗 100 个请求
  standardHeaders: true,
  legacyHeaders: false,
}));

// auth endpoint 用更严格的限制
app.use('/api/auth/', rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 10,  // 每 15 分钟 10 次尝试
}));
```

## Secrets 管理

```
.env 文件：
  ├── .env.example  → 要 commit（放占位值的模板）
  ├── .env          → 不 commit（放真正的 secret）
  └── .env.local    → 不 commit（本机覆写）

.gitignore 必须包含：
  .env
  .env.local
  .env.*.local
  *.pem
  *.key
```

**Commit 前永远先检查：**
```bash
# 检查是否不小心 stage 了 secret
git diff --cached | grep -i "password\|secret\|api_key\|token"
```

**secret 一旦被 commit 过，就要轮替。**删掉那一行或改写历史都不够——它一碰到 remote 就要当成已外泄。先撤销并重发密钥，再从历史中清除。

## 保护 AI / LLM 功能

如果你的 app 会调用 LLM——聊天机器人、摘要器、agent、RAG——它就继承了一片新的攻击面。对照 [OWASP Top 10 for LLM Applications (2025)](https://genai.owasp.org/llm-top-10/)：

- **把所有模型输出当成不受信任的输入（LLM05: Improper Output Handling）。**绝不把 LLM 输出直接丢进 `eval`、SQL、shell、`innerHTML` 或文件路径。像处理原始用户输入一样验证与编码。
- **假设 prompt 可能被劫持（LLM01: Prompt Injection）。**context window 里的不受信任文本——用户消息、抓来的网页、PDF——都可能夹带指令。System prompt 不是安全边界；权限要在代码里强制，不是在 prompt 里。
- **让 secret 与其他用户的数据远离 prompt（LLM02 / LLM07）。**放进 context 的任何东西都可能被吐回来。不要把 API key、跨租户数据或完整的 system prompt 放在模型能复诵的地方。
- **限缩工具与 agent 的权限（LLM06: Excessive Agency）。**工具权限缩到最小、破坏性或不可逆的操作要求确认、每个工具参数都要验证。
- **限制消耗（LLM10: Unbounded Consumption）。**对 token、请求速率与循环／递归深度设上限，让精心构造的输入无法烧光成本或吊死系统。
- **隔离检索数据（LLM08: Vector and Embedding Weaknesses）。**在 RAG 中把矢量保存当成信任边界：embedding 按租户分区，让一个用户捞不到别人的数据；建索引前先验证文档，让被下毒的内容无法带偏答案。

```typescript
// 坏例子：把模型输出当指令或标记语言信任
const sql = await llm.generate(`Write SQL for: ${userQuestion}`);
await db.query(sql);                                   // 任意查询运行
container.innerHTML = await llm.reply(userMessage);   // 经由模型产生的 stored XSS

// 好例子：模型输出是数据——防御性解析、再验证、再编码
let intent;
try {
  intent = CommandSchema.parse(JSON.parse(await llm.replyJson(userMessage)));
} catch {
  throw new ValidationError('unexpected model output'); // JSON.parse 或 schema 失败
}
await runAllowlistedAction(intent.action, intent.params);
container.textContent = await llm.reply(userMessage);
```

## 安全审查检查清单

```markdown
### Authentication
- [ ] 密码以 bcrypt/scrypt/argon2 哈希（salt rounds ≥ 12）
- [ ] Session token 是 httpOnly、secure、sameSite
- [ ] 登录有速率限制
- [ ] 密码重设 token 会过期

### Authorization
- [ ] 每个 endpoint 都检查用户权限
- [ ] 用户只能访问自己的资源
- [ ] 管理操作会验证 admin 角色

### Input
- [ ] 所有用户输入在边界验证
- [ ] SQL 查询已参数化
- [ ] HTML 输出已编码／跳脱
- [ ] 服务器端抓取 URL 有 allowlist（不会 SSRF 到内部服务）

### Data
- [ ] 代码或版本控制中没有 secret
- [ ] API 回应排除敏感字段
- [ ] PII 静态加密（如适用）

### Infrastructure
- [ ] 安全 header 已设置（CSP、HSTS 等）
- [ ] CORS 限制在已知 origin
- [ ] 依赖包已做漏洞审计
- [ ] 错误消息不曝露内部细节

### Supply Chain
- [ ] 只有一份权威 lockfile 已 commit；CI 使用该管理器的 frozen/immutable 安装
- [ ] 原生 audit 已按可达性与修复风险分级处理；依赖包的安装 script 除非明确核准否则一律封锁
- [ ] 新依赖已审查（拥有者、provenance、发布时间、传递依赖图）

### AI / LLM (if used)
- [ ] 模型输出视为不受信任（不进 eval/SQL/innerHTML/shell）
- [ ] secret 与其他用户的数据不进 prompt
- [ ] 工具／agent 权限已限缩；破坏性操作要求确认
```
## 延伸阅读

详细的安全检查清单与 commit 前验证步骤，见 `references/security-checklist.md`。

## 常见的自我合理化

| 合理化说法 | 实际情况 |
|---|---|
| “这是内部工具，安全无所谓” | 内部工具照样被入侵。攻击者专打最弱的一环。 |
| “安全之后再加” | 事后补安全比一开始就内置难 10 倍。现在就加。 |
| “没人会来打这个” | 自动扫描仪会找到它。靠隐蔽求安全不是安全。 |
| “框架会处理安全” | 框架提供的是工具，不是保证。你仍然得正确使用它们。 |
| “这只是 prototype” | Prototype 会变成 production。安全习惯从第一天养成。 |
| “这里做威胁建模太小题大作” | 五分钟的“我会怎么攻击这个？”能预防日后任何控制措施都补不了的设计缺陷。 |
| “只是 LLM 输出，不过是文本” | 那段“文本”可以是 SQL 陈述式、script 标签或 shell 指令。当成任何不受信任的输入处理。 |
| “audit 过了，所以这个包是安全的” | Audit 比对的是已知通报。它侦测不到刚转为恶意的包，也不会让未审查的安装 script 变得安全。 |

## 警讯

- 用户输入直接进入数据库查询、shell 指令或 HTML 渲染
- 源代码或 commit 历史中有 secret
- 没有身分验证或授权检查的 API endpoint
- 缺 CORS 设置，或用了通配符（`*`）origin
- auth endpoint 没有速率限制
- Stack trace 或内部错误曝露给用户
- 依赖包有已知 critical 漏洞、同一安装边界有互相竞争的 lockfile、安装不可重现、或 script 被整批核准
- 服务器抓取用户提供的 URL 而没有 allowlist（SSRF）
- LLM／模型输出被丢进查询、DOM、shell 或 `eval`
- secret、PII 或完整的 system prompt 被放进 LLM context window

## 验证

实现安全相关代码后：

- [ ] 原生 audit 没有未缓解、可达的 critical/high 发现；CI 保留权威 lockfile 并封锁未审查的依赖 script
- [ ] 源代码与 git 历史中没有 secret
- [ ] 所有用户输入在系统边界验证
- [ ] 每个受保护的 endpoint 都检查了身分验证与授权
- [ ] 回应中有安全 header（用浏览器 DevTools 检查）
- [ ] 错误回应不曝露内部细节
- [ ] auth endpoint 的速率限制已生效
- [ ] 服务器端抓取 URL 都经过 allowlist 验证（无 SSRF）
- [ ] LLM／模型输出使用前都经过验证与编码（若有 AI 功能）
