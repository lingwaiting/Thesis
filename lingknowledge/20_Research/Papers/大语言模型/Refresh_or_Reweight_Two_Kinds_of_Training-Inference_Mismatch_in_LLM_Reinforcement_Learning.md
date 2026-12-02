---
title: "Refresh or Reweight? Two Kinds of Training-Inference Mismatch in LLM Reinforcement Learning"
tags:
  - 强化学习
  - LLM
  - RLHF
  - off-policy
  - 重要性采样
  - 量化
  - GRPO
  - 训练推理不一致
created: 2026-12-02
arxiv_id: 2612.02058
source: "https://arxiv.org/abs/2612.02058"
---

# Refresh or Reweight? Two Kinds of Training-Inference Mismatch in LLM Reinforcement Learning

> **论文信息**
> - **作者**：Runguo Li（伊利诺伊大学厄巴纳-香槟分校）、Dezhen Lu（图宾根大学）、Lingxiang Gao（中南林业科技大学）
> - **投稿**：ICML 2026（preprint）
> - **方法名**：**GRACE**（**G**ated **R**efresh **A**nd **C**entered **E**stimation，门控刷新 + 中心化估计）
> - **arXiv**：2612.02058

---

## 研究问题

大规模语言模型的强化学习（RL）中，**生成 rollout 的"采样器"（sampler）和接收梯度更新的"训练器"（trainer）运行在两套不同的系统上**：

- rollout 来自**推理引擎（inference engine）**，它服务的权重往往比训练器**落后几个更新步**（异步流水线），且使用 **FP8 / 4-bit 等低精度**权重和 KV cache；
- 而训练器持有最新、全精度的权重。

因此采样策略 $q$ 和训练策略 $p=\pi_{\theta_t}$ **不是同一个策略**，每一步更新本质上都是 **off-policy** 的。这个训练—推理不一致（training-inference mismatch）可以拆成两个来源：

$$
q = \mathcal{E}(\theta_{t-k})
$$

其中 $k$ 是距离上次 **refresh**（把训练器权重拷贝给引擎）的步数。

论文的核心问题是：**现有的一系列修正方法各自只修复一种失效、却暴露另一种失效**，从业者面对一堆"偏方"却没有一条选择规则。具体来说：

| 现有方法 | 修复的失效 | 暴露的新失效 |
|---|---|---|
| 朴素策略梯度（PG） | —— | 偏差项与梯度范数互相放大，最终**崩溃** |
| 截断重要性采样（TIS） | 防止崩溃 | 在量化采样器下**学习变慢** |
| 分数中心化（SC） | 早期学得最快 | 后期**过度锐化**策略直至发散爆炸 |
| 向采样器加 KL 惩罚（RSC+TIS） | 限制漂移 | 把训练器**锚定**在采样器的误差上（退化副本） |
| 滞后比信任域（DLC） | 处理 lag | 需要**第二次前向 + 存旧策略**，成本高 |

---

## 方法概述

论文的核心洞察是：**上述所有失效，都是同一个估计器偏差分解式中"未被控制的那一项"**。作者给出三大理论结果，再据此组装出 GRACE：

### 1. 统一的偏差分解（Theorem 1）

对 token 级 off-policy 估计器族：

$$
\hat g_{f,c} = (A-b)\big[f(w_y)s_y - c\,\mathbb{E}_{v\sim q}[f(w_v)s_v]\big]
$$

（$f$ 为权重函数、$b$ 为 baseline、$c\in\{0,1\}$ 为中心化开关），其单前缀偏差可分解为：

- **I：漂移项（drift）** $(1-c)(\mu-b)\,\mathbb{E}_q[f(w)s]$ —— baseline 不匹配造成的偏差，**中心化（$c=1$）可对任意 baseline 消除**；
- **II：截断缺口（truncation gap）** $\mathbb{E}_q[(f(w)-w)\delta s]$ —— 有界权重相对精确重要性权重的让步；
- **III：支持集缺口（support gap）** —— 采样器从不采样的 token 质量；
- 整个响应上再加 **IV：前缀分布漂移** 与 **V：续写价值漂移**，均以 $O(T^2\varepsilon)$ 为界。

