---
title: SN49 Nepher Robotics
tags: [subnet, sn49, nepher, robotics, embodied-ai, sim-to-real, isaac-lab]
netuid: 49
subnet_name: Nepher Robotics
launch: 2026-01 (Phase 1 v0.1.0)
registered: 2025-11
status: early-build
category: sim-to-real-policy-tournament
created: 2026-04-19
updated: 2026-04-19
market_cap_rank: 非 Top 20（极早期，~$500K）
---

# SN49 — Nepher Robotics

> **Bittensor 第二个 robotics 子网**（2025-11 注册 / 2026-01 launch）。矿工提交 **sim-to-real robot policy**（`best_policy.pt`），validator 在 **NVIDIA Isaac Lab 2.3.0** 里跑完整 evaluation episode 打分；顶部 policy 开源到 **SimStore** 供下游部署真机。
>
> **团队特色**：核心贡献者是 [[SN3 - Templar|SN3 Templar]] 的老矿工，自己转型做 subnet owner —— 这是 Bittensor 生态第一批"从 miner 进化成 owner"的 robotics 实例。
>
> **和 [[SN26 - Kinitro]] 的关系**：两家同时占 robotics 赛道，路线不同——Kinitro = generalist policy + ε-Pareto dominance，Nepher = **per-task tournament + Isaac Lab env 开放扩展**。

