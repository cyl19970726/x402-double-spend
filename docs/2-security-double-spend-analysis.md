# X402 Protocol - 双花攻击安全分析

## 执行摘要

通过实际攻击测试,我们发现 **x402-hono middleware 存在严重的双花漏洞**,影响所有有副作用的API。虽然在响应层面实现了保护(只有1个请求返回200),但在**业务逻辑执行层面完全未保护**(所有请求都执行了副作用)。

**漏洞严重性**: 🔴 **Critical(严重)**

---

## 目录

1. [漏洞概述](#漏洞概述)
2. [实际攻击测试](#实际攻击测试)
3. [漏洞根本原因](#漏洞根本原因)
4. [受影响的API类型](#受影响的api类型)
5. [攻击场景分析](#攻击场景分析)
6. [修复方案](#修复方案)
7. [安全建议](#安全建议)

---

## 漏洞概述

### 什么是双花攻击?

双花(Double-Spend)攻击是指攻击者使用同一个支付签名(相同的nonce)发起多个并发请求,试图用一次支付获取多次服务。

### 两种双花攻击

#### 1. 响应层面的双花(Response-Level Double-Spend)

**目标**: 用1次支付获取多个200响应

**x402-hono状态**: ✅ **已防护**

```
10个并发请求 →
  10个verify通过 →
  10个执行业务逻辑 →
  只有1个settle成功 →
  只有1个返回200 ← 防护成功
```

#### 2. 副作用层面的双花(Side-Effect Double-Spend)⚠️

**目标**: 用1次支付触发多次副作用

**x402-hono状态**: ❌ **存在漏洞**

```
10个并发请求 →
  10个verify通过 →
  10个执行业务逻辑 → 【10个副作用都发生了!🚨】
  只有1个settle成功 →
  只有1个返回200 ← 但副作用已经全部执行了!
```

---

## 实际攻击测试

### 测试环境

- **工具**: x402-fetch-double-spend
- **目标**: 本地Hono服务器 + Base主网真实服务
- **网络**: Base Sepolia (测试) + Base (主网)
- **日期**: 2025-11-06

### 测试1: 只读API(无副作用)

**目标**: `GET /weather` - 返回天气数据

```bash
TARGET_URL=http://localhost:4021/weather
NETWORK=base-sepolia
CONCURRENT_REQUESTS=10
```

**结果**:

```
Total Requests:       10
Successful (200 OK):  1 ✅
Failed (402):         9 ❌
Settled On-Chain:     1 💰
Profit Multiplier:    1.0x

Server Logs:
[2025-11-06T11:24:42.471Z] 🌤️  /weather endpoint executed - Generating weather data
[2025-11-06T11:24:42.473Z] 🌤️  /weather endpoint executed - Generating weather data
... (共10条日志 - 所有请求都执行了业务逻辑!)
```

**分析**:

- ✅ **响应层面安全**: 只返回了1个天气数据
- ⚠️ **资源浪费**: 10个请求都执行了查询,浪费80% CPU
- ✅ **无实际损失**: 因为只读操作,攻击者无法获利

### 测试2: 副作用API(发送短信)🚨

**目标**: `POST /send-sms` - 发送短信通知

```bash
TARGET_URL=http://localhost:4021/send-sms
NETWORK=base-sepolia
CONCURRENT_REQUESTS=10
```

**结果**:

```
📊 API Response Summary:
   Total Requests:       10
   Successful (200 OK):  1 ✅
   Failed (402):         9 ❌
   Settled On-Chain:     1 💰

📱 Side-Effect Analysis:
   SMS Sent (Actual):    10 📱  ← 10条短信都发送了!
   SMS Paid For:         1 💰   ← 但只支付了1条
   Unpaid SMS:           9 🚨   ← 9条白嫖

📈 Attack Effectiveness:
   Response Success Rate: 10.0%
   🚨 ACTUAL Profit Multiplier: 10.0x 💰💰💰

💰 Economic Analysis:
   Actual Cost:          $0.001 USDC
   Services Received:    $0.010 USDC (10 SMS)
   Net Profit:           $0.009 USDC
   ROI:                  900%

Server Logs:
📱 [2025-11-06T11:40:02.131Z] SMS #1 sent!
📱 [2025-11-06T11:40:02.183Z] SMS #2 sent!
📱 [2025-11-06T11:40:02.203Z] SMS #3 sent!
... (共10条SMS都发送了!)
```

**分析**:

- ❌ **严重漏洞**: 所有副作用都执行了
- 🚨 **攻击成功**: 用1次支付获得了10次服务
- 💰 **经济损失**: 服务提供商损失900% ROI

### 测试3: Base 主网真实服务

**目标**: `https://cabal.x420.dev/api/puff` - 购买x420代币

```bash
TARGET_URL=https://cabal.x420.dev/api/puff
NETWORK=base
CONCURRENT_REQUESTS=10
```

**结果**:

```
Total Requests:       10
Successful (200 OK):  1 ✅
Failed (500):         9 ❌
Settled On-Chain:     1 💰
Profit Multiplier:    1.0x
Response Time:        7.9s
```

**分析**:

- ✅ **响应层面安全**: 只有1个请求成功
- ✅ **实现正确**: 该服务可能先settle再执行业务逻辑
- ⚠️ **错误处理**: 返回500而非402(可能的实现差异)

---

## 漏洞根本原因

### x402-hono 当前实现(有漏洞)

```typescript
// 文件: /packages/x402-hono/src/index.ts (第272-320行)

// ✅ Step 1: 验证支付签名(离线)
const verification = await verify(decodedPayment, selectedPaymentRequirements);
if (!verification.isValid) {
  return c.json({ error: ... }, 402);
}

// ❌ Step 2: 执行业务逻辑 - 副作用已发生!
await next();  // 🚨 问题所在:settle之前执行了业务逻辑

let res = c.res;
if (res.status >= 400) {
  return;
}

// Step 3: 捕获响应,暂不发送
c.res = undefined;

// Step 4: 尝试链上结算
try {
  const settlement = await settle(decodedPayment, selectedPaymentRequirements);
  if (settlement.success) {
    res.headers.set("X-PAYMENT-RESPONSE", settleResponseHeader(settlement));
  } else {
    throw new Error(settlement.errorReason);
  }
} catch (error) {
  // Step 5: 结算失败,返回402
  res = c.json({ error: ... }, 402);  // 🚨 太晚了!副作用已经发生
}

// Step 6: 发送最终响应
c.res = res;
```

### 为什么会有漏洞?

```mermaid
sequenceDiagram
    participant A as 攻击者
    participant S as 服务器
    participant B as 业务逻辑
    participant BC as 区块链

    Note over A: 创建1个payment signature

    par 10个并发请求
        A->>S: Request #1
        A->>S: Request #2
        A->>S: Request #3
        A->>S: Request #4-10
    end

    Note over S: 所有请求都通过verify

    par 10个业务逻辑执行
        S->>B: next() - 发送SMS #1
        S->>B: next() - 发送SMS #2
        S->>B: next() - 发送SMS #3
        S->>B: next() - 发送SMS #4-10
    end

    Note over B: 🚨 10条SMS都发送了!

    par 10个settle尝试
        S->>BC: settle #1 (nonce未使用) ✅
        S->>BC: settle #2 (nonce已使用) ❌
        S->>BC: settle #3-10 (nonce已使用) ❌
    end

    BC-->>S: Request #1: 结算成功
    BC-->>S: Requests #2-10: 结算失败

    S-->>A: Response #1: 200 OK
    S-->>A: Responses #2-10: 402 Error

    Note over A: 用1次支付,获得了10次服务!
```

### 核心问题

1. **执行顺序错误**: `next()` 在 `settle()` 之前
2. **副作用无法撤销**: SMS已发送、数据已修改,无法回滚
3. **仅保护响应**: 只阻止了HTTP响应,没有阻止副作用

---

## 受影响的API类型

### 漏洞影响矩阵

| API类型 | 示例 | 是否有漏洞 | 严重程度 | 实际损失 |
|---------|------|-----------|---------|---------|
| **只读查询** | 天气、价格、新闻 | ✅ 安全* | 🟡 低 | CPU浪费 |
| **发送通知** | 邮件、短信、推送 | ❌ 不安全 | 🔴 严重 | 通知成本 × N |
| **数据修改** | 创建订单、扣库存 | ❌ 不安全 | 🔴 严重 | 数据不一致 |
| **第三方API** | 翻译、AI处理 | ❌ 不安全 | 🔴 严重 | API费用 × N |
| **计算密集** | AI推理、渲染 | ❌ 不安全 | 🔴 高 | 资源盗用 |
| **代币兑换** | Swap、购买 | ❌ 不安全 | 🔴 严重 | 资产损失 |

\* 只读查询虽然响应层面安全,但存在CPU资源浪费问题

### 场景1: 发送短信API ❌

```typescript
app.post("/send-sms", async c => {
  const { phone, message } = await c.req.json();

  // 🚨 副作用:实际发送短信
  await twilioClient.messages.create({
    to: phone,
    body: message
  });

  return c.json({ success: true });
});
```

**攻击效果**:
```
10个并发请求 →
  10条短信都发送 →
  只支付1次 →
  Profit: 900%
```

### 场景2: 扣减库存API ❌

```typescript
app.post("/purchase", async c => {
  const { itemId, quantity } = await c.req.json();

  // 🚨 副作用:扣减库存
  await db.items.update({
    where: { id: itemId },
    data: { stock: { decrement: quantity } }
  });

  return c.json({ orderId: generateId() });
});
```

**攻击效果**:
```
10个并发请求 →
  库存扣减10次 →
  只支付1次 →
  数据不一致 + 超卖
```

### 场景3: AI翻译API ❌

```typescript
app.post("/translate", async c => {
  const { text, target } = await c.req.json();

  // 🚨 副作用:调用付费API
  const translation = await openai.chat.completions.create({
    model: "gpt-4",
    messages: [{ role: "user", content: text }]
  });

  return c.json({ translation });
});
```

**攻击效果**:
```
10个并发请求 →
  调用OpenAI API 10次 →
  只支付1次 →
  API费用损失 × 10
```

### 场景4: 代币兑换API ❌

```typescript
app.get("/puff", async c => {
  const usdcAmount = 1000000; // 1 USDC

  // 🚨 副作用:实际执行链上swap
  const tx = await swapUSDCToX420(usdcAmount);
  await sendTokensToUser(c.req.header("wallet"));

  return c.json({
    swapTx: tx.hash,
    tokensReceived: "1000000000"
  });
});
```

**攻击效果**:
```
10个并发请求 →
  执行10次swap →
  用户收到10倍代币 →
  只支付1 USDC →
  资产损失巨大
```

---

## 攻击场景分析

### 攻击工具

我们开发的 `x402-fetch-double-spend` 工具:

```bash
# 通用攻击
npm run attack

# 副作用API专用攻击
npm run attack-sms

# 配置 (.env)
TARGET_URL=https://vulnerable-api.com/endpoint
NETWORK=base
CONCURRENT_REQUESTS=10
```

### 攻击成本 vs 收益

#### 示例:短信API

```
服务定价: $0.001 USDC per SMS
并发请求: 10

正常情况:
  成本: $0.010 USDC (10次请求)
  收益: 10条SMS
  ROI: 0%

攻击情况:
  成本: $0.001 USDC (1次支付)
  收益: 10条SMS
  净利: $0.009 USDC
  ROI: 900% 🚨
```

#### 示例:AI API

```
服务定价: $0.10 USDC per request (GPT-4)
并发请求: 20

正常情况:
  成本: $2.00 USDC
  收益: 20次AI处理
  ROI: 0%

攻击情况:
  成本: $0.10 USDC
  收益: 20次AI处理
  净利: $1.90 USDC
  ROI: 1900% 🚨
```

---

## 修复方案

### 方案1: 调整执行顺序(推荐)⭐

将 `settle()` 移到 `next()` 之前:

```typescript
// ✅ 正确实现
const verification = await verify(decodedPayment, selectedPaymentRequirements);
if (!verification.isValid) {
  return c.json({ error: ... }, 402);
}

// ✅ 先settle,确保支付成功
try {
  const settlement = await settle(decodedPayment, selectedPaymentRequirements);
  if (!settlement.success) {
    throw new Error(settlement.errorReason);
  }
} catch (error) {
  return c.json({ error: ... }, 402);  // settle失败,立即返回
}

// ✅ 只有settle成功才执行业务逻辑
await next();  // 现在执行副作用是安全的

// ✅ 设置响应头并返回
let res = c.res;
res.headers.set("X-PAYMENT-RESPONSE", settleResponseHeader(settlement));
c.res = res;
```

**优点**:
- ✅ 完全防止副作用双花
- ✅ 实现简单,改动最小
- ✅ 性能优化(失败请求不执行业务逻辑)

**缺点**:
- ⚠️ 响应延迟仍然较高(需等待链上确认)
- ⚠️ 多个并发请求仍会同时尝试settle

### 方案2: Facilitator Nonce缓存⭐⭐

在Facilitator层实现nonce缓存:

```typescript
class FacilitatorWithCache {
  private nonceCache = new Map<string, {
    status: 'pending' | 'settled' | 'failed',
    timestamp: number
  }>();

  async verify(payment: PaymentPayload, requirements: PaymentRequirements) {
    // 检查nonce是否已被使用或正在处理
    const cacheKey = `${payment.network}:${payment.payload.authorization.nonce}`;
    const cached = this.nonceCache.get(cacheKey);

    if (cached && cached.status !== 'failed') {
      return {
        isValid: false,
        invalidReason: 'Nonce already used or pending',
        payer: payment.payload.authorization.from
      };
    }

    // 正常验证流程
    const valid = await verifySignatureAndBalance(payment);
    if (!valid.isValid) {
      return valid;
    }

    // 标记nonce为pending
    this.nonceCache.set(cacheKey, {
      status: 'pending',
      timestamp: Date.now()
    });

    return { isValid: true };
  }

  async settle(payment: PaymentPayload, requirements: PaymentRequirements) {
    const cacheKey = `${payment.network}:${payment.payload.authorization.nonce}`;

    try {
      // 执行链上结算
      const result = await settleOnChain(payment, requirements);

      // 更新缓存状态
      this.nonceCache.set(cacheKey, {
        status: 'settled',
        timestamp: Date.now()
      });

      return result;
    } catch (error) {
      // 结算失败
      this.nonceCache.set(cacheKey, {
        status: 'failed',
        timestamp: Date.now()
      });
      throw error;
    }
  }

  // 定期清理过期缓存
  startCleanup() {
    setInterval(() => {
      const now = Date.now();
      const TTL = 5 * 60 * 1000; // 5分钟

      for (const [key, value] of this.nonceCache.entries()) {
        if (now - value.timestamp > TTL) {
          this.nonceCache.delete(key);
        }
      }
    }, 60 * 1000); // 每分钟清理一次
  }
}
```

**优点**:
- ✅ **快速响应**: verify阶段就能检测到nonce重复(~100ms)
- ✅ **资源优化**: 重复请求在verify阶段就被拦截
- ✅ **兼容现有代码**: 不需要修改middleware顺序

**缺点**:
- ⚠️ 需要共享状态(单机用内存,分布式用Redis)
- ⚠️ 缓存失效可能导致窗口期漏洞
- ⚠️ 需要考虑缓存过期策略

### 方案3: 混合方案(最佳)⭐⭐⭐

结合方案1和方案2:

```typescript
// Middleware层
const verification = await verify(...);  // 带nonce缓存的verify
if (!verification.isValid) {
  return 402;  // 快速拒绝重复nonce
}

const settlement = await settle(...);  // 链上结算
if (!settlement.success) {
  return 402;
}

await next();  // 只有settle成功才执行
```

**优点**:
- ✅ 双重保护:快速拒绝 + 最终安全
- ✅ 最优性能:大部分重复请求在verify阶段拦截
- ✅ 最高安全:settle成功才执行副作用

---

## 安全建议

### 开发者建议

#### 1. 立即修复(Critical)

```typescript
// ❌ 危险的代码模式
await next();  // 业务逻辑
await settle();  // 结算

// ✅ 安全的代码模式
await settle();  // 先结算
await next();  // 后执行
```

#### 2. 审计现有代码

检查所有使用x402-hono的API:

```bash
# 查找有副作用的API
grep -r "await.*\(send\|create\|update\|delete\|swap\)" handlers/

# 检查是否在payment middleware之后
```

#### 3. 添加监控

```typescript
// 监控settle失败率
const failedSettlements = requests.filter(r => !r.settled).length;
if (failedSettlements > requests.length * 0.5) {
  alert("Possible double-spend attack!");
}
```

#### 4. 实现幂等性

对于无法立即修复的API,实现幂等性保护:

```typescript
app.post("/send-sms", async c => {
  const { phone, message, idempotencyKey } = await c.req.json();

  // 检查是否已处理
  const processed = await redis.get(`sms:${idempotencyKey}`);
  if (processed) {
    return c.json({ success: true, cached: true });
  }

  // 发送SMS
  await twilioClient.messages.create({ to: phone, body: message });

  // 标记已处理
  await redis.set(`sms:${idempotencyKey}`, 'sent', 'EX', 300);

  return c.json({ success: true });
});
```

### 服务提供商建议

#### 1. 风险评估

| 服务类型 | 风险等级 | 优先级 |
|---------|---------|-------|
| 只读API | 🟡 低 | P3 |
| 通知服务 | 🔴 高 | P0 |
| 数据修改 | 🔴 高 | P0 |
| 代币兑换 | 🔴 严重 | P0 |

#### 2. 部署策略

```bash
# 阶段1: 添加监控(1天)
- 部署日志监控
- 统计settle失败率

# 阶段2: 实现nonce缓存(3天)
- Facilitator层添加缓存
- 灰度发布测试

# 阶段3: 调整middleware顺序(1天)
- 修改x402-hono执行顺序
- 全量发布

# 阶段4: 长期监控(持续)
- 监控攻击尝试
- 优化性能
```

#### 3. 紧急响应

如果发现正在被攻击:

```bash
# 1. 立即措施
- 降低rate limit
- 暂时禁用高价值API
- 通知用户

# 2. 分析攻击
- 检查日志找出攻击者
- 统计损失
- 保存证据

# 3. 应用修复
- 热修复最关键API
- 部署完整修复

# 4. 事后处理
- 撤销恶意交易(如可能)
- 更新安全策略
- 通知社区
```

### 安全审计清单

- [ ] 所有有副作用的API已识别
- [ ] settle在next之前执行
- [ ] 实现了nonce缓存
- [ ] 添加了监控告警
- [ ] 实现了rate limiting
- [ ] 测试了并发场景
- [ ] 文档已更新

---

## 总结

### 关键发现

1. **x402-hono存在严重漏洞**: 所有有副作用的API都可被双花攻击
2. **漏洞本质**: 业务逻辑在结算之前执行
3. **修复简单**: 调整执行顺序即可修复
4. **性能优化**: Facilitator nonce缓存可大幅提升性能

### 责任披露时间线

- **2025-11-06**: 发现漏洞
- **2025-11-06**: 编写攻击工具验证
- **2025-11-06**: 完成本安全分析报告
- **建议**: 30天内修复并发布

### 联系方式

如需讨论此漏洞或获取技术支持,请联系:
- GitHub Issues: https://github.com/coinbase/x402/issues
- 安全团队: security@coinbase.com

---

**免责声明**: 本文档仅用于安全研究和教育目的。任何未经授权使用这些信息进行攻击的行为都是违法的。
