---
date: "2026-12-26"
paper_id: "arXiv:2612.41057"
title: "Nesterov Policy Optimization"
authors: "Yuzhong Zhao, Lingjie Jiang, Yilin Jia, Xun Wu, Daixuan Cheng, Tengchao Lv, Zhiliang Peng, Shaohan Huang, Li Dong, Lei Cui, Furu Wei"
domain: "大语言模型"
tags:
  - 论文笔记
  - 强化学习
  - 策略优化
  - RLHF
  - 大语言模型
quality_score: "8.0/10"
created: "2026-12-26"
updated: "2026-12-26"
status: analyzed
---

# Nesterov Policy Optimization

## 核心信息
- **论文ID**：arXiv:2612.41057
- **作者**：Yuzhong Zhao, Lingjie Jiang, Yilin Jia, Xun Wu, Daixuan Cheng, Tengchao Lv, Zhiliang Peng, Shaohan Huang, Li Dong, Lei Cui, Furu Wei
- **机构**：Microsoft Research（微软）
- **发布时间**：2026-12-24
- **分类**：cs.LG, cs.CL
- **链接**：[arXiv](https://arxiv.org/abs/2612.41057) | [PDF](https://arxiv.org/pdf/2612.41057)
- **代码**：https://github.com/callsys/NPO

## 摘要翻译

### 英文摘要
Reinforcement learning (RL) with verifiable rewards substantially improves the reasoning ability of large language models (LLMs), yet realistic off-policy training exposes a sharp trade-off between advancing task-specific capability and preserving general capability. To maximize task-specific gains while keeping general capability intact, we propose Nesterov Policy Optimization (NPO), an off-policy RL algorithm derived from Policy Mirror Descent with a Nesterov-updated anchor policy.

### 中文翻译
带可验证奖励的强化学习（RL）能显著提升大语言模型（LLM）的推理能力，但现实的离策略（off-policy）训练在"提升任务特定能力"与"保持通用能力"之间暴露出尖锐的权衡。为在保持通用能力的同时最大化任务特定收益，本文提出 Nesterov Policy Optimization（NPO），一种从 Policy Mirror Descent 派生、带 Nesterov 更新锚定策略的离策略 RL 算法。

### 核心要点提炼
- **研究背景**：LLM 推理 RL 常用 GRPO / Score Centering 等算法，在离策略、异步 rollout 下会不稳定，出现任务精度崩塌、通用文本困惑度漂移。
- **研究动机**：在现实离策略训练设置下，同时保持任务能力与通用能力。
- **核心方法**：NPO —— 基于 Policy Mirror Descent，用 Nesterov 更新的锚定策略（慢参数平均 + lookahead）正则化更新，采用 ratio-free 的 mirror-descent 目标。
- **主要结果**：在 FP4 异步训练下防止崩塌，任务精度显著优于离策略基线，通用文本困惑度接近基座模型。
- **研究意义**：为现实离策略设置下的 LLM RL 提供简单、有原则的高奖励低遗忘路径。

## 研究背景与动机

### 领域现状
RLVR（RL with Verifiable Rewards）是提升 LLM 推理的主流范式。但真实训练往往是**离策略**的：异步 rollout、策略陈旧、训练-推理不一致（training-inference mismatch）。

### 现有方法的局限性
- GRPO、Score Centering 等常用算法在离策略、异步设置下不稳定。
- 出现"任务精度崩塌 + 通用文本困惑度大幅漂移"（即灾难性遗忘）。

### 研究动机
如何在真实的离策略设置下，最大化任务收益的同时保持通用能力（以通用预训练文本的困惑度衡量）。

## 研究问题

### 核心研究问题
能否设计一种离策略 RL 算法，在异步 rollout 与策略陈旧的情况下稳定训练，既提升任务精度、又保持通用文本困惑度接近基座模型？

## 方法概述

### 核心思想
NPO 从 **Policy Mirror Descent** 出发，引入 **Nesterov 更新的锚定策略（anchor policy）**：
- **慢参数平均**（slow parameter averaging）抑制短期漂移；
- **lookahead** 跟踪当前策略。

通过向这个"移动锚点"正则化更新，ratio-free 的 mirror-descent 目标能稳定地利用陈旧、错配的 rollout 学习。

### 方法框架

#### 整体架构
1. **锚定策略**：Nesterov 式更新（慢平均 + lookahead），作为稳定参照。
2. **Ratio-free mirror-descent 目标**：避免 ratio 带来的方差，稳定离策略更新。
3. **FP4 异步训练**：在低精度、异步 rollout 的现实设置下验证。

#### 关键创新
- 将 Nesterov 加速思想引入策略优化的锚定机制。
- ratio-free 目标适配离策略、陈旧样本。

## 实验结果

### 主要结果
- 在推理与多环境 agentic RL 基准、FP4 异步训练下，NPO 防止崩塌。
- 任务精度显著优于强离策略基线。
- 通用文本困惑度保持接近基座模型。

## 深度分析

### 研究价值评估

#### 理论贡献
- 为离策略 LLM RL 提供有原则的稳定化方法（Policy Mirror Descent + Nesterov 锚点）。

#### 实际应用价值
- 直接适用于生产环境中的异步、低精度 RLVR 训练，缓解灾难性遗忘。

### 方法优势详解
1. **稳定性**：在现实离策略设置下防止崩塌。
2. **低遗忘**：保持通用能力（困惑度接近基座）。

### 局限性分析
- 主要验证集中在 FP4 异步设置，其他精度/同步设置下的泛化仍需验证。
- 锚点策略的额外超参数（慢平均系数、lookahead 步长）需调参。

## 我的综合评价

### 价值评分
**8.0/10** - 针对 LLM RL 的现实痛点（离策略不稳定 + 灾难性遗忘）给出简洁有原则的方案，工程价值高。

### 分项评分
| 评分维度 | 分数 | 评分理由 |
|----------|------|----------|
| 创新性 | 8/10 | Nesterov 锚点 + ratio-free 目标组合有巧思 |
| 技术质量 | 8/10 | 理论依据清晰（Policy Mirror Descent） |
| 实验充分性 | 8/10 | 推理 + agentic 多环境，FP4 异步设置 |
| 写作质量 | 8/10 | 动机明确 |
| 实用性 | 9/10 | 直击 LLM RL 训练工程痛点 |

## 相关论文
- 与 [[ARMOR_Stabilizing_On-Policy_LLM_RL_with_Off-Policy_Anchor_Samples|ARMOR]] 同关注 LLM RL 的稳定性与离策略问题。

> [!tip] 关键启示
> LLM RL 的稳定性关键不在于更激进的更新，而在于一个"移动锚点"——用 Nesterov 式的慢平均 + lookahead 提供稳定参照，ratio-free 目标则规避了离策略陈旧样本的方差。

> [!success] 推荐指数
> ⭐⭐⭐⭐ 值得阅读。做 LLM RLHF/RLVR 训练的读者应重点关注。
