---
title: SN93 Bitcast
tags: [subnet, sn93, bitcast, content, creator, rewards]
netuid: 93
subnet_name: Bitcast
launch: 2025
status: active
category: content-creator-rewards
created: 2026-04-17
updated: 2026-04-17
market_cap_rank: 20
---

# SN93 — Bitcast

> **市值 #20**。奖励 Bittensor 教育内容创作者——YouTube/X 视频获代币激励。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **93** |
| 名称 | Bitcast |
| 类型 | 内容创作者奖励（Bittensor 教育/推广） |
| 团队 | **Bitcast HQ** |
| α 市值 | **~52,600 TAO (~$13M)** |
| α 价格 | ~0.0167 TAO |
| GitHub | [BitcastHQ/bitcast-subnet](https://github.com/BitcastHQ/bitcast-subnet) |

一句话定位：**"Bittensor 版 Yap-to-Earn"——创作者拍视频讲 Bittensor 拿 α**。

## 2. 前置 Context

### 2.1 领域背景：创作者激励经济

- **Web3 代币激励内容验证成功**：Kaito Yap-to-Earn、Friend.tech、Farcaster Warpcast 均证明——代币可以冷启动内容生态
- **YouTube / TikTok 平台依赖广告**：创作者要几十万粉丝才赚钱，长尾惨
- **Crypto 项目需要布道**：技术复杂 + 受众小 → 需要大量中间层教育内容
- **Bittensor 本身复杂**——dTAO/Yuma/子网生态对新人极劝退 → 需要创作者翻译

### 2.2 核心概念扫盲

| 概念 | 一句话解释 | 与 Bitcast 关系 |
|---|---|---|
| **Yap-to-Earn** | 发推讲项目获代币 | Kaito 已验证模式 |
| **Engagement farming** | 互动农场化（刷赞/评论） | Bitcast 必防的作弊 |
| **Attention economy** | 注意力即价值 | 基础理论 |
| **Creator tier** | 创作者分级 | 评分/奖励设计 |
| **Sybil attack (女巫攻击)** | 一人多号刷数据 | 主要威胁 |

### 2.3 Bittensor 机制前置

- **评分极度主观**——"内容质量"和"教育价值"没有 ground truth
- Yuma 中位数机制在主观评分下可能过滤掉好 miner
- **没有外部收入锚**——纯靠 emission 补贴营销

## 3. 中心化竞品 / Alternatives

### 3.1 中心化竞品（创作者激励平台）

| 玩家 | 机制 |
|---|---|
| **YouTube Partner Program** | 广告分成 | 巨型分发 |
| **TikTok Creativity Program** | 视频播放奖励 | 短视频 |
| **Twitter/X 创作者分成** | 广告分成 + premium | 文字为主 |
| **Substack / Medium** | 订阅 + 打赏 | 长文 |
| **Patreon / Ko-fi** | 粉丝打赏 | 独立创作者 |

### 3.2 Web3 创作者代币化

| 项目 | 机制 |
|---|---|
| **Kaito Yap-to-Earn** | crypto 内容 → KAITO | 已成功商业化 |
| **Farcaster Warpcast** | 链上社交 + tips | 生态内原生 |
| **Friend.tech / fantasy.top** | 社交代币化 | 投机性强 |
| **Lens Protocol** | 去中心化社交图谱 | Web3 社交基础设施 |
| **Mirror.xyz** | 链上写作 + NFT | 长文+ crypto-native |
| **Readon / Lenster** | 阅读/发帖激励 | 小众 |

### 3.3 项目级 KOL/营销工具

| 玩家 | 定位 |
|---|---|
| **Cryptorank / CoinMarketCap launchpad** | 项目曝光 |
| **Galxe / Zealy** | 任务式社区营销 |
| **CookieDAO** | AI 代理人营销 |

### 3.4 对比维度

| | Bitcast | Kaito Yap | Galxe/Zealy | YouTube |
|---|---|---|---|---|
| 目标内容 | 视频/长内容 | 短推/观点 | 社区任务 | 全量视频 |
| 奖励代币 | α_93 (TAO) | KAITO | 项目代币 | USD |
| 覆盖 | 仅 Bittensor | 全 crypto | 项目级 | 全球 |
| 客户 | Bittensor 生态自用 | 项目方付费 | 项目方付费 | 广告主 |
| 防刷 | 未验证 | 有声誉系统 | KYC + 任务 | 平台算法 |

### 3.5 为什么有机会 / 可能输

**机会**：
1. **Bittensor 需要教育**——生态复杂度高，创作者确实有价值
2. **dTAO 下 α 变投机性强**——散户涌入需要内容引导
3. **Yap-to-Earn 范式已验证**——Kaito 做成 $500M，Bitcast 有机会复制

**可能输**：
1. **刷量问题**——观看/互动量可以花钱买，Sybil 难防
2. **自循环性**——奖励"宣传 Bittensor 的内容" = 生态花钱买自己的营销
3. **评分极主观**——Yuma 中位数把真有深度的内容过滤掉，奖励水平化内容
4. **无外部收入**——emission 停了立刻失去所有意义（心法三 fail）
5. **Kaito 竞争**——Kaito 涵盖 Bittensor 话题，为什么创作者不直接去 Kaito？

## 4. 任务定义

```
Miners: 制作 Bittensor 相关视频 → 发布 YouTube/X
       │
       ▼
Validators: 评估:
  - 内容质量（准确性、深度）
  - 影响力（观看/互动率）
  - 原创性
  - 是否 Bittensor 相关
```

**no-code miner setup**——非技术创作者也能参与。

## 5. 评分机制

```
Validator 评分:
1. Miner 提交视频 URL
2. Validator 抓取元数据 (观看、点赞、评论)
3. 内容审核:
   - AI 评估相关性和准确度
   - 查重（防重复提交）
4. 综合分 = content_quality × reach × originality
```

**评分客观性**：低。量化数据易刷，"质量"无 ground truth。

## 6. 矿工博弈

| 作弊方式 | 反制 |
|----------|------|
| 买观看/点赞 | 异常检测（但很难彻底） |
| AI 批量生成内容 | AI 检测（军备竞赛） |
| Sybil 多账号 | KYC？ 暂无强机制 |
| 抄别人视频 | 指纹查重 |

## 7. 三层估值

### Layer 1: 真实收入 ❌
- 内容不直接产生收入
- 间接价值：Bittensor 知名度 → 更多用户 → 生态收益
- **L1 几乎空白**

### Layer 2: Emission Yield ✅
### Layer 3: 叙事 ⚠️
- "创作者经济 + Bittensor 布道"
- 但容易被质疑"补贴营销"

## 8. 风险

1. **刷量问题**——难以彻底解决
2. **内容质量**——AI 评分难判深度/准确性
3. **循环自嗨**——奖励"宣传自己"本质是生态内循环
4. **可持续性**——无外部价值注入，α 长期靠什么支撑？
5. **Yuma 挑战**——主观评分 → 中位数可能过滤优质内容
6. **Kaito 竞争**——KOL 更愿意去流量大的平台

## 9. 核心观察

> [!warning] 心法三测试直接失败
> 用 [[07 - 实战#7.5 大师级心法|心法三]]："emission 停了还有人用吗？" —— 答案明显是"没有"。Bitcast 的存在完全依赖 emission 作为营销预算。

> [!note] 争议性设计
> 支持者："生态推广有价值" / 批评者："拿 emission 补贴营销"。两者都对。关键问题是——Bittensor 生态是否需要"一个补贴创作者的预算项"？如果答案是肯定的，Bitcast 合理；但把它当"子网投资标的"就错位了。

> [!tip] Bitcast 和 Kaito OpenKaito 对比是一面镜子
> 两者都在代币激励创作者，但 Kaito 的主产品有 $500M+ 估值对应 Yap 机制。OpenKaito / Bitcast 则缺少主产品锚——这是 Web3 "内容激励" 项目的普遍困境。

## 10. 参考

- [GitHub: BitcastHQ/bitcast-subnet](https://github.com/BitcastHQ/bitcast-subnet)
- [taostats.io/subnets/93](https://taostats.io/subnets/93)

## 相关

- [[SN5 - OpenKaito]] — Kaito 生态的另一产品（更技术侧）

→ [[00 - 索引|子网解剖索引]]
