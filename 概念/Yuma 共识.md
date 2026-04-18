---
title: Yuma 共识
tags: [concept, consensus, math, yuma]
aliases: [Yuma Consensus]
---

# Yuma 共识

Bittensor 的核心评分聚合算法。命名来自加州沙漠小镇 Yuma。

## 一句话

> 不信任个体，信任共识；不奖励当下，奖励先见。

## 输入

- **W** (N×N)：[[Weight Matrix|权重矩阵]]，validator 对 miner 的打分
- **S** (N)：stake 向量

## 输出

- **I** (N)：miner 的 emission 分配
- **D** (N)：validator 的 emission 分配

## 五步流程

```
① R_j = Σ S_i · W_ij              预排名（stake 加权）
② C_j = weighted_median(W[:,j], S) 中位数共识（抗合谋）
③ I_j = R_j · σ(ρ(C_j - κ))       sigmoid 过滤
④ B_ij += α·(W_ij - B_ij)          Bonds EMA 更新
⑤ D_i = Σ B_ij · I_j              股息分红
```

## 各步骤防的攻击

| 步骤 | 防 |
|------|-----|
| ① Stake 加权 | 女巫（需 stake 门槛） |
| ② 中位数 | <50% stake 合谋 |
| ③ Sigmoid | 巨鲸单方吹捧 |
| ④ Bonds | 懒惰抄作业 |
| ⑤ Dividends | 躺平吃红利 |

## 防不住的

- Miner 伪造输出 → 子网 owner 评分代码责任
- >50% stake 合谋

## 版本

- **Yuma 1**：α 固定 ~0.1
- **Yuma 2** (2024)：[[Liquid Alpha]] 自适应

## 关键洞察

### Miner 反直觉最优

> 不是"打高分"，是"**稳定处于共识中上游**"。
> 过于突出被 sigmoid 砍，平稳靠前才是最优。

### Validator 是"VC"

[[Bonds]] 机制奖励**早期发现好 miner** 的 validator，惩罚抄作业。

## 相关

- [[Weight Matrix]]
- [[Bonds]]
- [[Liquid Alpha]]

## 参考模块

- [[05 - Yuma 共识]]（完整推导）
