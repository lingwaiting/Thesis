---
date: "2026-12-28"
paper_id: "arXiv:2612.41428"
title: "MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution"
authors: "Shabnam Hassani, Amin Nikanjam, Soroosh Shahtalebi"
domain: "大语言模型"
tags:
  - 论文笔记
  - 提示词优化
  - 多目标优化
  - Pareto
  - 大语言模型
quality_score: "7.5/10"
created: "2026-12-28"
updated: "2026-12-28"
status: analyzed
---

# MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution

## 核心信息
- **论文ID**：arXiv:2612.41428
- **作者**：Shabnam Hassani, Amin Nikanjam, Soroosh Shahtalebi
- **机构**：--
- **发布时间**：2026-12-24
- **分类**：cs.AI, cs.LG
- **链接**：[arXiv](https://arxiv.org/abs/2612.41428) | [PDF](https://arxiv.org/pdf/2612.41428)

## 摘要翻译

### 英文摘要
Large language models are highly sensitive to prompt design, motivating reflective optimization methods that automate prompt refinement. Recent approaches such as GEPA use natural-language reflection to diagnose failures and propose prompt mutations. However, practical optimization often involves competing objectives, such as maximizing task accuracy while minimizing inference cost. We propose Multi-Objective GEPA (MO-GEPA), which extends GEPA's Pareto-based optimization with Pareto-aware candidate selection and a diversity-aware archive to discover and retain distinct accuracy--cost trade-offs.

### 中文翻译
大语言模型对提示词设计高度敏感，这催生了自动完成提示词优化的反思式方法。近期的 GEPA 等方法使用自然语言反思来诊断失败并提出提示词变异。然而，实际优化往往涉及相互竞争的目标，例如在最大化任务精度的同时最小化推理成本。本文提出 Multi-Objective GEPA（MO-GEPA），在 GEPA 的 Pareto 优化基础上，引入 Pareto 感知的候选选择与多样性感知的档案（archive），以发现并保留不同的"精度-成本"权衡。

### 核心要点提炼
- **研究背景**：LLM 对 prompt 敏感，反思式优化（如 GEPA）已能自动改进 prompt，但多为单目标。
- **研究动机**：真实场景同时关心任务精度与推理成本等冲突目标，需要多目标 prompt 优化。
- **核心方法**：MO-GEPA = GEPA 的 Pareto 优化 + Pareto 感知候选选择 + 多样性感知 archive。
- **主要结果**：三个 MO-GEPA 变体在 6 个模型-数据集设置中的 5 个上，nR2 与超体积均优于 MO-CAPO 与 NSGA-II-PO；最高精度 prompt 以 2.3–9.2 倍更低的推理成本逼近单目标 GEPA 的精度（差 0.03 以内）。
- **研究意义**：把反思式 prompt 进化从单目标推进到多目标，并证明多样性保留能产出更紧凑实用的精度-成本权衡。

## 研究背景与动机

### 领域现状
提示词工程（prompt engineering）是释放 LLM 能力的关键，但手工调 prompt 费时且脆弱。反思式优化方法（如 GEPA）让 LLM 根据执行反馈用自然语言反思、生成新的 prompt 变异，实现自动化 prompt 优化。这类方法在单目标（如任务精度）上已取得不错效果。

### 现有方法的局限性
- 现有反思式优化多聚焦单一目标，忽视推理成本、延迟等实际约束。
- 少数多目标方法（如 MO-CAPO）依赖模板化交叉与改写，缺乏基于执行反馈的反思式变异，解的多样性不足。

### 研究动机
真实部署中"精度高但太贵"的 prompt 往往不可用。能否在多目标设定下，自动发现并保留一组覆盖不同精度-成本权衡的高质量 prompt 集合，成为有价值的问题。

## 研究问题

### 核心研究问题
如何把反思式 prompt 进化扩展到多目标优化，同时发现并保留覆盖精度-成本权衡前沿（Pareto front）的紧凑 prompt 集合？

## 方法概述

### 核心思想
MO-GEPA 在 GEPA 基础上引入两个关键机制：
1. **Pareto 感知候选选择**：在候选变异中按 Pareto 支配关系选择，保留非支配解。
2. **多样性感知 archive**：维护一个档案，主动保留差异化的精度-成本权衡点，避免前沿退化。

与 MO-CAPO 的模板交叉/改写不同，MO-GEPA 的变异由对执行反馈的反思生成，因而更贴合任务语义。

![[2612.41428_fig1.png|600]]

### 方法框架

#### 整体架构
1. **反思式变异生成**：LLM 基于执行反馈（失败样例、误差）反思并生成新的 prompt 变异。
2. **Pareto 感知选择**：对候选 prompt 计算精度与成本，按 Pareto 支配关系筛选非支配解。
3. **多样性感知 archive**：在档案中显式奖励多样性，保留覆盖前沿的紧凑解集。

#### 关键创新
- 首次将反思式 prompt 进化与 Pareto 多目标优化结合。
- 提出 diversity-aware archive，在保持前沿质量的同时大幅压缩 prompt 集合规模。

## 实验结果

### 主要结果
- 在 3 个任务、2 个开源权重模型上，3 个 MO-GEPA 变体在 6 个模型-数据集设置中的 5 个上，noisy R2（nR2）、乐观与悲观超体积均优于 MO-CAPO 与 NSGA-II-PO。
- **diversity-aware archive** 相比完整候选池前沿保留的 prompt 少 36%，但平均保留 99.2% 的训练集超体积。
- 其选出的 prompt 在测试数据上 18 轮中 12 轮保持非支配（Pareto 变体仅 7 轮）。
- 从各前沿选取最高精度 prompt，精度与单目标 GEPA 差距在 0.03 以内，推理成本低 2.3–9.2 倍。

## 深度分析

### 研究价值评估

#### 理论贡献
- 为 prompt 优化引入多目标视角，并系统化 Pareto 感知选择与多样性保留机制。

#### 实际应用价值
- 部署场景下可直接产出"精度-成本"权衡曲线，帮助用户按预算选择 prompt。

### 方法优势详解
1. **紧致的前沿**：diversity-aware archive 用更少的 prompt 覆盖几乎同等质量的权衡面。
2. **反思驱动**：变异来自执行反馈的反思，比模板化交叉更贴合语义。
3. **成本显著下降**：接近单目标精度的同时，推理成本降低 2.3–9.2 倍。

### 局限性分析
- 实验规模有限（2 个开源模型、3 个任务），未在更大模型或真实生产任务上验证。
- 多目标仅覆盖精度与成本两维，未涉及延迟、鲁棒性、公平性等更多目标。
- 反思式变异的计算开销本身未计入成本核算，可能削弱"低成本"结论。

## 我的综合评价

### 价值评分
**7.5/10** - 将反思式 prompt 优化推进到多目标、并给出紧凑前沿，思路清晰且实用；实验规模与目标维度仍可扩展。

### 分项评分
| 评分维度 | 分数 | 评分理由 |
|----------|------|----------|
| 创新性 | 7/10 | 多目标+反思式进化的组合有新意，但非颠覆性 |
| 技术质量 | 7/10 | 方法清晰，diversity-aware archive 设计合理 |
| 实验充分性 | 6/10 | 任务与模型规模有限，成本核算不完整 |
| 写作质量 | 8/10 | 结构清晰，对比充分 |
| 实用性 | 8/10 | 精度-成本权衡直接对接部署需求 |

## 相关论文
- 反思式 prompt 优化路线：GEPA（单目标反思式 prompt 进化）是本文直接基座。
- 多目标 prompt 优化：与 MO-CAPO（模板化交叉）对比。

> [!tip] 关键启示
> 把 prompt 优化从"找单个最好 prompt"变成"找一条精度-成本权衡前沿"，并用多样性保留压缩前沿，能直接服务于真实部署的资源约束。

> [!success] 推荐指数
> ⭐⭐⭐⭐ 值得阅读。对"自动 prompt 优化"与"LLM 推理成本优化"交叉方向的读者有启发。
