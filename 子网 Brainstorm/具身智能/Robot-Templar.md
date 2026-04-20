---
title: Robot-Templar（去中心化开源 VLA 基础模型子网）
tags: [brainstorm, embodied-ai, vla, foundation-model, templar, decentralized-training, distillation-reward]
stage: L1
created: 2026-04-18
updated: 2026-04-18
rank: A 级（具身三子网之一，新 idea）
inspired_by: 子网解剖/SN3 - Templar
---

# Robot-Templar（去中心化开源 VLA 基础模型子网）

> **一句话**：把 [[子网解剖/SN3 - Templar|SN3 Templar]] 用于训 LLM 的机制（gradient 共享 + DeMo 压缩 + Byzantine 容错 + validator 评 loss）套到 **VLA 基础模型训练**——矿工 = GPU 节点贡献 gradient，validator = 聚合 + 在真实机器人 benchmark 上评 loss 做 reward；产出一个**完全开源的 π0 级 VLA**（"The Open π0"）。

> **和 [[机器人合成训练数据子网]] / [[VLA 轨迹子网]] 的区别**：那两个卖**数据**，本子网**消费数据训模型**，输出**基础模型 checkpoint**。在三层栈里本子网是 L3 最上层。

---

## 0. 给小白的 5 分钟版

### 0.1 SN3 Templar 做了什么

SN3 Templar 是 Bittensor 上最成熟的**去中心化训 LLM 子网**：

- 矿工 = 跑 GPU 的节点，每步拿当前共享 model state，用自己的数据算 gradient，上传 gradient
- DeMo（Decoupled Momentum）把 gradient 压缩到 1/100-1/1000 size，让全球分布式训练可行
- Validator 聚合 gradient + 评估 per-miner loss 贡献
- Byzantine 容错：恶意 gradient 被自动识别 + 排除
- 最终产出：一个**完全开源 + 去中心化训练历史可审计**的 LLM

核心贡献：**证明了 decentralized pretraining 可以 work**（不是只能跑小模型的 toy），2025 年它训出的 15B 模型在 Hugging Face leaderboard 上和中心化训的同 size 模型 gap < 5%。

### 0.2 为什么 VLA 是 Templar 机制的下一个金矿

**机器人领域 2026 年的核心问题**：
- π0 闭源，Physical Intelligence $4B 估值 = π0 是它的最大护城河
- GR00T N1 开源但只覆盖 NVIDIA partner embodiment
- OpenVLA-7B 是 2024 模型，已落后
- **没有社区拥有的、持续迭代的、跨 embodiment 的 VLA 基础模型**

这和 2023 年 LLM 缺 "社区版 GPT-4" 的情况完全同构。**Templar 对 LLM 起的作用，Robot-Templar 可以对 VLA 起**。

### 0.3 Robot-Templar 和 Templar 的一一映射

| Templar (LLM) | Robot-Templar (VLA) |
|---|---|
| 矿工 = GPU 节点贡献 gradient | 矿工 = GPU 节点贡献 VLA gradient |
| 输入数据 = web corpus (FineWeb / Pile) | 输入数据 = Open-X + LeRobot Hub + 本协议下 Subnet #1 / #2 数据 |
| Base model = Llama-like decoder | Base model = π0-open / OpenVLA-7B / GR00T N1 |
| Loss = next token prediction | Loss = action prediction (L2 / flow matching) |
| DeMo gradient 压缩 | DeMo + VLA-specific（视觉 token 稀疏化） |
| Validator 评 held-out perplexity | Validator 评 held-out action 预测误差 + 真实 benchmark 成功率 |
| 产出 = 开源 LLM checkpoint | 产出 = 开源 VLA checkpoint（"The Open π0"） |

### 0.4 这个子网做什么（一句话）

