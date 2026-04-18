---
title: SN4 Targon
tags: [subnet, sn4, targon, inference, verification, gpu]
netuid: 4
subnet_name: Targon
launch: 2023
status: active
category: verifiable-ai-inference
created: 2026-04-17
updated: 2026-04-17
market_cap_rank: 2
---

# SN4 — Targon

> **市值 #2**。与 Chutes 的核心差异：**可验证推理 (verifiable inference)**——用密码学/TEE 证明"这个输出真的是某个模型产出的"。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **4** |
| 名称 | Targon |
| 类型 | 可验证 AI 推理 + GPU 市场 |
| 团队 | **Manifold Labs** |
| α 市值 | **~226,000 TAO (~$55.7M)** |
| α 价格 | ~0.0568 TAO |
| GitHub | [manifold-inc/targon](https://github.com/manifold-inc/targon) |

一句话定位：**"带审计层的 Chutes"——面向企业合规的推理市场**。

## 2. 前置 Context

### 2.1 领域背景：可验证推理为什么重要？

- **黑盒模型的信任问题**：你调用 "gpt-4"，但供应商可以偷偷路由到更便宜的 gpt-3.5-turbo（节省成本）。用户无法验证。
- **企业合规场景**：金融/医疗/法律场景的 AI 决策需要可审计——"这个诊断建议真的是 Med-PaLM 产出的吗？"
- **AI agent 多步调用**：agent 链式调用多个模型，中间任何一步被降级都会影响结果。需要端到端可验证。
- **ZKML / 可验证 ML 是新兴领域**：2024-2025 兴起的 Giza、EZKL、Modulus Labs 都在这条赛道。

### 2.2 核心概念扫盲

| 概念 | 一句话解释 | 与 Targon 的关系 |
|---|---|---|
| **TEE (Trusted Execution Environment)** | CPU/GPU 里的"可信隔离区"，代码在里面跑产生硬件签名 | Intel SGX、AMD SEV、NVIDIA H100 的 Confidential Computing |
| **远程证明 (Remote Attestation)** | TEE 可以向远方证明"我确实运行了这段代码" | Validator 据此信任矿工的输出 |
| **ZKML** | 用零知识证明证明"我运行了某个模型"——无需硬件 | 理论优雅但成本极高（证明一次 70B 推理要数小时） |
| **概率性验证** | 随机抽样 N% 请求自己重算，统计学检测异常 | Targon 实际用的主力方案（TEE 还不成熟） |
| **模型指纹** | 模型权重 hash → 确保跑的是"声称的那个模型" | 防止偷偷降级模型 |

### 2.3 Bittensor 机制前置

- Targon 是 Bittensor 早期子网之一（2023 上线），比 dTAO 时代更早
- 有**下游子网**直接调用 Targon 作为推理后端（子网间 B2B）
- 与 Chutes 不同：Targon 的企业客户订阅收入对 α 价格的正反馈相对弱（部分客户直接 API 付费绕过 α 机制）

## 3. 中心化竞品 / Alternatives

### 3.1 中心化竞品

| 玩家 | 定位 | 可验证性方案 |
|---|---|---|
| **OpenAI / Anthropic** | 闭源 API | 无，纯靠品牌信任 |
| **Azure Confidential AI** | 微软的 TEE 推理服务 | Intel SGX / NVIDIA H100 CC |
| **AWS Nitro Enclaves** | AWS 可信执行 | 硬件隔离 + attestation |
| **Together AI / Fireworks** | 开源模型推理 | 无特殊验证 |

**Targon 的市场定位**：比 Azure/AWS 的 Confidential AI 便宜，比 Together/Fireworks 可信。

### 3.2 去中心化 Alternatives

| 项目 | 方案 | vs Targon |
|---|---|---|
| **Modulus Labs** | ZKML for on-chain AI | 纯 ZK 路线，目前无法跑 LLM 规模 |
| **Giza / EZKL** | ZKML 编译器 | 工具层，非服务 |
| **Inference Labs (ORA)** | opML（欺诈证明式验证） | 类似 optimistic rollup 思路 |
| **Phala Network** | TEE 通用计算 | 非 AI 专精 |

### 3.3 对比维度

| | Targon | Chutes (SN64) | Azure Confidential AI | OpenAI |
|---|---|---|---|---|
| 可验证性 | ✅ TEE + 抽样 | ❌ | ✅ TEE | ❌ |
| 定价 | 中（验证有开销） | 低 | 高 | 高 |
| 企业合规 | ⚠️ 中 | ⚠️ 弱 | ✅ 强 | ✅ 强 |
| 开源模型支持 | ✅ | ✅ | ⚠️ 有限 | ❌ |
| 延迟开销 | +10-30%（验证成本） | 低 | 中 | 低 |

### 3.4 为什么有机会 / 可能输

**机会**：企业合规是 Chutes 吃不到的市场——"我需要证明审计链路"。Targon 填这个空位。
**风险**：TEE 方案依赖 Intel/AMD/NVIDIA 硬件路线图；ZKML 短期内无法替代；如果企业客户选择 Azure Confidential AI（更贵但大厂背书），Targon 夹在中间很尴尬。

## 4. 任务定义

与 Chutes 类似提供推理服务，但加了**可验证性层**。

```
用户请求推理（指定模型 + 输入）
       │
       ▼
Miner: 在 TEE 内执行推理
       │  返回 output + attestation proof
       ▼
Validator:
  - 快路径: 验证 attestation signature（密码学，无需重跑）
  - 慢路径: 随机 5-10% 抽样，自己重算对比
       │
       ▼
用户收到可验证的输出 + proof
```

**Bittensor"工业枢纽"**：服务下游子网和企业客户（如 Dippy）。

## 5. 评分机制

```
Validator 评分:
1. 发送推理请求 + 指定模型
2. Miner 返回 {output, attestation, latency}
3. Validator 验证:
   - Attestation 有效性（硬件签名）
   - 模型 hash 与声明一致
   - 抽样重算（概率性验证）
4. 打分 = correctness × attestation_valid × latency_score × uptime
```

**评分客观性**：高。attestation 二元通过/不通过；抽样重算有确定 ground truth。

## 6. 矿工博弈

| 作弊方式 | 反制 |
|----------|------|
| 换小模型冒充大模型 | 模型 hash + 抽样重算 |
| 修改输出 | TEE 硬件签名不可伪造 |
| TEE 外运行后伪造签名 | TEE 硬件私钥无法导出 |
| 选择性掉线（只接简单请求） | uptime 统计 + 强制路由 |
| 降级到无 TEE 版本 | attestation 检查失败直接扣分 |

## 7. 三层估值

### Layer 1: 真实收入 ✅
- 服务 Dippy 等企业客户 + 下游子网（子网间 B2B 流量）
- 可验证推理在审计/监管场景有**定价溢价**
- 但部分收入绕过 α 机制（直接 API 付费）→ L1 → L3 反馈链比 Chutes 弱

### Layer 2: Emission Yield ✅
- 市值 #2

### Layer 3: 叙事 ✅
- "可验证 AI" + "AI 安全合规"，对齐 EU AI Act / 美国 AI 行政令趋势

## 8. 风险

1. **与 Chutes 直接竞争**——如果用户不在意可验证性，Chutes 更便宜更快
2. **TEE 硬件依赖**——Intel SGX 已经有过严重漏洞；NVIDIA CC 是新东西
3. **验证成本**——慢路径抽样 + TEE 开销 → 定价必然高于 Chutes
4. **技术复杂度**——密码学验证是 bleeding edge，实现 bug 风险高
5. **市场教育**——企业客户"需要可验证推理"这件事本身还没被普遍认知

## 9. 核心观察

> [!tip] Targon vs Chutes 的长期分野
> Chutes = "便宜快速推理"（to C / SMB）
> Targon = "可验证可信推理"（to B / 企业合规）
> 如果 AI 监管收紧（EU AI Act、FDA AI 医疗规则），Targon 的叙事会被重新定价。如果监管不落地，Targon 就是"Chutes 的贵版"。

> [!note] Targon 的商业模式悖论
> 验证越彻底 → 成本越高 → 相对 Chutes 越贵。但验证若放松，又失去差异化。这是所有"可验证计算"项目的共同矛盾。

## 10. 参考

- [GitHub: manifold-inc/targon](https://github.com/manifold-inc/targon)
- [taostats.io/subnets/4](https://taostats.io/subnets/4)

## 相关

- [[SN64 - Chutes]] — 同赛道（无验证版本）
- [[SN51 - Celium]] — 裸 GPU 层

→ [[00 - 索引|子网解剖索引]]