> 朴素 PG 留下 I、II、III；TIS 留下 I；SC 留下 II、III；RSC+TIS 留下引擎项；DLC 留下 II、III……每种方法的失效，正是它没控制的那个项。

### 2. 不可约的偏差下界：leak（Theorem 2）

定义 **leak（泄漏质量）** 为训练器在权重上限 $C$ 之上的概率质量：

$$
\Lmass_C = \sum_v (p_v - C q_v)_+
$$

定理证明：**任何有界重要性权重（$\le C$）的中心化估计器，其最坏情况偏差都至少是 leak**，而截断 $f=\min(w,C)$ 恰好达到这个下界。也就是说：**leak 是截断必须付出的精确代价，且这个量在每一步都"免费"可算**——因为引擎本来就返回 top-$K$ 的 log-probabilities，训练器同一前向又给出全部 logits。

### 3. leak 的拆分：两种不一致在线可分离（Lemma 3）

$$
\Lmass_C(p,q) \le \underbrace{\mathrm{TV}(p,p_{\text{old}})}_{\text{lag 部分}} + \underbrace{\Lmass_C(p_{\text{old}},\mathcal{E}(p_{\text{old}}))}_{\text{引擎部分}}
$$

- **refresh 之后**，lag 项归零，此时测到的 leak 就是**引擎差异**（低精度、不同 kernel），它**幸存于任何 refresh**；
- **两次 refresh 之间 leak 的增长**，被 lag（$\mathrm{TV}(p,p_{\text{old}})$）所界定。

于是"该刷新还是该重新加权？"这个问题有了一个**零成本可算的答案**：leak 的**增长**由 lag 驱动 → 应触发 refresh；leak 在 refresh 处的**值**是引擎差异的下界 → 决定何时从中心化切换到截断。

### 4. 熵偏差：中心化锐化、截断平坦化（Proposition 4）

- 中心化（SC）在训练器价值超过采样器（$\mu_p>\mu$）时会**一阶锐化**策略，一旦策略开始集中，SC 锐化得比 on-policy 还快，随后发散；
- 截断（TIS）精确抵消这一项，只留下 leak 集上的**平坦化**偏差（有界于 $D\cdot\Lmass_C$）。

两者都以精度为代价：锐化反馈进 mismatch（越锐化的训练器离平坦采样器越远），平坦化则拖慢学习。

---

## 方法架构

GRACE 给每一项偏差各配一个工具，且所有信号都来自**计算梯度的同一次前向**，无需额外前向、无需存旧策略：

- **每个更新都中心化**（$c=1$）→ 消除漂移项；
- **当 lag 部分的 leak 超过预算时刷新**（refresh trigger）；
- **当引擎差异增长到一定程度后开启截断**（truncation gate）。

![[2612.02058_fig1_architecture.png|600]]

> 图 1(a)：两种不一致、两种工具。Trainer（$p=\pi_{\theta_t}$）与 Inference engine（$q=\mathcal{E}(\theta_{t-k})$）之间：**lag**（引擎持有旧权重）由 **refresh** 消除；**engine discrepancy**（低精度、其他 kernel）幸存于每次 refresh，只能靠 **reweight（中心化 + 截断）** 处理。

算法（一个训练步）如下：

1. 若上一步请求了 refresh，则把 $\theta$ 拷贝给引擎，$t_0\gets t$；
2. 从 $q$ 采样一个 batch，含 top-$K$ log-probs；
3. 由训练器前向计算 $w$、leak 估计 $\hat\Lmass_t$、散度 $\hat\kappa_t=\mathrm{KL}(q\|p)$；
4. 若门已开则 $f\gets\min(w,C)$，否则 $f\gets 1$；
5. 用中心化估计器更新 $\theta$（$c=1$）；
6. 若 $t=t_0$：记录 $\hat\Lmass_{t_0}$，若 $\hat\kappa_t>\kappa_0$ 则标记"存在引擎差异"；
7. 更新 $\bar\kappa$ 的指数滑动平均；若"引擎差异已见"且 $\bar\kappa>r\,\bar\kappa_{\text{first}}$ 则开门；
8. 若 $\hat\Lmass_t-\hat\Lmass_{t_0}>\tau$ 则请求刷新。

