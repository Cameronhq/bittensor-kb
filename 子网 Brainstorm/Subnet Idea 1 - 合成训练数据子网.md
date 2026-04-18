---
title: 合成训练数据子网
tags: [brainstorm, synthetic-data, dataset-distillation, ai-infra]
stage: L1
created: 2026-04-17
updated: 2026-04-18
---

# 合成训练数据子网

> **一句话**：矿工生成带标注的合成训练数据，validator 用"在合成数据上训练 → 在真实测试集上测准确率"作为 reward signal。

---

## 0. 给小白的 5 分钟版

### 0.1 什么是"训练数据"

AI 模型本质是一个函数 `f(x) = y`。你给它一张猫的图片 `x`，它输出 "cat" `y`。

要让模型学会，你得提前准备**几万到几亿对** (图片, 标签) —— 这就是训练数据。

数据从哪来？两条路：
- **真实数据 + 人工标注**（Scale AI / Surge / Mercor 的核心业务，年市场 $5B+）
- **合成数据**（用算法/模拟/AI 生成，再带上标签）

合成数据为什么吸引人：
- 标真实数据贵（医疗影像 / 罕见 corner case 一张几十美金）
- 长尾场景真实数据采集不到（机器人在家里摔跟头一万次）
- 隐私场景（病例 / 金融）不能直接用真实数据

### 0.2 合成数据的根本难题：怎么知道"合成的够不够好"

如果 AI 公司花钱买你的合成数据，最关心的不是"看起来真不真"，而是：**用它训出来的模型在真实场景能不能用**。

这就是 **dataset distillation**（数据集蒸馏）的核心思想：
> 一个数据集的价值 = 用它训出来的模型 - 不用它训出来的模型，在真实测试上的差距

### 0.3 这个子网做什么

- **矿工**：生成合成数据集（机器人 sim 数据 / 医疗合成影像 / 多语言 OCR 等），上传
- **Validator**：拿到数据后，跑标准训练流程：
  1. 用矿工的数据训练一个固定架构小模型（比如 ResNet18 / 小 BERT）
  2. 在 validator 私藏的真实测试集上测准确率
  3. 准确率高 = 你的数据 valuable = 高 reward
- **私有测试集** = validator 自己保留、矿工看不到的题目（防作弊核心）

### 0.4 术语速查

| 术语 | 一句话 |
|---|---|
| **Dataset Distillation** | 用一个小数据集"压缩"大数据集的训练价值 |
| **Sim-to-Real** | 在仿真环境产生数据，迁移到真实机器人 |
| **Held-out / private test set** | validator 私藏、矿工看不到的真实数据 |
| **Track** | 子网内的"赛道"，每个 track = (固定模型架构, 固定测试集, 固定训练 recipe) |
| **Isaac Sim / MuJoCo / Genesis** | 三大机器人物理仿真器 |
| **Gretel / Mostly AI** | 中心化合成数据 SaaS（主要做 tabular） |

### 0.5 这是 [[Subnet Idea 5 - RL Environment Marketplace]] / [[Subnet Idea 3 - Reasoning Trace Marketplace]] / [[Subnet Idea 2 - Computer-Use Trajectory Marketplace]] / [[Subnet Idea 4 - Frontier-Math Problem Marketplace]] 的姊妹 idea

5 个 idea 共享 **distillation-based reward** 模式，只是矿工产出物不同：
- 本 idea：合成 (input, label) 对
- RL Env：可交互训练环境
- Reasoning Trace：(question, CoT, answer) 三元组
- CU Trajectory：(screenshot, action, observation) 序列
- Frontier Math：(数学题, Lean 4 proof)

---

## 1. 为什么这件事值得做（WHY）

### 1.1 核心 thesis

ML 行业最稳定的瓶颈不是模型，是**带标注的训练数据**。Scale AI 估值百亿、人工标注市场每年数十亿——这是有真金白银的痛点。

但目前 Bittensor 上做合成数据的子网都是**垂直 + 简单评分**，没人做：

> **通用合成数据基础设施 + 用 dataset distillation 思路做 reward**

这是真正的 incentive innovation：reward 锚定在"训出来的小模型在真实数据上的准确率"，矿工**没法骗**——除非他们真的产出了高质量带标数据。

