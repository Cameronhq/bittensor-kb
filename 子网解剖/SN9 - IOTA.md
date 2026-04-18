---
title: SN9 IOTA
tags: [subnet, sn9, iota, pretraining, llm, macrocosmos]
netuid: 9
subnet_name: IOTA (ex-Pretrain)
launch: 2023
status: active
category: llm-pretraining
created: 2026-04-17
updated: 2026-04-17
market_cap_rank: 11
---

# SN9 — IOTA (ex-Pretrain)

> **市值 #11**。Bittensor 生态最老的训练子网——从"纯竞争选秀"进化为"协作-竞争混合"。技术路线和 [[SN3 - Templar]] 形成鲜明对照。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **9** |
| 名称 | IOTA（Incentivized Orchestrated Training Architecture，原 Pretrain） |
| 类型 | 协作 / 竞争混合 LLM 预训练 |
| 团队 | **Macrocosmos** |
| α 市值 | **~92,500 TAO (~$22.8M)** |
| α 价格 | ~0.0225 TAO |
| GitHub | [macrocosm-os/pretraining](https://github.com/macrocosm-os/pretraining) |

一句话定位：**"和 SN3 并列的去中心化预训练子网"——但走不同技术路线（竞争+协作混合）**。

## 2. 前置 Context

### 2.1 领域背景

见 [[SN3 - Templar#2. 前置概念速查|Templar 前置]]（预训练 / gradient 基础）。SN9 和 SN3 面临**同样的外部竞争格局**（GPT-5 / Llama 4 / Gemini 3），但**机制路线不同**。

### 2.2 核心概念扫盲

除 [[SN3 - Templar]] 已覆盖的概念，SN9 特有：

| 概念 | 一句话解释 | 与 IOTA 关系 |
|---|---|---|
| **Perplexity (PPL)** | 模型对测试文本的"困惑度"——越低越好 | IOTA 评分主指标 |
| **FineWeb / C4** | 主流预训练测试数据集 | Validator eval 的 held-out set |
| **Model weights submission** | 矿工上传完整模型权重 | SN9 早期模式 |
| **Gossip-based aggregation** | 节点间点对点同步 | IOTA 架构借鉴 |

### 2.3 Bittensor 机制前置

- **评分滞后性**：每次 eval 要下载整个模型（几十 GB）→ validator 开销大
- **SN9 vs SN3 是 Bittensor 生态内部一次公开路线之争**——协作 vs 竞争 vs 混合

## 3. 中心化竞品 / Alternatives

与 [[SN3 - Templar]] 面临**相同对手**（GPT-5 / Llama 4 / DeepSeek 等），此处不重复。

### 去中心化同行（SN9 的真正威胁）

| 项目 | 最大模型 | 激励机制 | vs SN9 |
|---|---|---|---|
| **Prime Intellect INTELLECT-1** (2024) | 10B | 融资 + INTL 代币 | 已达 SN9 同等规模 |
| **Prime Intellect INTELLECT-2** (2025) | **32B** | 同上 | **已超过 SN9 top miner 规模** |
| **Prime Intellect INTELLECT-3** (预期 2026) | 更大 | 同上 | 拉大差距中 |
| **Nous Research Psyche / DisTrO** | 算法框架 | 基金会支持 | IOTA 的算法源头 |
| **SN3 Templar** | 72B | dTAO | 同生态姊妹，规模碾压 SN9 |

### SN9 vs SN3 核心区别

| | SN9 IOTA | SN3 Templar |
|---|---|---|
| 矿工模式 | 早期：独立训练比 PPL；现在：部分协作 | 从一开始全协作 |
| 矿工提交 | 模型权重 | Gradient |
| 产出 | 多个竞争模型 | 一个共同模型 (Covenant-72B) |
| 评估 | Perplexity + benchmark | Gradient 质量 + compute proof |
| 团队 | Macrocosmos | Templar / Rao |
| 类比 | 选秀比赛 | 同一公司工程团队 |

### 为什么有机会 / 可能输

**机会**：
1. "竞争 + 协作"混合模式在**作弊检测**上可能更简单（模型权重可直接跑 benchmark）
2. IOTA 协作池降低了参与门槛，单 A100 即可入场

**可能输**：
1. 和 SN3 争夺同一批开源训练社区
2. 下载完整模型 eval 开销大 → validator 经济性差
3. **没有 Covenant-72B 这种"标志性产出"**——缺少叙事锚
4. **Prime Intellect INTELLECT-2 (32B) 已在规模上超过 SN9 top miner**——外部同路线正在甩开它

## 4. 历史地位与演进史

### 4.1 历史地位：Bittensor 训练子网的「鼻祖」

**SN9 比 SN3 还老**。2023 年作为 `Pretrain` 子网启动，是 Bittensor 生态第一个让人相信"去中心化训练 LLM 可能"的子网。2025 年升级改名为 **IOTA** (Incentivized Orchestrated Training Architecture)。

团队 **Macrocosmos** 是 Bittensor 生态的"连续子网创业者"：
- 运营 SN9 Pretraining、SN13 Data Universe、SN37 Finetuning 等多个子网
- **风险**：注意力分散是 Macrocosmos 系子网的共同短板

### 4.2 演进史：从纯竞争到协作-竞争混合

#### 阶段 1（2023-2024）：纯选秀模式

```
Miner 独立训 → 上传 HuggingFace → Validator 下载 → 跑 PPL → 排名
                                                              │
                                                              ▼
                                                   第一名通吃，其他人吃土
```

问题很快暴露：
1. **单节点规模上限**：~7B-14B，永远做不了 70B+
2. **算力浪费**：99% miner 算出的模型扔进垃圾桶
3. **抄袭泛滥**：直接下载 Llama-2 改改就上传

#### 阶段 2（2025+）：IOTA 协作-竞争混合

借鉴 **Nous Research 的 DisTrO 通信压缩算法** + 部分协作训练池 + 保留竞争评估。

> 本质：**承认了纯竞争打不过 SN3 的规模**，所以学 SN3 做协作；但保留 PPL 比拼保留竞争活力。

## 5. 任务定义

最初（2023-2024）是**竞争式预训练**：矿工各自训练，validator 比 PPL。

2025 年升级为 **IOTA**：矿工组成协作集群（类似 SN3 的分布式训练），但保留了竞争评估。

```
早期: 独立训练 → 上传权重 → 比 PPL
现在: IOTA 协作训练 + 独立提交模型 → 比 PPL
```

## 6. 评分机制 + Perplexity 深入

### 6.1 评分流程

```
Validator 评分:
1. Miner 上传模型权重到 HuggingFace / IPFS
2. Validator 下载模型
3. 在 held-out 数据集 (FineWeb, C4) 计算 perplexity
4. 评分 = 1 / perplexity (越低越好)
5. 额外检查:
   - 与已知公开模型 hash 对比 → 防抄袭
   - 模型指纹（内部激活模式）对比 → 防微调洗白
   - 参数量上限 → 公平竞争
```

### 6.2 Perplexity 到底是什么

> **Perplexity = 模型对一段文本"有多困惑"**
> 数学上：PPL = exp(cross_entropy_loss)

| PPL 值 | 含义 |
|---|---|
| 1 | 完美预测每个词（理论极限） |
| 10 | ~GPT-4 / Llama-3 在 WikiText 的水平 |
| 100 | 平均在 100 个候选词里瞎猜 |
| 1000+ | 基本是随机模型 |

**PPL 越低 → 模型越聪明**。Validator 在 FineWeb / C4 的 held-out set 上跑 PPL，直接排名。

### 6.3 Held-out set 必须保密

如果 miner 知道 validator 用哪份测试数据 → 直接在那份数据上过拟合 → 刷分。  
所以 SN9 必须**持续更新 held-out set**，这是 validator 端的核心工程。

### 6.4 PPL 低 = 模型好吗？陷阱警告

PPL 只衡量"下一词预测准确度"，**不衡量**：
- 推理能力（多步逻辑）
- 指令遵循
- 常识 / 事实准确度
- 代码 / 数学 benchmark 分数

一个 PPL 极低但只在 FineWeb 上过拟合的模型，在真实任务中可能很烂。这是 SN9 评分机制的先天缺陷。

## 7. 猫鼠军备竞赛（SN9 最精彩的部分）

> SN9 三年最有戏剧性的剧情——**miner 作弊 vs validator 反作弊**的持续对抗。

```
Round 1: Miner 上传 Llama-2 权重
         Validator: hash 对比 → 检出 → 失败 ❌

Round 2: Miner 微调 Llama-2（hash 变了）
         Validator: 模型指纹（内部激活模式）检测 → 失败 ❌

Round 3: Miner 在 FineWeb / C4 上疯狂过拟合
         Validator: 换 held-out set + 加 benchmark → 失败 ❌

Round 4: Miner 提交超大参数模型刷分
         Validator: 设 parameter cap → 失败 ❌

Round 5: Miner 多个小模型 ensemble
         Validator: 要求单一模型架构 → 失败 ❌

Round 6: Miner 用 distillation 从 GPT-4 偷知识
         Validator: ... (还在进化)
```

**SN9 在这个过程中产出了很多副产品**：模型指纹检测算法、eval set 管理策略、参数 cap 机制——这些现在是整个去中心化训练领域的通用工具。这是 SN9 对生态最大的隐性贡献。

## 8. 矿工参与策略（如果你要挖 SN9）

| 路径 | 门槛 | 产出预期 |
|---|---|---|
| **纯竞争独立训练** | A100×8 (~$30-40K/月租) + 数据管道 + 1-3 个月连续训练 | $50K-200K 投入能排上名次 |
| **加入 IOTA 协作池** | 算力要求低（单 A100 即可） | 奖励按贡献摊薄，稳定但不暴利 |
| **狩猎漏洞** | 低算力、高技巧 | 短期暴利 → 但会被封 |

**现实**：大多数 top miner 是**专业矿场**，不是散户。个人参与 SN9 很难盈利。

## 9. 三层估值

### Layer 1: 真实收入 ❌
- 产出是开源模型，无直接收入
- **比 SN3 更惨**：SN9 训出的模型连 Covenant AI 那种商业实体都没有，纯学术开源发布

### Layer 2: Emission Yield ✅
- 市值 #11，emission 份额稳定
- Miner 和 validator 每天有实质 TAO 分成

### Layer 3: 叙事 ⚠️
- "去中心化训练"叙事因 Covenant 事件受损
- 没有 SN3 那种标志性模型产出 → 叙事锚缺失
- SN9 像是"永远的老二"

## 10. 根本困境：定位问题

> **SN9 的问题不是技术，是定位。**

```
SN3 (Templar):       协作训 70B+  → 有 Covenant-72B 这种标志性产出（虽然崩了）
SN9 (IOTA):          竞争训 7-14B → 没有标志性产出，永远"小弟"
Prime Intellect:     同路线但 32B → 规模上也超过 SN9
IOTA 改为协作:       就变成了"SN3 的低配版"
```

**SN9 迫切需要找到差异化定位**：

1. **Domain-specific 转型**：数学、代码、医疗等垂直领域，避开通用大模型竞争
2. **把 IOTA 的协作机制做得比 SN3 更好**：更高效、更抗拜占庭
3. **彻底放弃预训练，转 post-training / RLHF**：这其实是 Macrocosmos 的 SN37 路线

## 11. 风险

1. **成本极高**——持续 A100×8 以上训练，月 $10K+
2. **效率 gap**——vs 中心化训练差 10× 以上
3. **SN3 竞争**——同生态定位重叠，资源互抢
4. **商业化**——开源模型 → 收入路径不清
5. **Prime Intellect 外部威胁**——同路线非 Bittensor 项目，规模已超
6. **Macrocosmos 多子网运营**——注意力分散
7. **PPL 评分先天缺陷**——低 PPL 不等于真实任务强

## 12. 健康度指标（评估 SN9 的正确姿势）

**不要看市值，看这些**：

| 指标 | 健康标准 |
|---|---|
| Top miner 的 PPL 下降曲线 | 6 个月移动平均持续下降 |
| 活跃 miner 数 | >100 且稳定 |
| 抄袭检出率 | 越低越好（说明机制成熟） |
| IOTA 协作参与比例 | >30%（否则 IOTA 升级形同虚设） |
| Top miner 模型规模 | 能否突破 14B 上限 |

## 13. 核心观察

> [!note] SN9 和 SN3 不应被视为竞争，应被视为路线实验
> 一个生态允许两种不同机制并存是好事——让市场决定哪种路线更有未来。但长期看，如果 SN3 和 SN9 始终不合并或分化，会分裂社区和资源。

> [!tip] 评估 SN9 的关键指标
> 不是"产出了什么模型"，是"**PPL 是否持续下降**"。如果 6 个月内 top miner 的 PPL 没有有意义提升，说明生态活力不足。

> [!important] SN9 的历史贡献 > 当前估值故事
> SN9 是 Bittensor 的"训练机制实验室"——证明了很多（竞争式可行、作弊对抗出成果），也暴露了很多（规模上限、定位困境），但至今没找到让自己区别于 SN3 的独特价值。**值得学习，但当前投资性价比不如 L1 有收入的子网**。

## 14. 参考

- [GitHub: macrocosm-os/pretraining](https://github.com/macrocosm-os/pretraining)
- [taostats.io/subnets/9](https://taostats.io/subnets/9)
- [Prime Intellect INTELLECT-2 (32B)](https://www.primeintellect.ai/)
- [Nous Research DisTrO paper](https://github.com/NousResearch/DisTrO)

## 相关

- [[SN3 - Templar]] — 姊妹子网（不同路线，协作全栈）
- [[SN29 - Coldint]] — 领域特化预训练
- [[SN37 - Finetuning]] — Macrocosmos 的另一个子网（post-training 方向）
- [[dTAO]] — emission 分配机制
- [[Yuma 共识]] — 子网内部评分机制

→ [[00 - 索引|子网解剖索引]]
