---
title: SN66 FakeNews
tags: [subnet, sn66, fakenews, misinformation, safety]
netuid: 66
subnet_name: FakeNews
launch: 2025
status: active
category: misinformation-detection
created: 2026-04-17
updated: 2026-04-17
market_cap_rank: 15
---

# SN66 — FakeNews

> **市值 #15**。实时假新闻/错误信息检测。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **66** |
| 名称 | FakeNews |
| 类型 | 错误信息 / 虚假内容检测 |
| 团队 | **Gutenberg Team** |
| α 市值 | **~61,900 TAO (~$15.3M)** |
| α 价格 | ~0.0155 TAO |
| GitHub | [gutenberg-team/fakenews-subnet](https://github.com/gutenberg-team/fakenews-subnet) |

一句话定位：**"去中心化 fact-checking 层"——用 LLM 判断内容真实性**。

## 2. 前置 Context

### 2.1 领域背景

- **虚假信息是全球级危机**：2024 全球选举年 + AI 生成内容爆发，deepfake 视频、AI 文章泛滥
- **平台规模的 fact-checking 不可持续**：Facebook/X/YouTube 雇不起足够的人类 fact-checker
- **NewsGuard/PolitiFact 的限制**：人工为主，延迟大，覆盖窄
- **欧盟 DSA/AI Act**：对大型平台有法定义务核查内容

### 2.2 核心概念扫盲

| 概念 | 一句话解释 | 与 FakeNews 关系 |
|---|---|---|
| **Fact-checking** | 核实陈述是否与客观事实一致 | 核心任务 |
| **Claim extraction** | 从长文本提取可验证的单一陈述 | 预处理步骤 |
| **RAG (Retrieval-Augmented Generation)** | 先检索权威来源，再生成判断 | miner 常用技术栈 |
| **Ground truth source** | 权威数据源（新闻社、官方声明） | 验证的参照 |
| **Adversarial input** | 对抗性样本（故意歪曲） | 评估稳健性 |
| **Precision / Recall / F1** | 分类指标 | Validator 评分 |

### 2.3 Bittensor 机制前置

- "假新闻"判定有**强主观性** → Yuma 中位数可能把少数正确的 validator 过滤掉
- 需要 **ground truth 数据库** → 这个数据库本身可能被操纵
- 法律风险（误判 = 诽谤）→ 无法给 miner/validator 提供合规兜底

## 3. 中心化竞品 / Alternatives

### 3.1 中心化竞品

| 玩家 | 定位 |
|---|---|
| **NewsGuard** | 新闻媒体评级 + API | 平台合作伙伴 |
| **PolitiFact / Snopes** | 人工 fact-check | 老牌但规模有限 |
| **Full Fact (UK)** | AI + 人工混合 | 非营利 |
| **Google Fact Check Tools** | 聚合 fact-check | 检索层 |
| **Meta 第三方 Fact-Checker 网络** | 数十家合作 | 平台内集成 |
| **Hive Moderation** | 企业 AI 内容审核 | B2B 主攻 |
| **Originality.ai / GPTZero** | AI 生成内容检测 | 细分赛道 |

### 3.2 研究/开源

| 项目 | 定位 |
|---|---|
| **ClaimBuster** | 学术 claim extraction |
| **FEVER / MultiFC** | fact-check 基准数据集 |
| **Ground News** | 媒体偏向可视化 |

### 3.3 去中心化 Alternatives

| 项目 | vs FakeNews |
|---|---|
| **Polymarket** | 预测市场也能 implicit fact-check（赌未来事实） |
| **Kleros** | 去中心化仲裁 DAO | 法律争议，非新闻 |
| **暂无直接对标**"去中心化 fact-checking" | FakeNews 是独家 |

### 3.4 对比维度

| | FakeNews | NewsGuard | Hive | PolitiFact |
|---|---|---|---|---|
| 覆盖速度 | 可实时 | 日/周级 | 秒级 | 日/周级 |
| 精度 | 未公开 | 高（人工） | 中高 | 高 |
| 可扩展性 | 高 | 低 | 高 | 低 |
| 法律责任 | ⚠️ 不清 | 清晰（企业） | 清晰 | 清晰 |
| 代币激励 | ✅ | ❌ | ❌ | ❌ |
| 政治中立性 | ⚠️ | ⚠️ | ⚠️ | ⚠️ |

### 3.5 为什么有机会 / 可能输

**机会**：
1. **去中心化避免单一视角**——多 validator 交叉减少机构偏向
2. **代币激励快速扩展**——覆盖传统 fact-checker 够不到的尾部内容
3. **API 化给平台**——Twitter/Reddit 等可接入

**可能输**：
1. **ground truth 本身有争议**——什么叫"假"在政治/宗教/文化议题上不清
2. **法律责任无人承担**——错误标记真新闻为假 → 被起诉谁来赔？
3. **对抗性生成**——deepfake/AI 文章生产者持续进化，检测永远被动
4. **平台更信自家方案**——Meta/X/Google 更愿意内部做或买 Hive

## 4. 任务定义

```
Validators: 发送新闻片段（已知真/假标注 + 新鲜未标注）
       │
       ▼
Miners: LLM 分类器 → 判定 True/False + 置信度 + 推理
       │
       ▼
Validators: 对比 ground truth → accuracy + F1
```

## 5. 评分机制

```
Validator 评分:
1. 从标注数据库采样
2. 混入新鲜未标注内容（multi-validator 先独立判定再取共识）
3. Miner 返回: {label, confidence, reasoning, sources}
4. 评分:
   - Accuracy on labeled
   - F1 score
   - Reasoning quality
   - 推理延迟
```

**评分客观性**：中。标注数据客观但有限；未标注数据靠多 validator 共识。

## 6. 矿工博弈

| 作弊方式 | 反制 |
|----------|------|
| 偏向"全真/全假" | F1 平衡 precision + recall |
| 抄其他 miner 推理 | 时间戳 + 独立推理检查 |
| 过拟合已知数据库 | 持续更新 + 未标注比重 |
| 政治偏向 | 多 validator 交叉 + 多元数据源 |

## 7. 三层估值

### Layer 1: 真实收入 ⚠️
- 社交/新闻平台有需求但付费意愿不明
- AI fact-checking 精度 + 法律责任是大问题

### Layer 2: Emission Yield ✅
### Layer 3: 叙事 ✅
- "AI + 信息安全"，选举年加成

## 8. 风险

1. **Ground truth 争议**——"什么是假"本身政治性
2. **评分主观性**——Yuma 过滤风险
3. **对抗性**——假新闻生产者持续进化
4. **法律风险**——误判 → 诽谤/名誉权诉讼
5. **平台采用困难**——大平台更信自家/Hive

## 9. 核心观察

> [!warning] 最大的死穴：谁定义"真实"
> 这个子网的机制可以很完美，但如果标注数据来源有政治倾向（比如只用 AP/Reuters 视角），整个系统就是"把某种观点代币化"。长期合法性堪忧。

> [!tip] 更好的定位或许是"可信度评分"而非"真/假"
> 不要做二元 True/False 判定（会被起诉），做"可信度分数 + 来源对齐" → 平台自行决定如何处理。

## 10. 参考

- [GitHub: gutenberg-team/fakenews-subnet](https://github.com/gutenberg-team/fakenews-subnet)
- [taostats.io/subnets/66](https://taostats.io/subnets/66)

## 相关

- [[SN34 - BitMind]] — deepfake 图像检测（姊妹领域）

→ [[00 - 索引|子网解剖索引]]
