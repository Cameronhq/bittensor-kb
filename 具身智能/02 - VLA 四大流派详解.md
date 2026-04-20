---
title: VLA 四大流派详解
tags: [embodied-ai, vla, architecture, 入门]
stage: 基础知识
created: 2026-04-19
updated: 2026-04-19
---

# VLA 四大流派详解

> 面向小白。读完你能理解：看到新闻里 "π0 用 Diffusion"、"RT-2 用 tokenized action"、"Figure Helix 用 flow matching"、"ALOHA 用 ACT" 这些话分别是什么意思，每派的优劣，以及 2026 年谁赢谁输。

---

## 0. VLA 是什么，为什么需要它

### 0.1 名词拆解

**VLA = Vision (视觉) + Language (语言) + Action (动作)**

这是一种**新的模型范式**，输入：
- 多个相机画面（头部 + 腕部等）
- 语言指令（"把桌上红色方块放蓝色碗里"）
- 机器人本体状态（关节角度、末端位姿）

输出：
- **下一步动作**（joint position / end-effector delta / gripper 开关）

### 0.2 为什么要从 VLM 进化到 VLA

**VLM (Vision-Language Model)** 是"能看图说话"的基座（GPT-4V / Gemini / Claude Vision / Qwen-VL）：
- 输入：图片 + 文字
- 输出：**文字**
- 训练数据：互联网海量图文

但 VLM 不能控制机器人——它输出文字，不输出动作。

**VLA 的核心想法**：

> 不重新造机器人大脑。直接**把 VLM 作为 backbone**，加一个 action head，用机器人数据 fine-tune 它输出动作。

这样就继承了 VLM 的互联网世界常识（"苹果圆的会滚"、"水是液体"、"桌子有边缘"），**大幅减少机器人数据需求**。

### 0.3 VLA 模型的通用骨架

几乎所有 VLA 都是这个结构：

```
[多相机图像]  → Vision Encoder →
                                \
[语言指令]    → Text Encoder   →  [统一 Transformer backbone]  →  Action Head  →  [动作]
                                /
[本体感知]    → Proprio Encoder →
```

**关键分歧点 = Action Head 怎么设计 + 动作怎么表示**。这就是流派分化的根源。

---

## 1. 核心矛盾：Action 到底怎么表示

假设机器人是 Franka 7 DoF，每步输出 `[dx, dy, dz, drx, dry, drz, gripper]`（7 维连续数字）。

这 7 个连续数字怎么让模型生成？**完全不同的四种思路**：

| 思路 | 核心做法 | 代表 |
|---|---|---|
| **A. 离散化成 token** | 每维分 256 bin，autoregressive 生成 | RT-2, OpenVLA |
| **B. Diffusion 采样** | 从噪声逐步 denoise 出连续 action | Diffusion Policy, π0 |
| **C. Flow matching** | Diffusion 的单步版，直接学位移场 | π0.5, Gemini Robotics |
| **D. Chunking + CVAE/Transformer** | 一次预测未来 k 步 | ACT, HPT |

这四种是四大流派。下面逐个详解。

---

## 2. 流派 1：Tokenized Action（"像 LLM 一样生成动作"）

### 2.1 核心思想

把连续动作**离散化成 token**，然后**像 GPT 生成文字一样** autoregressive 生成 action token。

### 2.2 具体做法（以 RT-2 为例）

1. 把每维连续动作（如 `dx ∈ [-0.1, 0.1] m`）分成 **256 个 bin**
2. 每个 bin 对应一个 token ID，例如 bin 134 → `<act_134>`
3. 把这些 action token **扩充进 VLM 的 vocabulary**
4. 让 VLM **autoregressive 生成这串 token**，就像生成文字一样

推理时 decoder 逐 token 生成：看了图 + 指令 → 吐 "<act_134><act_87><act_201>..." → 映射回连续值。

### 2.3 代表作

| 模型 | 机构 | 时间 | 参数量 | 开源 |
|---|---|---|---|---|
| **RT-2** | Google | 2023-07 | 55B (PaLI-X base) | ❌ |
| **RT-2-X** | Google + 21 机构 | 2023-10 | 55B | ❌ |
| **OpenVLA-7B** | Stanford + Google + TRI | 2024-06 | 7B (Llama 2 + SigLIP base) | ✅ |
| **OpenVLA-OFT** | Stanford | 2025 | 7B | ✅ |

### 2.4 优点

