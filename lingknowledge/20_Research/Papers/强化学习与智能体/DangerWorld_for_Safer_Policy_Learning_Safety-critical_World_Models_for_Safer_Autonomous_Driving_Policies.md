---
date: "2026-12-19"
paper_id: "arXiv:2612.29367"
title: "DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies"
authors: "Shuhong Zheng, Sushant Veer, Thomas Tian, Han Qi, Yulong Cao, Chaowei Xiao, Yan Wang, Igor Gilitschenski, Boris Ivanovic, Marco Pavone, Xinshuo Weng"
domain: "强化学习与智能体"
tags:
  - 论文笔记
  - 世界模型
  - 自动驾驶
  - 安全关键
  - 强化学习
  - Safe-RL
quality_score: "8.5/10"
related_papers: []
created: "2026-12-19"
updated: "2026-12-19"
status: analyzed
---

# DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies

## 核心信息
- **论文ID**：arXiv:2612.29367
- **作者**：Shuhong Zheng, Sushant Veer, Thomas Tian, Han Qi, Yulong Cao, Chaowei Xiao, Yan Wang, Igor Gilitschenski, Boris Ivanovic, Marco Pavone, Xinshuo Weng
- **机构**：NVIDIA / Stanford 等多机构合作
- **发布时间**：2026-12-17
- **会议/期刊**：arXiv 预印本（cs.RO / cs.AI / cs.CV / cs.LG）
- **链接**：[arXiv](https://arxiv.org/abs/2612.29367) | [PDF](https://arxiv.org/pdf/2612.29367)
- **引用**：--

## 摘要翻译

### 英文摘要
World models offer a scalable way to generate autonomous driving scenarios for policy training and evaluation. However, current world models are predominantly trained on safe driving clips and are therefore biased towards generating nominally safe future rollouts, even when the observed driving history indicates unsafe behavior in safety-critical scenarios. To address this, we present DangerWorld, a controllable safety-critical world model that can generate safe and unsafe driving futures conditioned on visual history, ego meta-action, and a desired safety label. Specifically, we first adapt a pretrained world model to a limited collection of real unsafe videos and use it to generate hazardous continuations from nominal driving histories, expanding the available safety-critical training data. We then combine the simulated unsafe videos with real safe videos to train the final model for controllable generation of safe and unsafe futures. Beyond simulating hazardous scenarios, DangerWorld provides a framework for evaluating and improving the safety of driving policies. Using our generated safety-critical driving videos, we curate an open-loop safety benchmark for evaluating the safety of driving policies, and derive a safety-critical training set with ego vehicle's recovery trajectories for policy fine-tuning. Comprehensive experiments demonstrate that fine-tuning on our curated safety-critical data substantially improves the safety of existing driving policies across both open-loop and closed-loop evaluation benchmarks, including a nearly 80% reduction in unsafe driving behaviors. Our project website is available at https://zsh2000.github.io/dangerworld/.

### 中文翻译
世界模型为自动驾驶场景生成提供了一种可扩展的途径，可用于策略训练与评估。然而，当前世界模型主要在安全驾驶片段上训练，因此即便观测到的驾驶历史已经表现出不安全行为，它们仍倾向于生成"名义上安全"的未来 rollout。为此，本文提出 DangerWorld——一个**可控的安全关键世界模型**，可根据视觉历史、自车元动作和期望的安全标签，生成安全或不安全的驾驶未来。具体地，我们先把一个预训练世界模型适配到少量真实危险视频上，用它从名义安全的历史中生成危险延续，从而扩充安全关键训练数据；再把模拟的危险视频与真实安全视频结合，训练最终模型以实现安全/不安全未来的可控生成。除了模拟危险场景，DangerWorld 还提供了一个评估与改进驾驶策略安全性的框架：用生成的视频构建一个开环安全基准，并导出带自车恢复轨迹的安全关键训练集用于策略微调。综合实验表明，用我们整理的安全关键数据微调能显著提升现有驾驶策略在开环与闭环评估基准上的安全性，危险驾驶行为减少近 80%。项目主页：https://zsh2000.github.io/dangerworld/。

### 核心要点提炼
- **研究背景**：世界模型是自动驾驶场景生成的重要工具，但现有模型在"安全数据"上训练，倾向于低估危险。
- **研究动机**：真实危险驾驶数据稀缺，导致世界模型对安全关键场景的生成存在"安全偏差"。
- **核心方法**：把预训练世界模型适配到少量真实危险视频 → 生成危险延续扩充数据 → 用"模拟危险 + 真实安全"联合训练可控安全/不安全生成模型。
- **主要结果**：构建安全关键训练集微调后，驾驶策略危险行为减少近 80%（开环 + 闭环）。

## 研究背景与动机

### 领域现状
世界模型（world model）已成为自动驾驶策略训练与评估的重要数据引擎，能大规模生成驾驶场景。但其训练数据大多来自"安全驾驶"片段，导致模型学到的是"安全世界"的先验，难以覆盖长尾的安全关键场景（near-miss、碰撞前兆、危险驾驶等）。

### 现有方法的局限性
1. **安全偏差（safety bias）**：在安全数据上训练的世界模型，即使输入历史已显示危险，仍倾向于生成"安全"的未来，无法再现危险场景。
2. **危险数据稀缺**：真实世界中的危险驾驶视频数量少、分布窄，难以直接支撑安全关键场景的规模化生成。
3. **缺少可控性**：现有模型无法按需生成"安全 vs 不安全"的未来，难以用于有针对性的安全性评估与策略改进。

### 研究动机
构建一个**可控的**安全关键世界模型，既能生成危险场景以扩充数据、评估策略安全性，又能生成带恢复轨迹的安全关键训练数据来微调策略，从而闭环地提升自动驾驶策略的安全性。

## 研究问题

核心研究问题：**能否构建一个可控的安全关键世界模型，从稀缺的真实危险数据中生成高质量危险场景，并据此（1）建立策略安全性评估基准、（2）导出安全关键训练集来微调策略，从而显著降低驾驶策略的不安全行为？**

## 方法概述

### 核心思想
DangerWorld 的关键是"把安全偏差转化为可控生成"。它先让预训练世界模型在小规模真实危险视频上适配，使其具备从名义安全历史中"想象"出危险延续的能力；再用这些模拟危险视频与真实安全视频混合训练，得到一个以"安全标签"为条件的可控生成器——同一个历史，给"安全"标签就生成安全未来，给"不安全"标签就生成危险未来。这个可控生成器既可用于开环安全评估，也可用于生成自车恢复轨迹的安全关键训练数据。

### 方法框架

#### 整体架构

![[2612.29367_fig1.png|600]]

> 图 1：DangerWorld 整体框架——可控安全关键世界模型的训练与下游评估/微调流程（论文 Fig. 1）。

![[2612.29367_fig2.png|600]]

> 图 2：DangerWorld 的可控生成机制——以视觉历史、自车元动作和安全标签为条件（论文 Fig. 2）。

#### 关键步骤
1. **适配预训练世界模型**：在少量真实危险视频上微调，让模型学会从安全历史生成危险延续。
2. **扩充危险数据**：从名义安全驾驶历史出发，生成大量危险延续，扩充安全关键训练数据池。
3. **可控联合训练**：用"模拟危险视频 + 真实安全视频"训练最终模型，以期望安全标签为条件，实现安全/不安全未来的可控生成。
4. **安全基准与微调**：用生成视频构建开环安全评估基准，并导出带自车恢复轨迹的安全关键训练集，微调驾驶策略。

## 关键创新
1. **安全关键世界模型的"可控生成"**：把安全/不安全未来作为显式条件，解决了现有世界模型的安全偏差问题。
2. **从稀缺数据到规模化扩充**：只需少量真实危险视频即可适配模型并批量生成危险延续，缓解危险数据稀缺瓶颈。
3. **"评估 + 改进"闭环框架**：同一套生成数据既用于评估策略安全性（开环基准），又用于微调策略（安全关键训练集），形成闭环。

## 实验结果

![[2612.29367_fig3.png|600]]

> 图 3：开环安全评估与策略微调后的安全性提升（论文 Fig. 3）。

![[2612.29367_fig4.png|600]]

> 图 4：闭环评估中危险驾驶行为的减少对比（论文 Fig. 4）。

- **安全性提升**：在开环与闭环评估基准上，用安全关键数据微调后的驾驶策略安全性显著提升。
- **危险行为减少**：不安全驾驶行为减少近 80%。
- **可控生成质量**：模型能按安全标签稳定生成安全/不安全两类未来，克服安全偏差。
- **数据效率**：仅需少量真实危险视频即可适配并规模化扩充安全关键数据。

## 深度分析

### 优点
1. **问题切中要害**：安全偏差是世界模型应用于自动驾驶安全评估时被长期忽视的问题，本文从"可控生成"角度给出了清晰解法。
2. **数据高效的解决路径**：用"少量真实危险数据 + 模型想象"突破危险数据稀缺瓶颈，实用性强。
3. **评估与改进闭环**：同一生成管线同时服务于安全评估与策略微调，工程上完整、可落地。

### 局限
1. **依赖生成质量**：危险场景的"真实性"受限于世界模型的生成能力，生成的危险延续可能偏离真实物理（如碰撞动力学、传感器噪声）。
2. **安全基准的代表性**：开环基准与闭环真实部署之间仍有 gap，文中主要用开环/闭环仿真指标衡量，未触及真实道路测试。
3. **自车恢复轨迹的多样性**：从"安全标签"反推恢复轨迹的可控性边界未充分讨论，可能在极端危险场景下失效。

### 与强化学习与智能体领域的关系
本文是"世界模型 + 自动驾驶安全"路线的代表性工作，与 Safe RL、风险敏感策略学习、数据驱动的场景生成等方向交叉。其"可控安全/不安全生成"的思路，可迁移到机器人导航、人机交互等其它安全关键决策场景，是一篇兼顾方法与系统的自动驾驶安全工作。

## 个人评价
一篇面向自动驾驶安全的扎实工作：把"安全偏差"这一真实痛点抽象为"可控安全关键生成"问题，并给出了从数据扩充到策略微调的完整闭环，近 80% 危险行为减少的结果很有说服力。局限主要在生成真实性与仿真到现实的鸿沟，但对关注自动驾驶世界模型与安全评估的读者极具参考价值。

**综合评分：8.5/10**（问题定位精准、闭环完整、结果显著，生成真实性与现实 gap 待解）