- **矿工**：跑 GPU 节点，拉当前 VLA 共享 state，用自己拿到的数据（开源 + 付费 / 订阅 Subnet #1/#2/#5）算 gradient，DeMo 压缩后上传
- **Validator**：聚合 gradient → update master state → 在**held-out 真机 benchmark + sim benchmark**上测 loss + 成功率 → per-miner 贡献评分
- **Reward**：per-miner 的 gradient 对 global loss / benchmark 的边际贡献 = α
- **输出**：每 N tempo 发布一个新 VLA checkpoint 到 HuggingFace，完全开源

### 0.5 和其他子网的关系

```
Subnet #6 Robot-Templar         ← VLA 基础模型层（本子网）
   ↑ 消费数据
Subnet #5 RL Env 机器人 track    ← 环境层
   ↑ 消费数据
Subnet #1 机器人合成训练数据子网  ← 数据层
Subnet #2 VLA 轨迹子网          ← 数据层

外部数据源：Open-X / LeRobot Hub / Axis / 公开学术数据
```

---

## 1. 为什么这件事值得做（WHY）

### 1.1 锚定事件：VLA 开源窗口 + Templar 技术成熟双叠加

| 时间 | 事件 | 意义 |
|---|---|---|
| 2024-06 | OpenVLA-7B 开源 | 首个可 fine-tune 开源 VLA，社区有了起点 |
| 2024-10 | π0 论文 + Physical Intelligence $400M | VLA 成 AI 最 hot 赛道，闭源壁垒形成 |
| 2025-02 | **NVIDIA GR00T N1 开源** | 第二个开源 VLA，humanoid 专精 |
| 2025-03 | **SN3 Templar 15B 模型 closing gap** | decentralized pretraining 技术路线验证 |
| 2025-04 | PI $400M B 轮 | π0 闭源壁垒巩固 |
| 2025-09 | Skild AI $4.5B Series A | 又一个闭源 VLA 巨头 |
| 2025-11 | π0.5 发布，open-world generalization | 数据需求 × 10，单公司负担不了 |
| 2026-Q1 | Anthropic + Google 都启动 robotics data 团队 | LLM lab 进场推高数据价格 |
| 2026-Q1 | DeMo 算法论文发表 + 社区复现 | Templar 技术栈外部可用 |

**核心 insight**：VLA 闭源化 = 2023 年 GPT-4 闭源的 **replay**。当年 LLaMA + Mistral + Qwen 回应 GPT-4，现在需要一个**社区拥有的 π0**。Bittensor 是唯一已验证可以做 decentralized foundation model training 的 protocol。

### 1.2 市场规模

| 维度 | 数字 | 备注 |
|---|---|---|
| 2026 VLA 基础模型市场 | **$500M-1B/年** | 按 fine-tune 客户 + API 推算 |
| 2028 推算 | **$5-10B/年** | Humanoid 量产拉动 |
| Physical Intelligence 自家估值 | $4B | 证明单 VLA 基座值多少钱 |
| Skild AI 自家估值 | $4.5B+ | 同上 |
| 开源 VLA 潜在 TAM | $100-300M/年 | 参考 LLaMA ecosystem 估算 |

**TAM 来源**：不直接卖模型 API，而是：
1. **下游 fine-tune 客户付费 inference 节点**（类 HuggingFace Inference Endpoints）
2. **企业订阅最新 checkpoint + 私有 fine-tune 服务**
3. **核心 emission 来自 VLA 性能 benchmark 分 = 客户之外的价值捕获**

### 1.3 为什么去中心化在 VLA 上真有优势

**对比通用 LLM pretraining 的去中心化**（Templar 已证明可行），VLA 训练**有额外的去中心化优势**：

1. **数据源本身就分布式** — 本协议 Subnet #1/#2/#5 天然供给，不需 centralized corpus
2. **跨 embodiment co-training** — π0 / GR00T 都论证 multi-embodiment 数据混训涨点，和分布式 gradient 混合天然契合
3. **Compute 门槛中等** — 训 7B VLA 比 70B LLM 便宜一个 order，Templar 式协作可真正达到 frontier
4. **开源竞争对手弱** — LLM 开源有 Meta/Mistral/Qwen 三家巨头，VLA 开源只有 OpenVLA（2024 旧）+ GR00T（NVIDIA 受限），空间大