---

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **49** |
| 名称 | Nepher Robotics |
| 类型 | Sim-to-real policy tournament（Isaac Lab） |
| 团队 | **nepher-ai** GitHub org |
| 核心 contributor | akhenova / Superstar221 / camminatore21 / qvantax（90+ commits） |
| 团队起源 | 原 SN3 Templar miners → 自营 subnet owner |
| Registered | **2025-11** |
| Phase 1 launch | **2026-01**（v0.1.0 / v0.1.1 on PyPI） |
| Phase 2（当前） | **2026-03**：GPU sandbox eval 合并 + EnvHub beta |
| Phase 3（计划） | "Quadruped Robot Sprint" hackathon |
| 官网 | [nepher.ai](https://nepher.ai)（推断，需 verify） |
| GitHub | [nepher-ai/nepher-subnet](https://github.com/nepher-ai/nepher-subnet) |
| EnvHub | [envhub.nepher.ai](https://envhub.nepher.ai) |
| PyPI | `nepher` |
| α 价格 | ~0.00922 TAO (~$2.64) @ 2026-03 |
| α 市值 | ~1.8K TAO (~$500K) |
| Emission | 0.62% / epoch，44% root propensity |
| Validator 最低 stake | ≥ 1,000（公式：α + 0.18 × τ） |

**一句话定位**：**"去中心化的 Isaac Lab policy 竞技场，winner policy 开源上 SimStore"**。

---

## 2. 前置 Context

### 2.1 领域背景：sim-to-real + Isaac Lab 生态爆发

2024-2026 的机器人 policy 生产走 **Isaac Sim + Isaac Lab** 路线的占比急速上升：

- **Isaac Sim 5.1**（2025-Q3）：Omniverse + RTX 渲染 + GPU 物理
- **Isaac Lab 2.3**（2025-Q4）：专门做 RL training / eval 的子框架，对齐 Gymnasium
- **GR00T N1** 论文披露 20% 合成训练数据来自 Isaac Lab，证明 sim-to-real gap 可控
- Anthropic / Physical Intelligence / Figure 全部内部在 Isaac Lab 训

Nepher 的押注：**Isaac Lab 会成为 sim-to-real policy 事实标准，提前占位**。

### 2.2 核心概念扫盲

| 概念 | 一句话 | 与 Nepher 关系 |
|---|---|---|
| **Isaac Sim 5.1** | NVIDIA 物理仿真器，RTX 渲染 | Validator eval 跑这个 |
| **Isaac Lab 2.3.0** | Isaac Sim 之上的 RL training / eval 框架 | 评估框架 |
| **sim-to-real gap** | sim 训的 policy 到真机性能下降 | Nepher 的核心问题域 |
| **RSL-RL** | ETH Zurich 发布的 RL 库，专门 legged locomotion | `scripts/rsl_rl/play.py` 是 miner inference script |
| **best_policy.pt** | PyTorch 保存的 policy 权重 | Miner 提交文件 |
| **Axon endpoint** | Bittensor 的 miner HTTP 服务端点 | 每 miner 必暴露 |
| **SimStore** | Nepher 的 winning policy 开源 registry | 生态 output |
| **EnvHub** | Nepher 托管 custom Isaac Sim env 的 REST + CLI | 环境扩展机制 |

### 2.3 Bittensor 机制前置

- **Miner = 训 policy + 暴露 inference API**：和 Kinitro 类似，但绑定 Isaac Lab 栈
- **Validator 分 GPU 和 CPU 两种模式**：
  - GPU mode (A100+)：跑完整 eval
  - CPU mode：只 weight-setting + burn，不 eval → 降低准入
- **Up to 64 validator permit**：stake-weighted
- **Stake 公式** `α + 0.18 × τ` —— α 权重显著高于 τ，鼓励本子网 α 持有
- **EnvHub 作为开放 env 层**：任何人可上传自定义 Isaac Sim env（用户驱动 asset uploads under dev）

---

## 3. 中心化竞品 / Alternatives

### 3.1 中心化玩家

| 玩家 | 做什么 | 规模 |
|---|---|---|
| **NVIDIA Isaac Lab 自家示例库** | 官方 RL benchmark | 免费，但被动 |
| **Physical Intelligence 内部 Isaac 训练** | π0 / π0.5 训 | 闭源 |
| **GR00T 团队** | Isaac Lab 混合训 | 闭源 partner-only |
| **学术 RL paper leaderboard** | 各论文自报 | 无激励 |

### 3.2 同赛道去中心化

| 项目 | 差异 |
|---|---|
| [[SN26 - Kinitro]] | 纯 MuJoCo + Genesis，generalist policy + ε-Pareto |
| Reboot（getreboot.org）| robot computing，早期 |

### 3.3 对比表

| 维度 | Nepher (SN49) | Kinitro (SN26) | NVIDIA Isaac Lab 官方 |
|---|---|---|---|
| Sim 引擎 | Isaac Sim 5.1 | MuJoCo + Genesis | Isaac Sim |
| Env 扩展 | ✅ EnvHub 用户驱动 | ❌ 固定集 | 半开放 |
| Policy 评分 | 独立 per-task | 跨 env ε-Pareto | 无激励 |
| Validator 硬件 | A100+ or CPU-only | 轻量 backend | N/A |
| 真机 benchmark | ❌ 纯 sim | ❌ 纯 sim | ❌ |
| 团队来源 | Templar miner 转型 | ThreeTau（独立） | NVIDIA |
| 市值 | ~$500K | ~$1-3M | N/A |
| License | Apache/MIT（需 verify） | MIT | 商业 |

### 3.4 为什么 Nepher 可能赢

- **Env 开放扩展（EnvHub）**是 Kinitro 明显缺的——长期看"env marketplace"胜"固定 env 集"
- **和 Isaac Lab 捆绑** = 蹭 NVIDIA 生态红利（miner 自带 Isaac 用户迁移）
- **Templar alumni 团队**有 Bittensor 机制经验，避免新手 subnet 常见 governance 坑

### 为什么可能输

- **Isaac Sim 许可限制**：商用要 license，买家合规是风险
- **纯 sim 同样问题**：真机信号缺失
- **市值太小 + 起步晚于 Kinitro**：先发劣势

---

## 4. 任务定义

### 4.1 Miner 端

**Agent 目录结构**：

```
my-agent/
├── best_policy/
│   └── best_policy.pt          # PyTorch 权重（必需）
├── scripts/
│   ├── list_envs.py            # 列支持的 env
│   └── rsl_rl/
│       └── play.py             # inference script (RSL-RL 风格)
└── source/
    └── <task_module>/          # 任务特定代码
```

**提交命令**：

```bash
nepher-miner submit \
    --path ./my-agent \
    --config config/miner_config.yaml
```

**注册流程**：
1. stake α → 获 UID + hotkey
2. 本地训 policy（任意方法：PPO / SAC / IL / 蒸馏）
3. 用 nepher CLI 打包 + submit
4. 暴露 Axon endpoint（给 validator 调用 inference）

### 4.2 Validator 端

**两种模式**：

| 模式 | 硬件 | 做什么 |
|---|---|---|
| **GPU mode** | NVIDIA A100+ | 拉 miner policy → Isaac Lab 2.3 跑完整 episode → 算成功率 → weight |
| **CPU mode** | 普通 VPS（~200 MB RAM） | 只做 weight-setting + burn，不 eval |

**Validator 权限 tier**：
- Top 64 by stake + emission 获 permit
- Stake weight ≥ 1,000（α + 0.18×τ）
- 用 `btcli weights commit` 或 SDK 上链

**执行流程**（基于公开描述推测）：
1. Poll miner axon endpoint list
2. 下载 policy checkpoint
3. 在 Isaac Lab 中 load 指定 task env（locomotion / manipulation）
4. 跑 N episodes，记录 success + cumulative reward
5. 打分 → 上链

### 4.3 端到端例子

```
Bob 训 Unitree Go2 quadruped locomotion policy
→ checkpoint 保存到 best_policy/best_policy.pt
→ nepher-miner submit ...
→ Axon 启动在 http://bob-miner:8091
→ Validator Alice（A100）拉 checkpoint，在 Isaac Lab quadruped_flat env 跑 10 episodes
→ 平均成功率 72%，reward 1380
→ weight 2.1% → 上链 → Alice 的 validator signal 参与 Yuma
```

---

## 5. 评分机制

### 5.1 核心原理

**公开信息有限**，基于 README + Phase 1 描述推断：

- Per-task success rate（或 cumulative reward）为主信号
- 每 env 独立打分（**不像 Kinitro 强制 cross-env**）
- Yuma 共识聚合多 validator 评分

**重要开放问题**：
- 是否有跨 task normalization？
- 是否会随 env 动态调整权重（比如新 env 权重高以鼓励 frontier）？
- 抄袭 / 复制 policy 的 detection？

→ **这是 Nepher 目前最大的文档空白，需要社区 engage 获取**。

### 5.2 客观性打分：7/10

- ✅ Sim success rate 是数字
- ✅ 开源仓库，部分逻辑可审
- ⚠️ 评分具体代码未完全公开
- ⚠️ 任务集 curated by Nepher team（中心化裁判）

### 5.3 Reward 分布

- Per-task 独立 → 多任务 miner 可分散 risk
- 不像 Kinitro 的 ε-Pareto 那么极端 winner-take-all
- 对新 miner 相对友好（每 env 是独立 pool）

### 5.4 EnvHub 影响 reward 分配

- 用户上传 env → 成为正式 tournament track → validator eval 该 env
- **开放 env 扩展** = 长尾 miner 的 opportunity（和 Kinitro 固定集不同）

---

## 6. 矿工博弈

### 6.1 已知作弊向量（结合常规 + Nepher 特性）

| 向量 | 状态 |
|---|---|
| 直接复制公开 policy checkpoint | **未明确防御**（可能靠哈希 + 抽查） |
| 在 Isaac Lab 特定随机 seed 上 overfit | 需要 validator seed 轮换（文档未明） |
| Submit 超大 policy（堆 param） | 未限制 policy size（设计空白） |
| Sybil 多 UID 提相似 policy | 需 stake cost 抑制 |
| EnvHub 自己上传自己 env + 自己 dominate | **治理问题**，需第三方审 env 或独立 eval |

### 6.2 文档对抗作弊薄弱

这是 Nepher 目前**最大质量风险**：README 明确提到 GPU sandbox eval 合并，但**没有文档化 anti-cheat / replay DB / policy hash 黑名单**。

**对比 Kinitro**：Kinitro 的 ε-Pareto 本身就是 sybil/copy-proof by design，Nepher 必须**额外加 detector**。

### 6.3 历史事件

- 2025-11 注册，快速进入 Phase 1 build
- 2026-01 v0.1.0 / v0.1.1 PyPI release
- 2026-03 GPU sandbox merged
- 社区关注度在 dTAO 观察圈（Punisher / backprop.finance）开始出现

---

## 7. 链上数据快照（2026-03 时点）

| 指标 | 值 |
|---|---|
| α 价格 | **0.00922 TAO (~$2.64)** |
| α 市值 | **~1.8K TAO (~$500K)** |
| Emission | 0.62% / epoch |
| Root propensity | 44% |
| Validator 最低 stake | 1,000 weighted |
| GitHub 星数 | 1 star, 1 fork（**极早期**） |
| Commits | 92 |

**观察**：
- 极小市值 = 高 beta / 高风险
- 技术成熟度（Isaac Lab 接入 + CLI 打包 + SimStore 承诺）**超过市值对应预期** → 可能被 under-priced
- 但 anti-cheat + reward function 不透明 → validator 信任待建立

---

## 8. 三层估值

### Layer 1（现金流）
- 无公开外部客户
- 商业化 placeholder：SimStore 下游、EnvHub 托管
- **Score**：**低**

### Layer 2（能力）
- Isaac Lab 2.3 集成完成（这本身是 non-trivial 工程）
- EnvHub REST/CLI 基础框架已出
- Policy submission CLI 流程通
- anti-cheat 与 reward logic 文档不足
- **Score**：**中**

### Layer 3（叙事 / 代币）
- 最强叙事：
  - "Templar miner 自营的 robotics 子网"（社区信任传承）
  - "Bittensor 第一个 Isaac Lab 子网"
  - SimStore 开源承诺
- 风险：
  - 和 SN26 Kinitro 正面重叠
  - 市值太小 attention 不够
- **Score**：**中低**（需要 Phase 3 hackathon 破圈）

---

## 9. 风险

### 🔴 致命级

**R1 — Anti-cheat 文档缺失**
- Policy 复制 / overfit / env 自持不明防御
- 若暴露作弊案例 → 信任崩盘
- **缓解**：尽快公开 replay DB + policy hash 黑名单机制

**R2 — 和 SN26 Kinitro 正面竞争**
- 同一小池子争 robotics narrative / 客户预算
- 两边都小 → 市场分裂不利
- **缓解**：明确差异化（Isaac Lab vs MuJoCo + Genesis；per-task vs ε-Pareto；EnvHub vs 固定集）

### 🟠 严重级

**R3 — 纯 sim 问题**
- 同 Kinitro 问题：没真机 benchmark
- 对 VLA 基座客户付费意愿弱
- **缓解**：合作真机 benchmark 节点（Axis / 学术 lab）

**R4 — Isaac Sim 商用 license**
- NVIDIA Isaac Sim 非商用免费，商用需 license
- 下游 buyer 合规是风险
- **缓解**：Dev-only 定位 + buyer 自负合规

**R5 — 小团队风险**
- 4 contributor（90 commits） → 关键人员流失即崩
- **缓解**：吸引更多 contributor + governance 去中心化

### 🟡 可控级

**R6 — EnvHub 自持 attack**（自己上传自己 dominant env）
**R7 — Isaac Lab 版本升级节奏** — 每次 breaking change 要 migrate eval
**R8 — Market cap 太小** → α 流动性差，validator 激励不稳
**R9 — Policy size 未限制** — 未来大 miner 用 VLM 堆分

---

## 10. 对"具身智能子网 group"的战略意义

| 你的 Group | Nepher 对应 |
|---|---|
| L1A 机器人合成训练数据子网 | ❌ 不做 |
| L1B VLA 轨迹子网 | ❌ 不做 |
| L2 RL Env 机器人 track | ⚠️ **EnvHub 已是雏形**，但 Isaac-only |
| L3 Robot-Templar | ⚠️ Nepher winner policy **部分等价** L3 输出（但不是 from-scratch 训 VLA 基座） |

**关键发现**：**Nepher 的 EnvHub = 你 L2 env marketplace 的早期版本**。

- **如果 L2 要做**：要么**合作 EnvHub**（你做 Isaac Lab 外的 MuJoCo / Genesis 扩展 + marketplace infra），要么**独立做 multi-sim env marketplace**（差异化为 "Isaac + MuJoCo + Genesis 都支持"）
- **合作信号**：Templar alumni 团队和 SN3 技术栈熟，对你 **L3 Robot-Templar** 是**天然合作对象**（你需要 DeMo 压缩 + Templar 共识经验）

**可行合作路径**：
1. 接触 akhenova / Superstar221 / qvantax（GitHub 联系）
2. 探讨 EnvHub → 你 L2 marketplace 兼容层
3. Robot-Templar 的 DeMo 实现咨询（他们是 Templar 老人）

**如果合作不成**：
- L2 做 **multi-sim env marketplace**（Isaac + MuJoCo + Genesis）正面 superset
- L3 Robot-Templar 继续独立推（Nepher 不做 VLA 基座）

---

## 11. 参考资源

### 官方
- GitHub：[nepher-ai/nepher-subnet](https://github.com/nepher-ai/nepher-subnet)
- EnvHub：[envhub.nepher.ai](https://envhub.nepher.ai)
- PyPI：`pip install nepher`
- SubnetAlpha：[subnetalpha.ai/subnet/nepher-robotics](https://subnetalpha.ai/subnet/nepher-robotics/)
- Taostats：[taostats.io/subnets/49](https://taostats.io/subnets/49)
- Backprop：[backprop.finance/dtao/subnets/49-nepher](https://backprop.finance/dtao/subnets/49-nepher)

### 外部引用
- [NVIDIA Isaac Sim](https://developer.nvidia.com/isaac/sim)
- [NVIDIA Isaac Lab 2.3 docs](https://isaac-sim.github.io/IsaacLab/)
- [RSL-RL (ETH Zurich)](https://github.com/leggedrobotics/rsl_rl)

### 社区信号
- [Punisher 观察：Templar miners 转 subnet owner](https://x.com/CryptoZPunisher/status/1990083685740068908)

### Bittensor 相关
- [[SN26 - Kinitro]] — 姊妹 robotics 子网（generalist / ε-Pareto 路线）
- [[SN3 - Templar]] — 团队起源子网
- [[SN62 - Ridges AI]] — 架构参考（也是 agent tournament 模式）
- [[../子网 Brainstorm/具身智能/00 - 索引|具身智能 Group 索引]]
- [[../子网 Brainstorm/具身智能/Subnet Group 叙事与路线图]]

---

## 返回

→ [[00 - 索引|子网解剖索引]]
