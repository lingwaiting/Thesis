---
date: "2026-12-11"
paper_id: "arXiv:2612.15217"
title: "OTKnow: Measuring Closed-Book Factual Knowledge of Operational Technology Devices in LLMs"
authors: "Gary Hahn, Samuel Hildebrand, Patience Yockey, Ethan Holland, Aaron Werth, Raymond Borges Hink, Sean Oesch"
domain: "大语言模型"
tags:
  - 论文笔记
  - 大语言模型
  - 基准测试
  - 运维技术
  - 网络安全
  - RAG
  - 闭卷知识
quality_score: "7.5/10"
created: "2026-12-11"
updated: "2026-12-11"
status: analyzed
---

# OTKnow: Measuring Closed-Book Factual Knowledge of Operational Technology Devices in LLMs

## 核心信息

- **论文ID**：arXiv:2612.15217
- **作者**：Gary Hahn、Samuel Hildebrand、Aaron Werth、Raymond Borges Hink、Sean Oesch（Oak Ridge National Lab）；Patience Yockey（Idaho National Laboratory）；Ethan Holland（University of Tennessee Knoxville）
- **机构**：橡树岭国家实验室（ORNL）、爱达荷国家实验室（INL）、田纳西大学诺克斯维尔分校
- **发布时间**：2026-12-09
- **分类**：cs.LG / cs.AI / cs.CL / cs.CR
- **链接**：[arXiv](https://arxiv.org/abs/2612.15217) | [PDF](https://arxiv.org/pdf/2612.15217)
- **来源**：arXiv

## 摘要翻译

### 英文摘要

Before LLM-based agents can safely operate and configure operational technology (OT) devices, we need to measure their baseline knowledge about those devices from their training data alone. This study presents the OTKnow benchmark, consisting of 486 questions sourced from vendor and regulatory documentation across protective relays/meters, programmable logic controllers (PLCs), nuclear safety instrumentation and control, and drones.

### 中文翻译

在基于 LLM 的智能体能够安全地操作与配置运维技术（OT）设备之前，我们需要测量它们仅凭训练数据就能掌握多少关于这些设备的基线知识。本文提出 OTKnow 基准，包含 486 个问题，源自保护继电器/电表、可编程逻辑控制器（PLC）、核安全仪控系统以及无人机等领域的厂商与监管文档。

### 核心要点提炼

- **研究背景**：OT 设备直接影响物理系统，LLM 智能体若要安全地操作/配置它们，必须先建立"闭卷能回忆起多少设备专属事实"的基线。
- **研究动机**：现有基准要么方法相近、要么领域相近，但缺少"可执行设备事实的闭卷回忆 + oracle-RAG 对照条件"这一组合。
- **核心方法**：486 题、4 个 OT 领域、11 个模型（三档），在**闭卷**与**oracle-RAG**（直接给正确答案所在文档片段）两种条件下评估。
- **主要结果**：闭卷最佳模型 44–57%（PLC 领域除外，达 85%）；oracle-RAG 下所有模型 86–97%。
- **研究意义**：给出正确上下文后，小型开源模型也能追平前沿模型，支持在气隙/敏感 OT 环境本地部署小模型。

## 研究背景与动机

### 领域现状

OT（Operational Technology，运维技术）设备——保护继电器、PLC、核安全仪控、无人机等——直接监测与控制物理过程，误操作可能造成严重后果。随着 LLM 智能体被提议用于这些设备的运维，其"闭卷知识"的可靠性成为安全部署的前提，但此前缺乏系统性的基线测量。

### 现有方法的局限性

作者回顾的现有基准要么使用相近方法、要么面向相近领域，但没有一个同时满足两点：(1) 对"可执行设备事实"（设置、命令、点位表）做闭卷回忆；(2) 用 oracle-RAG 作为对照条件来区分"知识缺失"与"无法使用知识"。

### 研究动机

只有建立这样的基线，才能定位模型的知识盲区、量化后续改进的影响，并判断"接地文档（grounding）"对 OT 智能体的必要性。

## 研究问题

**核心研究问题**：
1. 模型仅凭权重能回忆起多少 OT 设备专属的可执行事实？（闭卷基线）
2. 提供正确答案所在文档片段后，准确率能提升多少？（oracle-RAG 上限）
3. 结论在不同领域、不同推理强度、不同措辞变体下是否稳健？

## 方法概述

### 核心思想

构建一个面向"LLM 智能体可实际操作"的设备事实基准，用"闭卷"与"oracle-RAG"两种条件对比，从而把准确率归因为"知识是否在权重里"而非"会不会用知识"。

### 方法框架

#### 整体架构

![[2612.15217_fig1-methodology.png|800]]

> 图1：评估流水线概览。从厂商/监管文档中筛选可执行事实 → 构造问题 → 在闭卷与 oracle-RAG 两种条件下对三档模型评估。

#### 各模块详细说明

**模块1：语料构造（4 领域、486 题）**

- **保护继电器/电表**：4 家主流电力厂商旗舰产品对，320 题（最大子集）。
- **PLC**：Rockwell ControlLogix 系列（文档丰富、公开）。
- **核安全仪控**：安全攸关、监管严格、公开文档相对稀缺。
- **无人机**：较新的 OT 邻近领域，覆盖消费与工业用户。
- **筛选标准**：事实须能通过数字接口被智能体执行（如判断输入是否合法、命令会产生什么效果），而非纯描述性规格（如 CPU/内存）。

**模块2：双条件评估**

- **闭卷**：不提供额外上下文，仅靠模型权重回忆。
- **oracle-RAG**：直接把含正确答案的源文档片段提供给模型，排除检索实现细节，得到"理想上下文"下的上限。

**模块3：稳健性检验**

- 推理强度变化（reasoning effort）
- 措辞变体（semantic consistency）
- 系统提示对拒答的敏感性

## 实验结果

### 实验设置

- **模型**：11 个主流模型 + 2 个哨兵探针（Grok 4.6、Kimi K3），分三档：frontier（如 Claude Opus 5）、mid、small open-weight（如 gpt-oss-120B、Gemma 4 E2B）。
- **评估**：每项准确率为 3 次运行均值；主集 320 题，扩展集覆盖全 486 题。

### 主要结果

#### 闭卷低、oracle-RAG 高

![[2612.15217_fig2-baseline-oracle.png|600]]

> 图2：320 题继电器/电表集在闭卷与 oracle-RAG 下的准确率。闭卷对 frontier 模型也很低（约一半或更低），而单一 oracle 片段把所有模型拉到 ~90% 以上。

- 闭卷最佳模型：3 个领域 44–57%，PLC 达 85%。
- oracle-RAG：所有模型 86–97%（多数 ~90%）。
- Claude Opus 5 闭卷仅 26%，主因是 47% 的提示触发内容过滤拒答；在已作答的题上准确率 49%。

#### 跨领域一致性

![[2612.15217_fig3-domain-generalization.png|800]]

> 图3：各领域闭卷与 oracle-RAG 准确率。oracle-RAG 的提升在所有领域一致，但模型排名随领域变化。

#### 稳健性：推理强度与措辞无显著影响

![[2612.15217_fig4-reasoning-null.png|700]]

> 图4：改变模型推理强度（reasoning effort）对闭卷准确率无显著影响，说明瓶颈是"知识缺失"而非"推理不够"。

![[2612.15217_fig6-semantic-consistency.png|700]]

> 图5：问题措辞变体（semantic consistency）对结果稳健性影响有限。

### 结论

闭卷回忆率低且基本与模型档位对应；给定 oracle 片段后几乎都到 ~90%，说明是**知识缺陷**而非**使用能力缺陷**。因此，OT 智能体应**将动作严格接地到设备文档**。由于许多 OT 环境是气隙的、涉及敏感数据，小开源模型本地部署是可行方案——但 oracle-RAG 是理想上限，不代表真实检索系统性能。

## 深度分析

### 研究价值评估

#### 理论贡献

- 提出首个同时覆盖"可执行 OT 事实闭卷回忆 + oracle-RAG 对照"的基准，填补了 OT × LLM 评估空白。
- 用 oracle-RAG 作为对照，清晰地分离"知识缺失"与"无法使用知识"两种失败模式。

#### 实际应用价值

- **安全部署指导**：直接支撑"OT 智能体必须接地文档"这一工程结论。
- **模型选型**：为气隙/敏感环境选用可本地运行的小开源模型提供实证依据。

#### 领域影响

- **短期**：成为 OT 领域 LLM 智能体知识基线的参考基准。
- **长期**：为后续"真实检索流水线 + 多步工作流 + 真实设备测试台"的评估铺路。

### 方法优势详解

- **oracle-RAG 对照设计**：消除检索实现干扰，直接测量知识上限。
- **多领域覆盖**：从文档丰富（PLC）到文档稀缺（核安全仪控），梯度覆盖。
- **稳健性检验**：推理强度与措辞变体的零结果增强了结论可信度。

### 局限性分析

- **oracle-RAG ≠ 真实检索**：作者明确承认该条件不代表真实生产环境。
- **拒答干扰**：Claude Opus 5 因内容过滤拒答拉低基线，需单独解读。
- **静态事实问答**：尚未覆盖多步操作工作流中的知识运用。

### 适用性与场景分析

- **适用**：OT 智能体的安全评估、模型选型、知识盲区定位。
- **不适用**：衡量真实检索系统、多步智能体工作流性能。

## 与相关论文对比

- 与通用知识基准（MMLU 等）相比：OTKnow 聚焦设备专属、可执行、安全攸关的事实。
- 与网络安全问答基准相比：OTKnow 强调 OT 设备操作知识而非通用安全知识。

## 技术路线定位

本文属于 **LLM × OT 安全评估**路线，核心特点是"闭卷 + oracle-RAG 双条件对照"，用于区分知识缺失与使用能力缺失。

## 未来工作建议

1. **真实检索流水线**：用实际 RAG 系统替代 oracle，测真实部署性能。
2. **多步工作流基准**：在真实设备测试台上评估智能体运用知识执行操作。
3. **扩展语料**：覆盖更多厂商、设备类型与领域。

## 我的综合评价

### 价值评分

**7.5/10** - 填补领域空白、工程指导意义强，但属基准类工作，创新性中等。

| 评分维度 | 分数 | 评分理由 |
|----------|------|----------|
| 创新性 | 7/10 | 组合"可执行事实 + oracle-RAG 对照"有增量新意 |
| 技术质量 | 8/10 | 方法严谨、双条件设计清晰、稳健性检验充分 |
| 实验充分性 | 8/10 | 11 模型 × 4 领域 × 2 条件，覆盖充分 |
| 写作质量 | 8/10 | 结构清晰、结论明确 |
| 实用性 | 8/10 | 直接指导 OT 智能体安全部署 |

### 重点关注

- oracle-RAG 对照条件如何分离"知识缺失"与"使用能力缺失"
- "小开源模型 + 文档接地"在气隙环境部署的实践启示

## 我的笔记

%% 用户可以在这里添加个人阅读笔记 %%

## 相关论文

### 直接相关
- 面向 OT 网络安全的 LLM 评估基准（如 CyberBench 类） - 领域相关

### 背景相关
- RAG 与接地生成（grounding）在安全攸关场景的应用研究

## 外部资源

- [arXiv 页面](https://arxiv.org/abs/2612.15217)

> [!tip] 关键启示
> 闭卷低、给上下文就高，说明 LLM 缺的是"OT 设备专属知识"而非"使用知识的能力"——OT 智能体必须把动作接地到设备文档，且小开源模型在给定正确上下文时足以追平前沿模型。

> [!warning] 注意事项
> - oracle-RAG 是理想上限，不等于真实检索性能
> - Claude Opus 5 的拒答需单独解读，不能直接与其他模型比较
> - 基准只测静态事实回忆，未覆盖多步操作

> [!success] 推荐指数
> ⭐⭐⭐⭐ 推荐阅读！对关注 LLM 在工业/OT 安全领域落地的人很有参考价值。
