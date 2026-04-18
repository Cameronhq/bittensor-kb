---
title: SN44 Score Vision
tags: [subnet, sn44, score, computer-vision, sports]
netuid: 44
subnet_name: Score Vision
launch: 2024
status: active
category: computer-vision
created: 2026-04-17
updated: 2026-04-17
market_cap_rank: 5
---

# SN44 — Score Vision

> **市值 #5**。计算机视觉子网，旗舰应用：足球赛事的 Game State Recognition (GSR)。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **44** |
| 名称 | Score Vision |
| 类型 | 计算机视觉（体育分析优先） |
| 团队 | **Score Technologies** |
| α 市值 | **~150,200 TAO (~$37M)** |
| α 价格 | ~0.0289 TAO |
| GitHub | [score-technologies/score-vision](https://github.com/score-technologies/score-vision) |

一句话定位：**"去中心化版 Stats Perform / Opta"——用 CV 把体育比赛视频转成结构化数据**。

## 2. 前置 Context

### 2.1 领域背景：体育数据分析市场

- **市场巨大**：全球体育数据分析市场 ~$4-5B/year，2030 预计 $15B+。博彩、媒体、俱乐部分析、教练系统四大买家。
- **传统玩家靠人工**：Opta/Stats Perform 有全球数千人手动标注比赛（球员位置、传球、射门、犯规）。单场比赛人工成本 $500-2000。
- **CV 替代趋势**：2020 后 YOLO / 多目标追踪技术成熟，开始能做实时 GSR。但精度仍未达博彩级要求（需要 99%+ 准确率）。
- **体育联盟开始要 AI**：NBA、FIFA 等联盟推自己的 AI 数据产品，但都是闭源黑箱。

### 2.2 核心概念扫盲

| 概念 | 一句话解释 | 与 Score 关系 |
|---|---|---|
| **Object detection** | 找出图里的物体 + 画 bounding box | 检测球员/球/裁判位置 |
| **Multi-Object Tracking (MOT)** | 跨帧追踪同一个物体（保持 ID） | 跟踪球员整场不弄混身份 |
| **mAP (mean Average Precision)** | 检测任务的标准评估指标 | Validator 评分基础 |
| **MOTA / IDF1** | 追踪任务的指标（ID 切换越少越好） | 衡量球员追踪质量 |
| **Game State Recognition (GSR)** | 完整比赛状态提取：谁持球、谁在哪、事件判定 | Score 的旗舰应用 |
| **Homography** | 从比赛摄像机视角投影到场地俯视图 | 生成 tactical map 的前置步骤 |

### 2.3 Bittensor 机制前置

- CV 任务天然客观（有 ground truth） → Yuma 稳定
- 但 **ground truth 本身要人工标注** → validator 成本高 → 可能限制评分频率
- 视频数据量大 → validator 带宽成为瓶颈

## 3. 中心化竞品 / Alternatives

### 3.1 中心化竞品（体育数据分析）

| 玩家 | 做什么 | 规模 / 定价 |
|---|---|---|
| **Stats Perform** | 全球最大体育数据供应商 | 覆盖 50+ 运动，年收入 $500M+ |
| **Opta Sports** | 足球数据标准（已入 Stats Perform） | 英超/欧冠/世界杯官方数据 |
| **Genius Sports** | 体育数据 + 博彩整合 | Nasdaq 上市，$600M+ 年收入 |
| **Second Spectrum** | NBA/MLS 的 CV 分析（Genius 子公司） | 纯 CV 路线，服务顶级联盟 |
| **Hawk-Eye Innovations** | Sony 旗下，裁判辅助 + 追踪 | 温网/板球/足球 VAR |
| **SportVU / ChyronHego** | NBA/足球 tracking | 联盟直接采购 |
| **Baseball Savant (Statcast)** | MLB 官方 tracking | 棒球 tracking 标杆 |

### 3.2 AI-first 创业公司

| 玩家 | 差异化 |
|---|---|
| **PlayerMaker** | 可穿戴 + CV 结合 |
| **Track160** | 低成本 CV（单相机） |
| **Veo Technologies** | 业余俱乐部 CV 相机 |
| **Trace** | 青少年足球 AI 录像 |

### 3.3 去中心化 Alternatives

**⚠️ 目前 Bittensor 外没有正经的去中心化体育 CV 项目**——Score 在这个 niche 是独家。

### 3.4 对比维度

| | Score Vision | Stats Perform/Opta | Hawk-Eye | Veo |
|---|---|---|---|---|
| 客户 | 未公开 | 联盟/博彩 | 顶级联盟 | 业余俱乐部 |
| 精度 | 未达博彩级 | 博彩级 | 博彩级 | 业余级 |
| 成本 | 未公开 | $$$$ | $$$$$ | $ |
| 数据版权 | ⚠️ 灰色 | ✅ 官方授权 | ✅ | ⚠️ |
| 可定制性 | ✅ (开源) | ❌ | ❌ | ⚠️ |

### 3.5 为什么有机会 / 可能输

**机会**：
1. **长尾市场**——Veo/Trace 证明业余联赛 + 青少年赛有独立需求，不需要博彩级精度
2. **开源可定制**——联盟/媒体可自托管避免数据被第三方持有
3. **CV 算力成本下降**——4090 级消费卡已能跑实时 GSR

**可能输**：
1. **数据版权壁垒**——联盟授权是 Opta 的真正护城河，Score 爬公开比赛就是灰色地带
2. **精度天花板**——达到博彩级需要数百万小时标注数据，分散 miner 做不到
3. **市场碎片化**——每个运动、每个联赛需求不同，难规模化
4. **客户集中**——真正买单的就几个联盟，它们更信任有 SLA 的供应商

## 4. 任务定义

```
输入: 足球比赛视频帧（或流）
       │
       ▼
Miners: CV 模型 → 输出:
  - 球员检测 + 追踪 (bounding box + ID)
  - 球位置
  - 队伍识别
  - 事件检测（射门、传球、犯规、越位）
       │
       ▼
Validators: 对比 ground truth 标注
       │
       ▼
输出: 结构化比赛数据（JSON）→ 供分析/博彩/媒体使用
```

## 5. 评分机制

```
Validator 评分:
1. 发送视频帧 batch 给 miners（含已知 ground truth）
2. Miner 返回: detection + tracking + events
3. 评分:
   - mAP (detection)
   - MOTA/IDF1 (tracking)
   - event classification accuracy
   - latency（实时处理加分）
4. 多 validator 交叉验证
```

**评分客观性**：高。CV 有标准 benchmark 和 ground truth → Yuma 稳定。

## 6. 矿工博弈

| 作弊方式 | 反制 |
|----------|------|
| 返回缓存结果 | 随机视频帧 + 帧级 augmentation |
| 调用外部 CV API | 延迟检测（外部 API 慢） |
| 过拟合已知测试集 | 测试集持续更新 |
| 只在易检测场景下发力 | 随机 + 难样本 mining |

## 7. 三层估值

### Layer 1: 真实收入 ⚠️→✅
- 体育数据分析市场极大
- Score 团队声称在对接体育数据公司
- 但付费客户 / ARR **未公开**——L1 证据不足

### Layer 2: Emission Yield ✅
- 市值 #5，稳定在前 10

### Layer 3: 叙事 ✅
- "AI + 体育" + "CV 去中心化" 双热点
- 世界杯、欧洲杯周期带节奏

## 8. 风险

1. **垂直太窄**——只做足球 GSR，其他运动（篮球、棒球）扩展路径不明
2. **版权/合规**——未授权比赛视频使用可能被联盟起诉
3. **精度硬 gap**——博彩级需要 99%+ accuracy，当前距离远
4. **商业化路径模糊**——客户到底是谁？媒体？博彩？联盟？
5. **Stats Perform 入场时间**——Opta 母公司若降价或 API 化，Score 的价格优势失效

## 9. 核心观察

> [!tip] Score 的最佳出路可能不是"对标 Opta"
> 真正的机会也许在**业余/半职业联赛** + **青少年发展**——Opta 看不上的长尾市场，Veo 已经证明有 10 万+付费俱乐部。Score 若能成为开源的 Veo 替代，代币激励反而能帮助冷启动。

> [!note] CV 子网的通病
> 评分客观 → Yuma 稳 → 吸引 miner → 但商业化依赖下游客户对接。这不是机制问题，是市场问题。

## 10. 参考

- [GitHub: score-technologies/score-vision](https://github.com/score-technologies/score-vision)
- [taostats.io/subnets/44](https://taostats.io/subnets/44)

## 相关

- [[SN34 - BitMind]] — 另一 CV 子网（deepfake 检测）
- [[SN8 - PTN]] — 同"客观评分"典范

→ [[00 - 索引|子网解剖索引]]
