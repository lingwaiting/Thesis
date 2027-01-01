---
date: "2027-01-01"
paper_id: "arXiv:2612.48915"
title: "EviMap: Measured Evidence as Memory for Self-Improving LLM Agent Harnesses"
authors: "Yan Zhan, Ziteng Feng, Yuxiang Xie, Zhenyu Cui, Mengkai Hou, Wanting Zhang, Tingyuan Zhu, Xin Wang, Yunze Song, Shaobo Liu, Zhijun Gao"
domain: "大语言模型"
tags:
  - 论文笔记
  - LLM-Agent
  - 自改进
  - 记忆
  - 提示工程
  - 工具使用
  - Agent-Harness
quality_score: "9.03/10"
created: "2027-01-01"
updated: "2027-01-01"
status: analyzed
---

# EviMap: Measured Evidence as Memory for Self-Improving LLM Agent Harnesses

## 核心信息
- **论文ID**：arXiv:2612.48915
- **作者**：Yan Zhan, Ziteng Feng, Yuxiang Xie, Zhenyu Cui, Mengkai Hou, Wanting Zhang, Tingyuan Zhu, Xin Wang, Yunze Song, Shaobo Liu, Zhijun Gao
- **机构**：--
- **发布时间**：2026-12-30
- **类别**：cs.AI, cs.CL, cs.LG
- **链接**：[arXiv](https://arxiv.org/abs/2612.48915) | [PDF](https://arxiv.org/pdf/2612.48915)
- **引用**：--

## 摘要翻译

### 英文摘要

When an agent solves a task after an edit to its harness, would it have succeeded anyway? We independently retest 63 apparent fixes on OfficeQA. In 23 cases, all prior attempts had failed. Even in this group, the original harnesses achieve a mean pass rate of 31.9% over six new trials per case. We introduce EviMap, a shared memory for optimizing the prompts, tools, and control logic of language agents. EviMap uses task histories to guide edits and assesses overall gains separately from individual fixes. Across three searches per method, EviMap improves mean test accuracy over the Meta-Harness baseline in VERSE by 6.3 percentage points on OfficeQA and 8.6 on BrowseComp-Plus. The two methods perform similarly on AppWorld. Even when the evaluator uses these histories, replacing the proposer's diary with the map and its guidance raises mean OfficeQA accuracy from 62.6% to 64.8%.

### 中文翻译

当一个智能体在对它的 harness 做出修改后成功解决了任务时，它是否本来就能成功？我们对 OfficeQA 上的 63 个"表面上的修复"进行了独立重测。其中 23 个案例中，此前所有尝试都失败了；但即便在这一组里，原始 harness 在每案例 6 次新试验下也取得了 31.9% 的平均通过率。我们引入 EviMap——一种用于优化语言智能体的提示词、工具与控制逻辑的**共享记忆**。EviMap 利用任务历史来指导修改，并把整体增益与单个修复分开评估。在每种方法各做三次搜索的条件下，EviMap 在 VERSE 中相较 Meta-Harness 基线，把 OfficeQA 上的平均测试准确率提升了 6.3 个百分点、在 BrowseComp-Plus 上提升了 8.6 个百分点；两种方法在 AppWorld 上表现相近。即便当评估器也使用这些历史记录时，把提出者（proposer）的"日记"替换为 map 及其指导，也能把 OfficeQA 平均准确率从 62.6% 提升到 64.8%。

### 核心要点提炼
- **研究背景**：LLM 智能体 harness（提示词+工具+控制逻辑）的自动优化中，"单个修复是否真的有效"很难判断，存在大量伪修复（本来就能成功）。
- **研究动机**：需要一种用**任务历史**驱动的共享记忆，把"整体增益"与"单个修复"分开评估，从而避免把偶然成功误判为有效改进。
- **核心方法**：EviMap——以任务历史为证据的共享记忆，指导对提示词/工具/控制逻辑的编辑，并独立评估整体增益。
- **主要结果**：在 VERSE 框架下，OfficeQA +6.3pp、BrowseComp-Plus +8.6pp；用 map 替代 proposer 的 diary 进一步提升 OfficeQA 准确率。
- **研究意义**：为自改进智能体提供了更可靠的评估与记忆机制，强调"测量证据"而非"表面修复"。

## 研究背景与动机

### 领域现状
LLM 智能体的自动优化（self-improvement）通常围绕修改 harness——即提示词、工具集、控制逻辑——来提升任务成功率。已有工作（如 Meta-Harness、自动 prompt 优化）会在验证集上报告"修复"带来的准确率提升。

### 现有方法的局限性
- **伪修复问题**：一次成功可能是任务本身具有随机可解性，而非修改真正有效。作者重测发现，即使此前全部失败的案例，原始 harness 也能以 31.9% 的通过率偶然成功——说明"表面修复"的信号高度噪声。
- **缺乏整体增益评估**：现有方法聚焦单个修复的局部效果，没有区分"这个修复让整体变好"与"这个修复恰好在一个本可成功的样本上成功"。
- **记忆机制粗糙**：proposer 的"日记"（diary）是非结构化的，无法作为可靠的证据指导后续编辑。

### 研究动机
需要一种**共享的、以测量证据为内容的记忆**（EviMap），用任务历史指导 harness 编辑，并把"整体增益"与"单个修复"分离评估，从而更可靠地驱动自改进。

## 研究问题

### 核心研究问题
如何为 LLM 智能体的 harness 自优化构建可靠的记忆机制，使其能（1）用任务历史证据指导对提示词/工具/控制逻辑的编辑，（2）把整体增益与单个修复分开评估，避免伪修复？

## 方法概述

### 核心思想
EviMap 是一个**共享记忆**：它把每个任务的执行历史（尝试、结果）组织为可查询的"测量证据"，用于指导 harness 的编辑；同时在评估上分离"整体增益"与"单个修复"的贡献，从而得到更可信的自改进信号。

### 方法框架

#### 整体架构
![[2612.48915_overview_p1.png|700]]

> 图：EviMap 概览。左侧为智能体 harness 的执行，中间是 EviMap 共享记忆（记录任务历史与证据），右侧据此指导对提示词、工具、控制逻辑的编辑，并独立评估整体增益。

核心组件：

1. **共享记忆（EviMap）**：跨任务存储执行历史，记录每次尝试的输入、行为与结果，作为"测量证据"。
2. **历史驱动的编辑指导**：用 EviMap 中的证据来引导 proposer 对提示词、工具、控制逻辑的编辑。
3. **整体增益 vs 单个修复的分离评估**：不只看单个修复是否成功，而是评估它在整体测试集上的净增益。
4. **替换 proposer 日记**：用 map 及其指导替代非结构化的 diary，进一步减少噪声。

![[2612.48915_concept_p1.png|700]]

> 图：EviMap 的概念示意，说明"证据记忆"如何连接任务历史与 harness 编辑决策。

## 关键创新
- **测量证据作为记忆**：把任务历史升级为可查询的"测量证据"，而非粗糙的日记。
- **分离整体增益与单个修复**：用独立重测揭示伪修复问题，建立更严谨的自改进评估标准。
- **共享记忆跨任务复用**：EviMap 是共享的，可跨任务累积证据，指导后续优化。
- **实证伪修复**：63 个表面修复中有 23 个此前全部失败，但原始 harness 仍以 31.9% 偶然通过——这一发现对自改进评估有警示意义。

## 实验结果

### 实验设置
- **框架**：VERSE，对比 Meta-Harness 基线。
- **基准**：OfficeQA、BrowseComp-Plus、AppWorld。
- **方法**：每种方法各做三次搜索。

### 关键结果
- EviMap 相较 Meta-Harness 基线，OfficeQA 平均测试准确率 **+6.3pp**、BrowseComp-Plus **+8.6pp**；AppWorld 上两者相近。
- 把 proposer 的 diary 替换为 map 及其指导后，OfficeQA 平均准确率从 **62.6% → 64.8%**。
- 独立重测揭示：原始 harness 在"全失败"案例上仍有 31.9% 的偶然通过率，凸显伪修复信号的高噪声。

## 深度分析

### 研究价值
- **方法论**：对自改进智能体领域提出"伪修复"这一被忽视的评估陷阱，推动更严谨的评测。
- **记忆设计**：把证据记忆与编辑决策解耦，提供了可复用的自改进组件。
- **实践**：EviMap 的增益在 OfficeQA 与 BrowseComp-Plus 上稳健，具备落地价值。

### 局限性
- AppWorld 上 EviMap 与 Meta-Harness 相近，说明方法并非在所有任务类型上都有优势。
- 摘要未展开 EviMap 的具体数据结构与检索机制，其工程实现细节待读全文。
- "整体增益"评估虽更严谨，但三次搜索的样本量仍有限。

### 未来工作
- 探索 EviMap 在更多 agent 基准与更长优化 horizon 上的表现。
- 研究更细粒度的证据表示（如因果归因：哪个编辑真正带来了增益）。
- 把 EviMap 与强化学习式的 harness 优化结合。

## 相关论文对比
- 对比 [[FullStackArena_Evaluating_Browser_Agents_in_Dynamic_and_Temporally_Evolving_Full-Stack_Environments|FullStackArena]]：FullStackArena 关注浏览器智能体的评测环境；EviMap 关注智能体 harness 的自改进与记忆，两者可互补——EviMap 可作为在 FullStackArena 上优化的记忆组件。
- 对比 [[ProtoGuard_Safe_and_Token-Efficient_LLM_Agent_Interaction_Through_Formal_Contracts|ProtoGuard]]（见今日推荐）：ProtoGuard 用形式化合约约束 agent 交互，EviMap 用证据记忆指导 harness 编辑，分属"安全约束"与"自改进记忆"两条路线。
- 在"LLM 智能体自改进"研究路线上，本文以"测量证据记忆 + 分离评估"填补了可靠信号缺失的空白。
