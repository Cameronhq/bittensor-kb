---
title: SN26 Kinitro
tags: [subnet, sn26, kinitro, robotics, embodied-ai, rl-policy, epsilon-pareto]
netuid: 26
subnet_name: Kinitro
launch: 2025-09 (mainnet rebrand from Storb)
status: active
category: robotics-policy-marketplace
created: 2026-04-19
updated: 2026-04-19
market_cap_rank: 非 Top 20（早期阶段）
---

# SN26 — Kinitro

> **Bittensor 第一个 robotics 子网**（2025-09 mainnet）。矿工提交 **generalist robot policy**，在 MuJoCo / Genesis sim 里跨多环境 rollout，用 **ε-Pareto dominance** 打分强制 generalization——只能在**所有环境上都强**才拿 emission，单环境刷分无效。
>
> **战略意义**：SN26 + SN49（Nepher）是 Bittensor 目前已知仅有两个 robotics 垂直子网，两者共同定义 "Bittensor 上怎么做机器人" 的范式。Kinitro 的 ε-Pareto + 统一 generalist policy 路线，和 Nepher 的 per-task tournament 路线正在正面 vs 互补博弈。

---

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **26** |
| 名称 | Kinitro |
| 前身 | **Storb**（decentralized storage，2024 起） |
| 类型 | Generalist robotics policy marketplace |
| 团队 | **ThreeTau**（3 人核心） |
| 创始人 | Ray Okamoto（lead dev）, Syeam Bin Abdullah / @Shr1ftyy（principal eng）, Rishi / @rishiad（dev + research） |
| 收购 + rebrand | 2025 中（ThreeTau 从原 Storb owner 手里收购 SN26，改 robotics） |
| Mainnet | **2025-09**（first live competitions） |
| 官网 | [kinitro.ai](https://kinitro.ai/) |
| GitHub | [threetau/kinitro](https://github.com/threetau/kinitro) |
| License | MIT |
| X | @kinitroai（201 followers @ 2025-08，**极早期**） |
| α 市值 | **< Top 20**（具体需 taostats 实时查，早期估算 ~$1-3M） |

**一句话定位**：**"去中心化的通用机器人 policy 竞技场"——矿工不是秀单技能，是秀**跨任务泛化**。

---

## 2. 前置 Context

### 2.1 领域背景：为什么 "generalist policy" 是 2025-2026 的主题

2023-2024 机器人 policy 主流是 **single-task**：一个 policy 训好一个任务（pick-place / push / open）。2024-2025 出现范式切换：

- **RT-2 / OpenVLA / π0 / GR00T N1** 都是 **cross-task** 基础 policy，可同一模型跨数十到数百任务
- **MetaWorld MT10 / MT50** (2019) 成为跨任务 benchmark 事实标准
- Physical Intelligence π0 论文明确说：**"generalist > specialist"**，闭源生态把 generalist 当 moat

Kinitro 的核心论点：**在 Bittensor 上直接把"跨任务泛化"内置到 reward 机制**，miner 不可能刷单任务。

### 2.2 核心概念扫盲

| 概念 | 一句话解释 | 与 Kinitro 关系 |
|---|---|---|
| **Generalist policy** | 一个神经网络能做多任务，跨 embodiment / scene | Miner 必须提交这种 |
| **MetaWorld MT10 / MT50** | UT Austin 2019 的 10 / 50 任务机器人 arm benchmark | 核心 eval 集 |
| **MuJoCo** | Google DeepMind 物理仿真器，刚体 / 关节精确 | 主仿真器之一 |
| **Genesis** | 2024-12 开源的 GPU 加速仿真，10-80× 快于 Isaac | 第二仿真器，用于 Unitree G1 humanoid |
| **Gymnasium API** | `reset / step / obs / action / reward / done` 标准 | Policy 接口标准 |
| **ε-Pareto dominance** | "在所有维度上至少不差 ε，至少一个维度更好"的多目标排序 | **核心 reward 机制** |
| **MuJoCo Menagerie** | Google DM 的开源机器人 URDF 库（含 Unitree G1） | 环境资产来源 |
| **Basilica** | Kinitro 采用的 policy 部署平台（类似 FastAPI 托管） | Miner 托管 inference server |

### 2.3 Bittensor 机制前置

- **Miner 不上传 checkpoint 给 validator，而是托管 inference API**（FastAPI on Basilica）
  - 这和其他大部分子网（直接提交 weight）不同
  - 原因：policy 评估是交互式的（validator 要 step-by-step 发 action），API 更自然
- **Validator 本身轻量**：只 poll `GET /v1/weights/latest` 然后上链
  - 真实 eval 跑在 **backend 集群**（threetau 运营）
  - **中心化风险**：backend 集中化是目前最大结构问题，详见 §9
- **架构 2025-Q4 从 parent-child validator 切到 platform/validator 分离**，提升可扩展性

---

## 3. 中心化竞品 / Alternatives

### 3.1 行业中心化玩家

| 玩家 | 做什么 | 规模 / 定价 |
|---|---|---|
| **Physical Intelligence** | π0 / π0.5 闭源 generalist VLA | $4B 估值，$50-100M/年 data budget |
| **NVIDIA GR00T N1** | humanoid VLA（半开源） | 团队 ~50 人 |
| **Skild AI** | 通用 policy 基座 | $4.5B Series A |
| **Google Gemini Robotics** | Gemini × VLA | 内部 |
| **学术 MetaWorld leaderboard** | 论文级 generalist benchmark | 免费、学术产出 |

### 3.2 同赛道去中心化项目

| 项目 | 类型 | 与 Kinitro 关系 |
|---|---|---|
| [[SN49 - Nepher Robotics]] | Bittensor 子网，Isaac Lab policy tournament | **直接竞品**（+ 潜在协同） |
| [Reboot (getreboot.org)](https://getreboot.org/) | Bittensor robot computing 子网 | 早期，netuid 待查 |
| 学术 open leaderboard | 非盈利 | 无激励 |

### 3.3 对比表

| 维度 | Kinitro | π0 (PI) | OpenVLA-7B | Nepher (SN49) | Axis Robotics |
|---|---|---|---|---|---|
| 开源 | ✅ MIT | ❌ | ✅ | ⚠️ Apache/MIT | 部分 |
| Generalist | ✅（强制） | ✅ | ✅ | ⚠️（per-task tournament） | Specialist |
| 真机 data | ❌ 纯 sim | ✅ 10k hr teleop | ✅ Open-X | ❌ 纯 sim | ✅ teleop + sim |
| 准入门槛 | 低（MuJoCo 即可） | 不公开 | GitHub 即可 | 中（Isaac Lab 环境） | 高（公司） |
| 经济激励 | α emission | salary | none | α emission | salary |
| 冷启动 | 有（TAO 激励） | 内部团队 | 社区 pull | 有（TAO 激励） | 公司自身 |

### 3.4 为什么去中心化版本有机会赢

- **强制 generalist**：单一实验室用自家任务训单一 policy 容易 overfit；全球 miner 在**外部 task 分布**上比拼，天然防 overfit
- **Permissionless 冷启动**：不需要 $100M data budget 就有 policy 迭代
- **Embodiment × task 长尾**：全球 miner 覆盖 MetaWorld + Unitree G1 + 未来扩展，中心化实验室覆盖不全

### 为什么可能输

- ε-Pareto 机制对**新 miner 不友好**：后来者要在**所有维度都 ≥ leader + 至少 1 个更好**才拿分 → 冷启动期容易"强者恒强"
- 纯 sim，无 sim-to-real 信号 → 客户（真实 robotics 公司）付费意愿待验证
- Backend 集中化（validator 只是轻 poll）有信任 concern

---

## 4. 任务定义

### 4.1 Miner 端

**提交流程**：

1. 训练 policy（用任意方法：RL / imitation / LLM-distill）
2. 上传 checkpoint 到 **HuggingFace**
3. 在 **Basilica** 部署 FastAPI policy server，暴露两个 endpoint：
   - `POST /reset` — 初始化 policy state（新 episode 开始）
   - `POST /act` — 给定 observation，返回 action
4. 把 Basilica endpoint URL **on-chain 注册**
5. 等 validator backend 调 API 跑 eval

**Observation 约束**：
- **84×84 ego-camera RGB**（第一人称视觉）
- **proprioception**（关节角 / 速度等本体感知）
- **没有** object 6D pose / privileged info → policy 必须从视觉学

### 4.2 Validator 端

- Validator 本身只做两件事：
  1. `GET /v1/weights/latest` 拉最新评分
  2. `btcli weights commit` 上链
- **真正 eval 由 backend executors + scheduler 跑**：
  1. 在 MetaWorld MT10/MT50 + Genesis Unitree G1 envs 跑 miner policy
  2. 每 env 多次 rollout 算 success rate
  3. ε-Pareto dominance 算全局排名
  4. softmax → weights → 推送给 validator

### 4.3 一个 end-to-end 例子

```
Alice 训练 PPO + CNN visual policy on MetaWorld MT50
→ 上传 policy.safetensors 到 HuggingFace huggingface.co/alice/kinitro-policy-v3
→ 在 Basilica 部署 FastAPI server 暴露 /reset + /act
→ on-chain 注册：uid=42, endpoint=https://basilica.run/alice-v3
→ Backend scheduler 每 tempo 抽样调 endpoint 跑 50 环境 × 30 rollout
→ success rate: pick-place 87%, reach 91%, push 78%, ...
→ ε-Pareto rank: dominated by Bob on 3 envs
→ 最终 α weight: 2.3%
```

---

## 5. 评分机制

### 5.1 ε-Pareto Dominance（Kinitro 核心创新）

**原理**：把每个 miner 的成绩看成一个**向量**（每环境一维），用 Pareto front 思想排序。

**一句话版**：
> Miner A **ε-dominates** Miner B，当且仅当 A 在**所有 env 上 ≥ B − ε**，并且**至少一个 env 上严格 > B + ε**。

**伪代码**（基于仓库描述，非原版代码）：

```python
def epsilon_pareto_score(miners, envs, epsilon=0.02):
    # scores[miner][env] = success_rate after N rollouts
    
    points = {m: 0 for m in miners}
    
    # For each non-empty subset of envs
    for subset in all_subsets(envs):
        # Find dominators on this subset
        dominators = [
            m for m in miners 
            if all(scores[m][e] >= scores[m2][e] - epsilon 
                   for m2 in miners for e in subset)
            and any(scores[m][e] > max_other[e] + epsilon 
                    for e in subset)
        ]
        # Award points proportional to subset size
        for m in dominators:
            points[m] += len(subset)
    
    # Softmax to get weights
    weights = softmax(points.values())
    return weights
```

**三重属性**（仓库强调）：
- **Sybil-proof**：同一 policy 多 UID 提交 → Pareto ties，没 bonus
- **Copy-proof**：只是 match leader 不够，必须**严格超过**
- **Specialization-proof**：单任务强没用，必须**跨所有 env 都不差**

### 5.2 客观性打分：9/10

- ✅ Sim env 输出是数字 success rate
- ✅ 仓库开源，eval 逻辑可审
- ⚠️ Backend 中心化：validator 必须 trust ThreeTau backend 不作恶
- ⚠️ ε 值 + subset 选择有治理空间

### 5.3 Reward 分布

- **强 winner-take-most**：Pareto front 外的 miner 几乎拿 0
- **Leader 更替是"阶段性跃迁"**：一旦某个 miner 突破到 front 外，emission 大幅倾斜
- **Tail miner 生存空间小**，对新人不友好

### 5.4 Weight → Bonds → Dividend

- 标准 Yuma + softmax
- 无特殊 liquid alpha / commit-reveal
- Validator 分成走 Bittensor 默认（41% validator / 41% miner / 18% owner）

---

## 6. 矿工博弈

### 6.1 已知作弊向量

| 向量 | 反制 |
|---|---|
| 多 UID 提交同一 policy（Sybil） | Pareto 天然失效（多 UID tie） |
| 直接 copy leader policy 的 checkpoint | Basilica 部署验证 + HF checkpoint 哈希校验 |
| 单任务刷榜 | ε-Pareto 强制跨任务 |
| Reward hacking（exploit sim bug 拿 +1） | Backend-side eval，miner 看不到 reward fn |
| Overfit held-out task | 任务池动态更新（MT10 → MT50 → Unitree G1） |
| Basilica endpoint 返回预计算好的 action 序列 | 动态 obs 注入 + 非确定性 rollout seed |
| 部署时用大模型 / 高成本 inference 堆分 | 当前不限 inference cost（设计空白） |

### 6.2 反制机制中仍薄弱的点

- **Inference 成本上限未定**：理论上有钱 miner 可跑 70B VLM 做 action，小 miner 卷不过
- **Backend 集中化信任假设**：ThreeTau 如果决定偏袒某 miner，validator 很难察觉
- **Replay DB 没公开文档**：是否有跨 tempo 抄袭检测不明

### 6.3 历史事件

- 2025-09 mainnet 后持续迭代 scoring 实现
- 2025-Q4 从 parent-child validator 切到 platform/validator 分离，提升 scale
- MetaWorld leaderboard 2026-Q1 top miner 达 71-91% success rate（对比 MT10 SOTA paper ~85%）

---

## 7. 链上数据快照（2026-04 估算）

> 精确数字需 taostats.io/subnets/26 实时查。

| 指标         | 值                                   |
| ---------- | ----------------------------------- |
| α 价格       | **低位**（早期 + 小市值）                    |
| α 市值       | **~$1-3M 估算范围**（Top 20 外，50-70 名之间） |
| Miner UID  | 估计 50-150（稀疏 active）                |
| Validator  | 估计 10-30 active（轻量，不要 GPU）          |
| Emission % | 子网随 root propensity 动态调整            |
| 主要 stake   | ThreeTau 团队 hotkey + 早期支持者          |
| 24h 成交     | 低流动性                                |

**观察**：
- 社交热度和市值严重倒挂（X 只有 ~200 followers，但有真实 code + mainnet）
- 早期窗口非常明显：**整个 robotics 叙事还没进 top 20**

---

## 8. 三层估值

### Layer 1（现金流）

- **当前付费客户**：暂无公开的外部付费客户
- **收入模式**：尚未明确
- **Score**：**低**

### Layer 2（能力）

- MT10/MT50 上 71-91% success rate，**接近学术 SOTA**（85% paper baseline）
- ε-Pareto 机制**有独创性**，文献上少见在 RL tournament 里这么用
- 整体架构清晰，代码 MIT + GitHub 活跃
- **Score**：**中高**

### Layer 3（叙事 / 代币）

- **最强叙事**：
  - "Bittensor 第一个 robotics 子网"（2025-09，先于 SN49）
  - "Generalist policy + 去中心化"
  - "Physical Intelligence 开源回应"
- **风险**：
  - 全球共识还没形成（201 followers）
  - VLA 大爆发窗口已打开，但资本注意力还在 LLM coding
- **Score**：**中**（上行大，验证慢）

---

## 9. 风险

### 🔴 致命级

**R1 — Backend 集中化**
- Validator 只 poll endpoint，backend 对评分有绝对话语权
- 如果 ThreeTau 团队离散 / 被买断 / 被监管，整个 subnet 停摆
- **缓解**：需要尽快把 eval 逻辑上链或验证者自跑（需要重新架构）

**R2 — 纯 sim → 真机 gap**
- 所有 eval 在 MuJoCo / Genesis，无真机 hold-out
- 真实 VLA 客户（PI / GR00T / Skild）不会只认 sim 分
- **缓解**：需引入真机 benchmark 节点，或和 Axis / 学术 lab 合作

### 🟠 严重级

**R3 — 冷启动后来者劣势**
- ε-Pareto "所有 env ≥ leader − ε" 对新 miner 门槛极高
- Leader 一旦稳固，新人几乎不可能上 Pareto front
- **缓解**：定期引入新 env 打散 leader（治理问题）

**R4 — 和 SN49 Nepher 定位冲突 + 市场分裂**
- 两个 robotics 子网同时争有限的 VLA 客户预算
- 对外讲故事时散户疑惑，容易被认为是"重复造轮子"
- **缓解**：两边错位（Kinitro generalist sim / Nepher per-task Isaac Lab）+ 合作可能

### 🟡 可控级

**R5 — Inference cost 军备竞赛** — 未限制 policy 模型大小，有钱 miner 可堆 VLM
**R6 — Metaworld saturate** — MT10/MT50 成 2019 任务集，已接近 ceiling，长远需新 env
**R7 — Basilica 依赖** — policy 托管平台 down 则 subnet 瘫
**R8 — 监管** — 合成训练数据 + 开源 policy 跨境分发，EU AI Act 边缘

---

## 10. 对"具身智能子网 group"的战略意义

> 这是本文最关键的一节 —— Kinitro 不是来挡路的，是给你的 Group 提供了**第一块拼图**。

| 你的 Group | Kinitro 对应 |
|---|---|
| L1A 机器人合成训练数据子网 | ❌ Kinitro 不做 |
| L1B VLA 轨迹子网 | ❌ Kinitro 不做 |
| L2 RL Env 机器人 track | ⚠️ **部分重叠**（Kinitro 内置环境 MetaWorld + Genesis Unitree G1） |
| L3 Robot-Templar | ⚠️ **功能重叠**（Kinitro 产 generalist policy，类似你 L3 的部分输出） |

**战略判断**：
- **L2 空间仍有**：Kinitro 的 env 是**内置的少数几个**（MT10/MT50 + Unitree G1），完全不是 marketplace。你的 L2 env marketplace 可以**给 Kinitro 提供长尾新 env**，Kinitro 成为 L2 的**最大客户**。
- **L3 冲突可协同**：Kinitro 的 policy 是 from-scratch 训练（无 VLA 基座），你的 Robot-Templar 是**大基础模型**——Kinitro 可以把你的 Open π0 checkpoint 作 warm-start。
- **L1 完全互补**：Kinitro 纯 sim，没有真实 teleop / 合成 episode marketplace——L1 是你纯粹增量。

**可行合作路径**：
1. 接触 @Shr1ftyy / Ray / Rishi，探讨 env marketplace (你 L2) → Kinitro 订阅关系
2. 把 Kinitro 定位为 **Group 的第 0 个成员**（即 Group 叙事扩大到 "5 个 robotics 子网 × 三层栈"）
3. 如果合作不成：Group 路线图 L2 部分强调 **"Isaac Lab + MuJoCo + Genesis 多 sim 引擎 + permissionless env 供给"**，和 Kinitro 的 closed env 集形成清晰对比

---

## 11. 参考资源

### 官方
- 官网：[kinitro.ai](https://kinitro.ai/)
- GitHub：[threetau/kinitro](https://github.com/threetau/kinitro)
- X：[@kinitroai](https://x.com/kinitroai)
- SubnetAlpha：[subnetalpha.ai/subnet/kinitro](https://subnetalpha.ai/subnet/kinitro/)
- Taostats：[taostats.io/subnets/26](https://taostats.io/subnets/26)
- YouTube 介绍：[Kinitro Subnet 26: Robotic Intelligence](https://www.youtube.com/watch?v=RwH_Drd3eKM)

### 外部引用
- [MetaWorld benchmark (UT Austin, 2019)](https://meta-world.github.io/)
- [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie)
- [Genesis (2024-12)](https://github.com/Genesis-Embodied-AI/Genesis)
- [Basilica deployment](https://basilica.run/)（miner policy host）

### 社区信号
- Punisher 2025-10 观察：ThreeTau 团队主动 pursue 客户 + 愿意 rev share
- Rich 2025-08：Kinitro 是 Bittensor "first and only robotics subnet"（当时是事实，2025-11 后 SN49 加入）

### Bittensor 相关
- [[SN49 - Nepher Robotics]] — 姊妹 robotics 子网（per-task tournament 路线）
- [[SN3 - Templar]] — Nepher 团队起源 subnet
- [[../子网 Brainstorm/具身智能/00 - 索引|具身智能 Group 索引]]
- [[../子网 Brainstorm/具身智能/Subnet Group 叙事与路线图]]

---

## 返回

→ [[00 - 索引|子网解剖索引]]
