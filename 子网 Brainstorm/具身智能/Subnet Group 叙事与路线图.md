---
title: Bittensor Robotics Subnet Group — 叙事、可行性、路线图
tags: [bittensor, embodied-ai, robotics, subnet-group, strategy, roadmap, narrative]
created: 2026-04-19
updated: 2026-04-19
type: strategy-doc
---

# Bittensor Robotics Subnet Group

> **一句话**：在 Bittensor 上造一个 **"社区拥有的具身 AI 协议栈"**——四个子网分别覆盖数据、环境、模型三层，互相喂食形成飞轮，共同对标 Physical Intelligence 的闭源 π0 生态。目标是把 "LLaMA 之于 GPT-4" 的叙事复制到机器人领域。

---

## 1. 核心叙事（The Pitch）

### 1.1 外部环境锚点（2024-2026）

| 时间 | 事件 | 意义 |
|---|---|---|
| 2024-06 | OpenVLA-7B 开源 | 社区 VLA 起点，但 2024 模型已落后 |
| 2024-10 | Physical Intelligence π0 + $400M / $4B 估值 | VLA 闭源护城河形成 |
| 2024-12 | Genesis 开源（10-80× Isaac 速度） | 合成数据 / env 经济学临界点 |
| 2025-02 | NVIDIA GR00T N1 开源（partner-locked） | 第二个闭源生态开了一条缝 |
| 2025-04 | Anthropic "RL environments" 团队 + 传闻 $1B 预算 | LLM lab 正式进场具身 |
| 2025-09 | Skild AI $4.5B Series A | 又一家闭源 VLA 巨头 |
| 2025-11 | π0.5 open-world generalization | 数据需求 × 10 |
| 2026-Q1 | Gemini Robotics + Anthropic robotics data 团队 | 三大 LLM lab 全部进场 |

**共识**：2026 年具身领域**算法不是瓶颈、数据 × 环境 × 计算是瓶颈**。这三个瓶颈都是 Bittensor 擅长协调的去中心化资源。

### 1.2 对标叙事：LLaMA 之于 GPT-4

```
GPT-4 闭源         →   LLaMA + Mistral + Qwen 开源回应
π0 / Skild 闭源    →   Bittensor Robotics Subnet Group 开源回应
```

**关键差异**：LLaMA 是 Meta 一家出，我们是 **permissionless 协议** — 没有单一实体能关停、收购、pivot。对 2026 年的具身领域，这个属性比开源本身更值钱：**长期存在性 > 短期性能**。

### 1.3 Group 定位

不是"一堆散的 robotics subnet"，是**一个协议栈的四个组件**，每个组件都对应买家 budget line 里的真实一项：

| 组件 | 对应客户 budget line | 2026 单公司年预算 |
|---|---|---|
| 数据（合成 + 轨迹） | "数据采集 / 合成" | $30-100M |
| 环境 | "RL env / sim infra" | $10-50M |
| 模型 | "基础模型 R&D" | $50-200M |

**Group 叙事的 anchor 客户**：Physical Intelligence, NVIDIA GR00T, Skild AI, Figure, 1X, Unitree, Axis, Anthropic robotics, Google DeepMind Robotics —— 全部是 $500M+ budget 实体。

---

## 2. Group 互锁逻辑（Why One Group, Not Four Subnets）

### 2.1 三层栈的依赖关系

```
L3 模型    Robot-Templar
              ↑ 消费 env + 数据
L2 环境    RL Env 机器人 track
              ↑ 消费数据 seed
L1 数据    机器人合成训练数据子网 + VLA 轨迹子网
              ↑ 消费
           Open-X / LeRobot Hub / Axis / 学术 release（外部）
```

**读法**：箭头代表**消费关系**。L3 的 miner 必须买数据，L2 的 validator 需要 seed demo，L3 的训练管线吃 L2 的环境。

### 2.2 α 价值飞轮（Group 特有）

**单子网 thesis**：emission 稀释 → 需要客户付费回流（Leadpoet 模式）。

**Group thesis 更强**：除了外部客户，**协议内部自带需求方**。

| 方向 | 具体 |
|---|---|
| L3 → L1 | Robot-Templar miner 用 α 订阅数据子网 top-K feed |
| L3 → L2 | Robot-Templar 训练循环消费 env 子网的 env 包 |
| L2 → L1 | RL Env miner 把数据子网 episode 作 seed_demo |
| L3 → L2 base | Robot-Templar checkpoint 反哺 env 子网作 base agent（降 validator 成本） |
| L1 ← L3 signal | L3 benchmark delta 反向指导 L1 数据 reward function |

