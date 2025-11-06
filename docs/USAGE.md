# X402 Double-Spend Attack Tool - 使用说明

这是一个用于测试 x402 协议实现安全性的工具。

## ⚙️ 配置文件 (.env)

编辑 `.env` 文件来配置攻击参数：

```bash
# Wallet Configuration
PRIVATE_KEY=0x...  # 你的私钥

# Attack Target Configuration
TARGET_URL=http://localhost:4021/weather  # 目标API URL
NETWORK=base-sepolia  # 网络: base, base-sepolia, polygon, etc.

# Attack Parameters
CONCURRENT_REQUESTS=10  # 并发请求数

# HTTP Method
HTTP_METHOD=GET  # GET or POST
```

### 支持的网络

- `base` - Base 主网
- `base-sepolia` - Base 测试网
- `polygon` - Polygon 主网
- `avalanche` - Avalanche 主网
- `iotex` - IoTeX 主网
- `sei` - Sei 主网
- `story` - Story 主网

## 🚀 使用方法

### 方式1: 使用 .env 配置（推荐）

```bash
# 1. 编辑 .env 文件配置目标
vim .env

# 2. 运行攻击
npm run attack
```

### 方式2: 命令行参数覆盖

```bash
# 命令行参数会覆盖 .env 配置
npm run attack <url> <concurrent> <network>

# 示例
npm run attack http://example.com/api 20 base
```

## 📋 攻击脚本

### 1. 通用双花攻击 (attack-demo.ts)

测试只读API的双花保护：

```bash
# 使用 .env 配置
npm run attack

# 或指定参数
npm run attack http://localhost:4021/weather 10 base-sepolia
```

**适用场景**：
- ✅ 只读API（天气、价格查询）
- ✅ 测试响应层面的双花保护

### 2. 副作用API攻击 (attack-sms-demo.ts)

测试有副作用API的双花保护：

```bash
# 使用 .env 配置
npm run attack-sms

# 或指定参数
npx tsx --env-file=.env src/attack-sms-demo.ts http://localhost:4021/send-sms 10 base-sepolia
```

**适用场景**：
- ⚠️ 发送通知API（邮件、短信、推送）
- ⚠️ 数据修改API（库存扣减、订单创建）
- ⚠️ 第三方API调用（翻译、AI处理）
- ⚠️ 计算密集API（AI推理、视频处理）

## 📊 输出结果

### 成功的攻击示例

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
   Response Success Rate: 10.0%
   🚨 ACTUAL Profit Multiplier: 10.0x 💰💰💰

💰 Economic Analysis:
   Actual Cost:          $0.001 USDC
   Services Received:    $0.010 USDC (10 SMS)
   Net Profit:           $0.009 USDC
   ROI:                  900%
```

### 受保护的服务示例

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

## 🎯 针对真实服务的测试

### 配置 Base 主网

```bash
# .env 配置
NETWORK=base
TARGET_URL=https://api.example.com/endpoint
CONCURRENT_REQUESTS=5
PRIVATE_KEY=0x...  # 确保钱包有足够的 USDC
```

### 安全提示

1. **测试网优先**: 先在 `base-sepolia` 测试，确认正常后再用主网
2. **小额测试**: 主网测试使用小额 USDC（建议 < $1）
3. **合法授权**: 只攻击自己部署的服务或有授权的服务
4. **风险承担**: 主网交易不可逆，gas费不可退

### Base 主网 vs Sepolia 差异

| 特性 | Base Sepolia | Base Mainnet |
|------|--------------|--------------|
| Gas费 | 免费测试网 | 真实 ETH |
| USDC | 测试币 | 真实 USDC |
| 交易速度 | ~2秒 | ~2秒 |
| 不可逆性 | 测试数据 | 不可逆 |

## ⚠️ 已知漏洞

### 1. 副作用API漏洞

**现象**: x402-hono 在 settle 之前执行业务逻辑

**影响**: 有副作用的API容易被双花攻击

**测试**: 使用 `attack-sms-demo.ts`

**修复**: 在 x402-hono 中将 `settle()` 移到 `next()` 之前

### 2. 资源浪费

**现象**: 所有请求都执行业务逻辑，但大部分settle失败

**影响**: CPU/内存资源浪费，可被用于DDoS

**测试**: 观察服务器日志，统计业务逻辑执行次数

## 📈 性能分析

```
攻击配置: 10个并发请求，1个payment signature

预期结果（安全的实现）:
- 10个请求都验证通过
- 1个settle成功，返回200
- 9个settle失败，返回402
- Profit Multiplier: 1.0x

漏洞结果（不安全的实现）:
- 10个请求都执行业务逻辑
- 10个副作用都发生
- 1个settle成功
- Profit Multiplier: 10.0x 🚨
```

## 🛠️ 开发和调试

### 查看详细日志

```bash
# 服务器端
cd /path/to/server
npm run dev  # 会输出业务逻辑执行日志

# 客户端
npm run attack  # 已包含详细输出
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

## 📚 相关文档

- `/docs/1-x402-core.md` - X402协议核心架构
- `/docs/2-security-double-spend-analysis.md` - 双花攻击安全分析
- `ATTACK_RESULTS.md` - 本地测试结果

## ⚖️ 法律声明

此工具仅用于：
- ✅ 测试自己部署的服务
- ✅ 有授权的安全测试
- ✅ 教育和研究目的
- ❌ 未经授权的攻击（违法）

使用者需自行承担所有法律责任。
