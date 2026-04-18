---
title: SN56 Gradients
tags: [subnet, sn56, gradients, finetuning, rayon]
netuid: 56
subnet_name: Gradients
launch: 2024
status: active
category: model-finetuning
created: 2026-04-17
updated: 2026-04-17
market_cap_rank: 9
---

# SN56 — Gradients

> **市值 #9**。Rayon 三部曲之二——no-code 模型微调平台。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **56** |
| 名称 | Gradients |
| 类型 | AI 模型微调（SFT / DPO / LoRA） |
| 团队 | **Rayon Labs**（同 SN64 Chutes、SN19 Nineteen） |
| α 市值 | **~102,600 TAO (~$25.3M)** |
| α 价格 | ~0.0238 TAO |
| GitHub | [rayonlabs/gradients](https://github.com/rayonlabs/gradients) |

一句话定位：**"去中心化版 Together fine-tuning / HuggingFace AutoTrain"**。

## 2. 前置 Context

### 2.1 领域背景：微调市场

- **微调 vs 预训练**：预训练几百万美金、需要通用数据；微调几百到几万美金、用企业自有数据定制行为
- **企业需求巨大**：任何垂直 AI 产品（客服 bot、法律助理、医疗 QA）都要微调基础模型
- **自助微调服务兴起**：Together/OpenAI/Bedrock 都提供 "上传数据一键微调"
- **LoRA 普及**：参数高效微调让"微调 70B 模型"只需要 10-100GB 显存（不是 280GB）

### 2.2 核心概念扫盲

| 概念 | 一句话解释 | 与 Gradients 关系 |
|---|---|---|
| **SFT (Supervised Fine-Tuning)** | 给定 (input, output) 对，模仿学习 | 最基础微调 |
| **DPO (Direct Preference Optimization)** | 用偏好对微调——RLHF 的简化版 | alignment 场景 |
| **LoRA / QLoRA** | 只训少量低秩矩阵——省 10× 显存 | Gradients 必备 |
| **Base vs Instruct model** | 纯预训练 vs 已 instruct 对齐 | 微调起点选择 |
| **Held-out eval** | 未参与训练的测试集 | Validator 评分依据 |
| **Catastrophic forgetting** | 微调导致忘掉通用能力 | 微调质量的关键指标 |

### 2.3 Bittensor 机制前置

- Rayon 三部曲共享团队 → **交叉引流**（Chutes 用户想微调自然来 Gradients）
- 微调任务**带 ground truth**（held-out set loss）→ 评分相对客观
- 但**数据隐私是硬伤**——用户要把训练数据交给 miner

## 3. 中心化竞品 / Alternatives

### 3.1 中心化竞品（自助微调服务）

| 玩家 | 定价（Llama-70B LoRA 参考） | 特色 |
|---|---|---|
| **Together AI Fine-tuning** | ~$0.0004 / token trained | 开源模型首选 |
| **Fireworks AI Fine-tuning** | 类似 Together | 低延迟部署 |
| **OpenAI Fine-tuning API** | GPT-4o-mini: $3 / 1M tokens | 闭源模型微调 |
| **AWS Bedrock** | 企业合规 + 云内微调 | 企业首选 |
| **Google Vertex AI** | 同上 | 企业 |
| **Azure OpenAI Fine-tuning** | 同上 | 企业 |
| **HuggingFace AutoTrain** | 从 $0.1/小时起 | DIY 社区路线 |
| **Modal / Replicate** | serverless GPU 自跑 | 开发者路线 |

### 3.2 去中心化 Alternatives

| 项目 | 机制 | vs Gradients |
|---|---|---|
| **SN120 Affine** (Bittensor 内) | RL 训练，非 SFT | 同"训练"但不同范式 |
| **SN29 Coldint** (Bittensor 内) | 领域特化预训练 | 偏预训练 |
| **Prime Intellect** | 去中心化训练，含 fine-tune | 最直接对标 |
| **(非 Bittensor) 暂无强竞品** | — | — |

### 3.3 对比维度

| | Gradients | Together Fine-tune | OpenAI FT API | HuggingFace |
|---|---|---|---|---|
| 模型丰富度 | 开源全支持 | 主流开源 | 仅 GPT | 全部开源 |
| 定价 | 由矿工竞价 | $0.0004/token | $3/1M tokens | GPU hour |
| 数据隐私 | ⚠️ 上传到 miner | ✅ SOC2 | ✅ | 自托管 ✅ |
| 商用合规 | ⚠️ | ✅ | ✅ | ⚠️ |
| UX | CLI + API | Web + API | Web + API | HF Hub |
| 代币激励 | ✅ α_56 | ❌ | ❌ | ❌ |

### 3.4 为什么有机会 / 可能输

**机会**：
1. **定价优势**——矿工补贴硬件，比 Together 低 30-50%
2. **与 Chutes 打通**——微调完成直接部署到 Chutes 做推理，端到端体验
3. **开源粉丝**——偏好 crypto-native 的开发者自然倾向 Gradients

**可能输**：
1. **数据隐私致命**——企业不会把训练数据（尤其客户数据）交给去中心化网络
2. **UX 差**——Together/OpenAI 的 Web UI + 托管 eval 对非技术用户友好太多
3. **Together 价格战**——规模化后 Together 边际成本已极低，可能直接打到 Gradients 不赚钱
4. **合规鸿沟**——企业微调 = 需要 SOC2/HIPAA 审计，去中心化做不到

## 4. 任务定义

```
用户: 上传数据集 + 选基础模型 + 微调参数
       │
       ▼
Validators: 分配任务给 miner
       │
       ▼
Miners: GPU 执行微调训练 → 返回权重
       │
       ▼
Validators: held-out 测试集上评估
       │
       ▼
用户拿到微调好的模型
```

## 5. 评分机制

```
Validator 评分:
1. 接收微调任务（数据集 + 基础模型 + config）
2. Miner 执行训练，提交微调后权重
3. Validator 在 held-out set 上评估:
   - Loss / Perplexity
   - Task-specific metrics (accuracy / F1 / ROUGE)
   - 训练效率（耗时 / 成本）
   - 无 catastrophic forgetting（general benchmark 降幅）
4. 多 validator 交叉验证
```

**评分客观性**：高（有 held-out eval），但 "哪个模型算更好" 有一定多维权衡。

## 6. Rayon 三部曲定位

```
Gradients (SN56): 训练阶段 — 模型微调
Chutes (SN64):    服务阶段 — 模型推理
Nineteen (SN19):  优化阶段 — 低延迟推理

合计 ~$135M 市值 → Rayon 是 Bittensor 生态的"AWS"
```

## 7. 矿工博弈

| 作弊方式 | 反制 |
|----------|------|
| 用原始模型冒充微调结果 | held-out set 必然表现差 |
| 训练量严重不足 | loss / 收敛检测 |
| 窃取他人模型 | 权重 hash 去重 |
| 训练数据泄露 | 暂无强机制（信任 miner） |

## 8. 三层估值

### Layer 1: 真实收入 ⚠️→✅
- 微调是明确付费服务（企业定制）
- 与 Chutes 共享用户池 → 交叉销售潜力
- 但 ARR 数据未公开

### Layer 2: Emission Yield ✅

### Layer 3: 叙事 ✅
- "去中心化 AI 训练基础设施"

## 9. 风险

1. **Rayon 中心化风险**——与 SN64/SN19 共享团队
2. **数据隐私是致命伤**——企业市场难开拓
3. **竞品成熟**——Together/HF AutoTrain 已有完善方案
4. **质量把控**——微调结果评估有多维权衡，不如推理客观
5. **SaaS 降价压力**——Together 规模效应下定价可能持续下降

## 10. 核心观察

> [!tip] Gradients 的最佳市场是"creator + prosumer"
> 企业走不通（数据隐私），但 AI native 开发者、开源社区、独立咨询师愿意用——定价低、灵活。Rayon 应定位"AWS for the rest of us"而不是和 Together 正面打。

> [!warning] 数据隐私是战略红线
> 如果 Gradients 能解决 TEE 微调或同态加密微调，市场一下子打开。否则就卡在"便宜但不敢给"的尴尬位置。

## 11. 参考

- [GitHub: rayonlabs/gradients](https://github.com/rayonlabs/gradients)
- [taostats.io/subnets/56](https://taostats.io/subnets/56)

## 相关

- [[SN64 - Chutes]] — 推理层（下游）
- [[SN19 - Nineteen]] — 同团队
- [[SN120 - Affine]] — 另一"训练"子网（RL）

→ [[00 - 索引|子网解剖索引]]
