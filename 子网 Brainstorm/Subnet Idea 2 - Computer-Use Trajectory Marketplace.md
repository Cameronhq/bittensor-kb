---
title: Computer-Use Trajectory Marketplace
tags: [brainstorm, computer-use, agent, trajectory-data, ai-infra, distillation-reward]
stage: L2
created: 2026-04-18
updated: 2026-04-18
rank: A 级（首推 L2）
---

# Computer-Use Trajectory Marketplace

> **一句话**：矿工在真实/虚拟桌面上做长任务（订机票、跨 SaaS 工作流、填政府表单），把每一步的 **(截图 + 动作 + 反馈)** 序列上传；validator 把这批轨迹喂给一个标准小 agent 做 fine-tune，看它在私有评测集（OSWorld / WebArena / AndroidWorld 私有版）上的成绩提升多少 —— 提升越多，矿工 reward 越高。

---

## 0. 给小白的 5 分钟版

> 如果你之前没做过 AI training data，先看完这一节再往下读。

### 0.1 "Computer-Use" 到底是什么

普通 ChatGPT 你输入文字、它返回文字。但 2024 年起，前沿 AI 公司在做一件新事：**让模型像人一样操作电脑**。

- 你给它一句话："帮我订一张明天北京到上海的机票，最便宜的"
- 模型会**自己**：打开浏览器 → 输入网址 → 点搜索框 → 选日期 → 比较价格 → 填乘客信息 → 付款

这叫 **Computer Use**（计算机操作 agent）。三个旗舰产品：
- **Anthropic Computer Use**（2024-10 发布，Claude 内置）
- **OpenAI Operator**（2025-01 发布，独立 web app）
- **Google Project Mariner**（2024-12 发布，Chrome 扩展）

### 0.2 为什么这件事**做不好**

你打开这三家产品试一下就知道——**经常失败**。
- Anthropic 自己公开承认：Claude 3.5 Sonnet 在 OSWorld（标准评测）上只有 14.9% 成功率
- OpenAI Operator 内部数据 leak：真实任务成功率约 50%
- Google Mariner：长任务（10 步以上）失败率 > 60%

**为什么这么难？** 因为模型缺一种特殊的训练数据：**真实的"操作轨迹"**。

什么叫"轨迹"？就是一段录屏数据 —— 把一个人完成"订机票"任务时的每一步**截图 + 鼠标动作 + 浏览器反馈**全部记录下来。AI 公司需要海量这样的数据来训练模型"看到这个屏幕状态，应该做什么动作"。

### 0.3 这种数据为什么贵

文本数据可以爬网页便宜搞定，但操作轨迹**必须人或半人/半机器实跑**才能得到：
- LLM 没法"想象"出真实截图（屏幕状态分布太复杂）
- 纯虚拟模拟（模拟器跑出来的）和真实 SaaS 差太远（真实软件有各种小毛病/弹窗/A/B 测试）

所以 Anthropic 在公开招"Computer Use Trainer"，时薪 $35-65；Mercor 上做这件事的 contractor 月入 $10-30K。**这是当下 AI 训练数据里最贵、最缺的一类**。

### 0.4 这和 Bittensor 有什么关系

Bittensor 子网的本质：**全球矿工竞争提供某种东西，validator 自动打分，谁好谁拿币**。

放到这个场景：
- **矿工**：全球任意地点的人（或半 agent），在自己的电脑上完成任务，上传操作轨迹
- **Validator**：拿到轨迹后，跑一个"小型实验"——用这批数据训练一个标准 7B agent，看它在私有评测集上变强了多少
- **Reward**：变强多少 = 你的轨迹有多有价值 = 你拿多少 α token

**为什么去中心化在这里有真实优势**（这点很重要，否则就是骗局）：

| 中心化 contractor 公司做不到 | 为什么 |
|---|---|
| **长尾 SaaS 覆盖**（飞书 / 钉钉 / 印度政府门户 / 越南银行） | Surge AI 的标注员主要在英语主流 SaaS（Salesforce/HubSpot），别的覆盖不到 |
| **地理 IP 多样性** | 网站常常对单一地理 IP 做反爬，分布式矿工天然解决 |
| **小语种 UI 元素 grounding 数据** | 阿拉伯语 / 印地语 / 越南语界面，contractor 池基本没人 |

