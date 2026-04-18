---
title: Validator Permit
tags: [concept, validator, stake, permission]
aliases: [打分权, 验证者资格]
---

# Validator Permit

子网内的"打分权"。稀缺资源。

## 规则

每子网 **256 UID 槽位**，但**只有前 64 名按 stake 排序的 hotkey 有 Permit**。

```
┌──────┬────────────┬───────────────┐
│ Rank │ Stake      │ Validator?    │
├──────┼────────────┼───────────────┤
│ 1-64 │ ...        │ ✅ Yes         │
│ 65+  │ ...        │ ❌ No (miner) │
└──────┴────────────┴───────────────┘
```

## dTAO 后的重要变化

> [!important]
> dTAO 后，排序用的 **stake 是 α 持仓量**，不是 TAO 持仓量！
> 所以 "validator stake 排名" 和 "TAO 富豪榜" 是两回事。

这意味着：
- 你可以有很多 TAO，但某子网没 α → 在那个子网没话语权
- Validator 和具体子网**经济绑定**
- 子网烂 → α 贬值 → stake 缩水 → 失去 Permit

## 为什么要 stake 门槛？

如果打分权免费：
- 攻击者注册 1000 个 hotkey，全投自己 miner
- 女巫攻击瞬间破坏 Yuma

门槛作用：
- **作恶成本**：操纵需锁 12,000+ TAO (~$5M)
- **身份稀缺**：前 64 位本身是竞争资源
- **利益绑定**：作恶自损

## Take 机制

Validator 的 41% emission 按 stake 比例分给 delegators，自己抽 take：
- 通常 8-18%
- 好 validator 降 take 抢委托 → APY 提高 → 更多 stake → 更稳固

## 寡头化

2026 年主网前 10 validator 加总约 60% stake。去中心化 AI 的争议点。

## 相关

- [[Alpha 代币]]
- [[Bonds]]
- [[dTAO]]

## 参考模块

- [[04 - 子网机制]] §4.5
