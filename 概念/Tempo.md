---
title: Tempo
tags: [concept, time, consensus]
aliases: [心跳, 周期]
---

# Tempo

Bittensor 的时间单位 / 结算周期。

## 定义

```
1 Tempo = 360 blocks ≈ 72 分钟
```

## 生命周期

每个 Tempo 是**结算周期**：

```
Tempo 开始
  ↓
Validators 持续打分（累积 weights）
  ↓
Miners 持续服务（响应请求）
  ↓
Tempo 结束（第 360 块）
  ↓
链上跑 Yuma 共识 → 输出 I / D 向量
  ↓
Emission 分发给各 hotkey → 自动流入绑定 coldkey
```

## 数字直觉

- 一天约 **20 个 Tempo**
- 20 次 Yuma 结算 / day
- 20 次 emission 发放 / day

## 为什么是 360？

没有深刻原因，经验参数。早期实验选的，改太麻烦就保留。

## 相关概念

- [[Yuma 共识]] — Tempo 结束时执行
- [[Metagraph]] — 每 Tempo 更新

## 参考模块

- [[02 - 架构基础]]
- [[05 - Yuma 共识]]
