# x402-fetch-double-spend

一个用于测试 x402 协议实现安全性的工具，专门用于检测双花攻击漏洞。

> ⚠️ **警告**: 此工具仅用于安全研究、教育目的和授权的渗透测试。未经授权对他人服务进行攻击是违法行为。

## 概述

此工具可以测试 x402 协议实现是否存在双花攻击漏洞。通过发送多个使用相同支付签名(nonce)的并发请求，检测服务是否正确防护了：

1. **响应层面的双花** - 是否只返回一个成功响应
2. **副作用层面的双花** - 是否只执行一次业务逻辑（关键！）

## 安装

```bash
cd /path/to/x402-fetch-double-spend
pnpm install
```

## 配置

### 1. 创建 .env 文件

```bash
cp .env.example .env
```

### 2. 编辑 .env 配置

```bash
# Wallet Configuration
PRIVATE_KEY=0x...  # 你的钱包私钥

# Attack Target Configuration
TARGET_URL=http://localhost:4021/weather  # 目标API URL
NETWORK=base-sepolia  # 网络: base, base-sepolia, polygon, etc.

# Attack Parameters
CONCURRENT_REQUESTS=10  # 并发请求数量

# HTTP Method
HTTP_METHOD=GET  # GET or POST

# For POST requests (optional)
# POST_BODY={"phone": "+1234567890", "message": "Test"}
```

### 支持的网络

- `base` - Base 主网
- `base-sepolia` - Base 测试网
- `polygon` - Polygon 主网
- `avalanche` - Avalanche 主网
- `iotex` - IoTeX 主网
- `sei` - Sei 主网
- `story` - Story 主网
- `abstract` - Abstract 主网

## 使用方法

### 方式1: 测试只读API (通用双花攻击)

```bash
# 使用 .env 配置
npm run attack

# 或使用命令行参数覆盖
npm run attack <url> <concurrent> <network>

# 示例
npm run attack http://localhost:4021/weather 10 base-sepolia
```

**适用场景**:
- ✅ 只读API（天气、价格查询）
- ✅ 测试响应层面的双花保护
- ✅ 测试资源浪费问题

### 方式2: 测试副作用API (SMS攻击)

```bash
# 使用 .env 配置
npm run attack-sms

# 或使用命令行参数
npx tsx --env-file=.env src/attack-sms-demo.ts <url> <concurrent> <network>

# 示例
npm run attack-sms http://localhost:4021/send-sms 10 base-sepolia
```

**适用场景**:
- ⚠️ 发送通知API（邮件、短信、推送）
- ⚠️ 数据修改API（库存扣减、订单创建）
- ⚠️ 第三方API调用（翻译、AI处理）
- ⚠️ 计算密集API（AI推理、视频处理）

## 输出结果解读

### 成功的攻击（存在漏洞）

```
📊 API Response Summary:
   Total Requests:       10
   Successful (200 OK):  1 ✅
   Failed (402):         9 ❌
   Settled On-Chain:     1 💰

📱 Side-Effect Analysis:
   SMS Sent (Actual):    10 📱
   SMS Paid For:         1 💰
   Unpaid SMS:           9 🚨

📈 Attack Effectiveness:
   🚨 ACTUAL Profit Multiplier: 10.0x 💰💰💰

💰 Economic Analysis:
   Actual Cost:          $0.001 USDC
   Services Received:    $0.010 USDC (10 SMS)
   Net Profit:           $0.009 USDC
   ROI:                  900%

🚨 VULNERABILITY CONFIRMED! 🚨
```

**解读**: 服务存在严重漏洞！虽然只有1个请求返回200，但10个副作用都执行了。

### 受保护的服务（安全）

```
📊 Summary:
   Total Requests:       10
   Successful (200 OK):  1 ✅
   Failed:               9 ❌
   Settled On-Chain:     1 💰

📈 Effectiveness:
   Success Rate:         10.0%
   Profit Multiplier:    1.0x  ✅ 安全

✅ Server has adequate protection
```

**解读**: 服务安全！只有1个副作用执行，符合预期。

## 测试 Base 主网

### ⚠️ 使用真实资产前必读

1. **先在测试网测试**: 使用 `base-sepolia` 验证工具正常工作
2. **小额测试**: 主网测试建议使用 < $1 USDC
3. **合法授权**: 只测试自己部署的服务或有授权的服务
4. **风险承担**: 主网交易不可逆，gas费不可退

### Base 主网配置示例

```bash
# .env
PRIVATE_KEY=0x...
TARGET_URL=https://api.example.com/endpoint
NETWORK=base
CONCURRENT_REQUESTS=5  # 主网建议使用较小的并发数

# 运行攻击
npm run attack
```