### 1.2 为什么去中心化在这里真的有优势

1. 数据**多样性**是合成数据质量的决定性因素 → 多个独立矿工 > 单一中心化提供方（Bittensor 罕见的"原生优势"场景）
2. 中心化合成数据公司自带**模型偏见** → 矿工生态可以让用户从"模型市场"中选
3. 长尾任务（小语种、稀有医疗、特殊农业场景）中心化公司不愿做

### 1.3 竞品全景

**链上 Bittensor 内部**

| 子网 | 类型 | 和我们的差异 |
|------|------|-------------|
| **SN50 Synth**（Mode Network）| 加密价格合成数据 | 垂直、单领域、reward 是预测准确度而非 distillation |
| **SN55 NIOME**（Q1 2026 上线）| 基因组合成数据 | 垂直、隐私场景、面向药企 B2B |
| **SN24 OMEGA Labs** | 多模态数据 | 是**收集真实数据**，不是合成 |
| **SN13 DataUniverse** | 网页爬取 | 真实数据，纯爬取 |

**结论**：合成数据这个品类已被验证（社区接受），但通用层 / distillation reward 是空白。

**链下中心化**

- **Scale AI / Surge / Snorkel** — 主要做人工标注，合成是辅助
- **Gretel.ai / Mostly AI** — 合成数据 SaaS，但只做 tabular，且按 seat 收费
- **学界**：Dataset Distillation (DD)、Dataset Condensation (DC)、Matching Training Trajectories (MTT) — 算法成熟度过去 2-3 年才到生产级

### 1.4 关键 Gap —— Distillation-Based Reward

**当前合成子网怎么打分？**
- SN50 Synth：等 N 分钟看真实价格 → 计算预测误差
- SN55 NIOME：统计相似度（合成 vs 真实分布）+ 隐私指标

**问题**：统计相似度和"实际可用性"不是一回事。一个看起来很像真实分布的数据集，训出来的模型可能完全不能用。

**我们的 niche**：
1. **Token 激励的多样性供给**：1000 个独立矿工 > Surge 121 人团队
2. **可验证训练价值**：不是"看起来合理"，是"训完准确率真提升"
3. **长尾任务覆盖**：小语种 / 稀有医疗 / 特殊农业场景 contractor 不愿做
4. **Permissionless 接入**

---

## 2. 这个子网做什么（WHAT）

### 2.1 战略选择：通用 vs 垂直

**A. 通用基础设施（"合成数据界的 HuggingFace"）**
- ✅ 叙事性感、TAM 大
- ❌ 难做精、validator 评估管线复杂、冷启动慢

**B. 垂直深做候选**

| 垂直 | 付费方 | 数据壁垒 | 推荐度 |
|------|--------|----------|--------|
| 机器人操作合成数据（sim-to-real）| Figure / 1X / Tesla Optimus 供应链、机器人创业 | 高（需要物理模拟）| ⭐⭐⭐⭐⭐ |
| 自动驾驶 corner case 合成 | 车厂 ADAS 团队 | 已有 Waymo/Cruise 内部 | ⭐⭐⭐ |
| 医疗影像合成（罕见病）| 影像 AI startup | 高（合规壁垒）| ⭐⭐⭐⭐ |
| OCR 训练数据（多语种 / 手写 / 古籍）| 数字化项目、保险 | 中 | ⭐⭐⭐ |
| 农业 vision（病虫害）| 农企、John Deere | 中 | ⭐⭐ |

### 2.2 推荐切入：机器人 sim-to-real

- 2026 是机器人元年（Figure / 1X / Optimus 都在量产爬坡）
- 训练机器人最大瓶颈就是**真实操作数据**
- Sim-to-real 数据天然是合成的，市场已被教育
- 评分非常自然：在 sim 数据上训策略，在真实机器人 / 真实视频上测成功率

**架构上预留多 track**：每 track = (model_arch, test_set, training_recipe)。先发布 1 个 robotics reference track，社区治理增加新 track。

---

## 3. 机制如何工作（HOW）

### 3.1 Reward 设计原理

**核心思路**：用矿工的合成 dataset 训练一个固定架构小模型 → 在 validator 私藏的真实测试集上测准确率。