这三点是物理上的差异，不是营销话术。

### 0.5 一些小白可能没见过的术语速查

| 术语 | 一句话解释 |
|---|---|
| **OSWorld** | 一个公开评测集，里面有 369 个 Linux 桌面任务，agent 完成多少算分 |
| **WebArena** | 类似但是网页版，812 个真实网站任务 |
| **AndroidWorld** | Android 手机版评测集 |
| **Held-out (私有评测集)** | validator 自己保留、矿工看不到的题目，防作弊 |
| **SFT（Supervised Fine-Tuning）** | 拿数据"教"模型：你看到这个，就该输出那个 |
| **RL（Reinforcement Learning）** | 让 agent 试错、给奖励、反复练 |
| **Distillation（蒸馏）** | 用大模型/数据训练小模型，让小模型学会同样能力 |
| **VLM（Vision-Language Model）** | 能看图说话的模型，computer-use agent 都是 VLM |
| **Qwen2.5-VL-7B** | 阿里通义千问出的 7B 参数视觉语言模型，开源、便宜，常用作 agent base |
| **OS / DOM action** | 操作动作的两类标准：屏幕坐标点击 vs 网页元素选择器 |

读完这节你应该能理解：**这个子网在做的事 = 全球众包训练 Anthropic CU / OpenAI Operator / Mariner 的"操作轨迹原料"**。

---

## 1. 为什么这件事值得做（WHY）

### 1.1 锚定事件：6 个月窗口里三家 frontier lab 同时撞墙、同时缺数据

| 时间 | 事件 | 公开痛点 |
|---|---|---|
| 2024-10 | **Anthropic Computer Use** beta launch | OSWorld 14.9%（Sonnet 3.5）；公开承认 "需要更多真实轨迹数据" |
| 2024-12 | **Google Project Mariner** 发布 | 长 horizon (>10 步) 任务失败率 > 60% |
| 2025-01 | **OpenAI Operator** launch (CUA model) | 真实任务 success rate ~50%（公司内部 leak） |
| 2025-Q2 | Anthropic 公开招聘 "Computer Use Trainer" | $35-65/hr；证明这是高人工成本数据品类 |
| 2025-Q3 | Salesforce APIGen-2 paper | 学术界承认：合成轨迹 ≠ 真实轨迹质量，差距 ~20pp |
| 2025-09 | Mercor 公布 "Computer Use vertical" | contractor 月付 $10-30K，已是公司明牌 track |
| 2026-Q1 | Anthropic Claude 3.7 "extended computer use" | 仍 < 50% on OSWorld-Verified |

**核心 insight**：computer-use 是当前 agent 能力 vs 应用价值差距最大的领域 —— 产品都在卖、底层模型还在 50% 失败率。**真实轨迹数据是 #1 瓶颈**：

1. 不能 LLM 合成（屏幕分布太复杂）
2. 不能纯模拟（脱节真实 SaaS 的 quirks）
3. 必须 **人 + 半 agent 混合产出**

### 1.2 市场规模（硬数据）

| 维度 | 数字 | 来源 / 推算 |
|---|---|---|
| Anthropic CU 团队 | ~30 人 (2026-Q1) | LinkedIn 估算 |
| OpenAI Operator 团队 | ~50 人 | 招聘动态推断 |
| Google Mariner 团队 | ~25 人 | 推断 |
| Anthropic CU 轨迹采购预算（估算） | **$50-150M/年** | 类比 RLHF 历史预算 + Mercor 单契约规模 |
| 三家合计 TAM (2026) | **$300-500M/年** | |
| 三家合计 TAM (2028 推算) | **$1-3B/年** | RL env 增长曲线类推 |
| Mercor "Computer Use" track 月营收 | $5-20M | 推算（月付 $10-30K × 数百 contractor）|
| 已花钱证据 | Anthropic 2025-Q2 公开招 CU Trainer; Mercor 公开 vertical | 链上可验证 |