### 1.4 竞品全景

**闭源（即买家）**
| 玩家 | VLA | 状态 |
|---|---|---|
| Physical Intelligence | π0 / π0.5 | 闭源，估值 $4B |
| Skild AI | Skild One | 闭源，估值 $4.5B |
| Figure | Helix | 闭源 |
| Google | Gemini Robotics | 闭源 |
| Tesla | Optimus 内部 | 闭源 |

**开源（即直接竞品）**
| 玩家 | 模型 | 弱点 |
|---|---|---|
| NVIDIA GR00T N1 | humanoid VLA | NVIDIA partner lock-in，迭代慢 |
| OpenVLA-7B (Stanford) | 通用 VLA | 2024 旧，无持续更新 |
| LeRobot team (HF) | 工具链 + 社区 | 不训 frontier 模型 |
| 学术 lab 各自小 VLA | 零散 | 无统一 leaderboard |

**Bittensor 内部**
| 子网 | 与本子网 |
|---|---|
| SN3 Templar | 技术母体，本子网 = fork + 改基座 |
| SN9 IOTA | 训 LLM 的 alternative 路径，参考 |
| SN56 Hippius / 其他 train 子网 | 都不做 VLA |

### 1.5 关键 gap

**现状**：
- 开源 VLA 落后闭源 12-18 个月
- 没有 frontier-grade 社区 VLA
- 数据去中心化（本协议其他子网）已经在做，但没人把数据"吃进去"训 frontier 模型

**我们的 niche**：
- **"The Open π0"**：社区拥有的 frontier VLA，持续迭代
- **三子网闭环**：数据 → env → 模型全栈上链
- **Templar 技术栈 proven**：不是 0→1 发明，是 1→N 迁移

---

## 2. 这个子网做什么（WHAT）

### 2.1 战略路径：三阶段

**阶段 1（0-6 月）：从 OpenVLA-7B 起步，closing gap to π0**
- Fork OpenVLA-7B checkpoint 作 warm start
- 数据：Open-X Embodiment + LeRobot Hub + 协议内 Subnet #1/#2 早期数据
- 目标：在 LIBERO / SIMPLER-Env 上达到 π0-base 90% 水平
- Model size：7B（和 OpenVLA 同）

**阶段 2（6-12 月）：架构升级到 π0.5 级**
- Vision backbone 升级（PaliGemma-3B → Gemma3-4B）
- Action head：flow matching（π0 风格）替代 diffusion
- 混合 embodiment co-training：Franka + SO-100 + Unitree + 长尾
- 目标：LIBERO / SIMPLER / RoboCasa 三 suite 上超 OpenVLA，追平 GR00T N1

**阶段 3（12-24 月）：frontier 新架构**
- 基于社区 idea iterate（可能是 Dual-System / World Model integration）
- Scale：尝试 30B-70B
- 目标：和 π0.5 gap < 10%

### 2.2 核心架构

```
[输入] 
  多相机图像 + 指令文本 + proprio
     │
     ▼
[Vision 编码器]  (PaliGemma / Gemma3 / CLIP-ViT)
     │
     ▼
[Cross-modal Transformer] (主干)
     │
     ▼
[Action Head]  (Flow Matching or Diffusion)
     │
     ▼
[输出]  action sequence
```

每个模块都是 Templar 网络中 gradient 聚合的 target。

### 2.3 矿工角色（GPU 节点）

**矿工画像**：
- 中小规模 GPU 集群（8-64 × A100/H100）
- Bittensor 矿工老手（SN3/SN9/SN56 现有矿工自然迁移）
- 学术 robotics lab（有 GPU + 关心 VLA）
- 独立 AI infra 公司（Runpod 上租 GPU 打钱）

