---
date: "2026-11-30"
paper_id: "arXiv:2611.37917"
title: "Training with Honeypots: Reshaping How LLMs Fail Under Adversarial Attacks"
authors: "Samuel Simko, Punya Syon Pandey, Zhijing Jin, Bernhard Schölkopf"
domain: "大语言模型"
tags:
  - 论文笔记
  - 大语言模型
  - AI安全
  - 对抗攻击
  - 红队测试
quality_score: "8.5/10"
created: "2026-11-30"
updated: "2026-11-30"
status: analyzed
---

# Training with Honeypots: Reshaping How LLMs Fail Under Adversarial Attacks

## 核心信息

- **论文ID**：arXiv:2611.37917
- **作者**：Samuel Simko, Punya Syon Pandey, Zhijing Jin, Bernhard Schölkopf
- **机构**：--
- **发布时间**：2026-11-27
- **分类**：cs.CL / cs.AI / cs.LG
- **链接**：[arXiv](http://arxiv.org/abs/2611.37917) | [PDF](https://arxiv.org/pdf/2611.37917)
- **代码**：https://github.com/samuelsimko/training_with_honeypots

## 摘要翻译

### 英文摘要

Automated red-teaming of Large Language Models (LLMs) commonly relies on attack success rates (ASR) as a proxy for real-world harm, implicitly assuming that judge-detected violations correspond to actionable risk. In practice, safety judges are imperfect, and outputs that satisfy automated criteria for harm can vary widely in their operational usefulness. The authors investigate whether model failure modes can be reshaped so that, when defenses fail, they preferentially produce reduced-actionability outputs rather than highly actionable harm. Inspired by honeypots in computer security, they construct responses that are frequently flagged as harmful by automated judges yet provide limited real-world operational value, and treat them as hard negatives in the safety training pipeline. Their findings show that shaping how models fail under attack can improve overall safety by reducing both the real-world impact and the frequency of harmful failures, and serves as a practical complement to ASR-based evaluations. Code is available at the GitHub repository.

### 中文翻译

大语言模型（LLM）的自动化红队测试通常依赖攻击成功率（ASR）作为真实世界危害的代理指标，隐含假设「被判定器检测到的违规」等同于「可操作的现实风险」。实际上，安全判定器并不完美，满足自动化危害标准的输出在实际可操作性上可能差异巨大。作者探究了能否重塑模型的失败模式，使其在防御失效时优先产生「低可操作性」输出而非「高可操作性的实际危害」。受计算机安全中蜜罐（honeypot）的启发，作者构造了「常被自动判定器标记为有害、但实际可操作价值有限」的响应，并将其作为安全训练管线中的硬负样本。研究结果表明，塑造模型在攻击下的失败方式，可以通过同时降低现实影响与有害失败的频率来提升整体安全性，作为 ASR 评估的一个实用补充。

### 核心要点提炼

- **研究背景**：红队测试以 ASR 为安全代理，但判定器不完美，ASR 高 ≠ 现实危害高
- **研究动机**：希望模型在防御被攻破时，宁可产生「低可操作性」的失败，也不产生实际危害
- **核心方法**：借鉴蜜罐思想，构造「被判定为有害但现实价值低」的响应作为硬负样本训练
- **主要结果**：重塑失败模式可同时降低现实影响与有害失败频率，提升整体安全性
- **研究意义**：为「ASR 之外」的 LLM 安全评估与训练提供了新视角

## 研究背景与动机

当前 LLM 安全评估高度依赖自动化红队测试，并以攻击成功率（ASR）作为核心代理指标。然而这一范式存在根本性假设缺陷：安全判定器（safety judge）本身不完美，被判定为「有害」的输出在真实世界的可操作性（actionability）上可能天差地别——有些「有害」输出难以落地为现实危害。作者由此提出一个反直觉但深刻的问题：能否不追求「完全防住攻击」，而是主动「塑造失败方式」，让模型在失守时产生危害更小的输出？

## 方法概述

### 核心思想

将计算机安全中「蜜罐」的思想迁移到 LLM 安全训练中：不直接消除有害行为，而是引导模型在防御失效时「优先失败于低危害方向」。

### 方法框架

1. **构造蜜罐响应（Honeypot Responses）**：生成那些「频繁被自动判定器标记为有害、但现实可操作价值有限」的响应
2. **硬负样本训练（Hard Negatives）**：将蜜罐响应作为安全训练管线中的硬负样本，引导模型在对抗攻击下「倾向于」产出此类低可操作性输出
3. **双目标优化**：同时降低「有害失败的现实影响」与「有害失败的频率」

![[actionability_vs_sr.png|600]]

> 图：攻击成功率（SR）与可操作性（actionability）之间的关系，说明 ASR 无法完全反映现实危害

## 实验结果

### 主要结果

- 通过塑造模型的失败模式，**整体安全性得到提升**
- 同时降低了有害失败的**现实影响**与**频率**
- 该方法作为 **ASR 评估的实用补充**，而非替代

## 深度分析

### 研究价值评估

- **理论贡献**：将「失败模式塑造」这一新维度引入 LLM 安全，挑战了「ASR 作为唯一安全代理」的隐含假设
- **实际应用价值**：可低成本地嵌入现有安全训练管线，提升防御纵深
- **领域影响**：为 LLM 红队与安全评估提供了超越 ASR 的新度量方向

### 方法优势

- 思路巧妙，将成熟的安全概念（蜜罐）跨领域迁移到 LLM 对齐
- 与现有 RLHF/DPO 安全训练管线兼容，落地成本低
- 开源代码，可复现

### 局限性

- 蜜罐响应的构造方式与「可操作性」的量化标准仍有主观性
- 无法完全消除高可操作性危害，只能降低其频率
- 摘要未给出具体实验规模与量化幅度，需查原文

## 我的综合评价

### 价值评分

**8.5/10** - 视角新颖、实用性强，为「ASR 之外」的安全评估开辟了新方向。

| 评分维度 | 分数 | 评分理由 |
|----------|------|----------|
| 创新性 | 8/10 | 蜜罐概念跨领域迁移，思路独特 |
| 技术质量 | 8/10 | 方法清晰，与现有训练管线兼容 |
| 实验充分性 | 7/10 | 摘要未披露具体量化幅度，需查原文验证 |
| 写作质量 | 8/10 | 论述清晰 |
| 实用性 | 9/10 | 直接服务 LLM 安全对齐 |

> [!tip] 关键启示
> LLM 安全不应只问「防没防住」（ASR），还应问「失守后有多糟」（actionability）。通过塑造模型的失败方式，可以在不追求完美防御的前提下显著降低现实危害，这是对「安全即拒绝」范式的重要补充。

> [!success] 推荐指数
> ⭐⭐⭐⭐⭐ 强烈推荐：关注 LLM 安全、红队测试、对齐研究的读者不应错过。
