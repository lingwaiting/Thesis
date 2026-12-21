---
date: "2026-12-21"
paper_id: "arXiv:2612.30897"
title: "SonoArena: Formulating and Benchmarking Agentic Decision-Making in Ultrasound Examination"
authors: "Anjie Le, Zhiyuan Zhu, Can Peng, Jacques Souquet, Xin Yang, Cheng Ouyang, J. Alison Noble"
domain: "大语言模型"
tags:
  - 论文笔记
  - LLM-Agent
  - 医疗AI
  - 超声
  - 决策智能体
  - 基准
quality_score: "8.0/10"
related_papers: []
created: "2026-12-21"
updated: "2026-12-21"
status: analyzed
---

# SonoArena: Formulating and Benchmarking Agentic Decision-Making in Ultrasound Examination

## 核心信息
- **论文ID**：arXiv:2612.30897
- **作者**：Anjie Le, Zhiyuan Zhu, Can Peng, Jacques Souquet, Xin Yang, Cheng Ouyang, J. Alison Noble
- **机构**：University of Oxford / Shenzhen University / eSonic Imaging
- **发布时间**：2026-12-18
- **会议/期刊**：ICLR 2027（已录用）
- **链接**：[arXiv](https://arxiv.org/abs/2612.30897) | [PDF](https://arxiv.org/pdf/2612.30897)
- **引用**：--

## 摘要翻译

### 英文摘要
Ultrasound examination is a sequential decision-making process: a sonographer interprets the evidence acquired so far, decides where to scan next, and stops once the evidence is sufficient. Previous work on ultrasound AI has largely overlooked this decision loop. In this work, we formulate ultrasound examination as a partially observable Markov decision process (POMDP), in which diagnostic evidence is revealed only when the corresponding acquisition action is taken. Building on this formulation, we introduce SonoArena, an interactive benchmark in which ultrasound agents sequentially acquire diagnostic evidence and decide what to report. We theoretically characterize the operating regimes of different policy types, which is then supported by the empirical results. We benchmark 24 Large Language Model (LLM)-based policy configurations, spanning general-purpose and task-trained policies. The strongest task-trained policy outperforms the evaluated baselines overall, but remains below the reference, leaving room for more targeted training methods. These results demonstrate the necessity and feasibility of evaluating and training ultrasound agents not only by how well they interpret acquired observations, but also by whether they can make the right decision about what to acquire to support their conclusions.

### 中文翻译
超声检查是一个序贯决策过程：超声医师解读当前已获取的证据、决定下一步扫哪里、在证据充分时停止。此前的超声 AI 工作大多忽略了这个决策闭环。本文把超声检查形式化为**部分可观测马尔可夫决策过程（POMDP）**——诊断证据只有在采取相应采集动作时才会被揭示。基于此形式化，引入 **SonoArena**，一个交互式基准，让超声智能体序贯地采集诊断证据并决定报告什么。论文从理论上刻画了不同类型策略的有效运行区间，并被实证结果所支持。论文对 24 个基于 LLM 的策略配置（涵盖通用与任务训练的）进行了基准测试。最强的任务训练策略整体上超越了所评估的基线，但仍低于参考策略，为更定向的训练方法留下空间。这些结果说明：评估和训练超声智能体，不仅要看它们如何解读已获取的观测，还要看它们能否做出"采集什么来支撑结论"的正确决策。

### 核心要点提炼
- **研究背景**：超声与 CT/MRI 不同，"采集"与"解读"交织，检查质量取决于探头位置与取向，但此前的超声 AI 只覆盖了闭环的一部分。
- **研究动机**：缺少对"超声检查的模块内策略"（选择采集动作、何时停止、报告是否有据）的建模与评测。
- **核心方法**：把超声检查形式化为 POMDP，构建闭环基准 SonoArena，并给出两类参考策略（clairvoyant 上界、HYDRA 教师）。
- **主要结果**：24 个 LLM 策略 + 程序化参考中，任务训练策略整体最优但仍低于参考；策略排名随采集区间与评测轴变化。

## 研究背景与动机

### 领域现状
超声是最常用的成像模态之一，但有效检查依赖稀缺的专业知识（尤其基层、急诊、资源匮乏场景）。与 X 光/CT/MRI"先采集后解读"不同，超声是"采集—解读"交织的闭环：每帧图像都是检查者选择的视图，其诊断内容取决于探头位置与取向。此前超声 AI 只覆盖闭环的一部分——视觉模型解读已采集的图像/视频（提供有限的采集支持），引导/机器人系统追求预定义视图（忽略采集的自适应特性），交互式医疗智能体则停留在高层次临床决策（几乎无物理交互）。

### 现有方法的局限性
1. **忽略决策闭环**：未建模"选择采集动作—决定何时停止—确保报告有据"这一模块内策略。
2. **静态评测失效**：超声中"证据缺失≠缺失证据"，未观测到的发现可能真不存在、也可能只是被漏掉，静态评测无法捕捉这种动态性。
3. **缺少采集决策评测**：现有工作只评"解读得对不对"，不评"采得对不对"。

### 研究动机
构建一个把静态超声报告转化为动态环境的闭环基准，让智能体在有限预算下采集动作依赖的证据、决定何时停止、生成诊断报告，并事后从采集轨迹、结构化结论、自由文本报告三个维度评测。

## 研究问题

核心研究问题：**如何把超声检查形式化为 POMDP，并构建一个闭环基准来评测与训练超声智能体——不仅评其"解读已获取观测"的能力，更评其"决定采集什么以支撑结论"的决策能力？**

## 方法概述

### 核心思想
把超声检查建模为 POMDP M = (S, A, O, T, Z, R, b_0)，隐状态 s = (y, Ω)：y 记录哪些发现存在，Ω 记录每个发现是否可通过每个声窗被看到。由于病理与声窗可达性在检查中不变，转移模型为恒等 T(s′|s,a)=1[s′=s]，不确定性集中在观测模型 Z(o|s,a)。每个采集动作只揭示窗口依赖的不完美视图，其观测结果可能改变下一步扫哪里。终点回报 R(s, τ, r̂) = Σ_i u(r̂_i, y_i, Ω_·i, h_T) − λ Σ_a c(a)，在报告效用与采集成本之间权衡。

### 方法框架

#### 整体架构

![[2612.30897_fig1.png|600]]

> 图 1：超声检查作为 POMDP——检查者在"当前视图感知、对未观测发现的信念、下一个采集动作"之间交替（左）；每次扫查只揭示潜在状态的一部分，后续动作由更新后的信念选择，循环直到证据足以生成报告（右）。

#### 关键步骤
1. **五大组件定义超声世界**：病人状态 (y, Ω)、扫描动作 SCAN(w)、设备动作 MODE(μ)/CAPTURE(w)、超声观测（统一自然语言解读 + DETAIL/MEASURE）、偶发事件（持续性的访问障碍 + 可重试的 miss + 瞬时采集/设备故障）。
2. **网关中介交互**：gateway 隐藏状态、执行工具调用、计时、记录 episode；回合在提交报告或耗尽预算时结束。
3. **事后评测**：scorer 对比隐藏 ground-truth 与三件产物——采集轨迹（覆盖率/可用视图/耗时）、结构化发现（决定回报与负性声明的证据许可）、自由文本报告（LLM attributor 解析声明 + 确定性规则检查无据/矛盾内容）。
4. **两类参考策略**：clairvoyant（可观察隐状态、穷举窗口子集求精确解，作为性能上界）+ HYDRA（无隐状态、维护信念、按最大 EVOI 选择动作的假设驱动智能体，作为可执行教师）。

### 理论刻画（核心贡献）
- **命题 1（可预测检查几乎无需自适应）**：当典型状态主导先验、采集可靠时，重放固定协议的损失有界 V⋆ − V^{π_OL} ≤ (δ + Nβ)Δ，对应筛查超声场景。
- **命题 2（可行动观测需要自适应）**：当观测改变后续采集的价值时，每个固定协议都可能有非零损失，对应诊断超声场景。
- **命题 3（典型重复采集）**：在单一发现 + 单窗口重复扫描场景下，HYDRA（M=1）在特定条件下全局最优。

## 关键创新
1. **POMDP 形式化**：首次把超声检查严格形式化为 POMDP，分离"病人发现"与"声窗可达性"，刻画固定协议何时够用、何时需要观测条件化采集。
2. **闭环基准 SonoArena**：三个报告接地的 case 家族 + 合成压力测试，提供动作依赖观测与反事实轨迹，分离评测采集、结论、报告。
3. **策略诊断**：24 个 LLM 策略 + 程序化参考的评测揭示通用策略与任务训练策略在不同区间的互补失效。

## 实验结果
- **整体结论**：最强的任务训练策略（Qwen3-8B 经 SFT→GRPO）整体超越所评基线，但仍低于参考策略。
- **策略分化**：通用 LLM 策略在需要"转向"的设定中更好，但在扫描协议稳定时有时落后于简单程序化策略；任务训练策略相反——SFT 学会协议遵循与重采集，GRPO 恢复自适应。这与理论分析一致。
- **规模效应**：性能普遍随 backbone 模型规模提升；没有策略在所有区间领先。
- **采集≠报告忠实**：更好采集不总是产生更忠实的报告——若干采集更多证据的智能体在自由文本中加了更多无据声明；任务训练策略此类错误更少（尽管没有专门的报告忠实度目标）。

## 深度分析

### 优点
1. **填补空白**：把"超声检查的决策闭环"这一被长期忽视的问题形式化，问题定义清晰且有临床洞察（证据缺失≠缺失证据）。
2. **理论与实证结合**：三个命题从理论上刻画"何时需要自适应"，并被 24 策略评测结果所支持，方法论严谨。
3. **评测设计细致**：分离"采集—结论—报告"三轴，并揭示"采集好 ≠ 报告忠实"这一反直觉现象，对后续研究有指导价值。

### 局限
1. **抽象感知层**：为聚焦推理层，感知与探头控制通过观测接口抽象掉了（统一自然语言解读），未评估端到端视觉-控制联合策略。
2. **单模态、单中心**：仅聚焦超声，且 case 来自有限的源报告家族，真实临床多样性与跨模态泛化待验证。
3. **报告忠实度无专门目标**：任务训练策略没有针对报告忠实度设计损失，靠间接学到，可能不稳定。

### 与大语言模型领域的关系
本文属于"LLM 医疗决策智能体 + 可交互基准"路线，是 LLM Agent 从数字工具使用延伸到物理/医疗交互的代表工作。它与"交互式医疗智能体"（证据采集、诊断测试、记录导航）一脉相承，但首次深入"模块内采集策略"这一更细粒度、更物理的层面。评测框架上，与 [[Can_LLMs_Plan_Without_PDDL_Post-Training|LLM 规划能力]]、智能体基准构建等工作共享"用闭环环境检验决策能力"的方法论。

## 个人评价
一篇问题定义清晰、理论与实证俱佳的医疗智能体基准工作：把超声检查的闭环决策本质提炼为 POMDP，并据此构建可交互基准 + 理论刻画 + 大规模策略评测。"采集好 ≠ 报告忠实"这一发现尤其有价值，为后续"采集决策 + 报告忠实"的联合训练指明了方向。作为 ICLR 2027 录用工作，其框架有望成为超声智能体评测的标准参照。

**综合评分：8.0/10**（形式化与基准贡献突出、理论实证结合好，但感知抽象与跨场景泛化待补）
