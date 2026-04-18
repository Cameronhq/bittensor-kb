---
title: SN120 Affine
tags: [subnet, sn120, affine, rl, training, code-generation]
netuid: 120
subnet_name: Affine
launch: 2025
status: active
category: reinforcement-learning
created: 2026-04-17
updated: 2026-04-17
market_cap_rank: 3
---

# SN120 — Affine

> **市值 #3**。Bittensor 联创 Jacob Steeves 亲自下场做的 RL 训练子网，2025 年中上线即冲进 top 3。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **120** |
| 名称 | Affine (Affine Cortex) |
| 类型 | 去中心化强化学习训练（代码生成为主） |
| 团队 | **Affine Foundation** — Jacob Steeves ("Const")，Bittensor 联合创始人 |
| α 市值 | **~214,700 TAO (~$53M)** |
| α 价格 | ~0.0768 TAO |
| GitHub | [AffineFoundation/affine-cortex](https://github.com/AffineFoundation/affine-cortex) |

一句话定位：**"去中心化版的 OpenAI o1/o3 训练"——让矿工 RL 训练出会推理的代码 agent**。

## 2. 前置 Context

### 2.1 领域背景：为什么现在做 RL for Code？

- **o1/o3 范式转移**：2024-2025 OpenAI 的 o 系列证明 "RL on reasoning traces" 是下一代 LLM 方向——推理能力不靠更大模型，靠更多 RL 步骤。
- **代码是最好的 RL 环境**：有编译器/测试 → reward 完全客观（通过/不通过）。不像对话任务需要 RLHF（人工反馈）。
- **SWE-bench 级 benchmark 成熟**：有了客观衡量代码 agent 能力的公开榜单。
- **经济激励对齐**：RL 需要海量计算资源，正好匹配 Bittensor 的 emission 激励模型。

### 2.2 核心概念扫盲

| 概念 | 一句话解释 | 与 Affine 的关系 |
|---|---|---|
| **RL (强化学习)** | agent 在环境中行动 → 得 reward → 调整策略 | Miner 训练的基础范式 |
| **Reward function** | 把"任务做得好不好"量化成一个数 | 代码：测试通过率；数学：答案对不对 |
| **Policy gradient / PPO / GRPO** | 主流 RL 算法——根据 reward 调参 | Miner 实际用的训练方法 |
| **Reasoning trace / CoT** | 模型"想"的过程（chain-of-thought） | o1 范式的核心——长 CoT + RL 奖励最终答案 |
| **Rollout** | agent 在环境里跑一遍完整任务 | validator 评估方式——多次 rollout 取均值 |
| **Sample efficiency** | 用多少样本能学会 | RL 训练的关键指标 |

### 2.3 Bittensor 机制前置

- 高度客观的 reward（RL 环境自带） → Yuma 中位数共识非常稳定 → α 价格不易被博弈扰动
- 矿工需要**持续训练**——环境/评估标准会更新，昨天的最优 agent 不一定是今天的最优
- 创始人效应 → **信心溢价**在 α 定价中占比可能很高

### 2.4 灵魂三问：RL 到底在做什么？谁需要？有什么意义？

#### Q0：RL 是 fine-tuning 吗？

**是——但 RL 只是 fine-tuning 的一种**。`RL ⊂ Fine-tuning`，`RL ≠ SFT`。

**Fine-tuning 方法家族**：

| 方法 | 怎么训 | 典型用例 |
|---|---|---|
| **SFT** (监督微调) | 给"输入→正确输出"对，学模仿 | 大部分 HF fine-tune、[[SN56 - Gradients]] |
| **RLHF** | 人工偏好 → reward model → RL 调模型 | 早期 ChatGPT/Claude |
| **RLVR** (可验证奖励 RL) | 客观 reward（测试通过 / 答案正确） | **o1 / DeepSeek R1 / Affine** |
| **DPO** | 偏好对直接优化，跳过 reward model | Llama 3 后期 |
| **LoRA / PEFT** | 只训少量新加参数 | 配合 SFT 或 DPO |

**SFT vs RL 的本质区别**：

| 维度 | SFT | RL |
|---|---|---|
| 训练信号 | "正确答案"（监督） | "做得怎么样"（reward） |
| 需要的数据 | 大量标注好的输入-输出对 | 环境 + 客观判分函数 |
| 能否自发涌现长 CoT | ❌ 只会模仿示范 | ✅ **o1 的突破点** |
| 成本瓶颈 | 人工标注 | compute（更匹配 Bittensor） |

**为什么 Affine 选 RL 不选 SFT**：
1. SFT 需要人工标"思考过程"——极贵、不 scale
2. RL 只要"最终对不对"——自动判分、可无限生成训练数据
3. o1 证明：long CoT **通过 RL 自发涌现**，不需要人示范怎么思考

**Bittensor 训练类子网的 pipeline 分工**：

| 子网 | 阶段 | 方法 |
|---|---|---|
| [[SN3 - Templar]] / [[SN9 - IOTA]] | 预训练 | 从零训基座 |
| [[SN56 - Gradients]] | SFT / LoRA 微调 | 用户数据 → 适配模型 |
| **SN120 Affine** | RL 微调 | 环境 + 客观 reward → 推理增强 |

三个子网做的是**同一条 LLM 训练 pipeline 的不同阶段**。

#### Q1：RL 具体在干嘛？（用最小例子解释）

**一句话**：让一个 LLM **通过反复试错学会"更会推理"**。

LLM 训练分三阶段：

| 阶段 | 在做什么 | 类比 |
|---|---|---|
| **预训练** | 在互联网文本上学语言规律 | "读了一辈子书" |
| **SFT (监督微调)** | 学习跟随指令 | "学会听话" |
| **RL (Affine 这层)** | 试着解题 → 对了给奖励 → 调整策略 | "通过刷题变聪明" |

**具体到 Affine 的一次训练循环**：

```
起点：一个已经预训练好的开源模型（比如 Qwen 2.5-32B）
      │
      ▼
1. Validator 给一道编程题（例：修复这段代码的 bug）
2. Miner 的模型输出 "思考过程 + 代码"
3. 跑单元测试 → 通过 = reward 1，失败 = 0
4. RL 算法（PPO / GRPO）用这个 reward 反向调整模型权重
5. 重复 10^6 次不同题目
      │
      ▼
产出：一个"长 CoT + 会推理"的增强版模型
```

**这是复刻 OpenAI o1 / DeepSeek R1 的训练路线**——同一种方法，但把 compute 从 OpenAI 的 H100 集群分散到 Bittensor 矿工。

关键点：
- **Reward 必须客观**——所以选代码（测试通过/不通过）、数学（答案对/错），不选写作（没有 ground truth）
- **miner 不是训 agent 去跑任务，是训 LLM 本身让它变聪明**——产物是模型权重，不是行动策略
- **每个 miner 独立实验不同的 RL 方法**——超参、算法、curriculum 策略各有不同，最好的胜出

#### Q2：谁需要 Affine 训出的东西？（四类买家 + 一个真相）

**四类理论上的买家**：

**① 开源生态 / 研究者**
DeepSeek R1 / QwQ 证明开源能做 o1-级推理模型，但**更强的**需要更多 compute 和算法实验。Affine = "众包 R1++"。如果真能训出超过 R1 的开源 reasoning model，学术界 + 开发者会来用。

**② Bittensor 生态内部（训练-部署闭环）**
Affine 训出的模型 → 部署到 [[SN64 - Chutes]] 推理 → 给 [[SN62 - Ridges AI]] 的代码 agent 当后端。这是 Bittensor "训练-托管-应用" 三层闭环的**训练端**。

**③ 需要代码/数学推理能力的商业公司**
- Cursor / Devin / Windsurf 竞品
- 教育科技（AI 数学助教、编程辅导）
- 科研工具（定理证明、文献综合）
这类公司现阶段用 Claude Sonnet / GPT-4o / DeepSeek R1——**除非 Affine 产物明显更强或更便宜，没理由换**。

**④ α 投机者（最大的"实际客户"）**
Affine 有：
- 强叙事（Jacob 亲自做 + RL for reasoning 热点）
- 客观 reward → Yuma 稳定 → α 价格不易操纵
- 市值 #3 → emission 份额大 → yield 可观

→ **持币 farmer 目前是实际买单的人**，买的是 "信心溢价 + emission yield"，不是模型本身。

**真相**：
> 现阶段 Affine 最核心的"用户"不是用模型的人，是**持 α 做 yield 的人**。类比：Affine 像一个"decentralized R&D 实验室股票"——你买的是它**未来可能训出 SOTA 开源推理模型**的期权，不是已经实现的产品。

这也解释了为什么它市值 #3：**不靠真实收入，靠叙事 + 机制干净**。

#### Q3：意义何在？（三层 + 诚实评价）

**三层意义**：

1. **技术验证价值**：证明"去中心化 RL 训练"能否产出 SOTA。如果能，是对 OpenAI 式集中训练模式的根本性挑战。历史上还没被证实。
2. **经济意义**：为 Bittensor 生态创造一个"computation-heavy + objective-reward"的 emission 消化池——矿工有客观衡量标准，持币人有稳定 yield。
3. **生态战略价值**：完成 Bittensor "训练 → 部署 → 应用" 三层闭环的训练端。如果三层打通，Bittensor 就有了脱离中心化 AI 栈的完整替代路径。

**但也要诚实**：

| 问题 | 现状 |
|---|---|
| 产出的模型是否比 DeepSeek R1 强？ | **未被证明** |
| 分布式 RL 训练是否真的 work？ | **未被证明**（集中式 RL 才是主流） |
| 是否有真实非投机用户？ | **极少**——绝大部分 α 流通在投机 + yield 需求里 |
| 创始人退出的影响？ | **极大**——L3 叙事至少一半来自 Jacob |

**类比**：Affine 现阶段更像 **"Bittensor 版的 EleutherAI / LAION"**——一个目标宏大、社区驱动、有技术理想的开源 R&D 项目。但和 EleutherAI 不同的是，Affine 有代币 → 有投机 → 有 emission → 可以烧钱持续实验。

**心法三测试**："如果明天 emission 停了，还有人用 Affine 吗？" → 答案倾向否。产出一些权重文件会留在 Hugging Face，但"持续训练改进"的飞轮会立刻停止。这意味着 Affine 属于**"高 L3 + 低 L1" 的典型叙事型子网**，和 [[SN64 - Chutes]]（强 L1）形成鲜明对比。

## 3. 中心化竞品 / Alternatives

### 3.1 中心化竞品（真正做 RL for code 的玩家）

| 玩家 | 做什么 | 规模 |
|---|---|---|
| **OpenAI (o1/o3)** | 内部 RL 训练推理模型 | GPT-5 将 o 系列融合 |
| **Anthropic (Claude 4)** | "Extended thinking" + RL | 4.7 Opus 是当前 SWE-bench SOTA |
| **Google DeepMind (Gemini 2.5 Thinking)** | RL 推理模型 | 和 Affine 同年发布 |
| **DeepSeek (R1/R2)** | 开源 RL-trained reasoning model | 中国路线，GRPO 算法开源 |
| **xAI (Grok 3 Reasoning)** | RL 推理路线 | 后来者 |
| **SakanaAI / 其他小厂** | 开源 RL 训练框架 | 生态工具 |

### 3.2 去中心化 Alternatives

| 项目 | 机制 | vs Affine |
|---|---|---|
| **Prime Intellect** | 去中心化训练 + RL 环境（INTELLECT 系列） | 最直接竞品——非 Bittensor 但同路线 |
| **Nous Research (Psyche)** | 分布式训练网络 | 偏预训练，非 RL |
| **SN62 Ridges AI** | AI 软件工程 agent 市场 | 同一问题的**应用层 vs 训练层** |

### 3.3 对比维度

| | Affine | OpenAI o3 | DeepSeek R1 | Prime Intellect |
|---|---|---|---|---|
| 开源 | ✅ | ❌ | ✅ | ✅ |
| 计算规模 | 分散矿工 | 数据中心集群 | 集中集群 | 去中心化集群 |
| SOTA 能力 | 未达 | ✅ | 接近 SOTA | 未达 |
| 代币激励 | ✅ α_120 | ❌ | ❌ | ✅ INTL |
| 迭代速度 | 由矿工决定 | 数月一版 | 数月一版 | 数月一版 |

### 3.4 为什么有机会 / 可能输

**机会**：
1. **RL 特别吃 compute**——Bittensor 的激励机制天然匹配
2. **"开源 + 去中心化"双重正当性**——avoid AI 寡头的叙事
3. **创始人入场降低冷启动成本**——Jacob 的声誉自带 validator 信任

**风险**：
1. **SOTA gap 不可逾越**——OpenAI/Anthropic/DeepMind 有 100K+ H100，Affine 矿工合计可能几千张
2. **开源 RL 天花板**——DeepSeek R1 已经证明开源可以追 SOTA，但需要集中调度，分布式还没被证明
3. **没有商业化出口**——Affine 训出的 agent 如何变现？

## 4. 任务定义

```
Owner: 定义 RL 环境 (code repos / math problems / tool-use tasks)
       + reward 函数（测试通过？答案正确？）
       │
       ▼
Miners: 训练 RL agent（CoT + PPO/GRPO）
        → 提交模型权重或策略
       │
       ▼
Validators: 在标准化 RL 环境中多次 rollout 评估
       │
       ▼
最佳 agent 获得最高 emission
```

## 5. 评分机制

```
Validator 评分:
1. Miner 提交训练好的 agent（权重/策略）
2. Validator 在环境中多次 rollout:
   - 平均回报 (average return)
   - 成功率 (task completion rate)
   - 样本效率（多少步达到目标？）
3. 多 seed + 多环境 → 减少方差
4. 统计均值加权 → 最终分数
```

**评分客观性**：极高。RL 环境的 reward 是确定函数 → validator 间零分歧 → Yuma 完美工作。这是 Affine 能快速冲到 #3 的**机制原因**之一（除了创始人效应）。

## 6. 矿工博弈

| 作弊方式 | 反制 |
|----------|------|
| 提交过拟合特定 benchmark 的 agent | 多环境多 seed 评估 + 环境定期更换 |
| 窃取他人模型 | 需持续训练跟上新环境 |
| 硬编码环境特征 | 环境带随机种子 |
| 提交超大模型刷分 | 推理预算上限 |

## 7. 三层估值

### Layer 1: 真实收入 ⚠️
- 目前主要是 emission 驱动
- RL agent 的商业化路径（出售代码生成能力）尚在探索
- 潜在出口：和 [[SN62 - Ridges AI]] 或 [[SN64 - Chutes]] 打通，把训好的 agent 推到推理层

### Layer 2: Emission Yield ✅
- 市值 #3，emission 份额大
- 创始人声誉 → 信心溢价

### Layer 3: 叙事 ✅✅
- "创始人亲自做" + "RL for reasoning" → 非常强的叙事
- 对齐 OpenAI o 系列、DeepSeek R1 的热度

## 8. 风险

1. **创始人依赖**——Jacob 退出或注意力分散，α 可能快速下跌
2. **利益冲突**——联创做子网会被批评"内部人套利"；如果治理决策偏袒 Affine，生态分裂
3. **SOTA 能力跟不上**——开源 RL agent vs OpenAI o3，能力差距难以弥合
4. **RL 训练成本高**——矿工需持续烧高端 GPU
5. **算法过时**——RL 方法日新月异，今天最优 = 明天过时
6. **缺乏商业化**——L1 长期空缺，仅靠 L3 支撑

## 9. 核心观察

> [!warning] 利益关联
> 创始人亲自做子网天然有信息和影响力优势。支持者认为这证明 Jacob "dogfooding 自己的系统"；批评者担心利益冲突。建议密切关注：Affine 是否获得超出公平份额的 emission 或治理便利。

> [!tip] Affine 是"RL 友好的 Bittensor"的最佳验证
> RL 任务有客观 reward → Yuma 共识完美工作 → α 价格与"真实能力"正相关。相比之下，PTN (价格) 和 Affine (RL reward) 是 Bittensor 最"机制干净"的两个子网。

## 10. 参考

- [GitHub: AffineFoundation/affine-cortex](https://github.com/AffineFoundation/affine-cortex)
- [taostats.io/subnets/120](https://taostats.io/subnets/120)

## 相关

- [[SN62 - Ridges AI]] — 同领域应用层
- [[SN3 - Templar]] — 同作者生态（Bittensor 联创）
- [[SN8 - PTN]] — 同样"客观 reward"典范

→ [[00 - 索引|子网解剖索引]]