**效果**：四子网 α 价格强正相关。任何一个起飞都拉动其他三个；任何一个崩盘其他三个也受伤。这是**故意设计**的：**协议级 moat 比任何单子网 moat 都深**。

### 2.3 对外叙事的乘积效应

| 单独讲 | Group 讲 |
|---|---|
| "我们有一个合成数据子网" | **"我们有社区版 Physical Intelligence"** |
| "我们有一个 env 子网" | **"我们对标 Anthropic $1B RL env 预算"** |
| "我们有一个 VLA 训练子网" | **"我们要 ship The Open π0"** |

Group 叙事的溢价：**用 4 个子网的算力 / 注意力 / 人力合成一个超级项目**，而不是 4 个弱项目相加。这是 Bittensor 生态第一个 group-level subnet cluster 的战略机会。

---

## 3. 可行性分析

### 3.1 单子网可行性速查（11 条金标准）

| 子网 | A 硬约束 | B 市场 | C 机制 | D 战略 | 综合 | 主风险 |
|---|---|---|---|---|---|---|
| L1A 合成数据 | ✅ | ✅ | ⚠️ C7 | ✅ | **A-** | validator 成本 |
| L1B VLA 轨迹 | ✅ | ✅✅ | ⚠️ C7 | ✅ | **A** | 硬件矿工池 + 隐私 |
| L2 RL Env | ✅ | ✅✅✅ | ✅ | ⚠️ D10 | **A+** | 冷启动环境生态 |
| L3 Robot-Templar | ✅ | ⚠️ B6 | ⚠️⚠️ C7 | ✅ | **B+** | validator $ + 数据供给 |

**观察**：
- L2 最强（Anthropic $1B 明牌 + 技术最成熟）
- L3 最弱（成本最高 + 依赖其他三层）
- L1 两个作数据底座，C7 是共同 gating

### 3.2 Group 作为整体的组合可行性

**加法性**（可行性相加）：
- 客户覆盖全（data + env + model 三条 budget line）
- 矿工池共享（一个机器人圈矿工可以跨子网参与）
- Validator 技术栈部分共享（LeRobot schema / sim 堆栈 / benchmark suite）

**乘法性**（可行性相乘的风险）：
- 如果 L1 死，L3 训练断粮 → L3 死
- 如果 L2 死，L3 失去 env base → L3 受伤
- 如果 L3 拖太久，Group 叙事变"又一个 data subnet 组合"

**组合可行性结论**：
- **Group 整体 viability ≈ min(L1, L2) × 0.8**
- 即 Group 能否起飞主要看 L1 + L2 能否成功；L3 是**叙事放大器 + 长期 upside**，不是短期 gating

### 3.3 和单子网路径的 tradeoff

| 维度 | 4 个独立子网 | Subnet Group |
|---|---|---|
| 上线速度 | 分开各自快 | 统一 spec 更慢 6-12 月 |
| 单子网死亡容忍 | 一死俱损小 | 一死影响 group 叙事 |
| 客户故事 | 四个分别卖 | 一个 package 卖 |
| 叙事溢价 | 无 | 有（对标 π0 全栈） |
| 矿工冷启动 | 分散 | 可复用同一批矿工（LeRobot 社区 / robotics lab） |
| 治理复杂度 | 低 | 高（需要 group 级协调） |
| 融资 / 资源集中 | 分散 | 集中（single narrative raise） |

**结论**：Group 模式的**主要代价是 6-12 月协调成本**，换来的是**叙事溢价 + 协议级 moat**。在 2026 年 π0 闭源化加速的窗口，这个 tradeoff 值得。

### 3.4 最大死亡风险（Devil's Advocate）

**D1**：*"Physical Intelligence 接受一轮 $10B 融资 + 半开源部分 checkpoint，叙事被 preempt。"*
- 反制：即使 PI 半开源，他们绑定 NVIDIA / Stanford partner；Bittensor 做 **permissionless + 持续迭代**，定位是"协议而非公司"，不直接竞争
- 监测：PI 融资 / 开源动向作为 monthly radar

**D2**：*"Anthropic 直接开源 robotics stack（RL env + base VLA），免费比我们好。"*
- 反制：Anthropic 开源会优先服务自家客户需求，长尾覆盖差；Bittensor 的 **permissionless 供给 + 经济激励** 是它无法复制的
- 监测：Anthropic robotics 团队招聘 + 会议 paper 动向