**TAM 关键论点**：computer-use = "长尾 SaaS × 长尾任务 × 多语言 UI" 三维爆炸 —— 单一 contractor pool 物理上做不到，**必须 permissionless 全球供给**才能覆盖。

### 1.3 为什么去中心化在这里**真的有优势**

> ⚠️ 这点最容易翻车。Web3 项目最常见的失败模式就是"硬把去中心化套上某个领域，但其实中心化做得更好"。这个 idea 经得起推敲：

**中心化 contractor 永远做不到的三件事**：

1. **长尾 SaaS 覆盖**
   - Surge / Mercor 主力 contractor 在欧美，操作的是 Salesforce / HubSpot / Notion
   - **覆盖不到**：飞书 / 钉钉 / 腾讯文档 / 中国银行网银 / 政府门户 / 印度 GST portal / 越南公共服务 / 律所 case management / 医院 EMR
   - 而 Anthropic CU 客户问 "能不能操作我们公司用的 X SaaS"，Anthropic 必须答得上

2. **地理 IP 多样性**
   - 大多数 SaaS 对单一 IP 反爬虫；contractor 公司用代理池容易被 ban
   - 真实分布式矿工 = 真实分布式 IP，是天然解

3. **小语种 UI 元素 grounding 数据**
   - 印地语 / 阿拉伯语 / 越南语 / 斯瓦希里语界面的 button/input 识别数据极稀缺
   - VLM 在这些语种上的 grounding 错误率 > 30%
   - Anthropic / OpenAI 都没有真实使用这些 UI 的员工 pool

**Bittensor 的多 miner 模型完美匹配**——这是 A3 真正成立的地方。

### 1.4 竞品全景

**链下中心化 contractor**

| 玩家 | 模式 | 弱点 |
|---|---|---|
| **Surge AI** | Computer Use track 是 2025 重点扩展，contractor 时薪 $40-80 | 121 人公司，contractor 池欧美为主 |
| **Mercor** | "computer use vertical"，按任务付 $50-300，3 万 contractor | 数据泄露事件 2026-04，客户开始找替代 |
| **Invisible Technologies** | 老牌 BPO 转 AI，CU 是新业务线 | 流程笨重 |
| **Snorkel AI** | 转型 enterprise agent training data | 偏中型企业自营 |
| **Anthropic Internal Trainer Pool** | 直接招 CU Trainer 内部跑 | 规模天花板 ~100 人 + 自家测自家 bias |

**半合成 / 工具链**

| 名字 | 做什么 | 不能替代我们的原因 |
|---|---|---|
| Salesforce APIGen-2 | LLM 合成 API 调用轨迹 | 脱节真实 SaaS UI |
| Microsoft AgentInstruct | 合成多轮工具使用 | 同上 |
| OSWorld / WebArena / AndroidWorld | 评测 benchmark | 评测，不是供给 |
| Browser Gym / WorkArena | 浏览器 agent 训练框架 | 框架，不是数据 |

**链上 Bittensor 内部**：SN62 Ridges (代码 agent)、SN64 Chutes (推理后端)、SN120 Affine (评估) —— **没有直接对手**。

**链上去中心化外部**：Prime Intellect Environments Hub —— 偏 RL env，不重叠。

**为什么至今没人在 Bittensor 做**：(1) Validator 成本高 ~1 GPU-hour/miner；(2) 法律灰色（SaaS ToS）；(3) 数据隐私 (PII redaction)；(4) VLM agent training 是稀缺技能。**这些都有 workaround**（见 §3 / §4）。

### 1.5 关键 Gap

Surge / Mercor / Invisible 做的是"高端定制 + 主流 SaaS"——他们的 contractor 物理上覆盖不到长尾。学术合成 (APIGen-2) 脱节真实。实验室自营 trainer pool 上限太低。

**我们的 niche** = 三件事的交集：
1. **Token 激励的多样性供给**：1000 个分布全球 miner ≠ Surge 121 人公司
2. **可验证的下游训练价值**：不是"看着合理"，是"训完真的让 OSWorld delta 提升"
3. **Permissionless 接入**：印度小镇懂 GST portal 的人 / 越南懂某政府系统的人都能接入

---

## 2. 这个子网做什么（WHAT）

### 2.1 战略选择：通用 vs 垂直

