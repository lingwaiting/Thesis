---
date: "2026-12-19"
paper_id: "arXiv:2612.29399"
title: "CRISP: Validity Criteria for Intervention-Based Chain-of-Thought Faithfulness"
authors: "Soroosh Tayebi Arasteh, Andreas Maier, Daniel Truhn"
domain: "大语言模型"
tags:
  - 论文笔记
  - 思维链
  - 可解释性
  - 忠实性
  - 因果干预
  - LLM
quality_score: "8.0/10"
related_papers: []
created: "2026-12-19"
updated: "2026-12-19"
status: analyzed
---

# CRISP: Validity Criteria for Intervention-Based Chain-of-Thought Faithfulness

## 核心信息
- **论文ID**：arXiv:2612.29399
- **作者**：Soroosh Tayebi Arasteh, Andreas Maier, Daniel Truhn
- **机构**：FAU Erlangen-Nürnberg / RWTH Aachen（德国）
- **发布时间**：2026-12-17
- **会议/期刊**：arXiv 预印本（cs.CL / cs.AI / cs.LG）
- **链接**：[arXiv](https://arxiv.org/abs/2612.29399) | [PDF](https://arxiv.org/pdf/2612.29399)
- **引用**：--

## 摘要翻译

### 英文摘要
Intervention-based measures assess chain-of-thought faithfulness by supplying a modified reasoning chain to a model and recording the answer change. The answer change is interpretable only where a teacher-forced replay of the model's unmodified chain reproduces its answer under free generation and the intervention changes what the chain implies. Neither assumption is usually tested. We introduce CRISP, a Controlled Reasoning Intervention with a Style-matched Perturbation. One generator writes a semantics-preserving control and a targeted semantic perturbation at approximately matched length and style. The ratio of the accuracy drop to the control's accuracy above chance has reference points at 0 and 1 and needs no baseline. Replay validity requires this replay to reproduce the model's answer. Intervention validity requires the perturbation to lower an evaluator's answer recovery. Both criteria apply to any teacher-forced intervention. Across 15 models and 9 benchmarks at a 128-token answer budget, 30/135 pairs fail replay validity and 26 more fail intervention validity. At a 4,096-token budget, we decode 22 of the failing pairs a second time. All 22 pass replay validity. So the criterion detected an answer budget that was too small. Under the small budget, the truncation baseline is negative on 6 of the failing pairs. On the pairs that fail intervention validity, the perturbation changed the recoverable answer on 28% of the checked items per pair, with an effect of 0.605 on these items. On pairs that pass both criteria, the share was 55% and the effect was 0.746. In a test on 16 such pairs of 4 models, removing the answer statements from the chains reduced the clinical estimates by 45%. At the cost of one teacher-forced condition and 3 evaluator calls per checked item, a study can establish that its numbers are interpretable before using them.

### 中文翻译
基于干预的忠实性度量通过向模型提供一个被修改过的推理链，并记录答案变化来评估思维链（CoT）的忠实性。只有当以下两条成立时，答案变化才是可解释的：①对模型原始链的 teacher-forced 回放能复现其在自由生成下的答案；②干预确实改变了该链所蕴含的内容。然而这两个前提通常都未被检验。本文提出 CRISP——**带风格匹配扰动的受控推理干预**。一个生成器写出一个保持语义的控制条件和一个有针对性的语义扰动，两者长度与风格近似匹配。用"准确率下降量 / 控制组高于随机水平的准确率"这一比值作为度量，其参考点落在 0 和 1，且无需额外基线。回放有效性（replay validity）要求回放能复现模型答案；干预有效性（intervention validity）要求扰动能降低评估器对答案的恢复。两条准则适用于任何 teacher-forced 干预。在 15 个模型、9 个基准、128 token 答案预算下，135 对中有 30 对未通过回放有效性、另有 26 对未通过干预有效性。在 4096 token 预算下对 22 个失败对再次解码，全部通过回放有效性——说明该准则准确检测到了"答案预算过小"的问题。小预算下，截断基线在 6 个失败对上为负。在未通过干预有效性的对上，扰动在每对 28% 的受检条目上改变了可恢复答案，效应量为 0.605；在两项准则都通过的对上，该比例为 55%、效应量为 0.746。在 4 个模型的 16 个此类对上，从链中移除答案陈述使临床估计值下降 45%。以"每个受检条目一次 teacher-forced 条件 + 3 次评估器调用"的代价，一项研究就能在使用数据前确认其数字是可解释的。

### 核心要点提炼
- **研究背景**：基于干预的 CoT 忠实性度量日渐流行，但其"答案变化可解释"依赖两个未经检验的前提。
- **研究动机**：缺少校验手段，导致许多忠实性数字可能因回放失败或干预无效而不可解释。
- **核心方法**：CRISP 用"风格匹配扰动 + 无基线比值度量"，并定义回放有效性、干预有效性两条效度准则。
- **主要结果**：15 模型 × 9 基准中，约 56/135 对因预算过小或扰动无效而不可解释；移除答案陈述使临床估计下降 45%。

## 研究背景与动机

### 领域现状
思维链（Chain-of-Thought, CoT）推理虽提升模型性能，但其推理过程是否"忠实"反映真实决策逻辑存疑。基于干预（intervention-based）的忠实性度量——修改推理链观察答案变化——因能直接操纵因果路径而成为主流手段，但测量背后的效度假设长期缺乏检验。

### 现有方法的局限性
1. **回放前提未被验证**：teacher-forced 回放若不能复现模型原始答案，则"干预引起的答案变化"本身就不可信。
2. **干预前提未被验证**：若扰动没有真正改变链所蕴含的内容，答案变化就可能是噪声而非忠实性信号。
3. **缺少统一效度准则**：不同研究用不同干预与度量，无法判断某次测量是否可解释，也难以横向比较。

### 研究动机
为干预式 CoT 忠实性度量建立**可操作的效度准则**，让研究者在使用数据前就能确认其测量是否可解释，并诊断出"答案预算过小""扰动无效"等具体失效模式。

## 研究问题

核心研究问题：**如何为基于干预的 CoT 忠实性度量定义并检验"回放有效性"与"干预有效性"两条效度准则，从而在测量前判定其数字是否可解释，并定位失效原因？**

## 方法概述

### 核心思想
CRISP 把"干预是否有效"拆成两个可检验的前提：**回放有效性**（修改前的链能复现答案）与**干预有效性**（扰动能真正改变链的语义）。它用一个生成器同时写出"语义保持的控制条件"和"风格匹配的语义扰动"，并用"准确率下降 / 控制组超随机准确率"这一无基线比值来量化干预效应，参考点天然落在 0（无效应）和 1（完全消除），从而无需额外基线即可判断测量的可解释性。

### 方法框架

#### 整体架构

![[2612.29399_fig1.png|600]]

> 图 1：CRISP 方法概览（论文首页渲染）——受控推理干预与两条效度准则。

#### 关键步骤
1. **生成控制与扰动**：用一个生成器为每条推理链产出语义保持的控制条件与风格匹配的语义扰动，控制长度与风格。
2. **回放有效性检验**：teacher-forced 回放原始链，检验能否复现自由生成下的答案。
3. **干预有效性检验**：检验扰动是否降低了评估器对答案的恢复能力。
4. **无基线比值度量**：用"准确率下降 / 控制组超随机准确率"量化效应，参考点 0/1，无需额外基线。
5. **失效诊断**：把未通过效度的对定位到"答案预算过小"（增大预算即恢复）或"扰动无效"等具体原因。

## 关键创新
1. **首次为干预式忠实性度量建立效度准则**：把"可解释性"这个隐含前提变成可操作的回放有效性 + 干预有效性两条检验。
2. **无基线比值度量**：设计参考点落在 0/1 的度量，摆脱对额外基线的依赖，使用成本低。
3. **失效模式可诊断**：能识别"答案预算过小"（重解码即恢复）与"扰动无效"两类典型失效，指导实验设计。

## 实验结果

- **回放有效性**：128 token 预算下 30/135 对失败；4096 token 预算下 22 个失败对全部通过——准则准确检测到预算过小。
- **干预有效性**：另有 26 对失败，扰动仅在 28% 受检条目上改变可恢复答案（效应 0.605），显著弱于通过对的 55%（效应 0.746）。
- **截断基线**：小预算下 6 个失败对的截断基线为负，进一步佐证预算不足。
- **临床估计敏感性**：移除链中的答案陈述使 16 对（4 模型）的临床估计值下降 45%，说明数字对干扰高度敏感。
- **成本**：每受检条目仅需 1 次 teacher-forced 条件 + 3 次评估器调用。

## 深度分析

### 优点
1. **方法论贡献清晰**：把"测量可解释性"从口号变为可执行的效度检验，对可解释性研究的方法论严谨性有实质推动。
2. **诊断性强**：不止判断"是否可解释"，还能定位"为什么不可解释"（预算过小 vs 扰动无效），实验指导价值高。
3. **成本可控**：每条目仅 1+3 次调用，易于被现有研究采纳。

### 局限
1. **聚焦干预式度量**：效度准则针对 teacher-forced 干预范式，对基于探针（probing）、自然语言归因等其他忠实性度量范式不直接适用。
2. **扰动生成器自身偏差**："风格匹配、语义保持"依赖生成器质量，控制/扰动若不满足前提，准则的判定也会受影响。
3. **临床场景的迁移性**：移除答案陈述导致 45% 下降的结果说明临床估计脆弱，但也可能受特定任务（医疗问答）特性影响，泛化性需更多领域验证。

### 与大语言模型领域的关系
本文属于"思维链忠实性/可解释性评估"路线，与因果干预（causal intervention）、归因（attribution）、可解释性基准等工作交叉。它为 CoT 忠实性测量引入"测量效度"这一计量学视角，是让可解释性研究走向严谨、可复现的重要一环。

## 个人评价
一篇方法论价值突出的可解释性工作：切入点精准（两个前提几乎从不被检验）、检验设计干净（无基线比值 + 两条效度准则）、诊断能力强（定位预算过小与扰动无效）。虽然局限于干预式范式，但对做 CoT 忠实性评估的研究者是一份"必读的方法论体检表"。

**综合评分：8.0/10**（方法论贡献突出、诊断性强，但范式覆盖面与扰动生成偏差待补）
