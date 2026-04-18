---
title: SN19 Nineteen
tags: [subnet, sn19, nineteen, inference, low-latency, rayon]
netuid: 19
subnet_name: Nineteen.ai
launch: 2024
status: active
category: low-latency-inference
created: 2026-04-17
updated: 2026-04-17
market_cap_rank: 19
---

# SN19 — Nineteen.ai

> **市值 #19**。Rayon 三部曲之三——高频/低延迟推理，为 agent 和实时助手优化。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **19** |
| 名称 | Nineteen.ai |
| 类型 | 低延迟实时 AI 推理 |
| 团队 | **Rayon Labs** |
| α 市值 | **~56,500 TAO (~$13.9M)** |
| α 价格 | ~0.0139 TAO |
| GitHub | [rayonlabs/nineteen](https://github.com/rayonlabs/nineteen) |

一句话定位：**"去中心化的 Groq / Fireworks"——专攻首 token 延迟和 streaming 速度**。

## 2. 前置 Context

### 2.1 领域背景：低延迟推理

- **Agent 时代需要快反应**：agent 多步调用，每步延迟累加 → 需要 TTFT < 500ms
- **对话体验依赖首 token**：用户等 3 秒以上就会放弃，需要瞬时响应
- **Groq / Cerebras / SambaNova 崛起**：专用硬件把推理延迟压到极致
- **Batch vs streaming 权衡**：高吞吐用 batching，低延迟要放弃 batching

### 2.2 核心概念扫盲

| 概念 | 一句话解释 | 与 Nineteen 关系 |
|---|---|---|
| **TTFT (time-to-first-token)** | 请求到第一个 token 产出的时间 | 核心指标 |
| **TPS streaming** | 输出 token/秒 | 次指标 |
| **Continuous batching** | 动态合并请求提高吞吐（vLLM） | 高吞吐 trick |
| **Speculative decoding** | 用小模型预测 + 大模型验证 | 降延迟 trick |
| **Quantization (fp8/int4)** | 权重压缩降延迟 | 关键技术 |
| **LPU (Groq)** | Language Processing Unit 专用芯片 | 硬件竞品差异 |

### 2.3 Bittensor 机制前置

- 与 SN64 Chutes 争夺同一批 miner + 用户
- 团队用**定位分工**解决内部竞争——Chutes 吞吐路线、Nineteen 延迟路线

## 3. 中心化竞品 / Alternatives

### 3.1 中心化竞品（低延迟推理）

| 玩家 | 定价/延迟 | 特色 |
|---|---|---|
| **Groq** | ~$0.59/1M tokens @ Llama 70B，TTFT ~100ms | LPU 硬件王者 |
| **SambaNova Cloud** | TTFT 类 Groq | 大模型（405B）低延迟 |
| **Cerebras Inference** | 极致速度 | 晶圆级芯片 |
| **Fireworks AI** | ~$0.90/1M tokens，TTFT ~200ms | GPU + 优化栈 |
| **Together AI** | ~$0.88/1M tokens，TTFT ~300ms | 通用推理 |
| **Baseten** | 定制低延迟推理 | 企业 |
| **Modal (async)** | TTFT 偏高，开发者友好 | Python-native |
| **OpenAI streaming** | TTFT 300-800ms | 闭源 |

### 3.2 去中心化 Alternatives

| 项目 | vs Nineteen |
|---|---|
| **SN64 Chutes** (Bittensor 内) | 吞吐路线 | 同团队，分工 |
| **SN4 Targon** (Bittensor 内) | 可验证推理 | 另一层差异 |
| **io.net / Aethir** | 通用 GPU | 非延迟专精 |

### 3.3 对比维度

| | Nineteen | Groq | Fireworks | Chutes (SN64) |
|---|---|---|---|---|
| TTFT | 未公开（目标 <200ms） | ~100ms | ~200ms | ~300-500ms |
| 定价 | 低 | 低 | 中 | 低 |
| 硬件 | 消费+数据中心 GPU | 专用 LPU | GPU | 混合 GPU |
| SLA | 无 | ✅ | ✅ | 无 |
| 代币激励 | ✅ | ❌ | ❌ | ✅ |

### 3.4 为什么有机会 / 可能输

**机会**：
1. **Rayon 客户交叉**——Chutes 用户做 agent 需要低延迟 → 自然迁移到 Nineteen
2. **Speculative decoding 等优化**——矿工共享技术栈
3. **延迟敏感场景代币激励起作用**——游戏、agent 开发者愿意接受代币付费

**可能输**：
1. **Groq 硬件碾压**——LPU 的延迟是 GPU 无法企及的
2. **分布式网络固有延迟**——跨 validator 路由本身就是延迟源
3. **家用宽带不足**——消费级 GPU 的网络到用户链路不稳

## 4. 任务定义

```
Chutes: 优化吞吐量和成本（batch inference）
Nineteen: 优化首 token 延迟和流式速度（interactive）

场景对比:
  Chutes: "处理 10000 条文本分类" → 高吞吐
  Nineteen: "用户正在打字等回答" → 低延迟
```

## 5. 评分机制

```
Validator 评分:
1. 发送推理请求（强调 streaming）
2. 评分重点:
   - TTFT (最重要)
   - TPS streaming
   - 正确性
   - 可用性
3. TTFT 权重远高于吞吐
```

## 6. Rayon 三部曲全景

```
┌─────────────────────────────────────────┐
│  Gradients (SN56)  →  训练/微调         │
│  Chutes (SN64)     →  高吞吐推理        │
│  Nineteen (SN19)   →  低延迟推理        │
│                                         │
│  合计 ~$135M，= Bittensor "AI infra" 栈  │
└─────────────────────────────────────────┘
```

## 7. 矿工博弈

| 作弊方式 | 反制 |
|----------|------|
| 返回缓存（假装超低 TTFT） | 固定 seed + correctness check |
| 调用 Groq API 中转 | 成本检测（Groq 也要付费） |
| 只接简单请求 | 强制随机路由 |

## 8. 三层估值

### Layer 1: 真实收入 ⚠️→✅
- agent 和助手场景推理需求爆发
- 与 Chutes 共享客户渠道

### Layer 2: Emission Yield ✅
### Layer 3: 叙事 ✅
- "AI agent 基础设施"

## 9. 风险

1. **与 Chutes 内部竞争**——定位区分是否清晰？
2. **Rayon 中心化**——三子网共享团队
3. **延迟瓶颈**——去中心化固有延迟 vs 中心化/LPU
4. **Groq 降价**——LPU 规模化后定价可能进一步下探

## 10. 核心观察

> [!tip] Nineteen vs Chutes 的定位检查
> 如果用户就是要"低延迟"，为什么不直接用 Groq？Nineteen 的说服力必须建立在"开源模型支持"+ "代币价格优势"上。Groq 目前只支持有限开源模型 → Nineteen 在 Llama 系外有机会。

## 11. 参考

- [GitHub: rayonlabs/nineteen](https://github.com/rayonlabs/nineteen)
- [taostats.io/subnets/19](https://taostats.io/subnets/19)

## 相关

- [[SN64 - Chutes]] — 同团队
- [[SN56 - Gradients]] — 同团队

→ [[00 - 索引|子网解剖索引]]
