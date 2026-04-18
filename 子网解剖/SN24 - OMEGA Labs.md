---
title: SN24 OMEGA Labs
tags: [subnet, sn24, omega, multimodal, dataset, agi]
netuid: 24
subnet_name: OMEGA Labs
launch: 2024
status: active
category: multimodal-dataset
created: 2026-04-17
updated: 2026-04-17
market_cap_rank: 16
---

# SN24 — OMEGA Labs

> **市值 #16**。构建世界最大的去中心化多模态数据集——朝 any-to-any AGI 迈进。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **24** |
| 名称 | OMEGA Labs |
| 类型 | 多模态数据集 + any-to-any 基础模型 |
| 团队 | **OMEGA Labs** |
| α 市值 | **~59,300 TAO (~$14.6M)** |
| α 价格 | ~0.0135 TAO |
| GitHub | [omegalabsinc/omegalabs-bittensor-subnet](https://github.com/omegalabsinc/omegalabs-bittensor-subnet) |

一句话定位：**"去中心化版 LAION / Scale AI"——矿工供给多模态训练数据**。

## 2. 前置 Context

### 2.1 领域背景：多模态数据经济

- **数据是 AI 新石油**：Scale AI 以 $14B 估值证明——标注数据市场巨大
- **多模态是下一代基座**：GPT-4o/Gemini 1.5/Claude 4 都是原生多模态；下一代 any-to-any（文/图/音/视/3D 互转）
- **LAION 的教训**：LAION-5B (58亿图文对) 开源推动 SD/MidJourney，但 2023 被发现含 CSAM → 下架 → 合规风险巨大
- **数据版权战**：纽约时报诉 OpenAI、Getty 诉 Stability，版权合规是新门槛

### 2.2 核心概念扫盲

| 概念 | 一句话解释 | 与 OMEGA 关系 |
|---|---|---|
| **Modality** | 模态——text/image/audio/video/3D 等 | OMEGA 目标覆盖全部 |
| **Cross-modal pair** | 跨模态对（如 text↔image） | 训练对比学习的基础 |
| **CLIP score** | 跨模态对齐的标准指标 | Validator 评分工具 |
| **Deduplication** | 数据集去重 | 质量核心 |
| **DCLIP / MetaCLIP** | 大规模训练出来的多模态 embedding 模型 | 筛选/评估用 |
| **Safety filter (NSFW / CSAM)** | 内容安全过滤 | 合规必需 |
| **License / Fair Use** | 数据集使用权 | 法律底线 |

### 2.3 Bittensor 机制前置

- 数据评估 **部分客观 + 部分主观**（多模态一致性可量化，但"高质量"主观）
- 数据版权风险由**谁承担**？subnet owner？miner？用户？—— 法律灰色地带

## 3. 中心化竞品 / Alternatives

### 3.1 中心化竞品（数据提供 / 标注）

| 玩家 | 定位 |
|---|---|
| **Scale AI** | 头部标注公司，$14B 估值（Meta $14.3B 投资后） |
| **Surge AI** | Scale 的主要竞争对手，RLHF 标注强 |
| **Invisible Technologies** | AI + 人工数据服务 |
| **Labelbox** | 标注平台 |
| **Appen** | 老牌众包标注 |
| **Toloka** | 众包数据标注（俄系） |
| **iMerit / Cloudfactory** | 众包数据服务 |

### 3.2 公开数据集 / 开源替代

| 项目 | 定位 |
|---|---|
| **LAION** | 5B 图文对（已下架部分） |
| **Common Crawl** | 通用网页数据 |
| **WebDataset / DataComp** | 数据质量研究 |
| **OpenImages** | Google 图像数据集 |
| **HowTo100M / Ego4D / Kinetics** | 视频数据集 |
| **Pile / RedPajama / FineWeb** | 文本 pre-training 数据集 |
| **HuggingFace Datasets** | 数据集平台 |

### 3.3 去中心化 Alternatives

| 项目 | vs OMEGA |
|---|---|
| **Ocean Protocol** | 通用数据市场 | 基础设施层 |
| **SN13 Data Universe (Bittensor)** | X/Reddit 数据爬取 | 单模态为主 |
| **Grass Network** | 去中心化住宅 IP 爬虫 | 数据采集层 |
| **Nuklai / Streamr** | 数据 DAO / 流数据 | 偏实时 |

### 3.4 对比维度

| | OMEGA | Scale AI | LAION | HF Datasets |
|---|---|---|---|---|
| 规模目标 | 万亿对 | 项目级 | 5B+ | 聚合平台 |
| 多模态 | ✅ 全模态 | ✅ | 仅图文 | 依项目 |
| 质量控制 | 分散 validator | 企业工艺 | 大规模爬+过滤 | 上传方自负 |
| 版权合规 | ⚠️ 弱 | ✅ | ❌（出事） | 依项目 |
| 客户 | 未公开 | 大厂 + Meta 股权 | 开源社区 | 开源 |

### 3.5 为什么有机会 / 可能输

**机会**：
1. **长尾供给**——Scale AI 雇不起全球家庭主妇做标注，代币激励可以
2. **多模态全覆盖**——大部分开源数据集只做一两模态
3. **如果标注数据能卖给 AI 公司**——有 L1 真实收入路径

**可能输**：
1. **版权雷区**——一个 LAION-style 事件整个子网被下架
2. **Scale AI 质量壁垒**——企业级标注质量，OMEGA 难复制
3. **出口窄**——数据集变现路径远不如 API 直接
4. **大厂自给自足**——Meta 投 Scale 后自产自用，买外部数据意愿降低

## 4. 任务定义

```
Miners: 采集多模态数据对 (text↔image, video↔audio 等)
       │
       ▼
Validators: 验证:
  - 模态间一致性 (CLIP 等)
  - 数据质量 (分辨率、噪声)
  - 去重 (vs 已有数据集)
  - 版权合规
```

## 5. 评分机制

```
Validator 评分:
1. Miner 提交 (modality_A, modality_B, metadata) 对
2. 评估:
   - CLIP / MetaCLIP similarity (对齐度)
   - 数据质量 (分辨率/清晰度/噪声)
   - 去重 (hash + near-dup detection)
   - 安全过滤 (NSFW/CSAM)
   - 版权元数据 (source, license)
3. 综合分
```

**评分客观性**：中。CLIP 分数客观，但"质量"和"版权合规"判断主观。

## 6. 矿工博弈

| 作弊方式 | 反制 |
|----------|------|
| 爬已有公开数据集冒充原创 | 去重 + 指纹检测 |
| 合成低质量伪对 | CLIP 验证 + 人工抽查 |
| 提交未授权版权内容 | 元数据 + DMCA 流程 |
| CLIP-gaming（优化分数但无真实信息） | 多 judge 模型集成 |

## 7. 三层估值

### Layer 1: 真实收入 ⚠️
- 多模态数据有明确买家，但变现路径不如 API 服务直接
- 付费客户未公开

### Layer 2: Emission Yield ✅
### Layer 3: 叙事 ✅
- "多模态 AGI 数据"

## 8. 风险

1. **版权雷区**——LAION 事件再现可能毁子网
2. **质量控制**——多模态一致性验证比单模态难
3. **竞品**——LAION、CommonCrawl、Scale AI 各占一端
4. **商业化**——数据集售卖 vs 开源博弈
5. **大厂自给**——Meta 投 Scale 后外部数据需求降

## 9. 核心观察

> [!warning] 版权合规是 OMEGA 的最大单一风险
> 如果矿工提交未授权内容（尤其儿童图像、名人照片、版权作品），整个子网面临法律责任。需要强力的 takedown 机制和元数据审计。

> [!tip] OMEGA 的最好结局是"被大厂采购"
> 如果能达到 Scale AI 级数据质量 + 比 Scale 低 50% 价格，Meta/Google/Anthropic 会考虑"向 OMEGA miner 众包专项任务"。这需要质量 QA 机制达到企业级。

## 10. 参考

- [GitHub: omegalabsinc/omegalabs-bittensor-subnet](https://github.com/omegalabsinc/omegalabs-bittensor-subnet)
- [taostats.io/subnets/24](https://taostats.io/subnets/24)

## 相关

- [[SN5 - OpenKaito]] — 另一数据类子网

→ [[00 - 索引|子网解剖索引]]