自然语言描述 validator 三层处理：

1. **Layer 1 — 完整性检查**
   - schema 校验（是否符合当前 track 的格式）
   - 文件大小 / 样本数限制
   - hash 比对常见公开数据集（拒抄袭）
2. **Layer 2 — 训练 + 评估（核心 reward）**
   - load track 指定架构（ResNet18 / 小 ViT / 小 BERT）
   - 用矿工 dataset 训 N epoch，seed = epoch_seed（同 epoch 全网 validator 统一）
   - 在 private real test set 上 eval，得 score（accuracy / mAP / etc.）
3. **Layer 3 — 多样性 bonus**
   - 比对其他矿工提交的分布，防范复制 / 过度集中

**为什么这机制 game-proof**：
- 矿工没法直接看到 T → 不能针对 T 过拟合
- 矿工只能产出"对训练真实有帮助"的数据 → 完全和最终用户的需求对齐
- 即使矿工互相抄袭 → 抄袭无法提升下游准确率（数据多样性才行）

**已知挑战**：
- 训练耗时 → validator 算力成本高（设计需要：小模型 + 少量 epoch + 缓存）
- 不同任务需要不同的"小模型 + 测试集" → 多任务 / 多 track 设计
- 冷启动 validator 需要持有真实测试集 → 这反而是壁垒（不是劣势）

### 3.2 Miner ↔ Validator 完整交互路径

**矿工侧**

```
T0  ─ 注册：stake α → UID
T1  ─ 选 track：robotics sim-to-real / 医疗影像 / OCR / ...
T2  ─ 拉 task spec：track schema + private test set domain
T3  ─ 生成合成数据集：
        - robotics: Isaac Sim / MuJoCo / Genesis 跑 episode
        - 医疗：Diffusion / GAN 合成 + 自动标注
        - OCR: Synth text rendering pipeline
T4  ─ 本机 schema 校验
T5  ─ 上传 dataset 到 IPFS / R2 (大文件用 Filecoin)
T6  ─ on-chain commit (UID, dataset_CID, hash, track_id)
```

**频率**：dataset 是大件，每 tempo 1-3 个 / miner（增量更新）。

**Validator 侧**

```
V0  ─ pull：本 tempo submissions
V1  ─ Layer 1 完整性：
        schema / hash blacklist / 文件大小
V2  ─ Layer 2 训练 (~30 min - 1 GPU-hour / miner)：
        load track 指定架构（ResNet18 / 小 ViT / 小 BERT）
        train N epochs, seed=epoch_seed
V3  ─ Layer 3 Eval on private real test set
        score = accuracy / mAP / etc.
V4  ─ Layer 4 diversity bonus
V5  ─ weight vector → on-chain → Yuma → emission
```

**客户侧**

```
C0  ─ 机器人公司 / 影像 AI startup 订阅 track
C1  ─ 付费拿 top-K dataset license
C2  ─ 收入回流 emission pool
```

### 3.3 关键设计要点 + Validator 成本

| 设计 | 理由 |
|---|---|
| **Track 切换** | 每 N epoch 切换 track（防止矿工只优化单一任务）|
| **种子统一** | 同 epoch 内所有 validator 用相同训练 seed，保证可比 |
| **测试集轮换** | private test set 定期更新（防止泄漏）|
| **延迟奖励** | 训练需要时间 → reward 在下一个 tempo 才结算 |
| **算力补贴** | validator 训练成本高 → 需要从子网 emission 多分给 validator（vs 大多数子网 41%）|

**成本估算（单 miner / tempo）**：小架构 (ResNet18 / 小 ViT) + 少 epoch + LoRA → 单次 < 30 GPU-min。比 RL Env Marketplace 便宜 5-10×（vision/text classifier 比 agent RL 快）。

### 3.4 收入回流（学 Leadpoet）

- 用户付费购买"在 track X 上排名 top K 矿工的合成数据" → 收入按 stake 分给 validator + 按贡献分给矿工
- 长期把"实际付费购买"作为额外 reward 加权 → 真实需求子网

---

## 4. 风险 + Devil's Advocate（RISK）

### 🔴 致命级

