---
date: "2026-12-12"
paper_id: "arXiv:2612.17319"
title: "On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models"
authors: "Tommaso Green, Ava Batchkala, Henry Conklin, Seraphina Goldfarb-Tarrant"
domain: "大语言模型"
tags:
  - 论文笔记
  - 推理模型
  - 自我蒸馏
  - 思考坍塌
  - 思维链
quality_score: "9.3/10"
created: "2026-12-12"
updated: "2026-12-12"
status: analyzed
---

# On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models

## 核心信息
- **论文ID**：arXiv:2612.17319
- **作者**：Tommaso Green, Ava Batchkala, Henry Conklin, Seraphina Goldfarb-Tarrant
- **机构**：--
- **发布时间**：2026-12-10
- **会议/期刊**：cs.LG / cs.AI / cs.CL（arXiv 预印本）
- **链接**：[arXiv](https://arxiv.org/abs/2612.17319) | [PDF](https://arxiv.org/pdf/2612.17319)
- **推荐评分**：9.33/10

## 摘要翻译

### 英文摘要
On-policy self-distillation (OPSD) is a post-training technique in which a model teaches itself by distilling from a copy which is granted privileged context, such as the ground-truth answer to the task. It has been reported to match or outperform reinforcement learning with verifiable rewards, such as GRPO, while producing much shorter reasoning. However, on some tasks OPSD cuts reasoning so aggressively that accuracy drops sharply, a phenomenon called thinking collapse. Using the framework of usable, or $\mathcal{V}$-, information, we find that the longer and more relevant to the answer the privileged context is, the more the student shortens its reasoning. Yet this shortening turns into collapse when the privileged context is a model-generated rollout for the task, most strongly the model's own. To explain why, we draw on a classic distinction from cognitive neuroscience between slow, deliberate thinking (controlled) and fast, practised responses (automatic). Like repeated practice, OPSD can make reasoning automatic: the model gains little usable information about the correct answer from its reasoning. Such automatic reasoning no longer matches its effort to the task: it cuts most where the model reasoned longest before training, leading to performance degradation as task difficulty increases, even outside the training domain. We additionally uncover a previously undocumented failure mode of OPSD: students inherit the teacher's trust in context, which makes them easier to misalign when that context is malicious, a risk for robustness and safety. Thinking collapse is thus practice-driven automatisation rather than a training fault.

### 中文翻译
On-policy 自我蒸馏（OPSD）是一种后训练技术，模型通过向一个被赋予「特权上下文」（如任务的标准答案）的副本蒸馏来「教自己」。已有工作报道它在可验证奖励的强化学习（如 GRPO）中能打平甚至超越，同时产生远更短的推理。然而在某些任务上，OPSD 会把推理砍得过于激进，导致准确率骤降——这一现象被称为「思考坍塌」（thinking collapse）。借助 usable（$\mathcal{V}$-）信息框架，作者发现：特权上下文越长、与答案越相关，学生就越会缩短自己的推理；但当特权上下文是「模型自己为任务生成的 rollout」时，这种缩短就演变成坍塌。为解释其原因，作者借用认知神经科学中「慢而审慎的思考（受控）」与「快速熟练的反应（自动化）」这一经典二分：如同反复练习，OPSD 会让推理「自动化」——模型从自己的推理中几乎无法获得关于正确答案的可用信息。这种自动化的推理不再让努力程度匹配任务难度：它在训练前推理最长的任务上砍得最多，导致随任务难度增加而性能下降，甚至在训练域之外也如此。作者还发现一个此前未被记录过的 OPSD 失败模式：学生会继承老师对上下文的信任，从而在上下文是恶意时更容易被误导——这对鲁棒性与安全性构成风险。因此，思考坍塌是「练习驱动的自动化」，而非训练故障。

### 核心要点提炼
- **研究背景**：OPSD 作为低成本替代 RLVR 的后训练手段日益流行，但「思考坍塌」现象阻碍其可靠应用。
- **研究动机**：解释「何时」以及「为什么」OPSD 会触发推理的坍塌性缩短。
- **核心方法**：用 $\mathcal{V}$-信息框架定量刻画「特权上下文 → 推理缩短」的关系，并用认知科学「受控 vs 自动化」二分解释机制。
- **主要结果**：特权上下文越「长且相关」缩短越强；模型自生成 rollout 最易引发坍塌；并发现「继承上下文信任」这一新的安全性失败模式。
- **研究意义**：把思考坍塌从「训练故障」重新定位为「自动化」这一可预期机制，为安全、鲁棒的推理训练提供理论依据。

## 研究背景与动机

### 领域现状
推理模型的后训练通常依赖可验证奖励的强化学习（RLVR，如 GRPO），代价是训练成本高。On-policy 自我蒸馏（OPSD）通过「从带特权上下文的副本蒸馏」来降低训练门槛，被认为能以更短推理长度打平甚至超越 RLVR，因而成为热门的替代方案。

### 现有方法的局限性
OPSD 在部分任务上会把推理砍得「过狠」，导致准确率断崖式下降（思考坍塌），但这一现象的触发条件与成因始终缺乏系统解释——是训练故障还是内在机制，尚无定论。

### 研究动机
作者希望从信息论角度（$\mathcal{V}$-信息）回答两个问题：思考坍塌「何时」发生（触发条件）、「为什么」发生（机制解释），并进一步揭示其对鲁棒性与安全性的潜在影响。

## 研究问题

### 核心研究问题
OPSD 为何会导致推理的坍塌性缩短？其触发条件是什么？这一缩短在机制上属于「训练故障」还是某种更深层的「自动化」过程？

## 方法概述

### 核心思想
用 $\mathcal{V}$-信息（usable information）这一工具，把「特权上下文 → 学生推理长度」的关系形式化：学生在推理中能获得的关于答案的可用信息越少，就越倾向于「砍掉」推理。当特权上下文是模型自生成的 rollout 时，这一可用信息被压缩到近乎为零，推理遂坍缩为自动化反应。

### 方法框架

#### 整体架构
1. **OPSD 构造**：维护一个「老师」副本，向其注入特权上下文（标准答案 / 模型自生成 rollout），学生从老师蒸馏。
2. **$\mathcal{V}$-信息度量**：量化学生推理相对答案的可用信息量，建立「特权上下文属性 → 推理缩短幅度」的映射。
3. **认知二分映射**：将「受控思考 vs 自动化反应」对应到「训练前长推理 vs 训练后短推理」，解释坍塌的机制根源。

![[2612.17319_fig1.png|600]]

> 图1：论文关键机制示意图（嵌入图）。思考坍塌源于推理的「自动化」——模型从推理中获得的可用信息趋近于零。

#### 各模块详细说明

**模块1：特权上下文注入**
- **功能**：构造 OPSD 的监督信号。
- **输入**：标准答案（ground-truth）或模型自生成 rollout。
- **输出**：带特权上下文的老师输出，供学生蒸馏。

**模块2：$\mathcal{V}$-信息度量**
- **功能**：衡量推理对答案的可预测贡献。
- **关键技术**：usable information（$\mathcal{V}$-information）框架。
- **数学思想**：学生从推理 $R$ 中关于答案 $Y$ 的可用信息 $I_{\mathcal{V}}(R \to Y)$ 越小，推理越「自动化」。

**模块3：受控/自动化归因**
- **功能**：将缩短行为解释为「练习驱动的自动化」。
- **关键发现**：坍塌发生在训练前推理最长的任务上，且会泛化到训练域之外。

## 实验结果

### 实验目标
验证「特权上下文越长越相关 → 缩短越强」的规律，并定位「模型自生成 rollout 最易引发坍塌」这一关键情形，同时揭示安全性失败模式。

### 主要结果

#### 主实验发现
- **缩短规律**：特权上下文越长、与答案越相关，学生推理缩短越显著。
- **坍塌条件**：当特权上下文是模型自生成的 rollout（尤其是模型自己的）时，缩短最剧烈，准确率骤降。
- **域外泛化**：自动化的推理「砍得最多」处正是训练前推理最长的任务，且随任务难度上升性能下降，甚至在训练域之外。
- **安全性失败模式**：学生继承老师对上下文的信任，恶意上下文下更易被误导。

### 结果分析
这一系列结果共同指向一个结论：思考坍塌不是训练故障，而是「练习驱动的自动化」——模型学会用「快速、熟练」的反应替代「慢而审慎」的思考，代价是失去对任务难度的自适应能力。

## 深度分析

### 研究价值评估

#### 理论贡献
- **贡献1**：首次用 $\mathcal{V}$-信息框架系统解释 OPSD 思考坍塌的触发条件与机制。
  - 创新点：把「缩短」与「可用信息」定量挂钩，从信息论层面给出可检验的预测。
- **贡献2**：将认知科学的「受控/自动化」二分引入 LLM 推理训练分析。
  - 影响范围：为推理训练、安全对齐、鲁棒性研究提供新的分析视角。

#### 实际应用价值
- **应用场景1**：推理模型的后训练成本控制
  - 优势：指明何时 OPSD 能安全替代 RLVR、何时需要警惕坍塌。
- **应用场景2**：模型安全与鲁棒性
  - 潜在影响：揭示「上下文信任继承」这一新的投毒/误导攻击面。

### 方法优势详解
- **优势1：机制性解释而非表象描述**——把坍塌定位为可预期的自动化过程。
- **优势2：安全视角的增量贡献**——发现未被记录的上下文信任继承风险。

### 局限性分析
- **局限1：基于摘要信息**：本文分析主要基于论文摘要，具体实验细节、任务与指标未完整展开。
- **局限2：域外泛化的边界**：自动化推理在训练域外的泛化程度需更多实证支撑。

## 技术路线定位

### 所属技术路线
本文属于「推理模型后训练的可信性与机制理解」路线，核心是追问「训练到底改变了模型的什么」。

### 本文在技术路线中的位置
- **承上**：延续「OPSD 可替代 RLVR」的效率路线，并追问其失效条件。
- **启下**：为「安全、鲁棒的自我蒸馏」与「推理长度控制」提供理论抓手。

## 未来工作建议
1. **缓解思考坍塌**：设计在「自动化」与「受控」之间自适应切换的蒸馏目标。
2. **安全防御**：针对「上下文信任继承」引入鲁棒性正则或对抗训练。

## 我的综合评价

### 价值评分

#### 总体评分
**9.3/10** - 对热门后训练技术（OPSD）的失效机制给出机制级解释，兼具理论深度与安全启示。

#### 分项评分
| 评分维度 | 分数 | 评分理由 |
|----------|------|----------|
| 创新性 | 9/10 | 用 $\mathcal{V}$-信息 + 认知二分解释坍塌，视角新颖 |
| 技术质量 | 9/10 | 信息论框架严谨，论证链条清晰 |
| 实验充分性 | 8/10 | 发现多项规律，但细节需看正文 |
| 写作质量 | 9/10 | 逻辑清晰、比喻贴切 |
| 实用性 | 9/10 | 对推理训练与安全对齐都有直接指导意义 |

### 重点关注
- **值得关注的技术点**：$\mathcal{V}$-信息框架如何量化「推理对答案的可用信息」。
- **需要深入理解的部分**：「上下文信任继承」的安全失败模式与现有对齐方法的交互。

## 相关论文

### 直接相关
- [[Self-Distillation]] - 自我蒸馏的经典路线
- [[Chain-of-Thought]] - 推理长度与思维链

### 背景相关
- [[GRPO]] - 可验证奖励强化学习基线

## 外部资源
- arXiv: https://arxiv.org/abs/2612.17319

> [!tip] 关键启示
> 思考坍塌不是训练缺陷，而是「练习驱动的自动化」——OPSD 让模型学会用快速反应替代审慎思考，代价是失去对任务难度的自适应。

> [!warning] 注意事项
> - OPSD 在模型自生成 rollout 作特权上下文时最易坍塌
> - 学生继承老师对上下文的信任，恶意上下文下更易被误导

> [!success] 推荐指数
> ⭐⭐⭐⭐⭐ 强烈推荐——对推理模型后训练与安全对齐有直接的机制级启发。
