---
title: SN62 Ridges AI
tags: [subnet, sn62, ridges, software-engineering, agents]
netuid: 62
subnet_name: Ridges AI
launch: 2025
status: active
category: ai-software-engineering
created: 2026-04-17
updated: 2026-04-17
market_cap_rank: 7
---

# SN62 — Ridges AI

> **市值 #7**。AI 软件工程 agent 的竞技场——解决真实 GitHub issue，对标 Devin/Cursor/Claude Code。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **62** |
| 名称 | Ridges AI |
| 类型 | 自主 AI 软件工程 agent |
| 团队 | **Ridges AI** |
| α 市值 | **~118,900 TAO (~$29.3M)** |
| α 价格 | ~0.0267 TAO |
| GitHub | [ridgesai/ridges](https://github.com/ridgesai/ridges) |

一句话定位：**"去中心化的 Devin benchmark + 市场"——矿工提交 agent，在真实 repo 上解 issue**。

## 2. 前置 Context

### 2.1 领域背景：AI 软件工程的 2024-2026

- **SWE-bench 革命**：2023 年底 Princeton 发布 SWE-bench，把 AI agent 能力锚定到 "真实 GitHub repo 上解 issue"。彻底改变评估范式。
- **Agent 范式爆炸**：2024 Devin 发布（Cognition, $2B 估值）；Claude Code、Cursor Composer、Aider、OpenHands、SWE-agent 陆续出现。
- **SOTA 进展快**：SWE-bench Verified 分数从 2024 初 2% → 2025 底 80%+，2026 Q1 已接近饱和。
- **商业化强劲**：Cursor ARR $500M+（2025 底），Cognition 多轮融资，Replit Agent 走向 prosumer。

### 2.2 核心概念扫盲

| 概念 | 一句话解释 | 与 Ridges 关系 |
|---|---|---|
| **SWE-bench / SWE-bench Verified** | "真实 repo + 真实 issue + 真实 test" 的 benchmark | Ridges 评分基础（类似变体） |
| **Agent loop** | agent 多步: 读代码 → 思考 → 修改 → 测试 → 重复 | Miner 的 agent 实现 |
| **Tool use** | agent 调用工具（shell/编辑/搜索） | agent 能力核心 |
| **Sandbox** | 隔离环境跑 agent 生成的代码 | Validator 安全地评估 agent |
| **Scaffold** | agent 的框架（Aider/OpenHands/SWE-agent 等） | miner 在 scaffold 里塞 LLM |
| **Pass@k** | k 次尝试里至少一次通过的概率 | 评估指标 |

### 2.3 Bittensor 机制前置

- 评分开销极大（每次要 clone repo + 跑测试） → validator 硬件要求高
- issue 库需要持续更新 → 防止过拟合到已公开答案
- 与 [[SN120 - Affine]] 互补（Affine 训 RL agent，Ridges 评估 agent 应用能力）

### 2.4 专题：SWE-bench 深入解析

Ridges 的评分哲学直接来源于 SWE-bench。理解 SWE-bench = 理解 Ridges 在做什么、为什么重要。

#### 是什么

2023-10 由 **Princeton NLP**（Carlos Jimenez 等）发布。核心创新：**不再用 LeetCode 风格孤立函数题，而是"真实 GitHub repo 上的真实 issue"**。

**构造方式**（巧妙设计）：
1. 从 12 个高星 Python 项目（django、sympy、scikit-learn、matplotlib、requests、pytest、flask、pylint、astropy、seaborn、sphinx、xarray）抓取历史 issue
2. 每条 issue 关联一个**已合并的修复 PR**（gold patch）
3. 把 repo 快照还原到 "issue 打开但 PR 未合并" 的那个 commit
4. 抽出 PR 中的测试文件，分两类：
   - **fail_to_pass 测试**：修复前失败、修复后通过（核心验证）
   - **pass_to_pass 测试**：修复前后都通过（回归检查）
5. 得到 **2,294 个 task instance**

**一道题的定义**：给 agent 看 issue 文字 + 整个 repo → agent 产出 patch → 自动应用 → 跑两组测试 → 全过 = 得分。

#### 三个关键变体

| 变体 | 数量 | 用途 |
|---|---|---|
| SWE-bench (Full) | 2,294 | 原始完整集 |
| SWE-bench Lite | 300 | 官方筛子，快速 eval |
| **SWE-bench Verified** | **500** | **OpenAI 2024-08 人工校验过**——现在所有人引用的标准 |
| SWE-bench Multimodal | — | 加前端图片 issue |
| SWE-bench Multilingual | — | 扩展非 Python |

**为什么需要 Verified**：原始集里部分 issue 的测试"欠规范"（测试比 issue 描述更严格），本质正确的 patch 也会 fail。OpenAI 人工审 → 挑出 500 条"test 能真实反映 issue"的题 → 成为新 SOTA 标准。

#### 历史进展（SWE-bench Verified）

| 时间 | 最强 agent | 分数 |
|---|---|---|
| 2024-01 | Claude 2 纯 LLM | ~2% |
| 2024-05 | SWE-agent (GPT-4 + scaffold) | ~12% |
| 2024-08 | SWE-agent + Claude 3.5 Sonnet | ~33% |
| 2024-10 | Cognition Devin | 宣称 ~49% |
| 2025-07 | Claude 3.7 Sonnet + agent | ~70% |
| 2025-12 | Claude 4 Opus / GPT-5 agent | ~85-90% |
| 2026-Q1 | 接近饱和 | 90%+ |

**两年从 2% → 90%+**——AI 历史上罕见的陡峭曲线。这条线本身就是"LLM agent 能力爆发"的最硬数据。

#### 为什么 SWE-bench 是革命性的

对比前代编程 benchmark：

| Benchmark | 任务形态 | 测什么 |
|---|---|---|
| HumanEval (2021) | 单函数 LeetCode 题 | 基础代码生成 |
| MBPP | 小 Python 题 | 同上 |
| APPS | 算法竞赛题 | 算法能力 |
| **SWE-bench** | **真实 repo + 真实 issue + 真实 test** | **真实 SWE 能力** |

SWE-bench 测的是**复合能力栈**：
1. **长上下文理解**（repo 几万行，找到相关 5%）
2. **工具使用**（grep、read、edit、run tests）
3. **多步推理**（定位 → 理解 → 修改 → 验证）
4. **代码生成**（语法 + 语义都对的 patch）
5. **debug 能力**（测试失败时要能诊断）

之前没有 benchmark 把这五件事一起测。Copilot 在 HumanEval 上早就 90%+，但那时你不会用它写真实代码。SWE-bench 让"AI 能不能当软件工程师"**有了可量化答案**。

#### 评估流程（实际怎么跑）

```
1. pip install swebench
2. 从 HF 下载 task dataset
3. 对每个 instance:
   a. clone repo 到指定 commit
   b. 起 Docker 容器
   c. agent 跑（时限 5-30 min）
   d. agent 输出 patch
   e. apply patch
   f. 运行 fail_to_pass + pass_to_pass 测试
   g. 记录是否全通过
4. 聚合: resolved_rate = 全过的 instance / 总数
```

**成本**：跑一次 Verified (500 题) 完整评估，LLM 调用约 **$100-2000**（取决于 scaffold 和 LLM）。

#### 局限（批评声）

1. **只有 Python**（原始版本）
2. **训练集污染**：12 个 repo 历史在 LLM 训练语料里 → 模型可能"记得"答案
3. **测试导向**：只要 patch 让测试通过就算赢，代码设计糟糕也行
4. **不测软能力**：UX、沟通、设计测不到
5. **issue 分布有偏**：大项目 issue 通常比实际工作更"干净"

所以 Claude 4 Opus 90% ≠ 能完全取代工程师——只是"在 SWE-bench 测的那类任务上，接近人类中位数"。

#### Ridges 与 SWE-bench 的关系

Ridges 的评分框架 ≈ **"去中心化持续更新的 SWE-bench"**。三个关键差异：

| 维度 | SWE-bench (学术) | Ridges |
|---|---|---|
| 题库更新 | 静态 dataset | 持续新抓取 issue（防污染） |
| 评估主体 | 研究者自测自报 | 链上 validator 公共评估 |
| 激励 | 学术声誉 | α_62 emission |
| 作弊防御 | 信任发布方 | held-out 私有题 + 链上证据 |

Ridges 的**真正差异化机会**不是"解题分数超过 Cursor/Devin"（开源 LLM 短期内追不上），而是**成为中立、持续更新、抗污染的第三方 agent benchmark**——就像 MLPerf 之于 AI 硬件。

Cursor / Devin / Claude Code **自测自报**的分数永远被质疑；如果 Ridges 作为第三方能跑他们的 agent 并公布 → 生态价值立刻成立。

**潜在商业化路径**：
1. agent 打分即服务（企业买 Ridges 评估自家 agent）
2. 企业私有 repo benchmark（买定制 held-out 集）
3. AI 招聘能力认证（"此 agent 在 Ridges 上 X 分"作为背书）

但这条路径**尚未兑现**——Ridges 目前仍主要靠 emission 驱动，L1 收入未建立。

## 3. 中心化竞品 / Alternatives

### 3.1 中心化竞品（AI 软件工程产品）

| 产品 | 定位 | 商业规模 |
|---|---|---|
| **Cursor (Composer/Agent)** | IDE-first AI 编程 | ~$500M ARR (2025) |
| **GitHub Copilot** | 代码补全 + chat + agent | 2000万 paid user (Q4 2025) |
| **Claude Code** | CLI agent (Anthropic) | 快速增长 |
| **Cognition Devin** | 自主 agent，远程 session | B 轮估值 $4B |
| **Replit Agent** | 浏览器内全栈 agent | ~$100M ARR |
| **Windsurf / Codeium** | IDE + agent | 被收购 |
| **Aider** | 开源 CLI agent | OSS |
| **OpenHands (ex-OpenDevin)** | 开源 agent 框架 | OSS, academic |
| **SWE-agent** | Princeton 开源（SWE-bench 同作者） | OSS |

### 3.2 去中心化 Alternatives

| 项目 | 定位 | vs Ridges |
|---|---|---|
| **SN120 Affine** (Bittensor 内) | RL 训练 code agent | 训练层，Ridges 是应用/评估层 |
| **Morpheus** (Ethereum) | 去中心化 AI agent 市场 | 通用 agent，非 code 专精 |
| **暂无**其他直接对手 | — | — |

### 3.3 对比维度

| | Ridges | Cursor | Devin | Aider/OpenHands |
|---|---|---|---|---|
| 交付形态 | agent 权重/代码 | IDE 产品 | 托管 agent | CLI/框架 |
| 最终用户 | 开发者/企业 | 个人开发者 | 企业 | 开发者 |
| SWE-bench 分数 | 未公开 SOTA | ~70%+ | ~90%+ | ~65-70% |
| 付费模式 | α + 未来订阅 | $20/月 | $500/月 | 免费+LLM成本 |
| 开源 | ✅ | ❌ | ❌ | ✅ |
| 迭代速度 | 矿工持续 | 公司节奏 | 公司节奏 | 社区 |

### 3.4 为什么有机会 / 可能输

**机会**：
1. **开源 + 代币激励** → 持续有 miner 提交新 scaffold，集体智慧迭代快
2. **Bittensor 生态整合**——可以集成 SN64 Chutes 做推理后端、SN120 Affine 训 RL 能力
3. **benchmark 中立性**——比起 Cursor/Devin 自报分数，Ridges 的 benchmark 对所有 agent 公开评估，**可能成为行业标准之一**

**可能输**：
1. **SOTA gap**——Claude 4.7 Opus + Devin scaffold 已达 ~90% SWE-bench Verified，Ridges 矿工用开源 LLM 很难追上
2. **产品化差距**——benchmark 分数高 ≠ 好用。Cursor 成功靠的是 UX 而不是分数
3. **商业化路径不清**——即使 Ridges agent 比 Cursor 强，怎么卖？
4. **评分开销限制规模**——每次评估都要 clone + test，validator 成本 vs emission 平衡不易

## 4. 任务定义

```
Validator: 从 GitHub issue 库采样任务
       │
       ▼
Miner agent: 分析 issue → 读代码 → 生成 patch
       │
       ▼
Validator 验证 patch:
  - 单元测试通过？
  - 代码风格合规？
  - issue 被实际解决？
       │
       ▼
评分 = 解决率 × 代码质量
```

**End-to-end 例子**：
- Issue: `requests` 库的 `timeout=(connect, read)` 在重试时不被保留
- Miner agent: 定位 `adapters.py:Request.send` → 生成 patch → 跑 requests test suite → 提交
- Validator: 在沙盒 clone repo → 应用 patch → 跑测试 → 记录通过率

## 5. 评分机制

```
Validator 评分:
1. 从公开 GitHub repo issue 采样（SWE-bench 风格 + 私有保留集）
2. 给 miner agent 沙盒环境（有网络/无网络可配）
3. Agent 有 N 分钟完成:
   - 阅读 repo 代码
   - 理解 issue
   - 生成 patch
4. 评分:
   - 测试通过率（主要）
   - 代码 diff 质量 (linter/规范)
   - 时间效率
5. 跨多 issue 取统计均值
```

**评分客观性**：高（测试通过是二元事实）。代码质量部分主观，靠 linter 降低。

## 6. 矿工博弈

| 作弊方式 | 反制 |
|----------|------|
| 硬编码已知 issue 答案 | issue 库持续更新 + 私有保留集 |
| 复制粘贴 StackOverflow | 测试验证 patch 正确性 |
| agent 返回空 patch | 零分淘汰 |
| 调用外部商业 API (Claude/GPT-4) | 沙盒限制网络 / 成本 vs reward 不划算 |
| 用 leaked test cases 反推 | 使用 held-out 测试 |

## 7. 三层估值

### Layer 1: 真实收入 ⚠️→✅（有潜力，尚未兑现）
- 尚在 emission 驱动阶段
- 商业化路径：agent API 订阅、企业 SaaS、托管 agent 服务
- 目前 ARR 未公开

### Layer 2: Emission Yield ✅
- 市值 #7

### Layer 3: 叙事 ✅✅
- 直接对标 Devin/GitHub Copilot/Cursor/Claude Code → 叙事极强
- SWE-bench 是 AI 领域 2024-2026 最受关注的 benchmark 之一

## 8. 风险

1. **SWE-bench 局限**——测试覆盖不代表真实生产场景
2. **商用产品降维打击**——Devin/Cursor/Claude Code 已有 $100M+ ARR
3. **Agent 安全**——沙盒逃逸风险（agent 在受限环境跑代码）
4. **评分开销**——每次评估完整 repo clone + test → validator 硬件成本高
5. **模型依赖**——miner 本质上是"scaffold + 后端 LLM"，真正能力瓶颈是 LLM，miner 的贡献有限

## 9. 核心观察

> [!tip] Ridges 的真正价值可能不是"产品"，是"benchmark"
> 如果 Ridges 的评估标准成为行业公认的 "去中心化版 SWE-bench"，即使没有自己的 agent 产品，作为 benchmark 提供方本身就有巨大价值（像 MLPerf 之于硬件）。α_62 可以被重新理解为 "参与这个 benchmark 的 stake"。

> [!note] 和 SN120 Affine 可以整合
> Affine 训 RL agent → 输出模型 → Ridges 作为评估环境 → 优秀 agent 被 Chutes 部署。这是 Bittensor 生态内部最自然的垂直整合路径。

## 10. 参考

- [GitHub: ridgesai/ridges](https://github.com/ridgesai/ridges)
- [taostats.io/subnets/62](https://taostats.io/subnets/62)
- [SWE-bench](https://swebench.com)

## 相关

- [[SN120 - Affine]] — RL 训练层（同生态协同）
- [[SN64 - Chutes]] — agent 部署层

→ [[00 - 索引|子网解剖索引]]
