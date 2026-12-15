---
date: "2026-12-15"
paper_id: "arXiv:2612.20757"
title: "Beyond Uniform Rewards: Shaping Margins at Decision Boundaries for Group Relative Policy Optimization"
authors: "Wenhao Dong, Jiexiang Wang, Lirong Gao, Jinglei Chen, Sheng Guo, Xiao-Ping Zhang"
domain: "大语言模型"
tags:
  - 论文笔记
  - 大语言模型
  - RLVR
  - GRPO
  - 分类任务
  - 奖励设计
  - 课程学习
quality_score: "8.0/10"
created: "2026-12-15"
updated: "2026-12-15"
status: analyzed
---

# Beyond Uniform Rewards: Shaping Margins at Decision Boundaries for Group Relative Policy Optimization

## 核心信息
- **论文ID**：arXiv:2612.20757
- **作者**：Wenhao Dong, Jiexiang Wang, Lirong Gao, Jinglei Chen, Sheng Guo, Xiao-Ping Zhang
- **机构**：--
- **发布时间**：2026-12-13
- **会议/期刊**：arXiv 预印本（cs.LG / cs.AI / cs.CL）
- **链接**：[arXiv](https://arxiv.org/abs/2612.20757) | [PDF](https://arxiv.org/pdf/2612.20757)

## 摘要翻译

### 英文摘要
Reinforcement Learning with Verifiable Rewards (RLVR) has emerged as an effective paradigm for eliciting reasoning capabilities in large language models (LLMs), yet its application to classification tasks with limited label spaces remains challenging. Existing RLVR methods either rely on binary correctness rewards, which provide insufficient discrimination among trajectories, or leverage likelihood-based rewards that optimize absolute confidence while ignoring the competition among candidate labels. To address this issue, we propose MARPO, a Margin-Aware Relative Policy Optimization framework that aligns reward optimization with the inherent decision process of classification tasks by explicitly modeling the relative advantage between the gold label and its top incorrect label. Specifically, MARPO introduces a margin-aware reward based on length-normalized token-level likelihood differences and further employs a margin-aware curriculum learning strategy that dynamically prioritizes challenging samples near the decision boundary for optimization. Extensive experiments across diverse classification benchmarks demonstrate that MARPO consistently outperforms existing RLVR approaches, achieving substantial improvements over standard GRPO and strong baselines, and validating the effectiveness of decision-aligned reward design for improving LLM reasoning on classification tasks.

### 中文翻译
带可验证奖励的强化学习（RLVR）已成为激发大语言模型推理能力的有效范式，但其在标签空间有限的分类任务上的应用仍具挑战。现有 RLVR 方法要么依赖二元正确性奖励（对轨迹的区分度不足），要么使用基于似然的奖励（只优化绝对置信度、忽视候选标签之间的竞争）。为此，本文提出 MARPO，一种「边际感知的相对策略优化」框架，通过显式建模金标签与其最可能的错误标签之间的相对优势，使奖励优化与分类任务的内在决策过程对齐。具体地，MARPO 引入基于长度归一化 token 级似然差的边际感知奖励，并采用边际感知课程学习策略，动态优先优化靠近决策边界的困难样本。在多种分类基准上的大量实验表明，MARPO 一致优于现有 RLVR 方法，相比标准 GRPO 与强基线取得显著提升，验证了决策对齐式奖励设计对提升 LLM 分类任务推理能力的有效性。

### 核心要点提炼
- **研究背景**：RLVR 在推理任务上很成功，但迁移到分类任务时奖励信号设计粗糙。
- **研究动机**：二元正确性奖励「对/错」粒度过粗，基于似然的奖励忽略标签间竞争。
- **核心方法**：MARPO——用「金标签 vs 最可能错标签」的相对边际作为奖励，并配课程学习。
- **主要结果**：在多个分类基准上一致超过 GRPO 及强基线。
- **研究意义**：把奖励设计对齐到分类的决策过程（相对比较），而非绝对置信度。

## 研究背景与动机

### 领域现状
RLVR 通过可验证的奖励（答案对不对、程序能不能跑）为 LLM 提供稠密的优化信号，在数学、代码等推理任务上已经取代/增强 SFT 成为主流。但当任务从「生成自由形式推理链」转向「有固定标签空间的分类」时，可验证信号只剩「对/错」二元值，优化信号变得极稀疏。

### 现有方法的局限性
1. **二元正确性奖励**：所有「错误」轨迹拿到相同惩罚，无法区分「差一点就对的轨迹」与「完全离谱的轨迹」，浪费了决策边界的梯度信息。
2. **基于似然的奖励**：优化的是「绝对置信度」（如 log p(gold)），而分类的胜负取决于「gold 与最强错误标签的相对大小」，绝对置信度高并不等价于决策边界清晰。

### 研究动机
分类任务的核心是「在候选标签之间做出正确选择」，因此奖励应该编码**相对优势**而非绝对置信度，并特别强化那些「胜负难分」的边界样本。

## 研究问题

**核心研究问题**：如何设计一种与分类决策过程对齐的 RLVR 奖励，使 LLM 在标签空间有限的分类任务上稳定优于标准 GRPO？

## 方法概述

### 核心思想
把分类看成「金标签 $y^*$ 与其最可能的错误标签 $y^-$ 之间的竞争」。MARPO 的奖励不再奖励「对答案的绝对信心」，而是奖励「金标签相对最强错误标签的边际（margin）」，并让训练在边际最小的困难样本上「加练」。

### 方法框架

#### 整体架构

![[2612.20757_fig1.png|800]]

> 图1：MARPO 边际感知奖励与课程学习的整体流程示意。

#### 各模块详细说明

**模块1：边际感知奖励（Margin-Aware Reward）**
- **功能**：把「二元对错」扩展为「相对边际」。
- **处理流程**：
  1. 对每个分类样本，用长度归一化的 token 级似然计算金标签分数与各候选标签分数。
  2. 取「金标签分数 − 最强错误标签分数」作为边际。
  3. 以该边际构造奖励，使奖励与决策边界的相对优势成正比。
- **关键技术**：长度归一化，避免生成长度对似然的系统性偏置。

**模块2：边际感知课程学习（Margin-Aware Curriculum Learning）**
- **功能**：决定每个训练步「优先优化哪些样本」。
- **处理流程**：
  1. 依据边际大小把样本排序。
  2. 边际越小（越靠近决策边界、越「胜负难分」）的样本优先级越高。
  3. 训练中动态调整优先级，让模型把算力集中在最难分的样本上。
- **关键技术**：动态重加权，而非静态难例挖掘。

### 方法架构图
论文核心架构即「边际奖励 + 边际课程」两件套（见上图）；MARPO 复用标准 GRPO 的组内相对优化骨架，仅替换奖励信号与样本采样策略。

## 实验结果

### 实验目标
验证 MARPO 在多种分类基准上是否一致优于标准 GRPO 与强基线。

### 数据集与基线
- 在多种分类基准上进行评测（涵盖不同标签空间规模的分类任务）。
- 基线：标准 GRPO、基于似然的 RLVR 等方法。

### 主要结果
- MARPO 在多个分类基准上**一致**优于现有 RLVR 方法。
- 相比标准 GRPO 取得**显著提升**。
- 验证了「决策对齐的奖励设计」对分类任务推理能力的有效性。

> 注：论文未在此摘要中给出具体数值表，详细指标见原文实验部分。

## 深度分析

### 研究价值评估
- **理论贡献**：指出「分类 RLVR」的奖励信号应编码标签间的**相对竞争**而非绝对置信度，为奖励设计提供了一个清晰的原则（decision-aligned reward）。
- **实际应用**：直接可迁移到所有标签空间有限的分类/多项选择式评测（如 MMLU 风格的选项题、多选 QA），替换掉粗粒度的二元奖励。
- **领域影响**：与当前「用更精细奖励信号取代对/错」的趋势（如 process reward、margin-based reward）一致。

### 局限性
- 摘要未披露具体基准规模与指标数值，实验覆盖面和统计显著性需看原文。
- 仅针对分类任务，对自由形式生成任务（如代码、长文）的泛化性未说明。
- 「最强错误标签」的选取在标签空间巨大时可能引入近似误差。

### 未来工作
- 扩展到多标签、序列标注等更复杂分类结构。
- 与 process-level reward 结合，把边际奖励下沉到推理链的中间步骤。
- 在更大规模模型与更多领域验证稳健性。

### 与相关工作对比
- **vs 标准 GRPO**：GRPO 用组内相对比较 + 二元正确性奖励，MARPO 在奖励与采样上都做了「决策对齐」改造，属于对 GRPO 的定向增强。
- **vs 基于似然的 RLVR（如 likelihood/confidence reward）**：MARPO 明确反对「绝对置信度」优化，主张相对边际。
- 相关笔记：[[GRPO|GRPO]]、[[RLVR|RLVR]]
