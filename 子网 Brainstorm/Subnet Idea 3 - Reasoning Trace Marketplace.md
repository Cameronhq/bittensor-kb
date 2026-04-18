---
title: Reasoning Trace Marketplace
tags: [brainstorm, reasoning, distillation, post-training, ai-infra]
stage: L1
created: 2026-04-18
updated: 2026-04-18
rank: A 级（优先级最高）
---

# Reasoning Trace Marketplace

> **一句话**：矿工生成可验证的 long-chain reasoning traces（数学 / 代码 / 科研多步推理），validator 用"把 trace 蒸馏进小模型后，小模型在 held-out benchmark 上的提升"作为 reward signal。

---

## 0. 给小白的 5 分钟版

### 0.1 什么是 reasoning trace

普通 LLM 你问问题它直接给答案。**Reasoning model**（推理模型）不一样：先在脑子里"想"很长一段（**chain-of-thought, CoT**），再给最终答案。

举个例子：
```
Q: 一个长方形长 8 cm 宽 5 cm，周长是多少？

普通 LLM 回答：26 cm

Reasoning model 回答：
<thinking>
长方形周长公式：2 × (长 + 宽)
代入：2 × (8 + 5) = 2 × 13 = 26
</thinking>
答案：26 cm
```

那段 `<thinking>` 就是 **reasoning trace**（推理痕迹）。

OpenAI o1（2024-09）开创了这个范式，DeepSeek R1（2025-01）公开了完整训练配方。现在 2026 所有前沿模型（Claude Opus 4.7 / GPT-5 / Gemini 3）都是 reasoner。

### 0.2 为什么 reasoning trace 是稀缺资源

**核心需求**：教小模型"怎么想"。

DeepSeek R1 公开了一个关键 trick —— **distillation（蒸馏）**：
- 用大模型 R1 生成 **80 万条** reasoning trace
- 把这些 trace 拿来 SFT 小模型（Qwen 1.5B-70B / Llama）
- 小模型立刻获得 reasoning 能力，性能逼近 R1

但要做高质量 reasoning trace 极其贵：
- **OpenAI Project Mercury**: $150/hr 招金融 PhD 写投行分析 trace
- **OpenAI Stagecraft**: 通过 Handshake 招 3-4K contractor 做 multi-turn reasoning
- **Mercor**: ARR $450M，主要交付 reasoning + RL data

### 0.3 这个子网做什么

- **矿工**：写 reasoning trace 上传
  - 一条 trace = (题目, 思考过程, 最终答案, 元信息)
  - 优先领域：数学（AIME 风格）、代码（LiveCodeBench 风格）、科研（GPQA 风格）
- **Validator** 三层验证：
  1. **答案对不对**（便宜筛选）：数学用 SymPy/MathVerify；代码用 unit test；Lean 用 kernel
  2. **蒸馏价值**（核心 reward）：把 trace batch 拿来 SFT 一个标准小模型 (Qwen3-1.5B)，看它在私有 held-out benchmark 上的 delta
  3. **多样性 bonus**：覆盖新领域 / 新难度 / 新写法
- **Reward** = delta × diversity bonus

### 0.4 为什么不直接 LLM-as-judge

最自然的想法："让 GPT-5 给 trace 打分"。**不行**，原因：
- Anthropic 2025 研究：judge 在高难题上一致性 < 70%（噪声大）
- 矿工可以针对 judge 的 bias 优化（gameable）
- 每次 eval 都调 frontier API → validator 成本爆炸

**Distillation reward 解决了这三点**：客观、不可作弊、本地可跑。

### 0.5 术语速查

| 术语 | 一句话 |
|---|---|
| **CoT (Chain-of-Thought)** | 模型在脑子里"想"的中间步骤 |
| **SFT (Supervised Fine-Tuning)** | 用 (input, output) 对训模型 |
| **Distillation（蒸馏）** | 用大模型/数据训小模型，让小模型继承能力 |
| **DeepSeek R1** | 2025-01 开源 reasoning model + 完整训练配方 |
| **Bespoke-Stratos / Sky-T1 / OpenThoughts** | 公开的 R1-蒸馏数据集（说明这条路 work）|
| **MathVerify / SymPy** | 数学 verifier 工具，自动判最终答案对错 |
| **LiveCodeBench** | 月度更新的代码 benchmark（防 contamination）|
| **GPQA Diamond** | 高难度科研多选评测 |

