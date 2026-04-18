---
title: Frontier-Math Problem Marketplace
tags: [brainstorm, math, lean4, reasoning, distillation-reward, ai-infra]
stage: L2
created: 2026-04-18
updated: 2026-04-18
rank: A 级（次推 L2）
---

# Frontier-Math Problem Marketplace

> **一句话**：矿工写**前沿难度的数学题 + Lean 4 形式化证明**；validator 三重打分 ——（1）证明能不能被 Lean kernel 验证为真，（2）当前最强模型能不能解出（解出 = 题太简单，淘汰），（3）用题训过 Qwen2.5-Math-7B 后在私有 frontier-math 评测集上的成绩提升。三重通过，矿工拿 reward。

---

## 0. 给小白的 5 分钟版

### 0.1 为什么 AI 公司缺数学题

听起来很反直觉：互联网上数学题这么多，AI 公司缺啥？

答：**前沿难度** + **能客观判分** 的题极度稀缺。

历史上 AI 模型在数学题上的进步是这样的：

| 年份 | 评测集 | SOTA 表现 |
|---|---|---|
| 2023 | GSM8K（小学应用题） | GPT-4 ~95% |
| 2024 | MATH（高中竞赛） | Claude 3 / Gemini ~90% |
| 2024 末 | AIME（美国奥数预选） | o1 ~75% |
| 2025 中 | AIME 2025 | Grok 3 / o3 ~95% |
| 2025 | Putnam（美国大学生数学竞赛） | o3 ~70% |
| **2024-11** | **Frontier Math (Epoch AI)** | **o3 ~25%, Gemini 2.5 ~32%** |
| **未来** | **Frontier Math Tier 4** | **< 5%** |

每个评测集大约 **6-12 个月就被刷爆**。一旦刷爆，对训练就**没用了**——模型在饱和评测集上提升不了，意味着继续用这种难度的题训练**学不到新东西**。

### 0.2 谁在做这件事

**Epoch AI** 在 2024-11 发布 Frontier Math，做法：
- 找 **60+ 数学家**（包括 Terence Tao、Tim Gowers 等顶级人物评议）
- 每题付 **$1,000 - $5,000**
- 总共做了 ~300 题

这是当下 AI 训练数据里 **per-token 最贵的数据**。OpenAI / Anthropic / xAI 公开承认数学是后训练的核心瓶颈。

但 Epoch AI 一家产能受限：60 个数学家就是上限。**全球懂前沿数学的 PhD 是分散的**——俄罗斯、印度、东欧、中国、伊朗 PhD 数学供给远比湾区多。

### 0.3 为什么 Lean 4 是关键

普通数学题的 grading 痛点：
- 答案对，但**过程错** —— 怎么算分？
- 中间步骤的对错怎么自动判？
- 让 GPT-5 当 judge → 高难度题上一致性 < 70%

**Lean 4** 是一种**形式化证明语言**：
- 你写的证明会被 **Lean kernel** 一步步检查
- 如果通过 = **数学上严格为真**，没有任何模糊空间
- 这是 Bittensor 历史上最干净的 reward 信号 —— **数学绝对真理**

类比：普通编程的 unit test 只能测有限输入；Lean kernel 是 unit test 的极限版 —— 检查的是数学命题本身的真假。

### 0.4 这个子网做什么

- **矿工**：全球 PhD 数学家 + Lean 4 expert（往往同一个人，或两人组队）
  - 写一道前沿题
  - 写 Lean 4 形式化证明
  - 提交
- **Validator** 三重打分：
  1. Lean kernel 跑：proof 通过 → 进下一关；不通过 → 0 分
  2. 跑 o3 / Claude 4 Opus / Grok 3 / Gemini 2.5 Pro 解 8 次：有任何一个能解 → 太简单，0 分
  3. 用这题训 Qwen2.5-Math-7B → 在私有 frontier math eval 上的 delta 是 reward
- **Reward**：delta × diversity bonus（不同数学子领域加权）

### 0.5 术语速查

