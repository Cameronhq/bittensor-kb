---
title: Metagraph
tags: [concept, state, subnet]
aliases: [元图]
---

# Metagraph

子网所有公开状态的快照对象。

## 核心字段

```python
meta = subtensor.metagraph(netuid=1)

meta.uids             # UID 列表
meta.hotkeys          # 每 UID 的 hotkey
meta.coldkeys         # 每 UID 的 coldkey
meta.stake            # stake 向量（dTAO 后是 α）
meta.validator_permit # bool 数组：谁有打分权
meta.W                # 权重矩阵 (N×N)，Yuma 输入
meta.S                # stake 向量（归一化）
meta.R                # ranks（Yuma 输出）
meta.C                # consensus
meta.I                # incentive（miner emission 权重）
meta.E                # emission（本轮分到的）
meta.axons            # axon endpoint: IP:port
meta.T                # trust
meta.D                # dividends
meta.B                # bonds
```

## 更新频率

每个 [[Tempo]] 更新一次（约 72 分钟）。

## 使用场景

- **Validator**：查 miner 的 axon 地址发请求
- **Miner**：查自己的 incentive 排名
- **Owner**：分析子网健康度
- **投资者**：评估 α 价值

## 示例：查前 10 miner

```python
meta = sub.metagraph(netuid=1)
top = meta.I.argsort()[-10:][::-1]
for uid in top:
    print(f"UID {uid}: I={meta.I[uid]:.4f}, "
          f"stake={meta.S[uid]:.2f}, "
          f"axon={meta.axons[uid].ip}:{meta.axons[uid].port}")
```

## 相关

- [[UID]]
- [[Weight Matrix]]
- [[Yuma 共识]]

## 参考模块

- [[02 - 架构基础]] §2.5