**D3**：*"Bittensor 其他团队抢先做 robotics subnet，但只做 1 个，把 window 关了。"*
- 反制：Group 叙事需要 4 个协同，单子网即使上了也填不满 group 空位
- 行动：**尽快 ship L1/L2 占位**，声明 group 路线图

**D4**：*"Validator 成本 20-50× 普通子网（[[设计约束 - Validator 成本与 UID 上限]]）让 4 个子网 validator 经济都崩。"*
- 反制：三板斧（LoRA + 分层 + 分片）+ Group 级 validator 共享算力层（未来一个 validator 可以服务多个子网 eval）
- 监测：L2 PoC 阶段必答的 Pareto 曲线

**D5**：*"VLA 范式 2027 年被 world model / video gen 取代，L3 投资打水漂。"*
- 反制：L1 + L2 范式无关（数据和 env 对任何 policy paradigm 都需要）；L3 可 pivot 新架构
- 结论：Group 架构本身 future-proof；只有 L3 单点有范式风险

**D6**：*"矿工池太重合 —— 同一批 LeRobot 社区 / robotics lab 分散在 4 个子网，每个子网矿工都不够。"*
- 反制：4 子网矿工画像其实不同（L1A Sim 工程师 / L1B 硬件拥有者 / L2 env 设计师 / L3 GPU 节点）重合不大
- 监测：每子网 genesis miner 名单列前，确保覆盖不同人群

---

## 4. Timeline & 先后顺序

### 4.1 总体原则

1. **从依赖底层往上** — L1 数据先，L2 环境中，L3 模型后
2. **从低风险起** — L2 RL Env 虽然在中层，但技术最成熟、客户最明确，可与 L1 并行启动
3. **L3 等 L1 + L2 data flywheel** — 不等就是空转
4. **Group 叙事贯穿始终** — 即使只上第一个子网，也要把 group roadmap 公开化

### 4.2 分阶段 Roadmap（36 月）

> 当前 = 2026-04-19。

**Phase 0 — 准备（2026-04 至 2026-06，3 月）**

目标：把 group 叙事和技术底座备齐。

- [ ] Group 白皮书发布（本文件扩充版，英文）
- [ ] LeRobot schema + 物理合法性 linter（4 子网共用 SDK 底层）
- [ ] Replay DB 设计（防抄袭 infra，4 子网共用）
- [ ] 和 LeRobot team / HuggingFace 谈互补关系
- [ ] 和 Axis Robotics 谈首发合作（anchor miner 候选）
- [ ] Tier 1 客户 5 场深度访谈（PI / NVIDIA / Skild / Figure / 1X）
- [ ] 验证 [[设计约束 - Validator 成本与 UID 上限]] 降本三板斧 PoC

Gate：验证 validator 单子网成本 < $3K/月可达。

---

**Phase 1 — L1 数据层先行（2026-07 至 2027-03，9 月）**

**优先顺序**：先 **L1A 合成数据** + **L2 RL Env** 双线并行（L2 虽在中层但外部技术成熟度高可并行），再上 L1B VLA 轨迹。

理由：
- L1A 数据可以从 sim 冷启动，无需真实硬件池
- L2 Isaac Lab / MuJoCo 生态成熟 + Anthropic 预算窗口明牌
- L1B VLA 轨迹依赖真实硬件矿工池，冷启动时间更长

**Q3 2026**（7-9 月）
- [ ] **L1A 合成数据子网 genesis launch**
  - Track: Franka + SIMPLER-Env + Diffusion Policy-S
  - 首批 genesis miner 20 家（学术 lab + indie sim 工程师 + Axis）
  - L2 PoC → L2 开发
- [ ] **L2 RL Env 子网 PoC**
  - Track: Franka-Isaac Lab
  - Env 包 spec finalize
  - 首批 3 个 genesis env

**Q4 2026**（10-12 月）
- [ ] **L2 RL Env 子网 genesis launch**
- [ ] **L1B VLA 轨迹子网 PoC**
  - SO-100 + Franka 双 track
  - LeRobot community outreach
  - Dobb·E / UMI 硬件采购补贴池（从 treasury）
- [ ] **L1A + L2 首批客户接入**（PI / Skild data team）

