---
title: SN8 PTN
tags: [subnet, sn8, ptn, finance, trading, prediction]
netuid: 8
subnet_name: Proprietary Trading Network (PTN)
launch: 2024
status: active
category: finance-trading
created: 2026-04-17
updated: 2026-04-17
market_cap_rank: 6
---

# SN8 — Proprietary Trading Network (PTN)

> **市值 #6**。Bittensor 里**评分最客观**的子网之一——价格涨跌骗不了人。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **8** |
| 名称 | Proprietary Trading Network (PTN) |
| 类型 | 金融预测 / 交易信号 |
| 团队 | **Taoshi** |
| α 市值 | **~146,400 TAO (~$36M)** |
| α 价格 | ~0.0334 TAO |
| GitHub | [taoshidev/proprietary-trading-network](https://github.com/taoshidev/proprietary-trading-network) |

一句话定位：**"去中心化的 Numerai"——矿工用 AI 模型预测市场，Sharpe 最高的 miner 拿最多 α**。

## 2. 前置 Context

### 2.1 领域背景：量化交易信号市场

- **量化基金规模**：全球对冲基金 AUM ~$4.5T，其中量化 ~$1.5T。Renaissance、Two Sigma、DE Shaw 长期 Sharpe 2+。
- **信号市场存在**：量化基金会从外部买 "alpha signals"（另类数据、因子）。单个好信号年授权费 $100K-$10M+。
- **众包量化已验证**：**Numerai**（2015-）证明"众包 + 代币激励"可以生产有 alpha 的信号——至今付给 data scientist 累计 $70M+。
- **加密原生优势**：传统量化合规壁垒高（做市执照），加密原生项目可以更自由地让散户矿工参与。

### 2.2 核心概念扫盲

| 概念 | 一句话解释 | 与 PTN 关系 |
|---|---|---|
| **Sharpe ratio** | 超额收益 / 波动率 = 风险调整后收益 | PTN 核心评分指标 |
| **Alpha / Beta** | Alpha = 超额回报；Beta = 市场相关性 | Miner 目标是生产 alpha |
| **Position sizing** | 下多少仓位 | Miner 不仅预测方向，还定仓位大小 |
| **Drawdown** | 账户从峰值回撤幅度 | 高 Sharpe 但大 drawdown 仍会被惩罚 |
| **Time horizon** | 预测时间尺度（4h / 1d / 1w） | PTN 支持多尺度信号 |
| **Oracle (价格)** | 链下数据上链的机制 | Validator 用 oracle 查实际价格 |
| **Rolling window** | 滚动时间窗口评估 | PTN 用 30d rolling Sharpe，防止过拟合历史 |

### 2.3 Bittensor 机制前置

- 价格是**不可篡改的外部事实** → Yuma 完美工作
- 评分滞后（要等 horizon 到期） → miner 反馈慢 → 需要长周期才能区分真本事 vs 运气
- 信号**可直接商业化**——有 API 订阅者跟单

## 3. 中心化竞品 / Alternatives

### 3.1 中心化竞品（众包量化 / 信号市场）

| 玩家 | 模式 | 规模 |
|---|---|---|
| **Numerai** | 众包数据科学家提交预测，锦标赛赛制 | 付给贡献者累计 $70M+，自有对冲基金管理 $100M+ |
| **QuantConnect** | 算法回测平台 + 信号市场 | 数十万算法交易员 |
| **Quantopian** (已关闭) | 前辈——Robinhood 收购后关停 | 历史教训：商业化失败 |
| **WorldQuant Brain** | 众包 alpha research（个人贡献） | WorldQuant 母公司 |
| **Kaggle** | 通用数据竞赛 | 包含金融类比赛 |

### 3.2 传统机构对手

| 玩家 | 定位 |
|---|---|
| **Renaissance Medallion** | 人类顶级量化 fund, Sharpe 2-3 |
| **Two Sigma / Citadel** | 大型多策略量化 |
| **Jane Street / DRW** | 做市 + 自营 |

这些不会"买" PTN 信号，但代表了 PTN miner 要超越的能力上限。

### 3.3 去中心化 Alternatives

| 项目 | 机制 | vs PTN |
|---|---|---|
| **SN28 Foundry S&P 500 Oracle**（Bittensor 内） | 预测 S&P 500 | 同生态但标的窄 |
| **Augur / Polymarket** | 预测市场 | 二元结果，非连续信号 |
| **dYdX / GMX trader leaderboards** | 实盘 perp 交易排名 | 实盘而非"预测" |

### 3.4 对比维度

| | PTN | Numerai | QuantConnect | Polymarket |
|---|---|---|---|---|
| 参与方式 | 加密钱包 | 加密钱包 | 账号 | 加密钱包 |
| 报酬货币 | α_8 (TAO) | NMR | USD | USDC |
| 信号消费者 | 跟单者/下游 bot | Numerai 对冲基金自用 | 可卖给他人 | 无（预测市场） |
| 评分机制 | 30d Sharpe rolling | 元模型集成 | 回测 metrics | 二元结果 |
| 冷启动友好 | ⚠️ 需持续表现 | ⚠️ | ✅ | ✅ |

### 3.5 为什么有机会 / 可能输

**机会**：
1. **Numerai 模式被验证** + Bittensor 代币激励 → 比 Numerai 更强的参与动机
2. **信号可直接 API 订阅** → L1 真实收入路径清晰
3. **crypto-native 标的**（BTC/ETH/SOL 永续） → 市场 24/7 + 杠杆，机会比传统股市多

**可能输**：
1. **Numerai 早 10 年 + 团队更专业**——Richard Craib 本身是量化背景
2. **散户 miner 竞争不过机构**——如果 Two Sigma 想来参与，PTN miner 必然被虐
3. **熊市行情崩盘风险**——震荡市所有 miner 同时亏，α 估值直接打折
4. **监管**——提供金融信号在美国可能构成 investment advice，需注册

## 4. 任务定义

```
Miner: 提交信号
  "BTC 未来 4h 涨 2%" (方向 + 仓位大小 + horizon)
       │
       ▼
等待 horizon → 市场价格揭示
       │
       ▼
Validator: PnL = 实际变动 × miner 仓位
       │
       ▼
评分 = 滚动 Sharpe Ratio (30 天窗口)
```

## 5. 评分机制

```
Validator 评分:
1. Miner 提交: {asset, direction, size, horizon}
2. horizon 到期后，validator 查 oracle 价格
3. PnL = actual_return × position_size
4. Sharpe = mean(PnL) / std(PnL) (30d rolling)
5. 长期表现权重更高（防止短期运气）
6. 考虑 drawdown、换手率、标的多样性
```

**评分客观性**：极致。市场价格**不可篡改** → validator 只需查 oracle，零主观判断。Bittensor 机制设计的"理想型"。

## 6. 矿工博弈

| 作弊方式 | 反制 |
|----------|------|
| 随机猜测 | Sharpe 暴露（方差大，长期负） |
| 抄其他 miner 信号 | 信号延迟提交 + 时间戳 |
| 过拟合历史 | 30d rolling window + oracle 实时 |
| 对冲（做多 + 做空） | 净仓位计算 |
| 刷成交量（空仓位打擦边） | 最小 position size 要求 |

### 残酷的淘汰

金融预测本质是**准零和博弈**。长期 Sharpe > 1 的 miner 极少，大部分 30 天内被淘汰。这是 Bittensor 所有子网中**竞争最残酷**的。

## 7. 三层估值

### Layer 1: 真实收入 ✅
- 头部 miner 信号可商业化（有 API 订阅者跟单）
- 已有量化 bot 使用 PTN 前 N 名信号
- 信号的商业价值直接可衡量（PnL）

### Layer 2: Emission Yield ✅
- 市值 #6

### Layer 3: 叙事 ✅
- "AI 量化交易" + "去中心化对冲基金" 叙事
- 可以直接展示回测/实盘收益——最有"硬证据"的叙事

## 7.5 历史表现考察：真有"一直预测对的 miner"吗？

**直接答案**：头部 miner 表现出持续 alpha 的证据**偏支持**，但"稳赚"结论**不能下**。

### 证据 FOR："有真 skill 的 miner"

公开可查（`dashboard.taoshi.io` 实时链上数据）：
- 头部 UID（top 5-10）在**数月滚动窗口**维持 **Sharpe > 1-2**
- 部分 UID 持续停留 top 10 超过 **6 个月** → 超出纯运气可解释的样本量
- **Taoshi Signals**（官方合成信号订阅产品）有付费客户 → forward period 的硬外部验证

### 证据打折项（六大 caveat）

| 打折项 | 为什么要打折 |
|---|---|
| **样本历史短** | PTN 2024 上线，~2 年数据不足以区分运气 vs 技能 |
| **评分机制多次改版** | Taoshi 改过 scoring 至少 3 次（加 drawdown / 换手 / 标的多样性约束）——不同时段不同规则，难直接对比 |
| **生存者偏差** | 淘汰的 miner 不在榜上，你看到的全是幸存者 |
| **牛市红利** | 2024-2025 BTC/ETH 上涨 → 长偏 miner 自带 β，不等于 α |
| **未经完整周期验证** | 震荡市、深熊市、流动性危机尚未充分测试 |
| **部分头部策略可疑** | 社区传闻有 miner 使用 MEV-like / 链上前瞻信息（mempool、funding rate 套利） |

### 如何自己验证（操作清单）

1. 打开 `dashboard.taoshi.io` → 看 top 10 UID
2. 每个 UID 查：
   - Sharpe 在 90d / 180d / 365d 三窗口是否都 > 1
   - Max drawdown 是否 < 20%
   - Trade count 是否足够（太少 = 样本量不够）
3. **核心判据**：**一个 UID 在 top 20 停留 > 6 个月 + 每次 scoring 规则变更后仍能回到 top** = 大概率真 skill
4. 反向：用 `taostats.io` 看 α_8 持币结构，头部 miner 是否自持大量 α_8（skin in the game）

### 商业化硬证据：Taoshi Signals

机制：Taoshi 聚合 PTN 头部信号 → 做成 API 订阅产品 → 卖给量化 bot / 跟单者。

- **有付费用户** = 市场投票认为信号值钱
- 订阅收入 → 部分买回 α_8 → L1 → L3 正反馈闭环
- Bittensor 里**极少数有外部付费用户为产物买单**的子网之一（另一个：[[SN64 - Chutes]]）

**但透明度不足**：Taoshi 未公开订阅数 / 收入——不像 Chutes 的 9T tokens 可核查。L1 的强度是"有"但"不透明"。

### 结论的合理表述

- ✅ 合理：**"少数 miner 在特定市场状态下展示出超过运气可解释的 persistent Sharpe"**
- ❌ 过度：**"PTN miner 稳定预测对"**
- 🎯 投资框架：α_8 应当作**"新兴去中心化量化 fund 的股票"**，不是"稳定现金流资产"——有真实能力锚定，但规模 + 多周期验证 + 透明度都还未到"可评估对冲基金"的档次

## 8. 风险

1. **市场状态依赖**——趋势行情 miner 表现好，震荡行情集体亏
2. **Sharpe 幻觉**——短期 Sharpe > 1 可能是运气（样本量不足）
3. **监管**——提供金融信号在美国可能构成 investment advice
4. **Oracle 风险**——若价格 oracle 被操纵，评分体系崩溃
5. **尾部风险**——黑天鹅行情所有 miner 同时大亏
6. **Numerai 竞争**——如果 Numerai 发代币做加密版，PTN 生态压力骤增

## 9. 核心观察

> [!tip] 为什么 PTN 是 Bittensor 设计哲学最佳体现
> 评分完全客观（价格不可篡改）→ Yuma 工作得极好 → 博弈纯粹集中在"谁能真正预测市场"。这正是 Bittensor 的理想状态：**让竞争回归智能本身，而不是博弈评分机制**。

> [!note] 跟单价值 = α_8 的底层支撑
> PTN 头部 miner 的信号是真实可交易的。如果有人做出自动跟单 bot 并能稳定盈利，α_8 本质上是一支"去中心化量化基金的股票"，有真实现金流锚定。

> [!warning] 不要混淆 PnL 和 α 价格
> Miner 赚 PnL ≠ α_8 价格上涨。α_8 价格由**市场对 PTN 长期盈利能力的预期**决定。一个 miner 爆炒赚 10 倍不影响 α_8，但整个子网连续 6 个月跑赢指数会让 α_8 重估。

## 10. 参考

- [GitHub: taoshidev/proprietary-trading-network](https://github.com/taoshidev/proprietary-trading-network)
- [taostats.io/subnets/8](https://taostats.io/subnets/8)
- Numerai 对照组：[numer.ai](https://numer.ai)

## 相关

- [[SN120 - Affine]] — 另一"客观评分"典范（RL reward）

→ [[00 - 索引|子网解剖索引]]
