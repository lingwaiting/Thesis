---
date: "2026-12-24"
paper_id: "arXiv:2612.37619"
title: "RAP: Resolution-Aware World-Model Planning via Error-Guided Early Stopping"
authors: "Bo Yan, Qianhong Zhao, Peng Wang, Chen Chen, Huiyuan Chen, Song Wang"
domain: "强化学习与智能体"
tags:
  - 论文笔记
  - 强化学习与智能体
  - 世界模型
  - 规划
  - 模型预测控制
  - 机器人
quality_score: "8/10"
related_papers: []
created: "2026-12-24"
updated: "2026-12-24"
status: analyzed
---

# RAP: Resolution-Aware World-Model Planning via Error-Guided Early Stopping

## 核心信息
- **论文ID**：arXiv:2612.37619
- **作者**：Bo Yan, Qianhong Zhao, Peng Wang, Chen Chen, Huiyuan Chen, Song Wang
- **机构**：University of Central Florida（中佛罗里达大学）+ University of Virginia（弗吉尼亚大学）+ Amazon（亚马逊）
- **发布时间**：2026-12-22
- **会议/期刊**：arXiv 预印本（cs.RO / cs.AI / cs.CV / cs.LG）
- **链接**：[arXiv](https://arxiv.org/abs/2612.37619) | [PDF](https://arxiv.org/pdf/2612.37619)
- **引用**：--

## 摘要翻译

### 英文摘要
World-model planners choose a robot's actions by refining candidate action sequences over a fixed number of search rounds, and each round evaluates every candidate with the world model. However, additional rounds can keep lowering the predicted goal cost while the executed plan gets worse. Choosing the number of rounds for a new task is difficult, because tuning it requires success labels or scene resets, and stopping rules that monitor the predicted cost keep searching as long as that cost falls. Through theoretical analysis and controlled error injections, we show that prediction errors that persist across rounds repeatedly favor plans whose cost is underestimated, turning small predicted improvements into execution losses. Building on this analysis, we introduce Resolution-Aware Planning (RAP), which stops search once a round's predicted gain falls below an estimated cost resolution, the predicted-gain level at which the expected improvement in actual goal cost becomes zero. RAP estimates this resolution by scaling the typical cost prediction error of executed plans with a coefficient calibrated on other image-encoder families, and therefore requires no target-task success labels or scene resets. A complementary progress check limits the search when execution realizes little of the predicted progress. Experiments span four world models and two planners on manipulation tasks and recorded real-world navigation queries.

### 中文翻译
世界模型规划器（world-model planner）通过在固定数量的搜索轮次中精化候选动作序列来选择机器人的动作，每一轮用世界模型评估每个候选。然而，额外轮次可能持续降低预测目标成本，而实际执行出的计划却越来越差。为新任务选择轮数是困难的——调参需要成功标签或场景重置，而监控预测成本的停止规则只要成本仍在下降就会继续搜索。通过理论分析与受控误差注入，我们证明：跨轮持续存在的预测误差会反复偏袒成本被低估的计划，把微小的预测改进转化为执行损失。基于这一分析，我们提出 **Resolution-Aware Planning（RAP）**：当一轮的预测增益低于估计的"成本分辨率"（即实际目标成本期望改进降为零时的预测增益水平）时，停止搜索。RAP 通过用"在其他图像编码器族上校准的系数"缩放已执行计划的典型成本预测误差来估计该分辨率，因此**不需要目标任务的成功标签或场景重置**。一个互补的进度检查会在搜索实现很少预测进度时限制搜索。实验覆盖四个世界模型、两个规划器，在操作任务与真实世界导航查询上进行。

### 核心要点提炼
- **研究背景**：世界模型规划是机器人学的主流范式，但"搜索轮数"这一超参极难设定——太少欠搜索、太多则过搜索反而变差。
- **研究动机**：现有停止规则要么依赖成功标签/场景重置（不可扩展），要么只看预测成本单调下降（会一直搜下去）。
- **核心方法**：RAP 把"何时停"转化为"预测增益是否跌破成本分辨率"这一可估计的阈值，且无需目标任务标签。
- **主要结果**：12 个闭环预算测试中平均每次决策少用 29% 世界模型评估、成功率与默认相当；Meta-World Reach 上成功率 +15.5pp、仅用 43% 的默认评估量。

## 研究背景与动机

### 领域现状
世界模型规划器（如 LeWM、TD-MPC 类方法）通过迭代精化候选动作序列来决策：每一轮搜索都用学到的世界模型评估所有候选，再按预测成本择优。这类方法在操作与导航任务上表现优异，但有一个隐含的超参——**搜索轮数**——直接决定"想多久"。

### 现有方法的局限性
1. **轮数难调**：为新任务设定轮数需要成功标签或场景重置，实际部署中不可行。
2. **预测成本停止规则失效**：监控"预测成本是否还在下降"的规则会一直搜下去，因为预测成本往往单调下降，即便真实执行已经变差。
3. **过搜索的隐性危害**：额外轮次可能持续压低预测成本，却让实际执行的计划更糟（图 2 的两个任务即为证据）。

### 研究动机
核心研究问题：**能否在不依赖目标任务成功标签、也不依赖场景重置的前提下，自动判断"何时该停止搜索"？** 答案是能，关键是要理解"预测改进何时不再对应真实改进"。

## 研究问题

如何为一个世界模型规划器自动设定搜索轮数，使得：(1) 无需目标任务的任何成功标签；(2) 无需场景重置；(3) 在"少搜索"与"过搜索"之间取得最优权衡？

## 方法概述

### 核心思想
RAP 的洞察在于：预测误差会跨轮持续存在，并反复偏袒"成本被低估"的计划（图 9、图 10）。因此存在一个**成本分辨率**（cost resolution）——当一轮预测增益低于该阈值时，实际目标成本的期望改进已降为零，再搜下去只会把预测噪声转化为执行损失。RAP 一旦检测到预测增益跌破该分辨率就停止。

![[2612.37619_fig1.png|600]]

> 图1：现有世界模型规划器的典型搜索流程示意，以及 RAP 引入的"分辨率感知早停"定位。

### 方法框架

#### 误差引导的早停判据
RAP 的核心是一个停止条件：每轮搜索后计算该轮的**预测增益**（predicted gain），即预测目标成本的下降幅度；当增益低于估计的**成本分辨率** $\varepsilon^*$ 时停止。$\varepsilon^*$ 定义为"实际目标成本期望改进恰好降为零"时的预测增益水平。

#### 分辨率估计（无需目标任务标签）
分辨率通过**缩放已执行计划的典型成本预测误差**来估计：用在一个图像编码器族上校准的系数 $\alpha$ 乘以典型成本预测误差，得到 $\varepsilon^*$。由于系数跨图像编码器族可迁移，RAP 无需在目标任务上采集任何成功标签或做场景重置即可部署。

![[2612.37619_fig4.png|600]]

> 图4：RAP 只用机器人实际执行的计划来设定世界模型规划器的轮数。(a) 规划器搜索流程；(b) RAP 的早停判据与分辨率估计。

#### 互补的进度检查
为避免"预测增益在下降但执行几乎没实现任何预测进度"的情况，RAP 增加一个互补的进度检查：当执行实现的预测进度过少时，也限制搜索。二者共同保证搜索在"无用"与"有害"两个方向上都及时收手。

## 实验

### 实验设置
- **世界模型 × 规划器**：跨四个世界模型、两个规划器。
- **任务**：操作任务（含 Meta-World Reach）+ 真实世界导航查询记录。
- **评估**：12 个闭环预算测试（closed-loop budget tests），度量每次决策的世界模型评估次数与成功率。

### 主要结果
- **效率**：12 个闭环预算测试中，RAP 平均每次决策比默认设置**少用 29% 的世界模型评估**，成功率与默认相当。
- **质量提升**：在 Meta-World Reach 上，RAP 提升成功率 **15.5 个百分点**，同时仅使用默认方法 **43%** 的模型评估量。
- **误差机理验证**：受控误差注入证实，跨轮持续预测误差反复偏袒被低估的计划（图 9、图 10），是"越搜越差"的根因。

![[2612.37619_fig5.png|600]]

> 图5：超过峰值后，更多规划轮次反而降低闭环性能——这是 RAP 需要早停的实证依据。

### 实验严谨性
- 理论分析（预测误差如何被低估计划放大）+ 受控误差注入双重验证因果机理。
- 12 个闭环预算测试覆盖多世界模型、多规划器，避免单一实现偏差。

## 深度分析

### 研究价值
1. **把"搜索轮数"从人工超参变成可自动估计的停止判据**：无需目标任务标签，是这一范式的可部署性关键一步。
2. **给出了清晰的机理解释**：不是"搜索有害"，而是"持续预测误差让搜索偏袒低估计划"，为后续世界模型标定研究提供靶点。
3. **效率与性能兼得**：少用 29% 评估却成功率持平，Meta-World Reach 上还大幅提升，说明早停本身就是一种正则。

### 局限性
- 分辨率估计依赖"系数跨图像编码器族可迁移"这一假设，在全新观测模态（如触觉、音频）下的迁移性未验证。
- 评估集中在操作与导航任务，尚未覆盖更长期的推理型规划（如任务与运动规划 TAMP）。

### 未来工作
- 把 RAP 扩展到语言条件下的世界模型规划（VLA/具身基础模型）。
- 研究分辨率系数的在线自校准，进一步摆脱离线校准依赖。

## 相关论文对比
| 方法 | 停止策略 | 是否需要目标任务标签 |
|---|---|---|
| 固定轮数（默认） | 固定 N 轮 | 需人工调参 |
| 预测成本监控 | 成本不再下降即停 | 否（但会一直搜） |
| 成功率标签调参 | 按成功标签选轮数 | 是 |
| **RAP** | **预测增益 < 成本分辨率即停** | **否** |

## 结论
RAP 将世界模型规划中"搜索多久"这一棘手的超参问题，转化为一个可估计的**成本分辨率**早停判据，无需任何目标任务标签或场景重置。在 12 个闭环预算测试中，它以少 29% 的评估量达到与默认相当的成功率，并在 Meta-World Reach 上以 43% 的评估量实现 +15.5pp 的成功率提升，为可部署的世界模型规划提供了"误差引导早停"的新范式。
