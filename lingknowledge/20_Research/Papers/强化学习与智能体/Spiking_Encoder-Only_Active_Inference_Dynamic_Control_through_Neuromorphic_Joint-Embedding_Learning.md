---
date: "2027-01-01"
paper_id: "arXiv:2612.49355"
title: "Spiking Encoder-Only Active Inference: Dynamic Control through Neuromorphic Joint-Embedding Learning"
authors: "Viet Dung Nguyen, Alexander Ororbia"
domain: "强化学习与智能体"
tags:
  - 论文笔记
  - 脉冲神经网络
  - 主动推理
  - 神经形态计算
  - 自监督学习
  - 世界模型
  - 强化学习
quality_score: "9.07/10"
created: "2027-01-01"
updated: "2027-01-01"
status: analyzed
---

# Spiking Encoder-Only Active Inference: Dynamic Control through Neuromorphic Joint-Embedding Learning

## 核心信息
- **论文ID**：arXiv:2612.49355
- **作者**：Viet Dung Nguyen, Alexander Ororbia
- **机构**：罗切斯特理工学院（Rochester Institute of Technology）
- **发布时间**：2026-12-30
- **类别**：cs.NE, cs.AI, cs.LG, cs.RO
- **链接**：[arXiv](https://arxiv.org/abs/2612.49355) | [PDF](https://arxiv.org/pdf/2612.49355)
- **引用**：--

## 摘要翻译

### 英文摘要

In this work, we develop and study a novel instantiation of active inference in the context of neuromorphic computing; concretely, we propose the framework for what we call spiking active inference (Sp-AIF). Our computational formulation provides an important starting point for how to design an effective, more neurobiologically-plausible cognitive control system purely in the context of pulse-based transmission. Utilizing modern practical modeling tools from spiking neural networks and self-supervised learning, we demonstrate, using surrogate gradient-descent, how an active inference neuronal circuit can adapt from the ground-up, without model-transfer or distillation, i.e., it learns and conducts inference purely through spike trains while balancing the core dual objectives of epistemic foraging (an information gain-based form of intelligence exploration) and a prior preference (to provide an instrumental task-specific signal). Notably, we also develop our Sp-AIF framework to focus on self-supervised, encoder-only (joint-embedding) centric learning -- this means that our active inference circuit does not require learning a generative (decoder) model of raw sensory input and instead focuses on extracting high-level, parsimonious features that support (world) model-based reinforcement learning. We examine the efficacy of Sp-AIF on the Mujoco physics simulation platform, which includes varied robotic control tasks.

### 中文翻译

本文在神经形态计算（neuromorphic computing）的语境下，开发并研究了一种主动推理（active inference）的新实例化；具体而言，我们提出了所谓的脉冲主动推理（Sp-AIF）框架。我们的计算表述为"如何纯在脉冲传输的语境下设计一个高效、更符合神经生物学真实的认知控制系统"提供了一个重要的起点。借助脉冲神经网络与现代自监督学习中的实用建模工具，我们用代理梯度下降（surrogate gradient-descent）展示了主动推理神经元回路能够**从头开始自适应**，无需模型迁移或蒸馏——即它纯粹通过脉冲序列进行学习与推理，同时平衡两个核心双重目标：**认识性觅食**（epistemic foraging，一种基于信息增益的智能探索形式）与**先验偏好**（prior preference，提供工具性的任务特定信号）。值得注意的是，我们还将 Sp-AIF 框架聚焦于**自监督、仅编码器（联合嵌入）**的学习——这意味着我们的主动推理回路不需要学习原始感官输入的生成式（解码器）模型，而是专注于提取支撑（世界）模型强化学习的高层、简约特征。我们在 MuJoCo 物理仿真平台上检验了 Sp-AIF 的效力，涵盖多种机器人控制任务。

### 核心要点提炼
- **研究背景**：主动推理为认知控制提供贝叶斯大脑视角，但传统实现依赖生成式模型与连续值信号，难以落地神经形态硬件。
- **研究动机**：把主动推理迁移到脉冲神经网络，实现纯脉冲驱动的、神经生物学上更合理的认知控制。
- **核心方法**：Sp-AIF——脉冲主动推理，用仅编码器（联合嵌入）的自监督学习替代生成式解码器，平衡认识性觅食与先验偏好。
- **主要结果**：在 MuJoCo 多种机器人控制任务上验证了 Sp-AIF 的效力。
- **研究意义**：为神经形态认知控制系统提供了从零学习（无蒸馏/迁移）的可行起点。

## 研究背景与动机

### 领域现状
主动推理（Active Inference，AIF）是"贝叶斯大脑"假说的核心形式化，把感知、行动、学习统一为自由能最小化。它天然适合认知控制与自主智能体。与此同时，神经形态计算（用脉冲神经网络 SNN 实现类脑计算）在能效与实时性上具有优势，但 SNN 的训练长期受制于不可微脉冲。

### 现有方法的局限性
- **生成式假设**：传统 AIF 需要学习原始感官输入的生成式（解码器）模型，计算代价高、且对高维原始输入不必要。
- **模型迁移/蒸馏**：许多 SNN 方案依赖把预训练 ANN 迁移或蒸馏到脉冲域，无法"从零"学习。
- **连续值信号**：非脉冲实现偏离神经生物学的脉冲传输机制，难以直接映射到神经形态硬件。

### 研究动机
能否设计一个**纯脉冲驱动、从零学习、无需生成式解码器**的主动推理回路？这需要：(1) 用代理梯度训练 SNN；(2) 用自监督联合嵌入替代生成式重建目标；(3) 在脉冲域同时平衡探索（认识性觅食）与任务（先验偏好）。

## 研究问题

### 核心研究问题
如何在不依赖模型迁移/蒸馏、不学习生成式解码器的前提下，纯以脉冲序列实现主动推理，使其能自主完成探索-利用的平衡并支撑基于世界模型的强化学习控制？

## 方法概述

### 核心思想
把主动推理的"自由能最小化"目标改写为**认识性觅食（信息增益）+ 先验偏好（任务信号）**两个可微项，用 SNN 代理梯度训练实现；并用**仅编码器（联合嵌入）**的自监督目标替代生成式重建，使回路专注于提取支撑世界模型的高层特征。

### 方法框架

#### 整体架构
![[2612.49355_architectures.png|700]]

> 图：Sp-AIF 的整体架构。脉冲编码器提取高层特征，联合嵌入目标提供自监督信号；主动推理回路在脉冲域平衡认识性觅食与先验偏好，输出控制信号。

核心组件：

1. **脉冲编码器（spiking encoder）**：以联合嵌入（joint-embedding）方式做自监督学习，提取高层、简约特征，不重建原始感官输入。
2. **主动推理回路**：在脉冲域最小化自由能，拆分为：
   - **认识性觅食**：基于信息增益的探索项，驱动智能体前往能降低不确定性的区域。
   - **先验偏好**：任务特定的工具性信号，驱动智能体达成目标。
3. **代理梯度下降**：用 surrogate gradient 训练不可微的脉冲神经元，使整个回路可从零端到端自适应。

![[2612.49355_spiking_dynamics.png|700]]

> 图：脉冲动力学示意，展示 Sp-AIF 回路中脉冲序列的生成与信息传递。

## 关键创新
- **纯脉冲主动推理（Sp-AIF）**：首次把主动推理完整实例化到脉冲神经网络，无需模型迁移或蒸馏，从零学习。
- **仅编码器（联合嵌入）学习**：摒弃生成式解码器，降低计算与建模负担，聚焦高层特征。
- **认识性觅食 + 先验偏好**：在脉冲域统一探索与任务两个目标，契合贝叶斯大脑的探索-利用平衡。
- **神经生物学可落地性**：纯脉冲传输可直接映射到神经形态硬件。

## 实验结果

### 实验设置
- **平台**：MuJoCo 物理仿真，涵盖多种机器人控制任务。
- **训练**：代理梯度下降，从零学习（无模型迁移/蒸馏）。

### 关键结果
- Sp-AIF 在多种 MuJoCo 机器人控制任务上表现出效力，验证了脉冲主动推理回路能够从零自适应并完成控制。
- 仅编码器（联合嵌入）目标足以支撑基于世界模型的强化学习，无需生成式重建。

## 深度分析

### 研究价值
- **理论**：把主动推理、脉冲神经网络、自监督联合嵌入三者打通，为"神经形态认知控制"提供了从零学习的理论起点。
- **实践**：纯脉冲实现可直接迁移到低功耗神经形态芯片，对边缘智能体有现实意义。
- **简洁性**：去掉生成式解码器，显著简化了模型，同时保留世界模型式 RL 的能力。

### 局限性
- 实验限于 MuJoCo 仿真，尚未验证真实硬件上的能耗与鲁棒性。
- 摘要未给出与 SOTA 强化学习方法的定量对比，Sp-AIF 的绝对性能尚待更多基准检验。
- 认识性觅食与先验偏好之间的平衡权重（温度参数）的选择与敏感性未充分展开。

### 未来工作
- 部署到真实神经形态芯片（如 Loihi、SpiNNaker）验证能效收益。
- 扩展到更复杂的部分可观测控制任务与多智能体场景。
- 系统性对比脉冲主动推理与主流 model-based RL 的性能-能效权衡。

## 相关论文对比
- 对比 [[OpenLAM_A_Latent_Action_Foundation_Model_for_World_Modeling_and_Robot_Control|OpenLAM]]：OpenLAM 用连续潜在动作 + 大规模预训练做世界建模；Sp-AIF 走相反的神经形态路线，用脉冲与自监督联合嵌入，强调能效与神经生物学合理性。
- 对比 [[QMimic_Simple_and_Fast_Humanoid_Motion_Tracking_with_Model-Free_Off-Policy_Reinforcement_Learning|QMimic]]：QMimic 是 model-free 大规模 RL；Sp-AIF 是 model-based 的主动推理范式，两者在"是否需要世界模型"上形成对照。
- 在"神经形态 + 认知控制"这条研究路线上，本文填补了"主动推理如何落地到 SNN"的空白。
