---
date: "2026-12-13"
paper_id: "arXiv:2612.16984"
title: "Can Coding Agents Build Search Engines?"
authors: "Jianlyu Chen, Bingyu Yan, Haoran Jin, Niklas Muennighoff, Jianjin Zhang, Nan Wang, Jiahao Wang, Lei Xiong, Siqi Bao, Chaozhuo Li, Qiwei Ye, Defu Lian, Zheng Liu"
domain: "大语言模型"
tags:
  - 论文笔记
  - 智能体
  - 编码智能体
  - 搜索引擎
  - 基准
  - 检索增强生成
quality_score: "8.4/10"
created: "2026-12-13"
updated: "2026-12-13"
status: analyzed
---

# Can Coding Agents Build Search Engines?

## 核心信息
- **论文ID**：arXiv:2612.16984
- **作者**：Jianlyu Chen, Bingyu Yan, Haoran Jin, Niklas Muennighoff, Jianjin Zhang, Nan Wang, Jiahao Wang, Lei Xiong, Siqi Bao, Chaozhuo Li, Qiwei Ye, Defu Lian, Zheng Liu
- **机构**：--
- **发布时间**：2026-12-10
- **会议/期刊**：cs.IR / cs.AI / cs.CL（arXiv 预印本）
- **链接**：[arXiv](https://arxiv.org/abs/2612.16984) | [PDF](https://arxiv.org/pdf/2612.16984)
- **推荐评分**：8.4/10

## 摘要翻译

### 英文摘要
Can coding agents autonomously build effective and efficient search engines in real-world scenarios? To systematically investigate this question, we introduce Search-Engine Bench, the first benchmark for evaluating coding agents' capabilities in search engine development and optimization. Search-Engine Bench comprises 47 realistic tasks spanning the modern search stack, including building and optimizing search pipelines, training backbone models, and developing retrieval-augmented generation systems. Each task separates interactive development on public validation data from isolated evaluation on private held-out queries. We further evaluate representative proprietary and open-weight LLMs paired with widely used coding-agent harnesses. Our experimental results show that, although coding agents can produce executable solutions on most runs, substantial limitations remain in adapting to task-specific requirements, balancing search quality against latency and resource constraints, effectively leveraging validation feedback, and generalizing to unseen queries. These findings highlight key directions for advancing coding agents in autonomous search engine development. We publicly release the complete benchmark data and evaluation toolkit to facilitate future research, and welcome community contributions to continuously expand the benchmark.

### 中文翻译
编码智能体能否在真实场景中自主构建出「有效且高效」的搜索引擎？为系统研究这一问题，作者提出了 **Search-Engine Bench**——首个用于评估编码智能体在搜索引擎开发与优化方面能力的基准。该基准包含 47 个真实任务，覆盖现代搜索技术栈，包括构建与优化搜索管道、训练骨干模型、以及开发检索增强生成（RAG）系统。每个任务都将「基于公开验证数据的交互式开发」与「基于私有留出查询的隔离评估」严格分离。作者进一步评估了有代表性的专有与开源大语言模型（LLM），并搭配广泛使用的编码智能体 harness。实验结果表明：尽管编码智能体在大多数运行中能产出可执行的方案，但在「适配任务特定需求」「平衡搜索质量与延迟/资源约束」「有效利用验证反馈」「泛化到未见查询」等方面仍存在显著局限。这些发现指明了推进编码智能体自主开发搜索引擎的关键方向。作者公开了完整的基准数据与评估工具包，并欢迎社区持续扩充该基准。

### 核心要点提炼
- **研究背景**：编码智能体（coding agent）在写代码、修 bug、跑基准上能力突飞猛进，但能否「端到端」自主构建真实系统（如搜索引擎）仍是开放问题。
- **研究动机**：缺乏一个系统、可隔离评估的基准来度量编码智能体在「搜索系统开发」这一复杂工程任务上的真实能力边界。
- **核心方法**：构建 Search-Engine Bench（47 个任务、覆盖现代搜索栈），用「公开验证 / 私有留出」分离式评估杜绝过拟合。
- **主要结果**：编码智能体能产出可执行方案，但在需求适配、质量-延迟权衡、验证反馈利用、域外泛化上仍有明显短板。
- **研究意义**：首次为「自主搜索引擎开发」提供可量化的评测基准，并厘清当前能力的真实边界与改进方向。

## 研究背景与动机

### 领域现状
编码智能体（coding agents）通过 LLM 与工具/harness 的结合，已在软件工程任务（代码生成、缺陷修复、单测生成）中展现出接近或超越人类工程师的表现。与此同时，搜索与检索系统（搜索引擎、RAG 管道、排序与召回模型）是工程复杂度极高、质量与延迟强耦合的真实系统。

### 现有方法的局限性
此前的评测大多聚焦在「单一功能点」（如单条 query 的排序、单次检索），或用固定数据集打分，难以反映「从零搭建一个可运行、可优化、可扩展的搜索系统」这一完整工程闭环。缺少一个能隔离验证集、防止过拟合、且覆盖现代搜索栈全链路的基准。

### 研究动机
作者希望回答一个朴素但关键的问题：当把「构建搜索引擎」交给编码智能体自主完成时，它究竟能做到什么程度？瓶颈在哪？为此需要一个系统性的评测框架。

## 研究问题

### 核心研究问题
编码智能体能否在真实场景中自主构建「有效且高效」的搜索引擎？其能力边界与主要短板在哪里？

## 方法概述

### 核心思想
用「任务制基准 + 公开/私有两阶段评估」的方式，把「自主开发搜索系统」拆解为可度量、可隔离、防过拟合的评测任务，从而系统刻画编码智能体的真实能力与短板。

### 方法框架

#### 整体架构
1. **任务设计**：47 个真实任务覆盖现代搜索栈三层——搜索管道构建与优化、骨干模型训练、RAG 系统开发。
2. **两阶段评估**：交互式开发阶段只暴露公开验证数据；最终在私有留出查询上做隔离评估，防止智能体「背答案」。
3. **模型与 harness 矩阵**：代表性的专有 + 开源 LLM 搭配广泛使用的 coding-agent harness，横向对比。

![[2612.16984_fig1.png|600]]

> 图1：Search-Engine Bench 的任务构成与评估流程示意图（嵌入图）。

#### 各模块详细说明

**模块1：搜索管道任务**
- **功能**：构建与优化搜索管道（召回、排序、索引等）。
- **评估点**：可执行性 + 在私有查询上的质量。

**模块2：骨干模型训练任务**
- **功能**：训练搜索相关的骨干模型。
- **评估点**：模型在留出集上的检索/排序效果。

**模块3：RAG 系统开发任务**
- **功能**：端到端开发检索增强生成系统。
- **评估点**：检索质量与生成质量的综合表现。

## 实验结果

### 实验目标
验证编码智能体能否自主构建搜索引擎，并定位其能力短板。

### 主要结果

#### 主实验发现
- **可执行性**：大多数运行中编码智能体能产出可执行方案。
- **短板一（需求适配）**：难以精确适配任务特定需求。
- **短板二（质量-延迟/资源权衡）**：难以在搜索质量与延迟、资源约束之间取得平衡。
- **短板三（验证反馈利用）**：未能有效利用验证阶段的反馈进行迭代优化。
- **短板四（泛化）**：在未见查询上的泛化能力不足。

### 结果分析
结果呈现一个清晰的「能做出来、但做不好」格局：编码智能体掌握了「写出可运行搜索系统」的工程能力，却在「贴合需求、权衡取舍、闭环优化、稳健泛化」这些真正决定系统价值的维度上暴露明显短板。这也意味着，自主搜索引擎开发仍有广阔的研究空间。

## 深度分析

### 研究价值评估

#### 理论贡献
- **贡献1**：提出首个面向「自主搜索引擎开发」的系统性基准 Search-Engine Bench。
  - 创新点：用公开验证 / 私有留出两阶段设计隔离过拟合，覆盖搜索栈全链路。
- **贡献2**：给出编码智能体在真实系统构建任务上的能力边界画像。
  - 影响范围：为 coding agent、检索系统、RAG 领域的研究者提供可复现的评测底座。

#### 实际应用价值
- **应用场景1**：搜索与检索团队的自动化工程辅助
  - 适用性：可作为评估「智能体能否接手搜索系统开发」的准入测试。
- **应用场景2**：RAG 系统自动搭建与优化
  - 潜在影响：推动智能体从「写代码」走向「搭建并维护真实系统」。

### 局限性与未来工作
- **局限性**：47 个任务的规模仍属初版，覆盖面与生态代表性有待扩展；「可执行」与「高质量」之间的度量仍需更细颗粒度。
- **未来工作**：持续扩充基准任务；引入更贴近生产的多约束（延迟、成本、可观测性）评估；探索让智能体更好地利用验证反馈的机制。
