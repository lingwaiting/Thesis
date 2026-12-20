---
date: "2026-12-20"
paper_id: "arXiv:2612.29191"
title: "DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network"
authors: "Jai Bardhan, Elizaveta Isianova, Josef Sivic, Vladimir Petrik"
domain: "强化学习与智能体"
tags:
  - 论文笔记
  - 世界模型
  - 视频扩散
  - 机器人
  - 特征空间规划
  - 视觉
quality_score: "7.5/10"
related_papers: []
created: "2026-12-20"
updated: "2026-12-20"
status: analyzed
---

# DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network

## 核心信息
- **论文ID**：arXiv:2612.29191
- **作者**：Jai Bardhan, Elizaveta Isianova, Josef Sivic, Vladimir Petrik
- **机构**：捷克技术大学 CIIRC（Czech Institute of Informatics, Robotics and Cybernetics, Czech Technical University in Prague）
- **发布时间**：2026-12-17
- **会议/期刊**：arXiv 预印本（cs.RO / cs.CV / cs.LG）
- **链接**：[arXiv](https://arxiv.org/abs/2612.29191) | [PDF](https://arxiv.org/pdf/2612.29191)
- **引用**：--

## 摘要翻译

### 英文摘要
Feature-space world models predict image features that a planner can compare with a goal image, but they do not generate video. Video diffusion world models generate video, but need tens of denoising steps per prediction, too many for a planner that compares thousands of candidates. We show that one network can be both a feature-space world model, for planning, and a video world model, for generation. First, we introduce DualWM, a video diffusion world model that also predicts the features of a vision foundation model (DINOv2) in its first denoising step, from the past frames and the candidate actions alone. These features capture the content and layout of the scene rather than its exact appearance, so a planner can compare the prediction directly with the goal image after a single denoising step, without generating the video. Second, we show that DualWM plans more accurately than three feature-space world models. On held-out DROID episodes, it reduces the error of the planned motion from 4.3 cm for the best of them to 2.6 cm, and it reaches the goal more often in closed loop, both in simulation and on a real robot. Third, we show that the network also generates better video than the same model trained for video alone, most clearly on the wrist camera, by feeding the predicted features back during generation.

### 中文翻译
特征空间世界模型预测图像特征，规划器可以拿这些特征与目标图像比对，但它们**不生成视频**。视频扩散世界模型能生成视频，但每次预测需要几十步去噪，对一个要比较成千上万个候选的规划器来说太慢。本文证明：**一个网络可以同时充当"用于规划的特征空间世界模型"和"用于生成的视频世界模型"**。首先，作者提出 **DualWM**，一个视频扩散世界模型，它在**第一步去噪**中就额外预测视觉基础模型（DINOv2）的特征——只用过去帧和候选动作。这些特征刻画的是场景的**内容与布局**而非精确外观，因此规划器只需一步去噪即可将预测直接与目标图像比对，无需生成视频。其次，实验表明 DualWM 的规划比三个特征空间世界模型都更准：在留出的 DROID 片段上，它把规划动作的误差从其中最优模型的 4.3 cm 降到 2.6 cm，并在仿真与真实机器人的闭环中更频繁地到达目标。第三，通过把预测的特征在生成阶段回喂，DualWM 还能生成比"仅训练做视频生成"的模型更好的视频，在手部（wrist）相机上尤为明显。

### 核心要点提炼
- **研究背景**：特征空间世界模型适合规划但不生成视频；视频扩散世界模型生成视频但去噪步骤过多、不适合规划。
- **研究动机**：把两类世界模型的优势统一到一个网络里——既能单步特征规划，又能高质量视频生成。
- **核心方法**：DualWM 在视频扩散第一步去噪中预测 DINOv2 特征，特征刻画内容布局，供规划器单步比对，并在生成阶段回喂特征。
- **主要结果**：规划误差 4.3cm→2.6cm，闭环更常到达目标；视频生成也优于仅视频训练的模型。

## 研究背景与动机

### 领域现状
机器人世界模型主要分两派：①**特征空间世界模型**——预测未来图像特征，规划器可与目标图像特征比对，计算高效、单步即可，但不生成视频、缺乏可视化与生成能力；②**视频扩散世界模型**——生成未来视频帧，直观、可用于可视化与策略评估，但每次预测需几十步去噪，规划器要评估成千上万个候选时计算开销不可承受。

### 现有方法的局限性
1. **能力割裂**：特征空间模型与视频扩散模型各占一头，规划与生成能力难以兼得。
2. **规划效率瓶颈**：视频扩散的几十步去噪对候选级规划（thousands of candidates）而言过慢。
3. **特征空间模型缺乏生成能力**：无法生成视频，限制了其在可视化、人类可理解性、下游生成式评估等方面的应用。

### 研究动机
能否让**一个网络**既能在单步去噪内给出可供规划的特征，又能按需生成高质量视频？这样既保留特征规划的极致效率，又补上视频生成能力，实现"单步规划 + 多步生成"的统一。

## 研究问题

核心研究问题：**能否让一个视频扩散世界模型在第一步去噪中就预测出可用于规划的视觉特征（DINOv2），从而同时实现高效的特征空间规划与高质量的视频生成？**

## 方法概述

### 核心思想
DualWM 的洞见是：扩散模型的第一步去噪已经蕴含了对场景"内容与布局"的粗粒度估计。因此在标准视频扩散世界模型上，加一个**第一步去噪就输出 DINOv2 特征**的预测头——只用过去帧与候选动作，无需生成完整视频。规划器拿这个特征直接与目标图像特征比对（单步、极快），完成候选排序；需要视频时，再用同一网络的后续去噪步骤生成视频，并把预测的特征回喂以提升生成质量。

### 方法框架

#### 整体架构

![[2612.29191_fig1.png|600]]

> 图 1：DualWM 概览——同一视频扩散网络在第一步去噪中预测 DINOv2 特征用于规划，并可继续去噪生成视频。

![[2612.29191_fig2.png|600]]

> 图 2：DualWM 的模型结构——特征预测头与视频去噪主干的耦合方式。

#### 关键步骤
1. **特征预测头**：在视频扩散世界模型的第一步去噪输出 DINOv2 特征，输入仅为过去帧与候选动作。
2. **特征空间规划**：规划器将预测特征与目标图像特征比对（余弦相似等），单步即可评估成千上万个候选动作。
3. **视频生成**：同一网络继续去噪生成未来视频帧；需要可视化或生成式评估时启用。
4. **特征回喂**：生成阶段把第一步预测的特征回喂给后续去噪，提升生成视频质量（尤其手部相机）。

## 关键创新
1. **单网络双能力**：首次让一个视频扩散世界模型同时具备"单步特征规划"与"多步视频生成"两种能力，打破了特征空间模型与视频扩散模型的割裂。
2. **第一步去噪即出特征**：在扩散第一步就预测 DINOv2 特征，用内容布局而非精确外观做规划，兼顾速度与判别力。
3. **特征回喂提升生成**：把规划用的特征回馈到生成流程，让生成视频质量反超"仅视频训练"的模型，形成规划与生成的协同。

## 实验结果

![[2612.29191_fig3.png|600]]

> 图 3：DualWM 与三个特征空间世界模型的规划误差对比（DROID 留出集）。

![[2612.29191_fig9.png|600]]

> 图 4：闭环到达目标率与视频生成质量对比（论文实验图）。

- **规划精度**：在留出的 DROID 片段上，规划动作误差从最优特征空间模型的 4.3 cm 降至 **2.6 cm**。
- **闭环成功**：仿真与真实机器人上均更频繁地到达目标。
- **视频生成**：DualWM 生成的视频优于"仅训练做视频"的同一模型，手部相机上提升最明显。
- **效率**：规划只需一步去噪，无需生成视频，适合候选级规划。

## 深度分析

### 优点
1. **统一与高效**：把规划与生成收敛到一个网络，规划只需一步去噪，兼具特征空间模型的速度与视频扩散模型的生成能力。
2. **特征选择巧妙**：用 DINOv2 的"内容布局"特征而非精确外观，天然适合与目标图像比对，判别力强。
3. **规划与生成协同**：特征回喂让生成质量反超单一用途模型，说明两个任务不是简单拼凑而是相互增益。

### 局限
1. **依赖 DINOv2 特征的质量**：规划效果受视觉基础模型特征表达能力制约，对未见外观/光照的鲁棒性有待验证。
2. **任务偏"到达型"**：实验聚焦于与目标图像比对驱动的到达任务，对更复杂的灵巧操作、长程多步规划是否同样有效尚不明确。
3. **视频生成评估主观性**：生成质量提升虽在指标与手部相机上明显，但"更好"的判定仍部分依赖视觉判断。

### 与强化学习与智能体领域的关系
本文属于"基于模型机器人学习（world model）"这一路线，与特征空间世界模型、视频扩散世界模型两大类工作都直接相关。它的贡献在于用"第一步去噪出特征 + 特征回喂生成"把两条此前独立的路线统一起来，为"高效规划 + 可生成"的世界模型提供了新范式，与纯视频生成（如 Sora 式世界模型）、纯特征规划方法形成互补。

## 个人评价
一篇思路精巧的世界模型统一工作：用"扩散第一步去噪即预测 DINOv2 特征"这一洞见，优雅地解决了特征规划与视频生成之间的速度/能力矛盾，实验（4.3cm→2.6cm、闭环更成功）也有说服力。虽然任务偏到达型、依赖 DINOv2 特征，但为"既能想得快、又能看得清"的机器人世界模型打开了新方向。

**综合评分：7.5/10**（洞见精巧、统一高效、实验有说服力，但任务类型与特征依赖限制其普适性）
