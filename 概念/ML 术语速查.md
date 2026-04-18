---
title: ML 术语速查
tags: [concept, ml, glossary, reference]
created: 2026-04-17
updated: 2026-04-17
type: glossary
---

# ML 术语速查

> 学习 Bittensor 子网时反复出现的 AI / ML 术语。按使用频率和类别组织，不追求全，追求**看子网分析时能立刻翻得到**。

---

## 1. 模型能力 / 排名类

| 术语 | 全称 | 中文 | 一句话解释 |
|---|---|---|---|
| **SOTA** | State-of-the-Art | 最强水平 | 某任务目前公开已知最好成绩（时效性强，必须限定范围） |
| **GA** | General Availability | 正式发布 | 产品/模型正式对外开放（区别于 preview / beta） |
| **GPT-X / Claude-X / Llama-X** | - | - | 主流 LLM 系列的版本号（X 越大越新） |
| **Foundation Model** | - | 基础模型 | 预训练好的大模型基座，下游可 fine-tune |
| **Frontier Model** | - | 前沿模型 | 当前最顶级的少数几个大模型（GPT-5/Claude 4.x/Gemini 3 等） |

---

## 2. 训练阶段

| 术语 | 全称 | 中文 | 解释 |
|---|---|---|---|
| **Pre-training** | - | 预训练 | 从零学语言，读 TB 级互联网文本，成本几百万到几亿美金（见 [[SN3 - Templar]]） |
| **SFT** | Supervised Fine-Tuning | 监督微调 | 用人工标注数据教模型做特定任务 |
| **RLHF** | Reinforcement Learning from Human Feedback | 人类反馈强化学习 | 用人类打分训练模型"更符合人类偏好" |
| **DPO** | Direct Preference Optimization | 直接偏好优化 | RLHF 的简化版，不用 reward model |
| **Distillation** | - | 蒸馏 | 用大模型当老师，把知识压缩到小模型里 |
| **Post-training** | - | 后训练 | SFT + RLHF + DPO 等预训练之后的所有阶段的统称 |

---

## 3. 训练技术 / 指标

