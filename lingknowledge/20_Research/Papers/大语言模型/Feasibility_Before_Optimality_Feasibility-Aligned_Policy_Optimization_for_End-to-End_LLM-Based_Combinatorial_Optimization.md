---
date: "2026-12-29"
paper_id: "arXiv:2612.43545"
title: "Feasibility Before Optimality: Feasibility-Aligned Policy Optimization for End-to-End LLM-Based Combinatorial Optimization"
authors: "Zikang Yu, Jinbiao Chen, Jiahai Wang, Jianpeng Zhou"
domain: "大语言模型"
tags:
  - 论文笔记
  - 大语言模型
  - 组合优化
  - 强化学习
  - GRPO
  - 策略优化
quality_score: "7.8/10"
created: "2026-12-29"
updated: "2026-12-29"
status: analyzed
---

# Feasibility Before Optimality: Feasibility-Aligned Policy Optimization for End-to-End LLM-Based Combinatorial Optimization

## 核心信息
- **论文ID**：arXiv:2612.43545
- **作者**：Zikang Yu, Jinbiao Chen, Jiahai Wang, Jianpeng Zhou
- **机构**：--
- **发布时间**：2026-12-27
- **分类**：cs.AI, cs.CL, cs.LG
- **链接**：[arXiv](https://arxiv.org/abs/2612.43545) | [PDF](https://arxiv.org/pdf/2612.43545)
- **代码**：https://github.com/yuzikang0/FAPO

## 摘要翻译

### 英文摘要
In combinatorial optimization (CO), constraints determine whether a solution is valid, while the objective evaluates quality among valid solutions. Recent work applies Group Relative Policy Optimization (GRPO) to fine-tune large language models (LLMs) to directly generate CO solutions. GRPO derives advantages from rewards normalized within each sampled group, and these advantages largely determine whether sampled solutions are reinforced or suppressed during policy optimization. However, combining feasibility and objective quality into a single reward and normalizing it jointly over feasible and infeasible samples can produce misaligned updates: feasible solutions may receive negative advantages, whereas infeasible ones may receive positive advantages. We propose Feasibility-Aligned Policy Optimization (FAPO), which separates feasible and infeasible samples into two advantage channels. FAPO assigns positive advantages to feasible solutions and negative advantages to infeasible ones, with objective quality and constraint-violation severity controlling their respective magnitudes. For groups with no feasible samples, FAPO further introduces feasible target augmentation, which repairs parseable infeasible outputs into evaluator-verified feasible targets and weights their training losses by structural overlap with the source outputs. Experiments on five NP-hard CO problems using a 7B-parameter LLM show that FAPO improves greedy-decoding feasibility over a matched GRPO baseline on all problems and attains 100% empirical feasibility on all five evaluated test sets under Best-of-8 decoding, while maintaining competitive objective quality. Code is available at https://github.com/yuzikang0/FAPO.

### 中文翻译
在组合优化（CO）中，约束决定了求解是否有效，而目标函数则在有效解之间评估优劣。近期工作将 Group Relative Policy Optimization（GRPO）用于微调大语言模型（LLM），使其直接生成组合优化问题的解。GRPO 通过对每个采样组内奖励做归一化来得到优势（advantage），这些优势在很大程度上决定了采样解在策略优化中是被强化还是被抑制。然而，把可行性与目标质量合并为单一奖励、并在可行与不可行样本上联合归一化，会产生错位的更新：可行解可能获得负优势，而不可行解反而获得正优势。本文提出 Feasibility-Aligned Policy Optimization（FAPO），将可行与不可行样本拆分为两个优势通道。FAPO 给可行解分配正优势、给不可行解分配负优势，其幅度分别由目标质量与约束违反程度控制。对于没有任何可行解的采样组，FAPO 进一步引入"可行目标增强"：把可解析的不可行输出修复为经评估器验证的可行目标，并按与源输出的结构重叠程度加权其训练损失。在 5 个 NP 难组合优化问题上用 7B 参数 LLM 的实验表明，FAPO 在所有问题上都提高了贪心解码的可行性，且在 Best-of-8 解码下五个测试集均达到 100% 经验可行性，同时保持有竞争力的目标质量。

### 核心要点提炼
- **研究背景**：用 GRPO 微调 LLM 直接生成组合优化解是热门方向，但 GRPO 的组内归一化可能带来可行/不可行的错位更新。
- **研究动机**：组合优化里"先可行、后最优"——不可行解在语义上无意义，把可行性与目标混为单一奖励会导致错误强化。
- **核心方法**：FAPO = 双优势通道（可行正优势 / 不可行负优势）+ 可行目标增强（无可行解组的修复）。
- **主要结果**：7B LLM 上，5 个 NP-hard 问题贪心解码可行性全面超越 GRPO 基线；Best-of-8 下五个测试集达 100% 可行性，目标质量保持竞争力。
- **研究意义**：提出一种面向约束满足的、更符合组合优化本质的 LLM 策略优化方法。

## 研究背景与动机

### 领域现状
LLM 在推理任务上的进步催生了"端到端"组合优化范式：直接让 LLM 生成解的序列（如旅行商 TSP 的节点顺序、装箱问题的分配），并用 RL（尤其是 GRPO）微调。GRPO 通过组内奖励归一化计算优势，无需单独的 critic，已成为 LLM 微调的主流选择。

### 现有方法的局限性
- GRPO 把"可行性 + 目标质量"合并为单一奖励并在整组内归一化，导致可行解与不可行解的优势方向可能被颠倒。
- 可行解若目标值低于组内均值，会被赋予负优势而被抑制；不可行解若"碰巧"目标值较高，可能被错误强化。
- 这一错位违背组合优化"约束优先"的本质。

### 研究动机
组合优化的首要前提是解必须满足约束；不可行解在目标值上再"好"也无意义。因此需要一种策略优化方法，在优势分配层面就把"可行性"与"目标质量"解耦，确保优化方向与约束语义一致。

## 研究问题

### 核心研究问题
如何修正 GRPO 在组合优化中的优势分配，使得：可行解始终被强化、不可行解始终被抑制，同时在无可行解的采样组中仍能提供有效训练信号，从而稳定提升 LLM 生成解的可行性并保持目标质量？

## 方法概述

### 核心思想
FAPO 的核心是"可行性优先于最优性"：把可行与不可行样本拆成两个独立的优势通道，各自独立归一化、独立赋号——可行解一律正优势、不可行解一律负优势，幅度分别由目标质量和约束违反程度控制。这样从根本上避免了两类样本的错位强化。

### 方法框架

#### 整体架构
```
LLM 采样组（含可行/不可行解）
        │
        ├── 可行样本 ──► 优势通道1（正优势，幅度 ∝ 目标质量）
        │
        └── 不可行样本 ──► 优势通道2（负优势，幅度 ∝ 约束违反程度）
                              │（无可行解时）
                              ▼
                     可行目标增强：修复 → 经评估器验证 → 按结构重叠加权
```

![[2612.43545_fig1.png|800]]

> 图1：FAPO 的整体框架示意——双优势通道与可行目标增强。

#### 各模块详细说明

**模块1：双优势通道（feasible / infeasible）**
- **功能**：把采样组按可行性拆分为两组，分别计算优势。
- **输入**：LLM 采样的解 + 可行性判定（评估器）。
- **输出**：可行解正优势、不可行解负优势。
- **关键技术**：组内独立归一化；正/负幅度分别由目标质量、约束违反程度控制。

**模块2：可行目标增强（feasible target augmentation）**
- **功能**：当采样组内没有任何可行解时，提供有效训练信号。
- **输入**：可解析的不可行输出。
- **输出**：修复为经评估器验证的可行目标。
- **关键技术**：对修复目标按"与源输出的结构重叠程度"加权训练损失，避免过度偏离原始采样分布。

**模块3：评估器与约束违反度量**
- **功能**：判定解是否可行、度量约束违反程度与目标质量。
- **作用**：为双通道分配与幅度控制提供信号。

## 实验结果

### 实验设置
- **模型**：7B 参数 LLM。
- **问题**：5 个 NP-hard 组合优化问题（测试集各 5 个）。
- **基线**：匹配设置的 GRPO。
- **解码**：贪心解码 + Best-of-8 解码。

### 主要结果
- **可行性**：FAPO 在所有 5 个问题上都提高了贪心解码的可行性（对比 GRPO 基线）。
- **Best-of-8**：五个评估测试集均达到 **100% 经验可行性**。
- **目标质量**：在保持竞争力的前提下实现上述可行性提升。

## 深度分析

### 研究价值评估

#### 理论贡献
- 明确指出 GRPO 在"可行性与目标联合归一化"时的错位更新问题，给出清晰的机制分析。
- 提出双优势通道的简洁解耦方案，把"约束优先"从启发式提升为优化目标层面的结构设计。
- 提出"可行目标增强"解决"无可行解组"的训练空洞问题。

#### 实际应用价值
- **应用场景1**：运筹/调度/路径规划等端到端 LLM 求解。
  - 优势：显著提升解的可行性，减少不可行输出。
  - 潜在影响：让 LLM 端到端求解更接近可部署。
- **应用场景2**：代码/结构化输出生成（带约束）。
  - 优势：通用的"可行性对齐"思想可迁移到带约束生成任务。

### 方法优势详解
- **语义正确**：正/负优势与可行/不可行严格对齐，杜绝错位强化。
- **实现简单**：仅需改动优势计算，不引入额外 critic 或复杂架构。
- **训练稳定**：无可行解组也有训练信号，缓解训练空洞。

### 局限性分析
- **依赖评估器**：可行性判定与约束违反度量需要可靠的评估器，迁移到新问题需重建。
- **7B 规模**：实验集中在 7B 模型，更大/更强模型上的表现待验证。
- **目标质量上限**：核心目标是可行性，极端约束下目标质量可能被牺牲。

### 适用性与场景分析
- **适用**：约束明确、可判定可行性的组合优化问题（TSP、装箱、调度等）。
- **不适用**：可行性难以自动判定的模糊/开放式生成任务。

## 技术路线定位

属于**LLM + 组合优化**的端到端求解路线，具体是对**GRPO 策略优化**的改进。与"奖励塑形（reward shaping）"与"约束满足 RL"相关，但特色在于在 advantage 层面解耦可行性，而非仅在奖励函数上做文章，位置更贴近约束满足与 LLM 推理的交汇点。

## 资源链接
- [arXiv](https://arxiv.org/abs/2612.43545)
- [PDF](https://arxiv.org/pdf/2612.43545)
- [代码](https://github.com/yuzikang0/FAPO)
