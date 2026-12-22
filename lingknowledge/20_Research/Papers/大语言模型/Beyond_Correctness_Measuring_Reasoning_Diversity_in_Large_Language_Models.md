---
date: "2026-12-22"
paper_id: "arXiv:2612.33618"
title: "Beyond Correctness: Measuring Reasoning Diversity in Large Language Models"
authors: "Itai Mondshine, Ido Amos, Liat Ein-Dor, Guy Uziel, Ateret Anaby Tavor, Roy Schwartz"
domain: "大语言模型"
tags:
  - 论文笔记
  - 大语言模型
  - 推理多样性
  - 策略表示
  - 后训练
  - DPO
  - RLVR
quality_score: "8.5/10"
related_papers: []
created: "2026-12-22"
updated: "2026-12-22"
status: analyzed
---

# Beyond Correctness: Measuring Reasoning Diversity in Large Language Models

## 核心信息
- **论文ID**：arXiv:2612.33618
- **作者**：Itai Mondshine, Ido Amos, Liat Ein-Dor, Guy Uziel, Ateret Anaby Tavor, Roy Schwartz
- **机构**：The Hebrew University of Jerusalem（以色列）、IBM Research（以色列）
- **发布时间**：2026-12-20
- **会议/期刊**：arXiv 预印本（cs.CL / cs.AI）
- **链接**：[arXiv](https://arxiv.org/abs/2612.33618) | [PDF](https://arxiv.org/pdf/2612.33618)
- **引用**：--

## 摘要翻译

### 英文摘要
Reasoning benchmarks are evaluated primarily with correctness-based metrics such as pass@k, which measure whether a model can solve a problem but not whether its solutions use different strategies. We study this overlooked dimension as reasoning diversity: the ability to solve the same problem in multiple valid ways. Automatic metrics mostly capture surface variation, while human and LLM judgments require a new inference per solution and yield no shared strategy representation. We instead learn a strategy-organized embedding space. We introduce the Mathematical Reasoning Strategies corpus (MaRS), 7,626 solutions labeled under a shared taxonomy of 71 strategies, and use it to train an encoder that represents solutions by strategy rather than problem content or surface form. Our encoder outperforms all embedding baselines and substantially improves cross-problem retrieval and clustering. Using it to study diversity across ten LLMs, we find that post-training narrows strategy diversity, scale does not restore it, and the largest observed decline occurs during DPO.

### 中文翻译
推理基准主要用 pass@k 等"正确率"指标评测，衡量模型能否解题，却不衡量其解法是否用了不同策略。本文把这一被忽视的维度称为**推理多样性**：用多种有效方式解同一题的能力。自动指标大多只捕捉表面差异，而人工/LLM 判断需对每个解重新推理且得不到共享的策略表示。本文转而学习一个按策略组织的嵌入空间：引入 **MaRS（Mathematical Reasoning Strategies）** 语料（7,626 个解，标注于 71 个共享策略分类法下），训练一个按"策略"而非"题目内容/表面形式"表示解的编码器。该编码器超越所有嵌入基线，显著提升跨题检索与聚类。用它研究 10 个 LLM 的多样性，发现后训练收窄策略多样性、扩大规模无法恢复、且最大下降发生在 DPO 阶段。

### 核心要点提炼
- **研究背景**：验证器选择、多智能体协作等推理时方法依赖多样候选解，其价值不仅在于"是否有正确解"，更在于"候选是否探索了有意义不同的方法"。
- **研究动机**：pass@k 只看正确性，自动指标只看表面差异，人工/LLM 判断不可复用，缺少可扩展、可迁移的策略多样性度量。
- **核心方法**：MaRS 语料 + 策略感知的双编码器（监督对比学习）+ strategy@k 指标。
- **主要结果**：编码器跨题 ROC-AUC 0.957（最优基线 0.72）；后训练收窄策略多样性，Qwen3-8B-base strategy@64=3.48 → 后训练 1.15，最大下降在 DPO。

## 研究背景与动机

### 领域现状
推理时方法（verifier-based selection、multi-agent collaboration）大量采样候选解，其价值既取决于"是否命中正确解"，也取决于"候选是否探索不同方法"。创意写作、合成数据构造等任务同样需要策略级多样性。但现有度量各有缺陷：distinct-n、Self-BLEU、方程度量、嵌入相似度等自动指标衡量的是"表达方式"而非"推理策略"，共享脚手架或保策略改写会扭曲分数甚至反转排名；人工标注与 LLM judge 能捕捉策略，但需对每个解重新推断、成本高、不一致，且不产生可复用表示。

### 现有方法的局限性
1. **表面 vs 策略混淆**：自动指标区分不了"措辞不同但同法"与"看似相似但异法"。
2. **不可复用**：Yang et al. (2026b) 与 Lee et al. (2026) 都在评测时对每个问题重新推断策略，pairwise 判断随解数量二次增长，且无跨题共享表示。
3. **正确性盲区**：pass@k 只问"k 次采样中是否含正确解"，完全忽略解的多样性。

### 研究动机
需要一个**可复用、可迁移**的策略表示：把"策略相似度"学习一次、跨题复用，把多样性度量简化为学习空间中的聚类。

## 研究问题

核心研究问题：**如何学习一个按"推理策略"组织的可复用表示，从而可扩展地度量 LLM 的策略级多样性，并揭示后训练如何改变这一多样性？**

## 方法概述

### 核心思想
不再为每个问题单独分配策略标签，而是学习一次策略相似度、跨题迁移。MaRS 提供跨题一致的策略标注监督，策略感知的双编码器在监督对比目标下学习"同策略靠近、异策略分开"的相似空间，strategy@k 把重复采样从"正确性"转向"多样性"。

### 方法框架

#### 整体架构

![[2612.33618_fig1.png|700]]

> 图 1：两个问题、三种策略——每行是同一问题用三种不同策略求解，每列是同一策略在不同领域反复出现（含问题特化的实现）。

#### 关键步骤
1. **MaRS 语料构建**：从 AoPS 收集 3,409 道 AMC/AIME 题，排除依赖图的题后留 2,779 题、7,977 个人工解；种子标签（33 策略）经 LLM 标注器（MiniMax-M2.7）验证 + 大 LLM 验证器（Kimi-K2.5）复核，扩展为 103 策略；作者做 44 次合并得到 71 个规范策略，最终标注 7,626 个解。
2. **策略编码器**：Qwen3-Embedding-4B 冻结主干 + LoRA 适配器，多正例监督对比目标（同策略为正、异策略为负），按问题分组批次提供难负例；输入只含解文本（不含题面）以降低主题重叠依赖。
3. **评测协议**：题内评测（同题不同解按策略分离，隔离"怎么做"与"做什么题"）+ 跨题评测（同策略跨题对齐，检验可复用表示）；检索指标（P@1、MRR、MAP、ROC-AUC）+ 聚类指标（Silhouette、NMI）。
4. **strategy@k 指标**：pass@k 问"k 次采样是否含正确解"，strategy@k 数"同一问题的 k 个正确解中不同策略的数量"，用平均连接层次聚类估计策略数。

## 关键创新
1. **MaRS 语料**：首个语料规模的数学推理策略数据集（7,626 解、71 策略），LLM 辅助标注 + 人工审校分类法。
2. **策略感知编码器**：按"如何推理"而非"解什么"嵌入解，跨题可复用、单次编码即可检索/聚类/度量。
3. **strategy@k 指标**：把多样性确立为与正确性互补的可迁移评测轴，并用它揭示后训练对策略空间的收窄效应。

## 实验结果
- **编码器优势**：题内 ROC-AUC 0.821（冻结主干 0.678），跨题 P@1 0.904、MAP 0.615、ROC-AUC **0.957**（最优基线 0.72），Silhouette 0.218 vs 基线近乎全负。
- **未见策略泛化**：6 个完全留出的策略上 MAP 0.592 vs 冻结主干 0.106，t-SNE 显示留出策略在本文编码器下形成清晰簇。
- **规模无效**：冻结 Qwen3 编码器从 0.6B 到 8B 无法缩小差距，增益来自策略感知微调而非规模。
- **后训练收窄多样性**：Qwen3-8B-base strategy@64=3.48 → 后训练 1.15；五组 base-to-post-training 对比中后训练一致收窄；匹配 pass@k 下 base 模型有 1.5–3.2× 更多策略。
- **DPO 是主因**：追踪两个 checkpoint 序列，最大下降发生在 DPO，RLVR 只轻微改变。

## 深度分析

### 优点
1. **问题新颖且重要**：把"推理多样性"从被忽视的维度提升为可度量、可迁移的评测轴，直击采样式推理方法的根本需求。
2. **表示可复用**：一次编码即可跨题检索/聚类/度量，避免了 pairwise judge 的二次复杂度与不可复用问题，工程价值高。
3. **发现深刻**："后训练收窄多样性、规模无法恢复、DPO 是主因"是既有洞察力的实证结论，对后训练实践有直接警示意义。

### 局限
1. **数学领域为测试床**：策略多样性结论在数学推理上验证，向创意写作、合成数据等其他"多有效输出"任务的迁移尚待验证。
2. **编码器输入约束**：只吃解文本、不吃题面，虽降低了主题重叠，但也可能丢失某些依赖题面的策略区分线索。
3. **strategy@k 依赖聚类**：策略数估计依赖平均连接聚类 + 余弦距离，聚类阈值选择会引入一定的度量噪声。

### 与大语言模型领域的关系
本文属于"推理能力评测与机制理解"路线，把注意力从"正确率"引向"策略空间"，与 [[Drifting_and_Merging_The_Dynamics_of_LLM_Degeneration|LLM 退化动力学]]、[[Beyond_Weight_Reconstruction_Layer-Wise_Compression_Sensitivity_in_Large_Language_Models|后训练/压缩敏感性]] 等工作互补——它揭示的是后训练（尤其 DPO）对推理多样性的副作用，为"如何在不损失多样性的前提下做对齐"提供了度量工具与实证依据。

## 个人评价
一篇"提出问题 + 提供度量 + 给出洞见"都很到位的工作：MaRS 语料与策略编码器让"推理多样性"第一次可扩展、可迁移地度量，而"DPO 收窄策略空间"的发现对当前 RLHF/DPO 主导的对齐实践有直接警醒。方法扎实（监督对比 + 跨题泛化验证），结论深刻，是推理评测方向上少见的"既解决工程问题又贡献科学发现"的论文。

**综合评分：8.5/10**（问题新颖、方法可复用、发现深刻，局限在于数学单域验证与聚类度量的噪声）
