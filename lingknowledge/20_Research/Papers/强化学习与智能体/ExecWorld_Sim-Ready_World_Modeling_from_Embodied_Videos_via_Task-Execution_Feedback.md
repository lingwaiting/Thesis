---
date: "2026-12-21"
paper_id: "arXiv:2612.31059"
title: "ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback"
authors: "Zikai Wang, Zhilu Zhang, Zhixiong Ma, Hongzhi Zhang, Hui Li, Wangmeng Zuo"
domain: "强化学习与智能体"
tags:
  - 论文笔记
  - 智能体
  - 世界模型
  - Real-to-Sim
  - 具身智能
  - 机器人
quality_score: "8.5/10"
related_papers: []
created: "2026-12-21"
updated: "2026-12-21"
status: analyzed
---

# ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback

## 核心信息
- **论文ID**：arXiv:2612.31059
- **作者**：Zikai Wang, Zhilu Zhang, Zhixiong Ma, Hongzhi Zhang, Hui Li, Wangmeng Zuo
- **机构**：哈尔滨工业大学（Harbin Institute of Technology）
- **发布时间**：2026-12-18
- **会议/期刊**：arXiv 预印本（cs.RO / cs.AI）
- **链接**：[arXiv](https://arxiv.org/abs/2612.31059) | [PDF](https://arxiv.org/pdf/2612.31059)
- **引用**：--

## 摘要翻译

### 英文摘要
Multimodal LLM agents offer a promising paradigm for building simulation-ready worlds from embodied manipulation videos via code synthesis. However, existing agents rely primarily on visual checks, ungrounded self-assessments, or coarse execution signals, making it difficult to validate coupled modeling assumptions and pinpoint error sources. We present ExecWorld, an agentic framework that closes the refinement loop through an iterative execute-feedback-refine cycle. By running both demonstrated and probing manipulation tasks in simulation, ExecWorld extracts structured and quantified feedback across visual consistency, physical validity, and task constraints. This multi-level evidence identifies failure causes and guides targeted revisions to both the world representation and its associated policies. Extensive experiments on the Video2World benchmark demonstrate that ExecWorld achieves a state-of-the-art V2WScore of 68.14 and outperforms existing automated agentic baselines, with substantial gains in physical validity and complex manipulation success.

### 中文翻译
多模态 LLM 智能体为"通过代码合成从具身操作视频构建仿真就绪世界"提供了有前景的范式。然而现有智能体主要依赖视觉检查、无依据的自我评估或粗糙的执行信号，难以验证耦合的建模假设、定位错误来源。本文提出 **ExecWorld**，一个通过"执行—反馈—精修"迭代闭环来收敛世界构建的智能体框架。通过在仿真中同时运行"演示任务"和"探测任务"，ExecWorld 从**视觉一致性、物理有效性、任务约束**三个层面提取结构化、可量化的反馈。这种多层次证据能识别失败原因，并指导对世界表示及其策略进行针对性修正。在 Video2World 基准上的大量实验表明，ExecWorld 达到了 68.14 的 SOTA V2WScore，显著超越现有自动化智能体基线，在物理有效性与复杂操作成功率上均有明显提升。

### 核心要点提炼
- **研究背景**：真实到仿真（Real-to-Sim）从具身视频构建可交互仿真世界，是机器人数据合成与策略评估的关键，但现有智能体难以验证耦合的建模假设。
- **研究动机**：二元的成功/失败信号无法区分错误来自"世界建模"还是"策略执行"，需要结构化的执行接地反馈。
- **核心方法**：ExecWorld 用"执行—反馈—精修"闭环，从视觉、物理、任务三层提取量化反馈，驱动世界与策略的迭代修正。
- **主要结果**：Video2World 上 V2WScore 达 68.14，超越 Real2Gym 等 agentic 基线，物理有效性与复杂操作成功大幅提升。

## 研究背景与动机

### 领域现状
机器人操作的规模化需要多样的交互数据与充分的策略评估，但物理环境中获取这些成本高昂。Real-to-Sim 把真实机器人/人类演示视频转化为仿真世界，用于数据合成与策略开发。早期方法（如 GRS）依赖模块化流水线（分割 + 3D 资产库匹配），对开放世界场景鲁棒性差；近年多模态智能体（Agentic Real2Sim、NeoWorld-Pro、Real2Gym）通过工具编排与代码合成实现自动化，但仍以局部视觉-几何对齐和粗糙可行性检查为核心。

### 现有方法的局限性
1. **反馈粗糙**：依赖视觉对齐、静态几何检查或无依据的自我评估，无法验证耦合的建模假设。
2. **信号二元**：即使使用执行，成功/失败二元信号也无法隔离错误来源（世界建模 vs 策略执行）。
3. **缺少任务级验证**：一个仿真就绪的世界最终要支撑长程操作，其建模质量须通过"完整任务执行"而非静态合理性来验证。

### 研究动机
构建一个能支撑长程机器人操作、且建模质量通过完整任务执行来验证的世界，需要**结构化、执行接地的反馈**，回答三个互补问题：①重建世界是否匹配视觉观测；②是否支持物理可行的交互；③目标任务能否在满足功能与安全约束下完成。

## 研究问题

核心研究问题：**如何设计一个智能体框架，从具身操作视频中构建"仿真就绪"的世界（3D 资产 + 机器人配置 + 任务 + 策略），并通过"执行—反馈—精修"闭环用多层级量化证据定位并修正建模与策略的错误？**

## 方法概述

### 核心思想
ExecWorld 把世界构建视为一系列**可被修正的决策**：从输入视频初始化一个分层世界表示 θ = (S, R, T)（场景 S、机器人配置 R、任务集 T），为每个任务生成可执行策略 Π。在每轮迭代中，仿真器执行当前策略，ExecWorld-harness 从轨迹中提取三层量化反馈 F = {视觉一致性 F_V、物理有效性 F_P、任务约束 F_T}，智能体据此把差异关联到具体的建模假设 h_j，并针对性修正资产属性、空间配置、机器人配置或策略。

### 方法框架

#### 整体架构

![[2612.31059_fig2.png|700]]

> 图 2：ExecWorld 整体概览——从输入视频构建初始世界草稿（含物理属性资产、机器人配置、任务与策略），随后通过执行-精修循环迭代修正：每轮执行当前策略、分析轨迹得到视觉/物理/任务三层量化反馈，据此针对性修正场景资产、机器人配置或策略。

#### 关键步骤
1. **初始世界构建**：用 SAM2 分割 + 层次化场景树分析物体及其空间/功能依赖；对规则几何用 Blender 脚本建模，不规则物体可用 TRELLIS 生成网格；再分配碰撞代理、关节结构、质量、惯性、摩擦等物理属性，把视觉上欠约束的属性记为"建模假设 h_j"。
2. **机器人配置与任务**：只配置机器人基座位姿与初始关节位置，固定机器人固有物理参数（禁止修改增益、力/速度限制、摩擦等），禁止人为关节，确保抓取依赖真实物理接触；除演示任务外，再设计探测任务检验欠约束的资产属性。
3. **执行派生反馈**：仿真执行策略得到轨迹 τ_i，记录物体位姿、关节位置/速度、接触力、碰撞、穿透等；harness 从实例级提取三层反馈。
4. **反馈驱动精修**：智能体把视觉差异、物理约束违例、未满足的任务条件关联到 h_j 与策略决策，选择修正目标，更新世界与策略，冻结版本并重渲染，再评估视觉一致性，进入下一轮。

### 三层反馈机制（核心贡献）
- **视觉一致性**：对每个实例比较渲染/观测掩码的 mask IoU、bbox IoU、面积比、质心距离、边界 F1、深度偏移，及世界空间 6-DoF 位姿变化与表面 Chamfer 距离，提供局部、可操作的修正目标。
- **物理有效性**：检查碰撞代理一致性、静置稳定性（位移/残余速度/关节跟踪误差）、动态可行性（关节限位违例、速度、跟踪误差）与安全（净接触力、接触冲量、穿透量）。
- **任务约束**：用评估函数 g_j(τ_i) 检验"执行安全"与"功能可行性"（如插座深度是否够插入、碗容量是否够装水果），任务完成指示 ŷ = ∏ 1[r_j ∈ B_j]，只有 ŷ=1 且物理约束满足才算成功。

## 关键创新
1. **执行接地的世界精修**：把 Real-to-Sim 从"视觉对齐/静态检查"升级为"完整任务执行驱动的量化反馈"，能定位并修正耦合建模假设。
2. **三层结构化反馈**：视觉一致性、物理有效性、任务约束三个互补层面，从静态对齐到物理可行性再到任务语义逐级评估。
3. **探测任务设计**：针对视觉欠约束的资产属性主动设计补充探测任务，检验关节、碰撞几何、质心等不可直接观测的性质。

## 实验结果
- **主结果**：Video2World 上 V2WScore 达 **68.14**（SOTA），显著超越现有 agentic 基线（如 Real2Gym）。
- **定性对比**：在 V2W-Hard 的 RoboDojo charger、in-house wallet、FurnitureBench cabinet top、HOT3D 等场景上，ExecWorld 的 real-to-sim 任务执行质量明显优于 Real2Gym。
- **优势维度**：物理有效性与复杂操作成功率的提升尤为显著，说明执行接地反馈对"视觉上合理但物理/任务上不可行"的假设尤其有效。
- **实现细节**：harness 基于 Smolagents，主干模型为 GPT-6 Astra，物理仿真用 Isaac Sim 5.1（PhysX，4ms 步长），感知工具链含 SAM2、Depth Anything 3、WiLoR，运动规划用 cuRobo。

## 深度分析

### 优点
1. **问题定位精准**：直击 Real-to-Sim 的"二元信号无法隔离错误来源"痛点，用三层量化反馈把精修决策落地到具体资产/策略。
2. **方法论完备**：从层次化场景树、物理属性资产构建，到探测任务设计、三层反馈、迭代精修，形成端到端闭环。
3. **工程严谨**：沙箱隔离防止访问 ground-truth 标注、完整记录智能体交互日志、固定机器人固有物理参数，实验可控性与可复现性高。

### 局限
1. **依赖强大主干模型**：使用 GPT-6 Astra 作为 backbone，其代码合成与推理能力是方法上限的关键，开源模型上的表现未验证。
2. **计算成本高**：迭代执行 + 路径追踪渲染 + 多次仿真 rollout 开销大，未报告单世界构建的时间/成本。
3. **场景覆盖**：主要面向桌面级操作与手持物体交互，对更开放、动态的环境（如移动操作、多智能体协作）的泛化性待验证。

### 与强化学习与智能体领域的关系
本文属于"具身智能 + 世界模型 + LLM Agent"交叉方向，是 Real-to-Sim 世界建模路线（GRS → Agentic Real2Sim → NeoWorld-Pro → Real2Gym）上的重要推进。它把"用执行反馈闭环精修世界与策略"的思路落地，与 [[MA-BPTT_Scaling_Multi-Agent_Reinforcement_Learning_with_Differentiable_World_Models|可微世界模型]]、[[DangerWorld_for_Safer_Policy_Learning_Safety-critical_World_Models_for_Safer_Autonomous_Driving_Policies|安全世界模型]] 等世界模型工作互补——前者强调可微优化，后者强调安全约束，本文强调执行接地的量化反馈精修。

## 个人评价
一篇工程与思路都很扎实的具身智能工作：把 Real-to-Sim 的难点（耦合假设难以验证）转化为"执行—反馈—精修"的可执行闭环，三层反馈设计清晰、诊断性强。虽然依赖闭源强模型、计算开销未披露，但对"从视频构建可用仿真世界 + 策略"这一方向提供了可复现的范式。

**综合评分：8.5/10**（问题定位精准、方法完备、实验扎实，但依赖强主干模型且成本未明）