**每 tempo 做什么**：
```
M0 ─ pull 当前 master VLA state + global data manifest
M1 ─ 从分配的 data shard 拉数据（shard 哈希 + seed 决定）
     Shard 来源优先级：
       1. 本协议 Subnet #1/#2 数据（link 到 α payment）
       2. Open-X Embodiment public
       3. LeRobot Hub public
       4. 自愿贡献的私有数据
M2 ─ forward + backward on shard (local batch)
M3 ─ DeMo + VLA-specific compression (视觉 token 稀疏化)
M4 ─ 上传 compressed gradient + metadata
M5 ─ （可选）下载其他 miner gradient 做本地 optimizer step
```

**频率**：每 tempo 10-100 个 gradient update（取决于硬件）。

### 2.4 Validator 角色

**Validator 做三件事**：

1. **Gradient 聚合**：按 stake-weighted 聚合所有 miner 上传的 compressed gradient，apply 到 master state
2. **Per-miner 贡献评分**：
   - 用 leave-one-out 方式估计每个 miner gradient 对 **held-out action loss 下降**的贡献
   - 恶意 / 无信号的 gradient → 0 分
   - 贡献值 → reward weight
3. **Benchmark 评估**（每 N tempo 跑一次）：
   - 在 LIBERO / SIMPLER-Env / RoboCasa 上跑 master state
   - 成功率数据公开，作为模型"健康度 monitor"
   - **真机 benchmark**（和合作 lab / Axis 建的 real-robot eval 节点）季度抽样

**Validator 成本**：
- Master state sync + gradient aggregation（bandwidth 密集型）
- LOO 评估（每 miner ~几分钟 GPU）
- Benchmark eval（每 N tempo ~几 GPU-hour）
- 估算单 validator 月成本：**$80-150K**
- Validator 分成必须 ≥ 50%（比一般子网高，因为 compute heavy）

### 2.5 输出：开源 checkpoint release cadence

- **每 7 天**：发新 master checkpoint 到 HuggingFace `bittensor/robot-templar`
- **每月**：发 benchmark report + 开源训练历史 audit log
- **每季度**：major version release（arch 升级 / scale up）

### 2.6 收入路径

1. **Inference endpoint 订阅**：HF Inference Endpoints / Runpod / Together 式，按调用付费，分成回协议
2. **企业私有 fine-tune 服务**：客户付费拿最新 checkpoint + 定制训练
3. **基础模型 benchmark 分账户**：客户（下游 VLA 公司）订阅 "每周 benchmark report + 最新 checkpoint" 服务
4. **长期**：赌 frontier VLA 开源估值 = LLaMA ecosystem 千万美金级

---

## 3. 风险 + Devil's Advocate（RISK）

### 🔴 致命级

**DA1**：*"VLA 训练需要**真实机器人 benchmark** 做 ground truth，sim benchmark 会 drift，子网长期会训出"擅长 sim 不擅长真机"的废模型。"*
- Reply：
  - 承认这是最大风险
  - 反制：
    1. 真机 benchmark 节点（和 4-6 个合作 lab + Axis 建，季度评估）
    2. Sim benchmark 选择"已验证 real-sim correlation 高"的（SIMPLER-Env 就是为此设计）
    3. 客户付费信号纳入 reward（客户真下载 checkpoint + 说好用 = 加权）
  - 长期解决：Bittensor 内部建"real-robot-as-a-service"子网提供 hold-out rollout

**DA2**：*"Templar 训 LLM 用 FineWeb 几 T token，数据事实上无限；VLA 的 Open-X 才几百万 episode，分布式训练 data-starved 也涨不动。"*
- Reply：
  - 直接把本协议 Subnet #1/#2/#5 的数据**链上订阅**进来
  - α 付费矿工（本子网出 α 给数据子网）= 数据子网额外 TAM，自强化飞轮
  - 外部数据扩展：LeRobot Hub（每周新增 100+ dataset）+ 学术 release
  - VLA 确实数据稀缺，但**稀缺本身就是我们的价值**——一个能把稀缺数据最大化利用的开源机制

### 🟠 严重级

