---
title: Bonds
tags: [concept, yuma, math]
aliases: [债券, 验证者股权]
---

# Bonds (B)

[[Yuma 共识]] 里每个 validator 对每个 miner 持有的"股权"。像持股，决定长期分红。

## EMA 更新公式

$$
B_{i,j}^{(t+1)} = (1 - \alpha) \cdot B_{i,j}^{(t)} + \alpha \cdot W_{i,j}^{(t)}
$$

- `α`：更新速率（Yuma 1 固定 ~0.1，Yuma 2 [[Liquid Alpha]] 自适应）
- 持续打高分 → 债券积累
- 倒戈 → 慢慢转移

## 股息计算

$$
D_i = \sum_j B_{i,j} \cdot I_j
$$

**Validator 分红 = 对每个 miner 的持股 × 那个 miner 的业绩**。

## 博弈论效果

想象：
- **Alice** 长期看好 miner #42，`B = 0.8`
- **Bob** 跟风后加入，`B = 0.2`
- **Carol** 从不打高分，`B = 0`

#42 爆红时：
- Alice 赚最多（早期投资）
- Bob 赚一点（晚了）
- Carol 零分红

## 激励

✅ **早期发现好 miner**（像 VC）
✅ **稳定跟共识**（长期持有）
❌ 抄作业（抄得晚，bond 少）
❌ 离群打分（bond 积累不起来）

## 稳态分析

假设 validator 对 miner j 持续打相同分 `w`，bond 收敛到：

$$
B^* = w
$$

指数衰减：时间常数 ≈ `1/α`。
- α = 0.1 → ~10 个 Tempo 收敛
- α = 0.5 → ~2 个 Tempo 收敛

## 相关

- [[Yuma 共识]]
- [[Weight Matrix]]
- [[Liquid Alpha]]

## 参考模块

- [[05 - Yuma 共识]] §5.6