- **完全复用 LLM/VLM 训练 stack**（autoregressive cross-entropy，HuggingFace 直接用）
- **语言 + 动作同构**——模型可以**同时输出解释文字 + 动作 token**，可解释性很强
  - 例如：`"I will grab the red block" <act_134><act_87>...`
- **继承 VLM 常识彻底**（训练范式和 VLM 完全一致）
- **开源生态好**（OpenVLA 是最主流的开源 baseline）

### 2.5 缺点

- **精度天花板低** — 256 bin 意味单维分辨率约 0.4%，精细操作（拧螺丝 / 插针 / 叠衣服）不够
- **单步生成慢** — 要 autoregressive 出 7 个 token，每步延迟高
- **单模态 action 分布** — autoregressive 很难表达 "可以向左 OR 向右都对" 这种多模态情况
- **推理速度** — RT-2 在 Franka 上只能到 **~3Hz**（手部精细控制通常要 30Hz+）

### 2.6 什么时候用

- 任务对**精度要求不极端**（pick-and-place、open drawer、整理桌面）
- 需要**语言耦合强**（输出解释 + 动作）
- 团队熟悉 LLM stack、想快速起步
- 做学术研究 baseline

---

## 3. 流派 2：Diffusion Policy（"去噪一个动作向量"）

### 3.1 核心思想

借鉴图像生成的 **Diffusion Model**：
- 先从**纯高斯噪声**开始
- 通过 **N 步 denoising** 逐步去噪
- 最终得到一个合理的 action 向量

这跟你见过的 Stable Diffusion 生图是同一套数学。

### 3.2 具体做法

**训练**：
- 拿真实 demo 里的 action 向量
- 逐步加噪声（让它变成纯噪声）
- 训一个网络学"给定 obs + 当前噪声程度，预测噪声方向"

**推理**：
- 初始化一个随机噪声向量
- 做 10-100 步 denoising（每步用训好的网络预测并修正）
- 最后一步的输出就是 action

### 3.3 代表作

| 模型 | 机构 | 时间 | 特点 |
|---|---|---|---|
| **Diffusion Policy** | Columbia / MIT / TRI | 2023-03 | 开山作，经典 |
| **3D Diffusion Policy** | CMU | 2024 | 加 3D 表征 |
| **π0** | Physical Intelligence | 2024-10 | **工业级 VLA**，10k hr teleop，跨 embodiment |
| **Octo** | Berkeley | 2024-06 | 小 diffusion transformer，易 fine-tune |
| **RDT-1B** | 清华 + 商汤 | 2024-12 | 1B 参数开源 |

### 3.4 优点

- **多模态 action 分布天然支持** — "可以向左 OR 向右"都能学到
- **动作平滑** — 连续 diffusion 过程输出自然连续
- **精度高** — 连续值直接生成，无 bin 离散损失
- **跨 embodiment 泛化好** — π0 证明在 Franka / 双臂 / 移动底盘 上都 work

### 3.5 缺点

- **推理慢** — 10-100 步 denoising，对实时机器人是大瓶颈
  - 解法：DDIM / consistency model 可降到 4-10 步
- **训练不稳** — diffusion loss 方差大，需大量数据调参
- **可解释性差** — 不像 tokenized 那样能输出"动作意图"文字

### 3.6 什么时候用

- **精细操作任务**（叠衣服、插入、装配、织物操作）
- **数据量大**（万小时级）
- **有 GPU inference 资源**

### 3.7 π0 为什么是标志性作品

Physical Intelligence 2024-10 发布的 π0，用 **10,000 小时遥操作** + Diffusion + Flow Matching 训出——**首次证明"一个 VLA 可以通用到多种机器人多种任务"**。

这是 2024 年的具身 "ImageNet 时刻"之一，直接拉升估值到 $4B。

---

## 4. 流派 3：Flow Matching（"Diffusion 的单步版"）

### 4.1 核心思想

Flow Matching 是 Diffusion 的**简化与加速版**：
- Diffusion：学"噪声 → action"的**多步**路径
- Flow Matching：学"噪声 → action"的**直线流场 (flow)**，1-4 步直达

### 4.2 直觉解释

- Diffusion 像**爬 100 级台阶**一步步到终点
- Flow Matching 像**坐直梯**，中间不停

### 4.3 具体做法

1. 在 noise 分布和 target action 分布之间**定义一条最优运输路径**
2. 训一个网络**预测路径上的速度场**
3. 推理时做 **1-4 步 ODE 积分** 即可到达 target

### 4.4 代表作

