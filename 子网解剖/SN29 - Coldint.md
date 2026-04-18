---
title: SN29 Coldint
tags: [subnet, sn29, coldint, pretraining, niche]
netuid: 29
subnet_name: Coldint
launch: 2024
status: active
category: niche-pretraining
created: 2026-04-17
updated: 2026-04-17
market_cap_rank: 18
---

# SN29 — Coldint

> **市值 #18**。Collaborative Distributed Incentivized Training——面向领域特化模型。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **29** |
| 名称 | Coldint |
| 类型 | 领域特化模型预训练（医疗、法律、特定语言等） |
| 团队 | **Coldint 团队** |
| α 市值 | **~56,800 TAO (~$14M)** |
| α 价格 | ~0.0133 TAO |
| GitHub | [coldint](https://github.com/coldint) |

一句话定位：**"垂直 LLM 版 SN9"——不训通用大模型，训专科模型**。

## 2. 前置 Context

### 2.1 领域背景：领域特化 LLM

- **通用大模型不够专业**：GPT-5 能回答所有问题但专家级任务仍需特化（诊断、法律 brief、科研）
- **特化模型已验证有市场**：Med-PaLM（Google 医疗）、BloombergGPT（金融）、SaulLM（法律）
- **中小模型 + 领域数据 > 大模型零样本**：领域专家模型可以小（7-13B）但效果媲美大模型
- **数据壁垒更高**：医疗/法律数据有隐私和版权限制，难获取

### 2.2 核心概念扫盲

| 概念 | 一句话解释 | 与 Coldint 关系 |
|---|---|---|
| **Domain pre-training** | 在特定领域数据上继续预训练 | 核心任务 |
| **Continued pre-training (CPT)** | 在已有基模型上再训，非从零 | Miner 常用做法 |
| **Domain benchmark** | 领域特定测试（MedQA、LegalBench 等） | Validator 评分 |
| **Catastrophic forgetting** | 领域训练导致忘通用能力 | 质量指标 |
| **Mixture of experts (MoE)** | 多个专家分工 | 可能架构方向 |
| **Data scarcity / privacy** | 领域数据少且敏感 | 市场机会也是挑战 |

### 2.3 Bittensor 机制前置

- 与 SN3/SN9 的**细分化尝试**——把"预训练"定位切得更细
- 需要 owner 明确选定"哪个领域" + "该领域 benchmark" → 依赖 subnet owner 的领域 judgement

## 3. 中心化竞品 / Alternatives

### 3.1 中心化竞品（领域特化 LLM）

| 玩家 | 领域 | 规模 |
|---|---|---|
| **Google Med-PaLM 2** | 医疗 | USMLE 超过人类专家 |
| **Bloomberg GPT** | 金融 | 50B 金融 token 训练 |
| **SaulLM (Equall)** | 法律 | 开源 |
| **PaperQA / Elicit** | 科研/paper | 垂直工具 |
| **Harvey (YC)** | 法律 (Allen & Overy 客户) | 独角兽 |
| **Hippocratic AI** | 医疗聊天 | $2B+ 估值 |
| **K Health / Infermedica** | 医疗 AI | 已商业化 |
| **Athennian / Kira** | 法律合同 AI | 企业 |

### 3.2 研究侧 / 开源领域模型

| 项目 | 领域 |
|---|---|
| **MedLlama / ClinicalBERT** | 医疗 |
| **LegalBERT / CaseLaw LLM** | 法律 |
| **PubMedBERT / BioGPT** | 生物医学 |
| **FinGPT / Cornucopia** | 金融 |
| **CodeLlama / StarCoder** | 代码（已通用化） |

### 3.3 去中心化 Alternatives

| 项目 | vs Coldint |
|---|---|
| **SN9 IOTA / SN3 Templar** | 通用预训练 | Coldint 的"上游" |
| **Prime Intellect** | 通用训练市场 | 无特定领域 |
| **无直接"去中心化垂直 LLM"项目** | Coldint 这个 niche 独家 |

### 3.4 对比维度

| | Coldint | Med-PaLM 2 | BloombergGPT | SaulLM |
|---|---|---|---|---|
| 模型规模 | 中小 | 540B (PaLM 2) | 50B | 7-13B |
| 数据 | 公开 | Google 内部 + 医疗 | Bloomberg 私有 | 公开 |
| 评估 | 领域 benchmark | 医疗考试 | 金融 benchmark | LegalBench |
| 商业化 | 未明 | 内部 + 合作 | Bloomberg 终端 | 开源 + 咨询 |
| 数据访问 | ⚠️ 公开数据 | ✅ 独家 | ✅ 独家 | ⚠️ 公开 |

### 3.5 为什么有机会 / 可能输

**机会**：
1. **长尾领域**——大厂看不上的小语种、小专业有机会（如"菲律宾医疗 LLM"、"以色列塔木德研究 AI"）
2. **开源 + 社区训练**——某些领域专家有意愿贡献数据和评估
3. **Bittensor 生态整合**——特化模型可直接在 SN64 部署

**可能输**：
1. **数据壁垒**——医疗/法律真正有价值的数据在私有机构手里，Coldint 拿不到
2. **大厂降维**——GPT-5/Claude 4 在领域任务上已经很强，zero-shot 够用
3. **和 SN9/SN3 生态分裂**——同为"去中心化预训练"，分散社区注意力
4. **评估困难**——不同领域需要不同 benchmark，validator 难统一标准

## 4. 任务定义

```
Owner: 定义特化领域 + 训练数据 + 评估标准
       │
       ▼
Miners: 训练领域特化模型 → 提交权重
       │
       ▼
Validators: 在领域 benchmark 上评估 perplexity + 任务表现
```

## 5. 评分机制

```
类似 SN9:
1. Miner 提交模型权重
2. Validator 评估:
   - 领域 perplexity
   - 领域特定 benchmark 分数
3. 防抄袭: fingerprint 检测
```

## 6. 矿工博弈

| 作弊方式 | 反制 |
|----------|------|
| 上传通用 Llama 伪装特化 | 领域 benchmark 必然差 |
| 过拟合已公开测试 | held-out set + 持续更新 |
| 抄已公开的领域模型 | hash/fingerprint 检测 |

## 7. 三层估值

### Layer 1: 真实收入 ⚠️
- 领域特化模型有买家（企业），但市场碎片化
- 付费客户未公开

### Layer 2: Emission Yield ✅
### Layer 3: 叙事 ⚠️
- "小众模型"比通用大模型叙事弱

## 8. 风险

1. **与 SN9/SN3 重叠**——定位差异化需持续维护
2. **领域数据获取**——隐私/许可限制
3. **市场碎片化**——每个领域独立，难规模化
4. **大厂 zero-shot 能力强**——通用模型已经够好
5. **subnet owner 选领域的眼光**——选错领域整个子网失焦

## 9. 核心观察

> [!tip] Coldint 的最佳赛道可能是"合规性强的领域"
> GPT-5 在医疗/法律上被**合规限制**不能直接用（HIPAA、法律意见）。本地部署的特化模型反而有市场。Coldint 如果定位"合规场景下的领域 LLM"，比直接和通用模型拼能力更现实。

## 10. 参考

- [GitHub: coldint](https://github.com/coldint)
- [taostats.io/subnets/29](https://taostats.io/subnets/29)

## 相关

- [[SN9 - IOTA]] / [[SN3 - Templar]] — 通用预训练

→ [[00 - 索引|子网解剖索引]]
