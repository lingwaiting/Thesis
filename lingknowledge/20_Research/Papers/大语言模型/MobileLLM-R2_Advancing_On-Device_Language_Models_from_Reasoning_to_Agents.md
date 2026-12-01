---
date: "2026-12-01"
paper_id: "arXiv:2611.39870"
title: "MobileLLM-R2: Advancing On-Device Language Models from Reasoning to Agents"
authors: "Changsheng Zhao, Ernie Chang, Zechun Liu, Dylan R. Ashley, Matteo Paltenghi, Vikas Chandra, Yangyang Shi, Raghuraman Krishnamoorthi"
domain: "大语言模型"
tags:
  - 论文笔记
  - 大语言模型
  - On-Device
  - Agentic
  - 预训练
  - 端侧模型
quality_score: "8.5/10"
created: "2026-12-01"
updated: "2026-12-01"
status: analyzed
---

# MobileLLM-R2: Advancing On-Device Language Models from Reasoning to Agents

## 核心信息
- **论文ID**：arXiv:2611.39870
- **作者**：Changsheng Zhao, Ernie Chang, Zechun Liu, Dylan R. Ashley, Matteo Paltenghi, Vikas Chandra, Yangyang Shi, Raghuraman Krishnamoorthi
- **机构**：Meta AI（据作者背景推断）
- **发布时间**：2026-11-29
- **会议/期刊**：arXiv 预印本（cs.AI / cs.CL / cs.LG）
- **链接**：[arXiv](https://arxiv.org/abs/2611.39870) | [PDF](https://arxiv.org/pdf/2611.39870)
- **引用**：--

## 摘要翻译

### 英文摘要
Recent advances in agentic models are expanding the role of language models from reasoning and responding to interacting with applications and acting on behalf of users. Bringing this transition to on-device intelligence requires developing reliable agentic capabilities within stringent memory and computational budgets. Existing work, however, either develops proprietary construction recipes for large-scale models or optimizes post-training in isolation, leaving the end-to-end training of small agentic models poorly understood. We show that downstream agentic performance is strongly conditioned on the capabilities and behavioral support established during pre-training; post-training sharpens what the base model can already express, but does not reliably recover what it cannot. We recursively optimize pre-training and mid-training data mixtures through influence-based selection and performance feedback, introducing synthetic cross-domain bridge data to mitigate capability competition. We identify sampling lift as an early indicator of post-training potential and develop a readiness predictor to anticipate diminishing returns from pre-training. During post-training, joint supervision accommodates the distinct reasoning patterns of single-turn deliberation and multi-turn agentic interaction. We further identify structural and trajectory distribution alignment during SFT as critical to effective on-policy distillation, motivating chat protocol adaptation and teacher rewriting from both initial prompts and student-induced intermediate states. Together, these findings establish an end-to-end training recipe for compact agentic models. Trained from scratch with only 1.2T pre-training tokens, our 2.5B model achieves the best performance on AIME'24, LiveCodeBench, and other tasks among evaluated models up to 7.3B parameters, with a substantial 15.3-percentage-point lead on SWE-Bench Verified.

### 中文翻译
智能体（agentic）模型的近期进展正将语言模型的角色从"推理与应答"扩展到"与应用交互、代表用户执行操作"。要把这一转变带到端侧智能，就需要在严格的内存与计算预算内开发可靠的智能体能力。然而，现有工作要么为大模型开发了专有的构建配方，要么孤立地优化后训练，导致小型智能体模型的端到端训练仍然理解不足。本文表明：下游智能体性能强烈受限于预训练阶段建立的能力与行为支撑——后训练只能"锐化"基础模型已经能表达的能力，而无法可靠地恢复它表达不了的能力。作者通过基于影响力的数据选择与性能反馈递归地优化预训练与 mid-training 的数据配比，并引入合成的跨域桥接数据来缓解"能力竞争"。他们识别出"采样提升（sampling lift）"可作为后训练潜力的早期指标，并开发了一个"就绪度预测器"来预判预训练的边际收益递减。在后训练阶段，联合监督（joint supervision）兼顾单轮深思（deliberation）与多轮智能体交互这两种不同的推理模式。作者还发现 SFT 阶段的结构与轨迹分布对齐对有效的 on-policy 蒸馏至关重要，由此催生了对话协议适配与教师重写（teacher rewriting）。综合这些发现，论文给出了一套面向紧凑型智能体模型的端到端训练配方。仅用 1.2T 预训练 token 从头训练的 2.5B 模型，在 AIME'24、LiveCodeBench 等任务上取得所有 7.3B 以下模型中最佳表现，并在 SWE-Bench Verified 上领先高达 15.3 个百分点。

### 核心要点提炼
- **研究背景**：端侧小模型需要从"能推理"升级到"能当智能体"，但小模型的端到端智能体训练路径尚不明晰。
- **研究动机**：既有工作要么只讲大模型配方，要么孤立调后训练，缺乏对"小模型如何高效训练成智能体"的系统理解。
- **核心方法**：递归优化预训练/mid-training 数据配比 + 就绪度预测器 + 后训练联合监督 + 结构/轨迹对齐的 on-policy 蒸馏。
- **主要结果**：2.5B 模型（1.2T token）在多个推理/编码基准上超越 7.3B 以下所有模型，SWE-Bench Verified 领先 15.3 分。
- **研究意义**：首次系统化地揭示了端侧紧凑智能体模型的端到端训练规律。

## 研究背景与动机

### 领域现状
随着 GPT-4o、Claude 等前沿模型展现强大的智能体能力，行业正把目光从"推理"转向"行动"（acting on behalf of users）。但智能体能力需要高频的多轮交互、工具调用与长程规划，这对推理算力与内存提出了更高要求。在端侧（手机、PC、可穿戴设备）部署智能体，意味着必须在几 GB 内存、几瓦功耗的预算内实现可靠的智能体行为。

### 现有方法的局限性
1. **大模型配方不可迁移**：业界领先的智能体模型（如专有闭源模型）其训练配方不公开，且依赖海量算力，无法直接复制到小模型。
2. **孤立优化后训练**：许多小模型工作只关注后训练（SFT/RLHF），忽略了预训练阶段对下游智能体能力的决定性影响，导致"能力天花板"被预训练锁定。
3. **缺乏端到端理解**：预训练、mid-training、后训练各阶段如何协同塑造智能体能力，尚缺乏系统的实证研究。

### 研究动机
作者的核心观察是：**下游智能体性能高度依赖预训练阶段建立的能力与行为支撑**——后训练只能锐化基础模型已经能表达的，无法恢复它表达不了的。因此，要训练优秀的端侧智能体，必须从预训练开始做端到端的设计。

## 研究问题

### 核心研究问题
如何在小参数（≤7B）与有限算力预算下，**端到端地**训练出可靠的智能体模型？具体拆解为：
1. 预训练与 mid-training 的数据配比如何影响下游智能体能力？
2. 能否提前预测"预训练已接近收益递减"，从而及时转向后训练？
3. 后训练阶段如何兼顾单轮深思与多轮智能体交互两种推理模式？
4. on-policy 蒸馏中，什么样的结构与轨迹对齐是有效的？

## 方法概述

### 核心思想
把"智能体能力"视为**预训练 + mid-training + 后训练三阶段协同**的产物，而非后训练单点的优化。通过数据配比递归优化、就绪度预测、联合监督与轨迹对齐，让小模型在有限 token 预算内最大化智能体能力。

### 方法框架

#### 整体架构

![[2611.39870_1-2_overall_training_pipeline__page1.png|800]]

> 图1：MobileLLM-R2 的整体训练流程，涵盖预训练、mid-training 与后训练三阶段的协同设计。

![[2611.39870_2-1_data_curation_pipeline__page1.png|800]]

> 图2：数据策展流水线——通过基于影响力的选择与性能反馈递归优化预训练/mid-training 数据配比，并引入合成跨域桥接数据。

#### 各模块详细说明

**模块1：预训练与 mid-training 的递归数据优化**
- **功能**：确定预训练与 mid-training 阶段的数据配比，为下游智能体能力打好基础。
- **关键技术**：基于影响力的数据选择（influence-based selection）与性能反馈；合成跨域桥接数据（synthetic cross-domain bridge data）以缓解"能力竞争"（capability competition）。

**模块2：就绪度预测器（Readiness Predictor）**
- **功能**：预判预训练的边际收益是否已递减，决定何时停止预训练、转入后训练。
- **关键技术**：以"采样提升（sampling lift）"作为后训练潜力的早期指标。

![[2611.39870_2-2_sampling_lift__page1.png|800]]

> 图3：采样提升（sampling lift）——后训练潜力的早期指标。

![[2611.39870_2-3_readiness_prediction__page1.png|800]]

> 图4：就绪度预测——预判预训练的边际收益递减点。

**模块3：后训练的联合监督（Joint Supervision）**
- **功能**：同时适配单轮深思（single-turn deliberation）与多轮智能体交互（multi-turn agentic interaction）两种推理模式。
- **关键技术**：联合监督损失，避免两种推理模式相互干扰。

**模块4：结构/轨迹对齐的 on-policy 蒸馏**
- **功能**：让 SFT 阶段的教师模型输出与学生模型的轨迹分布对齐。
- **关键技术**：对话协议适配（chat protocol adaptation）与教师重写（teacher rewriting），从初始 prompt 与学生诱导的中间状态两方面重写教师信号。

## 实验结果

### 实验目标
验证端到端训练配方能否让小模型（2.5B）在推理、编码与智能体基准上超越更大模型（≤7.3B）。

### 主要结果

![[2611.39870_1-1_overall_acc__page1.png|800]]

> 图5：整体准确率对比——2.5B 模型在 AIME'24、LiveCodeBench 等任务上取得 7.3B 以下最佳。

#### 关键结果
- **预训练数据量**：仅 1.2T token 从头训练。
- **模型规模**：2.5B 参数。
- **AIME'24 / LiveCodeBench**：在 ≤7.3B 模型中最佳。
- **SWE-Bench Verified**：领先 15.3 个百分点（substantial 15.3-percentage-point lead）。

## 深度分析

### 研究价值评估

#### 理论贡献
- **核心洞察**：后训练不能恢复预训练表达不了的能力——这一结论为"端侧智能体必须端到端设计"提供了实证支撑。
- **就绪度预测器**：首次把"何时停止预训练"变成一个可预测的信号，对算力资源受限的端侧场景极具价值。
- **轨迹对齐的 on-policy 蒸馏**：揭示了 SFT 阶段结构与轨迹分布对齐对蒸馏效果的因果作用。

#### 实际应用价值
- **端侧智能体**：为手机/PC/穿戴设备的本地智能体提供了可复现的训练配方。
- **算力受限场景**：就绪度预测器可显著节省预训练 token，降低训练成本。

### 方法优势详解
1. **端到端系统视角**：不同于孤立调后训练，本文贯通三阶段，抓住了能力形成的根因。
2. **可预测的训练流程**：就绪度预测器让训练过程从"黑盒"变为"可调度"。
3. **小模型 SOTA**：2.5B 以小博大，验证了配方有效性。

### 局限性分析
- **未开源模型权重/配方细节**：摘要未说明是否全面开源（待核实）。
- **泛化边界**：结论基于 2.5B 单一规模，是否线性外推到 1B/7B 需进一步验证。
- **智能体基准覆盖**：以 SWE-Bench Verified 为主，真实端侧工具调用的覆盖度有限。

### 适用性与场景分析
- **适用场景**：端侧设备（手机、PC、IoT）上需本地推理的智能体助手、代码助手。
- **不适用场景**：云端超大规模模型的极限能力场景；对模型规模不敏感的场景无需此类配方。

## 技术路线定位

### 所属技术路线
本文属于**端侧/小型语言模型（On-Device LLM）**路线，是 MobileLLM 系列的延续（MobileLLM → MobileLLM-R2），并融合了 **智能体（Agentic LLM）** 与 **on-policy 蒸馏** 两条技术线。

### 技术路线发展历程
```
MobileLLM（小模型高效架构） → 小模型后训练 → MobileLLM-R2（端到端智能体训练）
                              ↑
                    Agentic LLM / on-policy 蒸馏
```

### 本文在技术路线中的位置
- **承上**：继承 MobileLLM 的小模型高效架构思想与 on-policy 蒸馏研究。
- **启下**：为"端侧智能体"这一方向提供了端到端训练范式，可作为后续端侧 agent 工作的基座。

## 我的综合评价

### 价值评分

#### 总体评分
**8.5/10** - 系统性强、洞察深刻，为端侧智能体提供了可复现的端到端训练范式，工程与理论价值兼具。

#### 分项评分

| 评分维度 | 分数 | 评分理由 |
|----------|------|----------|
| 创新性 | 8/10 | 就绪度预测器与轨迹对齐蒸馏有新颖性，但属组合式创新 |
| 技术质量 | 8/10 | 方法严谨，多阶段协同设计合理 |
| 实验充分性 | 8/10 | 多个推理/编码基准，但真实端侧 agent 评估偏少 |
| 写作质量 | 8/10 | 清晰，逻辑连贯 |
| 实用性 | 9/10 | 对端侧部署场景实用价值高 |

### 重点关注
- **就绪度预测器**：值得深入理解其信号定义与预测机制。
- **能力竞争与桥接数据**：跨域数据如何缓解能力竞争，是理解数据配比的关键。
- **轨迹对齐蒸馏**：teacher rewriting 如何从学生诱导的中间状态出发。

## 我的笔记

%% 用户可以在这里添加个人阅读笔记 %%

## 相关论文

### 直接相关
- [[20_Research/Papers/大语言模型/MobileLLM_相关笔记|MobileLLM 系列]] - 前作，本文在其基础上扩展为端到端智能体训练

### 背景相关
- 端侧 LLM 高效架构、on-policy 蒸馏、Agentic 训练

### 后续工作
- 端侧 agent 基准与真实工具调用评估

## 外部资源

- arXiv: https://arxiv.org/abs/2611.39870

> [!tip] 关键启示
> 后训练只能"锐化"预训练已经能表达的能力，无法恢复它表达不了的——端侧智能体必须端到端设计，预训练阶段就已决定能力天花板。

> [!warning] 注意事项
> - 结论基于 2.5B 规模，外推需谨慎
> - 开源程度与真实端侧 agent 评估覆盖度待核实

> [!success] 推荐指数
> ⭐⭐⭐⭐☆ 强烈推荐关注！端侧智能体方向的重要系统化工作。
