---
date: "2026-12-14"
paper_id: "arXiv:2612.18742"
title: "Evaluating LLM Translation into First-Order Logic: Surface Similarity and Prover Accuracy"
authors: "Faith Sang, Mina Gabriel, Pei Wang"
domain: "大语言模型"
tags:
  - 论文笔记
  - 大语言模型
  - Neuro-Symbolic
  - First-Order-Logic
  - 自动定理证明
  - Evaluation
quality_score: "8.6/10"
created: "2026-12-14"
updated: "2026-12-14"
status: analyzed
---

# Evaluating LLM Translation into First-Order Logic: Surface Similarity and Prover Accuracy

## 核心信息

- **论文ID**：arXiv:2612.18742
- **作者**：Faith Sang, Mina Gabriel, Pei Wang
- **机构**：--
- **发布时间**：2026-12-11
- **会议/期刊**：arXiv（cs.AI / cs.CL / cs.LO）
- **链接**：[arXiv](https://arxiv.org/abs/2612.18742) | [PDF](https://arxiv.org/pdf/2612.18742)
- **引用**：--

## 摘要翻译

### 英文摘要
> Neuro-symbolic reasoning systems use large language models (LLMs) to translate natural language into first-order logic (FOL) and automated theorem provers to reason over the generated formulas. The reliability of these systems depends on how accurately the generated formulas preserve the meaning of the original statements. However, it remains unclear whether commonly used evaluation metrics, such as surface similarity and prover accuracy, effectively measure translation quality. We evaluate eight open-weight LLMs on 203 FOLIO problems using Prover9. Our results show that BLEU-2 similarity between generated and reference formulas poorly predicts answer correctness (ROC-AUC of 0.45 to 0.64, where 0.50 represents chance). Six models achieve similar BLEU scores (0.521 to 0.545), yet their prover accuracy ranges from 66.5% to 78.3%. These findings remain consistent across different similarity measurements, prompts, random seeds, corrected FOLIO references, and 300 ProverQA problems. We also identify three limitations of prover accuracy: parsing choices can change accuracy by up to 11.8 percentage points, incorrect or inconsistent translations can produce correct answers, and benchmark annotation errors can distort model comparisons. In particular, reference-formula accuracy increases from 68.0% on original FOLIO to 97.0% on corrected FOLIO. Our findings demonstrate that neither surface similarity nor answer correctness alone guarantees faithful logical translation. We recommend complementing prover accuracy with answer-type accuracy, execution rates, premise consistency, documented parsing conventions, and corrected benchmark references.

### 中文翻译
神经符号推理系统用 LLM 将自然语言翻译成一阶逻辑（FOL），再用自动定理证明器对生成的公式做推理。这类系统的可靠性取决于生成公式在多大程度上忠实保留原语句的含义。然而，常用的评估指标——表面相似度（surface similarity）与证明器准确率（prover accuracy）——能否有效度量翻译质量仍不清楚。本文用 Prover9 评估了 8 个开源权重 LLM 在 203 道 FOLIO 问题上的表现。结果显示，生成公式与参考答案之间的 BLEU-2 相似度对答案正确性的预测能力很差（ROC-AUC 介于 0.45~0.64，0.50 代表随机）。有 6 个模型取得相近的 BLEU 分数（0.521~0.545），但其证明器准确率却从 66.5% 到 78.3% 不等。这些发现在不同相似度度量、提示、随机种子、修正后的 FOLIO 参考答案以及 300 道 ProverQA 问题上保持一致。作者还识别出证明器准确率的三点局限：解析选择可使准确率波动高达 11.8 个百分点；错误或不一致的翻译也可能得到正确答案；基准标注错误会扭曲模型比较（修正 FOLIO 后，参考公式准确率从 68.0% 升至 97.0%）。结论表明，表面相似度与答案正确性单独都不足以保证忠实的逻辑翻译，建议用答案类型准确率、执行率、前提一致性、文档化解析约定和修正后的参考答案来补充证明器准确率。

### 核心要点提炼
- **研究背景**：神经符号系统依赖 LLM 做 NL→FOL 翻译，但翻译质量评估缺乏可靠指标。
- **研究动机**：表面相似度（BLEU）与证明器准确率是否真的衡量了"翻译忠实度"？
- **核心方法**：用 8 个开源 LLM × 203 道 FOLIO（+300 ProverQA）做系统性评测。
- **主要结果**：BLEU-2 与正确性几乎无关（ROC-AUC 0.45~0.64）；证明器准确率有解析/标注/翻译三条失真路径。

## 研究背景与动机

### 领域现状
神经符号（neuro-symbolic）推理是让 LLM 与符号推理器协作的路线：LLM 负责把自然语言语句转成 FOL 公式，证明器（如 Prover9）在公式上做可验证推理。该路线的可信度取决于翻译是否"忠实"。

### 现有方法的局限性
- 常用 **表面相似度**（BLEU 等）衡量生成公式与参考答案的接近程度，但语法相似 ≠ 语义等价。
- 常用 **证明器准确率**（prover accuracy）衡量"最终答案对不对"，但答案对 ≠ 翻译对（可能靠错误的公式撞出正确答案，或受解析/标注噪声影响）。

### 研究动机
如果这两个指标都不能可靠反映"翻译忠实度"，那么整个神经符号方向的评测基准就需要重新审视。本文旨在系统揭示二者的局限并给出补救建议。

## 研究问题

### 核心研究问题
表面相似度（BLEU）与证明器准确率能否有效衡量 LLM 的 NL→FOL 翻译质量？哪些失真因素会破坏这些指标？

## 方法概述

### 核心思想
把"翻译质量"拆开来看：既测**语法相似**（BLEU），也测**答案正确**（证明器），再通过多种一致性实验（不同相似度度量、提示、种子、修正参考答案、新数据集）与诊断性分析，判断这两个指标在多大程度上真正反映了"忠实翻译"。

![[2612.18742_fig1.png|600]]

> 图1：论文首页/概览——8 个开源 LLM 在 FOLIO 与 ProverQA 上的翻译质量评测框架。

### 方法框架

#### 整体架构
1. **数据**：203 道 FOLIO 问题 + 300 道 ProverQA 问题。
2. **模型**：8 个开源权重 LLM。
3. **翻译**：LLM 将 NL 语句翻译为 FOL 公式。
4. **推理**：Prover9 对公式做自动定理证明。
5. **评测**：计算 BLEU-2 相似度与证明器准确率，并做相关性（ROC-AUC）与诊断分析。

#### 各模块详细说明

**模块1：翻译生成**
- **功能**：让 LLM 把自然语言语句转成 FOL 公式。
- **处理流程**：在多个提示、多个随机种子下重复生成，检验稳健性。

**模块2：证明器推理**
- **功能**：用 Prover9 在生成公式上求解。
- **关键技术**：自动定理证明（ATP），解析选择会影响准确率。

**模块3：指标诊断**
- **功能**：量化 BLEU 与正确性的关系，定位失真来源。
- **处理流程**：ROC-AUC 相关性分析 + 解析/翻译/标注三类诊断实验。

### 方法架构图

论文以评测与诊断为主，无复杂模型架构；核心贡献为上述评测管线与诊断结论。

## 实验结果

### 实验目标
量化 BLEU-2 与证明器准确率对翻译质量的刻画能力，并识别证明器准确率的失真来源。

### 实验设置
- **数据集**：FOLIO（203 题）、ProverQA（300 题）。
- **模型**：8 个开源权重 LLM。
- **证明器**：Prover9。
- **稳健性**：跨相似度度量、提示、随机种子、修正参考答案。

### 主要结果
- BLEU-2 对答案正确性的 **ROC-AUC 仅 0.45~0.64**（0.50=随机），预测能力很弱。
- 6 个模型 BLEU 相近（0.521~0.545），但证明器准确率 **66.5%~78.3%** 差异显著。
- 证明器准确率三大失真：
  1. **解析选择**可使准确率波动 **±11.8 pp**；
  2. **错误/不一致翻译**也可能得到正确答案；
  3. **基准标注错误**扭曲比较（修正 FOLIO 后参考公式准确率 68.0%→97.0%）。

## 深度分析

### 研究价值评估
- **理论贡献**：以系统性实证证明"语法相似"与"答案正确"都不能单独作为翻译忠实度的代理指标，对神经符号评测方法论有纠偏意义。
- **实际应用**：为构建更可靠的 NL→FOL 系统提供评测清单（答案类型准确率、执行率、前提一致性等）。
- **领域影响**：推动神经符号推理从"对答案"转向"对翻译"，提升可验证性。

### 局限性
- 仅覆盖 FOL（一阶逻辑），更高阶/更丰富的逻辑形式未涉及。
- 样本规模（203+300）有限，结论向其他语言/领域的泛化需进一步验证。

### 未来工作
- 将诊断扩展到一阶逻辑以外的形式化语言。
- 构建"修正参考答案 + 文档化解析约定"的标准化评测协议。

### 与相关工作对比
相较仅报告 BLEU 或最终正确率的既有神经符号评测，本文首次把两者做交叉相关性分析并系统识别失真来源，为领域提供了更严格的评测基准。
