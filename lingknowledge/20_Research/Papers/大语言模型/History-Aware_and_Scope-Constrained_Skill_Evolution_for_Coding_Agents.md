---
date: "2026-12-20"
paper_id: "arXiv:2612.28888"
title: "History-Aware and Scope-Constrained Skill Evolution for Coding Agents"
authors: "Xuyang Zheng, Zhonghao Jiang, Zhongxin Liu, Tao Jiang, Jianfeng Chen, Shuiguang Deng"
domain: "大语言模型"
tags:
  - 论文笔记
  - 大语言模型
  - 编码智能体
  - 知识自进化
  - 技能演化
  - 软件工程
quality_score: "8.0/10"
related_papers: []
created: "2026-12-20"
updated: "2026-12-20"
status: analyzed
---

# History-Aware and Scope-Constrained Skill Evolution for Coding Agents

## 核心信息
- **论文ID**：arXiv:2612.28888
- **作者**：Xuyang Zheng, Zhonghao Jiang, Zhongxin Liu, Tao Jiang, Jianfeng Chen, Shuiguang Deng
- **机构**：浙江大学（Zhejiang University）
- **发布时间**：2026-12-17
- **会议/期刊**：arXiv 预印本（cs.AI / cs.CL / cs.SE）
- **链接**：[arXiv](https://arxiv.org/abs/2612.28888) | [PDF](https://arxiv.org/pdf/2612.28888)
- **引用**：--

## 摘要翻译

### 英文摘要
Large language model (LLM)-based coding agents have made substantial progress in automated software engineering, and recent studies further enable them to accumulate reusable knowledge from completed task trajectories. However, as code repositories continuously evolve, accumulated knowledge may become outdated or even mislead agents on new tasks, making it necessary for knowledge to evolve alongside the repository. Existing knowledge self-evolution methods typically update knowledge based on its current state and newly acquired experience, overlooking both the history of successive updates and the scope within which knowledge remains applicable. This leads to knowledge degeneration as repeated updates make knowledge increasingly redundant or overly task-specific, and cross-repository contamination as repository-specific experience is inappropriately used to modify knowledge beyond its applicable scope. To address these limitations, we propose EvoGraph, a history-aware and scope-constrained framework for knowledge self-evolution in coding agents that represents reusable knowledge as skills. To mitigate knowledge degeneration, EvoGraph maintains an Evolution History Graph (EHG) that preserves historical skill versions and their revision, derivation, and consolidation relations, enabling proposed updates to be assessed against earlier versions and evolution-related skills. To reduce cross-repository contamination, the EHG further records the repository scope of each skill, based on which EvoGraph constrains both skill retrieval and skill updates, restricting inappropriate knowledge reuse and modification across repositories. Experiments on SWE-bench Verified and Pro with Qwen3.6-27B, GPT-5 mini, DeepSeek-V4-Flash, and GPT-6-Luna show that EvoGraph achieves average relative improvements of 6.90%-14.04% in resolution rate over all baselines across the four models.

### 中文翻译
基于大语言模型（LLM）的编码智能体在自动化软件工程中已取得长足进步，近年研究进一步让它们能从已完成的任务轨迹中积累可复用知识。然而，随着代码仓库持续演化，积累的知识可能过时、甚至在新任务上误导智能体，因此知识需要与仓库一同演化。现有的知识自演化方法通常只根据知识的当前状态和新获得的经验来更新知识，忽略了**连续更新的历史**与**知识仍适用的范围**这两点。这导致两个问题：一是**知识退化**——反复更新使知识日益冗余或过度任务特化；二是**跨仓库污染**——仓库专属的经验被不恰当地用于修改超出其适用范围的通用知识。为解决这些局限，本文提出 **EvoGraph**，一个面向编码智能体知识自演化的"历史感知、范围约束"框架，把可复用知识表示为**技能（skill）**。为缓解知识退化，EvoGraph 维护一张**演化历史图（Evolution History Graph, EHG）**，保存历史技能版本及其修订（revision）、派生（derivation）、合并（consolidation）关系，从而能对照早期版本和演化相关技能来评估新提出的更新。为减少跨仓库污染，EHG 还记录每个技能的**仓库适用范围**，据此约束技能的检索与更新，限制跨仓库的不当知识复用与修改。在 SWE-bench Verified 与 Pro 上，用 Qwen3.6-27B、GPT-5 mini、DeepSeek-V4-Flash、GPT-6-Luna 四个模型实验表明，EvoGraph 在四个模型上相对所有基线平均提升 6.90%-14.04% 的解决率。

### 核心要点提炼
- **研究背景**：LLM 编码智能体能从历史任务轨迹积累技能，但仓库演化使技能易过时，需要知识随仓库一起演化。
- **研究动机**：现有知识自演化方法忽略"更新历史"与"适用范围"，导致知识退化与跨仓库污染。
- **核心方法**：EvoGraph 用演化历史图（EHG）记录技能版本关系与仓库范围，约束检索与更新。
- **主要结果**：四个模型上解决率相对基线平均提升 6.90%-14.04%。

## 研究背景与动机

### 领域现状
LLM 编码智能体（如 SWE-agent、OpenHands 等）在自动修复、自动生成代码上表现突出。为了让智能体"越用越聪明"，近年出现"知识自演化"路线：从已完成任务的成功轨迹中提炼可复用的技能/知识，供后续任务检索使用。

### 现有方法的局限性
1. **忽略更新历史**：只基于"当前技能状态 + 新经验"更新，反复更新后技能趋于冗余或过度任务特化（知识退化）。
2. **忽略适用范围**：仓库专属经验被错误地用于修改通用技能，造成跨仓库污染。
3. **检索与更新未分离范围**：技能被当作全局共享，未区分其适用的仓库边界。

### 研究动机
把技能演化建模为一个**带版本历史、带范围约束**的持续更新过程——既要知道"这个技能是怎么一步步改过来的"，也要知道"它在哪些仓库里有效"，从而让知识既能随仓库演化，又不污染其他仓库。

## 研究问题

核心研究问题：**如何让 LLM 编码智能体的可复用技能在随仓库演化时，既能避免知识退化（冗余/过特化），又能避免跨仓库污染，从而持续提升新任务的解决率？**

## 方法概述

### 核心思想
EvoGraph 用一张**演化历史图（EHG）** 统一管理技能的两类元信息：①**版本关系**（修订、派生、合并）刻画技能如何演化，评估新更新时可对照历史版本，防止退化；②**仓库范围** 刻画技能适用于哪些仓库，约束检索与更新，防止跨仓库污染。这样，技能更新从"只看当前状态"升级为"看历史 + 看范围"。

### 方法框架

#### 整体架构

![[2612.28888_fig1.png|600]]

> 图 1：EvoGraph 框架概览——EHG 维护技能版本关系与仓库范围，约束技能的检索与更新（论文 overview 图）。

![[2612.28888_fig2.png|600]]

> 图 2：技能随仓库演化过程中的数量与质量变化（skill growth 图）。

#### 关键步骤
1. **技能表示**：把可复用知识表示为"技能"，每条技能附带其来源轨迹、版本信息与适用仓库。
2. **构建 EHG**：记录技能的历史版本及其修订/派生/合并关系，形成可追溯的演化图。
3. **历史感知的更新评估**：提出新更新时，对照 EHG 中早期版本与演化相关技能，评估更新是否会引入冗余或过特化。
4. **范围约束的检索与更新**：根据技能的仓库范围，限制其只能被相应仓库检索与修改，阻断跨仓库污染。

## 关键创新
1. **演化历史图（EHG）**：首次把技能演化的版本关系（修订/派生/合并）显式结构化，让更新评估可对照历史，缓解知识退化。
2. **范围约束的演化**：把"仓库适用范围"纳入技能的检索与更新，直接针对跨仓库污染这一此前被忽视的问题。
3. **通用且低成本**：方法不依赖特定模型，在四个主流模型上一致提升，且以技能图方式组织，开销可控。

## 实验结果

![[2612.28888_fig3.png|600]]

> 图 3：SWE-bench Pro 上不同预算下的解决率曲线（budget curve Pro）。

![[2612.28888_fig4.png|600]]

> 图 4：SWE-bench Verified 上不同预算下的解决率曲线（budget curve Verified）。

![[2612.28888_fig5.png|600]]

> 图 5：典型案例——EvoGraph 如何通过历史与范围约束避免退化与污染（case study）。

- **主结果**：在 SWE-bench Verified 与 Pro 上，Qwen3.6-27B、GPT-5 mini、DeepSeek-V4-Flash、GPT-6-Luna 四个模型相对所有基线平均提升 **6.90%-14.04%** 的解决率。
- **一致性**：四个不同规模/家族的模型上均有效，说明方法的模型无关性。
- **消融/案例**：案例研究显示 EHG 的历史感知与范围约束分别对"防退化"与"防污染"起作用。

## 深度分析

### 优点
1. **问题定义到位**：把知识自演化中的"退化"与"污染"两个失败模式明确区分并分别对症下药，洞见清晰。
2. **机制可解释**：EHG 的版本关系与范围约束直观、可追踪，比黑盒式知识积累更可控。
3. **实验扎实**：覆盖四个模型、两个主流基准，一致的正向提升增强了结论可信度。

### 局限
1. **增量幅度有限**：6.90%-14.04% 是相对提升，绝对收益仍需在更难的仓库级任务上验证。
2. **技能提取依赖轨迹质量**：EHG 的好坏受上游"从轨迹提炼技能"的质量制约，文中未深入讨论弱轨迹的影响。
3. **范围粒度**：以仓库为范围单位，对跨仓库但语义相似的知识复用（本应共享的通用技能）是否过度保守，值得探讨。

### 与大语言模型领域的关系
本文属于"LLM 智能体的记忆与知识管理"这一活跃方向，与"从轨迹蒸馏技能""Agent 经验回放"等工作同源。它的特色是把知识管理从"静态知识库"推进到"带版本历史、带适用范围的演化图"，与 RAG、长期记忆等路线形成互补，为可演化的智能体知识系统提供了结构化方案。

## 个人评价
一篇工程与洞见兼备的编码智能体知识演化工作：EHG 的"历史 + 范围"双约束直击知识自演化的真实痛点，实验在四个模型上一致验证，可落地性强。虽然绝对收益有限、依赖上游技能质量，但为"会自我演化的编码智能体"提供了一条清晰、可解释的技术路线。

**综合评分：8.0/10**（问题定义清晰、机制可解释、实验扎实，但增量幅度与技能提取依赖有待进一步验证）