**A. 通用（all SaaS / all languages / all platforms）**
- ✅ 叙事大
- ❌ validator 成本爆炸（每 track 一套 eval suite）；冷启动复杂

**B. 垂直深做候选**

| 垂直 | 客户 | Verifiability | 推荐度 |
|---|---|---|---|
| **Browser/SaaS 长尾轨迹** | Anthropic CU / OpenAI Operator | 高（OSWorld/WebArena） | ⭐⭐⭐⭐⭐ |
| **Mobile (Android/iOS)** | Google Mariner Mobile / Apple Intelligence | 高（AndroidWorld） | ⭐⭐⭐⭐ |
| **企业 SaaS 工作流** | Salesforce Agentforce / Microsoft Copilot | 中（需自定义 verifier） | ⭐⭐⭐ |
| **政府 / 银行 portal** | RPA / 银行自动化 | 低（合规 + 私有） | ⭐⭐ |
| **游戏 / 创意软件** | NPC AI / 游戏 dev tools | 低（评估难） | ⭐ |

### 2.2 推荐切入：Browser/SaaS 长尾轨迹

理由：
- OSWorld + WebArena 已是公开 standard，冷启动**不需要自建 eval**
- 客户三家明牌（Anthropic / OpenAI / Google）
- 长尾 SaaS 是去中心化优势最强的地方

**架构层留口给 multi-track**：每个 track = (base_agent, eval_suite, train_recipe)。先发布 1 个 reference track（Browser/SaaS），后续社区治理增加 Mobile / Enterprise / Government 等 track。

---

## 3. 机制如何工作（HOW）

### 3.1 Reward 设计原理 — Distillation-based reward

**不能用什么**：直接给轨迹打"质量分"主观且 gameable；只看任务是否完成可以伪造（截屏作弊）；LLM-as-judge 噪声大且 game-able。

**核心思路**：

> Reward ≠ 轨迹本身评分
> Reward = **用这批轨迹 SFT/RL 一个标准小 agent 后，在私有 OSWorld/WebArena/AndroidWorld held-out 上的提升 (delta)**

这等价于在问："这批数据**真的能训出更好的 agent 吗**？"——而不是"这批数据**看起来好不好**"。

**Validator 评估三层**（每层都用自然语言描述，不依赖伪代码）：

1. **第 1 层 — 廉价过滤**（每条 trace ms 级）
   - schema 校验、任务完成信号、PII redaction 二次审计
   - replay_db 去重（perceptual hash + action sequence hash），抄袭直接 0
   - leak 检测：trace 截图不能含 held-out 题目（避免污染）—— 检测到 0 分
   - screenshot diversity 阈值
2. **第 2 层 — 核心 reward = distillation delta**
   - 加载冻结基线 agent（Qwen2.5-VL-7B-Instruct，hash-pinned）
   - 用过滤后的 trace SFT 500 步（同 epoch 全网 validator 用统一 seed，可复现）
   - 在 held-out 私有 split 上跑 OSWorld-V / WebArena / AndroidWorld
   - delta = 训练后分数 − 训练前分数 → 这就是 reward 信号
3. **第 3 层 — 多样性 bonus**
   - 比对 (app, locale, task_type) 在最近全网 submission 的分布
   - 长尾 SaaS / 小语种 UI / 新类型任务边际加权高

**为什么这个 reward 是 game-proof 的**：

| 攻击方式 | 失败原因 |
|---|---|
| 矿工手动标 "成功" 但其实没做完 | distillation 时学到错的，delta < 0 |
| 抄其他矿工轨迹 | replay_db + diversity bonus 双惩罚 |
| 用 GPT-4V 编一批假轨迹 | 假轨迹训完 agent 在真实 held-out 上反而退步 |
| 在轨迹里植入 held-out 题目让模型死记 | leak 检测 → 0 分 |
| 只刷主流 SaaS 任务 | diversity bonus 让长尾任务边际 reward 高 |
| Sybil 多账户灌 | Yuma stake-weighted + diversity penalty |

**最硬的防线**：reward 锚定**下游 agent 在真实评测上的提升**——你想拿高分必须真的产出有用数据，没法绕。

