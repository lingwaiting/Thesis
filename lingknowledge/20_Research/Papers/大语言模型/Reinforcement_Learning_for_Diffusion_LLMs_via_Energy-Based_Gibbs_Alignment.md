---
date: "2026-12-30"
paper_id: "arXiv:2612.45238"
title: "Reinforcement Learning for Diffusion LLMs via Energy-Based Gibbs Alignment"
authors: "Yijia Fan, Jing Yang, Mingyu Liu, Kaitong Cai, Jian Wang, Keze Wang, Jusheng Zhang"
domain: "大语言模型"
tags:
  - 论文笔记
  - 大语言模型
  - 扩散语言模型
  - 强化学习
  - 对齐
  - 能量模型
quality_score: "8.3/10"
created: "2026-12-30"
updated: "2026-12-30"
status: analyzed
---

# Reinforcement Learning for Diffusion LLMs via Energy-Based Gibbs Alignment

## 核心信息
- **论文ID**：arXiv:2612.45238
- **作者**：Yijia Fan, Jing Yang, Mingyu Liu, Kaitong Cai, Jian Wang, Keze Wang, Jusheng Zhang
- **机构**：中山大学（Sun Yat-sen University）、Snap Inc.
- **发布时间**：2026-12-28
- **分类**：cs.LG, cs.AI
- **链接**：[arXiv](https://arxiv.org/abs/2612.45238) | [PDF](https://arxiv.org/pdf/2612.45238)
- **代码**：https://github.com/waltstephen/DGA

## 摘要翻译

### 英文摘要
Diffusion Large Language Models (dLLMs) have emerged as a promising non-autoregressive paradigm for text generation, offering parallel decoding and bidirectional context modeling. However, aligning dLLMs with reinforcement learning (RL) remains a significant challenge, as the marginal likelihood of sequences in masked diffusion is typically intractable, rendering standard policy gradient methods unstable or computationally prohibitive. In this work, we propose Diffusion-Gibbs Alignment (DGA), a novel variational framework that reformulates RL for dLLMs as a distribution matching problem. DGA bypasses the explicit computation of sequence log-probabilities by leveraging a learned energy function to model the relative quality of samples. The optimization is decoupled into two stages: (1) contrastive energy ranking to capture global reward structures, and (2) weighted diffusion alignment to update the policy using energy-informed weights. Empirically, DGA achieves the highest empty-cell accuracy on Sudoku and the best Pass@1 among the evaluated dLLM RL methods on Countdown, GSM8K, MATH500 (256 tokens) and MBPP. DGA also achieves shorter wall-clock training time than Diffu-GRPO and d-TreeRPO under the evaluated hardware configurations while using direct sampling at inference.

### 中文翻译
扩散大语言模型（dLLM）作为一种有前景的非自回归文本生成范式，提供了并行解码与双向上下文建模能力。然而，用强化学习（RL）对齐 dLLM 仍是一大挑战：掩码扩散中序列的边际似然通常是不可解的，导致标准的策略梯度方法不稳定或计算上不可承受。本文提出 Diffusion-Gibbs Alignment（DGA），一种新颖的变分框架，把 dLLM 的 RL 重新表述为分布匹配问题。DGA 通过学习到的能量函数来建模样本的相对质量，从而绕开了对序列对数概率的显式计算。优化被解耦为两个阶段：(1) 对比能量排序（contrastive energy ranking）捕获全局奖励结构；(2) 加权扩散对齐（weighted diffusion alignment）用能量加权的权重更新策略。经验上，DGA 在 Sudoku 上取得最高的空格准确率，并在 Countdown、GSM8K、MATH500（256 tokens）与 MBPP 上取得所评估 dLLM RL 方法中最好的 Pass@1；在相同硬件配置下，训练墙钟时间短于 Diffu-GRPO 与 d-TreeRPO，且推理时使用直接采样。

### 核心要点提炼
- **研究背景**：dLLM 具备并行解码与双向建模优势，但 RL 对齐在 dLLM 上难以落地。
- **研究动机**：掩码扩散中序列边际似然不可解，导致策略梯度不稳定、计算昂贵。
- **核心方法**：DGA = 能量函数建模相对质量 + 分布匹配（对比能量排序 + 加权扩散对齐）两阶段坐标上升。
- **主要结果**：Sudoku/Countdown/GSM8K/MATH500/MBPP 多项指标最优 Pass@1，训练更快。
- **研究意义**：为 dLLM 对齐提供能量基的变分视角，绕开对数概率的显式估计。

## 研究背景与动机

### 领域现状
扩散语言模型（Diffusion LLM，如 LLaDA、dLLM 系列）通过去噪式并行生成，在推理延迟上具有天然优势，同时支持双向上下文建模。自回归 LLM 的对齐已经成熟（PPO、DPO、GRPO 等），但 dLLM 的对齐仍处于早期：由于掩码扩散下序列对数概率 $\log p_\theta(x|q)$ 难以显式计算，主流 RL 方法（策略梯度、GRPO 等）要么不稳定，要么计算开销过大。

### 现有方法的局限性
- 掩码扩散的边际似然不可解，策略梯度估计方差大、不稳定。
- Diffu-GRPO、d-TreeRPO 等已有工作需对采样轨迹做昂贵的对数概率/树搜索，训练墙钟时间长。
- 缺少一个能从"能量/分布"角度统一处理 dLLM 奖励优化的框架。

### 研究动机
作者提出从能量基（energy-based）视角重新思考 dLLM 的策略优化问题：把 RL 对齐转化为"让策略分布逼近由奖励定义的目标 Gibbs 分布"的分布匹配问题，从而绕开对数概率的显式估计，用可学习的能量函数作为奖励的代理。

## 研究问题

### 核心研究问题
如何在掩码扩散语言模型上，构造一个稳定、高效、可扩展的 RL 对齐框架，使其无需显式计算序列对数概率即可优化奖励，并在数学推理、代码生成等任务上超越已有的 dLLM RL 方法？

## 方法概述

### 核心思想
DGA 的核心是把"对齐"定义为最小化策略与目标分布之间的反向 KL 散度，其中目标分布为奖励加权的 Gibbs 分布 $\pi^*(x|q) = \frac{1}{Z^*(q)} p_{\text{prior}}(x|q)\exp(R(x,q)/\tau)$。通过一个可学习的能量函数 $E_\phi(x|q)$ 来近似相对奖励，把优化解耦为坐标上升的两个阶段：先固定策略、训练能量函数做对比排序；再固定能量、用能量加权的扩散损失更新策略。整个过程不需要计算 $\log p_\theta$。

### 方法框架

![[2612.45238_fig1.png|800]]

> 图1：DGA 框架总览。第一阶段（上）做对比能量排序，第二阶段（下）做加权扩散对齐。

#### 阶段一：对比能量排序（Contrastive Energy Ranking）
固定策略参数 $\theta$，训练能量函数 $E_\phi$，使高奖励样本的能量高于低奖励样本，捕获全局奖励结构。该阶段通过对比损失，让能量函数作为"相对质量"的代理，无需归一化常数。

#### 阶段二：加权扩散对齐（Weighted Diffusion Alignment）
固定能量函数 $\phi$，用能量加权的权重更新策略参数 $\theta$。能量函数提供的权重替代了显式的对数概率梯度，使策略向高奖励区域移动。

### 关键公式
目标分布（Gibbs 形式）：
$$\pi^*(x|q) = \frac{1}{Z^*(q)} p_{\text{prior}}(x|q)\exp\left(\frac{R(x,q)}{\tau}\right)$$
联合策略的参数化：
$$\pi_{\text{joint}}(x|q;\theta,\phi) = \frac{1}{Z_{\text{joint}}(q)} p_\theta(x|q)\exp(E_\phi(x|q)/\tau)$$
优化目标（反向 KL）：
$$\min_{\theta,\phi}\ \mathcal{L}_{\text{KL}}(\theta,\phi) = \mathbb{E}_{q}\ \mathrm{KL}\!\left[\pi_{\text{joint}}(\cdot|q;\theta,\phi)\,\|\, \pi^*(\cdot|q)\right]$$

## 实验结果

### 数据集与基线
- **任务**：Sudoku（约束满足）、Countdown（算术）、GSM8K、MATH500（数学推理）、MBPP（代码生成）。
- **基线**：Diffu-GRPO、d-TreeRPO 等 dLLM RL 方法。

### 主要结果
- **Sudoku**：DGA 取得最高的空格准确率（empty-cell accuracy）。
- **Pass@1**：在 Countdown、GSM8K、MATH500（256 tokens）、MBPP 上取得所评估方法中的最佳 Pass@1。
- **训练效率**：墙钟训练时间短于 Diffu-GRPO 与 d-TreeRPO；推理时用直接采样（direct sampling）即可，无需树搜索。

## 深度分析

### 研究价值评估

#### 理论贡献
- 提出能量基的变分视角，把 dLLM 的 RL 对齐统一为分布匹配问题，理论上绕开了对数概率不可解的根本障碍。
- 用可学习能量函数作为奖励代理，两阶段坐标上升保证了优化的稳定与解耦。

#### 实际应用价值
- 为非自回归大模型的 RLHF/RL 对齐提供了一条可落地的路径，训练更快、推理更省。
- 对追求低延迟推理 + 强推理能力的落地场景（如端侧、数学/代码助手）有直接价值。

### 方法优势
- **无需 log-prob**：规避掩码扩散似然不可解问题。
- **训练效率**：墙钟时间优于 Diffu-GRPO、d-TreeRPO。
- **推理简单**：直接采样，不依赖树搜索。

### 局限性分析
- 能量函数的训练质量依赖对比样本的构造，奖励信号稀疏时可能受限。
- 论文主要在数学/代码等可验证奖励任务上验证，对开放式、无明确奖励的任务尚未充分探索。
- 能量基方法对温度 $\tau$ 等超参敏感。

## 技术路线定位

### 所属技术路线
本文属于"扩散语言模型的强化学习对齐"路线，是自回归 RLHF/GRPO 技术在 dLLM 上的迁移与创新。与 [[Mask-Aware_Policy_Gradients_for_Diffusion_Language_Models|Mask-Aware Policy Gradients for Diffusion Language Models]]（策略梯度路线）、[[Trace-Based_On-Policy_Distillation_for_Masked_Diffusion_Language_Models|Trace-Based On-Policy Distillation]]（蒸馏路线）形成互补，DGA 提供了第三种"能量基分布匹配"路线。

### 本文在技术路线中的位置
- **承上**：继承能量基模型在扩散图像可控生成中的思想，并将其引入 dLLM 对齐。
- **启下**：为 dLLM 的偏好优化、多奖励对齐提供能量视角的接口。

## 我的综合评价

### 总体评分
**8.3/10** — 针对 dLLM RL 对齐这一前沿且未被充分解决的问题，给出简洁优雅的能量基变分框架，实验覆盖充分、结果扎实。

### 分项评分

| 评分维度 | 分数 | 评分理由 |
|----------|------|----------|
| 创新性 | 8/10 | 能量基变分视角新颖，绕过 log-prob 的思路清晰 |
| 技术质量 | 8/10 | 两阶段坐标上升理论清晰、推导严谨 |
| 实验充分性 | 8/10 | 多任务（数学/代码/约束）对比充分 |
| 写作质量 | 8/10 | 结构清晰 |
| 实用性 | 9/10 | 训练更快、推理直接采样，落地价值高 |

### 重点关注
- 能量函数与奖励之间的近似误差如何影响最终策略质量。
- 温度参数与对比样本构造对收敛稳定性的影响。

## 相关论文

### 直接相关
- [[Mask-Aware_Policy_Gradients_for_Diffusion_Language_Models|Mask-Aware Policy Gradients for Diffusion Language Models]] — 策略梯度路线
- [[Trace-Based_On-Policy_Distillation_for_Masked_Diffusion_Language_Models|Trace-Based On-Policy Distillation]] — 蒸馏路线
- [[Hierarchical_Continuous_Diffusion_Language_Models|Hierarchical Continuous Diffusion Language Models]] — dLLM 建模基础

### 背景相关
- [[Efficiency_or_Collapse_Reward_Shaping_for_Token-Efficient_Mathematical_Reasoning_in_GRPO_Under_Sparse_Verifiable_Rewards|Efficiency or Collapse (GRPO)]] — 自回归 RL 对齐对比
- [[TLRS-DPO_Token-Level_Risk_Scoring_for_Better_Direct_Preference_Optimization|TLRS-DPO]] — 偏好优化对比

## 外部资源
- 代码：https://github.com/waltstephen/DGA

> [!tip] 关键启示
> 把 dLLM 的 RL 对齐重新表述为"分布匹配 + 可学习能量函数"，就能绕开掩码扩散似然不可解的根本障碍，为扩散语言模型的对齐打开一条稳定高效的新路。

> [!warning] 注意事项
> - 能量函数质量依赖对比样本构造，稀疏奖励下需谨慎。
> - 主要在可验证奖励任务上验证，开放域泛化待探索。
