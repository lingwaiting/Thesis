---
date: "2026-12-24"
paper_id: "arXiv:2612.37570"
title: "Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning"
authors: "Shengda Fan, Zihao Tang, Shengze Huang, Murong Ma, Haizhen Huang, Weiwei Deng, Yeyun Gong, Jian Jiao, Yankai Lin"
domain: "强化学习与智能体"
tags:
  - 论文笔记
  - 强化学习与智能体
  - LLM 智能体
  - 信用分配
  - GRPO
  - 长时域
quality_score: "8.5/10"
related_papers: []
created: "2026-12-24"
updated: "2026-12-24"
status: analyzed
---

# Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning

## 核心信息
- **论文ID**：arXiv:2612.37570
- **作者**：Shengda Fan, Zihao Tang, Shengze Huang, Murong Ma, Haizhen Huang, Weiwei Deng, Yeyun Gong, Jian Jiao, Yankai Lin
- **机构**：Renmin University of China（中国人民大学）+ Microsoft（微软）+ Zhejiang University（浙江大学）+ National University of Singapore（新加坡国立大学）
- **发布时间**：2026-12-22
- **会议/期刊**：ICLR 2027 投稿（cs.LG / cs.AI）
- **链接**：[arXiv](https://arxiv.org/abs/2612.37570) | [PDF](https://arxiv.org/pdf/2612.37570) | [Code](https://github.com/microsoft/FocalRL)
- **引用**：--

## 摘要翻译

### 英文摘要
Training long-horizon large language model (LLM) agents with outcome-based reinforcement learning poses a credit-assignment challenge. GRPO assigns the same trajectory-level advantage to all actions, despite their different contributions to task success. Through a policy-gradient analysis, we identify two sources of mismatch between this trajectory-level advantage and the ideal action-specific credit: value shifts inherited from preceding history and stochasticity in subsequent interactions. Empirical analysis further reveals that sharp value changes are concentrated at a small fraction of actions. Motivated by these observations, we propose FocalRL, which tackles long-horizon credit assignment through local action repair. Specifically, an LLM-based locator first identifies consequential errors in failed trajectories and generates rubrics specifying the desired corrections. Then, we restore the interaction state before each identified error and sample bounded local continuations, which are evaluated against the repair rubrics. We combine these rubric-scored local groups with outcome-scored full-trajectory groups for policy optimization, providing targeted supervision that mitigates history value offsets and reduces the influence of downstream stochasticity. Experimental results show that FocalRL outperforms GRPO and most related methods under same rollout budget on representative agentic search and coding benchmarks, including BrowseComp, GAIA, and SWE-bench Verified.

### 中文翻译
用基于结果的强化学习训练长时域大语言模型（LLM）智能体面临信用分配（credit assignment）挑战。GRPO 给所有动作分配相同的轨迹级 advantage，尽管它们对任务成功的贡献各不相同。通过策略梯度分析，我们识别出轨迹级 advantage 与理想的动作特定信用之间的两个不匹配来源：**继承自先前历史的价值偏移**与**后续交互中的随机性**。实证分析进一步揭示，尖锐的价值变化集中在**少量动作**上。受此启发，我们提出 **FocalRL**，通过"局部动作修复"解决长时域信用分配。具体而言，基于 LLM 的 locator 首先识别失败轨迹中的关键错误，并生成指定期望修正的 rubrics（评分细则）；随后，我们恢复每个已识别错误之前的交互状态，采样有界的局部 continuation，并用修复 rubrics 对其评估；最后，将这些 rubric 评分的局部组与 outcome 评分的全轨迹组结合用于策略优化，提供针对性监督，从而缓解历史价值偏移并降低下游随机性的影响。实验表明，在相同 rollout 预算下，FocalRL 在 BrowseComp、GAIA、SWE-bench Verified 等代表性 agentic search 与 coding 基准上超越 GRPO 及大多数相关方法。

### 核心要点提炼
- **研究背景**：长时域 LLM 智能体（deep research、软件工程）的 RL 训练中，GRPO 的轨迹级 advantage 把所有动作一视同仁，信用分配极粗。
- **研究动机**：策略梯度分析揭示两处不匹配——历史价值偏移 + 下游随机性；且关键错误集中在少量动作上。
- **核心方法**：FocalRL = LLM locator 定位关键错误 + 生成修复 rubric + 局部有界 continuation 采样 + 局部组/全轨迹组混合策略优化。
- **主要结果**：Qwen3.5-9B 深度研究智能体在 BrowseComp 达 57.9%，创 sub-10B 模型 SOTA；同 rollout 预算下超越 GRPO。

## 研究背景与动机

### 领域现状
RLVR（reinforcement learning with verifiable rewards）已成为训练推理型/智能体型 LLM 的主流范式。GRPO 是其中最流行的算法——它在一条轨迹内对多个采样做组内归一化，赋予动作相对 advantage。但 GRPO 的 advantage 是**轨迹级**的：一条轨迹内所有动作共享同一个 advantage，无论它们对最终成功贡献大小。

### 现有方法的局限性
1. **轨迹级 credit 过粗**：长时域任务中，一条轨迹可能包含数十步，真正决定成败的往往只有几步，GRPO 却平均对待。
2. **历史价值偏移**：动作的"理想信用"应扣除先前历史已带来的价值，轨迹级 advantage 做不到。
3. **下游随机性**：动作之后的环境/模型随机性会污染对该动作贡献的估计。

### 研究动机
核心研究问题：**如何在不增加 rollout 预算的前提下，为长时域智能体提供动作级的精细信用？** 关键观察是——尖锐的价值变化集中在少量"关键动作"上，因此只需把监督聚焦在这些动作上即可，无需全轨迹细粒度标注。

## 研究问题

如何为超长时域 agentic RL 提供**动作级信用分配**，同时（1）不依赖人工过程奖励标注，（2）不显著增加 rollout 预算，（3）缓解历史价值偏移与下游随机性？

## 方法概述

### 核心思想
FocalRL 的洞察在于：失败往往由少数"关键错误动作"造成，修好这些动作就能大幅提升成功率。因此，与其给所有动作分配精细信用，不如**只定位关键错误、只针对它们做局部修复**。这正是"Focal"（聚焦）的含义。

![[2612.37570_fig3.png|600]]

> 图3：FocalRL 框架示意。左上：长全轨迹由 outcome 评分；关键错误被 locator 定位后，恢复状态并采样局部 continuation，由修复 rubric 评分。

### 方法框架

#### LLM locator + 修复 rubric
对每条失败轨迹，基于 LLM 的 **locator** 识别出"关键错误动作"，并为每个错误生成一条 **rubric**（评分细则），描述期望的正确行为。

#### 局部动作修复
对每个已识别错误，恢复该错误之前的交互状态，采样**有界的局部 continuation**（而非重新跑完整轨迹），用修复 rubric 对这些局部组打分。这样既拿到了动作级的局部信用，又避免了下游长尾随机性的污染。

#### 混合策略优化
把 **rubric 评分的局部组** 与 **outcome 评分的全轨迹组** 合并进策略优化目标。局部组提供针对性的精细监督，全轨迹组保留全局信号——二者共同缓解历史价值偏移、降低下游随机性影响。

![[2612.37570_fig4.png|600]]

> 图4：信用分配方法对比。ARPO 用基于熵的分支；FocalRL 用定位错误 + 局部修复的方式聚焦关键动作。

## 实验

### 实验设置
- **基准**：agentic search 与 coding 基准，含 **BrowseComp、GAIA、SWE-bench Verified**。
- **基线**：GRPO 及多数相关方法（ARPO 等），统一 rollout 预算。
- **骨干**：深度研究智能体基于 **Qwen3.5-9B**。

### 主要结果
- **SOTA**：基于 Qwen3.5-9B 的深度研究智能体在 **BrowseComp 达 57.9%**，创 sub-10B 模型新 SOTA。
- **全面领先**：在相同 rollout 预算下，FocalRL 在 BrowseComp、GAIA、SWE-bench Verified 上均超越 GRPO 与大多数相关方法。

![[2612.37570_fig1.png|600]]

> 图1：FocalRL 在深度研究与软件工程上的性能。

![[2612.37570_fig7.png|600]]

> 图7：FocalRL 与 GRPO 的训练奖励动态（骨干为 SFT 微调后的模型）。

### 实验严谨性
- 策略梯度分析（理论）+ 价值分析（图 2）双重支撑"关键错误集中"这一前提假设。
- 与 ARPO 等基于分支的信用分配方法做了直接对比（图 4、图 6 案例研究）。

## 深度分析

### 研究价值
1. **把信用分配从"全轨迹细粒度"降维到"关键动作聚焦"**：利用长时域任务错误稀疏的特点，用极小的额外代价拿到动作级信用。
2. **过程监督自动化**：locator 生成的 rubric 相当于自动的过程奖励，摆脱了人工标注过程监督（PRM）的昂贵成本。
3. **工程价值突出**：sub-10B 模型在 BrowseComp 达 57.9%，展示了"小模型 + 好算法"在大智能体任务上的竞争力。

### 局限性
- locator 的定位质量是关键瓶颈：若定位错误，局部修复可能把监督带偏（论文未充分讨论定位失败的影响）。
- 实验集中在 search/coding 域，未覆盖多轮工具调用、GUI 操作等更异构的智能体环境。

### 未来工作
- 把 FocalRL 扩展到多模态智能体（VLM agent）与真实世界工具调用。
- 研究 locator 与修复采样的自适应预算分配。

## 相关论文对比
| 方法 | 信用分配粒度 | 过程监督来源 |
|---|---|---|
| GRPO | 轨迹级 | 无（outcome only） |
| ARPO | 基于熵分支 | 无 |
| PRM/过程奖励 | 动作级 | 人工标注 |
| **FocalRL** | **关键动作聚焦（局部）** | **自动 rubric（locator）** |

## 结论
FocalRL 通过"定位关键错误 → 生成修复 rubric → 局部有界 continuation 采样 → 局部/全轨迹混合优化"，在几乎不增加 rollout 预算的情况下，为超长时域 LLM 智能体提供了动作级信用分配。它让 Qwen3.5-9B 在 BrowseComp 上达到 57.9%（sub-10B SOTA），并在 GAIA、SWE-bench Verified 上全面超越 GRPO，为长时域 agentic RL 的信用分配难题提供了优雅而实用的解法。