**DA3**：*"Physical Intelligence 永远领先 12-18 个月，The Open π0 追不上。"*
- Reply：
  - LLaMA vs GPT-4 gap 也 12-18 月，但 LLaMA 生态最终比 GPT-4 覆盖更多场景
  - 开源优势：长尾 embodiment / 任务 / 语言 PI 不做
  - 社区贡献的 data + env 最终会把本子网推到 frontier

**DA4**：*"DeMo 压缩对 transformer LLM 验证 OK，对 VLA 的 vision token（稀疏）+ action head 不一定 work。"*
- Reply：
  - L1 阶段先验证：小 VLA (1B) + DeMo 能否 closing gap to centralized
  - 如果 fail，用 vanilla gradient + 更高带宽 validator（成本上升 3-5×）仍可行
  - 有 backup 方案：参考 SN9 IOTA 的模型切片训法

**DA5**：*"Validator compute 成本 $80-150K/月，除非 α 价格爆涨否则 validator 跑不动。"*
- Reply：
  - Validator 分成 ≥ 50%，进 top-10 子网就盈亏平衡
  - 企业订阅收入回流可覆盖（"谁付 validator，谁拿 checkpoint 首发"）
  - 长期：Hybrid validator 模式，部分 eval outsource 给专门 eval 子网

**DA6**：*"训练时间跨度长（一个 major version 3-6 月），矿工经济激励难维持。"*
- Reply：
  - 按 gradient 贡献 per-tempo 结算，不等 version 完成
  - 长期 matter：checkpoint release 时给贡献 miner 比例分账
  - Checkpoint 使用所得收入 retrospective 按历史贡献分

### 🟡 可控级

**DA7**：*"NVIDIA GR00T N1 不断开源迭代，挤占 Open VLA 位置。"*
- Reply：
  - GR00T 只覆盖 NVIDIA partner embodiment，长尾空间大
  - Robot-Templar 对齐 GR00T 数据 schema，后期可 co-train
  - 甚至可以 fork GR00T N1 作为后期 warm start

**DA8**：*"SN3 Templar 自己都在卷 LLM，会不会直接延伸做 VLA 把我们 outcompete？"*
- Reply：
  - Templar focus LLM，VLA 是独立垂直
  - 甚至可以作为**合作**：Templar team 共建 Robot-Templar，共享 DeMo stack

**DA9**：*"Gradient 上链 / 数据订阅 / checkpoint release 的知识产权 / licensing 复杂。"*
- Reply：
  - MIT / Apache 2.0 作 license 基线
  - 数据合规：订阅链内数据子网时沿用数据子网的 license
  - Checkpoint 明确不含专利技术（无 π0 代码 / NVIDIA Isaac 专有组件）

### 🟢 轻微级

**DA10**：*"VLA 范式可能被 world model / video gen 取代。"*
- Reply：
  - 概率低（π0.5 / GR00T / Gemini Robotics 都在 double down VLA）
  - 即使转向，本协议基础架构（decentralized training）可以迁移新范式

---

## 4. 11 条金标准评分

| 条 | 状态 | 说明 |
|---|---|---|
| **A1. 客观打分** | ✅ | Per-miner gradient 贡献 + benchmark 成功率都是数字 |
| **A2. 作弊小** | ✅ | Templar 已验证 Byzantine tolerance |
| **A3. 去中心化必须** | ✅ | 闭源 π0 的 answer，本质上必须社区拥有 |
| **B4. 真实付费方** | ⚠️ | Inference 订阅模式 + 企业 fine-tune，比数据子网 abstract |
| **B5. TAM** | ✅✅ | $500M-1B (2026) → $5-10B (2028) |
| **B6. 现金流** | ⚠️ | 需要 inference endpoint + 企业订阅 build 起来 |
| **C7. Validator 成本** | ⚠️⚠️ | $80-150K/月，最高 risk |
| **C8. Reward latency** | ✅ | Per-tempo gradient 评估 |
| **C9. 冷启动** | ⚠️ | 需 warm-start OpenVLA + Open-X 数据作 bootstrap |
| **D10. 大厂不愿做** | ✅ | PI / Skild 闭源战略；NVIDIA GR00T 受限 partner |
| **D11. GPT-5 不行** | ✅✅ | 基础模型训练，GPT-5 不能替代 |

