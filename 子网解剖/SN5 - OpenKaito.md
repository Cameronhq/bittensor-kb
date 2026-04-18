---
title: SN5 OpenKaito
tags: [subnet, sn5, openkaito, search, web3, embeddings]
netuid: 5
subnet_name: OpenKaito
launch: 2023
status: active
category: web3-search
created: 2026-04-17
updated: 2026-04-17
market_cap_rank: 12
---

# SN5 — OpenKaito

> **市值 #12**。去中心化 Web3 搜索引擎——爬取 X/Discord/论坛，构建知识索引。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **5** |
| 名称 | OpenKaito |
| 类型 | Web3 搜索 / Embedding 索引 |
| 团队 | **Kaito AI** |
| α 市值 | **~69,300 TAO (~$17.1M)** |
| α 价格 | ~0.0194 TAO |
| GitHub | [OpenKaito/openkaito](https://github.com/OpenKaito/openkaito) |

一句话定位：**"去中心化版 Kaito.ai"——Web3 垂直搜索 + 社交信号挖掘**。

## 2. 前置 Context

### 2.1 领域背景

- **Web3 搜索需求真实存在**：crypto 人要搜治理提案、KOL 观点、项目进展——传统搜索引擎被 SEO 内容污染
- **Kaito AI 已成功**：Kaito 主产品（非 Bittensor 子网）是 crypto 版"Bloomberg Terminal"——**Yap-to-Earn** 机制累计支付数千万美元，估值 $500M+
- **社交信号 = alpha**：早期发现叙事转向的人赚最多钱（memecoin 轮涨、空投农民）
- **Embedding 搜索**：语义搜索取代关键词搜索 → 需要大量 embedding 计算

### 2.2 核心概念扫盲

| 概念 | 一句话解释 | 与 OpenKaito 关系 |
|---|---|---|
| **Embedding** | 文本→高维向量，语义相似的向量接近 | 搜索的数学基础 |
| **Vector DB** | 存向量 + ANN 搜索 | Pinecone/Weaviate/Milvus 等 |
| **Semantic search** | 基于向量相似度的搜索 | vs 关键词倒排索引 |
| **Crawling / Scraping** | 爬取网页/API 数据 | X/Discord/Reddit 数据来源 |
| **Sentiment score** | 文本情绪评分 | Kaito 主产品核心功能 |
| **SEO spam** | 搜索引擎垃圾内容 | 传统搜索败坏的主因 |

### 2.3 Bittensor 机制前置

- 评分"搜索相关性"有主观性 → Yuma 中位数可能剔除好 miner
- 数据源依赖外部 API（X/Discord） → 一旦 API 政策变化影响全子网

## 3. 中心化竞品 / Alternatives

### 3.1 中心化竞品

| 玩家 | 定位 |
|---|---|
| **Kaito AI (旗舰产品)** | Web3 情报终端 + Yap-to-Earn | 已 $500M+ 估值 |
| **Arkham Intelligence** | 链上 + 情报聚合 | 已发币，上市 |
| **Nansen** | 链上数据分析 | 数据标签路线 |
| **DeFiLlama** | DeFi 数据聚合 | 免费开源 |
| **Exa / Tavily** | AI-first 搜索 API | 通用搜索，非 Web3 特化 |
| **Google / Bing** | 通用搜索 | 不特化 Web3 |
| **Perplexity** | AI 搜索 | 通用，但 crypto 覆盖差 |

### 3.2 去中心化 Alternatives

| 项目 | 机制 | vs OpenKaito |
|---|---|---|
| **Presearch** | 去中心化搜索 + 代币激励 | 通用搜索 |
| **Ocean Protocol** | 数据市场 | 数据供给层 |
| **The Graph** | 区块链索引 | 链上数据而非社交 |

### 3.3 对比维度

| | OpenKaito | Kaito 主产品 | Arkham | Nansen |
|---|---|---|---|---|
| 数据源 | 分散 miner 爬 | 集中爬虫 | 集中 | 集中 + 标签 |
| 定价 | α_5 激励 | Yap-to-Earn + 订阅 | 订阅 | 订阅 $150+/月 |
| 付费用户 | 未知 | 大量 | 大量 | 大量 |
| AI 能力 | embedding 搜索 | 全栈 AI 分析 | 标签 + 图 | 标签 + 行为 |
| 社区/品牌 | 小 | 极强 | 强 | 强 |

### 3.4 为什么有机会 / 可能输

**机会**：
1. **Kaito 品牌加持**——母公司是 Web3 搜索龙头，OpenKaito 可以吃生态品牌溢价
2. **代币激励降低爬虫成本**——海量 miner 分担 X/Discord 爬取
3. **Web3 垂直数据**——通用搜索不会做这个

**可能输**：
1. **母公司 Kaito 不依赖 OpenKaito**——主产品有自己的爬虫栈，OpenKaito 更像"副业"
2. **X API 政策不可控**——Elon 随时可能锁死 API，整个子网失去数据源
3. **Arkham/Nansen 已占企业市场**——付费用户去不了 OpenKaito
4. **评分主观性**——"哪个搜索结果更好"有主观成分，Yuma 不稳

## 4. 任务定义

```
Miners: 爬取 + 索引 Web3 数据（X、Discord、论坛、链上）
       │
       ▼
构建: embedding 向量库 + 知识图谱
       │
       ▼
Validators: 发送搜索 query → 评估结果相关性
```

## 5. 评分机制

```
Validator 评分:
1. 发送搜索 query（如 "recent Bittensor governance proposals"）
2. Miner 返回: ranked results (文档 + 摘要 + 相关度)
3. 评分:
   - 相关性 (embedding cosine similarity)
   - 新鲜度 (数据时效)
   - 覆盖率 (能返回多少高质量结果)
   - 去重 (不返回重复内容)
```

**评分客观性**：中。cosine similarity 客观，但"哪个结果更好"有主观判断。

## 6. 矿工博弈

| 作弊方式 | 反制 |
|----------|------|
| 重复爬已有索引 | 去重 + 原创性加权 |
| 返回无关但高相似度文本 | Validator 人工抽查 |
| 爬 SEO spam | 质量过滤 |
| 拉高自己 embedding 匹配度 | 多 validator 交叉 |

## 7. 三层估值

### Layer 1: 真实收入 ⚠️
- Kaito 主产品收入强，但不直接给到 α_5
- OpenKaito 作为数据层的商业化路径未明

### Layer 2: Emission Yield ✅
### Layer 3: 叙事 ⚠️
- "Web3 搜索"比 AI infra 弱

## 8. 风险

1. **数据源单点**——X API 政策变动可能切断数据源
2. **与母公司关系**——Kaito 商业化主要走主产品，OpenKaito 被边缘化可能性
3. **市场窄**——Web3 搜索用户规模比通用搜索小多个量级
4. **评分主观性**——Yuma 过滤掉好 miner 的风险
5. **Arkham/Nansen 已占头部**——企业付费市场分不到

## 9. 核心观察

> [!tip] OpenKaito 的价值取决于母公司战略
> 如果 Kaito AI 决定把主产品**部分功能迁到 OpenKaito** → α_5 立刻有 L1 锚。如果继续走独立，OpenKaito 就是"技术附属品"。关注 Kaito 官方公告里 OpenKaito 的定位变化。

> [!note] Yap-to-Earn 没有迁到 OpenKaito
> Kaito 主产品的核心杀手锏是 Yap-to-Earn（用户发推/原创内容赚代币），这个机制**没有**迁到 OpenKaito。如果迁过来，OpenKaito 估值会被重估。

## 10. 参考

- [GitHub: OpenKaito/openkaito](https://github.com/OpenKaito/openkaito)
- [taostats.io/subnets/5](https://taostats.io/subnets/5)
- [kaito.ai](https://kaito.ai) — 母公司主产品

## 相关

- [[SN24 - OMEGA Labs]] — 另一数据采集子网

→ [[00 - 索引|子网解剖索引]]
