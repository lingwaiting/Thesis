---
date: "2026-12-13"
paper_id: "arXiv:2612.17284"
title: "Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead"
authors: "Jessica Bader, Mateusz Pach, Serge Belongie, Bartosz Zieliński, Dawid Rymarczyk"
domain: "强化学习与智能体"
tags:
  - 论文笔记
  - 世界模型
  - 视频理解
  - 时间理解
  - 评测
  - 编解码器
quality_score: "8.2/10"
created: "2026-12-13"
updated: "2026-12-13"
status: analyzed
---

# Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead

## 核心信息
- **论文ID**：arXiv:2612.17284
- **作者**：Jessica Bader, Mateusz Pach, Serge Belongie, Bartosz Zieliński, Dawid Rymarczyk
- **机构**：--
- **发布时间**：2026-12-10
- **会议/期刊**：cs.CV / cs.AI / cs.LG（arXiv 预印本）
- **链接**：[arXiv](https://arxiv.org/abs/2612.17284) | [PDF](https://arxiv.org/pdf/2612.17284)
- **推荐评分**：8.23/10
- **代码**：https://github.com/gmum/aot-cheat

## 摘要翻译

### 英文摘要
Telling whether a video plays forward or backward, the Arrow of Time (AoT), is a natural test of temporal understanding in video and world models. We revisit evaluations of AoT and reveal that asymmetric video codec artifacts persist in videos and their embeddings, providing shortcuts to solving the AoT. To investigate reliance on these cues, we introduce two complementary approaches: COCOCHAOS measures sensitivity to video codec information, and AoT Codec-Free evaluates performance when video codec cues are unavailable. Using two common evaluation paradigms, probing and violation of expectation, we find that AoT assessment is sensitive to video codec artifacts, suggesting that some performance previously attributed to semantic AoT understanding may instead arise from video codec shortcuts. Code is available at https://github.com/gmum/aot-cheat.

### 中文翻译
判断一段视频是「正向」还是「反向」播放——即「时间之箭」（Arrow of Time, AoT）——是检验视频与世界模型时间理解能力的天然测试。作者重新审视了 AoT 的评估，揭示了一个关键问题：非对称的视频编解码器 artifact（压缩伪影）会残留在视频及其嵌入中，从而为「解决 AoT」提供了捷径。为探究模型对这些线索的依赖，作者提出了两个互补的方法：**COCOCHAOS** 度量模型对视频编解码器信息的敏感性；**AoT Codec-Free** 则在编解码器线索不可用时评估模型性能。利用两种常见评估范式——probing（探针）与 violation of expectation（违背预期）——作者发现 AoT 评估对视频编解码器 artifact 高度敏感，这意味着此前被归因于「语义级 AoT 理解」的某些性能，实际上可能来自模型对编解码器捷径的利用。代码已开源。

### 核心要点提炼
- **研究背景**：AoT 被广泛用作衡量视频/世界模型时间理解能力的基准。
- **研究动机**：质疑现有 AoT 评测是否真的测到了「语义时间理解」，而非「压缩伪影捷径」。
- **核心方法**：提出 COCOCHAOS（测编解码器敏感性）与 AoT Codec-Free（移除编解码器线索）两个互补评测。
- **主要结果**：AoT 评估对编解码器 artifact 敏感，此前部分「时间理解」成绩可能来自捷径。
- **研究意义**：揭示视频/世界模型评测中的隐性捷径，推动更干净、更可信的时间理解评测。

## 研究背景与动机

### 领域现状
视频模型与世界模型的时间理解能力是核心能力之一。判断「视频是否正向播放」（AoT）因其直观、可自动构造（把视频倒放即可得到负样本）而成为评估时间理解的常用基准。研究者通常通过 probing 或 violation of expectation 范式来度量模型对 AoT 的敏感度。

### 现有方法的局限性
现有 AoT 评测默认「模型得分高 = 语义时间理解强」。但作者发现：视频编解码器（codec）在正向与反向播放时产生的压缩 artifact 是**非对称**的，且这些 artifact 会残留在视频帧与其嵌入中。模型可能只是「认出了伪影的方向」，而非「理解了时间的语义方向」，从而在评测中「作弊」。

### 研究动机
作者希望厘清：现有 AoT 评测的得分里，有多少是「真时间理解」，有多少是「编解码器捷径」。这直接关系到视频与世界模型时间理解能力评测的可信度。

## 研究问题

### 核心研究问题
现有 AoT 评估是否被「非对称视频编解码器 artifact」污染？模型的高分究竟是语义级时间理解，还是对压缩伪影捷径的利用？

## 方法概述

### 核心思想
通过「显式度量对编解码器信息的敏感性」（COCOCHAOS）与「移除编解码器线索后的性能」（AoT Codec-Free）这两个互补视角，分离「语义 AoT 理解」与「编解码器捷径」两种信号来源。

### 方法框架

#### 整体架构
1. **COCOCHAOS**：度量模型对视频编解码器信息的敏感性，判断模型是否依赖压缩伪影。
2. **AoT Codec-Free**：在编解码器线索不可用的条件下评估性能，得到「无捷径」的真实时间理解成绩。
3. **双范式验证**：在 probing 与 violation of expectation 两种常见评估范式下分别检验，交叉印证结论。

![[2612.17284_fig1.png|600]]

> 图1：AoT 评估中的编解码器捷径分析示意图（嵌入图）。

#### 各模块详细说明

**模块1：COCOCHAOS（敏感性度量）**
- **功能**：量化模型对视频编解码器信息的依赖程度。
- **输出**：模型「是否/多大程度上」利用了编解码器 artifact。

**模块2：AoT Codec-Free（无捷径评估）**
- **功能**：移除编解码器线索后重新评估 AoT 性能。
- **输出**：模型「干净的」时间理解能力。

**模块3：双范式交叉验证**
- **功能**：在 probing 与 violation of expectation 两种范式下验证结论稳健性。

## 实验结果

### 实验目标
证明 AoT 评估对视频编解码器 artifact 敏感，并量化「捷径」对既有评测结论的影响。

### 主要结果

#### 主实验发现
- **artifact 持久存在**：非对称编解码器 artifact 残留在视频及其嵌入中，构成可被模型利用的捷径。
- **敏感性**：AoT 评估对视频编解码器 artifact 高度敏感（在 probing 与 violation of expectation 两种范式下均成立）。
- **结论**：此前被归因于「语义 AoT 理解」的性能，可能部分来自模型对编解码器捷径的利用。

### 结果分析
这一发现动摇了「AoT 高分 = 时间理解强」的直接映射：模型可能通过识别压缩伪影的方向来「伪解决」AoT，而未真正学会时间的语义方向。这对视频与世界模型时间理解评测的设计提出了更高要求——必须显式控制或移除编解码器线索，才能得到可信的能力估计。

## 深度分析

### 研究价值评估

#### 理论贡献
- **贡献1**：首次系统揭示非对称视频编解码器 artifact 对 AoT 评测的污染。
  - 创新点：用「敏感性与无捷径」两个互补视角分离语义理解与捷径信号。
- **贡献2**：提出 COCOCHAOS 与 AoT Codec-Free 两套可复用的评测工具。
  - 影响范围：为视频理解、世界模型、时序理解评测提供更干净的度量标准。

#### 实际应用价值
- **应用场景1**：视频/世界模型时间理解能力评测
  - 优势：避免被压缩伪影捷径「虚高」的能力评分误导。
- **应用场景2**：任何依赖视频数据的时序模型评测
  - 潜在影响：提示研究者在构造负样本（如倒放）时需警惕编解码器引入的混淆因素。

### 局限性与未来工作
- **局限性**：主要聚焦于编解码器 artifact 这一类捷径；其他潜在捷径（如帧率、元数据、采样偏差）尚未系统排查。
- **未来工作**：推广到更广泛的时间理解评测；设计更稳健的「无捷径」视频构造方式。