**最大风险**：C7 Validator 成本 + B6 现金流 build-up。

---

## 5. 与具身三子网的关系（FAMILY）

### 5.1 三层生产栈的顶点

```
Subnet #6 Robot-Templar       ← 基础模型（本子网）
     ↑ 消费 env / 数据
Subnet #5 RL Env 机器人 track  ← 环境层
     ↑ 消费数据
Subnet #1 机器人合成训练数据子网
Subnet #2 VLA 轨迹子网         ← 数据层
```

**协议内订阅 loop**：
- 本子网 miner 用 α 向数据子网买数据 → 数据子网 miner 获益
- 本子网 checkpoint 被 env 子网用作 base agent → env 子网降低 validator 成本
- 三子网 α 价格强相关，形成具身 sub-ecosystem

### 5.2 与外部生态

- **HuggingFace**：checkpoint release + inference endpoint 合作
- **LeRobot**：schema 对齐 + 社区共建
- **Axis Robotics**：数据供给 + 真机 benchmark 节点 + inference 早期客户
- **学术 robotics lab**：矿工 + benchmark 节点

---

## 6. 下一步（推进到 L2）

- [ ] **可行性 PoC**：8×A100 集群 + DeMo + OpenVLA-7B 做 1 周 fine-tune 实验
  - 目标：验证 DeMo 压缩对 VLA gradient 的有效性
  - Success metric：和 centralized 同 compute 的训练 gap < 10%
- [ ] **数据源审计**
  - Open-X / LeRobot Hub license 全部 survey
  - 协议内数据子网的订阅接口设计
- [ ] **真机 benchmark 合作**
  - 2-3 个学术 lab (Stanford HAI / Berkeley RDI / CMU) 谈 hold-out rollout
  - Axis Robotics 谈 benchmark 节点
- [ ] **Templar team 沟通**
  - 是否可以 tech transfer DeMo implementation
  - 或者直接 fork SN3 Templar subnet template
- [ ] **Benchmark suite 选择**：
  - v0：LIBERO + SIMPLER-Env
  - v1：+RoboCasa + MimicGen variant
  - v2：真机 hold-out
- [ ] **Release cadence + IP 合规 one-pager**
- [ ] **与 [[RL Env 机器人 track]] + [[机器人合成训练数据子网]] 的订阅机制设计**

---

## 7. 参考

- [[子网解剖/SN3 - Templar]] — 技术母体
- [[子网解剖/SN9 - IOTA]] — 替代技术路线参考
- [[机器人合成训练数据子网]] — 数据供给子网
- [[VLA 轨迹子网]] — 数据供给子网
- [[RL Env 机器人 track]] — 环境供给子网（本子网 base agent 训好后可反哺）
- [[Subnet Idea 1 - 合成训练数据子网]] | [[Subnet Idea 5 - RL Environment Marketplace]]
- [[设计约束 - Validator 成本与 UID 上限]]
- [OpenVLA](https://openvla.github.io/)
- [Physical Intelligence π0](https://www.physicalintelligence.company/blog/pi0)
- [Physical Intelligence π0.5](https://www.physicalintelligence.company/blog/pi05)
- [NVIDIA GR00T N1](https://developer.nvidia.com/blog/announcing-nvidia-isaac-groot-n1/)
- [DeMo (Decoupled Momentum) paper](https://arxiv.org/abs/2411.19870)
- [Open-X Embodiment](https://robotics-transformer-x.github.io/)
- [LeRobot Hub](https://huggingface.co/datasets?other=LeRobot)

---

## 返回

→ [[00 - 索引|具身智能索引]] | [[../00 - 索引|Brainstorm 主索引]]
