---
date: "2026-12-23"
paper_id: "arXiv:2612.35406"
title: "Judging the Thinking Pattern Enables Self-Distillation on Hard Reasoning Tasks"
authors: "Jingwu Tang, Xingzhi Guo, Chen Henry Wu, Zhiwei Steven Wu, Fei Fang, Joo-Kyung Kim"
domain: "大语言模型"
tags:
  - 论文笔记
  - 大语言模型
  - 自蒸馏
  - 强化学习
  - 数学推理
  - 推理
  - 后训练
quality_score: "8.5/10"
related_papers: []
created: "2026-12-23"
updated: "2026-12-23"
status: analyzed
---

# Judging the Thinking Pattern Enables Self-Distillation on Hard Reasoning Tasks

## 核心信息
- **论文ID**：arXiv:2612.35406
- **作者**：Jingwu Tang, Xingzhi Guo, Chen Henry Wu, Zhiwei Steven Wu, Fei Fang, Joo-Kyung Kim
- **机构**：Carnegie Mellon University（卡内基梅隆大学）+ Amazon（亚马逊）
- **发布时间**：2026-12-21
- **会议/期刊**：arXiv 预印本（cs.LG / cs.AI / cs.CL）
- **链接**：[arXiv](https://arxiv.org/abs/2612.35406) | [PDF](https://arxiv.org/pdf/2612.35406)
- **引用**：--

## 摘要翻译

### 英文摘要
Self-distillation has emerged as a strong alternative to reinforcement learning with verifiable rewards (RLVR). A self-teacher with privileged information (e.g., a reference solution) provides dense token-level supervision on hard problems where RLVR rarely receives positive reward. In practice, however, on-policy self-distillation (on-policy SD) often fails on long chain-of-thought tasks such as mathematical reasoning. Privileged information induces a distribution gap -- the teacher reasons very differently than the student, causing the student's reasoning to collapse. Prior methods constrain the teacher with token-level similarity rewards, which are easily reward-hacked and fail to semantically preserve thinking patterns of the student. To address this challenge, we introduce Jupiter, where we use the frozen base model as a judge to reward traces that reason faithfully and match the student's own thinking pattern. Jupiter teachers produce traces that reliably improve the student's reasoning performance without reasoning collapse. On hard reasoning problems where RLVR receives little reward signal (e.g., problems the model cannot get correct in 64 attempts), students trained from Jupiter surpass GRPO, whereas on-policy SD and existing pedagogical-teacher methods cause reasoning collapse. Notably, we find that once the self-teacher is trained in the right way, on-policy SD is not required to learn from this teacher -- supervised fine-tuning (SFT) on teacher traces becomes a strong default. Furthermore, on-policy distillation from the SFT student back into the original model mitigates the slight distribution shift SFT introduces and can outperform SFT alone on out-of-distribution benchmarks.

### 中文翻译
自蒸馏已成为可验证奖励强化学习（RLVR）的有力替代。一个拥有特权信息（如参考解答）的"自教师"能在 RLVR 几乎得不到正奖励的难题上提供密集的 token 级监督。然而在实践中，on-policy 自蒸馏（on-policy SD）在数学推理等长思维链任务上常常失败。特权信息引入了分布鸿沟——教师与学生的推理方式差异巨大，导致学生推理崩塌。此前方法用 token 级相似度奖励约束教师，但这类奖励极易被 reward-hack，且无法在语义上保留学生的思考模式。为应对这一挑战，本文提出 **Jupiter**，用冻结的基座模型充当裁判，奖励那些"忠实推理、且匹配学生自身思考模式"的推理轨迹。Jupiter 教师产生的轨迹能可靠地提升学生推理性能而不引发推理崩塌。在 RLVR 奖励信号稀薄的难题上（如模型 64 次尝试都答不对的题），由 Jupiter 训练的学生超越了 GRPO，而 on-policy SD 与现有教学式教师方法则导致推理崩塌。值得注意的是，一旦自教师以正确方式训练，就无需 on-policy SD——在教师轨迹上做监督微调（SFT）即成为强默认方案。进一步地，从 SFT 学生回蒸馏到原始模型的 on-policy 蒸馏能缓解 SFT 引入的轻微分布漂移，并在分布外基准上超越单独 SFT。

### 核心要点提炼
- **研究背景**：SFT 教新能力但受 off-policy 数据分布漂移困扰；on-policy RL 能利用自身样本但难题上奖励信号稀薄；自蒸馏想兼得两者却常失败。
- **研究动机**：特权信息诱导的分布鸿沟使教师"读答案"而非"像学生一样推理"，token 级相似度奖励可被 hack，无法语义上对齐思考模式。
- **核心方法**：用冻结基座模型当裁判（self-judge），奖励项 $r = R\cdot G\cdot J$（正确性 × token 级相似度 × 思考模式判定），训练自教师后再教学生。
- **主要结果**：Jupiter 学生在难题上 @1 10.0%（GRPO 起点 3.1%）、@16 43.1%（17.4%）；OOD @1 53.0%、@16 79.7%；SFT 是强默认，SFT→OPD 进一步提升跨域迁移。

## 研究背景与动机

### 领域现状
LLM 后训练常用 SFT 与 RL。SFT 教新能力但 off-policy 数据可能远离模型自身分布，导致性能退化与遗忘；on-policy RL 用目标策略自身采样，缓解遗忘但难题上奖励稀疏。自蒸馏（SD）应运而生：让模型以特权信息（PI）为条件充当自己的教师，把 off-policy 数据转化为与学生对齐的监督。早期是 STaR（用正确答案生成推理链），近期 on-policy SD（OPSD/SDFT/SDPO/π-Distill）用 PI 条件自教师给学生的自身 rollout 打分。

### 现有方法的局限性
1. **on-policy SD 常失败**：学生产出更短、探索更少、过度自信的推理，甚至表现出"仿佛见过特权信息"的写作风格，在难题与未见问题上往往不如初始模型。
2. **token 级相似度奖励可被 hack**：RLT 与 Pedagogical RL 用 token 级相似度 $G$ 约束教师，但一条轨迹可以"逐 token 靠近学生"却"直接把答案从参考里读出来"——reward hack 无法在语义层面对齐思考模式。
3. **教师的思考模式与直接解题的学生差异巨大**：这正是 SD 失败的根因。

### 研究动机
提出两个核心问题：
- **Q1**：如何通过训练 PI 条件教师实现可靠的自蒸馏？
- **Q2**：一旦有这样的教师，on-policy SD 是否仍是向它学习的最佳方式？

## 研究问题

1. 如何让 PI 条件自教师在看到参考解答后仍保持学生自身的思考模式（不提前透露答案、不拿候选去对答案、不显式引用参考）？
2. 教师训练好后，SFT、on-policy SD、SFT→OPD 三种下游用法哪种最优？

## 方法概述

### 核心思想
Jupiter（**JU**dged **P**r**I**vileged **TE**ache**R）分两阶段：先用 RL 训练自教师（用冻结基座模型裁判其推理），再用训练好的教师教学生。核心洞察是"判断一条轨迹是否逐步推导向答案"远比"自己解题"容易，因此基座模型能裁判它自己（没有参考时）写不出的轨迹。

![[2612.35406_fig1.png|600]]

> 图1：Jupiter 训练自教师使其"像学生一样推理"。（a）两种教师都遗漏 $a_1$，未训练教师转头读参考得答案，训练后的教师检查小样例并找到缺失项；（b）RL 期间冻结基座模型裁判教师的推理，训练后教师提供 SFT 演示或给学生 rollout 打分；（c）GRPO 初始提升 pass@1，但 on-policy SD 用未训练教师在分布外崩塌；Jupiter 学生在两轴上都优于 100 步 GRPO 检查点。

### 方法框架

#### 自教师训练（奖励 $r=R\cdot G\cdot J$）
自教师 $\pi_\phi(\cdot\mid x,c)$ 从 $\theta_0$ 起步，用 GRPO 优化奖励 $r=R\cdot G\cdot J$：
- $R$：验证器对最终答案的正确性；
- $G$：token 级相似度项，$G=\exp(-\lambda|\{t:\kappa_t>3\}|)\cdot\min(1, |\text{trace}|/L(x))$，惩罚与基座模型分歧大的 token 和过短轨迹；
- $J$：**self-judge 判定项**——冻结基座模型对若干"是否忠实推理"的是非问题打分（数学四个：External / Answer first / Target checking / Unsupported final；代码四个），全部无旗标则 $J=1$。

#### 教学学生（下游三种用法）
用训练好的自教师生成轨迹（保留每题至多 2 条正确且通过裁判的轨迹）：
1. **on-policy SD**：$\mathcal{L}_{\mathrm{SD}}$ 用冻结教师 $\bar\theta=\phi$ 给学生自身 rollout 逐 token 打分；
2. **SFT**（off-policy SD）：对保留轨迹做监督微调；
3. **SFT→OPD**：先 SFT，再从 SFT 学生 on-policy 蒸馏回原始模型，缓解 SFT 的分布漂移。

## 实验

### 实验设置
- **模型**：学生为 Qwen3-4B-Instruct-2507（单模态，干净的后训练模型）；自教师与裁判均为同规模基座模型。
- **数学**：从 InT、POPE、Polaris 池化，筛选出基座模型 pass@64=0 的 750 道难题（100 留作分布内评估，650 训练），参考解答来自 Claude Opus 5.5；OOD 用 AIME 2025/2026 + HMMT Nov 2025。
- **代码**：从 open-r1 Codeforces 集合选 2635 道 pass@16=0 的题（100 留出），参考为官方 editorial + 已接受 Python 程序；OOD 用 LiveCodeBench v6（131 题）。
- **训练**：单机 8×H100；教师 GRPO（数学从 100 步起再训 100 步，代码从基座起训 150 步）；SFT 5 epoch；OPD 10 步、on-policy SD 100 步。

### 主要结果
- **教师确实"像学生一样思考"**：RL 后自裁判通过率上升、正确轨迹的中位 $G$ 上升。
- **难题性能**（数学，Qwen3-4B）：Jupiter SFT 学生 @1 **10.0%** / @16 **43.1%**，对比 GRPO 起点 3.1% / 17.4%；Pedagogical RL 仅 2.6% / 10.1%（崩塌）。
- **OOD 泛化**：Jupiter @1 53.0% / @16 79.7%，on-policy SD（未训练教师）与 Pedagogical RL 均崩塌。
- **Q2 答案**：SFT 是强默认；SFT→OPD 缓解分布漂移，在跨域难题上进一步提升。

![[2612.35406_fig4.png|600]]

> 图2：被裁判的自教师 RL 动态（Qwen3-4B）。（a）正确轨迹中通过自裁判的比例随训练上升；（b）正确训练轨迹的中位 token 级项 $G$；（c）正确且通过自裁判的轨迹占比。

### 实验严谨性
- 数据清理细致（纠正题目/答案键错误、补充 Math-Verify、审计 Codeforces 测试用例），避免"假难题"。
- 消融清晰：对比"无训练教师 + 裁判过滤"与"训练教师无裁判"，隔离自裁判贡献；额外消融 Pedagogical RL 变体、$G$ 项、裁判过滤。

## 深度分析

### 研究价值
1. **把 SD 失败归因到"思考模式鸿沟"**：用"引用参考解答""目标核对""无据结论"等可操作诊断，把抽象失败转化为可判定的行为。
2. **证明小模型可自我裁判**：无需更强外部裁判，基座模型本身即可判断"轨迹是否忠实推理"，降低落地门槛。
3. **修正后训练共识**：训练好教师后 SFT 即够用（on-policy SD 非必需），SFT→OPD 是缓解分布漂移的有效补充——对 RLVR 稀疏奖励的难题有直接实践指导。

### 局限性
- 裁判问题与阈值依赖任务（数学/代码分别设计），泛化到新域需重新设计；
- 训练后的自教师在自身裁判下通过率仍不足 100%，还有改进空间；
- 与 GRPO 在"可比算力"下比较，奖励设计与 recipe 未必最优。

### 未来工作
更强外部裁判以简化奖励设计、在混合域上训练到收敛的通用自教师、更大模型的差异化奖励、将模型自身失败尝试纳入特权信息、自教师与学生联合训练。

## 相关论文对比
| 方法 | 特权信息 | 约束教师的方式 | 能否防 reward hack |
|---|---|---|---|
| RLT | 参考解答 | token 级相似度 $G$ | 否 |
| Pedagogical RL | 标准答案 | token 级相似度 $G$ | 否 |
| OPSD/SDFT/SDPO | 参考解答/成功 rollout | 分布蒸馏 | 否 |
| **Jupiter** | 参考解答 | token 级 $G$ + **self-judge $J$** | **是** |

## 结论
Jupiter 证明自蒸馏失败的根本原因是特权教师与学生的思考模式鸿沟，token 级相似度不足以弥合。通过在教师 RL 奖励中引入"冻结基座模型当裁判"的 $J$ 项，训练出的自教师能像学生一样忠实推理，进而让 SFT（甚至更强的 SFT→OPD）在 RLVR 稀疏奖励的难题上超越 GRPO 并保留泛化能力。这项工作为 LLM 后训练提供了"先练教师、再简单 SFT"的新范式。
