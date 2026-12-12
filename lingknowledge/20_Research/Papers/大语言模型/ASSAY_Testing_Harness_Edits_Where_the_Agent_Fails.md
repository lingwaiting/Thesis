---
date: "2026-12-12"
paper_id: "arXiv:2612.17171"
title: "ASSAY: Testing Harness Edits Where the Agent Fails"
authors: "Yang Meng, Jiachun Li, Qizheng Zhang, Zhenya Liu, Zhuokai Zhao, Yuxin Chen"
domain: "大语言模型"
tags:
  - 论文笔记
  - LLM智能体
  - harness演化
  - 自动化测试
  - 反事实推理
quality_score: "9.2/10"
created: "2026-12-12"
updated: "2026-12-12"
status: analyzed
---

# ASSAY: Testing Harness Edits Where the Agent Fails

## 核心信息
- **论文ID**：arXiv:2612.17171
- **作者**：Yang Meng, Jiachun Li, Qizheng Zhang, Zhenya Liu, Zhuokai Zhao, Yuxin Chen
- **机构**：--
- **发布时间**：2026-12-10
- **会议/期刊**：cs.LG / cs.AI / cs.CL（arXiv 预印本）
- **链接**：[arXiv](https://arxiv.org/abs/2612.17171) | [PDF](https://arxiv.org/pdf/2612.17171)
- **推荐评分**：9.17/10

## 摘要翻译

### 英文摘要
Automatic harness evolution improves LLM agents by editing the prompts, tools, memory, and control logic around a frozen model. Each round uses failed trajectories to guide edits and tests whether those edits help, but trajectory outcomes serve neither step well. An outcome does not say where the run went wrong, since it arrives only at the end of the episode; nor does a pass say the edit helped, since a rerun may succeed with the original harness or along a path where the edit never activates. We introduce ASSAY, which treats each candidate edit as a hypothesis about what would happen if the harness intervened at a particular execution state. ASSAY organizes trajectories into a prefix tree to identify states where successful and failed runs diverge. It then branches from the same state and conducts paired counterfactual runs with and without the edit. Finally, a sequential test repeats these paired runs on held-out states unseen during proposal generation and keeps the edit only if it still helps. Across WebShop, ScienceWorld, AppWorld, and GAIA2 with Qwen3.8-27B and DeepSeek V4.1-Flash, ASSAY achieves the highest test score among the evolution methods in all eight settings we evaluate, on average 5.6 points above the strongest baseline under the same rollout budget.

### 中文翻译
自动 harness 演化通过编辑冻结模型周围的 prompt、工具、记忆与控制逻辑来改进 LLM 智能体。每轮用失败轨迹来指导编辑并测试这些编辑是否有帮助，但轨迹的「结局」对这两步都不理想：结局（outcome）只在回合结束时出现，无法说明运行在哪里出错；而一次通过也不能证明编辑有效，因为重新运行可能用原 harness 就成功，或走一条编辑从未被激活的路径。作者提出 ASSAY，它把每个候选编辑视为一个「在特定执行状态下干预会发生什么」的假设。ASSAY 把轨迹组织成一棵前缀树，以识别成功与失败运行出现分叉的状态；然后从同一状态分支，进行「带编辑 / 不带编辑」的成对反事实运行；最后用顺序检验在提案生成阶段未见过的留出状态上重复这些成对运行，只有编辑仍然有效时才保留。在 WebShop、ScienceWorld、AppWorld 与 GAIA2 上，使用 Qwen3.8-27B 与 DeepSeek V4.1-Flash，ASSAY 在评估的全部八种设置中取得演化方法中的最高测试分数，在相同 rollout 预算下平均比最强基线高 5.6 分。

### 核心要点提炼
- **研究背景**：harness 演化用失败轨迹指导编辑，但「结局」信号粗糙、不可定位。
- **研究动机**：结局无法定位失败位置，也无法可靠验证编辑是否真正有效。
- **核心方法**：前缀树分叉定位 + 成对反事实运行 + 顺序检验留出验证。
- **主要结果**：八个设置全部最高分，平均超最强基线 5.6 分（同 rollout 预算）。
- **研究意义**：把 harness 演化的「测试」从黑盒结局升级为可定位、可归因的因果检验。

## 研究背景与动机

### 领域现状
harness 演化（编辑 prompt/工具/记忆/控制逻辑而不动模型权重）已成为改进 LLM 智能体的高效手段，其循环依赖失败轨迹。

### 现有方法的局限性
轨迹「结局」信号有两个根本缺陷：①无法定位失败发生在哪一步；②一次「通过」无法证明编辑有效（可能原 harness 本就能过，或编辑从未被激活）。

### 研究动机
把「测试编辑是否有效」从一个粗糙的相关性判断升级为可定位、可归因的因果检验。

## 研究问题

### 核心研究问题
如何可靠地判定一个 harness 编辑「是否真的在智能体失败的执行状态下起了作用」？

## 方法概述

### 核心思想
把编辑当作一个因果假设：「若在该状态干预，会发生什么？」用「成对反事实」来隔离编辑的真实贡献，并在留出状态上做统计检验，避免对训练状态的过拟合。

### 方法框架

#### 整体架构
1. **前缀树组织轨迹**：把轨迹压缩为前缀树，找到成功/失败分叉的执行状态。
2. **成对反事实运行**：从同一分叉状态分支，分别「带编辑 / 不带编辑」运行。
3. **顺序检验**：在提案阶段未见过的留出状态上重复成对运行，仅保留仍有效的编辑。

![[2612.17171_fig1.png|600]]

> 图1：ASSAY 方法流程（嵌入图）。核心是从分叉状态做成对反事实运行 + 留出顺序检验。

#### 各模块详细说明

**模块1：前缀树分叉定位**
- **功能**：识别成功与失败运行出现分歧的精确执行状态。
- **输出**：用于反事实分支的「分歧状态」。

**模块2：成对反事实运行**
- **功能**：在同一状态分别运行「带编辑」与「不带编辑」，隔离编辑的因果贡献。
- **关键点**：消除了「重跑本就能成功」的伪阳性。

**模块3：留出顺序检验**
- **功能**：在未参与提案生成的状态上做统计检验，仅保留仍有效的编辑。
- **关键点**：避免对提案阶段状态的过拟合。

## 实验结果

### 实验目标
在多个基准上验证 ASSAY 相比其他 harness 演化方法的优势。

### 主要结果

#### 主实验结果
- 在 WebShop、ScienceWorld、AppWorld、GAIA2 四个基准上，用 Qwen3.8-27B 与 DeepSeek V4.1-Flash，ASSAY 在全部八种设置中取得演化方法的最高测试分数。
- 相同 rollout 预算下，平均比最强基线高 **5.6 分**。

#### 结果分析
「分叉定位 + 反事实 + 留出检验」三件套显著提高了编辑筛选的可靠性，让有限的 rollout 预算花在真正有效的编辑上。

## 深度分析

### 研究价值评估

#### 理论贡献
- **贡献1**：把 harness 演化的测试问题重构为因果归因问题。
  - 创新点：用前缀树分叉状态 + 成对反事实隔离编辑的真实贡献。

#### 实际应用价值
- **应用场景1**：智能体 harness 自动化调优
  - 优势：在固定预算下更可靠地筛选有效编辑。
- **应用场景2**：通用「编辑 → 验证」类 agentic 流程
  - 潜在影响：反事实检验思路可迁移到 prompt 优化、工具选择等。

### 方法优势详解
- **优势1：可定位**——前缀树定位到具体执行状态，而非整条轨迹。
- **优势2：可归因**——成对反事实排除伪阳性。
- **优势3：可泛化**——留出检验防止过拟合。

### 局限性分析
- **局限1：反事实成本**：成对运行带来额外 rollout 开销，需在预算内权衡。
- **局限2：基于摘要信息**：具体分叉定位实现与顺序检验细节需看正文。

## 技术路线定位

### 所属技术路线
本文属于「LLM 智能体的自动 harness/系统级优化」路线。

### 本文在技术路线中的位置
- **承上**：继承 harness evolution 的「失败轨迹驱动编辑」范式。
- **启下**：为编辑筛选引入因果可归因的测试标准，推动更可靠的自动调优。

## 未来工作建议
1. **降低反事实成本**：用更省的分支策略（如共享前缀复用）压缩额外 rollout。
2. **扩展到非轨迹任务**：把分叉定位与反事实检验推广到更一般的 agentic 工作流。

## 我的综合评价

### 价值评分

#### 总体评分
**9.2/10** - 精准击中 harness 演化的「验证不可靠」痛点，方法严谨、实验跨基准且一致领先。

#### 分项评分
| 评分维度 | 分数 | 评分理由 |
|----------|------|----------|
| 创新性 | 9/10 | 把编辑测试重构为因果归因，视角清晰 |
| 技术质量 | 9/10 | 前缀树 + 反事实 + 留出检验，链条严谨 |
| 实验充分性 | 9/10 | 四基准 × 两模型 = 八设置，一致领先 |
| 写作质量 | 9/10 | 动机剖析到位 |
| 实用性 | 9/10 | 对 agentic 自动调优有直接价值 |

### 重点关注
- **值得关注的技术点**：前缀树如何定位「成功/失败分叉状态」。
- **需要深入理解的部分**：顺序检验在留出状态上的统计判定。

## 相关论文

### 直接相关
- [[Harness-Evolution]] - LLM 智能体 harness 演化
- [[LLM-Agent]] - 智能体框架

### 背景相关
- [[Reflexion]] - 失败轨迹驱动的自反思

## 外部资源
- arXiv: https://arxiv.org/abs/2612.17171

> [!tip] 关键启示
> 「一次通过」不等于「编辑有效」——用成对反事实在失败的分叉状态上隔离编辑的真实贡献，才能可靠地筛选 harness 编辑。

> [!warning] 注意事项
> - 成对反事实会带来额外 rollout 开销
> - 具体统计检验细节需结合正文

> [!success] 推荐指数
> ⭐⭐⭐⭐⭐ 强烈推荐——对做智能体自动调优 / harness 演化者是一篇方法论标杆。
