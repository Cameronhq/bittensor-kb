---
title: Alpha 代币
tags: [concept, token, economics, dtao]
aliases: [α, Alpha, 子网代币]
---

# Alpha 代币 (α)

每个子网在 [[dTAO]] 上线后发行的自己的"股票"。

## 一子网一 α

```
α_1 ← Subnet 1 的股票
α_2 ← Subnet 2 的股票
...
α_N ← 每子网一个
```

## AMM 池

每个 α 有一个 `TAO ↔ α` 的流动性池（Uniswap v2 式）：

```
┌─────────────────────────┐
│  TAO 储备:  1000 TAO    │
│  α 储备:   500 α        │
│  价格:  1 α = 2 TAO     │
└─────────────────────────┘
```

池子价格 = 市场对该子网的定价。

## 功能

### 计价 validator stake
dTAO 后 [[Validator Permit]] 排名用 **α 持仓**，不是 TAO 持仓。

### 接收 emission
41/41/18 分的是 α 不是 TAO。

### 计价 emission 份额
子网 i 获得的 emission ∝ α_i 价格。

## 持有 α 的方式

1. **直接买入**：用 TAO 在 AMM 池 swap
2. **质押到子网**：链自动换成 α 并委托
3. **挖矿/验证**：作为 reward 赚取

## 变现

卖出 α → 经过 AMM → 得到 TAO。**有滑点风险 + 压低池子价格 → 下轮 emission 减少**。

## 创世

子网创建时自动初始化 AMM 池：
- TAO 储备 = lock_cost
- α 储备 = lock_cost（系统铸造）
- 初始价格 = 1 α = 1 TAO

## 风险

> [!danger]
> - **归零风险**：子网失败 → 流动性枯竭 → α 无法卖出
> - **贬值风险**：emission 增发 + 无买盘 → 持续下跌
> - **滑点风险**：大额交易实际价远差于显示价

## 相关

- [[dTAO]]
- [[TAO]]
- [[Validator Permit]]

## 参考模块

- [[03 - 经济学]]
- [[04 - 子网机制]]
