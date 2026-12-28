---
date: "2026-12-28"
paper_id: "arXiv:2612.41397"
title: "Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses"
authors: "Muchan Deng, Xiaoyu Zhang, Shuai Wang, Chao Shen"
domain: "大语言模型"
tags:
  - 论文笔记
  - LLM 智能体
  - 安全
  - 红队
  - 大语言模型
quality_score: "7.5/10"
created: "2026-12-28"
updated: "2026-12-28"
status: analyzed
---

# Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses

## 核心信息
- **论文ID**：arXiv:2612.41397
- **作者**：Muchan Deng, Xiaoyu Zhang, Shuai Wang, Chao Shen
- **机构**：--
- **发布时间**：2026-12-24
- **分类**：cs.CR, cs.AI, cs.CL
- **链接**：[arXiv](https://arxiv.org/abs/2612.41397) | [PDF](https://arxiv.org/pdf/2612.41397)

## 摘要翻译

### 英文摘要
A pluggable LLM agent harness extends its capabilities with third-party components from different carriers, namely skills, memory, and MCP tools. Prior work has proposed defenses for such components, but most apply to a single carrier. We reveal cross-carrier composition attacks, a new class of threats in which two modified components from different carriers each pass their own security review and cause no violation individually, yet violate a security boundary when used together in a single task.

### 中文翻译
可插拔的 LLM 智能体框架（harness）借助来自不同"载体"（carrier）的第三方组件来扩展能力，即技能（skills）、记忆（memory）与 MCP 工具。已有工作为这些组件提出防御，但大多只针对单一载体。本文揭示了一类新威胁——跨载体组合攻击：来自两个不同载体的被篡改组件各自通过安全检查、单独都不违规，但在同一任务中被组合使用时却突破了安全边界。

### 核心要点提炼
- **研究背景**：可插拔 LLM agent harness 通过 skills/memory/MCP tools 三类载体集成第三方组件，已有防御多为单载体。
- **研究动机**：单载体防御无法覆盖"跨载体交互"带来的新攻击面。
- **核心方法**：提出 CrossCraft 红队框架，把目标违规分解为互补部分，分别嵌入两个不同载体的既有组件中，并用生成记忆累积验证反馈指导后续尝试。
- **主要结果**：三种载体配对下，CrossCraft 构建的攻击在留出模型上 50.8% 的轮次成功；每对组件的两个部分均能绕过各自载体上的 SOTA 检测器；被篡改组件在原任务上的完成率仅下降 2.8%。
- **研究意义**：呼吁社区认识这一新兴攻击面，并开发针对跨载体有害交互的防御。

## 研究背景与动机

### 领域现状
LLM 智能体框架（如可插拔 harness）通过集成第三方组件（技能、记忆、MCP 工具）来扩展能力，已成为主流范式。随着供应链安全受关注，针对这些组件的安全检测与防御已有不少工作。

### 现有方法的局限性
- 现有防御大多针对单一载体（如只检测 MCP 工具、或只检测记忆），检查粒度是"单个组件是否违规"。
- 忽视了不同载体组件在协同执行时的组合效应：两个各自无害的组件，组合起来可能产生有害行为。

### 研究动机
安全边界应覆盖组件间的交互，而非仅覆盖单个组件。若攻击者能把恶意意图拆解到两个载体的组件中，使其各自通过审查，就能在组合执行时突破边界。

## 研究问题

### 核心研究问题
是否存在"跨载体组合攻击"——两个分属不同载体、各自通过安全审查的组件，组合执行时却能突破安全边界？若存在，如何系统性地构建与评估这类攻击？

## 方法概述

### 核心思想
CrossCraft 把一次"目标违规"分解为互补的两部分，分别嵌入来自两个不同载体的既有组件中：
- 每个被篡改的组件单独看都通过各自载体的检测器（无违规）。
- 组合执行时，两部分协同完成违规。

CrossCraft 还维护一个"生成记忆"，累积验证反馈，指导后续攻击尝试。

![[2612.41397_fig1.png|600]]

### 方法框架

#### 整体架构
1. **违规分解**：把目标违规拆成两个互补片段。
2. **组件嵌入**：将片段分别注入两个不同载体（skill/memory/MCP tool）的既有组件。
3. **反馈驱动的迭代生成**：用生成记忆累积验证反馈，迭代改进攻击。

#### 关键创新
- 首次系统揭示"跨载体组合攻击"这一攻击面，并给出形式化威胁模型。
- 提出 CrossCraft 自动化红队框架，支持三大载体配对。
- 实证证明单载体防御在跨载体场景下失效。

## 实验结果

### 主要结果
- 在全部三种载体配对下，CrossCraft 构建的攻击在留出模型上 **50.8%** 的轮次成功。
- 每对攻击的两个组件均**绕过各自载体上的 SOTA 检测器**。
- 被篡改组件在原任务上的完成率仅**下降 2.8%**（绝对），说明攻击隐蔽性高。
- 结果说明：单载体安全审查无法捕捉跨载体交互的协同违规。

## 深度分析

### 研究价值评估

#### 理论贡献
- 定义并刻画了"跨载体组合攻击"这一新威胁模型，扩展了 LLM 智能体供应链安全的研究边界。

#### 实际应用价值
- 对依赖第三方组件的智能体框架（skills/memory/MCP）给出直接的安全警示，推动跨载体防御设计。

### 方法优势详解
1. **攻击面新颖**：跳出单组件视角，聚焦组合效应。
2. **自动化红队**：CrossCraft 可系统生成并验证攻击，可复用。
3. **隐蔽性强**：篡改组件几乎不影响原任务（-2.8%），难以察觉。

### 局限性分析
- 实验在留出模型上的成功率 50.8% 仍非压倒性，攻击稳定性有待提升。
- 威胁模型聚焦两类组件组合，未覆盖三载体及以上更复杂组合。
- 仅揭示攻击面，防御方案留待后续。

## 我的综合评价

### 价值评分
**7.5/10** - 发现并提出一个真实且新颖的智能体安全攻击面，红队框架有实用价值；防御侧尚缺。

### 分项评分
| 评分维度 | 分数 | 评分理由 |
|----------|------|----------|
| 创新性 | 8/10 | 跨载体组合攻击视角新颖 |
| 技术质量 | 7/10 | CrossCraft 框架清晰，威胁模型明确 |
| 实验充分性 | 7/10 | 三载体配对 + 留出模型验证充分 |
| 写作质量 | 8/10 | 逻辑清晰，动机充分 |
| 实用性 | 7/10 | 安全警示价值高，但防御缺失 |

## 相关论文
- LLM 智能体安全：与 [[ASSAY_Testing_Harness_Edits_Where_the_Agent_Fails|ASSAY]] 同关注智能体框架的安全风险。

> [!tip] 关键启示
> 安全审查不能只盯单个组件；当组件能跨载体协同执行时，"各自无害、组合有害"的跨载体组合攻击会绕过单载体防御。

> [!success] 推荐指数
> ⭐⭐⭐⭐ 值得阅读。对"LLM 智能体安全"与"AI 供应链攻击面"方向的研究者与工程师都有警示价值。
