---
title: Liquid Alpha
tags: [concept, yuma, yuma2]
aliases: [自适应 α]
---

# Liquid Alpha

Yuma 2.0 (2024) 的核心升级。让 [[Bonds]] 的更新速率 α 自适应。

## Yuma 1 的问题

固定 α = 0.1 带来：
- **问题 A**：新 miner 崛起，bond 积累太慢，早期发现没用
- **问题 B**：老 miner 崩盘，bond 撤资太慢，损失扩大

## Yuma 2.0 的解决

$$
\alpha_j^{(t)} = f(\text{consensus\_volatility}_j)
$$

- 共识剧烈波动 → α 调高，bond 更新快
- 共识稳定 → α 调低，奖励长期持有

## 效果

让 Bittensor 变成一个**能快速响应变化、但稳态下有粘性**的市场。类似股市风险度量自适应。

## 相关

- [[Yuma 共识]]
- [[Bonds]]

## 参考模块

- [[05 - Yuma 共识]] §5.7