### 3.2 Miner ↔ Validator 完整交互路径

把"矿工 → validator → emission → 客户"端到端串起来，避免抽象。

**矿工侧（off-chain 工作）**

```
T0  ─ 注册：stake α 到 SN，获 UID + hotkey
T1  ─ 安装 Miner SDK：内置截图录制器 + 动作日志器 + PII redaction
T2  ─ 拉 task 池：从子网 task registry 拿 "目标 SaaS / locale / 任务类型"
        （v0：OSWorld/WebArena/AndroidWorld task pool 子集）
T3  ─ 本机执行任务：用自己的账号 + 真实 SaaS
        - 边做边录：每步 (screenshot.png, action.json, observation.json)
        - 任务完成自动打 done 信号
T4  ─ 本机后处理：
        - PII redaction（车牌 / 人脸 / 身份证 / 信用卡 / phone / email）
        - 去掉个人信息后生成 trace bundle
T5  ─ 上传 IPFS / R2 / S3，得到 CID
T6  ─ on-chain submit：commit (UID, CID, content_hash, tempo_id)
        - 用 hotkey 签名；一笔 extrinsic，gas 极低
```

**频率**：每 tempo (~72 min) 提交 1-N 个 trace bundle，每 bundle 20-100 traces。

**Validator 侧（每 tempo 一轮）**

```
V0  ─ pull：扫本 tempo 所有 miner 的 submission CID
V1  ─ Layer 1 廉价过滤（每条 trace ~ms 级）：
        schema / replay_db / PII / leak detect / diversity
V2  ─ Layer 2 distillation eval（per miner，~1-1.5 GPU-hour）：
        load Qwen2.5-VL-7B-Instruct (frozen, hash-pinned)
        SFT 500 steps with seed=epoch_seed
        run held-out OSWorld-V/WebArena/AndroidWorld 私有 split
        delta = post_eval - pre_eval
V3  ─ Layer 3 diversity bonus：
        比对 recent_global_submissions 的 (app, locale, task_type) 分布
        长尾 SaaS / 小语种 UI / 新类型任务边际加权
V4  ─ 计算 weight vector w[i] for each miner i
V5  ─ on-chain submit weights → Yuma 共识聚合
V6  ─ Yuma 输出最终权重 → 链上 emission 自动按权重发 α
```

**客户侧（off-chain 商业层）**

```
C0  ─ 实验室（Anthropic CU / OpenAI Operator / Google Mariner）订阅
C1  ─ 通过 marketplace 合约付费（USDC/TAO），按 token / trace / month
C2  ─ 解密授权：
        trace 默认对外加密；只有付费 buyer 拿到 decryption key
        validator 持续生成 "top-K trace feed"
C3  ─ 收入回流：buyer 付款的 X% 转入子网 emission pool
        → 直接加权进下一 tempo 的 reward（学 [[子网解剖/SN71 - Leadpoet|Leadpoet]] 模式）
```

### 3.3 关键设计要点 + Validator 成本

| 设计 | 理由 |
|---|---|
| **Track 多样化 + 轮换** | 防矿工只刷单一 SaaS；每 N epoch 轮换 |
| **Train seed 统一** | 同 epoch 内 validator 用同一 seed → 可复现 |
| **Held-out suite 私有 + 季度轮换** | 防过拟合 + 防泄漏 |
| **Base agent frozen checkpoint** | 全 validator 用同一 Qwen2.5-VL-7B-Instruct hash |
| **Replay DB 持久化** | 防换皮抄袭 |
| **PII redaction enforce** | 矿工必须自带 redaction |
| **Sandbox 检查** | 上传内容安全扫描 |
| **Validator 分成 ≥ 41%** | eval 成本高，必须激励 validator 参与 |

**Validator 成本估算**：

- Qwen2.5-VL-7B SFT 500 steps + held-out OSWorld eval ≈ ~1-1.5 GPU-hour on A100
- 100 miner × 1.2h = 120 GPU-hour / tempo
- 64 validator × 120 = **7680 GPU-hour / tempo**

