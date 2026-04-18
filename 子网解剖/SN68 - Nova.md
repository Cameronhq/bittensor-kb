---
title: SN68 Nova
tags: [subnet, sn68, nova, metanova, drug-discovery, biotech]
netuid: 68
subnet_name: Nova (Metanova)
launch: 2025
status: active
category: drug-discovery
created: 2026-04-17
updated: 2026-04-17
market_cap_rank: 13
---

# SN68 — Nova (Metanova)

> **市值 #13**。AI + 药物发现——Bittensor 最"硬核"的垂直子网之一。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **68** |
| 名称 | Nova (Metanova) |
| 类型 | AI 驱动药物发现（分子生成 + 对接） |
| 团队 | **Metanova Labs** |
| α 市值 | **~67,800 TAO (~$16.7M)** |
| α 价格 | ~0.0163 TAO |
| GitHub | [metanova-labs/nova](https://github.com/metanova-labs/nova) |

一句话定位：**"去中心化的 Recursion/Exscientia 竞技场"——AI 生成新分子，在计算化学评分下赛跑**。

## 2. 前置 Context

### 2.1 领域背景：AI 药物发现

- **传统药物发现极慢极贵**：一款新药平均 **10-15 年、$2-3B**，成功率 <10%
- **AI 药物发现是万亿美元市场**：AlphaFold2 (2020) 改变游戏规则；Insitro、Recursion、Exscientia 都是独角兽
- **In silico → in vitro → in vivo → clinical**：AI 只能做第一步（计算机内），后面每一步都需要真实实验
- **数据稀缺**：高质量的蛋白-分子结合数据是壁垒（很多在大药厂内部）

### 2.2 核心概念扫盲

| 概念 | 一句话解释 | 与 Nova 关系 |
|---|---|---|
| **Target protein (靶点)** | 致病的蛋白——药物要"堵住"它 | Owner 定义靶点 |
| **Ligand / 分子候选** | 可能结合靶点的化合物 | Miner 生成的对象 |
| **Docking score** | 分子对接的"契合度"分数（越低越好） | 评分主指标 |
| **ADMET** | 吸收/分布/代谢/排泄/毒性 | 药物 drug-likeness 指标 |
| **SA score (Synthetic Accessibility)** | 这分子能不能被合成出来 | 评分辅助 |
| **Novelty / Tanimoto distance** | 与已知分子的相似度 | 防止"抄已有药" |
| **AutoDock / Vina** | 开源对接软件 | Validator 实际工具 |
| **ChEMBL / PubChem** | 分子数据库 | 新颖性参考 |
| **GNN / Diffusion on molecules** | 分子的图神经网络 / 扩散模型 | Miner 用的技术栈 |

### 2.3 Bittensor 机制前置

- 评分**完全计算确定**（docking 给定分子 + 靶点 = 唯一 score） → Yuma 稳
- 但**计算开销大**——validator 跑 docking 可能分钟级
- 商业化路径极长（药物从发现到上市 10+ 年）→ α 估值主要靠叙事

## 3. 中心化竞品 / Alternatives

### 3.1 中心化竞品（AI 药物发现公司）

| 玩家 | 定位 | 估值/规模 |
|---|---|---|
| **Recursion Pharmaceuticals** | AI-first Phenomics 平台 | 上市 $RXRX，数十亿美元 |
| **Exscientia** | AI 分子设计 | 已被 Recursion 合并 |
| **Insitro** | ML + 实验生物学 | $3B+ 估值，a16z 参投 |
| **Absci** | Generative Antibody Design | 上市 |
| **Schrödinger** | 物理模拟 + AI（老牌） | 上市，$4B+ |
| **Atomwise** | AI 小分子对接平台 | 未上市 |
| **Isomorphic Labs** | AlphaFold 商业化（Google DeepMind） | 战略合作大药厂 |
| **Xaira Therapeutics** | 新兴（Foresite 支持） | $1B 融资 |

### 3.2 开源 / 学术工具链

| 工具 | 用途 |
|---|---|
| **AlphaFold 3 (DeepMind)** | 结构预测 + 相互作用 |
| **RoseTTAFold / Baker Lab** | 结构预测 |
| **Chai-1 / Chai Discovery** | 开源结构预测 |
| **DiffDock** | 扩散模型对接 |
| **RDKit** | 化学工具库 |
| **RFdiffusion** | De novo 蛋白设计 |

### 3.3 去中心化 Alternatives

| 项目 | vs Nova |
|---|---|
| **VitaDAO** | 长寿研究 DAO，资助而非直接 AI 药物 |
| **BIO Protocol** | DeSci 平台，通用 biotech 资金层 |
| **AthenaDAO** | 女性健康 DeSci |
| **无直接对标的"去中心化 AI 药物发现"项目** | Nova 在这个 niche 独家 |

### 3.4 对比维度

| | Nova | Recursion | Isomorphic | Atomwise |
|---|---|---|---|---|
| 计算规模 | 分散 miner | 云集群 | Google 级 | 云集群 |
| 数据 | 公开数据库 | 自有实验数据 | DeepMind 内部 + 合作 | 合作数据 |
| 实验验证 | ❌ | ✅ 自建湿实验室 | ✅ 合作 | ✅ 合作 |
| 商业出口 | 未明 | 自研药 pipeline | 合作 deal | 卖 lead 给药厂 |
| 代币激励 | ✅ α_68 | ❌ | ❌ | ❌ |
| IP 归属 | 不明 | 公司 | 公司 | 公司/客户 |

### 3.5 为什么有机会 / 可能输

**机会**：
1. **分子生成算力可分散**——GNN/diffusion 模型本质是计算任务，适合矿工网络
2. **社区式 HTS (高通量筛选)**——海量 miner = 海量候选分子（广度）
3. **开源分子库增值**——生成的候选分子若开源，可以成为公共财

**可能输**：
1. **计算不等于药物**——in silico 好 ≠ 进临床
2. **IP 归属未解**——生成分子谁拥有？若无答案，药厂不敢采用
3. **湿实验室缺失**——Recursion 的价值是"做出实验闭环"，Nova 只做计算部分
4. **数据不够**——没有大药厂私有数据，模型天花板低
5. **监管**——FDA/EMA 对 AI 药物发现流程有严格要求，去中心化难满足

## 4. 任务定义

```
Owner: 定义靶点蛋白 + 约束（分子量、功能基团等）
       │
       ▼
Miners: 分子生成/优化
  - GNN / diffusion model 生成候选分子
  - 满足: 结合亲和力、ADMET、合成可行性
       │
       ▼
Validators: 评估
  - 分子对接 (AutoDock / Vina)
  - ADMET 预测
  - SA score
  - 新颖性 (Tanimoto distance vs ChEMBL)
```

## 5. 评分机制

```
Validator 评分:
1. 分子对接分数 (AutoDock / Vina)
2. ADMET 性质预测
3. 合成可达性 (SA score)
4. 新颖性 (vs 已知分子数据库)
5. 综合分 = weighted(docking, ADMET, SA, novelty)
```

**评分客观性**：中高。docking 和 SA 完全确定；ADMET 预测有模型误差 → 存在少量分歧。

## 6. 矿工博弈

| 作弊方式 | 反制 |
|----------|------|
| 只在 docking score 上过拟合（生成无法合成的怪分子） | SA score 过滤 |
| 抄 ChEMBL 已知分子 | Tanimoto 新颖性检查 |
| 生成大量相似变体刷分 | 相似度聚类去重 |
| 构造 validator 模型偏好的特征（gaming 对接软件） | 多软件评估 + 盲测集 |

## 7. 三层估值

### Layer 1: 真实收入 ⚠️
- 药物发现万亿市场，但路径极长
- 商业化出口：卖 lead 分子给药厂？IP 许可？现金流还没成型

### Layer 2: Emission Yield ✅
### Layer 3: 叙事 ✅✅
- "AI + 药物"是天花板最高的叙事之一
- 适合长期叙事投资者

## 8. 风险

1. **验证鸿沟**——计算机里好分子 ≠ 真药
2. **专业壁垒**——需要药化/计算化学人才理解评分合理性
3. **数据来源**——生成模型要的训练数据多在药厂私有
4. **IP 归属**——生成分子的所有权怎么分？
5. **监管**——FDA/EMA 流程严格
6. **长周期**——发现到上市 10+ 年，代币经济难等

## 9. 核心观察

> [!tip] Nova 需要找到"in silico 闭环"里的真实价值
> 不能等药上市。短期应瞄准**卖候选分子给药厂做湿实验**——每个 hit lead 能卖 $10K-$100K。有了交易流水 L1 就站得住。

> [!warning] 最大风险是"生成了没人用"
> 如果 Nova 矿工生成了几百万分子但没有药厂买单，整个子网就是科研沙盘。VitaDAO/BIO 等 DeSci 平台也面临同样问题。

## 10. 参考

- [GitHub: metanova-labs/nova](https://github.com/metanova-labs/nova)
- [taostats.io/subnets/68](https://taostats.io/subnets/68)

## 相关

- [[SN44 - Score Vision]] — 同"垂直 AI 应用"类

→ [[00 - 索引|子网解剖索引]]