**Q1 2027**（1-3 月）
- [ ] **L1B VLA 轨迹子网 genesis launch**
- [ ] **L1A / L2 第一个 paying customer** (年合同 $500K+)
- [ ] **L1 → L2 内部 flywheel 上线**（L1 episode 可作 L2 seed_demo 的 API）

Phase 1 Gate：3 子网各自 monthly emission > $500K + 至少 1 个子网有外部付费客户。

---

**Phase 2 — L3 基础模型层（2027-04 至 2027-12，9 月）**

理由：等 Phase 1 有至少 3 个月的数据 / env 积累，L3 训练才有"子弹"。

**Q2 2027**（4-6 月）
- [ ] **Robot-Templar PoC**
  - 8×A100 集群 + OpenVLA-7B + DeMo
  - 验证 VLA gradient DeMo 压缩的可行性
  - 1 周 micro-train 实验，gap to centralized 目标 < 10%
- [ ] **真机 benchmark 节点合作**（Axis + 2-3 学术 lab）
- [ ] **Templar team 技术对接** / fork template

**Q3 2027**（7-9 月）
- [ ] **Robot-Templar genesis launch**
  - Phase 1: warm start from OpenVLA-7B
  - 数据订阅 L1A + L1B 默认开通
  - Base agent 订阅 L2 env 默认开通
- [ ] **The Open π0 v0.1 checkpoint 发布**

**Q4 2027**（10-12 月）
- [ ] **Open π0 v0.5**（closing gap to OpenVLA + GR00T）
- [ ] **Inference endpoint 上线**（HF / Runpod 合作）
- [ ] **Group 级叙事对外**："LLaMA for Robotics" PR 推动

Phase 2 Gate：Open π0 v0.5 在 LIBERO 达到 OpenVLA 90% 水平 + 至少 3 个企业付费订阅 inference endpoint。

---

**Phase 3 — Flywheel 成熟 + Group 叙事放大（2028-01 至 2029-04，16 月）**

**2028-H1**（1-6 月）
- [ ] **Open π0 v1.0**（追平 GR00T N1，接近 π0-base）
- [ ] **L1/L2/L3 内部订阅量 > 外部客户收入**（飞轮自转）
- [ ] 第 5 个子网（Multi-embodiment 专精 / 具身特种任务 / Real-robot benchmark as service）

**2028-H2**（7-12 月）
- [ ] **Open π0 v1.5**（open-world generalization，对标 π0.5）
- [ ] Group 级 validator infra（共享 eval pipeline 降成本）
- [ ] **企业客户 ARR > $20M**

**2029-H1**（1-4 月）
- [ ] **Open π0 v2**（架构创新，可能是 world model integration）
- [ ] 成为开源具身生态事实标准
- [ ] **ARR > $50M**

Phase 3 Gate：Group 独立于 emission 存活（外部收入 > emission 市值 × 5%）。

### 4.3 Timeline 甘特图概览

```
              2026                2027                2028              2029
              Q2  Q3  Q4 | Q1  Q2  Q3  Q4 | Q1  Q2  Q3  Q4 | Q1  Q2
L1A 合成      ▓▓ ██████████████████████████████████████████████
L2 RL Env       ▓▓▓▓ ████████████████████████████████████████
L1B VLA 轨迹        ▓▓▓▓ ████████████████████████████████████
L3 Robot-Templar              ▓▓▓▓ ████████████████████████
第 5 子网                              ▓▓▓▓ ████████████████

▓ = PoC / 筹备       █ = genesis + 运营
```

---

## 5. 关键里程碑（可验证）

| 时间 | 里程碑 | 可验证信号 |
|---|---|---|
| 2026-06 | Group 白皮书 + Axis 合作声明 | 公开文档 + joint blog |
| 2026-09 | L1A 合成数据 launch | 链上 genesis block + 20 个 UID 注册 |
| 2026-12 | L2 RL Env launch | 同上 |
| 2027-03 | L1B VLA 轨迹 launch | 同上 |
| 2027-03 | 首个外部付费客户 $500K+ ARR | 合同 + 链上 payment |
| 2027-06 | Robot-Templar PoC 技术验证 | arXiv preprint + 社区复现 |
| 2027-09 | L3 launch + Open π0 v0.1 | HF checkpoint release |
| 2027-12 | Open π0 v0.5 on LIBERO | benchmark report |
| 2028-06 | Open π0 v1.0 追平 GR00T N1 | 公开 leaderboard |
| 2028-12 | ARR > $20M + 飞轮自转 | 财务报告 + α 订阅量 |
| 2029-04 | Open π0 v2.0 架构创新 | paper + checkpoint |