**降本路径**：
1. **LoRA 替代全 SFT** → 单次 eval 30 min（4× 降本）
2. **分层评估** → 先 cheap heuristics 筛 top-K，再做完整 SFT（再 2-3×）
3. **分片 validation** → 每 validator 只评 1/N miner，Yuma 聚合
4. **Cache base agent eval** → baseline 全网共享

**目标**：每 validator < 200 GPU-hour / tempo ≈ ~$30 / tempo @ A100 spot。

### 3.4 收入回流（学 [[子网解剖/SN71 - Leadpoet]]）

- 实验室订阅 "top-K miner 月度 trajectory feed"，按 token 付费
- 收入按 validator stake + miner 贡献分成
- 长期把"实际付费"纳入 reward 加权 → 真需求子网

---

## 4. 风险 + Devil's Advocate（RISK）

> 站在最严苛投资人 / 怀疑者角度自我攻击，并给 defender 回答。按严重程度分级。
> 这一节合并了"机制层防御"和"战略层 DA"两个视角。

### 🔴 致命级（如果不能解决，子网不应做）

**DA1**：*"Anthropic / OpenAI 死也不会从 public chain 拉数据 —— NDA、IP 风险、监管。这是 deal-breaker。"*

**Defender**：
- Commit-reveal + buyer-locked decryption：trace 默认加密，只有付费 buyer + 选定 validator 持有解密 key
- 链上只有 hash，trace 内容 IPFS / 私有 CDN 分发
- 法律框架：buyer 签 data processing agreement，DPO 责任明确
- 链上先例：SN1 (Apex)、SN64 (Chutes) 已有企业客户走私有 endpoint
- 真实风险点不是"public" 而是"unauditable miner"，所以加 KYC 矿工层（可选）

**DA2**：*"SaaS ToS 违反就是法律核武器 —— Salesforce 一封 cease-and-desist 整个 subnet 死。"*

**Defender**：
- v0 严格 allowlist：只允许 OSWorld / WebArena 已涵盖的 task pool（公开学术数据，已被普遍接受）
- 用户自带账号 + 自带授权 model：合规责任在 user，不在 protocol
- 法律先例：hiQ v. LinkedIn (9th Cir 2022) 给 non-malicious automation 一定保护
- 长期：与 Notion / Linear / Zapier 等 API-friendly SaaS 直接合作
- 极端情况：单个 miner 违规 → 个人责任，不是 protocol responsibility

### 🟠 严重级（必须设计补丁，否则 viability 受损）

**DA3**：*"Distillation delta 信号 < 噪声 —— 100 条 trace 训练 delta 方差比均值还大，根本没法排序。"*

**Defender**：
- batch size 设定 ≥ 500 traces / miner / tempo
- 同 epoch 多 validator 平均（Yuma 聚合自带 denoising）
- 补充：3-5 次重复 SFT 取均值（成本可控时）
- 经验数据：Mercor 内部 eval 类似 delta 信号，500 sample 后 SNR > 3

**DA4**：*"Validator GPU 成本让 solo validator 亏钱跑路。"*

**Defender**：
- LoRA SFT 替代全量 → 4× 降本
- 分层评估 → 再 2-3×
- 分片 validation：每 validator 只评 1/N miner，Yuma 聚合
- Validator 分成提到 ≥ 41%
- 总成本目标：每 validator < 200 GPU-hour / tempo ≈ ~$30 / tempo @ A100 spot

**DA5**：*"Mercor 6 个月内开放 contractor pool 接 Bittensor token，moat 没了。"*

**Defender**：
- Mercor 开放 contractor 等于 cannibalize 自家 ARR，激励反向
- 即使发生：他们带的是 contractor，我们带的是 protocol；contractor 池可以有 N 个，protocol 只有 1 个
- 实质优势仍在：长尾 SaaS / 多语 UI / 地理 IP —— Mercor contractor 也填不上

**DA6**：*"实验室保密偏好 —— Anthropic / OpenAI 可能拒绝公开数据链（NDA 不可控）。"*

**Defender**：
- commit-reveal + buyer-locked 模式（trace 只对付费实验室解密）
- 与 DA1 的 defender 同源 —— 设计上就为闭门客户准备

### 🟡 可控级（影响产品力但不致命）

**DA7**：*"长尾 SaaS trace 质量 < curated contractor，下游买家不愿付同样价。"*