| 术语 | 一句话解释 |
|---|---|
| **Lean 4** | 一种"可执行数学"的语言，写出来的证明可被电脑严格验证 |
| **Lean kernel** | Lean 的核心检验引擎，判定证明是否严格成立 |
| **mathlib** | Lean 4 社区维护的数学库（已形式化几千个定理） |
| **miniF2F** | 小型形式化数学评测集（公开，~488 道题） |
| **PutnamBench** | Putnam 竞赛题的形式化版本评测集 |
| **GRPO** | DeepSeek R1 用的 RL 算法（Group Relative Policy Optimization），适合数学 RL |
| **Tier 4** | Frontier Math 最难档，连 IMO 金牌都解不出 |
| **Qwen2.5-Math-7B** | 阿里通义千问的数学专用 7B 模型，开源、是数学 RL 的常用 base |
| **AlphaProof** | DeepMind 的形式化数学 AI（IMO 2024 银牌水平），不开源 |

读完这节你应该能理解：**这个子网在做的事 = 全球众包生产 frontier-difficulty + Lean-verified 数学题，卖给 OpenAI / Anthropic / xAI 的 reasoning RL 团队**。

---

## 1. 为什么这件事值得做（WHY）

### 1.1 锚定事件

| 时间 | 事件 |
|---|---|
| 2024-09 | OpenAI o1-preview 发布，reasoning model 范式确立 |
| 2024-11 | **Epoch AI Frontier Math 公开**，o3 仅解 25% |
| 2025-01 | **DeepSeek R1 论文公开**，math-RL 配方全行业可复现 |
| 2025-04 | DeepMind AlphaProof IMO 2024 银牌（4/6 题），证明形式化数学 RL 可达 IMO 水平 |
| 2025-Q3 | Mercor 招 PhD 数学家时薪 $200/hr 做 math RL data |
| 2026-Q1 | Anthropic 招 "Mathematics RL Trainer" full-time；Claude 3.7 release notes 明确 math RL 是下一版重点 |
| 2026-02 | xAI Grok 3 训练公开 "Colossus 自动 RL + 大量数学题"（数据来源不公开）|

**核心 insight**：
- **Math evaluation 进入死亡螺旋**：模型每 6-12 月刷爆一个 benchmark，**新难度题供给跟不上模型进步**
- **Frontier difficulty math 是最稀缺数据**——既客观可判，又稀缺到付 PhD $1-5K/题
- **Lean 4 + 形式化证明** 让 reward 完全客观，不依赖 LLM judge

### 1.2 市场规模

| 维度 | 数字 | 备注 |
|---|---|---|
| Epoch AI Frontier Math 总成本估算 | **$300K-1.5M** | 300 题 × $1-5K |
| Mercor 数学 RL 时薪 | **$200/hr** for PhD math | 公开招聘 |
| Anthropic Math RL Trainer 全职 | $300K+/年 | LinkedIn |
| **三大 lab 每年数学训练数据预算估算** | **$50-200M/年** | 估算 |
| Mercor / Surge "math RL" track 月营收估算 | $5-15M | 推算 |
| 已花钱证据 | Epoch AI 实际付出 + Mercor / Anthropic 招聘 + AlphaProof 团队 ~30 人 | 公开 |

**TAM 估算**：math RL data 在所有 RL data 里大约占 15-25%（推算自 DeepSeek R1 / o-series 训练 mix），全行业 RL data $1-3B → math RL data **$150M-750M/年**（2026），可能 **$500M-2B/年**（2028）。

> 比 RL Env / Computer-Use TAM 小 3-5×，但**A1 完美**（Lean kernel）+**A3 天然去中心化**，是最适合做 first-principle 验证的 idea。

### 1.3 为什么去中心化在这里**真的有优势**

1. **PhD 数学家全球分布**：
   - 俄罗斯 / 印度 / 中国 / 东欧 / 伊朗 PhD 数学家供给远比湾区多
   - 中心化 contractor model 招他们成本高（签证、合同、税）
   - Permissionless 子网 = 直付 token，绕过这些摩擦
2. **细分领域专家**：
   - 拓扑、数论、代数几何、组合、PDE、概率... 每个领域只有几百个真正能出 frontier 题的人
   - 单一 vendor 无法覆盖所有子领域；Bittensor 的多 miner = 多专业匹配
