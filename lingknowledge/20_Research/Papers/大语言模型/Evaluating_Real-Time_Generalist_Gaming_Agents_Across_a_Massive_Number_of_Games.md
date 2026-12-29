---
date: "2026-12-29"
paper_id: "arXiv:2612.43281"
title: "Evaluating Real-Time Generalist Gaming Agents Across a Massive Number of Games"
authors: "Benedikt Schink, Matin Urdu, Arian Urdu, Wayne Chi, Stephanie Milani, Chengshuai Shi, Fei Fang, Chi Jin, Karthik Narasimhan, Kiran Vodrahalli, Seth Karten"
domain: "大语言模型"
tags:
  - 论文笔记
  - 智能体
  - 游戏基准
  - 持续学习
  - 实时决策
  - 视觉语言模型
quality_score: "7.6/10"
created: "2026-12-29"
updated: "2026-12-29"
status: analyzed
---

# Evaluating Real-Time Generalist Gaming Agents Across a Massive Number of Games

## 核心信息
- **论文ID**：arXiv:2612.43281
- **作者**：Benedikt Schink, Matin Urdu, Arian Urdu, Wayne Chi, Stephanie Milani, Chengshuai Shi, Fei Fang, Chi Jin, Karthik Narasimhan, Kiran Vodrahalli, Seth Karten
- **机构**：Princeton University
- **发布时间**：2026-12-27
- **分类**：cs.LG, cs.AI, cs.CL
- **链接**：[arXiv](https://arxiv.org/abs/2612.43281) | [PDF](https://arxiv.org/pdf/2612.43281)
- **主页**：https://generalistgaming.org/

## 摘要翻译

### 英文摘要
Agents are rapidly acquiring capabilities towards embodied, real-world tasks where they must act in real-time, leveraging past experience towards use in unfamiliar environments. Video games provide a challenging, human-curated suite of environments. Current gaming benchmarks use popular games, which makes the amount of overlap with frontier models' training data unclear. We introduce Generalist Gaming Agents (GG Agents), a real-time continual learning benchmark consisting of 100 real-time games across more than 10 genres. These games were selected as the hardest games from each genre from a privately curated pool of over 10,000 games whose exact identities we keep private to prevent contamination, combining broad task diversity with the hardest tasks within that diversity. One agent plays a sequence of real-time games given a brief description and keyboard and mouse input. Agents must implicitly balance real-time control and reasoning effort and leverage experience in early games to improve performance on later games, testing continual learning. GG Agents offers support for a wide variety of model types such as VLMs, decision models, and vision-language-action models. We find that state-of-the-art vision-language agents outperform decision models and gaming VLAs overall, with GPT-6.3 Astra and GPT-6.2 Sol significantly outperforming all other models. While the benchmark will remain closed source, an easier version of the benchmark is available on Kaggle (https://generalistgaming.org/).

### 中文翻译
智能体正快速获得面向具身、真实世界任务的能力，它们必须实时行动，并借助过往经验来适应陌生环境。电子游戏提供了一套富有挑战性、由人类精心设计的任务环境。现有的游戏基准使用热门游戏，这使得它们与前沿模型训练数据的重叠程度难以确定。本文提出 Generalist Gaming Agents（GG Agents），一个实时持续学习基准，包含 100 款实时游戏、覆盖 10 余个类型。这些游戏是从一个私有的、超 10,000 款游戏池中按类型挑选的"最难"游戏，其确切身份保密以防数据污染，从而在广泛任务多样性与最高难度之间取得平衡。单个智能体按顺序游玩一系列实时游戏，仅凭简短描述与键鼠输入操作。智能体必须隐式地在实时控制与推理开销之间取得平衡，并借助早期游戏的经验改进后期游戏的表现，从而测试持续学习能力。GG Agents 支持多种模型类型，如 VLM、决策模型与视觉-语言-动作模型。实验发现，最先进的视觉-语言智能体整体上优于决策模型与游戏 VLA，其中 GPT-6.3 Astra 与 GPT-6.2 Sol 显著优于其他所有模型。基准本身保持闭源，但一个简化版本已在 Kaggle 上开放。

### 核心要点提炼
- **研究背景**：智能体能力快速向具身、实时、陌生环境迁移，游戏是理想的测试场，但现有基准存在数据污染问题。
- **研究动机**：需要一个身份保密、高难度、跨类型、支持持续学习的实时游戏基准，以可靠评估通用智能体。
- **核心方法**：GG Agents = 100 款实时游戏 + 10+ 类型 + 私有 10,000 游戏池选最难 + 键鼠输入 + 持续学习评测。
- **主要结果**：SOTA 视觉-语言智能体整体优于决策模型与游戏 VLA；GPT-6.3 Astra 与 GPT-6.2 Sol 显著领先。
- **研究意义**：为通用智能体的实时决策与持续学习提供防污染、高难度的评估标尺。

## 研究背景与动机

### 领域现状
通用智能体评测已从静态问答走向动态环境（如游戏、网页、具身任务）。但主流游戏基准（如 Atari、部分 AAA 游戏）往往使用知名度高的游戏，前沿模型可能在预训练阶段见过其攻略、视频或描述，导致"记忆"而非"泛化"。

### 现有方法的局限性
- **数据污染**：热门游戏与前沿模型训练数据高度重叠，评测结果失真。
- **难度单一**：缺少"每类最难"的选择策略，无法压出模型的能力上限。
- **缺乏持续学习维度**：大多数基准只测单次表现，未测"在早期游戏中学习、迁移到后期游戏"的能力。

### 研究动机
需要一个身份保密（防污染）、跨类型高难度（压上限）、并显式考察持续学习（实时决策 + 经验迁移）的基准，来可靠衡量通用智能体在真实、实时、陌生环境中的能力。

## 研究问题

### 核心研究问题
如何构建并利用一个防污染、高难度的实时游戏基准，来可靠评估通用智能体在"实时控制、推理权衡、持续学习"三个维度上的综合能力？

## 方法概述

### 核心思想
从私有 10,000+ 游戏池中按类型挑选"最难"的 100 款实时游戏，隐藏身份以防污染。让单个智能体按顺序游玩，仅凭简短描述与键鼠输入操作，用跨游戏的持续学习表现来综合评估其通用能力。

### 方法框架

#### 整体架构
```
私有游戏池(>10,000) ──按类型选最难──► 100 款实时游戏(10+ 类型，身份保密)
                                          │
                                          ▼
                      单个智能体按序游玩（简短描述 + 键鼠输入）
                                          │
                     ┌────────────────────┼────────────────────┐
                     ▼                    ▼                    ▼
                实时控制              推理开销权衡           持续学习（早期→后期）
```

![[2612.43281_fig1.png|800]]

> 图1：GG Agents 基准概览——从私有池选取高难度游戏，评估实时控制、推理权衡与持续学习。

#### 各模块详细说明

**模块1：游戏选择（防污染）**
- **功能**：从私有 10,000+ 游戏池中按类型选出最难游戏。
- **输出**：100 款身份保密的实时游戏。
- **特点**：难度与多样性兼得，且防止训练数据污染。

**模块2：交互接口**
- **功能**：提供简短游戏描述 + 键盘鼠标输入。
- **输出**：智能体的动作信号。
- **特点**：贴近真实人类游戏方式，考察实时控制。

**模块3：模型适配层**
- **功能**：支持 VLM、决策模型、视觉-语言-动作模型等多种类型。
- **输出**：统一的评测接口。

**模块4：持续学习评测**
- **功能**：衡量智能体能否用早期游戏经验提升后期表现。
- **输出**：跨游戏的持续学习指标。

## 实验结果

### 主要结果
- **模型对比**：最先进的视觉-语言智能体整体优于决策模型与游戏 VLA。
- **头部表现**：GPT-6.3 Astra 与 GPT-6.2 Sol 显著优于其他所有模型。
- **持续学习**：智能体需在早期游戏中积累经验，以改进后期游戏表现。

## 深度分析

### 研究价值评估

#### 理论贡献
- 提出"防污染 + 高难度 + 持续学习"三维一体的通用智能体基准设计范式。
- 通过私有游戏池与身份保密，正面解决评测数据污染这一系统性难题。

#### 实际应用价值
- **应用场景1**：通用智能体能力评估与排行榜。
  - 优势：可靠的防污染标尺，推动模型真实能力对齐。
  - 潜在影响：成为具身/实时智能体的关键评测基准。
- **应用场景2**：具身与实时决策研究。
  - 优势：游戏环境成本低、可复现、难度可调。
  - 潜在影响：加速实时决策算法迭代。

### 方法优势详解
- **防污染**：身份保密的私有池，杜绝"背题"。
- **难度上界**："每类最难"的选择策略能压出模型能力上限。
- **持续学习维度**：显式评测经验跨游戏迁移，比单次表现更有信息量。

### 局限性分析
- **闭源**：完整基准保持闭源，复现与外部验证受限（仅 Kaggle 简化版开放）。
- **键鼠输入假设**：聚焦键鼠操作，未覆盖手柄/触控等输入模态。
- **2D 实时游戏**：相对真实具身任务仍有差距（无物理接触、无传感器噪声）。

### 适用性与场景分析
- **适用**：评估通用智能体的实时决策、推理权衡与持续学习。
- **不适用**：需要完整开源复现、或关注 3D 具身/物理交互的场景。

## 技术路线定位

属于**智能体评测基准**路线，与 Atari、Minecraft、NetHack、网页/具身基准（如 WebArena、Ego4D）同源，但以"防污染 + 跨类型高难度 + 持续学习"为差异化定位，是实时通用智能体评测的代表性新基准。

## 资源链接
- [arXiv](https://arxiv.org/abs/2612.43281)
- [PDF](https://arxiv.org/pdf/2612.43281)
- [主页/Kaggle](https://generalistgaming.org/)
