---
title: 模块 ⑤ Yuma 共识
tags: [bittensor, module, consensus, math, yuma]
module: 5
created: 2026-04-16
---

# 模块 ⑤ Yuma 共识

> Bittensor 的数学皇冠——把主观打分聚合成客观的 emission 分配。命名来自加州沙漠小镇 Yuma。

## 5.1 输入：[[概念/Weight Matrix|Weight Matrix W]]

每 Tempo 结束，每 validator 提交一个权重向量（归一化和为 1）。N 个向量堆叠成 **N×N 矩阵 W**：

```
            miner→  0     1     2     3    ...   N-1
validator ↓       ┌────────────────────────────────┐
     0            │0.00  0.20  0.00  0.50 ... 0.30 │
     1            │0.00  0.15  0.05  0.60 ... 0.20 │
     ...          │ ...                            │
     N-1          │0.00  0.02  0.80  0.00 ... 0.18 │
                  └────────────────────────────────┘

                  W[i,j] = validator i 给 miner j 的打分
                  每行 ∑ = 1
```

**符号约定**：
- `W`：N×N 权重矩阵
- `S`：stake 向量，∑S = 1
- `N`：UID 总数（通常 256）

核心问题：**有 256 份打分，而且有人撒谎、抄作业、合谋。如何聚合出客观 emission 分配？**

Yuma 分五步。

## 5.2 Step 1：Stake 加权 Pre-Rank

$$
R_j = \sum_i S_i \cdot W_{i,j}
$$

**直觉**：miner j 的"预排名"= 所有 validator 的加权打分求和。

- Stake 大的 validator 话语权大
- Stake 0 的 validator 不影响结果（所以 Permit 关键）

**问题**：巨鲸可以一票定乾坤。

## 5.3 Step 2：Consensus C（中位数过滤器）

对每个 miner j，算所有 validator 对它打分的 **stake 加权中位数**：

$$
C_j = \text{weighted\_median}(\{W_{i,j}\}_i, \text{weights}=S)
$$

> [!important] 魔力
> 想操纵中位数，必须控制 **>50% stake**。<50% 的合谋全部被过滤。

**直觉**：
- 90% stake 打 0.3
- 10% 巨鲸打 1.0 作弊
- 中位数 ≈ 0.3，巨鲸异常值被忽略

## 5.4 Step 3：Sigmoid 过滤 + Incentive I

$$
I_j = R_j \cdot \sigma\left(\rho \cdot (C_j - \kappa)\right)
$$

然后归一化 I 和为 1。

- `σ(x) = 1/(1+e^-x)` sigmoid
- `κ` (kappa)：阈值，通常 0.5
- `ρ` (rho)：锐度参数，通常 10+

**直觉**：
- `C_j > κ`（共识认可）→ sigmoid ≈ 1 → `I_j ≈ R_j`
- `C_j < κ`（共识不信）→ sigmoid ≈ 0 → `I_j ≈ 0`（归零）

**I 向量 = miner emission 分配**（决定 41% miner 份额）。

## 5.5 Step 4：Trust T（Validator 诚信评分）

$$
T_i = \frac{\sum_j \min(W_{i,j}, C_j)}{\sum_j W_{i,j}}
$$

**直觉**：你打的分里，有多少是"与共识一致"的？
- 老实跟共识 → T ≈ 1
- 疯狂吹捧某 miner（别人没打）→ 超出部分被砍
- 完全离群 → T ≈ 0

T 不直接决定奖励，但进入下一层 [[概念/Bonds|Bonds]]。

## 5.6 Step 5：[[概念/Bonds|Bonds]]（验证者"股权"）

> Yuma 最精妙的设计。Validator 持有每个 miner 的"债券"，像股票。

### 更新规则（EMA）

$$
B_{i,j}^{(t+1)} = (1 - \alpha) \cdot B_{i,j}^{(t)} + \alpha \cdot W_{i,j}^{(t)}
$$

- `B_{i,j}`：validator i 在 miner j 上的债券
- `α`：更新速率（Yuma 1 固定 ~0.1，Yuma 2 自适应）

**直觉**：
- 持续给某 miner 高分 → 债券积累
- 倒戈 → 债券慢慢转移（需 Tempo 迭代）
- 像长期持股——早发现好矿工的 validator，低价筹码多