**门控的两个条件缺一不可**：先用"refresh 步的散度"判断是否存在引擎差异（纯 lag 下它不增长，门保持关闭、全靠 refresh），再用"全步平均散度"判断是否已增长到该切换（过早开门会退化成 SC+TIS 且变慢）。

---

## 关键创新

1. **一套分解解释所有已知失效**：把 token 级 off-policy 估计器（从朴素 PG 到 lag 比信任域）的偏差统一写成五项，每种已报告失效都是该方法"留在原地的那个项"。
2. **不可约且可观测的偏差下界（leak）**：任何有界重要性权重的最坏偏差至少为 leak，截断恰好达到它；leak 由引擎已返回的 top-$K$ log-probs 免费算出。
3. **两类不一致在线可分离**：refresh 后 leak 的值 = 引擎部分，其后增长 = lag 部分（leak 拆分引理），训练中即可分别度量。
4. **相反的熵偏差**：中心化一阶锐化、截断抵消该项并留下有界平坦化偏差——据此设计"小 mismatch 用中心化、大 mismatch 转截断"的自适应门控。
5. **GRACE 方法**：每个偏差项各配一个组件（中心化 + leak 触发刷新 + 引擎差异门控截断），**零额外前向、零旧策略拷贝**。

---

## 实验结果

在 **9 个设定**（覆盖纯 lag、纯量化、量化+lag、异步 FP8 与 NVFP4 rollout；Qwen3 模型 0.6B 到 8B；Countdown 算术任务与 MATH 竞赛数学）上：

![[2612.02058_fig3_scale.png|700]]

![[2612.02058_fig1_curve.png|500]]

核心结果（Table 1）：

- **GRACE 在所有 9 列中取得修正方法里最高精度，且是唯一"最差差距 = 0"的方法**；而每个现有方法在至少一列落后 10 个点以上，且落后的那一列正是它留下未控项所预测的列。
- **纯 lag（Stale-64）下**：GRACE 达到 on-policy 精度，但 100 步内只刷新 **11 次（0.6B）/ 15 次（1.7B）**——比每步刷新的 on-policy 少 **7–9 倍**。
- **NVFP4 rollout（1.7B）下**：GRACE 相对 SC+TIS 提升 **4.4 个点**（60.9 vs 56.5），并匹配 DLC 精度（60.8），但**不需要 DLC 的第二次前向**。
- **8B 下**：GRACE 中位数 77.2，比 SC+TIS 高 1 点、比 DLC 高 0.5 点（均值与 DLC 持平，跨种子方差更大）。
- **成本（Q4）**：单步 94 秒（GRACE）vs 98 秒（SC+TIS）、106 秒（DLC）、112 秒（on-policy）。即 GRACE 以 **比 DLC 低 11%** 的每步成本达到 DLC 精度，比 on-policy 低 16%。

消融结论：refresh 触发器在**学习率变化时自适应**（学习率翻倍 → 刷新次数翻倍、离 on-policy 更近；固定 schedule 无法反应，差距从 4.3 扩大到 7.2）；门控保留了中心化的早期速度、又消除了其后期锐化失效。

---

## 深度分析

**论文真正的贡献是"把一堆工程偏方收敛成一条规则"。** 此前异步/量化 RL 领域陆续提出 TIS、SC、RSC、DLC 等修正，但各自只针对某一种症状。本文用统一的偏差分解证明这些症状同源，并给出一个**可在训练中实时计算、免费获得的诊断量（leak）**来回答"该刷新还是该重新加权"。

**理论上的精巧之处**在于：leak 这个量同时承担了两个角色——它的**增长**是 lag 的信号（触发刷新），它的**值**是引擎差异的下界（决定截断时机）。一个统计量、两条决策，且都从引擎已经返回的 top-$K$ log-probs 里就能算出，无需任何额外计算。这种"把不可约下界变成可观测诊断信号"的思路，与 off-policy 评估中的重要性采样有效性（ESS）一脉相承，但更进一步——它直接对应了一个**不可约偏差下界**，而非仅仅是方差/有效样本量的启发式。