3. **Lean 4 verification 是去中心化的完美 reward**：
   - 数学家身份去中心化无关，**产物的客观性 100%**
   - 这是 Bittensor 历史上最干净的 A1 ✅

### 1.4 竞品全景

**链下中心化**

| 玩家 | 模式 | 弱点 |
|---|---|---|
| **Epoch AI** | 60 数学家众包，$1-5K/题 | 产能上限 60 人 |
| **Mercor** | PhD 数学家 contractor | math 是次要 vertical，分散 |
| **Surge AI** | 通用 contractor | math 不专精 |
| **Anthropic in-house** | 自招 Math RL Trainer | 上限低（~10 人）|
| **OpenAI Project Mercury / Stagecraft** | Handshake 招学术 PhD | 数学是数千 contractor 中的一个分支 |

**学术 / 开源**

| 项目 | 做什么 | 不能替代我们 |
|---|---|---|
| mathlib (Lean 4) | 形式化数学库 | 静态定理库，非"出新题" |
| miniF2F | 公开形式化评测 | 488 题，已半饱和 |
| PutnamBench | Putnam 形式化版 | 静态 |
| DeepMind AlphaProof | 自研，IMO 2024 4/6 题 | 不开源、不卖数据 |
| OpenAI / xAI 数学 RL | 内部 | 不卖 |
| Frontier Math (Epoch) | 上面说过 | 我们的 timing 锚点 |

**链上 Bittensor 内部**：SN120 Affine（多 task RL eval，评估机制可借鉴）、SN1 Apex（推理服务）—— **没有专门数学题供给子网**。

**为什么至今没人在 Bittensor 做**：(1) 既懂前沿数学又懂 Lean 4 的人全球可能 < 5000 人；(2) 冷启动需要私有 held-out frontier-math eval；(3) Lean 4 翻译效率低；(4) 很多人不知道 math RL 预算这么大。**这些都有 workaround**（见 §3 / §4）。

### 1.5 关键 Gap

**市场缺的是"frontier-difficulty + 形式化可验证 + 持续供给"的数学题**。Epoch AI 受限于 60 数学家；Mercor/Surge 通用 contractor 不专精 math；mathlib 是静态库不是出题；实验室自营 trainer pool 上限低。

**我们的 niche**：(1) Token 激励的全球 PhD 供给；(2) Lean 4 强制保证 A1 客观性；(3) diversity bonus 鼓励冷门子领域（PDE / 代数几何 / 高维几何）；(4) 频率高于 Epoch AI 的"季度大批量发布"。

---

## 2. 这个子网做什么（WHAT）

### 2.1 战略选择：通用 vs 垂直

**A. 通用形式化数学**：Lean 4 覆盖所有数学子领域，但不同领域 verifier setup 略有差异。

**B. 垂直深做候选**

| 垂直 | 客户 | Verifiability | 推荐度 |
|---|---|---|---|
| **olympiad-style 难题（IMO/Putnam 风格）** | OpenAI o-series / Anthropic / Gemini reasoning | Lean 4 全自动 | ⭐⭐⭐⭐⭐ |
| **research-level math（Frontier Math Tier 4 风格）** | Anthropic / DeepMind | Lean 4 全自动 | ⭐⭐⭐⭐⭐ |
| **applied math / numerical** | 制药 / 量化基金 | 难形式化 | ⭐⭐ |
| **auto-formalization（自然语言→Lean）** | DeepMind AlphaProof | 需要 dual-verifier | ⭐⭐⭐ |

### 2.2 推荐切入：olympiad + research-level，跨子领域

number theory / algebra / topology / combinatorics / analysis。架构上多 track 设计，每 track = (subject_area, base_model, held_out_eval, rl_recipe)。先发布 5 个 reference track（每子领域一个），社区治理增加。

---

## 3. 机制如何工作（HOW）

### 3.1 Reward 设计原理 — 三层关卡

> **Layer 1 Lean kernel verification**（数学绝对真理）→ **Layer 2 Frontier-model 难度 gate**（防灌水低难度）→ **Layer 3 Distillation training value**（防"难但训不出能力"的孤岛题）

用自然语言描述 validator 的三层处理：