| 模型 | 机构 | 时间 | 特点 |
|---|---|---|---|
| **π0.5** | Physical Intelligence | 2025-11 | π0 升级版，open-world 泛化 |
| **Gemini Robotics** | Google DeepMind | 2025-Q2 | 部分模块用 flow matching |
| **Rectified Flow 变体** | 各 lab | 2024-2025 | 理论改进 |

### 4.5 优点（相对 Diffusion）

- **推理快 5-10×** — 1-4 步 vs 10-100 步
- **同样的多模态分布支持**
- **训练更稳** — Flow Matching loss 在数学上更干净

### 4.6 缺点

- **比 Diffusion 新**，工具链不成熟
- **社区 know-how 少**
- **理论还在快速演化**（Rectified Flow / Consistency Flow / Shortcut Flow 各种变体）

### 4.7 为什么重要

**推理速度是机器人的生死线**——手部控制 30Hz+ 意味着每个 action 必须在 33ms 内生成。Flow Matching 把 Diffusion 从"勉强能用"变成"能用得爽"。

**π0.5 的战略含义**：证明 Flow Matching 可作为 VLA 基座主选。**2026-2027 可能取代 Diffusion 成为主流**。

---

## 5. 流派 4：Action Chunking + Transformer / CVAE（"一次规划多步"）

### 5.1 核心思想

不每次只输出 1 步 action，而是**一次输出未来 k 步**（k = 10-100），机器人执行完这 k 步再重新预测。

### 5.2 为什么这样好

- **效率**：推理次数减少 10-100×
- **时间一致性**：一次规划多步，避免"步步短视"跳动
- **更接近人类**：人做事也是先想一串动作再执行

### 5.3 具体做法

**ACT (Action Chunking Transformer)**：
1. Transformer encoder 吃多相机 obs
2. Transformer decoder **一次输出 k 步 action 序列**（通常 k=100）
3. **CVAE** 用 VAE 建模 action sequence 分布（handle 多模态）

**HPT (Heterogeneous Pre-trained Transformer)**：
- 每个 embodiment 一个专属 tokenizer
- 中间 trunk transformer 共享
- 支持跨 embodiment 联合预训练

### 5.4 代表作

| 模型 | 机构 | 时间 | 硬件配套 |
|---|---|---|---|
| **ACT** | Stanford (Tony Zhao et al.) | 2023-04 | ALOHA 双臂遥操作 |
| **Mobile ALOHA** | Stanford | 2024-01 | ACT + 移动底盘 |
| **HPT** | MIT (Kaiming He) | 2024-09 | 跨 embodiment |
| **BC-RNN** | Stanford Robomimic | 2021 | 经典 baseline |

### 5.5 优点

- **ALOHA 开源硬件配套成熟** — ~$32k 整套双臂 + 控制器，学术界 + 创客都能上手
- **训练稳定 + 采样快**
- **适合数据量小的场景**（几百 episodes 就能训出能用 policy）
- **HPT 证明 cross-embodiment 可行**
- **推理快** — ACT 可达 50Hz+

### 5.6 缺点

- **单模态 action 分布** — 相比 Diffusion 弱
- **k 步规划里如果中途环境变化，要重新规划，有延迟**

### 5.7 什么时候用

- 实验室 / 初创数据量小
- 需要 low-latency（50Hz+）
- ALOHA 硬件 setup 的团队
- 学术研究

---

## 6. 流派 5（附加）：World Model / Latent Action

虽然不是当下主流，但值得知道，长期可能颠覆。

### 6.1 核心思想

让模型**先学一个"世界模型"**（能预测"如果这样做，下一帧会是什么样"），**再在世界模型里"想象"多种动作选最好的**。

像 AlphaGo 在脑子里走棋——走的是机器人动作。

### 6.2 代表作

| 模型 | 机构 | 时间 | 特色 |
|---|---|---|---|
| **UniSim** | Berkeley | 2024 | 从 YouTube 视频学世界模型 |
| **GR-1 / GR-2** | ByteDance | 2024-2025 | video-generation 基础 |
| **RoboDreamer** | MIT | 2024 | 多 skill "想象" |
| **Genie 2** | Google | 2024-12 | 交互式世界模型 |
| **DreamerV3** | DeepMind | 2023 | RL + 世界模型经典 |

### 6.3 优点

- **样本效率高**——可以在"梦境"里练，不用真机
- **可解释**——能可视化"模型想象了什么"
- **长时规划天然**

### 6.4 缺点

- **不稳定**——世界模型本身会幻觉
- **工程复杂**——多模块联合训练
- **还没有 production-grade VLA**

### 6.5 为什么值得关注

