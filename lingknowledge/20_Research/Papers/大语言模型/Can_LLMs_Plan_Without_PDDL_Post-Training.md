---
date: "2026-12-17"
paper_id: "arXiv:2612.25471"
title: "Can LLMs Plan Without PDDL Post-Training?"
authors: "Augusto B. Corrêa, Alexander Tuisov, Alexander Shleyfman, André G. Pereira"
domain: "大语言模型"
tags:
  - 论文笔记
  - 大模型
  - 规划
  - PDDL
  - 推理
  - 后训练
quality_score: "9.23/10"
related_papers: []
created: "2026-12-17"
updated: "2026-12-17"
status: analyzed
---

# Can LLMs Plan Without PDDL Post-Training?

## 核心信息
- **论文ID**：arXiv:2612.25471
- **作者**：Augusto B. Corrêa, Alexander Tuisov, Alexander Shleyfman, André G. Pereira
- **机构**：--
- **发布时间**：2026-12-15
- **会议/期刊**：arXiv 预印本（cs.AI / cs.LG）
- **链接**：[arXiv](https://arxiv.org/abs/2612.25471) | [PDF](https://arxiv.org/pdf/2612.25471)
- **引用**：--

## 摘要翻译

### 英文摘要
In the last few years, large language models (LLMs) have improved their capabilities in PDDL planning. The main driver of this improvement is the so-called post-training of reasoning models: LLMs trained with chain-of-thought supervision and reinforcement learning as a later stage of their training. Previous work has often suggested that these improvements come from memorization or heavy exposure to PDDL tasks during training. However, very little is actually known about what is needed to improve the PDDL capabilities of such models. Proprietary training corpora leave open whether exposure to PDDL benchmarks or PDDL-specific post-training is necessary for these gains. So a crucial question remains: how much PDDL-specific training does a model need during post-training to improve in classical planning? In this paper, we use open training pipelines to test this question directly on unmodified benchmarks. We audit the public training corpora of the Olmo 3 family across base training and post-training and evaluate every post-training stage on the IPC 2023 Learning Track training tasks. We found no match for any of the tested IPC tasks in the audited data. Only two post-training prompts contained PDDL, both during preference tuning, and neither was about solving these problems. Across three runs on 977 tasks, a 7B reasoning model solved 21.9% on average, compared with 0.0% for the base model (before any post-training) and 0.4% for the direct-answer post-trained (i.e., without chain-of-thought) model. We observed a similar result for its larger 32B version, rising from 0.6% to 49.4%. This shows that LLMs can have significant improvements in planning performance without PDDL-specific post-training.

### 中文翻译
近年来，大语言模型（LLM）在 PDDL 规划上的能力不断提升。这一提升的主要驱动力是所谓"推理模型的后训练"：即通过思维链（chain-of-thought）监督和强化学习作为训练后期阶段的 LLM。此前工作常认为这些提升来自记忆或训练期间对 PDDL 任务的大量暴露。然而，关于"提升模型 PDDL 能力究竟需要什么"这一问题的了解其实非常少。专有的训练语料让"是否必须暴露于 PDDL 基准或进行 PDDL 专门后训练"这一问题悬而未决。因此一个关键问题是：模型在后训练阶段需要多少 PDDL 专门训练才能提升经典规划能力？本文使用开放训练管线，在未经修改的基准上直接检验这一问题。我们审计了 Olmo 3 系列在基座训练和后训练阶段的公开训练语料，并在 IPC 2023 Learning Track 训练任务上评估每一个后训练阶段。在审计数据中，我们没有找到任何与所测试 IPC 任务匹配的内容；只有两条偏好调优阶段的提示包含 PDDL，且都与解决这些问题无关。在 977 个任务的三次运行中，一个 7B 推理模型平均解决了 21.9%，而基座模型（未后训练）为 0.0%，直接作答的后训练模型（无思维链）为 0.4%。我们观察到其更大的 32B 版本有类似结果，从 0.6% 提升到 49.4%。这表明 LLM 无需 PDDL 专门后训练就能在规划性能上取得显著提升。

### 核心要点提炼
- **研究背景**：推理模型在 PDDL 规划上表现提升，但原因（记忆 vs 泛化）不明。
- **研究动机**：用**开放训练管线**直接检验"是否需要 PDDL 专门后训练"这一关键问题。
- **核心方法**：审计 Olmo 3 公开语料（基座 + 后训练各阶段），在 IPC 2023 上逐阶段评测。
- **主要结果**：语料中无 IPC 任务匹配、几乎无 PDDL；但 7B 推理模型从 0% 提升到 21.9%，32B 从 0.6% 到 49.4%。

## 研究背景与动机

### 领域现状
LLM 规划（尤其 PDDL 经典规划）能力近年显著提升，普遍归因于推理模型的后训练（思维链监督 + 强化学习）。但**能力来源**存在争议：是记住了 PDDL 任务，还是获得了可迁移的规划推理能力？

### 现有方法的局限性
1. **专有语料不透明**：GPT/o1 等闭源模型的训练语料不可审计，无法判断是否包含 PDDL 基准。
2. **因果混淆**：难以区分"记忆"与"泛化"对能力提升的贡献。
3. **结论互相矛盾**：不同工作对"是否需要 PDDL 专门训练"给出不同答案。

### 研究动机
借助 **Olmo 3**（完全开放的基座 + 后训练语料）这一独特资源，**首次在受控条件下**回答"PDDL 能力提升是否需要 PDDL 专门后训练"。

## 研究问题

核心研究问题：**推理模型在经典规划（PDDL）上的能力提升，是否必然需要 PDDL 专门的后训练？**

## 方法概述

### 核心思想
通过审计开放语料排除"记忆"这一混淆因素，然后在 IPC 2023 Learning Track 上逐阶段评测 Olmo 3 的基座、直接作答后训练、思维链后训练等不同阶段，从而把"PDDL 能力提升"归因于通用的推理后训练而非 PDDL 专门训练。

### 方法框架

#### 整体架构

![[fig2-stages-rl_page1.png|600]]

> 图1：Olmo 3 各后训练阶段的 PDDL 规划能力对比——推理后训练带来显著提升，无需 PDDL 专门数据。

#### 关键步骤
1. **语料审计**：检索 Olmo 3 基座与后训练语料，寻找与 IPC 任务的匹配及 PDDL 相关提示。
2. **逐阶段评测**：在 977 个 IPC 2023 任务上，评测基座、直接作答后训练、思维链推理后训练。
3. **规模对比**：对比 7B 与 32B 版本的能力变化。

### 关键创新
1. **开放语料审计**：用 Olmo 3 完整公开语料，首次可审计地排除记忆混淆。
2. **因果归因**：证明规划能力提升来自**通用推理后训练**，而非 PDDL 专门训练。
3. **否定性结论**：纠正"需 PDDL 专门训练"的流行假设。

## 实验结果

### 实验设置
- **模型**：Olmo 3 家族（7B、32B），覆盖基座、直接作答后训练、思维链推理后训练。
- **数据集**：IPC 2023 Learning Track 训练任务，977 个任务。
- **评估**：三次运行取平均解决率。

### 主要结果
| 模型阶段 | 7B 解决率 | 32B 解决率 |
|----------|----------|----------|
| 基座（无后训练） | 0.0% | 0.6% |
| 直接作答后训练（无 CoT） | 0.4% | -- |
| 推理后训练（CoT+RL） | **21.9%** | **49.4%** |

![[fig3-exposure_page1.png|600]]

> 图2：语料审计——所审计数据中无 IPC 任务匹配，仅两条偏好调优提示含 PDDL。

### 结果分析
- 审计发现：语料中**没有**任何 IPC 任务匹配，几乎不含 PDDL，排除了"记忆"。
- 推理后训练（CoT+RL）带来从 0% 到 21.9%（7B）/ 49.4%（32B）的跃升。
- 结论：**通用推理后训练**足以显著提升规划能力，无需 PDDL 专门训练。

## 深度分析

### 研究价值
- **理论贡献**：澄清了 LLM 规划能力的来源——通用推理能力迁移，而非 PDDL 记忆。
- **实际应用**：为构建规划能力强的模型提供了更经济的训练策略（无需专门 PDDL 数据）。
- **领域影响**：对"LLM 是记忆还是推理"这一根本争论提供了强有力的受控证据。

### 优势
- 开放语料 + 受控评测，因果归因严谨。
- 否定了流行但未经检验的假设，具有纠偏价值。
- 覆盖多规模（7B/32B）与多阶段，结论稳健。

### 局限性
- 仅基于 Olmo 3 一个模型家族，外部效度（对其他架构）待验证。
- 规划能力仍远未饱和（32B 仅 49.4%），"够用"程度存疑。
- 未能完全排除语料中隐式 PDDL 相关内容的间接影响。

### 适用场景
- 模型训练方：规划能力的低成本训练策略。
- 研究界：重新审视"LLM 推理 vs 记忆"的实证基准。

## 技术路线定位

本文属于 **LLM 规划能力来源研究** 方向，是"LLM 是否真正推理"这一核心争论的关键证据节点。通过开放语料审计，为"通用推理迁移"假说提供了强受控支持。

## 未来工作建议
1. 在更多开放模型家族（如 Pythia、Mistral）上重复该审计。
2. 探索何种通用推理后训练数据最利于规划能力迁移。
3. 研究规划能力能否进一步提升（当前远未饱和）。

## 我的综合评价

### 价值评分
- **总体评分**：9.23/10（推荐评分）
- **创新性**：8/10 —— 审计思路巧妙，但方法本身较直接。
- **技术质量**：9/10 —— 受控评测设计严谨。
- **实验充分性**：8/10 —— 多阶段多规模，但单模型家族。
- **写作质量**：9/10 —— 逻辑清晰、论证充分。
- **实用性**：7/10 —— 训练策略参考价值高，直接落地有限。

### 突出亮点
- 用开放语料审计干净地排除"记忆"混淆。
- 否定性结论具有重要纠偏价值。
- 32B 从 0.6% 到 49.4% 的戏剧性提升。

### 重点关注
- 语料审计的检索方法与匹配标准。
- "通用推理迁移"假说的理论含义。

## 我的笔记

%% 用户阅读后手动补充 %%

## 相关论文
- [[Chain-of-Thought|Chain-of-Thought]] - 推理后训练的核心机制
- [[LLM规划相关]] - 背景相关
- [[Olmo3|Olmo 3]] - 本文审计的模型

## 外部资源
- [arXiv 论文页](https://arxiv.org/abs/2612.25471)
- [PDF](https://arxiv.org/pdf/2612.25471)