**Defender**：
- distillation reward 自动过滤：差数据 delta=0，无 emission
- 价格分层：top-K trace bundle 和 long-tail volume 不同档
- 市场自清算

**DA8**：*"多语言 UI claim 被夸大 —— Anthropic CU 已经支持印地语。"*

**Defender**：
- 支持 ≠ 准确。OSWorld-Multilingual 数据：VLM 在非英文 UI 的 element grounding 错误率 > 30%
- 生产可用 = < 5% 错误，差距 6×
- Anthropic 自己招 multilingual CU trainer 就是承认

**DA9**：*"PII redaction 在矿工端可被绕过。"*

**Defender**：
- 矿工端 SDK 强制 + validator 端二次 audit
- 检测到 PII → 整 batch 0 分 + slash stake
- Repeat offender → blacklist UID
- Anthropic-grade redaction model 强制嵌入 SDK（不可禁用）

**DA10**：*"Base agent drift —— Qwen2.5-VL → Qwen3-VL 后所有历史 trace reward 重算。"*

**Defender**：
- track 版本化（v1/v2），旧 track 渐进 deprecate，避免硬切
- 历史 reward 不重算，只影响新 epoch

**DA11**：*"政策风险 —— EU AI Act / 中国生成式 AI 管理办法 对 agent 数据合规要求未明。"*

**Defender**：
- 起步用 OSWorld/WebArena 公开数据 task pool，监管灰色面最小
- 长期 buyer 端承担 data controller 责任

### 🟢 轻微级（值得知道但不影响决策）

**DA12**：*"Computer-Use 整个品类可能死掉 —— frontier model 转向 tool-use API（直接 OpenAI Functions / MCP）。"*

**Defender**：
- 概率低：OpenAI Operator + Google Mariner + Anthropic Extended CU 三家 2026 仍坚持 vision-based
- 即使转向：trajectory data 仍可训 tool-use（action 序列 ≈ tool call 序列），只是 reward suite 换
- 多 track 架构本来就 future-proof

**DA13**：*"Bittensor 治理跟不上 base agent / eval suite 的快速演化。"*

**Defender**：
- track 版本化，季度 governance vote 节奏，比传统 DAO 快

---

## 5. 11 条金标准评分（SCORE）

| 条 | 状态 | 说明 |
|---|---|---|
| **A1. 客观打分** | ✅ | held-out OSWorld / WebArena delta 是数字 |
| **A2. 作弊空间小** | ✅ | distillation reward + replay_db + diversity bonus + leak detection 多重 |
| **A3. 去中心化必须** | ✅✅✅ | 长尾 SaaS + 地理 IP + 多语 UI 三重物理优势 |
| **B4. 真实付费方** | ✅✅✅ | Anthropic CU / OpenAI Operator / Google Mariner 三家明牌 |
| **B5. TAM** | ✅ | $300M-3B/年 |
| **B6. emission 外现金流** | ✅ | 实验室订阅 trajectory feed |
| **C7. Validator 成本** | ⚠️ | ~1 GPU-hour/miner，需优化（同 RL Env）|
| **C8. Reward latency** | ✅ | ~1-1.5h |
| **C9. 冷启动** | ✅ | OSWorld + WebArena + AndroidWorld 公开版做 v0 held-out |
| **D10. 大厂不愿做** | ⚠️ | Surge / Mercor 在做但限于 contractor 池 |
| **D11. GPT-5 做不到** | ✅ | 真实交互必须真人/真 agent 实跑 |

**最大风险点**：A3 物理上需要持续验证（部分长尾 SaaS 可能其实 contractor 也能覆盖）+ C7 验证成本。

---

## 6. 与姊妹 idea 的关系（FAMILY）

|      | RL Env Marketplace        | Reasoning Trace Marketplace | **Computer-Use Trajectory**          |
| ---- | ------------------------- | --------------------------- | ------------------------------------ |
| 矿工产出 | 可交互 RL 环境 (Gymnasium env) | reasoning trace (Q+CoT+A)   | (screenshot, action, observation) 序列 |
| 用法   | agent 在 env 上 RL → eval   | trace 蒸馏 SFT → eval         | trace SFT/RL → agent eval            |
| 客户痛点 | 缺"地方让 agent 跑"            | 缺"reasoning 例子"             | 缺"已有的真实操作录像"                         |
| 特殊价值 | env 设计本身有创意               | reasoning step 本身有信息        | 真实 SaaS / 长尾 / 多语言                   |
| 重叠度  | **互补**                    | **互补**                      | **互补**                               |