**DA1**：*"Robotics sim-to-real gap 是物理本质 —— synthetic ≠ real，再多去中心化供给也不解决根本问题。"*

**Defender**：
- 这恰恰是 distillation reward 的工作：差 sim 数据 delta=0，自动过滤
- 我们不主张"sim 等于 real"，主张"distillation reward 选出有真实迁移价值的 sim"
- Sim-to-real gap 在 2024-2026 因 Isaac Sim / Genesis / RoboCasa 进步缩小 5-10×
- 如果 sim-to-real 真的不可解，整个机器人训练范式失效（不只是本子网）

**DA2**：*"Scale AI / Surge / Snorkel 立刻推 'long tail synthetic' 部门，他们品牌+客户关系碾压。"*

**Defender**：
- 中心化公司单位经济不允许真正长尾（需要全职员工 / 项目 ROI 门槛高）
- token 激励的全球散户单价低，覆盖中心化做不到的尾部
- 已有先例：HuggingFace 数据集生态 vs Scale AI 分层共存

### 🟠 严重级

**DA3**：*"Validator 每次评估都训模型 —— 成本爆炸，长期不可持续。"*

**Defender**：
- 用小架构 (ResNet18 / 小 ViT) + 少 epoch + LoRA → 单次 < 30 GPU-min
- 分片 validation + Yuma 聚合
- 比 RL Env Marketplace 便宜 5-10×（vision/text classifier 比 agent RL 快）

**DA4**：*"Held-out 真实测试集采购本身就是巨大的数据采购业务 —— 链上 protocol 怎么持续供应？"*

**Defender**：
- 起步用公开 benchmark (ImageNet-Sketch / DomainNet / 公开医疗数据集)
- 长期用客户订阅收入采购 private holdout
- 部分 holdout 由客户提供（客户希望验证质量本身愿意提供 ground truth）

**DA5**：*"大厂下场风险 —— Scale AI / HuggingFace 看到这条路也可能做类似的。"*

**Defender**：
- 我们的窗口期可能只有 12-18 个月，战略上要快
- 去中心化 + token 激励是他们复制难度高的 moat
- 长尾 + 持续供给是中心化单位经济不匹配的部分

### 🟡 可控级

**DA6**：*"矿工 resubmit HuggingFace 公开 synthetic dataset 灌票。"*

**Defender**：
- hash blacklist 已知公开数据集
- diversity bonus 惩罚相似分布
- provenance check：要求 generation script + seed

**DA7**：*"不同 track 需要完全不同 (model_arch, test_set, recipe)，治理复杂度爆炸。"*

**Defender**：
- subnet owner 起步策展 2-3 个 reference track
- community vote 加新 track，季度审议
- 类似 [[子网解剖/SN9 - IOTA]] 的 model spec governance

**DA8**：*"针对 test set 过拟合 —— 矿工即使看不到 T，也能通过迭代 feedback 推断分布。"*

**Defender**：
- test set 私有 + 定期轮换
- epoch 轮换 + seed 统一让推断成本远高于直接产出好数据

### 🟢 轻微级

**DA9**：*"客户教育成本高 —— 'synthetic data 训练' 概念对买家不直观。"*

**Defender**：
- Gretel / Synthesis AI / Mostly AI 已花 5 年教育市场
- 机器人 sim-to-real 已成为 industry standard wording
- 教育 cost 收敛中

**DA10**：*"长期看 frontier model 自己生成 synthetic data 替代外部供给（self-distillation）。"*

**Defender**：
- self-distillation 在长尾领域不 work（模型自己也不知道）
- 真实 ground truth 必须来自外部 sensor / human / sim
- 本子网定位：external supply chain 的去中心化版本

---

## 5. 11 条金标准评分（SCORE）

