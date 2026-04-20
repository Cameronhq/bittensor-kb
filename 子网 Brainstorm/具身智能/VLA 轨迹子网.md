---
title: VLA 轨迹子网（物理具身 Trajectory Marketplace）
tags: [brainstorm, embodied-ai, vla, teleoperation, trajectory-data, distillation-reward]
stage: L2
created: 2026-04-18
updated: 2026-04-18
rank: A 级（物理具身首推 L2）
---

# VLA 轨迹子网（物理具身 Trajectory Marketplace）

> **一句话**：矿工用真实机器人遥操作（teleop）或高保真 sim rollout 采集长任务轨迹——每步记录 **(多视角相机 + 本体感知 + action)**，上传；validator 把这批轨迹喂给开源 VLA 基座（π0-open / GR00T N1 / OpenVLA-7B）做 SFT，看它在私有评测集（LIBERO / SIMPLER-Env / RoboCasa hold-out）上的成功率提升多少——提升越多，矿工 α 越多。

> **和 [[机器人合成训练数据子网]] 的根本区别**：那个是大规模**sim 合成**（量大 / 单价低 / 用于 pretrain），本子网是**真实遥操作 + 高保真 sim rollout 混合**（量小 / 单价高 / 用于 VLA fine-tune & grounding）。两个子网是 complementary 双子星。

---

## 0. 给小白的 5 分钟版

### 0.1 "VLA" 是什么

**VLA = Vision-Language-Action model**，机器人基础模型的新范式。

输入：
- 视觉（多个相机画面）
- 语言指令（"把桌上的杯子放到水槽里"）
- 本体状态（关节角度、末端执行器位置）

输出：
- Action 序列（关节目标 / 末端位置目标 / 夹爪开合）

**代表作**：
- **Google RT-2**（2023-07）首个用互联网 + VLM 数据训的 VLA
- **OpenVLA-7B**（2024-06 开源）Stanford + Google，成为开源基线
- **Physical Intelligence π0 / π0.5**（2024-10 / 2025-11）闭源，但论文详尽
- **NVIDIA GR00T N1**（2025-02 开源）humanoid VLA，混合数据
- **Figure Helix**（2025-03）Figure 自家 VLA
- **Google Gemini Robotics**（2025-Q2）基于 Gemini 2.0 的 VLA

### 0.2 VLA 为什么缺数据

VLA 模型本身已经很强（Gemini / GPT-4V 级视觉理解 + language grounding），**但它们缺的是 action 端的训练数据**。

三个特点让 VLA 数据特别稀缺：

1. **必须真机跑**：纯 sim 训练出来的 VLA 在真机上会 out-of-distribution fail，**真实机器人真实遥操作是 irreplaceable 的 grounding**
2. **任务长**：一个"叠衣服 / 整理厨房"任务 3-10 分钟，一条轨迹涵盖几百步决策
3. **多视角 + 多模态**：头部相机 + 腕部相机 + 深度 + 力觉 + 本体感知，单 episode 几百 MB

Physical Intelligence 为了训 π0 花了 **10,000 小时 teleop**，估算 $15M+ 成本，这还只是一个 lab 一个模型一次。

### 0.3 "轨迹"到底长什么样

一条 VLA trajectory ≈ 几百到几千个时间步，每步：

```
{
  "t": 42,
  "obs": {
    "image_head": "head_cam/0042.png",      # 头部相机 RGB
    "image_wrist": "wrist_cam/0042.png",     # 腕部相机 RGB
    "depth_head": "depth/0042.exr",          # 可选
    "proprio": [j1...j7, gripper_state],     # 关节 + 夹爪
    "end_effector_pose": [x, y, z, qx, qy, qz, qw]
  },
  "action": [dx, dy, dz, drx, dry, drz, gripper_cmd],
  "language": "pick up the red block and put it in the blue bowl",
  "done": false,
  "meta": {
    "embodiment": "franka_panda_v2",
    "teleop_device": "vive_tracker" | "spacemouse" | "dobb_e_stick",
    "operator_id_hash": "sha256:...",
    "environment": "kitchen_home_01"
  }
}
```

格式标准已经出现：**LeRobot Dataset schema**（HuggingFace）、**Open-X Embodiment RLDS**（Google）。子网 v0 直接对齐 LeRobot。

### 0.4 这个子网做什么（一句话）