1. **Layer 1 — Lean kernel 验证**
   - 把矿工提交的 `proof.lean` 在沙盒里过 Lean kernel（mathlib import 必须在 allow-list）
   - 失败 → 0 分；成功 → 进下一关
   - ✅ 这一关给出的是"数学严格为真"的布尔信号
2. **Layer 2 — 难度 gate**
   - 拉取本季 frontier model 池（如 o3 / Claude 4 Opus / Grok 3 / Gemini 2.5 Pro）
   - 每个模型尝试 8 次（pass@8），任意一个能得到 canonical answer → 题太简单，0 分
   - hash(statement) cache 跨 validator 复用，避免重复跑 API
3. **Layer 3 — distillation training value**
   - 用矿工这 epoch 的题 batch（通常 20-50 题），在冻结 Qwen2.5-Math-7B 上跑 GRPO 200 步
   - eval on 私有 held-out split (FrontierMath-private + AIME-2027-private + miniF2F-private)
   - delta = post − pre，即 reward 信号
4. **多样性 bonus + 反作弊**
   - subject_area 分布对比 recent_global，冷门子领域加权
   - embedding 相似度 + Lean proof structure hash 做 near-duplicate 检测
   - statement 与 held-out 做 leak 检测；检测到即 0 分
   - 改写 mathlib / Putnam 已知题 → 部分扣（10% delta）

**为什么 game-proof**：

| 攻击方式 | 失败原因 |
|---|---|
| 假 Lean proof | Lean kernel 直接拒，0 分 |
| 简单题 + 真 proof | Layer 2 frontier-model gate 拒，0 分 |
| 抄已知题（mathlib / Putnam / olympiad） | problem_db near-duplicate 检测 |
| "难但训不出能力"的孤岛题 | Layer 3 delta ≈ 0 |
| 在题面里植入 held-out 答案 | leak 检测 |
| GPT-5 自动批量出题 + proof | Lean 通过率低 + diversity 限制 |
| 重复刷主流领域 | diversity bonus 让冷门领域边际 reward 高 |

**最硬的防线**：**Lean kernel + frontier-model 难度 gate + distillation delta** 三重缺一不可。

### 3.2 Miner ↔ Validator 完整交互路径

**矿工侧（off-chain）**

```
T0  ─ 注册：stake α，获 UID + hotkey
T1  ─ 安装 Miner SDK：Lean 4 toolchain + mathlib (allow-list 版本)
T2  ─ 拉 task：当前 epoch 的 (subject_area_target, frontier_snapshot_id)
        - subject_area_target = "topology" / "number theory" / ...
        - frontier_snapshot_id = 当季 frontier model 池版本（决定难度 gate）
T3  ─ 出题 + 写 Lean proof（可能 PhD 数学家 + Lean expert 配对）
T4  ─ 本机预 check：Lean kernel local run 通过
T5  ─ 上传 problem bundle 到 IPFS
        - statement.md + proof.lean + canonical_answer + metadata
T6  ─ on-chain commit (UID, CID, content_hash, tempo_id)
```

**频率**：单题门槛高，每 tempo 1-5 题 / miner（vs CU 的 batch 模式）。

**Validator 侧（每 tempo 一轮）**

```
V0  ─ pull：本 tempo 所有 submissions
V1  ─ Layer 1 Lean kernel verify (~5-30 sec / 题)：
        sandbox + timeout；mathlib import 必须在 allow-list；失败 → 0
V2  ─ Layer 2 Frontier model 难度 gate (~10-30 sec / 题，cache 命中秒级)：
        跑 4 frontier models × 8 attempts (pass@8)
        任一解出 → 题太简单 → 0
        cache: hash(statement) → 已知结果（跨 validator 复用）
V3  ─ Layer 3 Distillation eval (~30-60 GPU-min / batch)：
        load Qwen2.5-Math-7B (frozen)
        GRPO 200 steps，seed=epoch_seed
        eval on FrontierMath-private + AIME-2027-private + miniF2F-private
        delta = post - pre
V4  ─ Layer 4 diversity bonus：
        比对 recent_global 的 subject_area 分布；冷门子领域加权
V5  ─ 反作弊 final：
        statement_leaked check；near-duplicate check（embedding + Lean proof structure hash）
V6  ─ weight vector → on-chain → Yuma 聚合 → emission
```

