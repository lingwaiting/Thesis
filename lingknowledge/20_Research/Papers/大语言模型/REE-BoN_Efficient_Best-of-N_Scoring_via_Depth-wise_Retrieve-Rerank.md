---
date: "2026-11-30"
paper_id: "arXiv:2611.37705"
title: "REE-BoN: Efficient Best-of-N Scoring via Depth-wise Retrieve-Rerank"
authors: "Tianyi Li, Aditya A. Ramesh, Nacime Bouziani, Jens Lehmann, Stefanos Laskaridis"
domain: "大语言模型"
tags:
  - 论文笔记
  - 大语言模型
  - 推理加速
  - Best-of-N
  - 奖励模型
quality_score: "8.0/10"
created: "2026-11-30"
updated: "2026-11-30"
status: analyzed
---

# REE-BoN: Efficient Best-of-N Scoring via Depth-wise Retrieve-Rerank

## 核心信息

- **论文ID**：arXiv:2611.37705
- **作者**：Tianyi Li, Aditya A. Ramesh, Nacime Bouziani, Jens Lehmann, Stefanos Laskaridis
- **机构**：--
- **发布时间**：2026-11-27
- **分类**：cs.CL / cs.AI / cs.LG
- **链接**：[arXiv](http://arxiv.org/abs/2611.37705) | [PDF](https://arxiv.org/pdf/2611.37705)

## 摘要翻译

### 英文摘要

Best-of-N selection scores N candidates with a reward model, requiring N full forward passes. Since intermediate transformer layers are known to carry rich task-relevant information, the authors ask whether early layers of a reward model can filter candidates before committing to full-depth evaluation. They propose REE-BoN, a "retrieve-rerank" pipeline along the depth axis of a reward model: shallow layers cheaply narrow the candidate set, and deeper layers discriminate among the shortlist. To make early layers reliable filters, they train lightweight exit heads on a frozen backbone with a margin-weighted multi-response Bradley-Terry loss. They jointly optimize which layers filter and how many candidates each keeps on a small calibration set, but also provide a zero-calibration alternative. With a default setting shared by all 20 configurations — spanning five reward models, two preference datasets and two policies — the pipeline cuts reward-model scoring FLOPs by 41% on average. In 17 of the 20 configurations, its selection quality is at most 1% below full depth, on a scale normalized between random and oracle selection. When savings are reinvested into additional candidates, the pipeline improves.

### 中文翻译

Best-of-N 选择用奖励模型对 N 个候选打分，需要 N 次完整前向传播。由于已知中间 Transformer 层承载丰富的任务相关信息，作者追问：奖励模型的浅层能否在投入完整深度评估之前就过滤候选？他们提出 REE-BoN，一条沿奖励模型「深度轴」展开的「检索-重排」流水线：浅层廉价地收窄候选集，深层在短名单中进行判别。为使浅层成为可靠过滤器，他们在冻结骨干上训练轻量退出头（exit head），采用带边距的多响应 Bradley-Terry 损失。他们在小型校准集上联合优化「哪些层负责过滤」与「每层保留多少候选」，同时也提供了零校准的替代方案。在一个被全部 20 种配置共享的默认设置下（覆盖 5 个奖励模型、2 个偏好数据集与 2 个策略），该流水线平均将奖励模型打分 FLOPs 削减 41%。在 20 个配置中的 17 个里，其选择质量与全深度相比最多仅低 1%（在随机与 oracle 选择之间归一化的尺度上）。当把节省的计算重新投入更多候选时，流水线性能进一步提升。

### 核心要点提炼

- **研究背景**：Best-of-N 采样成本高，每个候选都需要奖励模型完整前向传播
- **研究动机**：利用 Transformer 浅层信息，在早期过滤候选以降低打分计算量
- **核心方法**：沿奖励模型深度轴做「浅层检索 + 深层重排」，训练轻量退出头
- **主要结果**：平均削减 41% 打分 FLOPs，17/20 配置下选择质量几乎无损（≤1% 差距）
- **研究意义**：为 Best-of-N 推理提供了一个通用的、几乎无损的加速方案

## 研究背景与动机

Best-of-N（BoN）是 RLHF 后训练与推理阶段常用且有效的采样策略：用奖励模型对 N 个候选打分并选最优。其瓶颈在于计算量随 N 线性增长——每个候选都需一次完整前向传播。已有研究表明 Transformer 中间层已经蕴含丰富的任务相关信息，这启发作者：能否用浅层「先粗筛」，只在短名单上做「完整深度」的精确打分？

## 方法概述

### 核心思想

把奖励模型的**深度轴**当作「检索-重排」的两级结构：浅层 = 廉价的检索器（粗筛），深层 = 精确的重排器（精判），从而在不牺牲选择质量的前提下减少完整前向传播的次数。

### 方法框架

1. **轻量退出头（Exit Heads）**：在冻结的奖励模型骨干上，为浅层训练轻量退出头，输出对候选质量的早期估计
2. **训练损失**：带边距的多响应 Bradley-Terry 损失，使浅层排序与深层排序对齐
3. **层级与预算联合优化**：在小型校准集上自动决定「哪些层负责过滤」以及「每层保留多少候选」；同时提供零校准方案
4. **检索-重排执行**：浅层过滤候选 → 深层对短名单精确打分 → 选最优

![[multi_model_pareto_grid_page1.png|600]]

> 图：多模型配置下 REE-BoN 在「计算量削减 vs 选择质量」上的帕累托表现

## 实验结果

### 主要结果

- **平均削减 41%** 的奖励模型打分 FLOPs
- 在 **20 个配置中的 17 个**，选择质量与全深度相比差距 **≤1%**（随机-oracle 归一化尺度）
- 覆盖 **5 个奖励模型 × 2 个偏好数据集 × 2 个策略**，通用性强
- 当把节省的计算重新投入更多候选时，流水线性能**进一步提升**

## 深度分析

### 研究价值评估

- **理论贡献**：提出「沿模型深度轴做检索-重排」的通用范式，将推理加速与 BoN 采样结合
- **实际应用价值**：几乎无损地削减 BoN 打分成本，对高吞吐推理系统有直接价值
- **领域影响**：为「早期退出 + 奖励模型」方向提供了系统性的验证与默认配置

### 方法优势

- 通用性强：一个默认设置覆盖全部 20 个配置，无需逐任务调参
- 几乎无损：17/20 配置下质量损失 ≤1%
- 提供零校准方案，降低落地门槛

### 局限性

- 需要额外训练轻量退出头（尽管骨干冻结）
- 摘要未说明选择质量差异在非归一化绝对值上的表现，需查原文
- 主要针对 BoN 场景，对单候选直接打分场景收益有限

## 我的综合评价

### 价值评分

**8.0/10** - 实用、通用、几乎无损的 BoN 推理加速方案。

| 评分维度 | 分数 | 评分理由 |
|----------|------|----------|
| 创新性 | 7/10 | 沿深度轴的检索-重排视角新颖，但早期退出是已有方向 |
| 技术质量 | 8/10 | 方法清晰，联合优化与零校准方案完善 |
| 实验充分性 | 8/10 | 20 个配置覆盖充分 |
| 写作质量 | 8/10 | 论述清晰 |
| 实用性 | 9/10 | 直接降低 BoN 推理成本，工程价值高 |

> [!tip] 关键启示
> Transformer 的深度本身就可以被当作「多级检索」来利用：浅层粗筛、深层精判。这为「用计算换取候选质量」的 BoN 类方法提供了一个几乎无损的加速范式，值得在 RLHF 推理管线中考虑。

> [!success] 推荐指数
> ⭐⭐⭐⭐ 推荐阅读：适合关注推理加速、Best-of-N 采样、奖励模型工程的研究者。
