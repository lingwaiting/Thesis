---
date: "2026-12-03"
paper_id: "arXiv:2612.02867"
title: "A Brief Write Induces Sustained Reasoning: Jacobian Steering of Reasoning Modes"
authors: "Yicun Wu, Tianyang Gu, Shuren Xia, Jorge Ortiz"
domain: "大语言模型"
tags:
  - 论文笔记
  - 大模型
  - 推理
  - 可解释性
  - 激活干预
quality_score: "8.6/10"
related_papers: []
created: "2026-12-03"
updated: "2026-12-03"
status: analyzed
---

# A Brief Write Induces Sustained Reasoning: Jacobian Steering of Reasoning Modes

## 核心信息
- **论文ID**：arXiv:2612.02867
- **作者**：Yicun Wu, Tianyang Gu, Shuren Xia, Jorge Ortiz
- **机构**：--
- **发布时间**：2026-12-01
- **会议/期刊**：arXiv 预印本（cs.CL / cs.AI / cs.LG）
- **链接**：[arXiv](https://arxiv.org/abs/2612.02867) | [PDF](https://arxiv.org/pdf/2612.02867)
- **引用**：--

## 摘要翻译

### 英文摘要
We show that a brief activation intervention at one transformer layer can induce sustained reasoning behavior in Qwen3 models configured for non-thinking generation. Jacobian steering fits the hidden-state difference between thinking and non-thinking modes with 25 token-associated directions from a pretrained Jacobian lens and applies the intervention during the first 9-33 decoding steps, after which the models continue to produce extended reasoning traces.

### 中文翻译
本文证明，在单个 Transformer 层的短暂激活干预，即可诱导被配置为「非思考」生成模式的 Qwen3 模型产生持续的推理行为。Jacobian steering 用预训练 Jacobian lens 的 25 个与 token 关联的方向来拟合「思考」与「非思考」两种模式之间的隐藏状态差异，并在解码的前 9–33 步施加该干预；此后模型会自发地持续产出延长的推理轨迹。

### 核心要点提炼
- **研究背景**：大模型推理能力通常依赖训练期的 RLHF 或推理模式开关，缺乏对推理行为如何在推理期被激活的理解。
- **研究动机**：探索是否能用极轻量、可解释的推理期干预，稳定地把「非思考」模式切换到「思考」模式。
- **核心方法**：Jacobian steering —— 用 Jacobian lens 提取 25 个 token 关联方向，在早期解码步写入隐藏状态。
- **主要结果**：OlympiadBench 准确率 60.9%→80.8%（14B）、58.5%→70.1%（8B）；rescue 问题上 8B 从 9.4%→70.0%。
- **研究意义**：为「推理模式」提供了一个可分解、可解释、因果有效的表征与干预机制。

## 研究问题

大模型如何从「非思考」生成模式切换到「思考/推理」模式？是否可以在不重新训练的前提下，仅通过一次轻量的激活干预，就稳定地诱发持续的推理行为？这种干预在表征层面是否可分解、可解释？

## 方法概述

### 核心思想
把「思考」与「非思考」两种生成模式之间的差异，建模为隐藏状态空间中的一组可学习方向。通过在解码早期短暂地向这些方向「写入」，让模型滑入推理模式，之后无需持续干预即可保持。

### 方法框架

![[2612.02867_fig1.png|600]]

> 图1：Jacobian Steering 干预示意（若为论文架构图/首页渲染图）

#### 关键步骤
1. **Jacobian lens 预训练**：训练一个 lens 映射，用于从隐藏状态读出与 token 关联的方向。
2. **方向拟合**：拟合 thinking / non-thinking 两种模式隐藏状态差，得到 25 个 token 关联方向。
3. **早期干预**：仅在解码前 9–33 步施加激活干预，之后停止干预，观察模型是否自发延续推理。
4. **可解释分解**：分离出 4 个可读的 J-lens 向量（token 表达推理/自我对话），验证其因果贡献。

### 关键创新
- 干预**极短**（仅前 9–33 步）却能诱发**持续**推理，说明存在推理模式的自持（self-sustaining）动力学。
- 干预方向**可分解、可读**：4 个「推理/自说自话」token 向量即可复现完整干预效果。

## 实验结果

### 主要结果
- **OlympiadBench（362 题，独立于模型表现选取）**：Qwen3-14B 60.9%→80.8%；Qwen3-8B 58.5%→70.1%（预先指定三随机种子）。
- **Rescue 问题（非思考失败、思考成功）**：Qwen3-8B 9.4%→70.0%；Qwen3-14B 6.7%→74.2%。
- **自持性**：512 token 后，93%（8B）/96%（14B）输出仍含至少 3 个自我检查标记（如 "Wait"、"Let me check"），无干预时为 1%/3%。
- **可解释分解**：4 个可读 J-lens 向量（推理/自我对话 token）即可匹配完整干预精度，其余 21 个方向贡献显著更小。

### 结果分析
结果清晰地展示了一个「推理模式」的因果可解释表征：极少数 token 关联方向承载了大部分干预效果，且干预一旦触发即可自持，暗示推理能力以「稳态吸引子」的形式存在于权重中。

## 深度分析

### 研究价值评估
- **理论贡献**：将「推理模式」刻画为隐藏状态空间中的可分解方向，为推理能力的可解释性与可控性提供了新工具。
- **实际应用**：提供了一种**免训练**的推理能力增强手段，可用于低成本提升 base/非思考模型的推理表现。

### 方法优势
- 免训练、轻量、可解释、可自持，干预成本极低。

### 局限性
- 实验限于 Qwen3 家族与特定 benchmark，跨模型、跨任务的泛化性待验证。
- 对「非思考失败、思考成功」的 rescue 问题增益显著，但在模型已具备思考能力时的增益有限。

## 我的综合评价

| 评分维度 | 分数 | 评分理由 |
|----------|------|----------|
| 创新性 | 9/10 | 短干预诱发持续推理 + 可解释分解，视角新颖 |
| 技术质量 | 8/10 | 实验设计含预注册式三种子与 rescue 问题 |
| 实验充分性 | 8/10 | 多模型、多 benchmark，缺消融于更多模型族 |
| 写作质量 | 9/10 | 结构清晰、结果量化 |
| 实用性 | 8/10 | 免训练推理增强，工程价值高 |

**总体评分：8.6/10**

> [!tip] 关键启示
> 推理行为可能以「隐藏状态方向」的形式编码在权重中，一次短暂、可解释的干预即可触发并自持——这为免训练推理增强开辟了新路径。

> [!success] 推荐指数
> ⭐⭐⭐⭐ 强烈推荐：可解释性与推理可控性交叉的亮点工作，适合关注 LLM 推理机制的研究者。