**客户侧**

```
C0  ─ 实验室订阅 (OpenAI o-series / Anthropic / xAI / DeepMind)
        月度 problem feed (top-K 按 subject_area 分类)
C1  ─ 通过 marketplace 合约付 USDC/TAO
C2  ─ 解密授权：problem statement + Lean proof + canonical answer
C3  ─ 收入回流：buyer 付款的 X% 转 emission pool，加权进下 tempo reward
```

### 3.3 关键设计要点 + Validator 成本

| 设计 | 理由 |
|---|---|
| **三层关卡严格按顺序** | Lean → 难度 → distillation；前面便宜后面贵，剪枝降本 |
| **Frontier model snapshot 季度更新** | model 进步后旧题"变简单"自动淘汰 |
| **Held-out eval 私有 + 季度轮换** | 防过拟合 |
| **mathlib import allow-list** | 防矿工 import 过宽的库直接 trivialize |
| **Subject area diversity bonus** | 防全网只刷 number theory |
| **Validator 分成 ≥ 41%** | RL training 成本 + Lean kernel cost |

**Validator 成本估算**（单题）：

- Lean kernel check ~5-30 sec
- 4 frontier model × 8 attempts ~$5-15 API（或 ~30 GPU-min self-host）
- Qwen2.5-Math-7B GRPO 200 step + held-out eval ~30-60 GPU-min

总：单题 ~1 GPU-hour + ~$10 API。100 miner × 1h × 64 validator = **6400 GPU-hour / tempo + $64K API / tempo**。

**降本路径**：
1. **批 distillation**：一 epoch 多题一起 RL，摊销
2. **frontier model gate cache**：相同题 hash 不重复跑（实际 ~$10K / tempo）
3. **验证集分片**：validator 不必每个都跑全 held-out
4. **self-host DeepSeek-Math / Qwen-Math 大版本**作为 gate 模型，降到 GPU 成本

### 3.4 收入回流

- 实验室订阅 "top-K miner 的题流" → 卖给 OpenAI / Anthropic / xAI math RL 团队
- 按月或按 token 计费
- 收入按 validator stake + miner 贡献分成
- 学 [[子网解剖/SN71 - Leadpoet|Leadpoet]] 收入绑定模式

---

## 4. 风险 + Devil's Advocate（RISK）

### 🔴 致命级

**DA1**：*"DeepMind AlphaProof 路线 12-18 个月成熟 —— 自动 generation + auto-formalization 替代人类出题，整个 supply side 消失。"*

**Defender**：
- AlphaProof 自己也承认"题目设计"和"证明"是分开的两个能力
- AlphaProof IMO 2024 用的题是人类出的；解题强但不是出题强
- 即使自动化生成进步，"frontier 难度 + 训练有用"双约束下人类品味仍稀缺
- 架构上对 hybrid (auto-gen problem + human refinement) 同样适用

**DA2**：*"Lean expert + frontier math PhD 重叠 < 5000 人，supply 物理上不够撑起 liquid market。"*

**Defender**：
- 不要求一人双角色：dual-role bounty（数学家 + Lean expert 各自拿 reward 切分）
- mathlib community 已有 ~500 active contributors，可被激励
- LeanDojo 训练语料让数学家学 Lean 门槛降低
- 长期看 5000 → 50000（AI 加速 Lean 学习）

### 🟠 严重级

**DA3**：*"单题 distillation delta 是 noise——单 problem 训不出可测量的 model 能力差。"*

**Defender**：
- 不做 per-problem reward，做 batch reward (N=20-50 题 / epoch)
- 多 validator + 多 seed 平均（Yuma 自带 denoising）
- DeepSeek R1 论文展示了 small-batch RL signal 在 math 上是可分离的

**DA4**：*"OpenAI 资助 Epoch AI 扩到 600 数学家，把我们 squeeze out。"*

**Defender**：
- 600 数学家 < permissionless global PhD pool（俄罗斯 / 印度 / 东欧 / 伊朗）
- contractor 单价 $1-5K/题 vs token reward 经济效率不同
- partnership model 可能更好：本子网作为 Epoch 的 production layer