**三者可以同时存在**，分别瞄准 frontier lab 不同 budget line（RL infra / reasoning training / CU agent training）。

---

## 7. 下一步（ACTION，推进到 L3 PoC）

- [ ] **PoC：单 validator + 5 miner 跑通流程**
  - Base agent: Qwen2.5-VL-7B-Instruct
  - Held-out: OSWorld 30 任务子集 + WebArena 30 任务子集
  - 矿工先用 OSWorld 训练集做 trace 上传
  - 验证 SFT 500 step + eval 能在 < 90 min 跑完
- [ ] **Trace schema 定义**
  - 格式：JSONL + 截图 PNG + bbox + action JSON
  - Action 类型：mouse / keyboard / scroll / wait / done
  - 元信息：app / locale / task_id / completion_signal / verifier_output
- [ ] **PII redaction SDK**
  - 强制矿工端运行（车牌 / 人脸 / 身份证 / 信用卡 / phone / email）
  - validator 端再 audit
- [ ] **法律 / ToS 框架**
  - allowlist 模式：起步只允许 OSWorld + WebArena 公开 task pool 内的 SaaS
  - "用户自带账号 + 自带授权" 法律 template
  - 与 SaaS 公司沟通可能性（Notion / Linear 等开放 API 的）
- [ ] **客户访谈**
  - 优先：Anthropic CU team / OpenAI Operator team / Google Mariner / Mercor CU vertical lead
  - 二线：Salesforce Agentforce / Microsoft Copilot
- [ ] **vs Mercor 竞品 one-pager**
- [ ] **Anthropic 合规 / NDA / 数据交付方式探索**

---

## 8. 参考（REF）

### 关键产品 / 论文
- [Anthropic Computer Use announcement (2024-10)](https://www.anthropic.com/news/3-5-models-and-computer-use)
- [Google Project Mariner (2024-12)](https://deepmind.google/technologies/project-mariner/)
- [OpenAI Operator (2025-01)](https://openai.com/index/introducing-operator/)
- [OSWorld paper](https://arxiv.org/abs/2404.07972)
- [WebArena paper](https://webarena.dev/)
- [AndroidWorld paper](https://arxiv.org/abs/2405.14573)
- [Salesforce APIGen-2](https://apigen-mt.github.io/) (合成轨迹的失败案例参考)

### 市场 / 竞品
- [Mercor "Computer Use" track blog](https://www.mercor.com/blog)
- [Surge AI CoreCraft / EnterpriseBench](https://surgehq.ai/blog)
- [Anthropic 招聘 - Computer Use Trainer](https://www.anthropic.com/jobs)

### 技术
- [Qwen2.5-VL-7B-Instruct (HuggingFace)](https://huggingface.co/Qwen/Qwen2.5-VL-7B-Instruct)
- [Browser Gym / WorkArena (ServiceNow)](https://github.com/ServiceNow/BrowserGym)
- [hiQ v. LinkedIn 法律先例 wiki](https://en.wikipedia.org/wiki/HiQ_Labs_v._LinkedIn)

### Bittensor 相关
- [[Subnet Idea 5 - RL Environment Marketplace]] —— 姊妹 idea，互补
- [[Subnet Idea 3 - Reasoning Trace Marketplace]] —— 姊妹 idea，互补
- [[Subnet Idea 1 - 合成训练数据子网]] —— 姊妹 idea
- [[子网解剖/SN62 - Ridges AI]] —— 代码 agent 参考
- [[子网解剖/SN120 - Affine]] —— evaluation 机制参考
- [[子网解剖/SN71 - Leadpoet]] —— 收入回流模型
- [[设计约束 - Validator 成本与 UID 上限]]

---

## 返回

→ [[00 - 索引|子网 Brainstorm 索引]]
