---
title: SN75 Hippius
tags: [subnet, sn75, hippius, storage, infrastructure, depin]
netuid: 75
subnet_name: Hippius
launch: 2025
status: active
category: decentralized-storage
created: 2026-04-17
updated: 2026-04-17
market_cap_rank: 10
---

# SN75 — Hippius

> **市值 #10**。Bittensor 原生的 S3 替代——去中心化持久存储。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **75** |
| 名称 | Hippius |
| 类型 | 去中心化存储 (DePIN) |
| 团队 | **The Nerve Lab** |
| α 市值 | **~95,100 TAO (~$23.4M)** |
| α 价格 | ~0.0238 TAO |
| GitHub | [thenervelab/hippius-storage-miner](https://github.com/thenervelab/hippius-storage-miner) |

一句话定位：**"Bittensor 版 Filecoin / Arweave"——为 AI 生态提供持久对象存储**。

## 2. 前置 Context

### 2.1 领域背景：AI 时代的存储需求

- **AI 训练数据爆炸**：单个 LLM 预训练数据 ~15T tokens ≈ 几十 TB；图像/视频数据集 PB 级
- **模型权重也要存**：70B 模型 fp16 = 140GB，一个公司可能有几十个 checkpoint
- **推理日志与 RAG**：生产 AI 系统每天产生 TB 级日志 + 向量库
- **S3 是事实标准**：AWS S3 API 被所有工具默认支持 → 任何替代品都必须兼容 S3 API

### 2.2 核心概念扫盲

| 概念 | 一句话解释 | 与 Hippius 关系 |
|---|---|---|
| **Object storage (对象存储)** | bucket + key + blob，RESTful API | S3 的形态 |
| **Proof of Storage / Spacetime** | 证明"我一直在存你的数据" | Filecoin 的核心机制 |
| **Merkle proof** | 证明某个片段确实在完整数据里 | Hippius challenge 基础 |
| **Erasure coding** | 把数据切片并加冗余（如 10+4） | 少量节点掉线也能恢复 |
| **Hot vs Cold storage** | 访问频率——热定价高延迟低 | AI 场景大多是 warm/cold |
| **S3-compatible** | 实现 S3 API 子集 | 关键兼容性需求 |

### 2.3 Bittensor 机制前置

- DePIN 类子网 → **看实际存储量 + 读取次数**而非 miner 数
- 存储经济结构：miner 成本低 + 激励高 → 供给容易，但**长期持久性**是问题（矿工掉线 = 数据丢）

## 3. 中心化竞品 / Alternatives

### 3.1 中心化竞品（云存储）

| 玩家 | 定价（存储 + 流量） | 定位 |
|---|---|---|
| **AWS S3** | $0.023/GB-month + $0.09/GB 出站 | 事实标准 |
| **Cloudflare R2** | $0.015/GB-month + **$0 出站** | 价格杀手 |
| **Backblaze B2** | $0.005/GB-month + $0.01/GB | 超低价 |
| **Wasabi** | $0.0068/GB-month + $0 出站 | 专注 cold-ish |
| **GCS / Azure Blob** | ~$0.020/GB-month | 云大厂 |

### 3.2 去中心化存储竞品

| 项目 | 机制 | 规模 |
|---|---|---|
| **Filecoin** | Proof of Replication + Spacetime | 全球最大去中心化存储，20+ EB 容量 |
| **Arweave** | 一次付费永久存储 | 专攻"永久数据"，20+ PB |
| **Storj** | 分片 + 加密 + S3 API | 企业路线，100+ PB |
| **Sia / Skynet** | P2P 存储市场 | 较早项目 |
| **IPFS (协议)** | 内容寻址协议（不保证持久） | 基础设施层 |
| **Walrus (Mysten Labs)** | Sui 上的新一代存储 | 2024 新项目，高性能路线 |
| **ShadowDrive (Solana)** | Solana 生态存储 | 生态内使用 |

### 3.3 对比维度

| | Hippius | Filecoin | Arweave | Storj | AWS S3 | Cloudflare R2 |
|---|---|---|---|---|---|---|
| 定价 | 未定 | 极低 | 一次性 | 低 | 标准 | 低 |
| 持久性保证 | 经济激励 | PoSt 强证明 | 永久承诺 | Audit | SLA 99.9999% | SLA |
| S3 API | 规划中 | 通过网关 | 非原生 | ✅ | ✅ | ✅ |
| 读取延迟 | 未知 | 慢（分钟级） | 慢 | 中 | 毫秒级 | 毫秒级 |
| 企业采用 | 无 | 少数 | 少数 | ✅ | 普遍 | 快速增长 |

### 3.4 为什么有机会 / 可能输

**机会**：
1. **Bittensor 生态自用**——SN3/SN9 训练数据、SN64 模型权重、SN5 索引数据都需要存储
2. **代币激励**——矿工拿 α 补贴硬盘成本
3. **AI 场景特殊性**——可能需要和 compute（Chutes）就近，延迟敏感场景 Filecoin 不行

**可能输**：
1. **Filecoin 八年先发优势**——规模、生态、工具链全面碾压
2. **Cloudflare R2 降维打击**——$0 出站 + 企业信任，很多"去中心化存储客户"会反而用 R2
3. **延迟挑战**——AI 训练要高带宽读，家用网络扛不住
4. **数据丢失风险**——矿工下线→冗余不够→数据永久丢失，一次大事故就会毁信任

## 4. 任务定义

```
用户: 上传文件/数据集
       │
       ▼
Miners: 存储数据 + 维护冗余（erasure coding）
       │
       ▼
Validators: 定期 challenge:
  - 数据还在吗？(availability check)
  - 完整性 (Merkle proof)
  - 读取延迟
  - 冗余度
```

## 5. 评分机制

```
Validator 评分:
1. 定期发送 challenge:
   - "返回文件 X 的 byte N-M"
   - "返回文件 X 的 Merkle proof"
2. Miner 返回数据 + proof
3. 评分 = availability × integrity × latency × capacity
```

### 防作弊

- **Merkle proof**：不能只存 hash，要能返回任意片段
- **随机挑战**：防止只存热数据丢冷数据
- **时间证明**：定期 challenge 确保数据持续存在

## 6. 矿工博弈

| 作弊方式 | 反制 |
|----------|------|
| 声明大容量实际没存 | Merkle challenge 暴露 |
| 收到数据立即丢弃 | 定期 availability check |
| 延迟返回（慢慢读取） | 延迟打分 |
| 被挑战时才去他处拉数据 | 挑战频率 + 带宽监控 |

## 7. 三层估值

### Layer 1: 真实收入 ⚠️
- AI 生态自用需求存在但规模未明
- Filecoin/Arweave 已在领先
- 付费客户 ARR 未公开

### Layer 2: Emission Yield ✅
### Layer 3: 叙事 ✅
- DePIN + "AI 需要存储" 双热点

## 8. 风险

1. **Filecoin/R2 夹击**——去中心化侧 Filecoin 更大，中心化侧 R2 更便宜更可靠
2. **矿工经济不可持续**——硬盘成本低 → emission 是主要收入 → α 跌则矿工撤 → 数据丢
3. **长期持久性** vs **短期激励**根本矛盾
4. **规模 gap**——和 AWS 的可靠性/工具链差距巨大
5. **无 S3 API 原生**——集成摩擦大

## 9. 核心观察

> [!tip] Hippius 的关键战略：服务 Bittensor 生态内部
> 想和 Filecoin 正面抢市场是绝路。聪明打法是成为 Bittensor 子网间的"默认存储层"——SN3 存 checkpoint、SN5 存索引、SN64 存模型权重。生态内部流量就足以撑起市值。

> [!warning] 数据丢失一次就完蛋
> 去中心化存储最大的信任危机是**真的有客户数据丢了**。Hippius 如果发生一次重大丢失事故，很难恢复信任。

## 10. 参考

- [GitHub: thenervelab/hippius-storage-miner](https://github.com/thenervelab/hippius-storage-miner)
- [taostats.io/subnets/75](https://taostats.io/subnets/75)

## 相关

- [[SN51 - Celium]] — 同类 DePIN（计算）
- [[SN3 - Templar]] / [[SN9 - IOTA]] — 潜在下游客户（训练数据）

→ [[00 - 索引|子网解剖索引]]
