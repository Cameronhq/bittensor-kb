---
title: Weight Matrix
tags: [concept, yuma, math]
aliases: [W, 权重矩阵]
---

# Weight Matrix (W)

[[Yuma 共识]] 的输入。每个 validator 向链上提交对所有 miner 的打分向量，堆叠成 N×N 矩阵。

## 结构

```
            miner→  0     1     2    ...   N-1
validator ↓       ┌────────────────────────────────┐
     0            │0.00  0.20  0.00  ... 0.30      │
     1            │0.00  0.15  0.05  ... 0.20      │
     ...          │ ...                            │
     N-1          │0.00  0.02  0.80  ... 0.18      │
                  └────────────────────────────────┘
```

## 约束

- `W[i,j] ∈ [0, 1]`
- 每行和为 1（validator 的打分是概率分布）
- 稀疏（大多数 UID 之间没打分）

## 提交方式

Validator 在每个 [[Tempo]] 期间持续打分，累积权重，Tempo 结束前提交：

```python
subtensor.set_weights(
    netuid=1,
    wallet=wallet,
    uids=[0, 1, 2, ...],
    weights=[0.0, 0.2, 0.0, ...]
)
```

## 链上存储

Metagraph 的 `W` 字段，大小 `(N, N)`，通常稀疏存储。

## 攻击与防御

- **攻击**：validator 合谋给自己人打高分
- **防御**：[[Yuma 共识]] 的中位数过滤 (Step 2)

## 相关

- [[Yuma 共识]]
- [[Bonds]]
- [[Metagraph]]

## 参考模块

- [[05 - Yuma 共识]]
