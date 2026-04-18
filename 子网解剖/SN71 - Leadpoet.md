---
title: SN71 Leadpoet
tags: [subnet, sn71, leadpoet, sales-intelligence, b2b]
netuid: 71
subnet_name: Leadpoet
launch: 2025-10
status: active
category: sales-intelligence
created: 2026-04-16
---

# SN71 — Leadpoet

> **注意命名**：是 **Leadpoet**（一个词），不是 "Lead Poet"。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **71** |
| 名称 | Leadpoet |
| 类型 | B2B 销售线索生成（AI Sales Intelligence） |
| 上线时间 | 2025 年 10 月 |
| 团队融资 | $750K（DSV Fund 领投） |
| 官网 | [subnet71.com](https://www.subnet71.com/) |
| GitHub | [leadpoet/leadpoet](https://github.com/leadpoet/leadpoet) |

## 1.5 前置 Context

### 1.5.1 领域背景：B2B 销售线索市场

- **全球规模**：B2B lead gen / sales intelligence 年市场 $3B+，2030 预计翻倍
- **销售工作流**：ICP 定义 → 找线索 → 验证 → cadence 触达 → 转化。每步都有工具
- **AI 正在吞掉这个赛道**：Clay（$1B 估值）、11x.ai、Unify（AI SDR）、Outreach 都在激烈迭代
- **数据来源战**：LinkedIn/ZoomInfo 有强护城河（合规爬取 + 数据标签） → 去中心化供给是破局点

### 1.5.2 核心概念扫盲

| 概念 | 一句话解释 |
|---|---|
| **ICP (Ideal Customer Profile)** | 理想客户画像——行业/规模/角色/地域 |
| **Lead** | 潜在客户 —— 一条 (person, company, email, signals) |
| **Intent signal** | 购买意图信号（换工作、融资、招聘特定岗位） |
| **Email deliverability** | 邮箱送达率——影响整个 outbound 转化 |
| **Enrichment** | 基于 seed 数据补全其他字段 |
| **GDPR / CCPA** | 数据隐私法规——B2B 数据采集的法律上限 |

## 1.6 中心化竞品 / Alternatives

### 1.6.1 中心化竞品（B2B Sales Intelligence / Lead Gen）

| 玩家 | 定位 | 规模/定价 |
|---|---|---|
| **ZoomInfo** | 头部 B2B 数据库 | 上市 $ZI，~$1.2B ARR |
| **Apollo.io** | 全栈销售平台 | ~$400M ARR (2025)，PE 投资 |
| **Clay** | workflow + AI enrichment | $1B 估值，SDR 圈必用 |
| **LinkedIn Sales Navigator** | LinkedIn 原生 | 垄断专业人脉 |
| **6sense / Demandbase** | Intent data + ABM | 企业级，$100M+ ARR 各一 |
| **Lusha / Cognism / Uplead** | ZoomInfo 替代 | 中小客户 |
| **Crunchbase** | 公司/融资数据 | 订阅 |
| **Bombora** | intent data 专营 | B2B 数据层 |

### 1.6.2 AI-native SDR / 新一代

| 玩家 | 定位 |
|---|---|
| **11x.ai** | AI SDR agent（Alice） | a16z 投资 |
| **Unify** | 全栈 GTM 平台 | 合并 11x 部分功能 |
| **Regie.ai** | AI 内容生成 SDR | |
| **Artisan** | AI SDR agent（Ava） | |
| **Outreach / Salesloft** | sales engagement（老牌） | 企业 |

### 1.6.3 去中心化 Alternatives

| 项目 | vs Leadpoet |
|---|---|
| **Grass Network** | 住宅 IP 爬虫 | 数据源层，可作为补充 |
| **暂无其他"去中心化 B2B lead gen"项目** | Leadpoet 这个 niche 独家 |

### 1.6.4 对比维度

| | Leadpoet | ZoomInfo | Apollo | Clay |
|---|---|---|---|---|
| 数据库规模 | 建设中 (800 万+ 提交) | 1 亿+ 联系人 | 2.75 亿 | 依赖外部 |
| 定价 | 按 ICP 消费 | $15K+/year | $49-99/month | $149-800/month |
| 新鲜度 | 实时爬取 | 24-48h | 实时 | 实时 enrich |
| 数据隐私合规 | ⚠️ 灰色 | ✅ GDPR 框架 | ✅ | ✅ |
| 代币激励 | ✅ α_71 | ❌ | ❌ | ❌ |
| 开源 | ✅ (MIT) | ❌ | ❌ | ❌ |
| 客户主力 | 早期 | 企业 | SMB-mid | SMB-prosumer |

### 1.6.5 为什么有机会 / 可能输

**机会**：
1. **长尾供给压低成本**——ZoomInfo 自建爬虫贵，分散 miner 更便宜
2. **收入绑定 emission 机制独特**——α 与真实销售挂钩，是 dTAO 下最佳设计之一
3. **Nasdaq 背景团队**——工具/金融背景组合罕见
4. **开源 + 生态认同**——crypto-native 公司倾向用 Leadpoet

**可能输**：
1. **GDPR/CCPA 系统性风险**——自动爬个人信息在欧盟灰色地带，一次大罚款毁业务
2. **ZoomInfo/Apollo 客户粘性强**——企业换供应商成本高
3. **数据质量军备竞赛**——miner 持续找验证漏洞
4. **AI SDR 直接打穿**——11x/Artisan 直接卖"结果"（预约的会议），Leadpoet 只卖"线索"上游位
5. **Clay 的 workflow 护城河**——Clay 不仅提供数据，更提供编排能力，粘性极高

## 2. 任务定义

**去中心化的 AI 销售线索生成平台。** 帮 B2B 公司找潜在客户。

```
传统方式:
  销售团队 → 手动 LinkedIn → 冷邮件 → 极低转化

Leadpoet 方式:
  买家输入 ICP (Ideal Customer Profile)
     │
     ▼
  Miners: 爬取 + AI 筛选 → 提交候选线索
     │
     ▼
  Validators: 多阶段质检（邮箱、LinkedIn、公司、意图）
     │
     ▼
  买家收到验证过的高质量线索列表
```

**长期愿景**：从"找线索"演化成**全自动销售引擎**——理想客户的会议自动出现在你日历上。

## 3. 评分机制（三层验证管线）

```
Tier 1: ICP 匹配度
  - 行业匹配 + 职位匹配 + 资历匹配 + 地区匹配

Tier 2: 数据准确性
  - 邮箱可送达性（email validation API）
  - LinkedIn 存在性
  - 公司真实性 + 是否运营中

Tier 3: 意图信号 + 时间衰减
  - 近期购买意图信号
  - 越新分越高，旧信号衰减
```

### 关键设计

**每条线索由 3 个独立 validator 交叉验证** → 防止单 validator 放水。

用 [[05 - Yuma 共识|Yuma]] 语言：通过让 3 个 validator 独立打分 → 提高中位数鲁棒性 → 防止共识被单方操纵。

### 矿工评分

- Reputation Score：**0-48 分**
- **30 epoch 滚动历史**（~36 小时窗口）
- 每天最多 1,000 次提交
- 每天最多 200 次被拒
- 每次评估 **8 秒**时间限制
- 每 100 ICP 成本上限 **$5.00**

### ⭐ 最关键的设计：收入绑定 Emission

> **上线一个月后，只有被客户实际购买的线索才产生奖励。**

这把 Leadpoet 推入"真实收入驱动"阵营。

用 [[07 - 实战#7.1 子网投资分析框架|RRR 指标]]：大多数子网 RRR < 0.01（纯 emission 寄生），Leadpoet **从机制上**逼自己 RRR > 0。

### 额外机制

- **Fulfillment requests**：top 线索赚 0.1% emission × 30 epochs
- **Champion model**：miner 可提交自定义模型竞赛，胜者拿 10% emissions

## 4. 矿工博弈分析

### 矿工作弊方式

1. **伪造邮箱**（真实但不可送达）→ Tier 2 邮箱验证挡住
2. **爬过期数据**（公司已倒闭）→ Tier 2 公司验证挡住
3. **无关联系人**（ICP 不匹配）→ Tier 1 挡住
4. **无意图信号**（真实但无价值）→ Tier 3 扣分

### 反制强度

- Tier 2（数据准确性）**非常客观** → Yuma 能稳定工作
- Tier 1（ICP 匹配）**较主观** → 靠 3 validator 交叉
- Tier 3（意图信号）**最主观** → 最容易被博弈

### 数据军备竞赛

矿工会持续想办法绕过验证（比如伪造 LinkedIn 活跃度信号）→ validator 被迫持续更新检测 → 这是结构性的**猫鼠游戏**。

## 5. 链上数据快照（2026 年 4 月）

| 指标 | 值 |
|------|-----|
| α 价格 | ~0.0068 TAO |
| 市值 | ~34,000 TAO |
| 流动性池深度 | ~6,800 TAO |
| 活跃矿工 | 218-231 |
| 累计线索提交 | **8,343,142** |
| 活跃库存 | 5,818,859（接受率 69.8%） |
| 日产线索 | 25,000+ |
| 年化收入 | **~$1M ARR**（声称） |
| 7 日价格变化 | +31.79% |
| 30 日价格变化 | -19.60% |
| 90 日价格变化 | -29% |
| 开发活跃度 | 8.0/10 |
| Gini 系数 | 0.580（相对分散） |

**交叉验证工具**：
- [taostats.io/subnets/71](https://taostats.io/subnets/71/chart)
- [subnetalpha.ai/subnet/leadpoet](https://subnetalpha.ai/subnet/leadpoet/)
- [backprop.finance/dtao/subnets/71](https://backprop.finance/dtao/subnets/71-leadpoet)

## 6. 团队

| 角色 | 人 | 背景 |
|------|-----|------|
| CEO | Gavin Zaentz | 前 Nasdaq 高级产品经理 |
| CTO | Pranav Ramesh | 前 Nasdaq 量化研究主管、AWS |
| 顾问 | Siam Kidd | DSV Fund |
| 顾问 | Mark Creaser | DSV Fund |

Nasdaq 双人组合 + 金融基金背书 — 在 Bittensor 生态里算**中上水平团队**。

### 机构持仓

**Astrid Intelligence PLC**（伦敦 Aquis 上市，代码 ASTR.AQ）：
- 2025 年 12 月 1 日初始质押 2,000 TAO (≈£400K)
- 近期扩大到 £500K（含 emission 约 2,366 TAO 等值）
- CEO Siam Kidd 本人也是 Leadpoet 顾问 → 利益关联需注意

## 7. 三层估值分析

### Layer 1: 真实收入 ✅

- **$1M ARR**，Bittensor 少数有真实收入的子网
- B2B lead gen 是**已验证的大市场**（全球 SaaS 每年花数十亿在这上）
- **收入绑定 emission** 机制 = 机制性 RRR > 0

### Layer 2: Emission Yield ⚠️

- 市值 34K TAO → 中腰部，emission 份额不大
- 但如果收入增长 → α 涨 → emission 份额自然增加（[[03 - 经济学|dTAO 正反馈]]）

### Layer 3: 叙事 ✅（但弱）

- "AI + 销售"是 2025-2026 热门叙事
- 但叙事不可持续，关键还是 Layer 1

### 决策树判断

| 问题 | 答案 |
|------|------|
| Q1: 真实收入？ | ✅ $1M ARR |
| Q2: α 趋势？ | ⚠️ 7 日涨，30/90 日跌 |
| Q3: Validator 集中度？ | 需查（Gini 0.580 倾向分散） |
| Q4: Miner 趋势？ | ✅ 218-231 活跃，接近满员 |

**综合**：在 90 个子网里属于**中上**。

## 8. 风险

> [!warning] 主要风险

1. **数据隐私合规**
    - 自动爬取个人信息在 **GDPR**、CCPA 下是灰色地带
    - 潜在法律风险可能颠覆整个商业模式

2. **竞争饱和**
    - 已有 Apollo.io、ZoomInfo、Clay、Crunchbase 等巨头
    - 去中心化的边际优势是否够大？

3. **数据质量军备竞赛**
    - 矿工持续找验证漏洞 → validator 被迫持续升级
    - 长期维护成本高

4. **价格波动**
    - 30/90 日 -29%，说明市场还没完全 price in 收入故事
    - 短期有买方压力

5. **利益关联**
    - Astrid Intelligence CEO 同时是顾问 + 大额质押者
    - 需监控是否有披露不充分

## 9. 与模块知识的对照观察

### 评分客观性混合

- 邮箱有效性、LinkedIn 存在性 = **客观** ✅
- ICP 匹配、意图信号 = **主观** ⚠️
- 3 validator 交叉验证 = 缓解 Yuma 中位数"误杀"问题

### dTAO 时代的最佳实践

**"收入绑定 emission"** 是 dTAO 下的最佳子网设计之一。其他 owner 应学习：
- 不只看 validator 打分
- 要把 emission 和**外部现金流**挂钩
- 从机制上保证 α 有基本面

### 69.8% 接受率的含义

- 30% 被拒 → 验证管线确实在干活（非橡皮图章）
- 但 30% 浪费矿工劳动 → 长期需要降低
- 暗示矿工端数据质量还有提升空间

## 10. 关注指标

后续追踪这些关键指标：

- [ ] ARR 是否持续增长到 $5M / $10M？
- [ ] RRR 能否突破 0.1（真实需求子网阈值）？
- [ ] 活跃矿工数能否稳定 >200？
- [ ] α 价格 90 日趋势是否转正？
- [ ] 出现 GDPR 相关诉讼？
- [ ] Champion model 机制是否产生明星矿工？

## 11. 参考资源

**官方**：
- [subnet71.com](https://www.subnet71.com/) — 项目官网
- [GitHub](https://github.com/leadpoet/leadpoet) — 代码库（MIT，1467 commits，35 贡献者）

**链上数据**：
- [taostats.io/subnets/71](https://taostats.io/subnets/71)
- [bittensor.ai/subnets/71](https://bittensor.ai/subnets/71)
- [intotao.app/subnets/71-leadpoet](https://www.intotao.app/subnets/71-leadpoet)
- [subnetalpha.ai/subnet/leadpoet](https://subnetalpha.ai/subnet/leadpoet/)
- [backprop.finance/dtao/subnets/71-leadpoet](https://backprop.finance/dtao/subnets/71-leadpoet)

**外部报道**：
- [Astrid Intelligence 公告 (Yahoo Finance)](https://uk.finance.yahoo.com/news/astrid-intelligence-expands-stake-bittensor-072900367.html)

## 相关笔记

- [[03 - 经济学]] — dTAO 机制
- [[05 - Yuma 共识]] — 评分聚合
- [[06 - 生态案例]] — 子网生态全貌
- [[07 - 实战]] — 三层估值模型

## 返回

→ [[核心逻辑/00 - 索引|子网解剖索引]]
