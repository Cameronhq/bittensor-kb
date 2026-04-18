---
title: UID
tags: [concept, identity, subnet]
aliases: [Unique ID, 子网身份]
---

# UID (Unique ID)

注册到子网后获得的编号，从 0 开始递增。

## 基本

- 每子网最多 **256 个 UID 槽位**（默认，可配置）
- 一个 UID 对应一个 hotkey（通过链上映射）
- UID 是**子网级**，不是全局
- 同一 hotkey 可以注册到多个子网 → 在不同子网拿不同 UID

## Metagraph 里的 UID

```python
meta = sub.metagraph(netuid=1)
meta.uids         # [0, 1, 2, ..., 255]
meta.hotkeys[uid] # 对应 hotkey
meta.I[uid]       # 该 UID 的 incentive
meta.S[uid]       # 该 UID 的 stake
```

## 槽位满了怎么办

→ 触发 **Deregistration**：踢掉当前 incentive 最低的 UID（除非在免疫期）。

详见 [[注册经济学]]。

## 踢人博弈

垫底矿工选项：
1. **坐等** → 免疫期后被踢
2. **升级模型** → 推高 incentive，让别人垫底
3. **主动撤出** → Unstake 走人

> **"你不是在对抗算法，你是在对抗永远更卷的人类。"**

## 相关

- [[Metagraph]]
- [[冷热钱包]]
- [[注册经济学]]

## 参考模块

- [[02 - 架构基础]] §2.4
- [[04 - 子网机制]] §4.6