| 术语 | 中文 | 解释 |
|---|---|---|
| **Gradient** | 梯度 | "每个参数该往哪调才能让 loss 下降"的向量（见 [[SN3 - Templar#2.2]]） |
| **Loss** | 损失 | 模型错得多离谱的分数，越低越好 |
| **Perplexity (PPL)** | 困惑度 | PPL = exp(loss)，模型对文本"有多困惑"（越低越好，见 [[SN9 - IOTA#6.2]]） |
| **Learning Rate (LR)** | 学习率 | 每步参数更新的幅度，调参核心 |
| **Batch Size** | 批次大小 | 每步训练喂给模型多少数据 |
| **Epoch** | 轮次 | 训练数据集完整过一遍叫一个 epoch |
| **FLOPs** | - | 浮点运算次数，衡量算力用量（如 "训练用了 10^24 FLOPs"） |

---

## 4. 模型规模 / 架构

| 术语 | 中文 | 解释 |
|---|---|---|
| **B (Billion parameters)** | 十亿参数 | "70B" = 700 亿参数，模型规模单位 |
| **Context Window** | 上下文窗口 | 模型一次能处理多少 token（如 Claude 4.x 的 200K-1M） |
| **Token** | 词元 | 文本被切分的最小单位（1 token ≈ 0.75 英文词 / 1-2 中文字） |
| **Embedding** | 嵌入 | 文本 / 图像被映射成的向量表示 |
| **Attention** | 注意力 | Transformer 架构的核心机制 |
| **MoE** | 专家混合 | Mixture of Experts——模型分多个"专家"模块，按需激活（DeepSeek-V3、Mixtral） |
| **Dense model** | 稠密模型 | 和 MoE 相反，所有参数都参与每次推理（Llama 系列） |
| **VLM / MLLM** | 视觉/多模态语言模型 | Vision / Multimodal LLM |

---

## 5. 推理 / 部署

| 术语 | 中文 | 解释 |
|---|---|---|
| **Inference** | 推理 | 模型跑出结果的过程（vs 训练） |
| **Quantization** | 量化 | 把 float32 参数压缩到 int8 / int4，牺牲精度换速度和内存 |
| **FP32 / FP16 / BF16 / INT8 / INT4** | - | 不同精度格式，位数越低越省资源 |
| **KV Cache** | - | 推理时缓存注意力键值，加速生成 |
| **TTFT** | - | Time To First Token，第一个 token 多久出来 |
| **TPS** | - | Tokens Per Second，生成速度 |
| **RAG** | 检索增强生成 | Retrieval-Augmented Generation——推理时查外部知识库 |

---

## 6. Benchmark 名字（在 Bittensor 评分中常见）

| Benchmark | 测什么 |
|---|---|
| **MMLU** | 通用知识（57 学科多选题） |
| **HumanEval** | 代码生成 |
| **GSM8K** | 小学数学推理 |
| **MATH** | 高难度数学 |
| **HellaSwag** | 常识推理 |
| **ARC** | 科学推理 |
| **TruthfulQA** | 真实性（避免幻觉） |
| **WikiText / FineWeb / C4** | 预训练语料 / PPL 测试集（见 [[SN9 - IOTA]]） |
| **MMLU-Pro** | MMLU 加难版 |
| **AIME** | 高中数学竞赛（前沿模型测试） |

---

## 7. 硬件 / 算力

| 术语 | 解释 |
|---|---|
| **H100 / H200 / B200** | NVIDIA 数据中心 GPU 系列，越新越强 |
| **A100** | 上一代主力数据中心 GPU，仍广泛使用 |
| **TPU** | Google 自研训练芯片（v5p 为当前主力） |
| **GPU-hour** | 算力计价单位（如 "训练用了 1000 GPU-hour"） |
| **DGX / Colossus / SuperPod** | 专用集群名字（NVIDIA/xAI/NVIDIA） |

---

## 8. 工程 / 框架

| 术语 | 解释 |
|---|---|
| **PyTorch / JAX / TensorFlow** | 主流训练框架 |
| **DeepSpeed / FSDP** | 分布式训练库 |
| **Transformers (HF)** | HuggingFace 的模型加载库，事实标准 |
| **vLLM / TGI** | 主流推理服务框架 |
| **CUDA** | NVIDIA GPU 计算框架 |
| **AllReduce / Ring AllReduce** | 分布式训练的梯度同步算法（见 [[SN3 - Templar#5.1]]） |
| **Gossip protocol** | 去中心化节点间同步机制（病毒式传播） |

---

## 9. Bittensor 特有 / 混用

| 术语 | 解释 |
|---|---|
| **α 代币** | 每个子网的代币（见 [[Alpha 代币]]） |
| **Emission** | Bittensor 每日印的 TAO（见 [[dTAO]]） |
| **Subnet / SN{N}** | 子网，编号 N（如 SN3 Templar） |
| **Validator / Miner** | 验证者 / 矿工角色（见 [[Validator Permit]]） |
| **UID** | Unique ID，miner/validator 在子网里的身份（见 [[UID]]） |
| **Metagraph** | 子网实时状态快照（见 [[Metagraph]]） |

---

## 10. 常见混淆对照

| 容易混 | 区别 |
|---|---|
| **Training vs Inference** | 训练 = 调参数；推理 = 跑结果 |
| **Pre-training vs Fine-tuning** | 预训练 = 从零学语言；微调 = 在已有模型上教任务 |
| **Parameters vs Tokens** | 参数 = 模型内部权重数量；token = 输入输出文本单位 |
| **Dense vs MoE** | Dense 全激活，MoE 按需激活部分"专家" |
| **Open weights vs Open source** | 开放权重 ≠ 开源（Llama 是开放权重但协议非标准开源） |
| **RLHF vs SFT** | RLHF 用人类偏好打分；SFT 用标注数据直接教 |

---

## 相关

- [[SN3 - Templar]] — 预训练 / gradient 最详细的应用案例
- [[SN9 - IOTA]] — PPL / benchmark / 作弊检测最详细应用
- [[dTAO]] — emission 分配机制
- [[TAO]] — Bittensor 基础代币

→ [[00 - 索引]]