**DA5**：*"Held-out 私有 eval 不可能 —— Frontier Math 本身只有 300 题，没法藏一半。"*

**Defender**：
- rolling window：每月公开 N 题，留 N 题做 held-out（季度轮换）
- 与 Epoch 谈 license：付费拿 private subset 做 held-out
- 自建：联合 5-10 PhD 出 100 题做 v0 held-out（成本 $300K，可承受）
- AIME-2027/2028 等 newly-released benchmark 自动续上

**DA6**：*"TAM $150M-2B/年 比 RL Env / CU 小 3-5×，开子网 lock cost 不划算。"*

**Defender**：
- 仍是 5-10× 子网 lock cost
- 战略价值 > 财务价值：A1 完美的 reward 设计是 protocol credibility 来源
- 与其他 4 个姊妹 idea 共享技术栈摊销

### 🟡 可控级

**DA7**：*"Frontier model gate 跑 API 成本 = $10/题 × N miner × 64 validator = 不可承受。"*

**Defender**：
- shared cache by hash(statement)：相同题不重跑
- gate 结果 deterministic，全网 validator 复用
- 实际 ~$10K / tempo（vs $64K 朴素估算）
- self-host DeepSeek-Math / Qwen-Math 大版本作为 gate 模型，降到 GPU 成本

**DA8**：*"数学题版权 —— olympiad 出版商 / 杂志题被改写有法律风险。"*

**Defender**：
- 严格只接受 original problem（miner 自己创作）
- provenance attestation：miner 签 "non-derived from copyrighted material"
- mathlib / Putnam 类公开题：明确标注，部分扣分

**DA9**：*"Lean 4 翻译瓶颈 —— 好题但没人能形式化。"*

**Defender**：
- dual-role bounty：数学家出题 + Lean expert 翻译各拿一半
- mathlib community 激励作为 side income
- LeanDojo 语料让 Lean 学习曲线缩短

### 🟢 轻微级

**DA10**：*"GPT-6 解了 90% Frontier Math，难度 gate 变 < 5% 通过率，子网瘫痪。"*

**Defender**：
- 难度只升不降，理论上数学难题无限
- gate 自动 calibrate：本季模型解出 80% → 提高门槛到下一 tier
- frontier math 永远 frontier，是定义而非现状

**DA11**：*"Lean 4 可能被 Lean 5 / 其他证明助手替代，技术债。"*

**Defender**：
- Lean 4 mathlib 是当前 critical mass，2026-2030 不太可能被替代
- 即使替代：proof check 是 commodity 接口，可换底层
- 架构上 verifier 可插拔

---

## 5. 11 条金标准评分（SCORE）

| 条 | 状态 | 说明 |
|---|---|---|
| **A1. 客观打分** | ✅✅✅ | Lean kernel = 数学绝对真理；Bittensor 历史最干净 reward |
| **A2. 作弊空间小** | ✅ | proof 假必失败 + 难度 gate + leak detection |
| **A3. 去中心化必须** | ✅ | 全球 PhD 数学家分布 + 子领域多样性 |
| **B4. 真实付费方** | ✅ | OpenAI / Anthropic / xAI / DeepMind math RL 团队 |
| **B5. TAM** | ⚠️ | $150M-2B/年，比 RL Env / CU 小 3-5× |
| **B6. emission 外现金流** | ✅ | 实验室订阅 problem feed |
| **C7. Validator 成本** | ⚠️ | Lean check + frontier API + RL train，单题 ~1 GPU-hour |
| **C8. Reward latency** | ✅ | 单题 < 1h |
| **C9. 冷启动** | ✅ | Frontier Math + miniF2F + PutnamBench 公开题做 v0 held-out |
| **D10. 大厂不愿做** | ✅ | Epoch AI 太小做不大；contractor 模型贵 |
| **D11. GPT-5 做不到** | ✅ | GPT-5 写的题前面就被难度 gate 卡掉 |

**最大风险点：B5 TAM 不如 1/3，C7 成本，以及 Lean expert 供给瓶颈**。

---

## 6. 与姊妹 idea 的关系（FAMILY）

