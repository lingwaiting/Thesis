---
date: "2026-12-22"
paper_id: "arXiv:2612.33417"
title: "DeepVisualMath: Comprehensive Evaluation of Visual Mathematical Reasoning in Large Multimodal Models"
authors: "Azmine Toushik Wasi, Wahid Faisal, Mohammed Eunus Ali, Md Rizwan Parvez"
domain: "多模态"
tags:
  - 论文笔记
  - 多模态
  - 数学推理
  - 基准评测
  - MLLM
  - 视觉语言模型
quality_score: "8.0/10"
related_papers: []
created: "2026-12-22"
updated: "2026-12-22"
status: analyzed
---

# DeepVisualMath: Comprehensive Evaluation of Visual Mathematical Reasoning in Large Multimodal Models

## 核心信息
- **论文ID**：arXiv:2612.33417
- **作者**：Azmine Toushik Wasi, Wahid Faisal, Mohammed Eunus Ali, Md Rizwan Parvez
- **机构**：CIOL（孟加拉）、University of Surrey（英国）、Shahjalal University of Science and Technology（孟加拉）、Monash University（澳大利亚）、Qatar Computing Research Institute（卡塔尔）
- **发布时间**：2026-12-20
- **会议/期刊**：arXiv 预印本（cs.CV / cs.AI / cs.CL）
- **链接**：[arXiv](https://arxiv.org/abs/2612.33417) | [PDF](https://arxiv.org/pdf/2612.33417)
- **引用**：--

## 摘要翻译

### 英文摘要
Visual mathematical reasoning requires integrating visual evidence with mathematical concepts, yet its evaluation in multimodal large language models (MLLMs) remains fragmented across benchmarks targeting limited domains and skills. We introduce DeepVisualMath, a unified benchmark and evaluation framework for holistic assessment of visual mathematical reasoning. The benchmark comprises 10,298 questions, organized into 7 categories, 18 subcategories, and 80 tasks, spanning applied sciences, continuous mathematics, relational geometry, discrete mathematics and formal logic, plane geometry, contextual mathematics, and solid geometry. Evaluation of 10 MLLMs reveals substantial and uneven performance gaps: across models scored on all questions, overall accuracy ranges from 15.50% to 51.36%, and the strongest model trails high school students by 34.38 points. Performance also varies markedly across mathematical domains, highlighting limitations obscured by aggregate scores.

### 中文翻译
视觉数学推理要求把视觉证据与数学概念相结合，但现有对多模态大模型（MLLM）的评测被割裂在各自覆盖有限领域与技能的基准中。本文提出 **DeepVisualMath**，一个面向视觉数学推理的统一基准与评测框架。基准包含 10,298 个问题，组织为 7 大类、18 子类、80 任务，覆盖应用科学、连续数学、跨维度关系几何、离散数学与形式逻辑、平面几何、情境数学、立体几何。除基准外，还提供自动化数据管线、可复现评测工具与自动化错误分析框架。对 10 个 MLLM 的评测揭示显著且不均的性能差距：在全部作答的模型中，总体准确率从 15.50% 到 51.36% 不等，最强模型落后高中生 34.38 分；不同数学领域的表现差异巨大，暴露出聚合分数所掩盖的局限。

### 核心要点提炼
- **研究背景**：数学概念天然绑定视觉表示（几何构图、函数图、图表、物理图示），求解需"视觉感知 + 结构推断 + 数学接地 + 多步符号/定量推理"的紧耦合流水线。
- **研究动机**：聚合准确率掩盖关键失败模式——模型可能读对图却读错比例、选对公式却代入错视觉量、或绕过图像答对题。
- **核心方法**：7 大类视觉数学分类法 + 三阶段自动数据管线 + 自动评测/错误分析，构建统一可诊断基准。
- **主要结果**：总体准确率 15.50%–51.36%，最强模型落后高中生 34.38 分；连续数学 70.94% vs 应用科学 13.89% 的巨大领域分化。

## 研究背景与动机

### 领域现状
文本数学基准（GSM8K、MATH）只测符号运算；几何基准（Geometry3K、GeoQA、UniGeo、TheoremQA）只覆盖窄几何技能；图表基准（DVQA、PlotQA、ChartQA）只测视觉数据抽取；Math-Vista、MathVerse、MATH-Vision、We-Math 虽有视觉数学覆盖，但分类法、任务定义、评测协议各自为政，难以跨域对比与细粒度诊断。

### 现有方法的局限性
1. **领域覆盖割裂**：连续分析、跨维关系几何、离散逻辑、应用科学、3D 空间推理、社会经济情境、知识接地等大领域要么孤立评测、要么被遗漏。
2. **单分数混淆能力**：把视觉感知、领域知识、符号操作、数值执行混为一个分数，掩盖了"文本捷径答题"与"符号强但空间关系弱"等互补缺陷。
3. **诊断能力不足**：错误的错误大多只输出"不正确"，不给感知/推理/计算/幻觉的细分定位。

### 研究动机
需要把视觉数学能力按"感知→接地→推导→作答"链条拆开评测，在同一评测工具下联合考察互补领域，揭示系统性能力缺口，追踪真实的视觉数学智能。

## 研究问题

核心研究问题：**如何构建一个统一、可诊断的基准，系统评测 MLLM 在"从视觉证据中提取数学结构并推导出有效答案"这一完整链条上的能力？**

## 方法概述

### 核心思想
DeepVisualMath 把视觉数学实例形式化为 x_i=(I_i,Q_i,A*_i,m_i)，模型经"视觉接地→数学抽象→组合推导→答案实现"产生答案，任一环节出错都会导致失败。评测按四级层级（类别→子类→任务→实例）报告，把"广谱数学能力"与"特定视觉题型的窄成功"区分开。

### 方法框架

#### 整体架构

![[2612.33417_fig1.png|700]]

> 图 1：DeepVisualMath 概览——现有基准存在碎片化评测、覆盖不全、能力缺口隐藏、诊断不足；DeepVisualMath 提供 7 类、18 子类、80 任务的统一分类法，配合自动数据管线、评测工具与错误分析。

#### 关键步骤
1. **七类视觉数学分类法**：应用科学与接地推理（n=324）、连续数学与分析（n=1,910）、跨维与关系几何（n=3,322）、离散数学与形式逻辑（n=1,892）、平面几何（n=812）、社会经济情境数学（n=473）、立体几何（n=1,565）。
2. **三阶段数据管线**（≈84K→10,298）：① 确定性筛选（元数据完整性/时效/题长/文本去重/分类法重映射，84K→26,943，零 LLM 成本）；② 视觉冗余与分布控制（CLIP ViT-L/14 + FAISS 去重 + K-means 均衡，26,943→18,657）；③ 多模态质量审计（数学领域相关/推理深度/视觉依赖/语言清晰四标准 M1–M4，18,657→10,298）。
3. **自动评测工具 DeepMathEvaluator**：LLM 判卷输出准确率、跑题、拒答三类结构化信号，支持选择题与开放题，用 500 重采样 bootstrap 置信区间 + 配对 McNemar 检验 + Cohen's d 做跨模型统计对比。
4. **错误分析管线**：HDBSCAN 聚类错误模式 → LLM 标注 → 映射到感知/接地/概念/计算/多步/语言-数学/格式拒答七类参考分类法，产出逐模型错误画像与任务级技能向量。

## 关键创新
1. **统一的视觉数学分类法**：7 类、18 子类、80 任务，首次同时覆盖连续、离散、几何、应用、情境推理，支持超越单分数的分析。
2. **自动化数据/评测/错误分析管线**：可复现、可扩展、可迁移，把 84K 样本精炼为 10,298 高质量样本，并做分层错误诊断。
3. **大规模实证研究 + 智能体硬例评测**：10 个 MLLM 分类/子类/任务级评测，配合 MathSolver、Claude Code、Codex 三类智能体解硬例。

## 实验结果
- **主结果**：总体准确率 **15.50%**（Qwen3.7 Flash）到 **51.36%**（Gemini 3.5 Flash）；最强模型落后高中生 **34.38 分**（85.74% vs 51.36%）。
- **领域分化**：最强模型连续数学 **70.94%** vs 应用科学 **13.89%**，57 分的巨大差距；几何、离散、应用、社会经济任务同样波动剧烈。
- **开放 vs 闭源**：闭源模型整体领先（Gemini 3.5 Flash 51.36% 最高），开源中 Kimi K2.5 突出（66.67% 整体，但部分题未作答）。
- **人类基线**：高中 85.74%、本科 92.20%、工程研究生 98.92%、数学研究生 99.60%，模型与人类差距随人类水平上升而拉大。
- **错误诊断**：错误分析揭示视觉接地与多步数学推理是持续瓶颈，相似准确率的模型可有截然不同的错误画像。

## 深度分析

### 优点
1. **领域覆盖最全**：10,298 样本、80 任务，是首个覆盖全部 18 子类的视觉数学基准，填补了连续分析、跨维几何、应用科学等被忽视领域的空白。
2. **诊断链条完整**：感知→接地→推导→作答的错误分类，把"为什么错"讲清楚，这是评测基准的核心工程价值。
3. **统计严谨**：bootstrap + McNemar + Cohen's d，评测结论有统计支撑，可复现、可续跑。

### 局限
1. **评测结论的"基准构成"偏差**：类别分布由源数据集可得性与过滤决定，不反映自然任务分布（作者已声明）。
2. **LLM 判卷偏差**：自动评测与错误标注都依赖 LLM judge，数学开放题的判卷一致性是潜在风险。
3. **与 FrontierSpatial 同源**：与同组同日发布的 FrontierSpatial 共享方法论与作者团队，创新增量是"数学"这一特定推理域的适配。

### 与多模态领域的关系
本文是"多模态数学评测"路线（Math-Vista → MathVerse → MATH-Vision → We-Math）向**全维度统一**的推进，与 [[FrontierSpatial_Holistic_Evaluation_of_Spatial_Reasoning_in_Large_Multimodal_Models|FrontierSpatial]] 构成姊妹篇。它把"视觉证据→数学推导"的完整链条拆开评测，直指当前 MLLM"读图但算不对"的系统性短板，为多模态推理能力定位提供了可操作的坐标系。

## 个人评价
一篇扎实的评测工程：用统一分类法 + 三阶段管线 + 错误分析，把视觉数学从"碎片化窄基准"升级为"全领域可诊断"。15.50%–51.36% 的总体水平、以及连续 70.94% vs 应用 13.89% 的剧烈分化，有力说明了"聚合分数"的欺骗性。创新性主要落在评测框架而非方法本身，但作为能力诊断工具价值很高。

**综合评分：8.0/10**（覆盖与诊断性强、统计严谨，但属"评测工程"型贡献，判卷依赖 LLM 有一定偏差风险）
