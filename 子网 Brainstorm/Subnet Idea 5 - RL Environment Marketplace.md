---
title: RL Environment Marketplace
tags: [brainstorm, rl, agent-training, environments, ai-infra]
stage: L1
created: 2026-04-18
updated: 2026-04-18
rank: A 级（优先级最高）
---

# RL Environment Marketplace

> **一句话**：矿工提供可 RL 训练的 agent 交互环境（编程任务、浏览器操作、工具调用、科研仿真等），validator 用"agent 在 env 上训练后，在 held-out 任务上的表现提升"作为 reward signal。

---

## 0. 给小白的 5 分钟版

### 0.1 什么是 RL，什么是 RL environment

**RL（Reinforcement Learning，强化学习）** 是 AI 训练范式之一：
- 不是给"标准答案"（那是 SFT）
- 而是把模型/agent 放进一个**可交互环境**里，让它**试错**
- 做对了给奖励，做错了给惩罚
- 反复训练，让 agent 学到一个"高累积奖励"的策略

举个最直观的例子：
- 训练 AlphaGo → environment = 围棋棋盘 + 规则；agent 在里面下棋；赢了给 +1
- 训练 coding agent → environment = 一个 git repo + 任务描述 + unit test；agent 写代码；测试通过给 +1
- 训练 browser agent → environment = 浏览器 + 一个 web 任务；agent 操作；任务完成给 +1

**RL environment** 就是上面这种**给 agent 提供"可玩耍场地 + 自动评分"的程序**。

### 0.2 为什么 RL environment 突然变成稀缺资源

2024 年之前 AI 训练瓶颈是数据和算力。2024 之后变了：

```
2022-2024: 瓶颈 = 预训练数据      （Scale AI 崛起）
2024-2025: 瓶颈 = 人类偏好数据    （RLHF / Surge AI）
2025-2026: 瓶颈 = RL 环境         （Post-training with RLVR）
```

为什么？因为 OpenAI o1 / DeepSeek R1 证明了一件事：**只要有"可验证奖励"的环境，agent 就能通过 RL 大幅变强**（math RL, code RL, agent RL 都验证了）。

但**前沿 lab 缺环境**：
- DeepSeek R1 论文公开他们用了 **1800 个独特 env + 85,000 任务**
- Anthropic 公开承诺**未来一年在 RL env 上花 $1B+**
- Karpathy 名言："I am bullish on environments but bearish on RL specifically." —— 翻译：算法不缺，环境最稀缺
- Mechanize 招 RL env 工程师年薪 **$500K**

### 0.3 这个子网做什么

- **矿工**：写一个新 RL env（pip-installable，符合 Gymnasium 接口）上传
  - 例子：一个新颖的 coding 任务环境 / 一个真实 SaaS 工作流模拟 / 一个科研工具调用环境
- **Validator**：拿到 env 后做"训练价值"评估：
  1. 加载标准小 agent (e.g., Qwen3-7B)
  2. 在矿工 env 上 RL 训练 N steps
  3. 训完的 agent 在 **私有 held-out 任务套件** 上的表现 - 训前的表现 = delta
  4. delta 高 = 你的 env 真的训出了 generalizable 能力 = 高 reward
- **关键**：reward 不是看"agent 在你的 env 上能跑多高分"（那容易作弊），而是看"用你的 env 训完，agent 在别处变强多少"

### 0.4 为什么去中心化在这里有真实优势

中心化公司（Surge / Mercor / Scale）也在做 RL env，但有物理上限：
- Surge 121 人团队，一年最多产出几千个 env
- 单一 vendor 的 env 风格相对统一，缺少多样性
- **长尾领域**（小语种 CLI / 罕见 SaaS / 学术工具 / 行业垂直）他们 ROI 不够不愿做

Bittensor permissionless = 全球 1000+ 矿工独立设计 env，多样性是中心化做不到的。

### 0.5 术语速查

| 术语 | 一句话 |
|---|---|
| **RLVR** | Reinforcement Learning with Verifiable Rewards，DeepSeek R1 的核心配方 |
| **Gymnasium** | OpenAI Gym 的继任者，RL env 的标准接口（Farama 维护） |
| **Held-out task suite** | validator 私藏的、env 不知道的评测任务集 |
| **DeepSeek R1** | 2025-01 公开的开源推理模型，第一次公开 RL training 配方 |
| **Mechanize** | RL env 创业公司，年薪 $500K 招工程师 |
| **Prime Intellect Environments Hub** | "去中心化 RL env" 最大对手，500+ env，但是 grant 模式无 token 激励 |
| **Distillation-based reward** | "训练 → 测 delta" 这种 reward 范式（本子网核心） |

