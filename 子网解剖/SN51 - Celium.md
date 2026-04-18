---
title: SN51 Celium
tags: [subnet, sn51, celium, lium, gpu, compute, marketplace]
netuid: 51
subnet_name: Celium (lium)
launch: 2024
status: active
category: gpu-rental
created: 2026-04-17
updated: 2026-04-17
market_cap_rank: 4
---

# SN51 — Celium (lium)

> **市值 #4**。GPU **裸算力**租赁市场——和 Chutes 的"推理即服务"不同，Celium 提供 IaaS 级别的 SSH 访问。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **51** |
| 名称 | Celium（原 lium / Datura Compute） |
| 类型 | 去中心化 GPU 租赁市场（IaaS） |
| 团队 | **Datura AI**（lium.io） |
| α 市值 | **~186,500 TAO (~$46M)** |
| α 价格 | ~0.0502 TAO |
| GitHub | [Datura-ai/compute-subnet](https://github.com/Datura-ai/compute-subnet) |
| 官网 | [lium.io](https://lium.io) |

一句话定位：**"去中心化版 RunPod / Vast.ai"——按小时租 GPU，SSH 进去想干嘛干嘛**。

## 2. 前置 Context

### 2.1 领域背景：IaaS GPU 市场

- **Serverless 吃不下所有场景**：长训练任务、微调、自定义 CUDA、研究实验——用户要完全控制环境
- **传统云 GPU 贵且紧张**：AWS p5.48xlarge (8×H100) ~$98/hour；GCP、Azure 类似；关键是**经常买不到**
- **Vast.ai / RunPod 已验证二手市场**：消费级 4090/3090 以 $0.3-0.5/hour 出租，比云厂商便宜 5-10 倍
- **DePIN (Decentralized Physical Infrastructure)** 是 2024-2026 加密最热叙事之一

### 2.2 核心概念扫盲

| 概念 | 一句话解释 | 与 Celium 关系 |
|---|---|---|
| **IaaS vs PaaS vs SaaS** | 基础设施/平台/软件三层 | Celium=IaaS, Chutes=PaaS-ish, 最终 app=SaaS |
| **NVLink / PCIe bandwidth** | GPU 间带宽——多卡训练性能瓶颈 | 消费级 GPU 无 NVLink，多卡效率差 |
| **vRAM / VRAM** | GPU 显存——决定能跑多大模型 | 70B 模型 fp16 需要 ~140GB → 至少 2×A100/H100 |
| **FLOPS / TFLOPS** | 每秒浮点运算数——算力指标 | A100 fp16 ≈ 312 TFLOPS, H100 ≈ 1000 |
| **Spot vs On-demand** | 云术语：可抢占实例 vs 保证实例 | Celium 天然是 spot-like（miner 随时掉线） |

### 2.3 Bittensor 机制前置

- Celium 的挑战：**质量高度不均** → validator 要做大量硬件指纹验证
- 与 SN64 Chutes 争夺同一批 miner（都需要 GPU 供给）——有内部拉锯

## 3. 中心化竞品 / Alternatives

### 3.1 中心化竞品（GPU 裸租赁）

| 玩家 | 定价（A100 80GB 参考） | 规模 |
|---|---|---|
| **AWS p4d/p5** | ~$3.06/h (on-demand A100) | 云巨头，企业首选 |
| **GCP A2/A3** | ~$3.67/h | 和 AWS 差不多 |
| **Azure ND series** | ~$3.40/h | 和 AWS 差不多 |
| **CoreWeave** | ~$2.39/h (H100: $4.25) | 专注 AI 的云，IPO 后估值 $60B+ |
| **Lambda Labs** | ~$1.29/h | AI-first 云，研究者友好 |
| **Vast.ai** | ~$0.80/h (A100) | 二手市场领导者 |
| **RunPod** | ~$1.89/h (A100) | 混合（数据中心 + 社区） |
| **TensorDock** | ~$0.70/h | 长尾社区市场 |

**Celium 定价**：比 AWS/GCP 低 50-70%，比 Vast.ai 略低或持平，但带代币激励。

### 3.2 去中心化 Alternatives

| 项目 | 机制 | vs Celium |
|---|---|---|
| **io.net** | Solana 上 GPU 聚合（声称 300K+ GPUs） | 最大竞品，规模更大但质量混乱 |
| **Akash Network** | Cosmos 通用计算（非 AI 专精） | 更老更通用 |
| **Render Network** | 渲染为主，扩展到 AI | 渲染生态强，AI 训练栈弱 |
| **Aethir** | 面向游戏/AI 的 GPU DePIN | 偏推理/游戏 |
| **Spheron** | 专 AI 的 GPU DePIN | 较新，规模小 |
| **Prime Intellect** | 训练任务为主的 GPU 市场 | 定位偏训练 |

### 3.3 对比维度

| | Celium | RunPod | Vast.ai | io.net | AWS |
|---|---|---|---|---|---|
| 定价 (A100/h) | ~$0.8-1.5 | ~$1.89 | ~$0.80 | ~$0.70-1.5 | ~$3.06 |
| GPU 供给 | 数百 | ~万级 | ~万级 | 声称 30 万+ | 无限但贵 |
| 质量稳定性 | ⚠️ | ✅ | ⚠️ | ❌ | ✅✅ |
| 企业 SLA | ❌ | ⚠️ | ❌ | ❌ | ✅ |
| 代币激励 | ✅ α_51 | ❌ | ❌ | ✅ IO | ❌ |
| 签约便利度 | 加密钱包 | 信用卡 | 信用卡 | 加密钱包 | 企业流程 |

### 3.4 为什么有机会 / 可能输

**机会**：
1. **代币激励引入长尾供给**——家庭矿工拿 α 补贴硬件
2. **DePIN 叙事**——AI + crypto 两大热点交汇
3. **vs io.net 的差异化**——Bittensor 生态粘性（顺带接 SN64/SN56 客户）

**可能输**：
1. **io.net 规模压制**——300K+ GPU 声称 vs Celium 数百，量级差距
2. **Vast.ai 早跑多年**——二手 GPU 市场的先发优势
3. **质量问题**——家庭宽带跑数据中心级租赁，latency/bandwidth/可靠性都差
4. **企业不敢用**——无 SLA、无发票、无合规，2B 市场难进

## 4. 任务定义

```
Chutes (SN64): "我要跑 Llama-70B 推理" → 结果（PaaS）
Celium (SN51): "我要租 2 块 A100 跑 4 小时" → SSH 访问（IaaS）
```

类比：
- Chutes ≈ AWS Lambda / SageMaker（Serverless）
- Celium ≈ AWS EC2 GPU 实例（IaaS）

## 5. 评分机制

```
Validator 评分:
1. Miner 注册 GPU 规格（型号、显存、数量、带宽）
2. Validator 定期发送 benchmark:
   - 矩阵运算 (TFLOPS 实测)
   - 显存带宽测试
   - NVLink/PCIe 测试
   - 延迟 ping
3. 评分 = f(算力实测, 可用性, 价格竞争力, 真实租用量)
4. 有用户租用 → 额外加分
```

### 防作弊

- **硬件指纹**：GPU 型号 + driver + 显存容量综合验证
- **实时 benchmark**：validator 主动测试，不是 miner 自报
- **租用量证明**：有真实用户租用的 miner 获得额外权重

## 6. 矿工博弈

| 作弊方式 | 反制 |
|----------|------|
| 虚报 GPU 规格（3090 假装 A100） | 实时 benchmark 会暴露 |
| 超卖（同一 GPU 租给多人） | 并发检测 + 用户投诉 |
| 服务中断 | uptime SLA 惩罚 |
| 共享同一物理卡给多个 UID | 硬件指纹去重 |

## 7. 三层估值

### Layer 1: 真实收入 ✅
- 有真实租用需求（AI 训练、微调、研究）
- 定价比中心化云低 50-70%
- 但**订单量和付费用户数据不透明**（远不如 Chutes 公开）

### Layer 2: Emission Yield ✅
- 市值 #4，emission 可观

### Layer 3: 叙事 ✅
- DePIN + "去中心化 GPU" 双热点
- 对齐 io.net / Render 的叙事热度

## 8. 风险

1. **与 Chutes 同生态竞争**——用户是要裸 GPU 还是推理服务？长期趋势偏 serverless
2. **质量瓶颈**——家庭宽带无法提供数据中心级体验
3. **io.net/Vast.ai 规模碾压**——DePIN 赛道有赢家通吃倾向
4. **硬件周期风险**——Blackwell/H100 折旧加速，老卡矿工经济变差
5. **GPU 供给过剩**——若 AI 训练需求增速放缓，整个 GPU 市场会价格崩塌

## 9. 核心观察

> [!note] IaaS vs Serverless：Celium 与 Chutes 互补
> 长期看，serverless（Chutes）对主流用户更友好；但 IaaS（Celium）对定制训练、研究、长任务更合适。二者共存，不是零和。真正的威胁来自 Celium 外部——io.net 和 Vast.ai。

> [!tip] DePIN 赛道的评估要点
> 看 DePIN 子网，关键数字不是 "多少 miner" 而是 "**实际被租用的小时数**" 和 "**回头客比例**"。没有这两个数据，其他都是虚的。

## 10. 参考

- [GitHub: Datura-ai/compute-subnet](https://github.com/Datura-ai/compute-subnet)
- [lium.io](https://lium.io)
- [taostats.io/subnets/51](https://taostats.io/subnets/51)

## 相关

- [[SN64 - Chutes]] — Serverless 推理（互补）
- [[SN19 - Nineteen]] — 低延迟推理（不同层）
- [[SN75 - Hippius]] — 同类 DePIN（存储）

→ [[00 - 索引|子网解剖索引]]
