---
date: "2026-12-14"
paper_id: "arXiv:2612.18577"
title: "Coordinating RL Agents through Scalable Inference-Time Search"
authors: "Daniel Rajaonarivonivelomanantsoa, Oussama Hidaoui, Refiloe Shabe, Noah De Nicola, Claude Formanek, Ruan de Kock, Sasha Abramowitz, Omayma Mahjoub, Arnol Fokam, Simon Du Toit, Asim Osman, Siddarth Singh, Ulrich Mbou Sob, Willie Brink, Arnu Pretorius, Felix Chalumeau"
domain: "强化学习与智能体"
tags:
  - 论文笔记
  - 强化学习与智能体
  - Multi-Agent-RL
  - Inference-Time-Search
  - MARL
quality_score: "9.8/10"
created: "2026-12-14"
updated: "2026-12-14"
status: analyzed
---

# Coordinating RL Agents through Scalable Inference-Time Search

## 核心信息

- **论文ID**：arXiv:2612.18577
- **作者**：Daniel Rajaonarivonivelomanantsoa, Oussama Hidaoui, Refiloe Shabe, Noah De Nicola, Claude Formanek, Ruan de Kock, Sasha Abramowitz, Omayma Mahjoub, Arnol Fokam, Simon Du Toit, Asim Osman, Siddarth Singh, Ulrich Mbou Sob, Willie Brink, Arnu Pretorius, Felix Chalumeau
- **机构**：--
- **发布时间**：2026-12-11
- **会议/期刊**：arXiv（cs.LG / cs.AI / cs.MA）
- **链接**：[arXiv](https://arxiv.org/abs/2612.18577) | [PDF](https://arxiv.org/pdf/2612.18577)
- **引用**：--

## 摘要翻译

### 英文摘要
> Multi-Agent Reinforcement Learning (MARL) is a powerful approach to large-scale systems control, such as power grids and traffic networks, where dozens to hundreds of agents must coordinate effectively. Furthermore, such systems often operate in digital or simulated settings, which allows for inference-time search to significantly improve upon zero-shot performance. A current leading approach in this setting is COMPASS, which builds a continuous family of policies conditioned on latent vectors that can be efficiently searched at test time, but requires all agents to share a single latent vector, limiting the space of reachable joint policies. We introduce ATLAS, a simple extension in which each agent conditions on its own latent vector while still optimising a joint objective. This expands the searchable policy space at negligible computational cost and requires no additional training. ATLAS consistently sets a new state-of-the-art on a benchmark of 14 scenarios across three environments, scaling to teams of up to 200 agents, widely out of distribution. Crucially, its lead sharpens with team size and compute, reaching up to a 45% performance gain at scale.

### 中文翻译
多智能体强化学习（MARL）是控制大规模系统（如电网、交通网络）的有力手段，其中几十到上百个智能体需要有效协同。此类系统常运行于数字或仿真环境，允许通过推理时搜索（inference-time search）显著提升零样本性能。当前该方向的前沿方法 COMPASS 构建了一个以隐向量为条件的连续策略族，可在测试时高效搜索，但要求所有智能体共享同一隐向量，限制了可达的联合策略空间。本文提出 ATLAS，一个简单扩展：每个智能体以各自的隐向量为条件，同时仍优化联合目标。这以几乎可忽略的计算代价扩展了可搜索策略空间，且无需额外训练。ATLAS 在跨 3 个环境的 14 个场景基准上持续刷新最优，可扩展到最多 200 个智能体的团队，且广泛地超出分布；其领先优势随团队规模与算力扩大而拉大，最高可达 45% 的性能提升。

### 核心要点提炼
- **研究背景**：MARL 在电网、交通等大规模系统控制中需要海量智能体协同，零样本策略难以覆盖所有联合策略空间。
- **研究动机**：COMPASS 的"全体共享单一隐向量"限制了可达的联合策略空间。
- **核心方法**：ATLAS 让每个智能体各自持有隐向量、仍优化联合目标，近乎零成本地扩大可搜索策略空间。
- **主要结果**：在 14 场景 × 3 环境上刷新 SOTA，可扩展到 200 智能体，规模越大领先越明显（最高 +45%）。

## 研究背景与动机

### 领域现状
大规模系统（电网调度、交通信号控制等）天然是多智能体问题，需要几十到上百个决策单元协同。当这些系统运行在可仿真/数字孪生环境中时，一个关键机会在于：训练结束后，可以在推理时对策略做**搜索**，以超越训练得到的零样本策略。

### 现有方法的局限性
COMPASS 为代表的推理时搜索方法，通过一个连续隐向量参数化策略族，在测试时对隐向量做搜索。但其设定要求**所有智能体共享同一个隐向量**，因此整个联合策略只能沿着单一自由度变化，大量需要"异质"协调的联合策略不可达，成为性能瓶颈。

### 研究动机
若能让每个智能体各自拥有独立的隐向量，联合策略空间将从"一维流形"扩展为"高维张量"，从而覆盖更多协调模式——关键挑战是：如何在几乎不增加算力、且无需重新训练的前提下做到这一点。

## 研究问题

### 核心研究问题
如何在**不增加额外训练**的前提下，以**可忽略的计算代价**扩展多智能体推理时搜索的可达策略空间，从而让更大规模的智能体团队获得更强的协调能力？

## 方法概述

### 核心思想
COMPASS 的"单隐向量"约束本质是把联合策略限制在一条曲线上；ATLAS 的洞见是：把单个隐向量"裂变"为**每个智能体一个隐向量**，即可让联合策略空间升维，而搜索本身仍可沿用原有的高效机制。由于每个智能体的隐向量仍共同优化一个联合目标，个体之间依然保持协调。

![[2612.18577_fig1.png|600]]

> 图1：ATLAS 与 COMPASS 的策略参数化对比示意——COMPASS 全体智能体共享一个隐向量，ATLAS 每个智能体各自条件于独立的隐向量，联合策略空间显著扩展。

### 方法框架

#### 整体架构
- **策略族参数化**：以"每智能体隐向量"为条件的连续策略族（COMPASS 的每智能体泛化）。
- **联合目标**：所有智能体的隐向量共同优化一个联合奖励/目标，保持协调而非各自为政。
- **推理时搜索**：测试时对每个智能体的隐向量做搜索（可沿用交叉熵法/进化策略等黑盒优化），无需梯度、无需重训。

#### 各模块详细说明

**模块1：每智能体隐向量条件化**
- **功能**：把"全体共享隐向量"扩展为"每智能体独立隐向量"。
- **输入**：每个智能体 $i$ 的隐向量 $z_i$。
- **输出**：智能体 $i$ 的策略 $\pi_{\theta_i}(\cdot \mid s, z_i)$。
- **处理流程**：保持训练好的策略网络不变，仅在推理时注入各自的 $z_i$。
- **关键技术**：与 COMPASS 一致的隐变量条件化，但按智能体解耦。

**模块2：联合目标下的搜索**
- **功能**：在测试时搜索最优的 $(z_1, z_2, \dots, z_N)$。
- **输入**：联合奖励信号（来自环境交互）。
- **输出**：一组使联合性能最优的隐向量配置。
- **关键技术**：黑盒优化器（如进化策略/交叉熵方法），支持大规模并行评估。

**模块3：可扩展性保证**
- **功能**：确保在智能体数量增大时算力开销几乎不随策略空间维度线性爆炸。
- **处理流程**：利用共享网络结构，隐向量注入不改变前向计算复杂度。

### 方法架构图

方法核心是隐向量参数化的解耦，架构示意见上文图1（每智能体独立隐向量 + 联合目标）。

## 实验结果

### 实验目标
验证 ATLAS 相对 COMPASS 与零样本基线，在多环境、多规模、分布外设置下的性能与可扩展性。

### 实验设置
- **基准**：14 个场景、3 个环境。
- **规模**：最多 200 个智能体的团队。
- **分布外**：广泛测试超出训练分布的配置。
- **基线**：COMPASS（共享隐向量）、零样本策略等。

### 主要结果
- ATLAS 在 14 场景 × 3 环境上**一致刷新 SOTA**。
- 性能领先随团队规模与算力扩大而**拉大**，最高达 **45%** 的性能增益。
- 额外计算代价几乎可忽略，且**无需任何额外训练**。

## 深度分析

### 研究价值评估
- **理论贡献**：澄清了"共享隐向量"这一隐含约束对可达联合策略空间的限制，并给出一个极小改动却有效的解耦方案。
- **实际应用**：电网、交通等可仿真的大规模多智能体系统可直接受益，无需重新训练即可在部署时提升协调能力。
- **领域影响**：为"推理时搜索 + MARL"这一方向提供了一条简单、可扩展、可复用的增强路径。

### 局限性
- 摘要未详述隐向量维度与智能体数量之间的耦合，当智能体数极多时每智能体隐向量的搜索维度仍可能带来压力。
- 依赖可仿真/数字孪生环境的"推理时可交互搜索"这一前提，真实物理系统受限。

### 未来工作
- 在更高维（数百~上千智能体）与更异构的智能体团队上验证。
- 将每智能体隐向量思想与更先进的搜索策略、层级协调结合。

### 与相关工作对比
- **COMPASS**：全体共享单一隐向量，可达策略空间受限；ATLAS 是对其最小化的每智能体泛化。
- 相比需要重训的协调方法，ATLAS 的"免训练 + 推理时搜索"路线部署成本更低、迁移更快。