### 0.6 这是 [[Subnet Idea 1 - 合成训练数据子网]] / [[Subnet Idea 3 - Reasoning Trace Marketplace]] / [[Subnet Idea 2 - Computer-Use Trajectory Marketplace]] / [[Subnet Idea 4 - Frontier-Math Problem Marketplace]] 的姊妹 idea

5 个 idea 共享 **distillation-based reward** 模式，本 idea 负责 "agent 训练场" 这一块。

---

## 1. 为什么这件事值得做（WHY）

### 1.1 锚定事件：AI 训练瓶颈 2025-2026 的明确转移

```
2022-2024: 瓶颈 = 预训练数据 (Scale AI 崛起)
2024-2025: 瓶颈 = 人类偏好数据 (RLHF / Surge AI)
2025-2026: 瓶颈 = RL 环境 (Post-training with RLVR)
```

**证据链**：

1. **DeepSeek R1 论文公开**：训练时构建了 **1,800+ 个独特环境，85,000+ 任务**——前沿实验室"一次 RL 训练"的公开水位线 ([arXiv 2501.12948](https://arxiv.org/html/2501.12948v1))
2. **Anthropic 公开披露**：*"未来一年将在 RL 环境上投入超过 $1B"*（TechCrunch 2025-09）
3. **Karpathy 公开表态**：*"I am bullish on environments but bearish on RL specifically."*
4. **Dario Amodei (2026-02)**：*"Coding will be end-to-end automated in one or two years"*——前提是 verifiable tasks
5. **Mechanize 招聘数据**：RL env engineer 年薪 **$500K**

### 1.2 市场规模（硬数据）

| 维度 | 数字 | 来源 |
|---|---|---|
| Anthropic 一家公开承诺 | **$1B/年** RL env 预算 | TechCrunch 2025-09 |
| Surge AI 2024 营收 | **$1.2B**（已超 Scale AI）| Sacra |
| Mercor Series C 估值 | **$10B**, ARR $450M | CNBC 2025-10 |
| Mercor contractor 日支付 | **$1.5M/天** 给 30K+ 专家 | Contrary Research |
| Coding agent 市场 | Cursor $29.3B / Cognition $10.2B / 整体增长 350% YoY | AI Funding Tracker |
| 行业总 AI 训练数据年支出 | ~$1B/年/顶级实验室，预计 2027 达 $10B+ | HeroHunt |

**TAM 估算**：如果前四大实验室每年花 $1B 级别在 RL env 上，**2026-2028 这个市场 $10-30B/年**，去中心化能吃下 5-10% = **$500M-3B**。

### 1.3 为什么去中心化在这里真的有优势

Scale / Surge / Mercor 都在做 **高端定制**——帮 OpenAI 定制一批 env。但：
- 长尾领域（小语种 CLI、罕见 SaaS、特殊 API 调用、学术工具）他们不愿做——ROI 不够
- 多样性本身有价值，但中心化公司的团队风格相对统一
- 开源（Prime Intellect Hub）没有经济激励 → 长期可持续性存疑

**我们的 niche**：(1) Token 激励的多样性——1000 个独立矿工构造 env ≠ Surge 121 人团队做 1000 个 env；(2) 可验证训练价值；(3) Permissionless 接入。

### 1.4 竞品全景

**链下中心化**

- **Scale AI**：2025-06 Meta $14.3B 收购 49%；OpenAI/Google/xAI **立刻停合作**；正在重建 RL env 业务（伤兵）
- **Surge AI**：2024 营收 $1.2B（bootstrapped，121 人），新设 RL Environments 部门，发布 CoreCraft / EnterpriseBench（最大赢家）
- **Mercor**：$10B @ ARR $450M，3 万 contractor，日付 $1.5M；RL envs 是明牌 pitch（最快新贵）
- **Mechanize**：Nat Friedman / Daniel Gross / Karpathy 投，**和 Anthropic 直接合作**，年薪 $500K（RL 原生创业）
- **Deeptune**：2025 Q4 $43M Series A @ a16z 领投，NYC 企业工作流 RL env
- **Handshake AI / Invisible / Prolific / Sapien.io**：长尾；Handshake $125+/hr 招 STEM PhD，需求翻 3 倍

**链下开源/去中心化**

- ⚠️ **Prime Intellect**：Seed $5.5M + Series A $15M（Founders Fund / Menlo / Karpathy 天使）；发布 **Environments Hub**，已托管 500+ env，被定位为 "HuggingFace for RL envs"。**最直接的去中心化对标**——但他们**不用 token 激励**，纯 grant + 开源
- **Gymnasium / BrowserGym / WebArena / SWE-bench / GAIA / OSWorld / Terminal-Bench / AgentBench** —— env 开源生态
- 2025 新框架：AgentGym-RL / GEM / Open-AgentRL / prime-rl

**链上 Bittensor 内部**

| 子网 | 做什么 | 与本 idea 关系 |
|---|---|---|
| **SN62 Ridges AI** | 去中心化 SWE agent 市场 | **Agent 输出的竞争**，不是环境供给 |
| **SN120 Affine** | 矿工交模型，validator 在 subnet 选定的环境套件上评估 | **最接近的类比**——但环境是子网 owner 提供，不是矿工供给 |
| **SN64 Chutes** | Serverless GPU 推理 | 基础设施层，不重叠 |
| **SN9 / SN3** | 预训练 | 不重叠 |

**结论**：目前**没有任何 Bittensor subnet** 把矿工定位为**环境供给方**、用 held-out 任务表现作为 reward 的双边市场。

### 1.5 关键 Gap — 为什么没人在 Bittensor 做

1. **Validator 成本爆炸**：判断"这个 env 对训练真有帮助吗"需要**实际微调一个 frontier-ish 模型**——比跑 inference 贵 10²-10⁴ 倍
2. **Reward hacking 难防**：Berkeley RDI 2025 审计发现 **所有 8 个主流 agent benchmark 都可被近乎满分地 exploit**
3. **买方保密偏好**：四大实验室有 NDA 和直接关系
4. **团队门槛**：$500K 年薪的 RL env 人才被 Mechanize 抢走

**4 个壁垒真实存在，但都有 workaround**——见 §3 / §4。

**核心 Gap**：缺少"**多样化、长尾、可验证训练价值**"的 env 供给层。Scale/Surge/Mercor 做高端定制，长尾 ROI 不够；Prime Intellect Hub 没经济激励。

---

## 2. 这个子网做什么（WHAT）

### 2.1 战略选择：通用 vs 垂直

**A. 通用 "HuggingFace for RL envs with verifiable training value"**
- ✅ 叙事大，直接对标 Prime Intellect Hub
- ❌ 验证管线最复杂（多 track × 多 base model × 多 eval suite）
- ❌ Validator 成本爆炸

**B. 垂直深做候选**

| 垂直 | 付费方 | 可验证性 | 推荐度 |
|---|---|---|---|
| **Coding agent**（类似 SWE-bench 但更多样化）| Cursor/Cognition/Anthropic | 高（unit test / PR merge）| ⭐⭐⭐⭐⭐ |
| **Browser agent**（WebArena 升级）| Anthropic CU / OpenAI Operator | 中（DOM state diff）| ⭐⭐⭐⭐ |
| **Tool-calling / API agent** | 所有 B2B agent 公司 | 高（mock API response）| ⭐⭐⭐⭐ |
| **Scientific reasoning env（Lean / Isabelle / 实验 sim）**| 实验室 + 制药 | 高（formal proof）| ⭐⭐⭐ |
| **Robotics sim-to-real** | Figure / 1X / Physical Intelligence | 高（task success rate）| ⭐⭐⭐⭐ |
| **Financial / legal workflow** | Wall Street / law firms | 低（需要 human judge）| ⭐⭐ |

### 2.2 推荐切入：Coding agent env + Robotics sim-to-real 双 track

- Coding：市场最热（Cursor $29B、Cognition $10B）、验证最硬（unit test 自动）
- 机器人：和 [[Subnet Idea 1 - 合成训练数据子网]] 共享 GTM 和垂直壁垒

**架构**多 track（每个 track = 一个 (base_model, eval_suite, verifier)），先发布 2 个 reference track（Coding / Robotics），社区治理加新 track。

---

## 3. 机制如何工作（HOW）

### 3.1 Reward 设计原理 — Training-Value-Based Reward

**现有 benchmark 的根本缺陷**：Berkeley RDI 2025 审计——SWE-bench / WebArena / OSWorld / GAIA / Terminal-Bench / FieldWorkArena / CAR-bench **全部** 可被 exploit 到接近满分而**不真正解决任务**。原因：都在测 **"agent 在这个 env 上的分数"**，而不是 **"训练在这个 env 上，agent 变强了多少"**。

**我们的设计**：

> Reward ≠ agent 在这个 env 上能跑多高分
> Reward = **用这个 env 训练后，agent 在 held-out 任务池上的提升**

这直接解决 reward hacking：矿工构造的 env 必须真的**迁移到别的任务**上有用，否则 reward 为 0。和 [[Subnet Idea 1 - 合成训练数据子网]] 的 distillation-based reward **机制同构**。

**Validator 流程（自然语言描述，不用伪代码）**：

1. **Layer 1 — 安全 + 完整性**
   - sandbox 启动（Docker isolation）
   - static analysis（防 fork bomb / 网络逃逸 / fs 越界）
   - schema check：是否符合 Gymnasium 接口
   - env fingerprint：vs 已知 public env（Gymnasium / WebArena / ...）
   - 新颖性检查：检测到纯 rewrap → 0 分
2. **Layer 2 — Surrogate cheap eval** (~5-10 GPU-min)
   - 用 LoRA 跑 100 step quick fine-tune
   - quick delta 过低 → 淘汰
3. **Layer 3 — Full distillation eval** (~1-2 GPU-hour / miner)
   - load 冻结 Qwen3-7B (frozen, hash-pinned)
   - RL fine-tune 1000 steps，seed = epoch_seed（同 epoch 全网统一）
   - eval on track-specific held-out suite
   - delta = post - pre
4. **Layer 4 — diversity bonus**
   - 比对 other_recent_submissions_this_epoch，防单一矿工批量提交同类 env

**为什么这个 reward 是 game-proof 的**：

| 攻击方式 | 反制 |
|---|---|
| 重新包装 Gymnasium / WebArena | Env fingerprint 检测 + 禁用已知 public env |
| 复制其他矿工 env | Diversity bonus 自动惩罚相似 env |
| 构造"看起来难、实际是记忆题"的 env | held-out eval 的**迁移测试**会穿帮 |
| 在 env 里泄漏 held-out 答案 | Validator 逆向分析 env（检查是否包含 eval 关键词）|
| 构造让 base model 退化的 env（negative delta）| 只奖励正 delta，负 delta 直接 0 分 |
| Sybil attack：多账户批量提交 | Yuma stake-weighted |
| 串通 validator | Yuma 机制 + train seed 统一让协调更难 |
| 在 env 里植入恶意代码 | Sandbox + static analysis |

**最硬的防线**：reward 锚定"**迁移到 held-out 任务上的提升**"——矿工必须真的产出对训练有帮助的 env，没法伪造。

### 3.2 Miner ↔ Validator 完整交互路径

**矿工侧**

```
T0  ─ 注册：stake α → UID + hotkey
T1  ─ 开发 RL env：Gymnasium-compatible Python package
        - reset() / step(action) / render() 标准接口
        - 必须自带 reference task + reward function
T2  ─ 本机 sandbox 测试：env 能 instantiate + 跑 100 step 不崩
T3  ─ 打包：pip-installable wheel + Dockerfile (如需要)
T4  ─ 上传 IPFS / 私有 registry
T5  ─ on-chain commit (UID, env_CID, manifest_hash, track_id)
        - track_id 决定 base_agent + held_out 套件
```

**频率**：env 是高复杂度产物，每 tempo 0-3 个 / miner（迭代版本而非 batch）。

**Validator 侧**

```
V0  ─ pull：本 tempo 所有 env submissions
V1  ─ Layer 1 安全 + 完整性：
        sandbox 启动 (Docker isolation)
        static analysis（fork bomb / 网络 / fs 越界）
        schema check：Gymnasium 接口
        env fingerprint vs 已知 public env
        失败 → 0 分
V2  ─ Layer 2 Surrogate cheap eval (~5-10 GPU-min)：
        LoRA 跑 100 step quick fine-tune
        quick delta 过低直接淘汰
V3  ─ Layer 3 Full distillation eval (~1-2 GPU-hour / miner)：
        load Qwen3-7B (frozen, hash-pinned)
        RL fine-tune 1000 steps，seed=epoch_seed
        eval on track-specific held-out suite
        delta = post - pre
V4  ─ Layer 4 diversity bonus
V5  ─ weight vector → on-chain → Yuma → emission
```

**客户侧**

```
C0  ─ AI lab / agent 公司 (Anthropic / OpenAI / Cursor / Cognition) 订阅
C1  ─ 选 track + 付费购"top-K env 训练权"
C2  ─ 拿到加密 env package + 训练用 license
C3  ─ 收入回流 emission pool
```

### 3.3 关键设计要点 + Validator 成本

| 设计 | 理由 |
|---|---|
| **Track 多样化 + 轮换** | 防矿工只优化单一任务；每 N epoch 轮换 track |
| **Train seed 统一** | 同 epoch 内 validator 用相同训练 seed，保证可比 |
| **held-out eval 私有 + 轮换** | 防过拟合 |
| **Base model frozen checkpoint** | 所有 validator 使用同一 checkpoint，保证可复现 |
| **Env fingerprint + 禁用公开 env** | 防直接 rewrap Gymnasium / WebArena |
| **Sandbox 安全检查** | env 本质是可执行代码，必须 sandbox |
| **Validator 激励加码** | 评估成本高，validator 分成应 ≥ 41% |

**Validator 成本估算**：

- Base 7B model + 1000 RL steps ≈ **~1-2 GPU-hour on A100**
- 100 miner / tempo × 1.5h ≈ **150 GPU-hour / tempo**
- 全网 64 validator × 150 GPU-hour = **9600 GPU-hour / tempo**

**大规模成本。优化方向**：
1. **代理评估**（cheap surrogate）：LoRA 快速微调，不做完整训练
2. **分层评估**：validator 先做便宜筛选，top-k 才上完整训练
3. **分片 validation**：每个 validator 只评 subset miner，用 Yuma 聚合
4. **小模型 base**（1.5B 而非 7B）降低成本一个数量级

### 3.4 收入回流（学 Leadpoet）

- 客户（AI lab、agent 公司）付费买 "top-K env 的训练权" 或 "定制 track"
- 收入按 validator stake + miner 贡献分配
- 长期把真实付费纳入 reward 加权 → 真需求子网

---

## 4. 风险 + Devil's Advocate（RISK）

### 🔴 致命级

**DA1**：*"Validator GPU 成本是普通子网 100-1000×，第一天就经济死。"*

**Defender**：
- LoRA + surrogate stage + 分片 → 实际成本 5-10× 而非 100×
- Validator 分成 ≥ 41%
- 已有先例：SN9 (IOTA) / SN3 (Templar) 跑预训练，单 validator 月 GPU 成本五位数仍可持续
- 关键路径：先 PoC 验证 Qwen3-1.5B + 1000 step RL + eval 总耗 < 60 min

**DA2**：*"Prime Intellect Environments Hub 已有 500 env + 顶级 VC + Karpathy 站台 — 用户根本不需要 token，subnet 没有存在理由。"*

**Defender**：
- Prime Intellect 用 grant 模式，runway 有限（$15M Series A 烧 2-3 年）
- token 是 perpetual incentive，长期 supply 更稳
- 本子网 differentiator：**reward 锚定 distillation delta**，Prime Intellect 是 grant decision（主观）
- 重叠 ≠ 替代：Prime Intellect 偏 academic / community，本子网偏 production-grade env for paid offtake

**DA3**：*"Anthropic / OpenAI 不会从 public chain 拉数据 (NDA, IP, 监管)。"*

**Defender**：
- 同 [[Subnet Idea 2 - Computer-Use Trajectory Marketplace#4. 风险 + Devil's Advocate（RISK）|CU 子网 DA1]] 答案：commit-reveal + buyer-locked + 私有 endpoint
- 链上先例：SN1 / SN64 已服务企业客户

### 🟠 严重级

**DA4**：*"Reward hacking — Berkeley RDI 2025 证明 8 个主流 agent benchmark 全部可被 exploit 到接近满分。"*

**Defender**：
- 那些 benchmark 是"agent 在 env 上跑分"——静态目标
- 本子网 reward 是"用 env 训完后 agent 在 held-out 上提升"——动态目标，game 难度高一个数量级
- 最硬防线：迁移评估 + 多 track 轮换 + held-out 私有

**DA5**：*"Base model drift — 每次升级 base agent 历史 env reward 全部 reshuffle，治理崩。"*

**Defender**：
- track 版本化：v1 base = Qwen3-7B 永远不变，新 track v2 = Qwen4-7B 并行
- 旧 track 渐进 deprecate（2 季度衰减）
- on-chain governance vote 决定新 track 启用

**DA6**：*"Mechanize 年薪 $500K 招的 RL env 工程师 vs 随机 miner 平均水平，质量差 10×，下游买家不愿同价。"*

**Defender**：
- distillation reward 不看工程师 salary，只看 delta；自动分层定价
- top-1% miner 完全可能是 Mechanize 跳槽出来 / moonlighting
- 长尾 env（小语种 CLI / 罕见 SaaS）是 Mechanize 不愿做的

**DA7**：*"中心化巨头反应速度快 —— Surge CoreCraft 几个月推出，Mercor 现金流足够。"*

**Defender**：
- Surge / Mercor 是中心化 vendor，他们填不了"长尾 + permissionless + token 激励"的生态位
- 数据泄露（Mercor 2026-04）给客户迁移 window
- 短期可能他们拿到大合同，长期 token 激励的持续供给更稳

### 🟡 可控级

**DA8**：*"Sybil — 一个团队跑 50 miner 提交相似 env 灌票。"*

**Defender**：
- stake-weighted Yuma + diversity penalty 双层
- env fingerprint + perceptual hash
- 经济不划算：50× stake 成本 vs 1× emission

**DA9**：*"Validator 如果 cache base agent eval 结果，就给 miner 留了攻击面（针对 cache 的 known baseline 攻击）。"*

**Defender**：
- cache 只对 base baseline，不对 fine-tuned model
- epoch_seed 每 tempo 不同，过拟合 cache 无效

**DA10**：*"法律 / IP — Bartz v. Anthropic + 矿工 env 可能 wrap 版权软件/ToS-限制网站。"*

**Defender**：
- miner 自带 TOS-allowlist，违规个人责任
- Bartz v. Anthropic 已有训练 fair use 先例
- 架构上可以过滤已知敏感 env

### 🟢 轻微级

**DA11**：*"env 里植入恶意代码（fork bomb / 加密挖矿）。"*

**Defender**：
- Docker isolation + cgroup limits + 网络隔离 + 静态扫描
- 这是 well-trodden DevOps 问题，不是新风险

**DA12**：*"如果 RL 范式被 SFT-only / DPO-only 替代，整个子网失效。"*

**Defender**：
- 概率低：DeepSeek R1 / o-series / AlphaProof 都验证 RL 不可替代
- 即使转向：env 仍可作为 SFT 数据源（rollout-based dataset generation）

---

## 5. 11 条金标准评分（SCORE）

| 条目 | 状态 | 说明 |
|---|---|---|
| **A1. 客观打分** | ✅ | held-out delta 是数字 |
| **A2. 作弊空间小** | ⚠️ | 比 SWE-bench 好，但仍需测试；最硬防线是迁移评估 |
| **A3. 去中心化必须** | ✅ | 长尾多样性是中心化做不到的 |
| **B4. 真实付费方** | ✅ | Anthropic $1B 预算明确；Cursor/Cognition/xAI 付费可能 |
| **B5. TAM** | ✅ | 市场 $10-30B/年，取 5-10% 即 $500M-3B |
| **B6. emission 外收入** | ⚠️ | 需要设计客户 → validator/miner 的付费回流（学 Leadpoet）|
| **C7. Validator 成本** | ❌ | **最大技术风险**；需设计分层/代理评估降本 |
| **C8. Reward latency** | ⚠️ | 单次 eval 1-2h，可以接受但紧张 |
| **C9. 冷启动** | ⚠️ | 第一批 held-out eval 从哪来？可用公开 benchmark 做 MVP |
| **D10. 大厂不愿做** | ⚠️ | Scale/Surge/Mercor 都在做——但我们占"长尾 + 多样性"niche |
| **D11. 简单 prompt 做不到** | ✅ | 100 行 Python + GPT-5 绝对做不出 1000 个 env |

**重大红旗：C7 validator 成本**。这是上线前必须先用 PoC 验证的。

---

## 6. 与姊妹 idea 的关系（FAMILY）

本 idea 和 [[Subnet Idea 1 - 合成训练数据子网]] **高度同构**：

| | 合成训练数据子网 | RL Environment Marketplace |
|---|---|---|
| 矿工产出 | 合成数据集 | RL 环境 |
| Validator 流程 | 训 model → 在 held-out 测试集评估 | 训 agent → 在 held-out 任务评估 |
| Reward signal | 下游模型准确率提升 | 下游 agent 任务提升 |
| 垂直切入 | 机器人 sim-to-real | Coding / Robotics |
| 主要对手 | Scale AI / Surge | Scale AI / Surge / Mercor / Mechanize / Prime Intellect |
| 最大技术风险 | Validator 训练成本 | Validator 训练成本（更严重）|

**战略含义**：
- 可以合并成一个更大的"Decentralized AI Training Infrastructure"子网
- 或者先做 RL Env 因为 timing 更好（2025 刚起）
- 或者组合拳：先做合成数据子网作为 wedge，预留 RL env 扩展点

与 [[Subnet Idea 3 - Reasoning Trace Marketplace]] / [[Subnet Idea 2 - Computer-Use Trajectory Marketplace]] / [[Subnet Idea 4 - Frontier-Math Problem Marketplace]] 互补：五者同构 distillation-based reward，载体不同。

---

## 7. 下一步（ACTION，推进到 L2）

- [ ] **PoC：单 validator 单 miner 的 training-value loop 跑通**
  - 选定 base model（Qwen3-1.5B 或 Llama-3.2-3B）
  - 用 1-2 个公开 env（如 MiniHack / Crafter）
  - 验证"1000 step RL train + eval delta"能在 < 60 min 跑完
- [ ] **成本表**：估算完整 subnet 下每个 validator 的月度 GPU 开销
- [ ] **Env 编程接口设计**：矿工提交什么格式？pip package? Docker image? Gymnasium-compatible API？
- [ ] **第一轮客户访谈**：找 3-5 个 agent 公司 ML 工程师聊 RL env 痛点
  - 优先名单：Cognition、Cursor、Anthropic Agent team、xAI、Essential AI
- [ ] **法律/IP 评估**：矿工供给 env 中版权内容的责任模型
- [ ] **vs Prime Intellect 定位**：写一页 competitive one-pager 明确差异化

---

## 8. 参考（REF）

### 关键新闻/报告
- [TechCrunch — Silicon Valley bets big on environments to train AI agents (2025-09)](https://techcrunch.com/2025/09/21/silicon-valley-bets-big-on-environments-to-train-ai-agents/)
- [Wing VC — RL Environments: Who Will Win the Training Layer by 2030](https://www.wing.vc/content/rl-environments-for-agentic-ai-who-will-win-the-training-verification-layer-by-2030)
- [SemiAnalysis — RL Environments and RL for Science](https://newsletter.semianalysis.com/p/rl-environments-and-rl-for-science)
- [Berkeley RDI — How we broke top AI agent benchmarks](https://rdi.berkeley.edu/blog/trustworthy-benchmarks-cont/)

### 竞品
- [Surge AI CoreCraft/EnterpriseBench blog](https://surgehq.ai/blog/rl-envs-real-world)
- [Mercor — Era of Evals](https://www.mercor.com/blog/welcome-to-the-era-of-evals/)
- [Prime Intellect Environments Hub](https://www.primeintellect.ai/blog/environments)
- [Mechanize announcement](https://www.mechanize.work/announcing-mechanize-inc/)

### 技术资源
- [DeepSeek-R1 paper](https://arxiv.org/pdf/2501.12948)
- [Gymnasium (Farama)](https://github.com/Farama-Foundation/Gymnasium)
- [AI agent benchmark compendium](https://github.com/philschmid/ai-agent-benchmark-compendium)
- [Dario Amodei interview (Feb 2026)](https://www.dwarkesh.com/p/dario-amodei-2)

### Bittensor 相关
- [[子网解剖/SN62 - Ridges AI]] — SWE agent 市场
- [[子网解剖/SN120 - Affine]] — 最接近的现有类比
- [[Subnet Idea 1 - 合成训练数据子网]] — 同构的姊妹 idea
- [[Subnet Idea 3 - Reasoning Trace Marketplace]]
- [[Subnet Idea 2 - Computer-Use Trajectory Marketplace]]
- [[Subnet Idea 4 - Frontier-Math Problem Marketplace]]
- [[设计约束 - Validator 成本与 UID 上限]]

---

## 返回

→ [[00 - 索引|子网 Brainstorm 索引]]