长期看，**世界模型可能是从当前 VLA 跃迁到"真正通用机器人基座"的路径**——但 2026 短期仍是研究阶段。

---

## 7. 四大流派对比总表

| 维度 | Tokenized | Diffusion | Flow Matching | ACT + Chunking |
|---|---|---|---|---|
| 代表模型 | RT-2, OpenVLA | Diffusion Policy, π0 | π0.5, Gemini Robotics | ACT, HPT |
| Action 表示 | 离散 token | 连续 denoise | 连续 flow | 连续 chunk |
| 推理速度 | 低-中（3-10Hz）| 低（3-8Hz）| **中-高（15-30Hz）**| **高（30-50Hz）**|
| 多模态分布 | 弱 | **强** | **强** | 弱-中 |
| 精度 | 受 bin 限制 | **高** | **高** | 高 |
| 训练难度 | 简单（复用 LLM）| 难 | 中 | 中 |
| 数据需求 | 极大 | 大 | 大 | **中小** |
| 开源生态 | OpenVLA | Diffusion Policy, RDT-1B, Octo | 少 | **ACT, ALOHA** |
| 硬件配套 | 通用 | 通用 | 通用 | ALOHA 生态 |
| 适用任务 | 语言重、精度中 | 精度高、长 horizon | 同 diffusion + 更快 | 短 horizon、低延迟 |
| 可解释性 | **强**（能输出思考）| 弱 | 弱 | 中 |

---

## 8. 2026 行业押注现状

| 玩家 | 主押 | 次押 | 备注 |
|---|---|---|---|
| **Physical Intelligence** | Flow Matching (π0.5) | Diffusion (π0) | 最激进 |
| **NVIDIA GR00T** | Diffusion + MoE head | Flow Matching (N2+) | 行业 basemodel 目标 |
| **Google DeepMind (Gemini Robotics)** | Flow Matching | Tokenized | 多范式混合 |
| **Figure (Helix)** | Diffusion-like | 未公开 | 闭源 |
| **Skild AI** | 未公开 | — | 多范式实验 |
| **Stanford (ALOHA 系)** | ACT + Chunking | — | 学术重点 |
| **Tesla Optimus** | 闭源 | — | 未披露 |
| **OpenVLA 社区** | Tokenized | Diffusion | 开源基准 |
| **1X Neo** | 未公开 | — | 闭源 |

### 行业共识（2026 Q1）

1. **Diffusion + Flow Matching 正在成为头部 VLA 的共同选择**（精度 + 多模态优势）
2. **Tokenized 继续作为 baseline + 可解释路径存在**（OpenVLA 仍是论文标配 baseline）
3. **ACT 在数据量小 / 学术场景保持活跃**
4. **World Model 仍在研究阶段**，不排除长期颠覆

---

## 9. 什么时候会出现"具身的 Transformer 时刻"

"Transformer 时刻" = 社区**公认的架构收敛**（就像 NLP 里所有人最后都用 Transformer）

**具身目前远没到**。原因：
- Embodiment 异质性让不同机器人需求不同
- Action 表示没有"唯一正解"
- 数据太贵，没法快速消融实验
- Scaling law 没收敛

**可能的收敛路径**（推测，不是预测）：

| 时间 | 推测 |
|---|---|
| 2026-2027 | Diffusion / Flow Matching 变主流；Tokenized 退回作为可解释 baseline |
| 2027-2028 | 某个"混合架构"（Tokenized 做高层 + Flow Matching 做低层）成为事实标准 |
| 2029+ | World Model 成熟后可能再次范式切换 |

### 小白快速辨认

看到新闻 / 论文里某模型，想快速判断是哪派：

| 看到 | 派别 |
|---|---|
| π0 / π0.5 / Diffusion Policy / Octo / RDT | Diffusion 系（或 Flow Matching） |
| RT-2 / OpenVLA / OpenVLA-OFT | Tokenized 系 |
| ACT / ALOHA / Mobile ALOHA / HPT | Chunking 系 |
| Gemini Robotics / Figure Helix | 大概率 Flow Matching 或混合 |
| GR00T N1 | Diffusion + MoE head |
| UniSim / Genie / GR-1 | World Model 系 |

---

## 10. 接下来读什么

- [[03 - 评测基准详解]] — 学会判断"哪个 VLA 在什么 benchmark 上更强"
- [[04 - 数据采集与仿真环境]] — VLA 训练数据从哪来
- [[05 - 玩家与市场全景]] — 哪些公司在做 VLA

---

## 返回

→ [[00 - 具身智能入门索引]]
