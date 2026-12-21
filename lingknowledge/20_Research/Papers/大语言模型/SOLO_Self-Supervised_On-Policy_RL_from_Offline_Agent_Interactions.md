---
date: "2026-12-21"
paper_id: "arXiv:2612.31328"
title: "SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions"
authors: "Ethan Mendes, Syrine Belakaria, Alan Ritter, Jennifer Neville, Jihoon Tack"
domain: "大语言模型"
tags:
  - 论文笔记
  - 强化学习
  - LLM-Agent
  - 自监督学习
  - 离线学习
quality_score: "8.5/10"
related_papers: []
created: "2026-12-21"
updated: "2026-12-21"
status: analyzed
---

# SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions

## 核心信息
- **论文ID**：arXiv:2612.31328
- **作者**：Ethan Mendes, Syrine Belakaria, Alan Ritter, Jennifer Neville, Jihoon Tack
- **机构**：Microsoft Research / Georgia Institute of Technology
- **发布时间**：2026-12-18
- **会议/期刊**：arXiv 预印本（cs.LG / cs.AI / cs.CL）
- **链接**：[arXiv](https://arxiv.org/abs/2612.31328) | [PDF](https://arxiv.org/pdf/2612.31328)
- **引用**：--

## 摘要翻译

### 英文摘要
Online reinforcement learning (RL) has driven progress in large language model (LLM) agents, but building and running RL environments that faithfully simulate real-world workflows has become a bottleneck. We propose SOLO, a framework for on-policy RL from recorded interactions (i.e., offline trajectories) without building or simulating such environments. Our key idea is to turn offline trajectories into self-supervised tasks that train agents to reason about how actions play out in the environment. Specifically, we replace random actions or observations with plausible alternatives and reward the policy for identifying them in a single response. Across agent benchmarks, SOLO outperforms behavior cloning and world modeling baselines and provides an effective initialization for online RL. More importantly, SOLO achieves large gains on tasks harder than those seen in training and transfers to a new task in the same environment, where behavior cloning collapses, suggesting that learning to reason about environment dynamics helps agents generalize beyond their training data. Finally, being on-policy, SOLO avoids the forgetting of behavior cloning when learning new domains sequentially.

### 中文翻译
在线强化学习（RL）推动了 LLM 智能体的进展，但构建和运行能忠实模拟真实工作流的 RL 环境已成为瓶颈。本文提出 **SOLO**，一个**无需构建或模拟环境、直接从记录交互（即离线轨迹）进行 on-policy RL** 的框架。核心思想是把离线轨迹转化为自监督任务，训练智能体推理"动作在环境中如何产生后果"。具体地，用合理替代项替换随机选择的动作或观测，并奖励策略在单次响应中识别出被替换的位置。在多个智能体基准上，SOLO 超越行为克隆（BC）与世界建模（WM）基线，并为后续在线 RL 提供有效初始化。更重要的是，SOLO 在比训练更难的任务上取得大幅提升，并能迁移到同环境的全新任务（BC 会崩溃），说明"学习推理环境动态"有助于泛化到训练数据之外。此外，由于 SOLO 是 on-policy，它在顺序学习新领域时能避免 BC 的灾难性遗忘。

### 核心要点提炼
- **研究背景**：LLM 智能体依赖在线 RL 攀爬性能，但构建高保真 RL 环境昂贵、有 sim-to-real 差距、奖励稀疏。
- **研究动机**：能否直接从部署产生的离线轨迹学习，而无需构建/运行环境？
- **核心方法**：SOLO 借鉴 ELECTRA 判别式预训练，把离线轨迹变成"识别被替换动作/观测"的自监督任务，用 on-policy RL 优化。
- **主要结果**：在 WebShop、Sokoban、Terminal-Bench 上超越 BC / BC+WM，在更难任务与新任务上泛化显著，且无灾难性遗忘。

## 研究背景与动机

### 领域现状
LLM 智能体在软件工程、终端使用、计算机使用等任务上的进展，普遍遵循"先构建反映目标任务的 RL 环境、再用 PPO/GRPO 等在线 RL 算法训练"的配方。但现实环境构建有三大痛点：①**成本高**——单个高保真环境可达数十万美元，且要保证任务可验证、无 bug、抗 reward hacking；②**sim-to-real 差距**——基准任务常与实际使用方式不符；③**奖励稀疏**——长程多步 rollout 的奖励往往只在终点给出，且在线 RL 需维护数千个沙箱。

### 现有方法的局限性
1. **环境构建瓶颈**：构建/运行环境是主要瓶颈，成本与难度随工作流变长而陡增。
2. **行为克隆局限**：离线轨迹的行为策略可能未知、与当前策略差异大，BC 模仿差异大的策略难以学习。
3. **BC 会遗忘**：BC 用负对数似然损失，顺序学习新领域时会灾难性遗忘。

### 研究动机
离线轨迹是部署的副产品（如编码智能体在用户终端中的命令日志），无需奖励函数、验证器或沙箱即可收集。能否从这些轨迹中学习"环境动态"，从而既避开环境构建成本，又捕捉难以仿真的真实工作流？

## 研究问题

核心研究问题：**能否把离线智能体交互轨迹转化为可验证的自监督任务，使 LLM 智能体在不构建/运行环境的情况下进行 on-policy RL，并提升跨任务泛化能力？**

## 方法概述

### 核心思想
SOLO 受 ELECTRA 判别式预训练启发：给定离线轨迹 τ = (p, a_0, o_1, …, o_T, r)，固定任务提示 p 和终点观测 o_T，对每个动作位置和中间观测位置以概率 α 独立抽样决定是否替换；替换时从轨迹内部**不放回地**采样"内容不同但格式/风格一致"的合理替代项。策略被要求在一个响应中推理并预测每个位置的"原始/被替换"标签 y，奖励为**精确匹配**（ŷ = y 时 +1，否则 0）。由于 y 由构造可知，策略可以在**不与环境交互**的情况下对自己的响应做 on-policy RL。

### 方法框架

#### 整体架构

![[2612.31328_fig1.png|600]]

> 图 1：SOLO 概览——（上）SOLO 将离线轨迹中的部分动作/观测替换为合理替代项，用 on-policy RL 训练策略推理被破坏的轨迹并识别替换位置；（下）在 Sokoban（更难谜题）与 Terminal-Bench 2.1 上，SOLO 相对 BC / 在线 RL 的泛化、扩展与学习效率优势。

#### 关键步骤
1. **构造自监督任务**：以概率 α 随机替换动作/观测，替换项从轨迹内部不放回采样，保证格式风格一致；记录真实标签 y（原始/被替换）。
2. **advantage conditioning**：prompt q 含被破坏轨迹 τ̂，并条件化于原始轨迹的终点奖励 r，使策略也能从失败轨迹中学习"为何失败"。
3. **单步 on-policy RL**：策略对 (q, r) 采样单步 rollout (z, ŷ)，奖励为 ŷ 与 y 的精确匹配 r_SSL = 1[ŷ=y]；用 GRPO/DAPO 优化，最大化期望奖励。
4. **课程学习**：对长轨迹领域按长度递增排序；若某任务的 rollout 奖励全 0 或全 1（组内标准差为 0），则移回队列尾部重新采样。

### 关键设计点
- **双向推理**：替换检测迫使策略同时利用前文与后文判断某动作/观测是否契合上下文，促进对环境动态的因果理解。
- **避免额外数据**：无需合成数据生成或精心过滤提示，替换项直接来自轨迹本身。
- **评估时条件化**：评估时 prompt 为"生成通向成功轨迹的动作"（r=1 条件化）。

## 关键创新
1. **免环境在线 RL**：把"从离线轨迹学环境动态"与"on-policy RL"结合，摆脱环境构建/运行瓶颈。
2. **ELECTRA 式自监督任务迁移到轨迹**：用"替换检测"这一可验证二分类任务替代奖励函数，无需任务成功信号，成功与失败轨迹都能用。
3. **反遗忘 + 好初始化**：on-policy 天然避免 BC 的灾难性遗忘，且可作为在线 RL 的有效初始化。

## 实验结果
- **更难任务泛化（RQ1）**：Sokoban 上 SOLO 相对最优 BC 基线的领先从 medium（3 箱）的 +23.3 点扩到 hard（4 箱）+33.0 点、very hard（5 箱）+37.0 点；BC/BC+WM 随难度提升性能骤降。
- **新任务/新环境迁移**：WebShop 购物→导航任务上，SOLO 是唯一从 56.6%→66.8% 提升的方法，BC 掉到 0.0%、BC+WM 掉到 35.8%；跨到 Terminal-Bench Lite 亦然。
- **在线 RL 初始化（RQ2）**：SOLO 初始化在线 RL 比从 base model 初始化更快、最终性能更高（Sokoban 上 2.1× 更快）。
- **弱监督（RQ3）**：无需教师推理、可从失败轨迹学习。
- **扩展性（RQ4）**：随模型规模（Qwen-9B/27B、gpt-oss-20B）与 test-time compute 提升。

## 深度分析

### 优点
1. **痛点直击**：精准命中"环境构建是瓶颈"这一行业真实痛点，方案价值高、落地门槛低（只需离线日志）。
2. **方法优雅**：把 ELECTRA 判别思想迁移到轨迹层面，任务构造简洁、可验证、无需奖励函数，成功与失败数据都能利用。
3. **泛化证据扎实**：跨难度、跨任务、跨环境三重泛化实验设计严谨，且对比了 BC/BC+WM/蒸馏等多种基线。

### 局限
1. **精确匹配奖励偏严**：对长轨迹，精确匹配早期几乎全为 0，需依赖课程学习，可能限制了更复杂长程场景的样本效率。
2. **替换检测 vs 真实决策的鸿沟**："识别替换"这一代理任务与"做出正确动作"之间存在 gap，尽管论文通过泛化实验间接论证了迁移性。
3. **基准规模有限**：主要验证于 WebShop、Sokoban、Terminal-Bench，尚未在更真实、开放的企业级工作流上验证。

### 与大语言模型领域的关系
本文属于"LLM 智能体的 RL 训练范式"路线，是 GRPO/DAPO 在线 RL 配方（DeepSeek-R1、Kimi K 系列）之外的一条重要补充路径——用自监督替代环境构建。它与 [[Can_LLMs_Plan_Without_PDDL_Post-Training|LLM 规划训练]]、[[History-Aware_and_Scope-Constrained_Skill_Evolution_for_Coding_Agents|编码智能体技能演化]] 等工作共同指向"降低智能体训练对环境的依赖"。在自监督思想来源上直接承接 ELECTRA，在 advantage conditioning 上承接离线 RL 早期工作。

## 个人评价
一篇思想简洁、动机扎实的智能体训练方法工作：用"替换检测"这一自监督代理任务打通"离线轨迹 → on-policy RL"的路径，三重泛化实验 + 反遗忘特性都很有说服力。泛化结果（BC 崩溃而 SOLO 不崩）是本文最亮眼、也最能体现"学动态而非学模仿"的实证。值得关注其在更真实长程工作流上的后续验证。

**综合评分：8.5/10**（痛点精准、方法优雅、泛化证据强，但代理任务与真实决策的 gap 及更大规模验证待补）
