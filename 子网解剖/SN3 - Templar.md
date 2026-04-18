---
title: SN3 Templar
tags: [subnet, sn3, templar, pretraining, llm, covenant, distributed-training]
netuid: 3
subnet_name: τemplar (Templar)
launch: 2023
status: active
category: llm-pretraining
created: 2026-04-17
updated: 2026-04-17
market_cap_rank: 8
---

# SN3 — τemplar (Templar)

> **市值 #8**（曾 #1）。去中心化预训练的旗舰实验——Covenant-72B 的诞生地。经历了 2026 年 4 月的剧烈动荡。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **3** |
| 名称 | τemplar (Templar) |
| 类型 | 大规模 LLM 去中心化预训练 |
| 团队 | Templar / 受 **Rao Foundation** 支持 |
| α 市值 | **~109,200 TAO (~$26.9M)**（峰值 ~$137M） |
| α 价格 | ~0.0261 TAO |
| GitHub | [tplr-ai/templar](https://github.com/tplr-ai/templar) |

## 2. 前置概念速查

理解 Templar 前，必须先懂两件事：

### 2.1 预训练 (Pre-training)

LLM 训练分两阶段：
- **预训练**：从零学"语言是什么"——读互联网 TB 级文本，预测下一个词，成本**几百万到几亿美金**
- **微调**：教会模型"听话 / 做特定任务"——几千条精选数据，成本几千到几万美金

预训练决定模型的**智商天花板**，微调只是雕花。Templar 干的就是**用去中心化网络替代中心化集群**完成这个最贵的阶段。

### 2.2 Gradient (梯度)

模型 = 一个有几百亿参数的函数。训练每一步：
1. 输入一批数据，看模型输出错得多离谱 → **Loss**
2. 算出"每个参数该往哪调才能让 loss 下降最快" → **Gradient**
3. 按 gradient 更新参数 → 重复几百万次

**类比**：蒙眼下山。Loss = 当前海拔，Gradient = 下坡最陡的方向。

**关键数字**：70B 参数模型的 gradient = **~280 GB 数据**（每个参数对应一个 float32 调整值）。这是 Templar 核心工程难题的源头。

## 2.5 中心化竞品 / Alternatives

### 中心化训练玩家（LLM 预训练的对手）

| 玩家 | 规模 / 路线 |
|---|---|
| **OpenAI (GPT-5)** | 数十万 H100，闭源，~$5B+ 单次训练预算 |
| **Anthropic (Claude 4.x)** | 数万 H100/B200，闭源 |
| **Google DeepMind (Gemini 3)** | TPU v5p 集群，自研硬件 |
| **Meta AI (Llama 4)** | 开源旗舰，$10B+ 基础设施投入 |
| **xAI Colossus** | 10 万 H100 单集群（孟菲斯），Grok 系列 |
| **Mistral / Cohere / AI21** | 中型闭源，企业路线 |
| **DeepSeek / Qwen / Kimi** | 中国开源，追赶 SOTA |

### 去中心化训练 Alternatives（Templar 的真正同行）

| 项目 | 机制 | vs Templar |
|---|---|---|
| **Prime Intellect (INTELLECT-1/2)** | 去中心化训练 + 代币激励 + 共享 RL | 最直接对标，INTELLECT-2 32B 已发布 |
| **Nous Research (Psyche / DisTrO)** | 分布式训练 + 开源算法 | DisTrO 是通信压缩算法，Templar 借鉴的基础 |
| **Gensyn** | 去中心化 ML 训练市场（Polkadot 生态） | 面向训练任务撮合，非 specific model |
| **SN9 IOTA (Bittensor 内)** | 竞争式 + 部分协作训练 | 机制差异见下文第 6 节 |
| **Flower Labs / PyTorch Federated** | 联邦学习框架 | 非代币激励，enterprise 路线 |

### 对比维度

| | Templar | Prime Intellect | Nous Psyche | GPT-5 (OpenAI) | Llama 4 (Meta) |
|---|---|---|---|---|---|
| 训练规模 | 72B | 32B (INTELLECT-2) | 进行中 | ~1T+ | 400B |
| 节点数 | ~70 全球 | 30+ 全球 | ~50 | 单集群 | 单集群 |
| 开源 | ✅ | ✅ | ✅ | ❌ | ✅ |
| 代币激励 | ✅ α_3 | ✅ INTL | ❌ (基金支持) | ❌ | ❌ |
| 训练效率 | 低（慢 10x） | 中 | 中 | 极高 | 极高 |
| 模型可用性 | 开源权重 | 开源权重 | 开源权重 | 闭源 API | 开源权重 |

### 为什么有机会 / 可能输

**机会**：
1. **政治正当性**——"不被寡头垄断的 AGI" 是长期 AI 安全叙事
2. **补贴经济学**——emission 补贴矿工 → 比中心化便宜（理论上）
3. **全球长尾 GPU**——全世界闲置数据中心有几十万张卡，中心化集群建不了这么大

**可能输**：
1. **效率 gap 10×**——通信墙是物理限制，短期无解
2. **Llama 4 已够强**——开源 SOTA 已经免费，谁要花钱买 Covenant-72B？
3. **商业化闭环缺失**——训出模型后怎么变现？Covenant AI 事件已证明这是致命短板
4. **Prime Intellect 替代威胁**——同样路线但不绑 Bittensor 机制，可能分流社区

## 3. 任务定义

**去中心化 LLM 预训练。** 矿工节点组成分布式训练集群，协作训练 70B+ 参数的大模型。

```
不是每个 miner 独立训练一个模型（那是 SN9）。
Templar 是 N 个 miner 组成一个"虚拟集群"，
用分布式梯度聚合协作训练同一个模型。
```

核心产出：**Covenant-72B**——第一个由去中心化网络训练的 70B+ 参数 LLM。

```
~70 个全球分布节点
      │
      ├── 各自持有同一份模型参数
      ├── 各自拿一批数据算 local gradient
      │
      ▼
梯度聚合 (Ring AllReduce / gossip)
      │
      ▼
全局 gradient → 所有节点更新参数
      │
      ▼
循环几百万次 → 最终输出 Covenant-72B
```

## 4. 为什么提交 Gradient 而不是模型权重？

这是 Templar 协议设计的核心，也是它和 SN9 的根本分野。

| 提交内容 | 可否合并？ | 协作模式 |
|---|---|---|
| **Gradient** | ✅ 可加权平均（数学上有意义） | 真协作——N 个 miner 共建一个模型 |
| **模型权重** | ❌ 两个 70B 模型加起来 ≠ 更好的 70B | 各玩各的——每人训一个独立模型 |

Gradient 代表"**这批数据对参数的调整建议**"，可叠加。权重代表"**整个模型的状态快照**"，不可合。这个选择决定了 Templar 的整个拓扑结构。

## 5. 三大技术难题（去中心化训练的铁三角）

### 5.1 难题一：通信墙 (Communication Wall)

```
每训练一步，所有 miner 要交换各自的 280GB gradient。

假设 70 个 miner 做 AllReduce：
  每个 miner 发 ≈ 280GB，收 ≈ 280GB
  全网每步总流量 ≈ 40 TB

家用宽带 1 Gbps → 单节点传 280GB ≈ 37 分钟
数据中心 100 Gbps → ≈ 22 秒

训练一步算力可能几秒完成 → GPU 99% 时间在等通信
```

**Templar 的解法**（核心工程突破）：

- **Gradient compression**：float32 → int8 甚至 1-bit，体积缩 4-32 倍
- **Sparse updates**：只传"最重要的 1% 参数"的梯度
- **Gossip 拓扑**：放弃全连接 AllReduce，改成相邻节点病毒式互传

**代价**：精度损失 + 收敛变慢。中心化集群 1 天的活，Templar 要跑 1-2 周。

### 5.2 难题二：拜占庭容错 (Byzantine Fault Tolerance)

开放网络里 miner 有各种作弊动机：

| 作弊方式 | 动机 | Validator 如何检测 |
|---|---|---|
| **零梯度** | 不算，白拿奖励 | 抽样验证 + 算力证明 |
| **反向梯度** | 破坏训练（竞争对手搞破坏） | 应用后看 loss 变化方向 |
| **抄袭梯度** | 复制别人的，不独立计算 | 加噪声 challenge，看是否独立计算 |
| **随机噪声** | 伪装成真梯度 | 统计特征不符合真 gradient 分布 |

评分公式：
```
score = gradient_quality × compute_proof × uptime × uniqueness
         (方向对不对)    (真的算了吗)   (在不在)  (不是抄的)
```

### 5.3 难题三：异步与掉队 (Stragglers)

- **全同步**：等所有人到齐才进下一步 → 最慢的拖累所有人
- **全异步**：各自跑，但慢节点的 gradient 是基于"过期"参数算的 → 更新时变成噪声

**Templar 的策略**：半同步 + 容忍窗口。等 N 秒，没到的这轮跳过，下轮再加入。

## 6. Templar vs SN9 核心区别（深度对比）

> **一句话核心区别**：
> Templar 是"共产主义"——所有 miner 协作建一栋楼。
> SN9 是"资本主义"——所有 miner 各自建楼，最好看的那栋赢。

### 6.1 机制层：协作 vs 竞争

**Templar**：一个模型，所有人共建
```
  miner_1 ┐
  miner_2 ├→ gradient 聚合 → 更新同一份参数 → 下一轮
  miner_N ┘

  所有人最终得到同一个产出：Covenant-72B
```

**SN9**：N 个模型，各自为战
```
  miner_1 → 自己训 model_A → 上传 HuggingFace
  miner_2 → 自己训 model_B → 上传 HuggingFace
  miner_N → 自己训 model_N → 上传 HuggingFace
                │
                ▼
          Validator 评测所有模型
                │
                ▼
  Best model 拿最多奖励，其他人拿剩的（赢家通吃曲线）
```

### 6.2 技术层：Gradient vs Weights

| 维度 | Templar (gradient) | SN9 (weights) |
|---|---|---|
| **提交内容** | 几 GB 压缩后梯度 | 完整模型权重 (10-100+ GB) |
| **能合并吗？** | ✅ 数学上可加权平均 | ❌ 两个模型相加 = 乱码 |
| **Validator 做什么** | 抽检梯度方向对不对 | 跑 benchmark，比 perplexity |
| **Miner 独立性** | 低（必须同步参数） | 高（完全自主训练） |
| **网络通信** | 持续高频（每步同步） | 低频（训完才上传） |

### 6.3 评分哲学：过程 vs 结果

**Templar：过程评分**
> 你每一步贡献了多少真实的 gradient？
- 评"努力 + 方向正确性"
- 即使贡献不是最好，只要真实就有奖励
- 适合"所有人同一条船"的场景

**SN9：结果评分**
> 你的模型在 benchmark 上跑多少分？
- 评"作品质量"
- 99 个 miner 训出垃圾 → 0 奖励
- 1 个 miner 训出 SOTA → 拿走绝大多数奖励
- 纯赢家通吃

### 6.4 拓扑对比

```
Templar:                      SN9:

   [miner_1]                     [miner_1] ─┐
   [miner_2] ◄─网状通信─►        [miner_2]  │ (互不通信)
   [miner_3]                     [miner_3] ─┤
      ▲                              ...    │
      │ (必须同步)                   [miner_N]┘
      └───→ 一份共享参数
                                    每人一份独立参数
```

Templar 需要**持续可靠的网络通信**；SN9 的 miner **几乎不用互通**，上传成品即可。

### 6.5 实战产出对比

| | **Templar** | **SN9** |
|---|---|---|
| 产出 | Covenant-72B（一个 70B 旗舰） | 历次冠军组成的模型库 |
| 模型规模 | 单个大（~72B） | 单个小到中（通常 <10B，偶尔 14B） |
| 训练周期 | 持续数月的单次大训练 | 持续小规模迭代 |
| 生态效应 | 一个明星产品 | 一个模型进化实验室 |

**关键观察**：SN9 的 miner **单节点做不动 70B+**，所以 SN9 "最大可行模型"卡在 14B 左右。这就是 Templar 存在的独特价值——**协作机制能做 SN9 做不了的事**。

### 6.6 各自的致命弱点

**Templar 的阿喀琉斯之踵**
- 通信墙：网络抖动 → 全网停摆
- 搭便车 (free-rider)：拜占庭容错再好仍有人少算多报
- 产出中心化：一个模型 = 一个商业出口 = Covenant 事件悲剧

**SN9 的阿喀琉斯之踵**
- 模型规模上限：单节点做不了 70B+，永远追不上 Templar 的雄心
- 抄袭问题：miner 可直接下载 best model 微调后上传（SN9 持续在斗）
- 赢家通吃内卷：99% 算力浪费，经济上低效

### 6.7 什么场景用哪个机制更优

| 目标 | 选 | 原因 |
|---|---|---|
| 70B+ 旗舰大模型 | Templar | 单节点做不动，必须协作 |
| 7B-14B 垂直模型 | SN9 | 单节点能承担，竞争出质量 |
| 需要模型多样性 | SN9 | 自然产生差异化 |
| 需要统一标准模型 | Templar | 协作产出唯一产品 |
| 网络不稳定环境 | SN9 | 不依赖实时通信 |
| 算力充足但分散 | Templar | 碎片算力能串成大集群 |

### 6.8 对生态的意义

不是"谁更好"，是**两种互补实验**：

- **Templar** 证明"去中心化网络能否做中心化集群做的事"（旗舰大模型）
- **SN9** 证明"去中心化网络能否做中心化公司做不了的事"（开放式模型市场）

两者都没真正赢，但各自给出了答案：**Templar 证明技术可行**（但商业化难），**SN9 证明市场可行**（但规模上限低）。

## 7. Covenant 事件（2026 年 4 月 12 日）

> [!warning] 重大事件
> **Covenant AI**（基于 Covenant-72B 的商业实体）宣布退出 Bittensor 生态，抛售 **$10.2M** 的 TAO。

### 7.1 冲击时间线（[[dTAO]] 机制下）

```
Step 1: Covenant 从 SN3 的 TAO/α 池抽走 $10.2M TAO
Step 2: SN3-α 价格暴跌（池子 TAO 端骤减）
Step 3: α 价跌 → emission 权重自动下调
Step 4: yield 跌 → 散户/validator 恐慌跟卖 → α 价继续跌
Step 5: 恶性循环 → 5 天内从 #1 跌到 #8
```

### 7.2 影响

- SN3 α 从峰值 ~$137M 暴跌至 ~$27M（**-80%**）
- TAO 本身下跌 7-20%
- 事件余波影响整个 Bittensor 市场信心

### 7.3 教训

> **去中心化生产 ≠ 去中心化所有权。** Covenant-72B 的模型权重可能是去中心化训练出来的，但它的商业化出口被一家实体 (Covenant AI) 垄断。这家实体一旦退出，子网 α 估值会被瞬间摧毁。

这不是 Templar 独有的问题——**所有"产出开源模型"类子网都有同样的结构性风险**。

## 8. Templar 为什么能当过 #1？（dTAO 版本）

> [!important] 机制澄清
> Emission 分配**不是** root subnet 64 个 validator 投票决定的——那是 pre-dTAO 的旧机制（2023-2024）。[[dTAO]] 上线（2025-02）后改为**市场定价**。

### 8.1 dTAO 下的 Emission 分配

每个子网有一个 TAO/α 流动性池，每天 7200 TAO 按**各子网 α 价格相对高低**自动分配：

```
emission_SN_i = 7200 × (α_price_i / Σ all α_prices)
```

**α 价越高 → emission 越多**。"投票"变成了"买 α"——所有往子网池子里投 TAO 的人都在"投票"。

### 8.2 Templar 冲 #1 的路径

```
Covenant-72B 发布（技术里程碑）
      │
      ▼
叙事爆发：
  "第一个去中心化训练的 70B+ LLM"
  媒体、KOL、Rao Foundation 背书
      │
      ▼
散户 + 鲸鱼 + 机构冲进 SN3 的 TAO/α 池
      │
      ▼
大量 TAO 换成 SN3-α → α 价暴涨
      │
      ▼
α 价 #1 → emission 权重 #1 → 市值 #1
      │
      ▼
emission 多 → yield 高 → 
更多人想参与 SN3 → 再买 α → 正反馈 📈
```

**谁在"投票"？**——所有往 SN3 池投 TAO 的 holder。不是 64 个 validator，是整个市场。

### 8.3 dTAO 是进步还是退步？

| 旧机制 (pre-dTAO) | 新机制 (dTAO) |
|---|---|
| 64 个 root validator 投票 | 所有 TAO holder 买 α |
| 半中心化治理 | 更市场化 |
| 反应慢（投票周期） | 反应快（实时价格） |
| 容易被政治操纵 | 容易被资金流操纵 |

**根本矛盾没变**：L1（真实收入）仍然几乎不进入定价循环。α 价反映的还是**叙事 + emission 预期**，不是**这个子网赚了多少钱**。Bittensor 只是把治理从寡头投票换成了市场投票。

## 9. 三层估值

### Layer 1: 真实收入 ❌
- Covenant-72B 是开源模型，**无官方 API 收费服务**
- 没有企业客户付费接入，没有 SaaS 订阅
- 团队不从"卖模型"赚钱——收入来自 emission 分成

### Layer 2: Emission Yield ⚠️
- 从 #1 跌到 #8，emission 大幅减少
- 按 #8 排名估算，整个子网每天流入 TAO ≈ $30-50k
- Subnet owner（Templar 团队）每天可能入账几千到 1 万美金

### Layer 3: 叙事 ⚠️→❌
- Covenant 事件严重伤害叙事
- "去中心化训练可行但商业化路径不清"成为共识

## 10. 批判性视角：这个子网到底赚钱吗？

直接答：**没赚钱，至少没直接赚**。

$27M 市值的支撑来源：

```
✅ Emission yield  —— 网络印钞分得的份额（L2）
✅ 叙事溢价        —— "去中心化 AGI" 故事的市场定价（L3）
❌ 真实收入        —— ≈ 0（L1 空缺）
```

### 这算不算庞氏？

> 结构上**有庞氏倾向**，但不完全是。

```
庞氏定义：新人的钱支付老人的回报，无外部价值输入。

Bittensor emission:
- 新人买 α → 推高 α 价 → 老 holder 赚钱          ← 像庞氏
- 子网产出真实价值（如 [[SN64 - Chutes]] 的推理） ← 不是庞氏
- Templar 目前偏前者
```

### 还有人买 SN3-α 的合理逻辑

1. **Emission 套利**：只要 α 跌幅 < emission yield，持 α 就赚
2. **技术期权**：赌 Templar 某天把 Covenant-72B 变成真实 API 服务
3. **抄底赌复活**：从 #1 跌到 #8，团队翻身就弹
4. **生态信仰**：赌 Bittensor 整体市值涨，top 10 子网跟涨

**关键判断**：一个子网的估值最终必须由 L1 接住，否则只是 L2/L3 博弈。Templar 现在还没接住。

## 11. 风险

1. **Covenant 后遗症** — 信心修复需时间
2. **商业化路径不清** — 开源模型 → 收入的路径未打通
3. **训练效率** — 通信开销使效率远低于中心化训练（慢 10 倍起）
4. **竞争降维打击** — Llama 4、Claude 5 等闭源巨头持续拉大差距
5. **单点依赖** — Rao Foundation 撤支持会是第二次 Covenant 事件
6. **dTAO 波动** — 市场化 emission 意味着短期波动被放大，叙事破灭即估值崩塌

## 12. 核心观察

> [!tip] Templar 的历史意义
> 不管 α 价格如何，Templar 证明了一件事：**去中心化预训练 70B+ 参数模型是技术上可行的**。这在 2023 年被认为不可能。但**可行 ≠ 高效 ≠ 有商业价值**——SN3 的挣扎正是这三者差距的体现。

> [!note] Templar 作为 Bittensor 经济学的教科书案例
> 不管你看不看好 Templar，它的完整生命周期——技术突破 → 叙事爆发 → 冲顶 #1 → 商业化危机 → 暴跌 #8——**把 Bittensor 的经济机制、政治经济学、估值错配问题一次性演绎了一遍**。理解 Templar = 理解当前 Bittensor 的生态本质。

## 13. 参考

- [GitHub: tplr-ai/templar](https://github.com/tplr-ai/templar)
- [taostats.io/subnets/3](https://taostats.io/subnets/3)
- [Covenant AI exit — Blockonomi](https://blockonomi.com/bittensor-subnets-hit-550m-valuation-as-covenant-72b-marks-decentralized-ai-milestone/)

## 相关链接

- [[dTAO]] — 2025-02 后的 emission 分配机制
- [[Yuma 共识]] — 子网内部 validator 打分机制
- [[Alpha 代币]] — 每个子网的 α 币如何定价
- [[SN9 - IOTA]] — 竞争式预训练，与 Templar 形成对照
- [[SN64 - Chutes]] — L1 真实收入型子网，对比 Templar 的 L2/L3 驱动

→ [[00 - 索引|子网解剖索引]]