---

## 6. 资源需求（合理估算）

### 6.1 团队（最小可行规模）

| 阶段 | 人员 | 关键角色 |
|---|---|---|
| Phase 0 (3 月) | 3-5 人 | 1 Bittensor 工程 + 1 robotics 工程 + 1 BD + 1 产品 + 0.5 研究 |
| Phase 1 (9 月) | 8-12 人 | + 2 子网 engineer + 1 validator infra + 1 DevRel + 1 技术 PM |
| Phase 2 (9 月) | 15-20 人 | + 3-5 VLA 研究员 + 2 training infra |
| Phase 3 (16 月) | 25-35 人 | + 具身 research lead + group 协调层 |

### 6.2 资金（treasury 需求）

| 用途 | Phase 0 | Phase 1 | Phase 2 | Phase 3 |
|---|---|---|---|---|
| 团队 | $400K | $2M | $3.5M | $6M+ |
| 硬件补贴（矿工冷启动） | - | $500K | $800K | $1M |
| 真机 benchmark 合作 | - | $200K | $500K | $800K |
| GPU 预算（PoC + infra） | $100K | $500K | $2M | $3M+ |
| GTM / BD | $50K | $300K | $500K | $1M |
| **累计** | **$550K** | **$4M** | **$11.3M** | **$23M+** |

**资金来源路径**：
1. Phase 0：seed ($500K-1M)
2. Phase 1：Series A ($5-10M，group 叙事估值 $30-60M)
3. Phase 2：Series B ($20-40M，Open π0 叙事估值 $150-300M)
4. Phase 3：emission-based 自维持 + 战略融资

### 6.3 关键外部资源（必须 lock 的）

- **Axis Robotics**：Phase 0 首发合作伙伴（env miner + data seed + benchmark 节点）
- **LeRobot team（HF）**：schema 对齐 + 背书 + 社区共建
- **Templar team（SN3）**：Phase 2 tech transfer / fork 协商
- **2-3 学术 lab**：真机 benchmark 节点（Stanford HAI / Berkeley RDI / CMU / 清华 / 交大）

---

## 7. 风险 × 缓解矩阵

| 风险类 | 具体 | 概率 | 影响 | 缓解 |
|---|---|---|---|---|
| 技术 | Validator 成本降不下来 | 中 | 致命 | Phase 0 PoC gate；验不过直接 pivot |
| 技术 | DeMo for VLA 不 work | 中 | L3 受伤 | Phase 2 PoC gate；有 vanilla gradient backup |
| 技术 | Sim-to-real gap 让 L1A 成果不值钱 | 中 | L1A 受伤 | 接 L1B 真机 + 真机 benchmark |
| 市场 | PI 半开源抢叙事 | 低 | 中 | Bittensor 定位"协议 > 公司"；加速 ship |
| 市场 | Anthropic 开源 robotics stack | 中低 | 中 | 长尾覆盖是我们优势；持续监测 |
| 市场 | 单个子网先行团队抢赛道 | 中 | 中 | Phase 0 就要声明 group 路线，占位 |
| 执行 | Phase 1 冷启动矿工池不够 | 中 | 大 | LeRobot 社区 outreach + 硬件补贴 + genesis miner 名单 |
| 执行 | L3 数据订阅飞轮跑不起来 | 中 | L3 致命 | Phase 1 就把订阅接口作为强制 deliverable |
| 战略 | Group 协调成本 > 溢价 | 低 | 大 | 每季度复盘 group vs separate 的 ROI；必要时拆 |
| 外部 | VLA 范式被颠覆 | 低 | L3 致命 | 架构解耦，L1/L2 对 paradigm-agnostic |
| 外部 | EU AI Act / 国内监管对具身数据管控 | 中 | 中 | 数据加密 + TEE + buyer-side 合规 |

---

## 8. Decision Points（关键决策点，用于推进中 go/no-go）

### 8.1 Phase 0 结束（2026-06）

**GO 条件**（全部满足）：
- [ ] Validator 成本 PoC 证明 < $3K/月可达
- [ ] Axis 合作 MoU 签定
- [ ] LeRobot team 不反对（不需要正式合作）
- [ ] 至少 3 个 Tier 1 客户表达付费意愿