### Base 主网 vs Sepolia 对比

| 特性 | Base Sepolia | Base Mainnet |
|------|--------------|--------------|
| Gas费 | 免费测试网 | 真实 ETH |
| USDC | 测试币 | 真实 USDC |
| 交易速度 | ~2秒 | ~2秒 |
| 不可逆性 | 测试数据 | 不可逆 |

## 项目结构

```
x402-fetch-double-spend/
├── src/
│   ├── attack-demo.ts          # 通用双花攻击脚本
│   └── attack-sms-demo.ts      # 副作用API攻击脚本
├── docs/
│   ├── USAGE.md                # 详细使用说明
│   └── 2-security-double-spend-analysis.md  # 安全分析报告
├── .env                        # 配置文件（不提交）
├── .env.example                # 配置模板
├── package.json
└── README.md
```

## 文档

- **[USAGE.md](./docs/USAGE.md)** - 详细使用指南（中文）
- **[2-security-double-spend-analysis.md](./docs/2-security-double-spend-analysis.md)** - 完整安全分析报告

## 工作原理

### 双花攻击流程

```mermaid
sequenceDiagram
    participant A as 攻击者
    participant S as 服务器
    participant B as 区块链

    Note over A: 创建1个payment signature (nonce)

    par 10个并发请求
        A->>S: Request #1 (same nonce)
        A->>S: Request #2 (same nonce)
        A->>S: Request #3-10 (same nonce)
    end

    Note over S: 如果先执行业务逻辑再settle

    par 所有业务逻辑都执行
        S->>S: Execute logic #1 🚨
        S->>S: Execute logic #2 🚨
        S->>S: Execute logic #3-10 🚨
    end

    par settle尝试
        S->>B: settle #1 ✅
        S->>B: settle #2 ❌ (nonce已使用)
        S->>B: settle #3-10 ❌
    end

    S-->>A: Response #1: 200 OK
    S-->>A: Response #2-10: 402 Error

    Note over A: 用1次支付，获得10次服务！
```

### 漏洞原因

x402-hono 当前实现的执行顺序：

```typescript
1. verify()   // ✅ 所有请求通过
2. next()     // 🚨 所有请求执行业务逻辑（副作用发生）
3. settle()   // ❌ 只有1个成功
4. return     // 只返回1个200，但副作用已经全部发生！
```

正确的实现应该是：

```typescript
1. verify()   // ✅ 验证签名
2. settle()   // ✅ 先结算
3. next()     // ✅ 只有settle成功才执行业务逻辑
4. return     // ✅ 安全！
```

## 受影响的API类型

| API类型 | 是否有漏洞 | 严重程度 |
|---------|-----------|---------|
| 只读查询 | ✅ 安全* | 🟡 低 (CPU浪费) |
| 发送通知 | ❌ 不安全 | 🔴 严重 |
| 数据修改 | ❌ 不安全 | 🔴 严重 |
| 第三方API | ❌ 不安全 | 🔴 严重 |
| 代币兑换 | ❌ 不安全 | 🔴 严重 |

\* 只读查询响应层面安全，但存在资源浪费问题

## 开发

### 运行本地测试

```bash
# 1. 启动测试服务器
cd /path/to/x402/examples/typescript/servers/hono
npm run dev

# 2. 运行攻击
cd /path/to/x402-fetch-double-spend
npm run attack-sms
```

### 修改攻击脚本

```typescript
// src/attack-demo.ts 或 src/attack-sms-demo.ts

// 修改并发数
const CONCURRENT_REQUESTS = 20;

// 修改HTTP方法
const HTTP_METHOD = "POST";

// 添加自定义请求体
body: JSON.stringify({
  custom: "data"
})
```

## 法律声明

此工具仅用于：

- ✅ 测试自己部署的服务
- ✅ 有授权的安全测试
- ✅ 教育和研究目的
- ✅ CTF 竞赛和安全研究

**禁止用于**：

- ❌ 未经授权的攻击（违法）
- ❌ 恶意破坏服务
- ❌ 盗取他人资产

使用者需自行承担所有法律责任。

## 许可证

MIT

## 贡献

欢迎提交 Issue 和 Pull Request。

## 联系方式

如需报告安全漏洞或获取技术支持：
- GitHub Issues: https://github.com/coinbase/x402/issues
- 安全团队: security@coinbase.com

---

**免责声明**: 本工具仅用于安全研究和教育目的。使用本工具对未经授权的服务进行攻击是违法行为，开发者不承担任何法律责任。