### 0.6 这是 [[Subnet Idea 1 - 合成训练数据子网]] / [[Subnet Idea 5 - RL Environment Marketplace]] / [[Subnet Idea 2 - Computer-Use Trajectory Marketplace]] / [[Subnet Idea 4 - Frontier-Math Problem Marketplace]] 的姊妹 idea

5 个 idea 共享 **distillation-based reward** 模式，本 idea 负责"reasoning 怎么想"的过程数据。

---

## 1. 为什么这件事值得做（WHY）

### 1.1 锚定事件：2025-2026 reasoning model 的范式转移已完成

```
2023: GPT-4 level → 靠预训练 scale
2024: o1 发布 → reasoning / test-time compute 成为新轴
2025: DeepSeek R1 公开 → RL + verifiable reward 的配方全行业复现
2026: 所有前沿模型都是 reasoner（Claude Opus 4.7 / GPT-5 / Gemini 3）
```

**证据链**：

1. **DeepSeek R1 蒸馏路径公开**（2025-01）：用 R1 生成 **800K reasoning traces**，蒸馏到 Qwen/Llama 小模型 ([arXiv 2501.12948](https://arxiv.org/abs/2501.12948))
2. **蒸馏数据集公开井喷**：Bespoke-Stratos-17k / Sky-T1-32B / OpenThoughts-1M / OpenR1-Math-220k / Mixture-of-Thoughts 350K / AM-DeepSeek-R1-Distilled 1.4M
3. **中心化需求爆炸**：OpenAI Project Mercury $150/hr 招 PhD；OpenAI Stagecraft 招 3-4K contractor；Mercor ARR $450M
4. **Dario Amodei (2026-02)**：*"Coding will be end-to-end automated in 1-2 years"*——前提是 verifiable reasoning 能规模化

### 1.2 市场规模（硬数据）

| 维度 | 数字 | 来源 |
|---|---|---|
| OpenAI 单个合同（Scale AI 同类）| 年 **$150M-250M** | Business Insider |
| Scale AI 2024 营收 | **$870M** | Bloomberg |
| Surge AI 2024 营收 | **$1.2B** | Sacra |
| Mercor ARR | **$450M @ $10B 估值** | CNBC 2025-10 |
| OpenAI Stagecraft 单项目规模 | **3-4K contractors** | Handshake 招聘 |
| Mercor 日付 contractor 总额 | **$1.5M/天** | Contrary Research |
| Reasoning data 顶级 PhD 时薪 | **$80-150/hr** | Handshake/Mercor |
| 行业推理/后训练数据总支出估算 | **$2-5B/年（2026）→ $10B+（2028）** | HeroHunt 综合 |

**TAM 估算**：reasoning trace + RL env 是 2026-2028 后训练数据两大支柱，前者预计 **$3-8B/年**，去中心化能吃 5-10% = $150M-800M/年。

### 1.3 为什么去中心化在这里真的有优势

- Scale/Surge/Mercor/OpenAI in-house = **中心化 + 高成本 + 领域有限**
- HuggingFace 开源数据集 = **静态 + 无持续激励**
- 而前沿实验室的真实需求：**每月都要新的 trace**（覆盖新领域、新难度、新模型架构）

**我们的 niche**：(1) Token 激励的持续供给；(2) 可验证蒸馏价值；(3) 长尾领域覆盖（小语种数学、特定 lab 工具、行业 workflow）；(4) Permissionless。

### 1.4 竞品全景

**链下中心化核心玩家**

- **Scale AI（受伤的龙头）**：Meta $14.3B 收购 49% → OpenAI/Google/xAI 切断合作；正重建 Reasoning 业务
- **Surge AI（2024 营收冠军）**：$1.2B、bootstrapped、121 人，专做 frontier reasoning（coding/数学/科研）
- **Mercor（最快新贵）**：$10B @ ARR $450M，3 万 contractor；**2026-04 数据泄露事件** → 客户找替代
- **OpenAI 直营**：Mercury ($150/hr 金融 PhD) + Stagecraft (3-4K 大学生/PhD)；in-house 化信号
- **Handshake AI**：STEM PhD $125+/hr，2025 需求翻 3 倍
- **Invisible / Prolific / Sapien.io**：长尾

**蒸馏数据集开源供给**

- **HuggingFace**：OpenR1-Math-220k / OpenThoughts-1M / AM-DeepSeek-R1-1.4M
- **Bespoke Labs / NovaSky / Open-R1 社区**：完全开源蒸馏 recipe
- **关键区别**：这些是**一次性 static 数据集**，不是**持续供给**基础设施

**链上 Bittensor 内部 Gap 确认**

| 子网 | 做什么 | 与本 idea 重叠 |
|---|---|---|
| **SN1 Apex (Macrocosmos)** | 用户查询分发 → miner 推理 → 返回 | 推理服务，不是 trace 数据生产 |
| **SN29 Coldint** | Llama fine-tuning 竞赛 | 停滞，未聚焦 reasoning distillation |
| **SN56 Gradients (Macrocosmos)** | 自动 fine-tune 平台 | 平台工具，不产 reasoning 数据 |
| **SN9 IOTA / SN3 Templar** | 预训练 | 训练阶段不同 |
| **SN19 Nineteen / SN64 Chutes** | 推理基础设施 | 不重叠 |

**结论**：目前**没有任何 Bittensor subnet** 把矿工定位为 reasoning trace 供给方 + distillation-based reward。

### 1.5 关键 Gap —— 为什么没人做

1. **Verification 贵**：math 用 MathVerify / SymPy 可 check 答案但中间步骤难自动判；代码 unit test 只查终点；科研几乎没有通用 verifier
2. **LLM-as-judge 噪声大**：Anthropic 2025 研究显示 judge 在高难题上一致性 < 70%
3. **Formal verifier 覆盖窄**：Lean 4 / Coq / Isabelle 只覆盖纯数学和形式化子集
4. **Benchmark 饱和**：MATH / HumanEval 已饱和，verifier 信号递减
5. **供给方门槛**：能写 olympiad 级 PhD 数量有限，Mercor/Mercury 争夺
6. **Web3 AI 项目历史**：Bittensor 没子网专做；Gensyn / Prime Intellect / Nous 都偏训练/推理而非数据

**但这些壁垒有明确 workaround**（见 §3）。核心 niche：**"持续供给、可验证质量、多样化领域的 reasoning trace 基础设施"**。

---

## 2. 这个子网做什么（WHAT）

### 2.1 战略选择：通用 vs 垂直

**A. 通用 reasoning trace**
- ✅ 叙事最大
- ❌ held-out benchmark 很难覆盖所有 domain
- ❌ 矿工领域差异过大 → 验证管线复杂

**B. 垂直深做候选**

| 垂直 | 付费方 | Verifier | 推荐度 |
|---|---|---|---|
| **数学 reasoning**（AIME/MATH/Olympiad）| OpenAI/Anthropic/DeepMind | Math Verify / SymPy 全自动 | ⭐⭐⭐⭐⭐ |
| **Coding reasoning**（LiveCodeBench/Codeforces）| Cursor/Cognition/Anthropic | Unit test / judge 自动 | ⭐⭐⭐⭐⭐ |
| **Scientific reasoning**（GPQA Diamond）| 实验室 | 多选答案易判，step 难判 | ⭐⭐⭐⭐ |
| **Formal math (Lean 4 / Coq)**| DeepMind / 学术 | 形式化证明全自动 | ⭐⭐⭐ |
| **Financial reasoning** | Wall Street / 对冲基金 | 难自动化（需 domain expert）| ⭐⭐ |
| **Legal reasoning** | 律所 / 法律科技 | 人类评估，慢 | ⭐⭐ |
| **Medical reasoning** | 医院 / 药企 | 合规门槛高 | ⭐⭐ |

### 2.2 推荐切入：数学 + 代码双 track 起步

- **Math track**：AIME / HMMT / PutnamBench / USAMO——verifier 成熟，最容易冷启动
- **Code track**：LiveCodeBench v6（每月更新题库，防 contamination）—— Cursor/Cognition 真金买家

**架构**多 track（每 track = (base_model, verifier, held_out_eval)），社区治理加新 track。

---

## 3. 机制如何工作（HOW）

### 3.1 Reward 设计原理 — Distillation-based

**为什么不 LLM-judge**：judge 一致性 < 70%、gameable、成本爆炸。

**我们的做法**：

> Reward ≠ trace 本身质量评分
> Reward = **用这 batch trace 蒸馏/微调一个小模型，小模型在 held-out benchmark 上的准确率提升**

**Validator 三层**：

1. **Layer 1 — 答案正确性（便宜）**
   - 数学：Math Verify / SymPy check 最终答案
   - 代码：unit test check
   - Lean/Coq：formal proof check
   - schema / near-duplicate / leak detection 同步做
2. **Layer 2 — 蒸馏价值（核心 reward）**
   - 把 valid trace batch SFT 一个冻结 Qwen3-1.5B-Instruct
   - seed = epoch_seed（同 epoch 全网统一）
   - 在私有 held-out benchmark (AIME / LiveCodeBench / GPQA) 上测 delta
3. **Layer 3 — 多样性 bonus**
   - 惩罚重复 trace（embedding 相似度）
   - 奖励覆盖新领域 / 新难度 / 新写法

**为什么 game-proof**：

| 攻击 | 反制 |
|---|---|
| 从 OpenR1 / OpenThoughts 公开数据集抄 | Embedding 指纹 + 已知 trace 库 blacklist |
| 用 DeepSeek R1 API 批量生成 trace | 接受——但 reward 看 distillation delta 和 diversity |
| 伪造中间推理步骤（答案对但过程乱）| 乱推理降低蒸馏效果，delta 低 |
| 在 trace 里埋 held-out 答案 | Question leakage 检测 |
| Sybil：多账户批量提交相似 trace | Yuma stake-weighted + diversity 惩罚 |
| 针对 base model 特化 | Track 轮换 + base model 定期替换 |
| 和 validator 串通 | Yuma 共识 + epoch seed 统一 |

**最硬的防线**：reward 锚定"**蒸馏进 held-out 小模型的真实提升**"——端到端、不可伪造的训练信号。

### 3.2 Miner ↔ Validator 完整交互路径

**矿工侧**

```
T0  ─ 注册：stake α → UID + hotkey
T1  ─ 选 track：math / code / science
T2  ─ 拉 task pool：track 当前题目分布 + difficulty profile
T3  ─ 生成 reasoning trace：
        - 手写（PhD-level，质量高但慢）
        - 蒸馏自 R1 / Claude / o3（高速但需多样性）
        - 自家 reasoning model 生成 + 自验证
T4  ─ 本机 verifier 预 check：
        - math: SymPy / MathVerify
        - code: unit test
        - Lean: kernel
        - 失败的 trace 不上传（节省 stake）
T5  ─ 上传 trace JSONL bundle 到 IPFS
T6  ─ on-chain commit (UID, CID, content_hash, track_id)
```

**频率**：trace 易批量生成，每 tempo 100-1000 条 / miner。

**Validator 侧**

```
V0  ─ pull：本 tempo submissions
V1  ─ Layer 1 廉价过滤（per-trace ms 级）：
        schema check
        verifier check（answer 对错；错的丢弃，不计入）
        near-duplicate check (embedding) → 抄袭过滤
        leak detect：trace 不能含 held-out 题目
V2  ─ Layer 2 Distillation eval (~30-60 GPU-min / batch)：
        load Qwen3-1.5B (frozen)
        SFT 500 steps，seed=epoch_seed
        eval on held-out (private AIME / LiveCodeBench / GPQA)
        delta = post - pre
V3  ─ Layer 3 Diversity bonus：
        比对 recent_global 的 (domain, difficulty, format) 分布
        长尾领域加权
V4  ─ weight vector → on-chain → Yuma → emission
```

**客户侧**

```
C0  ─ 实验室 (OpenAI / Anthropic / xAI / agent 公司) 订阅
C1  ─ 月度 trace feed by track + by domain
C2  ─ 通过 marketplace 合约付费
C3  ─ 解密授权 + 收入回流 emission pool
```

### 3.3 关键设计要点 + Validator 成本

| 设计 | 理由 |
|---|---|
| **三层过滤** | 便宜的先过，贵的最后上——降成本 |
| **Held-out eval 私有 + 每月轮换** | 防过拟合 / 污染 |
| **Base model frozen checkpoint** | 所有 validator 一致 |
| **Track 轮换** | 防矿工单点优化（如只练 AIME-2023）|
| **Trace embedding 库持久化** | 防换皮抄袭 |
| **Question leakage 检测** | 矿工不能把 held-out 题目喂进 trace |
| **Verifier 多样化** | Math Verify + SymPy + Lean + unit test 多管齐下 |
| **Batch-level reward** | 不按单条 trace，按 batch 蒸馏效果——鼓励互补性 |

**Validator 成本估算**：

- Base 1.5B + SFT 500 steps ≈ **~0.5-1 GPU-hour on A100**
- 100 miner / tempo × 0.7h ≈ **70 GPU-hour / tempo**
- 64 validator × 70 = **4480 GPU-hour / tempo**

**比 RL Env Marketplace 便宜一半**（SFT 比 RL 快），但仍显著高于普通 inference。

**降本**：(1) LoRA 替代全量 SFT → 单次 eval 15 min；(2) 分层：先 verifier filter，再抽样蒸馏；(3) 分片 validation + Yuma 聚合；(4) 对 miner batch 做 cache，同 epoch 多 validator 复用。

### 3.4 收入回流

- 前沿实验室订阅 "top-K miner 的 trace 流"
- Agent 公司买定制垂直（如金融 reasoning）
- 收入按 validator stake + miner 质量分成
- 学 [[子网解剖/SN71 - Leadpoet|Leadpoet]] 模式：把真实付费纳入 reward 加权

---

## 4. 风险 + Devil's Advocate（RISK）

### 🔴 致命级

**DA1**：*"DeepSeek R1 + 1 美分 API 可批量生成无限 trace —— 市场价格 = 0，矿工经济不成立。"*

**Defender**：
- 价格 → 0 但 reward ≠ 0：reward 来自 distillation delta，不是数据量
- 大量低质量 trace + diversity bonus → 高质量 trace 边际 reward 提升
- 这恰恰是设计初衷：把"原始供给"商品化 → 把"对训练真有用的供给"溢价
- 类比：互联网上文章无限多但 high-quality data 仍稀缺

**DA2**：*"OpenR1 / OpenThoughts / Bespoke-Stratos 都是免费开源数据集，谁来付费?"*

**Defender**：
- static dump = decay：模型每 6 月升级，旧 dump 训练 lift 衰减
- 长尾领域（小语种 / 行业 vertical / 新难度档）开源 dump 不覆盖
- 实验室真实需求：**每月新 batch**（OpenAI Mercury / Stagecraft 已验证 willingness-to-pay）

**DA3**：*"OpenAI Stagecraft 已经招 3-4K contractor 内部生产 trace，第三方市场被 in-house 化。"*

**Defender**：
- 3-4K contractor 是 in-house 上限（招聘 + 管理 + 培训）
- 长尾领域 + 多语言 + 利基学科 in-house 不经济
- Anthropic / xAI / DeepMind / Mistral / Meta 等 N 家实验室不可能各自养 4K pool
- 第三方 still > $1B/年市场

### 🟠 严重级

**DA4**：*"Mercor / Surge 已有 frontier reasoning 数据 vertical，质量 baseline 高，我们追不上。"*

**Defender**：
- 不正面竞争：focus 长尾子领域 + 多语言 + 持续供给（vs 一次性合同）
- distillation reward 自动选高 delta，不依赖品牌
- Mercor 数据泄露事件 (2026-04) 给 window：客户对中心化供应商信任下降

**DA5**：*"Validator SFT 成本仍然高 —— 每 tempo 几千 GPU-hour 全网，validator 不参与。"*

**Defender**：
- LoRA + cache + 分片 → 实际成本 1/4
- validator 分成 ≥ 41%
- 比 RL Env / CU 子网便宜 50%（SFT 比 RL 快）

**DA6**：*"Verifier 覆盖窄 —— 只有 math / code / Lean 自动化，science / legal / medical 都不行。"*

**Defender**：
- 起步只做 verifiable domain（math + code），这些恰是最有商业价值的
- science：multiple choice (GPQA) 答案可自动判
- 不可 verify domain → 不在本子网范围（用 [[Subnet Idea 2 - Computer-Use Trajectory Marketplace]] 等其他子网覆盖）

### 🟡 可控级

**DA7**：*"矿工把 held-out 题目埋进 trace 里让小模型死记。"*

**Defender**：
- leak detect：question_text similarity vs held-out
- holdout rotation：季度更新 held-out 池
- 检测到 → 整 batch 0 + slash

**DA8**：*"R1 蒸馏的 trace 有版权问题（DeepSeek ToS / OpenAI ToS 不允许 distillation）。"*

**Defender**：
- 法律状态：训练数据 fair use 在 US 已有 Bartz v. Anthropic (2025-06) 先例
- DeepSeek MIT license 明确允许商业使用
- OpenAI ToS 限制对 protocol 不直接适用（miner 个人责任）

**DA9**：*"Base model drift —— 小模型 SOTA 几个月一换，治理复杂。"*

**Defender**：
- track 版本化，base model 可升级
- delta 是相对量，不是绝对量；只要 base 一致全网可比
- 可同时跑多 base model track

### 🟢 轻微级

**DA10**：*"如果未来 base reasoning model 是 100B+，Qwen3-1.5B 蒸馏 reward signal 失真。"*

**Defender**：
- 同 DA9，track 版本化升级 base
- 只要 base 一致，delta 仍可比

**DA11**：*"trace JSONL 格式假冒（伪造 verifier_output 字段）。"*

**Defender**：
- validator 端独立重跑 verifier，不信任 miner 自报
- miner 自报只用作 hint 加速，不是信任源

---

## 5. 11 条金标准评分（SCORE）

| 条目 | 状态 | 说明 |
|---|---|---|
| **A1. 客观打分** | ✅ | 蒸馏 delta 是数字 |
| **A2. 作弊空间小** | ✅ | 答案 verifier + 蒸馏价值双层防御，比 judge-based 强得多 |
| **A3. 去中心化必须** | ✅ | 长尾领域覆盖 + 持续供给 = 中心化团队做不到 |
| **B4. 真实付费方** | ✅ | OpenAI Mercury/Stagecraft、Mercor 客户全部明牌 |
| **B5. TAM** | ✅ | $3-8B/年（2026），$10B+（2028）|
| **B6. emission 外收入** | ⚠️ | 需设计客户订阅/API → validator/miner 付费回流 |
| **C7. Validator 成本** | ⚠️ | 单次 SFT 比 RL 便宜，但仍高于普通子网 |
| **C8. Reward latency** | ⚠️ | 单 eval 30-60 min，紧张但可接受 |
| **C9. 冷启动** | ✅ | held-out eval 可从 AIME/LiveCodeBench 起步；矿工可从 HuggingFace 开源数据改造起步 |
| **D10. 大厂不愿做** | ⚠️ | Mercor/Surge 已做——但他们做不了长尾 + 持续供给 |
| **D11. 简单 prompt 做不到** | ✅ | GPT-5 + 100 行代码做不出一个**持续供给、质量可验证**的 trace pipeline |

**最大风险点：C7 validator 成本 + D10 大厂抢滩**。相比 RL Env Marketplace，此 idea **技术风险小得多**（SFT 比 RL 便宜，verifier 更成熟）。

---

## 6. 与姊妹 idea 的关系（FAMILY）

本 idea 是 [[Subnet Idea 1 - 合成训练数据子网]] 和 [[Subnet Idea 5 - RL Environment Marketplace]] 的**第三块拼图**：

| | 合成训练数据 | **Reasoning Trace (本文)** | RL Env |
|---|---|---|---|
| 矿工产出 | 合成输入/标签对 | **Reasoning traces** | RL 环境 |
| 下游用途 | 预训练 / SFT | **Post-training (SFT/distill)** | RL post-training |
| Verify 难度 | 中 | **低（数学/代码）** | 低 |
| Validator 成本 | 中 | **中** | 高 |

**组合战略建议**：

1. **Reasoning Trace 是最先上线的首选**——技术栈最成熟（DeepSeek R1 recipe 公开）、verifier 最齐全、冷启动最便宜
2. **合成数据子网是 robotics 垂直 wedge**——和现有 brainstorm 绑定
3. **RL Env Marketplace 是扩展**——技术成熟度最低但 TAM 最大

**可能路径**：先发 Reasoning Trace Marketplace（Math + Code track）→ 蹚 distillation-based reward 管线 → 证明技术可行 → 扩展成 RL Env（复用架构）→ 覆盖 agent training；合成训练数据子网做机器人垂直。

与 [[Subnet Idea 2 - Computer-Use Trajectory Marketplace]] / [[Subnet Idea 4 - Frontier-Math Problem Marketplace]] 互补：5 者同构 distillation-based reward。

---

## 7. 下一步（ACTION，推进到 L2）

- [ ] **PoC：全流程跑通**
  - 选 base model：Qwen3-1.5B-Instruct
  - 选 track：数学 reasoning，verifier = Math Verify + SymPy
  - Held-out：私有化 AIME-2025 / HMMT-2025 题集
  - 目标：500 条 trace SFT → 验证 delta 可测量
- [ ] **成本表**：估算完整 subnet 月度 GPU 成本
- [ ] **矿工接口设计**：
  - JSONL 格式？HuggingFace dataset 格式？
  - Trace schema：question / cot / answer / metadata / verifier_output
- [ ] **客户访谈**（找 3-5 个买方）
  - 优先名单：Cognition、Cursor、Anthropic post-training team、xAI、Essential AI、小型实验室
- [ ] **Mercor 数据泄露事件跟进**：是否有客户迁移意愿
- [ ] **vs HuggingFace/Open-R1 定位**：
  - 他们是免费静态，我们是持续付费
  - 写 competitive one-pager
- [ ] **Verifier 库扩展**：
  - 数学：Math Verify / SymPy / Lean 4 mathlib interface
  - 代码：LiveCodeBench harness / custom test runner
  - 科研：GPQA multiple choice evaluator

---

## 8. 参考（REF）

### 关键论文/报告
- [DeepSeek-R1 paper (2501.12948)](https://arxiv.org/abs/2501.12948)
- [Bespoke-Stratos-17k](https://huggingface.co/datasets/bespokelabs/Bespoke-Stratos-17k)
- [NovaSky Sky-T1](https://novasky-ai.github.io/posts/sky-t1/)
- [OpenR1-Math-220k](https://huggingface.co/datasets/open-r1/OpenR1-Math-220k)
- [OpenThoughts-114k/1M](https://www.open-thoughts.ai/)
- [a-m-team/AM-DeepSeek-R1-Distilled-1.4M](https://huggingface.co/datasets/a-m-team/AM-DeepSeek-R1-Distilled-1.4M)

### 市场/竞品
- [CNBC — Mercor Series C $10B](https://www.cnbc.com/2025/10/mercor-series-c.html)
- [The Information — Mercor data breach 2026-04](https://www.theinformation.com)
- [Business Insider — OpenAI Project Mercury](https://www.businessinsider.com/openai-project-mercury-finance-reasoning-data)
- [Handshake AI 招聘页](https://joinhandshake.com/ai-reasoning)
- [Sacra — Surge AI revenue](https://sacra.com/c/surge-ai/)

### 技术资源
- [Math Verify (HuggingFace)](https://github.com/huggingface/Math-Verify)
- [LiveCodeBench v6](https://livecodebench.github.io/)
- [Lean 4 mathlib](https://leanprover-community.github.io/)
- [GPQA Diamond](https://arxiv.org/abs/2311.12022)

### Bittensor 相关
- [[子网解剖/SN1 - Apex]] — 推理服务，不产数据
- [[子网解剖/SN29 - Coldint]] — 微调竞赛，停滞
- [[Subnet Idea 1 - 合成训练数据子网]] — 姊妹 idea（机器人垂直）
- [[Subnet Idea 5 - RL Environment Marketplace]] — 姊妹 idea（agent 训练）
- [[Subnet Idea 2 - Computer-Use Trajectory Marketplace]]
- [[Subnet Idea 4 - Frontier-Math Problem Marketplace]]
- [[子网解剖/SN71 - Leadpoet]] — 收入绑定 emission 参考模型
- [[设计约束 - Validator 成本与 UID 上限]]

---

## 返回

→ [[00 - 索引|子网 Brainstorm 索引]]
