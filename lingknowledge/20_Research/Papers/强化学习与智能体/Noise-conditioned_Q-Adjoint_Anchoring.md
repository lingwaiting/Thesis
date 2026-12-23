---
date: "2026-12-23"
paper_id: "arXiv:2612.35966"
title: "Noise-conditioned Q-Adjoint Anchoring"
authors: "Sungyoung Lee, Dongsu Lee, Dongjun Kim, Keshav K. Pingali"
domain: "强化学习与智能体"
tags:
  - 论文笔记
  - 强化学习与智能体
  - 离线到在线强化学习
  - 流匹配
  - 分布强化学习
  - 机器人
quality_score: "8.5/10"
related_papers: []
created: "2026-12-23"
updated: "2026-12-23"
status: analyzed
---

# Noise-conditioned Q-Adjoint Anchoring

## 核心信息
- **论文ID**：arXiv:2612.35966
- **作者**：Sungyoung Lee, Dongsu Lee, Dongjun Kim, Keshav K. Pingali
- **机构**：The University of Texas at Austin（得克萨斯大学奥斯汀分校）
- **发布时间**：2026-12-21
- **会议/期刊**：arXiv 预印本（ICLR 2027 投稿，cs.LG / cs.AI / cs.RO）
- **链接**：[arXiv](https://arxiv.org/abs/2612.35966) | [PDF](https://arxiv.org/pdf/2612.35966) | [Code](https://github.com/brianlsy98/NQA)
- **引用**：--

## 摘要翻译

### 英文摘要
We propose Noise-conditioned Q-Adjoint Anchoring (NQA), an inference-efficient technique that advances the state-of-the-art in offline-to-online reinforcement learning (RL). Expressive RL approaches combining generative policies, distributional critics, and action chunking achieve strong performance, yet incur substantial computational overhead. For efficient inference, multi-step integration in diffusion and flow policies can be replaced with straight flow sampling, but existing approaches encounter two expressivity limitations during training. Specifically, they struggle to (1) directly leverage critic guidance along straight flow trajectories and (2) capture distributional returns while reducing bootstrapping bias. To address these limitations, NQA introduces two algorithmic innovations. First, for policy learning, Q-Adjoint Anchoring applies Adjoint Matching to propagate critic gradients along straight flow trajectories while eliminating multi-step forward SDE integration. Second, for value learning, Noise-conditioned Q-Chunking estimates optimistic values within the return distribution while mitigating bias accumulation and maintaining a short policy execution horizon. In robotic locomotion and manipulation tasks, NQA achieves both high computational efficiency and strong task performance. To the best of our knowledge, NQA is the first method to achieve an average success rate above 90% on one of the most challenging tasks in OGBench, humanoidmaze-giant-navigate.

### 中文翻译
本文提出 **Noise-conditioned Q-Adjoint Anchoring (NQA)**，一种推进离线到在线强化学习（RL）前沿的推理高效技术。结合生成式策略、分布 critics 与动作分块（action chunking）的表达力型 RL 方法性能强劲，却带来巨大的计算开销。为提升推理效率，扩散与流策略中的多步积分可被"直通流采样"取代，但现有方法在训练中遭遇两个表达力瓶颈：难以（1）沿直通流轨迹直接利用 critic 引导，以及（2）在减少 bootstrapping 偏差的同时刻画分布回报。针对这两点，NQA 提出两项算法创新。其一（策略学习）**Q-Adjoint Anchoring** 应用 Adjoint Matching 沿直通流轨迹传播 critic 梯度，同时消除多步前向 SDE 积分；其二（价值学习）**Noise-conditioned Q-Chunking** 在回报分布内估计乐观值，同时缓解偏差累积并保持较短的策略执行时域。在机器人移动与操作任务中，NQA 同时实现了高计算效率与强任务性能。据我们所知，NQA 是首个在 OGBench 最困难任务之一 `humanoidmaze-giant-navigate` 上取得超 90% 平均成功率的方法。

### 核心要点提炼
- **研究背景**：离线到在线 RL 追求以最少环境交互解决任务，需要在训练/推理效率与任务性能间取得平衡；表达力型策略（扩散/流）与价值（分布 RL）虽强，但计算代价高昂。
- **研究动机**：直通流策略（无时间步输入）推理快，但（1）难以沿流轨迹直接利用 critic 梯度，（2）现有分布 RL 方法存在偏差累积问题。
- **核心方法**：Q-Adjoint Anchoring（策略）+ Noise-conditioned Q-Chunking（价值）两个正交组件，各自解决一个表达力瓶颈。
- **主要结果**：NQA 训练比 QAM 快 2.5 倍；离线到在线微调后平均成功率约是最强基线的 1.4 倍；首个在 `humanoidmaze-giant-navigate` 超 90%。

## 研究背景与动机

### 领域现状
离线到在线 RL 首先在预收集数据集上离线训练策略，再通过直接环境交互在线微调。由于数据由多样混合行为策略收集，有效数据复用需要**表达力强**的策略与价值函数类。表达力因此沿两条线被积极追求：策略侧的扩散/流建模与动作分块，价值侧的分布 RL 与 Q-chunking。但表达力提升往往以计算复杂度为代价——扩散/流策略需要迭代采样解 SDE/ODE，分布 critics 需要多次分位数/期望估计，动作分块进一步增加负担。

### 现有方法的局限性
1. **无时间步输入的生成式策略难以直接利用 critic 梯度**：直通流策略绕过中间流状态，只能间接建模直通流轨迹；而 Adjoint Matching（如 QAM）虽能沿多步流轨迹传播 critic 梯度，直接应用需要前向 SDE 积分。
2. **分布 RL 存在偏差累积**：以动作分块为输入的 critic 虽能减少 bootstrapping 与 off-policy 偏差（Q-chunking/DQC/CGQ），但现有分布 critics 未从该架构获益，仍退化为标准 TD 学习。

### 研究动机
提出核心研究问题：**"无时间步输入的直通流策略能否解决挑战性的离线到在线 RL 任务？"** 答案是能，但需同时解决策略侧与价值侧的两个表达力瓶颈。

## 研究问题

如何在保持单步流采样推理效率的同时：（1）把 critic 梯度沿直通流轨迹直接传播到策略（Q1），（2）让分布 critic 从 Q-chunking 架构获益并维持短策略执行时域（Q2）？

## 方法概述

### 核心思想
NQA 用两个正交组件分别解决策略与价值学习的问题。关键洞察在于：直通流轨迹可被解释为"布朗噪声与控制项共同校正漂移以保持直线路径"的前向 SDE 轨迹，因此可沿直线轨迹传播 adjoint 而不做迭代前向 SDE 积分。

![[2612.35966_fig1.png|600]]

> 图1：NQA 概览。（左）**Q-Adjoint Anchoring** 将直通动作轨迹正则化到表示"倾斜"行为策略分布的流上；（右）**Noise-conditioned Q-Chunking** 建模完整回报分布，为短时域策略提取最大值。

### 方法框架

#### Q-Adjoint Anchoring（策略学习）
给定 $a_\theta=\mu_\theta^\pi(s,\epsilon)$ 定义线性插值 $x_{t,\theta}=(1-t)\epsilon+t a_\theta$。用行为流 $v_\beta$ 求解 ODE（逆向）得到 adjoint $\tilde a_t$，再估计倾斜速度场 $v_\beta^*$，用 anchoring 目标 $\|\dot d_\theta - v_\beta^*(x_{t,\theta},t;s)\|^2$ 更新策略 $\mu_\theta^\pi$。这等价于把 Adjoint Matching 的"前向 SDE 积分 + 反向 VJP"压缩为单步流采样，从而在直通流上传播 critic 梯度。

#### Noise-conditioned Q-Chunking（价值学习）
价值学习分两层：$Q_\phi$ 用噪声条件 TD 学习更新（Q-chunking 形式，输入长动作块 $H$）；$Z_\psi$ 用上期望回归（upper expectile regression）在回报分布内估计乐观值（$\kappa=0.9$）。通过"噪声条件 critic"同时实现长 critic 动作输入与短策略执行时域（$n=1$ 移动 / $n=3$ 操作），缓解偏差累积。

![[2612.35966_fig2.png|600]]

> 图2：NQA 的两个关键洞察。（左）直通流轨迹可在受控 SDE 中产生，由布朗噪声项 $B_t$ 校准；（右）短时域策略执行（$a_0$）可与 Q-chunking（$a_{0:2}$）并存以刻画分布回报。

## 实验

### 实验设置
- **基准**：OGBench（65 个 state-based singletask-v0 数据集），重点挑战任务 `humanoidmaze-giant-navigate`、`cube-quadruple-play`、`puzzle-4x6-play`。移动任务用 `navigate`，操作任务用 `play`。
- **基线**：QAM、DQC、FAN、CGQ、ReBRAC、FQL、IDQL、DSRL（8 个代表性基线，逐一调参）。
- **训练**：离线 1M 步 + 在线 0.5M 步，critic chunk horizon $H=5$ 默认；JAX 实现，RTX 6000 ADA 测速。1M 数据集用于 `humanoidmaze-giant`/`cube-quadruple`/`puzzle-4x6`，其余默认大小。

### 主要结果
- **训练效率**：NQA 训练每步比 QAM 快 2.5 倍以上（即使使用了分布 critics）。
- **任务性能**：离线到在线微调后，NQA 平均成功率约是最强基线的 1.4 倍，尤其在 `humanoidmaze` 环境表现突出。
- **关键里程碑**：在 `humanoidmaze-giant-navigate` 超 90% 平均成功率；此前 SOTA（LQL）以 $H=64$、1M+1M 步才达 76%，NQA 以 $H\le 25$、1M+0.5M 步达更高成功率。
- **消融**：$H$ 从 5 增至 25 时，成功率与样本效率单调提升；QAA 与 NQC 正交地各自提升性能；NQC 对 FAN、QAM-F 等直通流策略同样有效。

![[2612.35966_fig4.png|600]]

> 图3：消融研究。（左）随 horizon $H$ 增加，平均成功率与样本效率提升；（右）NQA 的组合展现出最佳稳定性与成功率。

### 实验严谨性
- 主结果 8 随机种子、95% 置信区间 bootstrap；超参空间清晰、基线逐一调参、不论文内公平比较。
- 对 $\alpha$、$\lambda$、$\kappa$、$n$ 均做了敏感性分析，验证 $\kappa=0.9$ 与短动作时域的鲁棒性。

## 深度分析

### 研究价值
1. **打通"推理高效"与"表达力"的桥梁**：首次证明直通流策略（单步采样）可借 Adjoint Matching 直接利用 critic 轨迹级梯度，而非退而求其次的蒸馏/端点梯度。
2. **理论扎实**：附录给出倾斜分布速度场、端点失配受流残差控制、期望非扩张性、噪声条件 Bellman 算子等一系列引理/定理，严格支撑两个组件的设计。
3. **分布式 critic 与短执行时域的解耦**：把 DQC 的"解耦 critic 与策略时域"思想扩展到分布 RL，为稀疏奖励长时域任务提供新 scaling 路径。

### 局限性
- 主结果集中在 OGBench 的机器人任务，尚未扩展到 VLA 或离散动作空间（作者也在未来工作中指出）。
- 直通流策略放弃多步积分，理论上对高度多模动作分布的拟合能力弱于多步流，极端任务上的边界未探明。

### 未来工作
扩展到更大模型（VLA）、离散动作空间（服务于 LLM 后训练）、真实机器人部署。

## 相关论文对比
| 方法 | 策略 | 价值 | 推理 |
|---|---|---|---|
| QAM | 多步流 + Adjoint Matching | 标准 critic | 多步流积分 |
| DQC | 直通流 | Q-chunking（TD） | 单步 |
| FAN | 直通流 + Flow Anchoring | 噪声条件 critic（TD(0)） | 单步 |
| **NQA** | **直通流 + Q-Adjoint Anchoring** | **噪声条件 Q-Chunking（分布）** | **单步** |

## 结论
NQA 通过 Q-Adjoint Anchoring 与 Noise-conditioned Q-Chunking 两个正交创新，在不牺牲推理效率的前提下同时提升策略与价值的表达力，成为首个在 OGBench `humanoidmaze-giant-navigate` 上突破 90% 成功率的方法，并显著优于 QAM（训练快 2.5 倍）。这项工作为高效离线到在线 RL 及长时域稀疏奖励任务打开了新的 scaling 方向。