| | Reasoning Trace Marketplace | **Frontier Math Problem** |
|---|---|---|
| 矿工产出 | 通用 reasoning trace（含错误尝试 + 修正）| 数学题 + 形式化 proof |
| 验证 | 答案 verifier（多元）+ distillation | Lean kernel + 难度 gate + distillation |
| 客户用法 | SFT 蒸馏 reasoning model | RL 训 frontier reasoning model |
| 数据形态 | 过程 (CoT trace) | 题目本身 + 标准答案 |
| 重叠度 | **互补**：trace 是"过程"，problem 是"题源" ||

**两者完美互补**：Reasoning Trace 提供"模型如何想"的范例；Frontier Math Problem 提供"未饱和的难题源"；frontier lab 同时需要两者。

---

## 7. 下一步（ACTION，推进到 L3 PoC）

- [ ] **PoC：单 validator + 5 miner 跑通**
  - Base model: Qwen2.5-Math-7B
  - Held-out: Frontier Math 公开 30 题 + miniF2F 50 题
  - 矿工先用 Putnam 形式化版做 trace 上传
  - 验证 GRPO 200 step + held-out eval 能在 < 60 min 跑完
- [ ] **Lean 4 工具链集成**
  - Lean kernel sandbox（防恶意 import / 长 proof timeout）
  - mathlib 版本管理（allow-list）
  - Lean → 自然语言 statement 标准化 (LeanDojo 风格)
- [ ] **Frontier model gate 实现**
  - API 集成：OpenAI / Anthropic / xAI / Google
  - Self-host 备选：DeepSeek-Math / Qwen-Math 大版本
  - 难度 gate 阈值校准
- [ ] **Held-out 私有题集采购**
  - 与 Epoch AI 谈合作可能（如 Frontier Math Tier 4 私有部分授权）
  - 自建：联合 5-10 数学家小批量出题做 v0
- [ ] **客户访谈**
  - OpenAI o-series team / Anthropic post-training math lead / xAI Grok math RL / DeepMind AlphaProof team
- [ ] **Lean expert 招募策略**
  - 与 Lean community (mathlib maintainers) 沟通
  - PhD 数学家 + Lean expert 配对激励（双角色奖励切分）
- [ ] **vs Epoch AI 定位 one-pager**

---

## 8. 参考（REF）

### 关键产品 / 论文
- [Epoch AI Frontier Math (2024-11)](https://epoch.ai/frontiermath)
- [DeepMind AlphaProof IMO 2024 (2025)](https://deepmind.google/discover/blog/ai-solves-imo-problems-at-silver-medal-level/)
- [DeepSeek-R1 paper (2501.12948)](https://arxiv.org/abs/2501.12948)
- [Qwen2.5-Math-7B (HuggingFace)](https://huggingface.co/Qwen/Qwen2.5-Math-7B)

### Lean 4 生态
- [Lean 4 official](https://lean-lang.org/)
- [mathlib 4](https://leanprover-community.github.io/mathlib4_docs/)
- [LeanDojo (NeurIPS 2023)](https://leandojo.org/)
- [miniF2F evaluation set](https://github.com/openai/miniF2F)
- [PutnamBench](https://github.com/trishullab/PutnamBench)

### 市场 / 竞品
- [Mercor "Math RL" hiring](https://www.mercor.com/jobs)
- [OpenAI Project Mercury (BI 报道)](https://www.businessinsider.com/openai-project-mercury)
- [Anthropic Math RL Trainer 招聘](https://www.anthropic.com/jobs)

### Bittensor 相关
- [[Subnet Idea 3 - Reasoning Trace Marketplace]] —— 姊妹 idea，互补
- [[Subnet Idea 2 - Computer-Use Trajectory Marketplace]] —— 姊妹 idea
- [[Subnet Idea 5 - RL Environment Marketplace]] —— 姊妹 idea
- [[Subnet Idea 1 - 合成训练数据子网]] —— 姊妹 idea
- [[子网解剖/SN120 - Affine]] —— RL eval 机制参考
- [[子网解剖/SN71 - Leadpoet]] —— 收入回流模型
- [[设计约束 - Validator 成本与 UID 上限]]

---

## 返回

→ [[00 - 索引|子网 Brainstorm 索引]]
