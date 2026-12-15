---
date: "2026-12-15"
paper_id: "arXiv:2612.21234"
title: "PreMortem: Predicting the Payoff of Agentic Code Changes"
authors: "Shrey Pandit, Yang Li, Yiran Zhao, Jiayu Wang, Shafiq Joty"
domain: "大语言模型"
tags:
  - 论文笔记
  - 大语言模型
  - 智能体
  - 代码智能体
  - LLM-as-a-Judge
  - 自动实验
  - 性能工程
quality_score: "8.3/10"
created: "2026-12-15"
updated: "2026-12-15"
status: analyzed
---

# PreMortem: Predicting the Payoff of Agentic Code Changes

## 核心信息
- **论文ID**：arXiv:2612.21234
- **作者**：Shrey Pandit, Yang Li, Yiran Zhao, Jiayu Wang, Shafiq Joty
- **机构**：--
- **发布时间**：2026-12-13
- **会议/期刊**：arXiv 预印本（cs.AI / cs.CL / cs.LG）
- **链接**：[arXiv](https://arxiv.org/abs/2612.21234) | [PDF](https://arxiv.org/pdf/2612.21234)

## 摘要翻译

### 英文摘要
Autonomous coding and research agents improve programs through iterative experimentation, yet most proposed changes fail to improve the target metric. We investigate whether LLM judges can predict the outcomes of these changes before costly execution. We introduce PREMORTEM, comprising 448 changes proposed, planned, implemented, and evaluated by state-of-the-art agents across 62 tasks in performance engineering, machine learning, and GPU kernel optimization. We evaluate twelve LLM judges under pointwise, pairwise, and listwise protocols, with access to improvement ideas, implementation plans, or code diffs. Given plans, eleven judges perform above chance in pointwise prediction (within-task AUROC: 0.602-0.728). The two strongest outperform the agent's in-loop reviewer (0.609), which sees only ideas, but neither surpasses it when given the same information. Pairwise prediction proves harder: distinguishing gains from regressions yields accuracies of 0.608-0.649 with plans and up to 0.753 with diffs. Including near-ties further reduces accuracy to 0.514-0.575 with plans and at most 0.671 with diffs. We also uncover a systematic bias toward later changes: all twelve judges favor changes building on earlier accepted improvements, even when the earlier changes are better. Providing measured task history mitigates this bias for the three judges tested. Increased reasoning effort, web search, and unweighted judge ensembles yield no statistically significant improvements. Finally, using recorded execution times, we find that ranking five candidate plans or diffs fails to reduce time per successful improvement, while pointwise filtering helps only when replacement ideas are sufficiently cheap to generate. Together, these findings reveal both the promise and limitations of LLM judges for improving the efficiency of autonomous experimentation.

### 中文翻译
自主编码与研究智能体通过迭代实验改进程序，然而多数提议的改动并不能提升目标指标。本文研究 LLM 裁判能否在代价高昂的执行之前预测这些改动的结果。作者提出 PREMORTEM——包含由 SOTA 智能体在性能工程、机器学习与 GPU 内核优化三大类的 62 个任务上提出、规划、实现并评估的 448 项改动。作者在 pointwise、pairwise、listwise 三种协议下评估了 12 个 LLM 裁判，其可访问的信息分别是改进想法、实现计划或代码 diff。给定计划时，11 个裁判在 pointwise 预测上优于随机（任务内 AUROC：0.602–0.728）；最强的两个超过智能体自身的循环评审器（0.609，后者只看想法），但给定相同信息时无法超过它。pairwise 预测更难：区分增益与回退的准确率，给定计划时为 0.608–0.649，给定 diff 时最高 0.753。纳入接近平局后准确率进一步降到 0.514–0.575（计划）与最高 0.671（diff）。作者还发现一个系统性偏差——偏好后续改动：全部 12 个裁判都偏爱建立在早期已接受改进之上的改动，即使早期改动更好。提供实测任务历史可在受测的 3 个裁判上缓解该偏差。增加推理预算、联网搜索、未加权的裁判集成均无统计显著提升。最后，利用记录的实测执行时间，作者发现对 5 个候选计划/diff 排序并不能缩短每次成功改进的耗时，而 pointwise 过滤仅在替代想法足够廉价生成时才有帮助。综合来看，这些发现同时揭示了 LLM 裁判提升自主实验效率的前景与局限。

### 核心要点提炼
- **研究背景**：自主编码智能体靠反复实验改进程序，但多数改动失败，浪费算力。
- **研究动机**：若能在执行前预判改动收益，就能跳过无效实验、加速迭代。
- **核心方法**：PREMORTEM 基准（448 改动 × 62 任务）+ 12 个 LLM 裁判在三种协议下评测。
- **主要结果**：pointwise 显著优于随机（AUROC 0.60–0.73），但存在「偏好后续改动」的系统偏差；排序/集成/联网均无增益。
- **研究意义**：为「LLM 裁判能否为自主实验降本」提供了首个系统、可复现的量化答案。

## 研究背景与动机

### 领域现状
自主编码/研究智能体（SWE-agent 类、ML 优化 agent）已能端到端地「提出改动 → 实现 → 评估」循环迭代。瓶颈在于：每轮实验都要真实执行（编译、跑 benchmark、跑 GPU kernel），代价高，而多数改动其实不会提升指标。

### 现有方法的局限性
1. **循环内评审器信息不足**：智能体自带的 reviewer 往往只看「想法」，看不到实现计划或 diff，预测能力有限。
2. **缺少系统性评测**：此前没有量化「LLM 裁判到底能不能预测改动收益」的基准，也难以知道在什么协议/信息条件下最有用。

### 研究动机
如果 LLM 裁判能在执行前可靠地筛掉「注定失败」的改动，自主实验的吞吐就能显著提升。问题在于：这个直觉成立吗？在什么条件下成立？偏差又是什么？

## 研究问题

**核心研究问题**：LLM 裁判能否在真实执行之前预测自主编码智能体所提议改动的收益（提升/回退）？哪些协议、信息与偏差决定了它的可用性？

## 方法概述

### 核心思想
构建一个「改动结果可追溯」的基准 PREMORTEM（448 项真实改动，均有实测执行结果），让 12 个 LLM 裁判在 pointwise（单改打分）、pairwise（两两比较）、listwise（排序）三种协议下，分别基于「想法 / 计划 / diff」三种信息进行预测，再用真实执行结果检验其准确率、偏差与降本效果。

### 方法框架

#### 整体架构

![[2612.21234_fig1.png|800]]

> 图1：PREMORTEM 基准构建与三种裁判协议的评估流程。

#### 各模块详细说明

**模块1：基准构建（PREMORTEM）**
- **功能**：收集真实改动的「提议 → 规划 → 实现 → 评估」全过程。
- **规模**：448 项改动、62 个任务，覆盖性能工程 / 机器学习 / GPU 内核优化。
- **关键技术**：每个改动都配有实测执行结果（是否提升目标指标），作为裁判的 ground truth。

**模块2：LLM 裁判协议（Judge Protocols）**
- **功能**：让 12 个 LLM 裁判在不同协议下预测改动收益。
- **协议**：
  1. pointwise：对单个改动打分（是增益还是回退）。
  2. pairwise：比较两个改动的相对优劣。
  3. listwise：对一组候选改动排序。
- **信息条件**：仅想法 / 实现计划 / 代码 diff。

**模块3：偏差与降本分析**
- **功能**：识别裁判的系统性偏差，并检验其是否真的能缩短「每次成功改进」的耗时。
- **关键技术**：基于记录的实测执行时间，模拟不同裁判辅助策略的端到端效率。

### 方法架构图
核心是一条「真实改动数据集 → 多协议裁判预测 → 对照实测结果」的评测链路（见上图）。它与普通「LLM-as-a-Judge」论文的区别在于：ground truth 是**真实执行代价**，而非人类偏好标注。

## 实验结果

### 实验目标
量化 LLM 裁判预测改动收益的准确率、偏差与端到端降本效果。

### 主要结果
- **pointwise（给定计划）**：11/12 裁判优于随机，任务内 AUROC 0.602–0.728；最强两个超过智能体自身循环评审器（0.609，仅看想法）。
- **pairwise**：区分增益/回退准确率 0.608–0.649（计划）、最高 0.753（diff）；纳入近平局后降到 0.514–0.575（计划）、最高 0.671（diff）。
- **系统偏差**：全部 12 裁判都「偏好后续改动」（建立在早期已接受改进之上），即使早期改动更优；提供实测任务历史可缓解。
- **无效的增强**：增加推理预算、联网搜索、未加权集成均无统计显著提升。
- **端到端降本**：对 5 个候选排序不能缩短成功改进耗时；pointwise 过滤仅在替代想法足够廉价生成时才有帮助。

## 深度分析

### 研究价值评估
- **理论贡献**：为「LLM 裁判辅助自主实验」提供了一个带真实执行 ground truth 的基准，并系统刻画了协议、信息、偏差三大维度。
- **实际应用**：直接指导自主编码/ML 优化 agent 的设计——是否该引入执行前过滤、用什么信息、何时值得。
- **领域影响**：冷静而严谨地给「LLM-as-a-Judge 能省算力」的热门叙事泼了必要的冷水，指出其适用边界。

### 局限性
- 基准规模（448 改动）相对有限，任务类型集中在性能工程/ML/GPU kernel 三类。
- 12 个裁判的具体模型族与版本未在摘要中说明。
- 结论对「替代改动生成成本」高度敏感，不同 agent 的成本结构下结论可能变化。

### 未来工作
- 扩充任务类型与改动规模，提升基准生态位。
- 设计能显式消解「偏好后续改动」偏差的裁判或训练方案。
- 探索在真实 agent 循环中在线部署裁判的闭环收益。

### 与相关工作对比
- **vs 循环内评审器**：指出只看「想法」的评审器预测能力有限，给定「计划/diff」才能提升，但信息对齐后优势消失。
- **vs 一般 LLM-as-a-Judge 工作**：用真实执行结果而非偏好标注做 ground truth，结论更可信。
- 相关笔记：[[LLM-as-a-Judge|LLM-as-a-Judge]]、[[自主编码智能体|Autonomous Coding Agent]]
