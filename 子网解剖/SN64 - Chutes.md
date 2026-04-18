---
title: SN64 Chutes
tags: [subnet, sn64, chutes, inference, gpu, compute]
netuid: 64
subnet_name: Chutes
launch: 2024
status: active
category: serverless-ai-inference
created: 2026-04-17
updated: 2026-04-17
market_cap_rank: 1
---

# SN64 — Chutes

> **市值 #1**。Bittensor 生态中最接近"真实商业"的子网——有真实付费用户、有 9T+ tokens 处理量，不靠 emission 也能活。

## 1. 基本信息

| 项 | 值 |
|----|-----|
| NetUID | **64** |
| 名称 | Chutes |
| 类型 | Serverless AI 推理 / GPU 计算 |
| 团队 | **Rayon Labs**（同时运营 SN56 Gradients、SN19 Nineteen） |
| 关键人物 | Namoray (Rayon Labs) |
| α 市值 | **~385,600 TAO (~$95M)** |
| α 价格 | ~0.0893 TAO |
| GitHub | [rayonlabs/chutes](https://github.com/rayonlabs/chutes) |
| 官网 | [chutes.ai](https://chutes.ai) |

一句话定位：**"去中心化的 Replicate/Modal"——按 token/秒计费的开放 AI 推理市场**。

## 2. 前置 Context

### 2.1 领域背景：为什么 Serverless AI 推理是个市场？

- **AI 推理成本已超训练**：2025 年 OpenAI 推理支出远超训练。推理是一门"持续烧钱"的生意。
- **Serverless 范式**：用户不想管 GPU 实例（开机、OOM、scaling）。想要 "给我一个 API，我发请求、按 token 付钱"。
- **中心化玩家定价僵硬**：AWS/GCP 的 GPU 实例按小时计费，冷启动慢。Modal/Replicate 封装得更好但仍按中心化成本定价。
- **供给端错配**：全球有大量闲置消费级 GPU（4090/3090）和数据中心二手卡（A100），但没有统一市场把它们变现。
·1
### 2.2 核心概念扫盲

| 概念 | 一句话解释 | 为什么影响 Chutes |
|---|---|---|
| **Serverless / FaaS** | 无需管理服务器，函数按调用计费 | Chutes 抽象层等价于 "GPU 上的 Lambda" |
| **Cold start** | 模型首次加载到 GPU 显存的时间（Llama-70B ~30-90s） | 用户体验杀手——大模型 cold start 可能数十秒 |
| **KV cache** | Transformer 推理的历史 token 缓存 | 决定吞吐量上限；缓存命中率直接影响成本 |
| **vLLM / TGI / SGLang** | 主流推理引擎（PagedAttention、continuous batching） | Miner 用这些，才能把吞吐量推到硬件极限 |
| **Token throughput** | 每秒生成多少 token（TPS） | 定价锚——$/1M tokens 的倒数 |

### 2.3 Bittensor 机制前置

- **Emission → α_64**：市值 #1 的子网拿最大 emission 份额
- **Subnet owner cut**：Rayon 作为子网 owner，吃走一部分 emission（具体 cut 比例见 [[概念/子网 owner|子网经济]]）
- **无特殊 commit-reveal**：任务天然有时序（请求→响应），不需要隐藏提交

### 2.4 常见误区澄清：Chutes 到底是什么？

新人第一次看 Chutes 有三个标准困惑，依次拆解。

#### 误区 1：Chutes = 便宜版 OpenAI API / OpenRouter？

**不是 OpenAI 的替身**。GPT-4o / Claude / Gemini 是**闭源模型**——权重只存在 OpenAI/Anthropic 的服务器上，矿工根本拿不到，也跑不了。Chutes 上**永远不会有 GPT-4 / Claude**。

**是 OpenRouter 的"一部分"**。OpenRouter 本身是个聚合器，同时卖两种货：
- (a) 闭源 API 转发（GPT/Claude/Gemini）
- (b) 开源模型推理（来自 Together/Fireworks/Replicate 等 provider）

**Chutes ≈ 替代 (b)**，不碰 (a)。所以：

> **最准的类比**：**"去中心化的 Together AI / Fireworks / Replicate"**，卖的是"开源模型的推理服务"，不是"闭源模型的折扣渠道"。

事实上 OpenRouter 已经把 Chutes 作为其中一个 provider 接入了——Chutes 是 OpenRouter 上游的供给方之一，而不是竞品。

#### 误区 2：Miner 跑什么 LLM？自己训练的吗？

**全是开源预训练模型，miner 不训练、只托管**。主要来源：

| 来源 | 代表模型 |
|---|---|
| Meta | Llama 3.1 / 3.3 (70B, 405B) |
| DeepSeek | V3, R1（671B MoE，推理王者） |
| Alibaba | Qwen 2.5 / Qwen 3 (中文强) |
| Mistral | Mistral-Large, Mixtral |
| 图像 | Stable Diffusion XL, Flux.1 |
| 音频 | Whisper-large-v3（OpenAI 早期开源） |
| 社区微调 | WizardLM, Midnight-Miqu, Euryale 等 |

**Miner 工作流**：
1. 从 Hugging Face 下载权重
2. 用 **vLLM / SGLang / TGI** 包装成推理服务器
3. 按 Chutes 协议暴露 API endpoint
4. Validator 分配请求 → miner 吃 emission + 用户付费分成

**训练谁做？** 训练是 [[SN56 - Gradients]]（微调）/ [[SN3 - Templar]] / [[SN9 - IOTA]]（预训练）做的——Chutes miner 只是"模型的托管商"，不碰训练。

#### 误区 3：开源模型质量永远不如 GPT/Claude？

**这是 2023 年的认知，2025-2026 不成立了**。但**要对标对档次**——70B 开源打不过 GPT-4o，400B+ 开源才是真对手。

**参数规模速查**（官方不公开，业界泄漏/估算）：

| 模型 | 估算参数 | 档位 |
|---|---|---|
| GPT-4 (原版) | ~1.76T 总 / 220B active (MoE) | 闭源旗舰 |
| GPT-4o | ~200-400B 估 | 闭源旗舰 |
| GPT-4o-mini | ~8-20B 估 | 闭源小模型 |
| Claude 3 Opus | ~1T+ 估 | 闭源旗舰 |
| Claude 3.5 Sonnet | ~400B+ 估 | 闭源主力 |
| **DeepSeek-V3 / R1** | **671B / 37B active (MoE)** | **开源旗舰** |
| **Llama 3.1 405B** | 405B dense | 开源旗舰 dense |
| Llama 3.3 70B | 70B | 开源主力 |
| Qwen 2.5 72B | 72B | 开源主力（中文强） |
| Mistral-Large 2 | 123B | 开源主力 |
| Llama 3.1 8B / Qwen 2.5 7B | 7-8B | 开源轻量 |

**关键**：**70B 不是旗舰档**——大致对标 GPT-4o-mini / Claude Haiku。真正"对打 GPT-4o / Claude Sonnet" 的是 DeepSeek-V3 (671B)、Llama 3.1 405B 这一档。

**任务层面对比**（档位对齐）：

| 任务 | 前沿开源代表 | 相对 GPT-4o / Claude 3.5 Sonnet |
|---|---|---|
| 综合对话 | DeepSeek-V3 (671B) | **持平或略胜** |
| 复杂推理 | DeepSeek-R1 (671B) | 接近 o1 |
| 代码 | Qwen 2.5 Coder 32B | 接近 Sonnet |
| 中文 | Qwen 2.5 72B | **胜 GPT-4o** |
| 多模态视觉 | Llama 3.2 Vision / Qwen-VL | 落后 2-3 个月 |
| 超长上下文 (1M+) | — | Gemini 2.0 仍领先 |
| Agent tool use | — | Claude 3.5 Sonnet 仍领先一档 |

**Chutes 上跑的模型分档**：
- **旗舰档**：DeepSeek-V3 / R1、Llama 3.1 405B（对打 GPT-4o / Claude Sonnet）
- **主力档**：Llama 3.3 70B、Qwen 2.5 72B、Mistral-Large（对打 GPT-4o-mini / Haiku）
- **轻量档**：Llama 3.1 8B、Qwen 2.5 7B（对打 GPT-3.5）

**关键账**：
- Quality：前沿开源 ≈ 前沿闭源 × **0.85–1.0**
- Cost：前沿开源 ≈ 前沿闭源 × **0.05–0.2**（便宜 5-20 倍）
- **Cost / Quality 比：开源碾压**

所以选 Chutes **不是**"忍受差质量换便宜"，而是"90% 质量 + 10% 价格 + 不审查 + 不限流"。对绝大多数商业场景（客服、内容批量生成、数据 ETL、agent 行动层），这笔交易极度划算。

**什么时候必须用 Claude/GPT-4**：
- 法律/医疗写作（审慎性要求高）
- 复杂 agent 多步工具链（Sonnet 目前最强）
- 1M+ token 长文档理解（Gemini 2.0 领先）
- 需要 SOC2 / HIPAA / 企业合规

**什么时候 Chutes 更合适**：
- 大规模批量处理（省钱决定生死）
- NSFW / 未 alignment 内容（闭源直接拒）
- 要 fine-tune / LoRA 自定义（闭源不给改）
- 不想把数据交给 OpenAI / Anthropic
- 加密原生场景（要用 TAO/α 付费）

**一句话总结**：Chutes 卖的不是"ChatGPT 的次品"，是"**另一个维度的产品**"——开源生态的**去中心化托管层**。和 OpenAI 不是直接竞争，是平行市场。

## 3. 中心化竞品 / Alternatives

### 3.1 中心化竞品（真正的对手）

| 玩家 | 定位 | 定价（Llama-3.1-70B 参考） | 规模 |
|---|---|---|---|
| **Together AI** | 开源模型推理平台 | ~$0.88 / 1M tokens | 头部，a16z 投资 |
| **Fireworks AI** | 速度为先的开源模型 API | ~$0.90 / 1M tokens | 低延迟路线 |
| **Replicate** | 模型托管 + API 市场 | ~$0.65 / sec GPU time | 创作者/demo 场景 |
| **Modal** | Python-native serverless GPU | ~$2-4 / GPU hour (A100) | 开发者体验最佳 |
| **RunPod** | GPU 实例 + serverless 两条腿 | ~$0.79 / 1M tokens (serverless) | 性价比路线 |
| **Groq** | 自研 LPU，超低延迟 | ~$0.59 / 1M tokens (70B) | 硬件差异化，非 GPU |
| **AWS Bedrock / GCP Vertex** | 云厂商封装 | 比上面贵 30-60% | 企业合规首选 |

**Chutes 定价**：声称比 AWS/GCP 低 30-60%，vs Together/Fireworks 低 10-40%。

### 3.2 去中心化 Alternatives（非 Bittensor）

| 项目 | 机制 | vs Chutes |
|---|---|---|
| **io.net** | Solana 上的 GPU 聚合网络 | 更偏裸 GPU 租赁（像 SN51 Celium） |
| **Akash Network** | Cosmos 上的通用计算市场 | 通用 container 部署，非 AI 专精 |
| **Render Network** | 渲染为主，扩展到 AI | GPU 供给大但 AI 推理栈不成熟 |
| **Prime Intellect** | 去中心化训练 + 推理市场 | 训练为主 |

### 3.3 对比维度

| | Chutes | Together/Fireworks | Modal | io.net |
|---|---|---|---|---|
| 定价 | 低 | 中 | 高 | 低 |
| 延迟 SLA | 无保证 | p95 契约 | p95 契约 | 无保证 |
| 冷启动 | 不可控 | 秒级 | 秒级 | 不可控 |
| 数据隐私 | 未加密中转 | 合规（SOC2） | 合规 | 未加密 |
| 模型丰富度 | 随矿工部署 | 固定 catalog | 用户自部署 | 用户自部署 |
| 代币激励 | ✅ α_64 | ❌ | ❌ | ✅ IO |
| 企业合规 | ⚠️ 弱 | ✅ | ✅ | ⚠️ |

### 3.4 Chutes 为什么有机会赢？为什么可能输？

**可能赢**：
1. **长尾供给打补贴战**：矿工拿 α emission 补贴硬件成本 → 定价可以低于中心化玩家的边际成本（别人不能赔本卖）
2. **模型长尾**：中心化平台只上热门模型，Chutes 可以跑任何开源模型（冷门 LoRA、小众多模态）
3. **抗审查**：某些场景（NSFW、未 alignment 模型）中心化平台直接拒绝

**可能输**：
1. **企业不敢用**：SOC2/HIPAA/数据驻留要求，去中心化网络拿不到
2. **SLA 无法承诺**：矿工掉线、长尾 GPU 性能抖动 → 无法给 p99 延迟 SLA
3. **Groq/自研硬件降维打击**：如果 LPU 类专用芯片把推理价格干到 $0.3/1M tokens，Chutes 的成本优势消失
4. **Rayon 单点风险**：一家公司运营三个子网（SN64/56/19），单点故障风险

## 4. 任务定义

**Serverless GPU 推理平台**。用户通过 API 调用任意 AI 模型（Llama、Stable Diffusion、Whisper 等），矿工提供 GPU 执行推理，验证者确保质量。

```
用户 → Chutes API（提交推理请求：model + prompt + params）
           │
           ▼
Validators: 路由请求到 miner 池 + 评分
           │
           ▼
Miners: GPU 集群执行推理，返回结果（支持 streaming）
           │
           ▼
用户收到推理结果
```

**真实规模**：处理量 **9.1T+ tokens**，服务 **400K+ 用户**。

**End-to-end 例子**：
```bash
curl https://llm.chutes.ai/v1/chat/completions \
  -H "Authorization: Bearer $CHUTES_API_KEY" \
  -d '{"model":"meta-llama/Meta-Llama-3.1-70B-Instruct",
       "messages":[{"role":"user","content":"Hello"}],
       "stream":true}'
```
—— 接口和 OpenAI 兼容，是迁移阻力最小的设计。

## 4.5 真实客户画像与使用场景

Chutes 的 400K+ 用户不是凭空来的。拆解几类真实在用的人——理解他们为什么选 Chutes 而不是 OpenAI/Together，就理解了这个子网的护城河。

### 类型 A：Roleplay / Character AI 类应用（Chutes 的"护城河基石"）

**场景**：做 AI 角色扮演 app、陪伴聊天、fan fiction 生成——需要**未 alignment 的 base model**（能写成人内容、黑暗题材、无 refusal）。

**为什么来 Chutes**：
- OpenAI / Anthropic 直接拒服务
- Together / Fireworks 的 catalog 是"标准 Instruct 模型"，NSFW 体验不够好
- Chutes 上矿工会部署 `TheBloke/Midnight-Miqu-70B`、`Sao10K/L3-70B-Euryale`、`WizardLM-2-8x22B` 等社区特调模型

**规模**：据社区观察，这类流量可能占 Chutes 总 tokens 的 **30-50%**——是最稳定的现金流来源。代表产品：**Janitor AI、SillyTavern、Character.ai 的离线替代**。

### 类型 B：AI SaaS 创业公司（成本敏感型）

**场景**：做客服 bot / 文档 QA / 内容生成 SaaS，月账单 $5K-50K 量级，对单价极度敏感。

**具体例子**：
- 一家做"AI 法律合同审查"的 YC 创业公司，每天调用 ~500M tokens。Together 报价 $440/天，Chutes ~$270/天——一年省 $60K，够养一个工程师
- 做 SEO 内容批量生成的 agency，Llama-3.3-70B 调用量巨大，OpenAI GPT-4o 根本用不起
- Shopify 插件做"AI 产品描述生成"，每个商家每月几百次调用，薄利高频

**迁移路径**：OpenAI API → 换 base_url + API key → 其他全不动（接口完全兼容）

### 类型 C：加密原生 Agent / dApp

**场景**：2025-2026 大量 Web3 项目做 AI agent（Virtuals、Cookie.fun、ai16z Eliza、Morpheus），需要 LLM 但不想接 OpenAI。

**为什么来 Chutes**：
- **合规/审查风险**：某些 agent 做加密交易建议、memecoin 分析——OpenAI ToS 禁止
- **意识形态对齐**：Web3 项目倾向用 crypto-native 推理层
- **用 TAO/α 结算**：不用信用卡、不用银行账户

**代表用例**：AI KOL agent（自动发推）、链上交易决策 agent、memecoin 叙事追踪 agent、Farcaster 上的 AI bot。

### 类型 D：创作者 / Indie Tools（图像 + 音频）

**场景**：个人开发者做图像生成工具、播客转写工具、视频字幕工具。

**具体例子**：
- **Stable Diffusion XL / Flux.1-dev** 图像生成——Replicate 按秒计费贵，Chutes 便宜 2-3×
- **Whisper-large-v3** 转写——一个做 "YouTube 自动剪辑" 的 indie hacker，每月转写几万分钟音频
- **FLUX LoRA 部署**——用户训练了自己的风格 LoRA，挂 Chutes 出租给粉丝

**特点**：量不大但高频，对冷启动敏感度低（异步任务为主）。

### 类型 E：Bittensor 生态内部 B2B

**场景**：其他子网把 Chutes 当推理后端。

**实际链路**：
- [[SN5 - OpenKaito]] → embedding 服务（用 Chutes 跑 `BAAI/bge-large-en`）
- [[SN66 - FakeNews]] → 分类 LLM 调用
- [[SN34 - BitMind]] → 图像模型推理
- [[SN62 - Ridges AI]] → agent 的 LLM 后端
- [[SN44 - Score Vision]] → CV 模型托管

这是 Rayon 三部曲的**生态锁定效应**——Bittensor 越大，Chutes 内循环流量越大。

### 类型 F：研究者 / 学者（低量但重要）

**场景**：做 LLM 评测、reasoning 研究、小规模实验。

**典型需求**：要跑 Mistral-Large / OLMo-32B / DeepSeek-R1 等 "OpenAI 不托管但学术关注度高" 的模型。Chutes 可能是唯一支持的商用端点。

**价值**：论文里引用 Chutes API = 免费品牌曝光，吸引更多开发者。

### 类型 G：Prosumer（chutes.ai 直接用户）

**场景**：付费个人用户直接在 chutes.ai 网页 UI 和模型对话——类似 OpenRouter 的自用客户端。

**画像**：技术懂一些但不想自己部署，愿意月付 $10-50 换"一站式访问所有开源模型"。OpenRouter 的 Chutes 版本。

### 小结：为什么 400K 用户不会跑

| 用户类型 | 被中心化 lock-in 的程度 | Chutes 的不可替代性 |
|---|---|---|
| Roleplay / NSFW | 0（中心化直接拒） | ✅✅✅ 刚需 |
| 创业公司成本 | 低（换 base_url） | ✅✅ 纯价差 |
| 加密 agent | 中（意识形态） | ✅✅ 立场 |
| 创作者工具 | 低 | ✅ 价格 |
| Bittensor 生态 | 高（生态锁定） | ✅✅✅ 天然 |
| 研究者 | 中（模型支持） | ✅ 长尾 |
| Prosumer | 低 | ⚠️ 易被 OpenRouter 抢 |

真正的**护城河集中在 A（roleplay）+ C（crypto agent）+ E（生态内）三类**——这三类任一中心化竞品都吃不进来。B/D/G 是纯价格战，随时可能被 Together 降价抢走。

## 5. 评分机制

```
Validator 评分逻辑:
1. 接收 API 请求（真实用户请求 + 合成测试挑战）
2. 路由给多个 miner 执行
3. 评分 = f(latency, throughput, correctness, availability)
   - latency: TTFT (time-to-first-token) + total time
   - throughput: tokens/sec
   - correctness: 固定 seed 下对比参考输出
   - availability: uptime，掉线扣分
4. 权重更新频率: 每 Tempo（360 blocks ≈ 72 min）
5. Weight → Bonds → Dividend 标准链路
```

**评分客观性**：中等偏高。延迟/吞吐量是硬指标；correctness 用固定 seed 可复现，但不同 GPU 的浮点误差会引入少量噪声。

## 6. 矿工博弈

| 作弊方式 | 反制 |
|----------|------|
| 代理到 OpenAI API | 延迟检测 + 成本高于 emission（OpenAI 贵于 α 奖励） |
| 返回缓存结果 | 固定 seed 随机化 + 对比 |
| 只跑小模型冒充大模型 | 多模型随机挑战 + 吞吐量实测 |
| 伪造 GPU 规格 | 吞吐量实测 vs 声明比对 |
| 选择性接单（挑简单请求） | 强制随机路由 |

## 7. 链上数据快照（2026-04）

- α 市值：~385,600 TAO (~$95M)
- α 价格：~0.0893 TAO
- 24h 真实 tokens：可查 chutes.ai stats
- Miner 数：数百级
- Subnet owner cut：见 Taostats

## 8. 三层估值

### Layer 1: 真实收入 ✅✅（生态里最强）
- 400K+ 付费/API 用户
- 用户付费收入**直接买入 α_64** → L1 → L3 正反馈循环
- 定价比 AWS/GCP 低 30-60%，比 Together/Fireworks 低 10-40%
- **RRR 显著 > 0.1**——Bittensor 少数"收入自给"子网

### Layer 2: Emission Yield ✅
- 市值 #1 → emission 份额最大（但 APY 相对低，大盘股效应）

### Layer 3: 叙事 ✅
- "去中心化 AI 推理基础设施"= 2025-2026 最强叙事
- 直接对标云巨头

## 9. 风险

1. **Rayon Labs 中心化风险**——SN64 + SN56 + SN19 合计 ~$135M，单团队故障
2. **云厂商/硬件降维**——AWS/Groq/LPU 把推理价格打到谷底
3. **矿工 GPU 质量参差**——消费级 vs 数据中心级体验不一致
4. **API 中转层安全**——用户数据经 validator 中转，存在泄露风险
5. **监管风险**——如果被认定为"托管未审核模型服务"，合规压力大
6. **Covenant 事件余震**——2026-04 TAO 整体下跌影响所有子网估值

## 10. 核心观察

> [!tip] 为什么 Chutes 是 #1
> 它有**无法被 emission 替代的真实需求**。即使明天 emission 停了，400K 用户还是要推理服务。这是 [[07 - 实战#7.5 大师级心法|心法三]]（"emission 停了还有用吗"）的最佳案例。

> [!note] Rayon 三部曲的垂直整合
> Chutes (推理) + Gradients (微调) + Nineteen (低延迟) = 训练到部署的完整 AI infra 栈。是 Bittensor 生态唯一做到垂直整合的团队。

> [!warning] 最大的战略风险不是中心化竞品，是"同质化"
> 如果 Chutes 不能在**模型长尾 + 抗审查 + 代币激励** 这三点上持续差异化，它就只是"便宜一点的 Together AI"。中心化玩家一旦降价或推代币激励计划，护城河就没了。

## 11. 参考

- [GitHub: rayonlabs/chutes](https://github.com/rayonlabs/chutes)
- [chutes.ai](https://chutes.ai)
- [taostats.io/subnets/64](https://taostats.io/subnets/64)

## 相关

- [[SN56 - Gradients]] — Rayon 微调子网
- [[SN19 - Nineteen]] — Rayon 低延迟推理（同族）
- [[SN4 - Targon]] — 竞品（可验证推理层）
- [[SN51 - Celium]] — 裸 GPU 租赁（不同层）

→ [[00 - 索引|子网解剖索引]]