| 条 | 状态 | 说明 |
|---|---|---|
| **A1. 客观打分** | ✅ | accuracy / mAP on held-out real test set |
| **A2. 作弊空间小** | ✅ | test set 私有 + hash blacklist + diversity bonus |
| **A3. 去中心化必须** | ✅ | 多样性是合成数据质量决定性因素 |
| **B4. 真实付费方** | ✅ | 机器人公司 / 医疗影像 AI / OCR 数字化项目 |
| **B5. TAM** | ⚠️ | 取决于垂直切入，robotics 较强 |
| **B6. emission 外现金流** | ⚠️ | 学 Leadpoet 收入绑定模式 |
| **C7. Validator 成本** | ⚠️ | 每次 eval 训模型，需小架构 + LoRA 控本 |
| **C8. Reward latency** | ⚠️ | 训练 30min - 1h，可接受 |
| **C9. 冷启动** | ⚠️ | 第一批 private test sets 需采购 / 自建 |
| **D10. 大厂不愿做** | ⚠️ | Scale / HuggingFace 可能下场，窗口 12-18 月 |
| **D11. GPT-5 做不到** | ✅ | 长尾领域 + 多模态 + 真实 ground truth 需求 |

**最大风险点**：C7 validator 成本 + D10 大厂反击速度。

---

## 6. 与姊妹 idea 的关系（FAMILY）

本 idea 和 [[Subnet Idea 5 - RL Environment Marketplace]] / [[Subnet Idea 3 - Reasoning Trace Marketplace]] / [[Subnet Idea 2 - Computer-Use Trajectory Marketplace]] / [[Subnet Idea 4 - Frontier-Math Problem Marketplace]] **高度同构**：5 者都是 distillation-based reward，只是矿工产出载体不同。

| | 合成训练数据子网 | RL Env | Reasoning Trace | CU Trajectory | Frontier Math |
|---|---|---|---|---|---|
| 产出 | (input, label) 对 | RL env | CoT trace | 屏幕序列 | 数学题 + Lean 证明 |
| 下游用途 | 预训练 / SFT | RL post-training | SFT 蒸馏 | SFT/RL agent | RL frontier math |
| Validator 成本 | 中 | 高 | 中 | 高 | 中-高 |
| 垂直切入 | 机器人 sim-to-real | Coding / Robotics | Math + Code | Browser/SaaS | Lean 4 数学 |

**战略含义**：5 者可共享大量架构代码；合成训练数据子网是机器人垂直 wedge，和现有 robotics brainstorm 绑定。

---

## 7. 下一步（ACTION，推进到 L2）

- [ ] 把 incentive 机制流程完整写出来（含 track schema、reward 公式、emission 分配）
- [ ] 算 validator 一次评估的成本上限（GPU 时长 × 价格）
- [ ] 调研 dataset distillation 学界 SOTA：MTT、TESLA、SRe2L 看哪个最适合做 reward proxy
- [ ] 调研机器人 sim-to-real 数据现状：Isaac Sim、MuJoCo、Genesis 这些工具的成熟度
- [ ] 找 1-2 个潜在用户访谈（机器人创业公司 ML 工程师）
- [ ] Held-out 真实 test set 采购策略（公开 benchmark v0 + 客户提供 long-term）
- [ ] vs Scale AI / HuggingFace 定位 one-pager

---

## 8. 参考（REF）

### 链上参考
- [[子网解剖/SN71 - Leadpoet]] — 收入绑定 emission 的设计参考
- [[核心逻辑/04 - 子网机制]] — incentive design 框架
- [[核心逻辑/05 - Yuma 共识]] — 评分聚合机制
- [[核心逻辑/07 - 实战#7.1 子网投资分析框架|RRR 指标]] — 我们要瞄准 RRR > 0.1
- [[设计约束 - Validator 成本与 UID 上限]]

### 外部
- [SN50 Synth GitHub](https://github.com/mode-network/synth-subnet) — 看现有合成子网怎么写 validator
- [NIOME](https://niome.genomes.io/) — 看垂直合成子网的市场切入
- [taostats.io/subnets](https://taostats.io/subnets) — 持续监控有没有新的同类子网
- 学界：搜 "Dataset Distillation"、"Matching Training Trajectories"、"SRe2L"

### Bittensor 姊妹 idea
- [[Subnet Idea 5 - RL Environment Marketplace]]
- [[Subnet Idea 3 - Reasoning Trace Marketplace]]
- [[Subnet Idea 2 - Computer-Use Trajectory Marketplace]]
- [[Subnet Idea 4 - Frontier-Math Problem Marketplace]]

---

## 返回

→ [[00 - 索引|子网 Brainstorm 索引]]
