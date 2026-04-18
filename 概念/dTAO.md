---
title: dTAO
tags: [concept, economics, mechanism]
aliases: [Dynamic TAO, 动态 TAO]
---

# dTAO (Dynamic TAO)

2025 年 2 月 13 日上线的重大经济模型升级。**取代了 Root Network 的 64 人投票机制**，让市场决定 emission 分配。

## 核心理念

> 谁值得更多 emission，不由 64 人投票，由市场用真金白银"买入"来决定。

## 实现机制

每个子网发行自己的 [[Alpha 代币|α]]，每子网有 AMM 池（Uniswap v2 式 x*y=k）：

```
TAO ↔ α_i
```

池子**价格**决定该子网 emission 份额：

```
子网 i 的 emission 份额 = price_i / Σ(price_j)
```

## 反馈循环

```
买入 α → 价格 ↑ → emission ↑ → 吸引好矿工 
    ↑                                    │
    └─── 质量 ↑ ←── 智能产出 ↑ ← ───────┘
```

- 好子网：正反馈
- 烂子网：死亡螺旋

## dTAO 前后对比

| 维度 | 前 dTAO | 后 dTAO |
|------|---------|---------|
| 谁决定 emission | 64 根验证者投票 | AMM 市场 |
| 奖励形态 | TAO | α |
| 质押 | 委托 TAO | 买 α + 委托 |
| Owner 动力 | 游说 | 把子网做好 |
| 失败子网 | 靠关系续命 | 死亡螺旋出局 |

## 关键推论

- **Owner 18% 不再是印钞机**，因为拿到的是 α 不是 TAO
- **质押 = 买入子网"股票"**，有汇率风险
- **Validator 和子网绑定**，不可能坑自己的子网赚钱

## 相关

- [[TAO]]
- [[Alpha 代币]]
- [[Validator Permit]]

## 参考模块

- [[03 - 经济学]]