- **矿工**：
  - 真实遥操作选项：自己有机器人（Koch / SO-100 / ALOHA / Franka / Unitree G1）+ 遥操作设备（Vive Tracker / SpaceMouse / VR glove）
  - 低成本采集选项：[Dobb·E](https://dobb-e.com/) / UMI / HPT（手持夹爪）
  - 仿真增强选项：真实 seed 轨迹 + MimicGen 合成扩增
- **Validator**：拿到轨迹后做一个 **micro fine-tuning 实验**——base VLA（OpenVLA-7B / π0-open / GR00T N1）加载 → LoRA fine-tune on miner 数据 → 在 hold-out 评测集测成功率
- **Reward**：成功率 delta = 轨迹训练价值

### 0.5 为什么去中心化在这里有真正优势

> ⚠️ 和 Idea 1 母 idea / [[机器人合成训练数据子网]] 不同：本子网**依赖真实硬件**，所以必须论证"全球分布式硬件拥有者 > 中心化 teleop farm"

**中心化 teleop farm 做不到的三件事**：

1. **Embodiment 多样性（最关键）**
   - Physical Intelligence 自家 farm 大概 10-30 台 Franka；GR00T 团队有 H1 + Optimus-like，规模 50 量级
   - 全球实际机器人存量：Unitree Go2 / G1 几万台、Franka 几万台、SO-100 / Koch 开源机器人社区几千台、各大学实验室零散几千台
   - **真实 embodiment diversity 的长尾只能通过 permissionless 汇集**

2. **环境 / 场景多样性**
   - 中心化 lab 只能在公司/实验室环境里搭场景
   - 真实"家居 / 办公室 / 小店 / 车库 / 餐厅"必须在真实现场采
   - 分布式矿工天然覆盖千千万万真实环境

3. **小众语言指令 grounding**
   - VLA 训练数据 95%+ 英语 instruction
   - 中日韩印法德阿拉伯语指令 + 本地物体命名（"mamak" / "tiffin" / "wok"）grounding 数据极稀缺
   - 和 CU Trajectory 的多语言论点同构

**但要诚实承认**：
- 遥操作技能不是零门槛，非所有地理都有 teleop-capable 矿工
- 真机硬件 capex 高（最便宜 SO-100 ~$200，Franka ~$30k，H1 ~$100k）
- 矿工画像 = 机器人开源社区爱好者 + 大学实验室学生 + 中小机器人公司操作员

### 0.6 术语速查

| 术语 | 一句话 |
|---|---|
| **Teleoperation / teleop** | 人通过操控设备远程/直接控制机器人 |
| **VLA** | Vision-Language-Action，机器人基础模型 |
| **LeRobot** | HuggingFace 机器人数据/模型标准化框架 |
| **Open-X Embodiment** | Google 牵头的 22 机构多机器人数据集 |
| **RLDS** | Reinforcement Learning Dataset schema |
| **LIBERO** | 130 个 manipulation 任务的评测集 |
| **SIMPLER-Env** | Google 2024-06 发布的 sim-to-real 评测，包含真实 rollout |
| **RoboCasa** | UT Austin 的厨房家居 sim benchmark |
| **Dobb·E** | NYU 开源的低成本手持夹爪采集工具 |
| **UMI** | Universal Manipulation Interface（Stanford） |
| **HPT** | Heterogeneous Pre-trained Transformer |
| **MimicGen** | NVIDIA 从 1 demo 自动扩增到 N demo 的工具 |
| **ALOHA** | Stanford 双臂遥操作开源平台 |
| **SO-100 / Koch** | LeRobot 社区低成本开源机械臂 (~$200) |

---

## 1. 为什么这件事值得做（WHY）

### 1.1 锚定事件：VLA 军备竞赛 + 数据瓶颈共识化

| 时间 | 事件 | 含义 |
|---|---|---|
| 2023-07 | Google RT-2 | 首个 VLA，13 机器人 17 月仅 1.3 万 ep，数据即壁垒 |
| 2023-10 | Open-X Embodiment 22 机构合作 | 行业共识：数据必须联合 |
| 2024-06 | **OpenVLA-7B 开源** | 给了社区可 fine-tune 的基座，打开长尾 |
| 2024-10 | **Physical Intelligence π0** | 10k hr teleop，$400M/$4B 估值 |
| 2025-01 | **OpenAI Operator launch** | 验证 "长轨迹 trajectory 数据" 是 frontier lab 核心投入 |
| 2025-02 | **NVIDIA GR00T N1 开源**（混 sim + real） | 行业共识："纯真实不够、纯 sim 不够，必须混合" |
| 2025-03 | **Figure 02 + Helix** 商用爬坡 | Humanoid 量产预示数据需求 10× 增长 |
| 2025-04 | **Physical Intelligence $400M 融资** (a16z / Thrive) | 数据驱动的 VLA 成为最 hot 赛道 |
| 2025-09 | **Skild AI $4.5B Series A** | 通用 policy 基座，预算 100M+ 级数据 |
| 2025-10 | **LeRobot Dataset Hub 10k+ datasets** | 社区采集工具链成熟 |
| 2025-11 | **π0.5 open-world generalization** | 数据瓶颈从"够用"转向"长尾" |
| 2026-Q1 | **Anthropic 招 "robotics data team"** | LLM lab 跨界进入具身 |
| 2026-Q1 | **Google Gemini Robotics 1.5** | Gemini 生态进场 |

**核心 insight**：VLA 基座 2026 年的瓶颈从"算法" 彻底转到 "**谁能持续喂 long-tail × multi-embodiment × multi-scene 的真实轨迹**"。这件事 contractor farm 做不到，仿真做不到，**只有全球 permissionless 硬件网络能做**。

### 1.2 市场规模（硬数据）

| 维度 | 数字 | 来源 / 推算 |
|---|---|---|
| Physical Intelligence 年数据预算 | **$50-100M** | 估算（$4B 估值 × 数据优先战略）|
| NVIDIA GR00T 年数据预算 | **$30-60M** | 推算 |
| Figure + 1X + Skild + 其他 VLA startup | **$100-200M/年** | 推算 |
| 全球 VLA teleop 数据市场 (2026) | **$300-600M/年** | 综合 |
| 2028 推算 | **$2-5B/年** | Humanoid 量产 + 车厂 + 物流进场 |
| Mercor robotics vertical 月 ARR | $5-15M | 推算 |
| Scale AI Robotics | $20-40M ARR | 推算 |
| 已花钱证据 | π0 论文披露 10k hr / $15M+；GR00T N1 论文披露混合占比 | 链上可验证 |

**TAM 关键论点**：Humanoid 量产 scale 到百万台后，**每台机器人每天产 1-10 小时有价值行为数据**——如果 10% 能回收进训练管线，每年全球可得 **数十亿小时训练数据**。这个 scale 只有 permissionless 全球网络能接得住。

### 1.3 为什么去中心化在这里真的有优势

见 §0.5。关键三个物理优势：

1. **Embodiment 长尾**：Unitree Go2/G1 / Koch / SO-100 / ALOHA / Franka / 各国产 humanoid 的全球分布
2. **环境长尾**：家居 / 本地小店 / 办公室 / 车库 / 餐厅 / 医院 / 教室
3. **语言 + 物体命名长尾**：非英语指令 + 本地物体 grounding

**和 [[机器人合成训练数据子网]] 的关键差异**：
- 那个子网：算力 / Sim 工程师技能的去中心化
- 本子网：**物理硬件 + 物理环境 + 操作者技能** 的去中心化

### 1.4 竞品全景

**链下中心化 teleop farm**

| 玩家 | 模式 | 弱点 |
|---|---|---|
| **Physical Intelligence 自建** | 10-30 台 Franka + 内部 operator | 单一 embodiment，scale 线性 |
| **NVIDIA GR00T 团队** | 自家 humanoid + partner 共享 | 只服务 partner |
| **Scale AI Robotics** | 外包 teleop operators | 主要欧美，embodiment 单一 |
| **Mercor robotics vertical** (2025-Q4) | contractor 接 teleop 单 | 欧美为主，多为 ALOHA / Koch 开源机 |
| **Invisible Technologies** | BPO 转 robotics | 笨重 |

**开源工具链（潜在合作 / 标准参考）**

| 名字 | 做什么 | 与我们的关系 |
|---|---|---|
| **LeRobot Dataset Hub**（HuggingFace） | 数据托管 | 我们对齐其 schema，不竞争托管 |
| **Open-X Embodiment**（Google） | 22 机构一次性 release | 参考，不是持续供给 |
| **Dobb·E** / **UMI** / **HPT** | 低成本采集工具 | 我们鼓励矿工使用 |
| **ALOHA** | 双臂 teleop 开源平台 | 推荐矿工设备 |
| **SO-100 / Koch** | $200 级低门槛机械臂 | 让长尾矿工能接入 |

**链上 Bittensor 内部**

| 子网 | 差异 |
|---|---|
| **SN24 OMEGA Labs** | 多模态真实数据，不是机器人 |
| **SN13 DataUniverse** | 网页爬取 |
| **SN55 NIOME** | 基因组 |

**Bittensor 内部至今没有 physical robotics 数据子网**——first mover 窗口。

### 1.5 关键 Gap

**现状**：
- Teleop farm 产能线性，天花板 ~10k hr/公司/年
- LeRobot Hub 静态托管 + 无激励 + 无质量评分
- 学术数据集（Open-X, BridgeData）一次性，无持续供给
- 真实 embodiment diversity 没人系统化收集

**我们的 niche**：
1. **Token 激励的 persistent 供给**：矿工每月持续采，不是项目制
2. **Distillation delta 作为自动质量 oracle**：客户买 top-K 就是买"已验证能涨 VLA downstream metric"
3. **全球硬件 + 环境 + 语言 多样性**：物理上任何中心化 farm 匹配不了

---

## 2. 这个子网做什么（WHAT）

### 2.1 战略选择：硬件门槛分层

**A. 全门槛开放（任何 embodiment 任何 teleop 设备）**
- ✅ 叙事大
- ❌ validator 评测集必须覆盖所有 embodiment，复杂度爆炸

**B. 分层切入（推荐）**

| 层 | 硬件门槛 | 矿工画像 | 用途 | 推荐 |
|---|---|---|---|---|
| **L0 Handheld（Dobb·E / UMI）** | $50-500，无机器人 | 任何人 | Pretraining grounding | ⭐⭐⭐⭐ |
| **L1 低成本开源臂（SO-100 / Koch）** | ~$200-500 | LeRobot 社区爱好者 | Manipulation fine-tune | ⭐⭐⭐⭐⭐ |
| **L2 消费级四足 / 桌面臂（Unitree Go2 / Franka）** | $5k-30k | 实验室 / 初创 / 玩家 | 核心 VLA fine-tune | ⭐⭐⭐⭐ |
| **L3 消费级 humanoid（Unitree G1 / H1）** | $30k-100k | 研究机构 / 企业 | 高价值 VLA 训练 | ⭐⭐⭐ |
| **L4 工业级 humanoid（Figure / Optimus / Neo）** | $100k+ | 大厂 partner | 最高价值，但最难接入 | ⭐⭐ |

### 2.2 推荐切入：L1 + L2（SO-100 + Franka）

理由：
- **SO-100** (~$200) 让 indie 社区能接入，**Franka** 在实验室分布最广（全球 5000+ 台）
- LIBERO / SIMPLER-Env 评测集天然对齐 Franka
- LeRobot 社区已有成熟采集 SDK 和数据标准
- 客户（Physical Intelligence / Skild）本来就在这两类 embodiment 上做 base
- 长期 governance 添加 Unitree G1 / humanoid track

**架构层 multi-track**：每 track = (embodiment_class, teleop_device, eval_suite, base_vla)。先发布 2 个 reference track（SO-100 + Franka），后续社区治理增加。

---

## 3. 机制如何工作（HOW）

### 3.1 Reward 设计原理

**核心思路**：

> Reward = **用这批 trajectory LoRA fine-tune 一个标准开源 VLA 后，在 hold-out LIBERO / SIMPLER-Env / RoboCasa 上的成功率提升 (delta)**

问的是"**这批轨迹真的能让 VLA 更强吗**"，而不是"这批轨迹看起来标得好不好"。

**Validator 评估三层**：

1. **第 1 层 — 廉价过滤**（每 episode ms 级）
   - LeRobot schema 校验 + 完整性 check
   - 物理合法性：关节角越界 / 末端速度超限 → 0
   - 隐私 redaction 二次审计：头部相机 + 腕部相机里的人脸、屏幕 PII、车牌、ID
   - Replay DB：perceptual hash + action sequence hash 去重
   - Leak 检测：不能含评测 task ID 的痕迹
   - Teleop operator 多样性（同 hotkey 短期不能堆单一 operator）

2. **第 2 层 — 核心 reward = Distillation delta**
   - 加载 frozen base VLA（OpenVLA-7B / π0-open / GR00T N1，hash-pinned）
   - LoRA fine-tune 500-1000 steps on miner trajectory
   - Seed 统一（同 epoch 全网 validator 一致）
   - 在 hold-out 跑：
     - LIBERO-10 / 90 / Spatial / Object 任务子集（private split）
     - SIMPLER-Env real rollout 子集
     - RoboCasa 厨房 hold-out
     - 当 track 有真实机器人评测节点时，部分通过真机跑（高成本，抽查）
   - delta = post_success_rate − pre_success_rate

3. **第 3 层 — 多样性 + 长尾 bonus**
   - 比对 (embodiment, scene_type, language, object_category, skill_class) 在全网近期 submission 的分布
   - 长尾 embodiment (Unitree G1 > SO-100 > Franka 边际加权) 
   - 长尾语言指令 / 小众物体 / 新场景边际加权

**为什么 game-proof**：

| 攻击 | 失败原因 |
|---|---|
| 手动标 "完成" 但实际没做完 | VLA fine-tune 后 delta ≤ 0 |
| 乱拖动遥操作设备灌量 | Physical 合法性 + delta ≤ 0 |
| 从 Open-X / LeRobot Hub 拿公开数据重提交 | Hash blacklist + replay_db + diversity penalty |
| 跑 scripted policy 假装 teleop | 运动学 signature 不同（人类 teleop 有特定 jerk 分布）→ anomaly detector |
| 把 hold-out 任务塞进数据让模型死记 | hold-out 私有 + 季度轮换 |
| 只在 Franka 主流 skill 刷量 | Diversity bonus 让长尾边际更高 |
| 多 hotkey Sybil 灌 | Stake-weighted + operator_id_hash 多样性 penalty |

**最硬防线**：hold-out 的真实 rollout 是真机跑出来的——矿工要让 VLA 在真机 rollout 上涨，只能真的采了**有 grounding value** 的真实轨迹。

### 3.2 Miner ↔ Validator 完整交互路径

**矿工侧**

```
T0 ─ 注册：stake α → UID + hotkey
T1 ─ 安装 Miner SDK（基于 LeRobot）：
       多相机录制 + 本体感知日志 + PII redaction（人脸/屏幕/车牌）
       + Physical legality linter
T2 ─ 拉 track spec：
       目标 embodiment / teleop device / skill pool / 评测系列
T3 ─ 本机采集：
       - L0: 手持 Dobb·E / UMI 采 grounding
       - L1: SO-100 遥操作
       - L2: Franka + SpaceMouse / VR
       - L3/L4: Unitree / humanoid + VR teleop
       每步记录 (多相机图, proprio, action, language, done)
T4 ─ 本机后处理：
       PII redaction → 自动过滤失败 ep → metadata 打标
       → LeRobot format bundle
T5 ─ 上传 IPFS / R2（视频 H.265 压缩 + depth RLE）
T6 ─ on-chain commit：(UID, dataset_CID, manifest_hash, track_id, embodiment)
```

**频率**：每 tempo 1-3 个 bundle，每 bundle 20-200 episodes（比合成数据小，因为真机采贵）。

**Validator 侧**

```
V0 ─ pull：本 tempo 所有 submission
V1 ─ Layer 1 廉价过滤（每 ep ms 级）：
       schema / physical linter / PII audit / replay_db / leak / diversity 阈值
V2 ─ Layer 2 VLA fine-tune 评估（per miner, ~60-90 GPU-min）：
       load base VLA (OpenVLA-7B / π0-open / GR00T N1, frozen)
       LoRA fine-tune 500-1000 step, seed=epoch_seed
       eval on LIBERO private + SIMPLER real + RoboCasa hold-out
       delta = post - pre success_rate
V3 ─ Layer 3 多样性 / 长尾 bonus：
       比对 recent_global_submissions 分布
       长尾 embodiment / 新场景 / 小众语言 边际加权
V4 ─ weight vector → on-chain → Yuma 聚合
V5 ─ emission 按 w 分发
```

**客户侧**

```
C0 ─ VLA 基座公司（Physical Intelligence / NVIDIA / Skild / Figure / 1X）订阅
C1 ─ 付费 (USDC / TAO)，按 episode / hour / month
C2 ─ 解密授权：
       trajectory 默认加密；付费 buyer 拿 decryption key
       高敏感 track 可选 TEE 内 fine-tune（买家不下载原始数据）
C3 ─ 收入回流 emission pool（Leadpoet 模式）
```

### 3.3 关键设计要点 + Validator 成本

| 设计 | 理由 |
|---|---|
| **Multi-track（L0-L4）轮换** | 防矿工只刷单一 embodiment |
| **Train seed 统一** | 同 epoch validator 用同一 seed |
| **Hold-out suite 私有 + 季度轮换** | 防过拟合 |
| **Base VLA frozen hash** | 全 validator 用同一 checkpoint（OpenVLA-7B hash-pin）|
| **Replay DB + 运动学 signature detector** | 防换皮 + 防 scripted 伪装 teleop |
| **PII redaction 强制** | 矿工 SDK 不可禁用 + validator audit |
| **Asset / teleop device allow-list** | 防 proprietary 资产 |
| **Validator 分成 ≥ 45%** | eval 成本高于普通子网 |
| **Real-robot hold-out（partial）** | 抽样真机 rollout 确认 sim eval 不漂移 |

**Validator 成本估算**（单 miner / tempo）：

- OpenVLA-7B LoRA fine-tune 500 step + LIBERO 30 task + SIMPLER 20 task + RoboCasa 10 ≈ **60-90 GPU-min on A100**
- 100 miner × 75 min = 125 GPU-hour / tempo / validator
- 64 validator × 125 = **8000 GPU-hour / tempo**

**降本路径**：
1. LoRA 替代全量 SFT（已假设）
2. 分层评估：cheap heuristics → 短 LoRA → 完整 eval
3. 分片 validation：每 validator 只评 1/N miner
4. 缓存 base VLA pre-eval baseline（全网共享）
5. 小基座选项：Qwen2.5-VL-3B 作为轻 track

**目标**：每 validator < 200 GPU-hour / tempo ≈ $25-35 / tempo @ A100 spot。

### 3.4 收入回流

- VLA 基座公司订阅 "top-K miner 月度 trajectory feed"，按 hour / episode / month
- 高敏感客户走 TEE 内 fine-tune（买家不下载原始数据，只拿 delta + 模型）
- 收入按 validator stake + miner 贡献 + 数据命中下游客户真实使用比例 分成
- 长期把"实际付费"纳入 reward 加权

---

## 4. 风险 + Devil's Advocate（RISK）

### 🔴 致命级

**DA1**：*"真机 teleop 硬件门槛让矿工池极小 —— 中国有几百个能跑 SO-100 的社区爱好者已是天花板，如何 scale 到 1000 UID?"*

**Defender**：
- 分层策略：L0 手持 Dobb·E / UMI 门槛 $50-500，学生 / indie 爱好者百万级潜在池
- L1 SO-100 / Koch 全球 LeRobot 社区 2025-10 已 10k+ GitHub star，活跃贡献者几千人
- 中国 + 印度 + 东南亚 大学机器人实验室合计几千个 lab，每 lab 1-3 台 Franka
- 参考：Computer-Use Trajectory 也有硬件+技能门槛（需懂 SaaS），仍然 viable
- 长期：humanoid 量产（Figure / 1X / Unitree G1 价格降到 <$30k）10× 扩矿工池

**DA2**：*"隐私风险致命 —— 头部相机一录就是家里 / 办公室 / 家人 / 屏幕上的 PII，用户不会用。"*

**Defender**：
- 矿工 SDK 内置 SOTA 人脸 / 屏幕 / 车牌 / ID 自动 redaction（和 CU Trajectory 共享 stack）
- Validator 端二次 audit：检测到 PII → 整 batch 0 分 + slash stake
- Repeat offender → blacklist UID
- 矿工激励：可以选择"授权使用房间 / 匿名环境"来消除风险
- 客户端 TEE fine-tune 选项进一步减少数据暴露

### 🟠 严重级

**DA3**：*"OpenVLA-7B / π0-open / GR00T N1 每半年迭代一次，base model drift 让历史 trajectory reward 需重算。"*

**Defender**：
- Track 版本化（v1/v2），旧 track 渐进 deprecate
- 历史 reward 不重算，只新 epoch 适配
- Base VLA 的 general grounding 数据价值跨版本保留（RT-2 → OpenVLA → π0 都用同类轨迹）

**DA4**：*"Physical Intelligence / NVIDIA 不会为 public chain 数据付费 —— NDA / IP / 监管。"*

**Defender**：
- commit-reveal + buyer-locked decryption（默认加密，付费解密）
- TEE 内 fine-tune 选项（买家拿模型不拿数据）
- 合作起点：Open-source VLA lab（LeRobot team / Stanford / Berkeley）+ 初创 VLA 公司（国内 20+ humanoid 厂）
- 长期：大厂私有 endpoint 或 KYC miner 层

**DA5**：*"Mercor 6 个月内开放 contractor pool 接 Bittensor token，moat 没了。"*

**Defender**：
- Mercor 开放 = cannibalize 自家 ARR，激励反向
- 即使发生：Mercor 带 contractor，我们带 protocol；contractor 池可以多个，protocol 唯一
- Mercor 主力 US/EU operators，**embodiment / 地理多样性** 他们也填不上

**DA6**：*"Validator GPU 成本让 solo validator 亏钱跑路。"*

**Defender**：
- LoRA + 分片 validation → 每 validator < 200 GPU-hour/tempo
- Validator 分成提到 ≥ 45%
- 小基座 track（Qwen2.5-VL-3B）降低准入

### 🟡 可控级

**DA7**：*"Scripted policy 伪装 teleop —— 矿工可以用规划器跑 trajectory，validator 分不出。"*

**Defender**：
- 运动学 signature detector：人类 teleop 有特定 jerk / overshoot / 停顿分布；scripted policy 过于平滑
- 抽查真机视频 frame-level 审核（低频）
- 即使绕过 signature：scripted policy trajectory 对 VLA fine-tune 的 delta 通常低于真 teleop，reward 自然低
- 长期可加 "视频显示人手出现" 检查

**DA8**：*"SIMPLER-Env / LIBERO hold-out 本身过拟合风险 —— 矿工知道评测集就会针对 distribution 刷。"*

**Defender**：
- 私有扩展 split + 季度轮换
- RoboCasa procedural 生成无限变体
- 长期引入真机 hold-out（客户或合作 lab 提供真机节点）

**DA9**：*"Embodiment gap —— SO-100 数据对训 Franka VLA 帮助有限，矿工成就感低。"*

**Defender**：
- 事实相反：Open-X / HPT 论文显示 cross-embodiment co-training 显著 boost
- 但差 embodiment 对应 track 自然 reward 低，生态自清算

**DA10**：*"LeRobot / HuggingFace 可能自己做"带激励的数据 hub"—— 他们品牌 + 社区 + 数据已在手。"*

**Defender**：
- HuggingFace 不做 token 激励（商业模式冲突）
- 互补策略：对齐 LeRobot schema，不竞争托管；我们提供 **质量 oracle + 持续激励 + 去中心化分发**
- 和 LeRobot team 早期沟通，争取共建

**DA11**：*"硬件损坏 / 操作员受伤责任链不清。"*

**Defender**：
- 矿工自有硬件 + 自负风险（类比 crypto 矿机自负）
- SDK 内置安全 limiter（关节软限位、速度软限位）
- 平台仅为数据市场，不提供硬件保险

### 🟢 轻微级

**DA12**：*"VLA 范式可能被颠覆 —— 2027 年 diffusion world model 或 video generation 替代直接动作数据。"*

**Defender**：
- 概率低：Gemini Robotics / π0.5 / GR00T 都坚持 VLA 范式
- 即使转向：trajectory 数据仍是 world model 的训练 ground truth
- 多 track 架构本来就 future-proof

**DA13**：*"EU AI Act / 中国生成式 AI 管理办法对具身数据合规要求未明。"*

**Defender**：
- 公开可用 task pool 起步（LIBERO / RoboCasa allowlist）
- Buyer 端承担 data controller 责任
- PII redaction + 数据加密 + TEE 是三层合规保底

---

## 5. 11 条金标准评分（SCORE）

| 条 | 状态 | 说明 |
|---|---|---|
| **A1. 客观打分** | ✅ | LIBERO / SIMPLER / RoboCasa 成功率 delta 是数字 |
| **A2. 作弊空间小** | ✅ | distillation reward + physical linter + 运动学 signature + replay_db |
| **A3. 去中心化必须** | ✅✅ | Embodiment × 环境 × 语言三重长尾，中心化 farm 覆盖不到 |
| **B4. 真实付费方** | ✅✅✅ | Physical Intelligence / NVIDIA GR00T / Figure / Skild / Gemini Robotics 明牌 |
| **B5. TAM** | ✅ | $300-600M (2026) → $2-5B (2028) |
| **B6. emission 外现金流** | ✅ | VLA 基座订阅 top-K feed |
| **C7. Validator 成本** | ⚠️ | ~75 GPU-min/miner，较高（和 CU Trajectory 相当） |
| **C8. Reward latency** | ✅ | ~1.5h，可接受 |
| **C9. 冷启动** | ✅ | LIBERO / SIMPLER / RoboCasa 公开 hold-out 做 v0 |
| **D10. 大厂不愿做** | ⚠️ | Scale / Mercor 在做但 embodiment 单一 |
| **D11. GPT-5 做不到** | ✅✅ | 真实物理硬件采集无法被 LLM 替代 |

**最大风险点**：A3 需持续验证矿工池是否足够大 + C7 eval 成本。

---

## 6. 与姊妹 idea 的关系（FAMILY）

### 6.1 与 [[机器人合成训练数据子网]] 的分工（具身双子星）

| | **本子网（VLA 轨迹）** | [[机器人合成训练数据子网]] |
|---|---|---|
| 数据来源 | 真实 teleop + sim rollout 混合 | Sim 大规模合成 |
| 单位数据成本 | **$3-15 / episode** | **$0.05-0.5 / episode** |
| 数据量级 | 1 千-1 万 ep/tempo | 10 万-100 万 ep/tempo |
| 核心用途 | Grounding / VLA fine-tune | Pretraining / 长尾 skill 补充 |
| Base model | **π0-open / GR00T N1 / OpenVLA-7B** (2-7B params) | Diffusion Policy-S / ACT-S (3-10M params) |
| Validator eval 成本 | 60-90 GPU-min/miner | 30-60 GPU-min/miner |
| 矿工画像 | 机器人硬件拥有者 + teleop 操作员 | Sim 工程师 |
| 客户主要 budget line | VLA fine-tune / grounding | VLA pretrain / sim-to-real |

**两子网互补**：π0 / GR00T 团队自己说的：**large sim pretrain + small real teleop finetune** = 最强方案。两个子网分别服务 budget 的两边。

### 6.2 与其他 idea family

| | 本子网 | [[Subnet Idea 2 - Computer-Use Trajectory Marketplace]] | [[Subnet Idea 5 - RL Environment Marketplace]] |
|---|---|---|---|
| 模态 | **物理机器人** trajectory | **数字 UI** trajectory | RL env |
| Embodiment | 真实 robot | Browser/OS | Gymnasium-style |
| Reward 机制 | distillation delta（VLA） | distillation delta（CU agent） | policy improvement |
| 关系 | **姊妹**（本子网 = 物理版 CU Trajectory） | **姊妹**（数字具身版） | **姊妹**（env vs data 视角） |

**三者同构**：都是 distillation-based reward，矿工产出物不同（物理轨迹 / 数字轨迹 / 可交互 env）。

---

## 7. 下一步（ACTION，推进到 L3 PoC）

- [ ] **PoC：单 validator + 5 miner 跑通流程**
  - Track：SO-100 + Franka 两个子 track
  - Base VLA: OpenVLA-7B
  - Hold-out: LIBERO 30 任务 + SIMPLER-Env 20 任务
  - 验证 LoRA 500 step + eval 能在 < 90 min 跑完
- [ ] **LeRobot schema 对齐**
  - 严格对齐 HuggingFace LeRobot Dataset format
  - 扩展 metadata: operator_id_hash / teleop_device / environment_label
- [ ] **PII redaction SDK（复用 CU Trajectory stack）**
  - 人脸 / 屏幕 / 车牌 / ID / 家庭标志识别
  - 矿工端强制 + validator 二次 audit
- [ ] **运动学 signature detector**
  - 基于人类 teleop jerk / overshoot 分布
  - 检测 scripted policy 伪装
- [ ] **客户访谈**
  - Tier 1：Physical Intelligence / NVIDIA GR00T / Skild AI data leads
  - Tier 2：Figure / 1X / Unitree / Fourier data teams
  - Tier 3：国内 humanoid 厂（宇树、智元、银河通用、众擎、星海图）
  - Tier 4：LeRobot team / Stanford HAI / Berkeley RDI / CMU robotics
- [ ] **LeRobot team 合作谈判**
  - 对齐 schema
  - 争取 "LeRobot compatible subnet" 背书
- [ ] **矿工冷启动策略**
  - 第一批 50 个 miner：大学机器人实验室 + LeRobot 活跃贡献者
  - Dobb·E / UMI / SO-100 硬件采购补贴池（从 treasury 出）
- [ ] **vs Mercor robotics / Scale AI Robotics one-pager**
- [ ] **与 [[机器人合成训练数据子网]] 的协同 API**：两个子网数据能否 co-training

---

## 8. 参考（REF）

### 关键产品 / 论文
- [Physical Intelligence π0 (2024-10)](https://www.physicalintelligence.company/blog/pi0)
- [Physical Intelligence π0.5 (2025-11)](https://www.physicalintelligence.company/blog/pi05)
- [NVIDIA GR00T N1 (2025-02)](https://developer.nvidia.com/blog/announcing-nvidia-isaac-groot-n1/)
- [OpenVLA-7B](https://openvla.github.io/)
- [Google RT-2](https://robotics-transformer2.github.io/)
- [Open-X Embodiment](https://robotics-transformer-x.github.io/)
- [LIBERO benchmark](https://libero-project.github.io/)
- [SIMPLER-Env (Google 2024-06)](https://simpler-env.github.io/)
- [RoboCasa (UT Austin)](https://robocasa.ai/)

### 采集工具链
- [LeRobot (HuggingFace)](https://github.com/huggingface/lerobot)
- [LeRobot Dataset Hub](https://huggingface.co/datasets?other=LeRobot)
- [Dobb·E (NYU)](https://dobb-e.com/)
- [UMI: Universal Manipulation Interface (Stanford)](https://umi-gripper.github.io/)
- [HPT: Heterogeneous Pre-trained Transformer](https://liruiw.github.io/hpt/)
- [ALOHA (Stanford)](https://tonyzhaozh.github.io/aloha/)
- [SO-100 / Koch (LeRobot community)](https://github.com/huggingface/lerobot/tree/main/lerobot/common/robot_devices/robots)

### 竞品 / 市场
- [Physical Intelligence](https://www.physicalintelligence.company/)
- [Skild AI](https://www.skild.ai/)
- [Figure](https://www.figure.ai/)
- [1X Technologies](https://www.1x.tech/)
- [Unitree Robotics](https://www.unitree.com/)
- [Mercor robotics vertical](https://www.mercor.com/)
- [Scale AI Robotics](https://scale.com/robotics)

### Bittensor 相关
- [[机器人合成训练数据子网]] —— 具身双子星另一半
- [[Subnet Idea 2 - Computer-Use Trajectory Marketplace]] —— 数字具身姊妹（架构蓝本）
- [[Subnet Idea 1 - 合成训练数据子网]] —— 母 idea
- [[Subnet Idea 5 - RL Environment Marketplace]] —— RL env 姊妹
- [[子网解剖/SN71 - Leadpoet]] —— 收入回流模型
- [[子网解剖/SN120 - Affine]] —— evaluation 机制参考
- [[设计约束 - Validator 成本与 UID 上限]]

---

## 返回

→ [[00 - 索引|子网 Brainstorm 索引]]