### 股息 Dividends

$$
D_i = \sum_j B_{i,j} \cdot I_j
$$

**Validator 的分红 = 对每个 miner 的"持股" × 那个 miner 的"业绩"**。

### 博弈论效果

- **Alice** 长期看好 miner #42，`B_Alice,42 = 0.8`
- **Bob** 跟风后来加入，`B_Bob,42 = 0.2`
- **Carol** 从不打高分，`B_Carol,42 = 0`

#42 爆红时，**Alice 赚最多**。

**激励**：
- 早期发现好 miner（像 VC）
- 惩罚抄作业（晚了）
- 惩罚离群（分红为 0）

> [!tip]
> 这就是为什么 Yuma 被称为**去中心化的 VC 机制**。

## 5.7 [[概念/Liquid Alpha|Liquid Alpha]]：Yuma 2.0 (2024)

Yuma 1 的 `α` 固定（~0.1），问题：
- 新 miner 崛起时 bond 积累太慢
- 老 miner 崩盘时 bond 撤资太慢

**Yuma 2.0 引入 Liquid Alpha**：

$$
\alpha_j^{(t)} = f(\text{consensus\_volatility}_j)
$$

- 共识剧烈波动 → α 调高，更新快
- 共识稳定 → α 调低，奖励长期持有

## 5.8 完整链路图

```
 INPUT
 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  W (权重矩阵)    S (stake 向量)
     │                │
     ▼                ▼
 ①  R_j = Σ S_i · W_ij              [预排名]
     │
     ▼
 ②  C_j = weighted_median(W[:,j], S) [中位数共识]
     │
     ▼
 ③  I_j = R_j · σ(ρ(C_j - κ))       [sigmoid 过滤]
     │                                ──→  41% Miner 奖励
     │
     ├─→ T_i = Σ min(W_ij, C_j) / Σ W_ij  [validator 诚信]
     │
     ▼
 ④  B_{i,j} += α·(W_ij - B_{i,j})   [bond EMA]
     │
     ▼
 ⑤  D_i = Σ B_ij · I_j              [股息分红]
                                      ──→  41% Validator 奖励
```

## 5.9 防住的攻击

| 攻击 | Yuma 哪一步在防 |
|------|------------------|
| Validator 合谋 | Step 2 中位数 (需 >50% stake) |
| 巨鲸单方吹捧 | Step 3 sigmoid (无共识归零) |
| 懒惰抄作业 | Step 6 Bond EMA (抄晚了) |
| 恶意离群 | Step 5 Trust + bond 长期为 0 |

**没防住的**：
- Miner 伪造输出 → 子网 owner 的评分代码责任
- >50% stake 合谋 → Yuma 挡不住

## 5.10 为什么 miner 收益"不稳定"？

- 你的 raw `R_j` 稳定
- 但 `C_j`（共识）会波动
- Sigmoid 的陡坡附近，一点共识变化导致 `I_j` 剧烈变化

> [!tip] 反直觉的矿工最优策略
> 不是"打高分"，是"**稳定地处于共识中上游**"。
> 过于突出反而被 sigmoid 砍，平稳靠前才是最优解。

## 5.11 总结

| 阶段 | 符号 | 作用 | 防的攻击 |
|------|------|------|----------|
| ① 加权求和 | R | 初始排名 | 女巫（需 stake） |
| ② 中位数 | C | 抗 50% 攻击 | 小规模合谋 |
| ③ Sigmoid | I | miner emission | 巨鲸吹捧 |
| ④ Trust | T | validator 诚信 | 离群打分 |
| ⑤ Bonds | B | 长期持仓 | 懒惰抄作业 |
| ⑥ Dividends | D | validator emission | 躺平吃红利 |

> [!quote] Yuma 灵魂
> 不信任个体，信任共识；不奖励当下，奖励先见。

---

## Checkpoint

- [ ] 30% stake 恶意打分 vs 60% stake 合谋，哪一步能挡 / 挡不住？
- [ ] 为什么 miner 最优是"稳定在共识中上游"？
- [ ] **Bond 机制**类比传统金融哪个岗位？
- [ ] 防不住 **miner 伪造输出**的责任在谁？
- [ ] **Liquid Alpha** 比固定 α 好在哪？

## 下一步

→ [[06 - 生态案例]]