**NO-GO 分支**：
- 如果 validator 成本下不来 → pivot 到纯 data 子网（砍 L2/L3）
- 如果没有 anchor 客户 → 延后 6 月再启动

### 8.2 Phase 1 结束（2027-03）

**GO to Phase 2 条件**：
- [ ] 3 子网至少 2 个 monthly emission > $500K
- [ ] 至少 1 个子网外部客户 ARR > $500K
- [ ] 至少 1 子网 100+ active miner UID

**NO-GO 分支**：
- L3 推迟，先做 L4（第 5 子网）把 L1+L2 生态加深
- 或 L3 改为 "fine-tune 服务" 而非 "from-scratch 训练"，降成本

### 8.3 Phase 2 结束（2027-12）

**GO to Phase 3 条件**：
- [ ] Open π0 v0.5 在 LIBERO 达到 OpenVLA 90%
- [ ] Inference endpoint monthly recurring revenue > $50K
- [ ] L3 数据订阅飞轮跑通（L3 付 α 给 L1）

**NO-GO 分支**：
- L3 若没达 benchmark → 延后 6 月 scale compute
- 若完全做不起来 → 保留为 "长期研究项目"，Group 主力转 L1+L2 business

---

## 9. 对外故事浓缩（One Pager）

### 9.1 Elevator Pitch（30 秒）

> "Bittensor 上正在建造一个社区拥有的具身 AI 协议栈。四个子网覆盖数据、环境、模型三层，对标 Physical Intelligence 的 π0。π0 是 2026 年机器人的 GPT-4，我们是 2027 年的 LLaMA。"

### 9.2 三张 slide 的逻辑

1. **π0 闭源化是具身领域的 GPT-4 时刻** — 谁拥有基础模型谁定义产业
2. **单一公司 / 单一 lab 做不完** — embodiment × task × scene 长尾本质上需要 permissionless 供给
3. **Bittensor 是唯一已验证的 decentralized foundation model 协议** — SN3 Templar 给了技术底层，四子网 group 给了产品结构

### 9.3 对不同受众的 hook

| 受众 | Hook |
|---|---|
| 机器人 lab / 学生 | "你的实验室数据 + 机器人 + GPU 能持续变现" |
| VLA 基座公司 | "比自建 data team 便宜 10× + 长尾覆盖无法复制" |
| Bittensor 生态 | "第一个 group-level 子网 cluster，α 飞轮设计" |
| VC | "LLaMA vs GPT-4 的 robotics replay，$100M-1B 机会" |
| 监管 / 学术 | "公开可审计的具身 AI 基础设施" |

---

## 10. 下一步（immediate actions，30 天内）

- [ ] 本文件英文版 → 正式白皮书
- [ ] Axis Robotics 合作框架正式化
- [ ] LeRobot team 接触（schema 对齐）
- [ ] 5 场 Tier 1 客户访谈 schedule
- [ ] Validator 成本降本 PoC 启动（选 L1A 做第一个）
- [ ] 招聘：1 Bittensor subnet engineer + 1 robotics research
- [ ] Seed 融资（$500K-1M）方向性谈判 2-3 家 crypto VC
- [ ] Bittensor 生态 / Opentensor 内部沟通 group 路线图

---

## 11. 相关文件

### Group 内子网
- [[机器人合成训练数据子网]] — L1A
- [[VLA 轨迹子网]] — L1B
- [[RL Env 机器人 track]] — L2
- [[Robot-Templar]] — L3

### Group 内其他
- [[00 - 索引|具身智能索引]]
- [[../设计约束 - Validator 成本与 UID 上限]]

### 主索引
- [[../00 - 索引|Brainstorm 主索引]]
- [[../../核心逻辑/00 - 索引|KB 主索引]]

### 参考子网解剖
- [[../../子网解剖/SN3 - Templar]] — L3 技术母体
- [[../../子网解剖/SN71 - Leadpoet]] — 收入回流模型

### 外部对标
- [Physical Intelligence π0 / π0.5](https://www.physicalintelligence.company/)
- [NVIDIA GR00T N1](https://developer.nvidia.com/blog/announcing-nvidia-isaac-groot-n1/)
- [OpenVLA](https://openvla.github.io/)
- [LeRobot (HuggingFace)](https://github.com/huggingface/lerobot)
- [Anthropic RL environments team](https://www.anthropic.com/)

---

## 返回

→ [[00 - 索引|具身智能索引]] | [[../00 - 索引|Brainstorm 主索引]]
