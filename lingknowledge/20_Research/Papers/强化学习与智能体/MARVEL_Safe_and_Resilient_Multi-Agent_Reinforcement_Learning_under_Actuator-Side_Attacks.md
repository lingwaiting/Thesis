---
date: "2026-12-23"
paper_id: "arXiv:2612.35837"
title: "MARVEL: Safe and Resilient Multi-Agent Reinforcement Learning under Actuator-Side Attacks"
authors: "Keshawn Smith, Mohamadamin Rajabinezhad, Shan Zuo"
domain: "强化学习与智能体"
tags:
  - 论文笔记
  - 强化学习与智能体
  - 多智能体强化学习
  - 安全强化学习
  - 控制屏障函数
  - 自动驾驶
quality_score: "8.0/10"
related_papers: []
created: "2026-12-23"
updated: "2026-12-23"
status: analyzed
---

# MARVEL: Safe and Resilient Multi-Agent Reinforcement Learning under Actuator-Side Attacks

## 核心信息
- **论文ID**：arXiv:2612.35837
- **作者**：Keshawn Smith, Mohamadamin Rajabinezhad, Shan Zuo
- **机构**：University of Connecticut（康涅狄格大学，Department of Electrical and Computer Engineering，Storrs, CT）
- **发布时间**：2026-12-21
- **会议/期刊**：arXiv 预印本（cs.MA / cs.LG / cs.RO）
- **链接**：[arXiv](https://arxiv.org/abs/2612.35837) | [PDF](https://arxiv.org/pdf/2612.35837)
- **引用**：--

## 摘要翻译

### 英文摘要
Multi-agent reinforcement learning (MARL) enables cooperative decision-making in connected autonomous vehicles (CAVs), yet ensuring safety under actuator-side corruptions remains challenging. While recent advances in safe reinforcement learning integrate control barrier function (CBF)-based safety filtering and reward shaping to encourage policies to internalize safety constraints, extending this paradigm to address resilience against actuator-side attacks remains largely unexplored. We propose MARVEL, a unified framework for resilience-aware cooperative learning and control that integrates attack-resilient control barrier functions (AR-CBFs) into MARL training. MARVEL combines attack-resilient safety filtering with resilience-aware reward shaping to minimize corrective interventions and preserve future maneuver feasibility, encouraging policies to internalize both safety and resilience objectives. Preliminary CARLA highway experiments using only a nominal CBF-QP at runtime suggest that MARVEL reduces collision rates under attack from 18% to 4% and recovery time by 65% compared with filter-only training, while reducing training-time filter interventions from 28.4% to 11.3%.

### 中文翻译
多智能体强化学习（MARL）能让网联自动驾驶车辆（CAV）学习协同决策，但在执行器侧遭受破坏时确保安全性仍然极具挑战。尽管近期安全强化学习进展通过整合基于控制屏障函数（CBF）的安全滤波与奖励塑形来促使策略内化安全约束，但把这一范式扩展到"对抗执行器侧攻击的韧性"仍基本未被探索。本文提出 **MARVEL**，一个面向韧性感知的协同学习与控制统一框架，将攻击韧性控制屏障函数（AR-CBF）整合进 MARL 训练。MARVEL 结合了攻击韧性安全滤波与韧性感知奖励塑形，以最小化校正干预、保留未来机动可行性，促使策略同时内化安全与韧性目标。在运行时仅使用标称 CBF-QP 的 CARLA 高速公路初步实验中，MARVEL 将攻击下的碰撞率从 18% 降至 4%，恢复时间较"仅滤波训练"缩短 65%，同时把训练期滤波干预从 28.4% 降至 11.3%。

### 核心要点提炼
- **研究背景**：MARL 让 CAV 通过 V2V 通信学习协同机动，但学习到的策略没有安全保证；当攻击者向执行器注入控制输入假数据注入攻击（FDIA）时，这一缺口进一步扩大。
- **研究动机**：安全滤波（CBF）只修正当前命令，且随着攻击补偿收紧约束会越来越保守——当前可行的机动可能在下一步留下极少的可行选择，现有方法无法在"执行器侧攻击"下保留未来机动可用性。
- **核心方法**：把 AR-CBF 安全滤波与韧性感知奖励相结合——奖励惩罚（i）所选机动的归一化补偿约束赤字，以及（ii）下一状态的不可行机动比例（feasible maneuver ratio）。
- **主要结果**：攻击下碰撞率 4%（对比 filter-only 18%、标称 28%、CBF-RL 30%），恢复时间缩短 65%，训练期干预频率 28.4%→11.3%。

## 研究背景与动机

### 领域现状
安全 MARL 方法为网联车辆把协同策略与 CBF 安全护盾配对，稳健变体通过 V2V 通信在多车道高速上实现了从仿真到硬件的迁移（Smith 2025）。但这些方法把护盾当作固定组件，并假设执行器未被攻破。攻击韧性安全方面，输入-状态安全 CBF（ISSf）在受限扰动下保持扩大后的安全集不变；攻击感知 CBF 方法则依赖估计器、冗余或已知故障模式。AR-CBF（Rajabinezhad 2026）无需这些假设，用自适应补偿项对抗未知、无界控制输入攻击，保证"一致最终安全"（Uniform Ultimate Safety, UUS）。

### 现有方法的局限性
1. **只修正当前命令**：AR-CBF 与其它安全滤波一样，只最小化修改当前命令，不优化被允许机动的长期后果。
2. **补偿收紧导致保守**：攻击补偿项 $\Psi_{ij}$ 随时间收紧约束，当前可行的机动可能导致后续状态可行机动寥寥无几。
3. **多智能体耦合被忽视**：每个智能体的决策影响邻居的安全约束，一个车辆的执行器被攻破会限制未受攻击车辆的机动选择。

### 研究动机
在控制输入 FDIA 下，满足当前攻击补偿约束并不保证后续机动可用性。考虑一辆 CAV 在攻击诱导的无意加速下接近慢车：保持速度或减速的命令可能都满足当前 AR-CBF 约束，但前者可能缩小车距、在下一次决策留下更少的可行机动。因此需要学习"既满足当前补偿约束、又在演化攻击补偿下保留机动选择"的协同策略，且不要求显式建模联合转移动力学。

## 研究问题

核心问题：**如何训练协同 MARL 策略，使其在执行器侧攻击下既能保持安全，又能保留未来机动可行性（韧性），从而在部署时减少对在线攻击补偿的依赖？**

具体拆解为：
1. 如何量化每个智能体在演化攻击补偿约束下的"机动可用性"？（引入 feasible maneuver ratio $\rho_i$）
2. 如何设计奖励，使策略在训练中内化"最小化滤波器干预 + 保留未来可行机动"？
3. 在仅使用标称 CBF-QP（不提供攻击保护）的部署配置下，学到的策略能否比"仅滤波训练"更安全、恢复更快？

## 方法概述

### 核心思想
MARVEL 采用 RSR-RSMARL（Smith 2025）作为底层学习者，在训练中把 AR-CBF 安全滤波与韧性感知奖励塑形结合起来。关键创新是**奖励反馈两个量**：所选机动的归一化补偿约束赤字，以及下一状态的可行机动比例，从而把"当前动作安全"（CBF-RL 的做法）扩展到"在演化补偿下保留后续机动可用性"。

![[2612.35837_fig1.png|600]]

> 图1：MARVEL 架构。每个智能体的 MARL 策略从局部观测与 V2V 消息中选取离散机动；训练时 AR-CBF 滤波器（$\arg\min$ QP）在执行器侧攻击 $\boldsymbol{d}_i(t)$ 前最小修正所选机动原语，奖励（$R\cdot G\cdot J$ 式三项）惩罚该修正以及下一步安全机动的损失；部署时策略以标称 CBF-QP 运行。

### 方法框架

#### 威胁模型与机动空间
考虑 $N$ 个 CAV 通过 V2V 通信协同，攻击者向被攻击车辆的控制器-执行器通道注入控制输入 FDIA $\boldsymbol{d}_i(t)$，满足 $\|\boldsymbol{d}_i(t)\|\le c_i e^{\kappa_i t}$（EU-FDIA，未知幅值与增长率）。每个智能体在决策步 $k$ 从 6 个离散机动中选择一个：保持车道、左变道、右变道、加速、减速、紧急停车，每个机动对应一个有限控制原语库中的 $\boldsymbol{u}_a$。

#### 安全与可行机动
安全集 $\mathcal{C}=\bigcap_{(i,j)\in\mathcal{E}_s}\{h_{ij}\ge 0\}$；由于无界攻击下无法保证 $\mathcal{C}$ 的前向不变性，采用"一致最终安全"（UUS）定义：轨迹可短暂偏离 $\mathcal{C}$ 至多 $\varepsilon$，但须在 $T$ 内回到并保持其中。可行机动集定义为 $\mathcal{A}_i^{\mathrm{safe}}=\{a:\psi_i(\boldsymbol{x},t,a)\ge 0\}$，可行机动比例 $\rho_i=|\mathcal{A}_i^{\mathrm{safe}}|/|\mathcal{A}_i|$。

#### AR-CBF 安全滤波器
补偿约束残差定义为
$$c_{ij}(\boldsymbol{x},t,\boldsymbol{u}_i)=L_{f_i}h_{ij}+L_{g_i}h_{ij}\boldsymbol{u}_i+\lambda h_{ij}-\Psi_{ij}(\boldsymbol{x},t)$$
其中自适应补偿项 $\Psi_{ij}=\frac{\|L_{g_i}h_{ij}\|^2 e^{\eta_{ij}(t)}}{\|L_{g_i}h_{ij}\|+\varphi(t)}$，$\dot\eta_{ij}=p\|L_{g_i}h_{ij}\|$。滤波器通过求解 QP 最小化 $\frac12\|\boldsymbol{u}_i-\boldsymbol{u}_{a_{i,k}}\|^2$ s.t. $c_{ij}\ge 0$，得到最小修正命令 $\boldsymbol{u}_i^{\mathrm{safe}}$。攻击在滤波器下游注入：$\boldsymbol{u}_i^{\mathrm{act}}=\boldsymbol{u}_i^{\mathrm{safe}}+\boldsymbol{d}_i(t)$。

#### 韧性感知奖励
奖励惩罚（i）所选机动在补偿约束下的归一化赤字，以及（ii）下一状态可行机动比例的损失。作者证明修正项下界滤波器的干预量，并在滤波器可行时训练继承 AR-CBF 的一致最终安全。

## 实验

### 实验设置
- **仿真**：CARLA v0.9.14 同步模式，仿真步长 $\delta t=0.05$s，多车道高速 $N=3$ 个 CAV + 3 辆突然刹车/变速/变道的危险车辆，初始条件与危险物放置逐幕随机。策略在 $\Delta t=0.1$s 决策，V2V 消息 5Hz 交换。车-车安全用时间车头时距屏障 $h_{ij}=\Delta p_{ij}-\tau v_i-d_{\min}$。
- **攻击**：向随机选中的智能体的加速度通道注入执行器侧攻击，类型含偏差、振荡、间歇、增益型失效率（LoE）与指数无界 FDIA（EU-FDIA），评估含未见的攻击参数与起始时刻。
- **变体**：Nominal（RSR-RSMARL）、CBF-RL、Filter-only（AR-CBF）、MARVEL w/o feas.、MARVEL（完整），共享同一预训练策略训练 100 幕（每幕 20s）。
- **部署**：仅用标称 CBF-QP（不提供攻击保护）评估，隔离"策略学到的韧性"与"运行时补偿"。

### 主要结果
- **H1（修正项减少干预）**：修正项将干预频率从 28.4%（filter-only）降至 16.2%，加入可行性项后进一步降至 11.3%；平均修正幅值 0.46→0.28→0.19。
- **H2（可行性项减少安全偏离）**：FDIA 下 MARVEL 碰撞率 4%，对比 CBF-RL 30%、标称 28%、filter-only 18%；可行性项使 $\varepsilon$ 从 1.12 降至 0.48m、恢复时间 $T$ 从 2.48 降至 1.26s，同时 $\bar\rho$ 从 0.66 升至 0.82。

![[2612.35837_fig2.png|600]]

> 图2：CARLA 训练曲线——各变体的标称回报、碰撞率与干预频率对比。

### 实验严谨性
- 目前为单种子初步结果（作者在 TODO 中标注需多种子验证）；硬件 F1TENTH 验证计划中（Jetson Orin Nano + 无线 V2V，攻击在下游仿真）。
- 变体隔离清晰：所有变体共享学习者与超参，仅训练滤波器与奖励不同，可在"标称 CBF-QP 部署"下公平归因。

## 深度分析

### 研究价值
1. **首次把"韧性"显式建模为训练目标**：将 AR-CBF 的"一致最终安全"从运行时滤波器下沉到策略学习中，奖励中的"可行机动比例"概念简洁且可计算（离散动作空间使 $\rho_i$ 易于计算）。
2. **修正项下界滤波器干预**：理论保证让"减少干预"的奖励信号与"滤波器实际纠正了多少"严格对应，避免奖励与安全机制脱节。
3. **部署配置务实**：用标称 CBF-QP（无攻击保护）评估，证明学到的韧性不依赖运行时攻击补偿，这对真实部署很有意义。

### 局限性
- 单种子初步结果，统计显著性不足；碰撞率/恢复时间等数字需多种子确认。
- 仅在 3 车 + 3 危险车的高速场景验证，泛化到更复杂城市/交叉口场景未知。
- 硬件实验仍是"计划中"，sim-to-real 差距尚未闭合。

### 未来工作
多种子评估、F1TENTH 实体验证、研究可行性项随智能体数量与攻击严重度的可扩展性。

## 相关论文对比
| 方法 | 安全机制 | 是否考虑未来机动可用性 | 是否对抗攻击 |
|---|---|---|---|
| CBF-RL (Yang 2025) | 标称 CBF 滤波 + 修正奖励 | 否 | 否 |
| AR-CBF (Rajabinezhad 2026) | 自适应补偿滤波 | 否（仅当前命令） | 是 |
| **MARVEL** | AR-CBF 滤波 + 韧性奖励 | **是（feasible maneuver ratio）** | **是** |

## 结论
MARVEL 通过把 AR-CBF 安全滤波与"惩罚滤波器修正 + 惩罚未来机动损失"的韧性感知奖励相结合，训练出在执行器侧攻击下既安全又有韧性的协同 MARL 策略。初步结果表明该奖励显著降低了对滤波器的依赖，并在仅用标称 CBF-QP 部署时提升了攻击下的韧性与恢复速度。核心方法论（把"机动可用性"作为显式优化目标）对安全关键的多智能体控制有普适借鉴意义。