**与相关工作的联系**：
- 拆出"数值差异 vs 策略滞后"这一起点来自 Li et al. (DLC / li2026origin)，但 DLC 通过 trust region 控制滞后、需要第二次前向和旧策略副本；GRACE 证明 leak 就能区分两者，且**只约束 refresh 能消除的那部分**（$\Lmass_C\le \mathrm{TV}(p,q)$，KL/TV 信任域反而限制了截断已精确的带内运动）。
- SC（分数中心化，marek2026score）解决了漂移项，但本文证明它带来一阶锐化偏差——这是对 SC 的一个**实质性补全**（指出其长程失效机理并给出幅度）。
- TIS（yao2025offpolicy）与 masked weights（ling2025icepop）等只按 ratio 决定 token 权重，本文用 leak 定理给出它们**能消除多少截断缺口的上界**。

**一个值得注意的洞察**：中心化与截断的熵偏差**方向相反**，这解释了为何"中心化学得快但后期崩、截断稳但慢"。GRACE 的门控正是这一对矛盾的时变最优解：小 mismatch 时锐化偏差小、中心化更快；mismatch 增大后切到截断，取消一阶项。这种"开关一次、常开"的设计刻意保持简单，避免了每步都做连续插值的不稳定。

**结果的可信度**：配对显著性检验（pooled 9 settings）显示 GRACE 领先 SC+TIS 29/33、领先 DLC 28/33（均 $p<10^{-4}$）；但在异步列上 GRACE 与 DLC 精度**统计不可区分**（+0.3, $p=0.28$），二者的差异真正体现在成本上。这说明在精度维度上 GRACE 的优势主要来自"不付 DLC 的额外前向成本"，而非精度本身显著更高——读者应据此理解其"唯一最优"主张的边界。

---

## 局限性

1. **门控是被动的、不预判锐化**：GRACE 的 gate 对锐化是"事后反应"而非"预判"。在 4 个 8B 运行中的 2 个，中心化在门开启前就已把训练器锐化（一个种子比同种子 SC+TIS 低 1 点）。梯度裁剪无法阻止，作者也试过 ESS 与梯度范数两个更快的触发器都没能解决——**"能预判锐化的 gate"是明确的下一步**。
2. **规模覆盖有限**：实验限于 Qwen3 0.6B–8B、算术与竞赛数学、二值奖励、朴素 SGD。refresh 触发器只在 Countdown 的 0.6B/1.7B 上验证，**leak 预算 $\tau$ 尚未在更大规模验证**；异步 MATH 设定沿用流水线自己的刷新调度，GRACE 在那里的收益只是"中心化 + 门控"。
3. **采样器侧信号有盲区**：前缀漂移项有一个具体经验形态——冻结采样器下，训练器可能学会"提前停止"（自身回答变短 3–4 倍且多为错误），但**在采样器的样本上一切统计量（含 leak）都保持平坦**，只有 refresh 才能暴露这种漂移。这提示无论测得的散度如何，都应给 lag 设一个上限。

---

## 相关论文对比

| 方法 | 处理的偏差项 | 是否需额外前向 / 旧策略副本 | 失效模式 |
|---|---|---|---|
| 朴素 PG（$f\equiv1,c=0$） | 无 | 否 / 否 | 漂移与梯度范数互相放大 → 崩溃 |
| TIS / MIS（$f=\min(w,C)$） | II（部分） | 否 / 否 | 量化下平坦化、学习变慢 |
| SC（$f\equiv1,c=1$） | I | 否 / 否 | 后期一阶锐化 → 发散 |
| SC+TIS（$f=\min(w,C),c=1$） | I、II（部分） | 否 / 否 | 量化下早期熵上升、学习最慢 |
| RSC+TIS（+$\beta\,\mathrm{KL}(p\|q)$） | I、II（部分）、lag（部分） | 否 / 否 | 锚定退化采样器，NVFP4 下几乎不学 |
| DLC（lag 比信任域） | I、lag | 是 / 是 | 无 lag 时退化为 SC，成本高 |
| **GRACE（本文）** | **全部（II 降至 leak 下界）** | **否 / 否** | 8B 少数种子门控开启过晚 |

---

*笔记基于 arXiv 2612.02058 源码（TeX 全文 + 附图）整理，图片提取自论文源文件。*
