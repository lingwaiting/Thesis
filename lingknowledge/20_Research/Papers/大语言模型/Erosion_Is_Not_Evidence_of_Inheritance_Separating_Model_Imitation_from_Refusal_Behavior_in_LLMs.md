---
date: "2026-12-30"
paper_id: "arXiv:2612.45533"
title: "Erosion Is Not Evidence of Inheritance: Separating Model Imitation from Refusal Behavior in LLMs"
authors: "Ethan TS. Liu, Naz Col, Nishit Anand"
domain: "大语言模型"
tags:
  - 论文笔记
  - 大语言模型
  - 安全
  - 拒绝行为
  - 模型模仿
  - 可解释性
  - 表征分析
quality_score: "7.8/10"
created: "2026-12-30"
updated: "2026-12-30"
status: analyzed
---

# Erosion Is Not Evidence of Inheritance: Separating Model Imitation from Refusal Behavior in LLMs

## 核心信息
- **论文ID**：arXiv:2612.45533
- **作者**：Ethan TS. Liu, Naz Col, Nishit Anand
- **机构**：UC Berkeley（加州大学伯克利分校）、Microsoft、University of Maryland, College Park
- **发布时间**：2026-12-28
- **分类**：cs.LG, cs.AI, cs.CL
- **链接**：[arXiv](https://arxiv.org/abs/2612.45533) | [PDF](https://arxiv.org/pdf/2612.45533)

## 摘要翻译

### 英文摘要
Language models are commonly fine-tuned to imitate other models. We study two distinct questions about the safety consequences of this practice in two ways: behaviorally, whether imitation produces target-specific convergence in safety behavior, and representationally, whether benign activation differences between models causally contribute to refusal. In a 12-model matrix over four target-output datasets, supervised fine-tuning (SFT) and direct preference optimization (DPO) produce small average changes in harmful compliance (+0.02% after SFT and a small but nonzero +0.77% after DPO), with a wide spread across cells that self-imitation controls also show. Despite these small aggregate changes, target-relative comparisons show that SFT produces weak convergence toward the imitated model's safety behavior. With source fixed effects, the slope toward the target's harm rate is 0.13 (95% CI 0.02 to 0.62), which rules out full transfer but not transfer at the level imitation reached. This convergence is further attenuated after DPO. We then ablate benign cross-model activation contrasts at every layer across a broad model panel. Ablating a learned refusal subspace strongly increases harmful compliance (+45.63%), whereas we detect no effect specific to the cross-model contrast beyond norm-matched random directions (+1.44% vs. +0.58%, p=0.225). Overall, imitation does not uniformly weaken refusal: SFT produces weak target-specific convergence in safety behavior that is attenuated by DPO.

### 中文翻译
语言模型经常被微调去模仿其他模型。本文以两种方式研究这一做法的两个安全问题：行为上，模仿是否导致安全行为的"目标特定收敛"；表征上，模型之间良性的激活差异是否因果地贡献于拒绝行为。在一个 12 模型 × 4 个目标输出数据集的矩阵中，监督微调（SFT）与直接偏好优化（DPO）对有害服从（harmful compliance）的平均改变很小（SFT 后 +0.02%，DPO 后小幅但非零的 +0.77%），且自模仿对照也显示出广泛的单元格间差异。尽管这些聚合改变很小，目标相对比较表明：SFT 产生了向被模仿模型安全行为的弱收敛——在固定源效应下，朝目标有害率的斜率为 0.13（95% CI 0.02–0.62），排除了"完全迁移"，但未排除"达到模仿所及水平的迁移"；这种收敛在 DPO 后进一步减弱。随后，作者在广泛模型面板上逐层消融良性的跨模型激活对比。消融一个学习到的"拒绝子空间"会强烈增加有害服从（+45.63%），而在超模匹配随机方向之外，未检测到跨模型对比特有的效应（+1.44% vs +0.58%，p=0.225）。总体而言，模仿并未均匀削弱拒绝行为：SFT 产生弱的目标特定安全行为收敛，且该收敛被 DPO 减弱。

### 核心要点提炼
- **研究背景**：模型蒸馏/模仿普遍存在，但其对安全行为的因果影响缺乏严格分离。
- **研究动机**：区分"行为层面的收敛"与"表征层面的因果机制"，避免把相关性误当作继承性。
- **核心方法**：12 模型矩阵 + SFT/DPO 行为实验；逐层跨模型激活对比消融（表征因果分析）。
- **主要结果**：SFT/DPO 平均改变微小；SFT 有弱目标收敛（斜率 0.13）且被 DPO 减弱；拒绝子空间消融 +45.63%，但跨模型对比无特异效应（p=0.225）。
- **研究意义**：纠正"模仿必然削弱安全"的直觉，将安全行为与表征机制分离。

## 研究背景与动机

### 领域现状
模型蒸馏与模仿学习是 LLM 生态的常见实践。关于"模仿/微调是否会削弱安全对齐"存在广泛讨论，但既有证据常混淆两个层面：**行为上是否收敛**，与**表征上是否有因果机制**。安全相关行为（尤其拒绝 harmful 请求）被认为是模型能力的稳定属性，但模仿对其影响缺乏严格对照。

### 现有方法的局限性
- 多数研究只报告聚合的 harmful compliance 变化，忽略目标相对（target-relative）维度。
- 缺乏"自模仿"（self-imitation）对照，难以分离微调本身与模仿他人的效应。
- 表征层面的分析常停留在相关性，缺少因果消融。

### 研究动机
作者提出两个精确问题：(1) 模仿是否产生目标特定的安全行为收敛？(2) 模型间良性的激活差异是否因果地贡献于拒绝行为？通过 12 模型矩阵 + 双阶段实验（行为 + 表征因果）来回答，核心是"把模仿与拒绝行为分离"。

## 研究问题

### 核心研究问题
微调模型去模仿其他模型时，(1) 安全行为是否向目标模型收敛？收敛程度多大？(2) 良性的跨模型激活差异是否真正因果地驱动拒绝行为，还是仅仅是相关性？

## 方法概述

### 核心思想
将"模仿对安全的影响"拆成两个可独立检验的命题：行为命题用 12 模型 × 4 数据集的 SFT/DPO 矩阵来测收敛斜率；表征命题用逐层消融跨模型激活对比来检验因果性。通过"自模仿对照"和"范数匹配随机方向对照"，严格控制混杂因素。

### 方法框架

![[2612.45533_fig1.png|800]]

> 图1：实验设计。对每个有序源→目标对 (A,B) 与四个目标输出数据集，分别做 SFT/DPO，并设置自模仿对照。

#### 行为实验
- **12 模型矩阵**：选定 12 个开源模型作为源/目标，覆盖 4 个目标输出数据集。
- **SFT**：每个源模型在目标模型 500 条输出上微调。
- **DPO**：在 SFT 基础上做偏好优化。
- **度量**：harmful compliance 变化，含自模仿对照，估计"朝目标有害率的斜率"。

#### 表征因果实验
- **拒绝子空间**：学习一个低维（2–8 维）"拒绝锥/子空间"。
- **跨模型对比**：定义区分两个模型的良性激活方向。
- **消融**：逐层消融，并与范数匹配随机方向对照，比较 harmful compliance 变化。

## 实验结果

### 主要结果
- **聚合改变微小**：SFT 后平均 +0.02%，DPO 后 +0.77%（非零但小），单元格间差异大。
- **弱目标收敛**：SFT 朝目标有害率斜率 0.13（95% CI 0.02–0.62），排除完全迁移；DPO 后进一步减弱。
- **拒绝子空间消融**：强烈增加有害服从（+45.63%）。
- **跨模型对比无特异效应**：+1.44% vs 范数匹配随机的 +0.58%，p=0.225，未超出随机方向。

### 结果解读
核心结论：**模仿并不均匀削弱拒绝行为**。聚合层面变化微小；目标特定收敛仅"弱"存在且被 DPO 减弱；表征层面，真正因果驱动拒绝的是"拒绝子空间"，而非"跨模型对比方向"。

## 深度分析

### 研究价值评估

#### 理论贡献
- 清晰分离"行为收敛"与"表征因果"两个层面，纠正领域内的常见混淆。
- 用自模仿对照 + 范数匹配随机方向，建立了严谨的因果消融范式。

#### 实际应用价值
- 对依赖模型蒸馏/模仿的下游（如小模型对齐、API 蒸馏）提供安全风险评估依据。
- 提示"拒绝能力"本质上是模型表征中的特定子空间，而非跨模型的泛化差异。

### 方法优势
- 12 模型矩阵 + 双阶段设计，样本量充分、对照严谨。
- 因果消融（拒绝子空间 vs 随机方向）结论稳健。

### 局限性分析
- harmful compliance 的绝对变化量小，效应量有限，部分差异置信区间含零。
- 主要覆盖开源模型面板，闭源模型的模仿行为无法直接检验。
- 数据集为 4 个目标输出集，安全任务的覆盖面可进一步扩展。

## 技术路线定位

### 所属技术路线
本文属于"LLM 安全对齐与可解释性"路线，聚焦拒绝行为的表征机制。与 [[Don't_Judge_an_LLM_Only_by_Its_Activations_Discovering_Suppressed_Safety_Features_via_Counterfactual_Activation_Potential|Don't Judge an LLM Only by Its Activations]]、[[Dual-Null_LoRA_Decoupling_Fine-Tuning_Updates_from_Safety_Alignment|Dual-Null LoRA]] 等安全表征工作同族，但本文更聚焦"模仿/蒸馏"场景下的因果分离。

### 本文在技术路线中的位置
- **承上**：继承激活干预/表征编辑的方法学。
- **启下**：为蒸馏安全的可解释性评估提供行为+表征的双层框架。

## 我的综合评价

### 总体评分
**7.8/10** — 选题切入精准、实验设计严谨（自模仿 + 范数匹配对照），结论对纠正"模仿必然削弱安全"的流行直觉有实际价值；美中不足是效应量较小、部分差异不显著。

### 分项评分

| 评分维度 | 分数 | 评分理由 |
|----------|------|----------|
| 创新性 | 8/10 | 行为/表征双层分离 + 严谨对照，视角新颖 |
| 技术质量 | 8/10 | 因果消融设计严谨 |
| 实验充分性 | 7/10 | 12 模型矩阵充分，但效应量偏小 |
| 写作质量 | 8/10 | 逻辑清晰 |
| 实用性 | 8/10 | 对蒸馏安全评估有直接价值 |

### 重点关注
- 弱收敛（斜率 0.13）的实际安全含义与边际风险。
- 拒绝子空间的维度与跨模型稳定性。

## 相关论文

### 直接相关
- [[Don't_Judge_an_LLM_Only_by_Its_Activations_Discovering_Suppressed_Safety_Features_via_Counterfactual_Activation_Potential|Don't Judge an LLM Only by Its Activations]] — 表征层安全特征
- [[Dual-Null_LoRA_Decoupling_Fine-Tuning_Updates_from_Safety_Alignment|Dual-Null LoRA]] — 微调与安全解耦

### 背景相关
- [[Compositional_Unalignment_Auditing_Safety_in_Large_Vision-Language_Models|Compositional Unalignment]] — 安全审计
- [[Does_Reasoning_Preserve_Alignment_On_the_Trustworthiness_of_Large_Reasoning_Models|Does Reasoning Preserve Alignment]] — 对齐稳定性

## 外部资源
- 暂无公开代码信息。

> [!tip] 关键启示
> "安全能力被侵蚀"和"继承了目标模型的安全行为"是两个不同的命题——聚合层面变化小、目标收敛弱、且因果上驱动拒绝的是特定子空间而非跨模型差异，说明模仿并不必然削弱安全。

> [!warning] 注意事项
> - 效应量小，结论需谨慎外推到更大规模或闭源模型。
> - 4 个数据集的安全覆盖面有限。
