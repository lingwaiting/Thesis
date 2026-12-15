---
date: "2026-12-15"
paper_id: "arXiv:2612.20811"
title: "Learning Where to Learn: Scenario Evolution for Multi-Agent Pathfinding"
authors: "Artem Pshenitsyn, Anton Andreychuk, Konstantin Yakovlev, Aleksandr Panov, Alexey Skrynnik"
domain: "强化学习与智能体"
tags:
  - 论文笔记
  - 强化学习与智能体
  - 多智能体路径规划
  - MAPF
  - 模仿学习
  - 场景生成
  - 进化算法
  - LLM
quality_score: "8.5/10"
created: "2026-12-15"
updated: "2026-12-15"
status: analyzed
---

# Learning Where to Learn: Scenario Evolution for Multi-Agent Pathfinding

## 核心信息
- **论文ID**：arXiv:2612.20811
- **作者**：Artem Pshenitsyn, Anton Andreychuk, Konstantin Yakovlev, Aleksandr Panov, Alexey Skrynnik
- **机构**：--
- **发布时间**：2026-12-13
- **会议/期刊**：arXiv 预印本（cs.LG / cs.AI / cs.MA）
- **链接**：[arXiv](https://arxiv.org/abs/2612.20811) | [PDF](https://arxiv.org/pdf/2612.20811)

## 摘要翻译

### 英文摘要
Multi-Agent Pathfinding (MAPF) is a fundamental coordination problem in which multiple agents must navigate to individual goals without collisions. Learning-based solvers shift much of the computation from online planning to offline training by learning decentralized policies from expert trajectories, and large-scale imitation learning has produced increasingly capable MAPF models. However, predefined scenario families can leave some coordination problems underrepresented in the training data. When those problems arise on unfamiliar maps, the learned policy may struggle to guide all agents to their goals. To expose agents to a wider range of coordination problems during training, we introduce Evo-MAPF, an LLM-guided evolutionary framework that synthesizes executable code for procedural MAPF scenario generators. The performance gap between the policy and the expert guides fine-tuning allocation, and validation sum-of-costs reduction scores adapted generators and governs policy updates. We fine-tune a state-of-the-art learnable MAPF policy on expert demonstrations from the evolved generators while keeping its architecture fixed. The fine-tuned policy matches or exceeds the original policy's success rate in every held-out test setting, with gains of up to 59.4 percentage points. On solved scenarios, it also reduces relative sum of costs by up to 52%.

### 中文翻译
多智能体路径规划（MAPF）是一项基础性协调问题：多个智能体需在不发生碰撞的前提下各自导航到目标。基于学习的方法通过从专家轨迹学习去中心化策略，把大量计算从在线规划转移到离线训练，大规模模仿学习已产生越来越强的 MAPF 模型。然而，预定义的场景族可能会让某些协调问题在训练数据中代表性不足；当这些问题出现在陌生地图上时，所学策略可能难以把所有智能体引导到目标。为在训练中让智能体接触更广泛的协调问题，本文提出 Evo-MAPF——一个 LLM 引导的进化框架，合成程序化 MAPF 场景生成器的可执行代码。策略与专家之间的性能差距引导微调预算分配，验证集上的总成本缩减分数对生成器进行适配评分并决定策略更新。作者在保持架构不变的前提下，用进化生成器产出的专家示范对 SOTA 可学习 MAPF 策略进行微调。微调后的策略在**所有**留出测试设置上的成功率匹配或超过原策略，最高提升 59.4 个百分点；在可解场景上，相对总成本最高降低 52%。

### 核心要点提炼
- **研究背景**：学习型 MAPF 求解器靠离线模仿专家轨迹，训练数据分布决定泛化能力。
- **研究动机**：固定场景族会让某些协调问题在训练中缺位，陌生地图上策略会失手。
- **核心方法**：Evo-MAPF——用 LLM 进化出程序化场景生成器，自动扩充训练分布。
- **主要结果**：所有留出设置成功率匹配/超过原策略（最高 +59.4pp），成本最高降 52%。
- **研究意义**：把「训练数据分布设计」本身变成可优化对象，而非手工挑场景。

## 研究背景与动机

### 领域现状
MAPF 的学习型方法（尤其是大规模模仿学习训练的「learnable MAPF」策略）已在离线训练阶段取代大量在线搜索，成为效率与成功率的新 SOTA。其核心假设是：训练场景分布足够覆盖部署时遇到的协调难题。

### 现有方法的局限性
1. **固定场景族**：手工或启发式设计的场景生成器只能覆盖有限的协调模式。
2. **分布缺口**：当陌生地图上出现训练中罕见的协调问题（如特定拥堵拓扑、对称冲突）时，策略难以把所有智能体送到目标。

### 研究动机
与其手工猜测「哪些场景值得训练」，不如让一个进化过程自动发现并生成那些「当前策略还搞不定」的场景，从而针对性地补齐训练分布的短板。

## 研究问题

**核心研究问题**：能否用一个 LLM 引导的进化框架自动合成 MAPF 场景生成器，使固定架构的策略在陌生地图上仍保持高成功率与低成本？

## 方法概述

### 核心思想
Evo-MAPF 把「场景生成器」当作被进化的个体（基因组 = 一段可执行代码），LLM 负责变异与合成。适应度由两个信号驱动：策略与专家的性能差距（决定补哪类场景）、验证集总成本缩减（决定保留哪些生成器），从而形成一个「生成场景 → 微调策略 → 评估差距 → 再进化场景」的闭环。

### 方法框架

#### 整体架构

![[2612.20811_fig1.png|800]]

> 图1：Evo-MAPF 的 LLM 引导场景进化与策略微调闭环。

#### 各模块详细说明

**模块1：LLM 引导的生成器进化（Scenario Evolution）**
- **功能**：合成程序化 MAPF 场景生成器的可执行代码。
- **输入**：现有生成器群体 + 策略当前性能画像。
- **输出**：一组可执行的、产生新协调难题的场景生成器。
- **关键技术**：以「策略-专家性能差距」为信号，指导 LLM 变异出针对性的新场景。

**模块2：适应度评估（Fitness）**
- **功能**：给每个生成器打分，决定保留还是淘汰。
- **处理流程**：
  1. 用验证集总成本缩减（sum-of-costs reduction）为生成器打分。
  2. 高分生成器被保留，继续参与下一轮进化与策略更新。
- **关键技术**：用「是否提升策略」而非「场景本身难不难」作为选择压力。

**模块3：策略微调（Policy Fine-tuning）**
- **功能**：用进化生成器产出的专家示范微调 SOTA 可学习 MAPF 策略。
- **约束**：架构固定不变，仅更新参数。

### 方法架构图
核心是「LLM 进化生成器 ↔ 策略微调」的双向闭环（见上图）。与传统 MAPF 学习方法的本质区别在于：**训练分布本身被端到端地优化**。

## 实验结果

### 实验目标
验证进化出的场景分布能否在陌生地图上提升固定架构策略的成功率与成本表现。

### 主要结果
- **成功率**：在**每一个**留出测试设置上，微调后策略匹配或超过原策略，最高提升 **59.4 个百分点**。
- **成本**：在可解场景上，相对总成本（sum of costs）最高降低 **52%**。

> 注：具体测试设置数量与基准对比表见原文实验部分。

## 深度分析

### 研究价值评估
- **理论贡献**：把「课程/场景设计」从人工启发式升级为「可进化的程序合成」，为学习型多智能体系统提供了一个通用的数据增强范式。
- **实际应用**：对仓储物流、机器人编队、游戏 NPC 调度等真实 MAPF 场景有直接迁移价值。
- **领域影响**：与「LLM 合成训练数据 / 环境生成」这一大方向（如 world model、环境设计）形成呼应。

### 局限性
- 依赖一个 SOTA 可学习 MAPF 策略作为起点与专家示范来源，冷启动成本高。
- 摘要未说明进化轮数与计算开销，LLM 合成代码的正确性过滤是关键工程细节。
- 评测限于 MAPF，能否推广到更一般多智能体协调任务未验证。

### 未来工作
- 推广到一般多智能体强化学习任务（非路径规划）。
- 探索端到端联合优化生成器与策略（而非交替微调）。
- 结合 open-ended 环境生成，突破固定任务分布。

### 与相关工作对比
- **vs 固定场景族训练**：Evo-MAPF 动态发现分布缺口，而非被动覆盖。
- **vs 人工课程学习**：用进化 + LLM 自动搜索，减少人工设计。
- 相关笔记：[[MAPF|Multi-Agent Pathfinding]]、[[模仿学习|Imitation Learning]]
