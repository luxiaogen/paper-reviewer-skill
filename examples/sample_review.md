# 严格审稿人视角：逐问拆解（示例输出）

**论文**: *On the Power of Statistics in Class-Incremental Learning with Pretrained Models*
**发表**: ICML 2026

---

## 1. 真正想解决的问题

> [!IMPORTANT]
> 核心问题不是"如何做更好的增量学习"，而是一个**归因问题（attribution question）**：
>
> **在强预训练模型（PTM）加持下的类增量学习（CIL）方法中，到底是复杂的架构设计在起作用，还是简单的类级特征统计量就够了？**

具体来说，近年来基于 PTM 的 CIL 方法（如 MOS、RAPF、PROOF 等）都不约而同地使用了一个共同模式：**用类均值和协方差建模特征分布 → 采样合成特征 → 进行 replay**。但这些方法同时叠加了大量其他设计（prompt、adapter、attention 融合等），导致人们无法分辨：性能到底来自哪里？

论文试图**剥离干扰因素**，回答：
- 如果只保留"类级统计量 + 高斯采样 replay"，能恢复多少性能？（→ SCLIP）
- 如果连 replay 都去掉，纯靠冻结特征空间中的统计量做推断，又能到什么程度？（→ SViT）

---

## 2. 声称的贡献

| # | 声称的贡献 | 实际内涵 | 含金量 |
|---|-----------|---------|--------|
| 1 | 实证分析类级特征统计量在 PTM-CIL 中的角色 | "功劳归因"论点——很多方法的好成绩应归功于统计量 | ⭐⭐⭐ |
| 2 | 两个最小参考点 SCLIP 和 SViT | SCLIP=高斯采样+线性 adapter；SViT=prototype+GMM 推断 | ⭐⭐ |

> [!NOTE]
> 论文反复强调自己**不是在提新算法**，而是在提供一个 analysis perspective。这个定位既是亮点，也是最大的审稿风险。

---

## 3. 最可能被 Reviewer 攻击的地方

### 🔴 攻击点 1：Novelty 严重不足——这就是 NCM + 高斯采样

**致命程度**: ⭐⭐⭐⭐⭐

- SCLIP 的核心是：冻结 backbone → 估计类均值和协方差 → 高斯采样 → 训练线性层。这在 SLCA (Zhang et al., 2023) 等工作中早已存在。
- SViT 的核心是：NCM + Mahalanobis/GMM 密度估计的加权融合。NCM 是增量学习中最古老的 baseline 之一。
- **最尖锐的质疑**：这篇论文真正"新"的技术内容接近于零。

### 🔴 攻击点 2："分析"的深度不够——停留在现象描述

**致命程度**: ⭐⭐⭐⭐

- 声称是 analysis paper，但全文没有任何理论分析。
- Table 1 的统计诊断只在 2 个数据集的 5 个类上做了，样本量太小。
- 应该讨论 PTM 特征空间的什么几何性质（如 Neural Collapse）导致高斯假设成立。

### 🟡 攻击点 3：实验设置对自己过于友好

**致命程度**: ⭐⭐⭐

- 整篇结论建立在 backbone 冻结的前提下，需 fine-tune 时高斯假设可能失效。
- Base-0 Inc-10 协议偏友好；缺乏更大规模（如 ImageNet-1K 1000 类）验证。

### 🟡 攻击点 4：与 Neural Collapse 文献的脱节

**致命程度**: ⭐⭐

- "强 PTM 特征空间可被简单统计量刻画"与 Neural Collapse 现象高度相关，但论文完全未讨论。

---

## 4. 精读/跳过建议

### ✅ 必须精读

| 部分 | 原因 |
|------|------|
| Section 4.1 (Statistics as Supervision) | 核心实验范式，理解此节等于理解一大类方法的共性本质 |
| Section 4.2 (Limits of Density-Based Inference) | 揭示纯密度推断的失败模式，理解"高斯假设何时靠谱" |
| Figure 1 + Figure 2 + Figure 4 | 三张图浓缩了全文核心 message |

### ⚡ 快速浏览

| 部分 | 原因 |
|------|------|
| Section 4.3 + Algorithm 1 | SViT 技术极简单，理解公式 (6)-(8) 即可 |
| Section 5 实验部分 | 扫一眼数字趋势即可 |

### ⏭️ 可以跳过

| 部分 | 原因 |
|------|------|
| Section 2 (Related Work) | 标准 CIL 综述，无新信息 |
| Section 3 (Preliminaries) | 教科书内容 |
| Appendix C/E/F/G/H/I | 标准补充材料 |

---

## 整体判断

> **一句话**：论文的 message 正确且有价值（"别太自恋你的架构设计了，可能是统计量在干活"），但技术深度不足以支撑 analysis paper 的定位。

**对同方向研究生的启示**：
1. 用 SCLIP/SViT 作为 baseline 验证你的设计是否真正超越了统计量本身。
2. 深挖"什么样的特征空间几何结构使得低阶统计量充分"会比这篇论文的贡献大很多。
