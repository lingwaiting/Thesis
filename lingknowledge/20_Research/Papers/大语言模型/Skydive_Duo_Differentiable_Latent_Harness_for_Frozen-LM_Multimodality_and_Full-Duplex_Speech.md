---
date: "2026-12-18"
paper_id: "arXiv:2612.27098"
title: "Skydive Duo: Bridge, Don't Swallow -- A Differentiable Latent Harness for Frozen-LM Multimodality and Full-Duplex Speech"
authors: "Qize Yu, Ziteng Cui, Yue Chen, Alex You, Haojun Zhang, Duyu Chen, Jiarui Lu, Yan Qin, Wenxuan Song, Minghua He, Zetian Song, Yuran Wang, Jade Yang, Bowen Ping, Zeyu Zhu, Xianming Liu, Haoang Li, Xiaofan Li, Ping Luo, Zijian Wang, Yi Zou, Shuchang Zhou"
domain: "大语言模型"
tags:
  - 论文笔记
  - 多模态
  - 语音
  - 全双工
  - 冻结大模型
  - MoE
  - LoRA
quality_score: "8.5/10"
related_papers: []
created: "2026-12-18"
updated: "2026-12-18"
status: analyzed
---

# Skydive Duo: Bridge, Don't Swallow -- A Differentiable Latent Harness for Frozen-LM Multimodality and Full-Duplex Speech

## 核心信息
- **论文ID**：arXiv:2612.27098
- **作者**：Qize Yu, Ziteng Cui, Yue Chen, Alex You, Haojun Zhang, Duyu Chen, Jiarui Lu, Yan Qin, Wenxuan Song, Minghua He, Zetian Song, Yuran Wang, Jade Yang, Bowen Ping, Zeyu Zhu, Xianming Liu, Haoang Li, Xiaofan Li, Ping Luo, Zijian Wang, Yi Zou, Shuchang Zhou（共 22 位作者）
- **机构**：多机构合作（含 Ping Luo、Shuchang Zhou 等，具体单位 arXiv 未标注）
- **发布时间**：2026-12-16
- **会议/期刊**：arXiv 预印本（cs.CL / cs.LG）
- **链接**：[arXiv](https://arxiv.org/abs/2612.27098) | [PDF](https://arxiv.org/pdf/2612.27098)
- **引用**：--

## 摘要翻译

### 英文摘要
Bridging modalities matters. It determines how a large language model (LLM) perceives, reasons over, and acts upon continuous sensory streams without sacrificing post-trained intelligence. Yet prevailing designs either force the LLM to swallow raw tokens via brute-force alignment that degrades reasoning, or chain frozen models through discrete text harnesses that strip paralinguistic cues, sever gradients, and enforce turn-by-turn waiting. Observing that frozen linear layers backpropagate exact input-activation gradients while concurrent listening and speaking share one linguistic-acoustic prior across separate causal histories, we introduce Skydive Duo, a differentiable latent harness. Skydive Duo couples a 100% frozen LLM with a lightweight speech tower via layer-wise low-rank additive projections, and reuses that single frozen LLM and shared speech tower across four state-isolated lockstep streams trained on natural two-track dialogues with non-destructive silence gating. Across frozen 27B and 313B Mixture-of-Experts (MoE) backbones, it updates under 1% of parameters with zero text-path drift for 4.30x real-time unified speech understanding and synthesis, while full-duplex weight symmetry cuts trainable parameters by 44.7% and delivers 160 ms first-audible responses. Even with listening-stream text emission shut off, where text relays fail, the latent harness answers unseen spoken queries, bridges frozen speech experts to surpass the 130B monolith Chimera-130B, and couples frozen Wan2.1 video diffusion with a frozen pi0.5 policy (15.0% lower LIBERO error), showing that foundation models need not swallow every modality when a differentiable latent harness can grow and bridge specialist organs around frozen anchors.

### 中文翻译
模态桥接至关重要。它决定了一个大语言模型（LLM）如何在**不牺牲后训练智能**的前提下感知、推理并作用于连续感官流。然而主流设计要么强迫 LLM"吞下"原始 token（通过暴力对齐，损害推理能力），要么用离散文本 harness 串联冻结模型（丢失副语言线索、切断梯度、强制逐轮等待）。我们观察到：冻结的线性层能精确回传输入-激活梯度；同时"边听边说"共享同一个语言-声学先验，只是跨越不同的因果历史。基于此，我们提出 **Skydive Duo**，一个可微的潜在 harness。它将一个 **100% 冻结的 LLM** 与一个轻量语音塔（speech tower）通过**逐层低秩加性投影**耦合，并在四条**状态隔离的 lockstep 流**上复用这同一个冻结 LLM 和共享语音塔，这些流在自然双轨对话上训练，配合无损的静音门控。在冻结的 27B 和 313B 混合专家（MoE）基座上，它仅更新 **<1% 参数**、文本通路零漂移，实现 **4.30 倍实时**的统一语音理解与合成；全双工权重对称进一步把可训练参数**削减 44.7%**，并实现 **160 ms 首听响应**。即使在"听流文本发射关闭"（此时文本中继失效）的情况下，潜在 harness 仍能回答未见过的口语查询，桥接冻结语音专家以超越 130B 单体模型 Chimera-130B，并把冻结的 Wan2.1 视频扩散与冻结的 pi0.5 策略耦合（LIBERO 误差降低 15.0%）。这表明：基础模型不必"吞下"每一种模态——一个可微潜在 harness 可以在冻结锚点周围生长并桥接各种专家器官。

### 核心要点提炼
- **研究背景**：让冻结的 LLM 接入语音/视频等连续模态，主流做法要么"粗暴对齐吞 token 损害推理"，要么"离散文本桥接丢失副语言信息且逐轮等待"。
- **核心思想**：**Bridge, Don't Swallow**——用一个可微的潜在 harness，在冻结 LLM 周围"桥接"专家模块，而非让 LLM"吞下"模态。
- **核心方法**：逐层低秩加性投影（layer-wise low-rank additive projection）把冻结 LLM 与轻量语音塔耦合；单冻结 LLM + 共享语音塔在四条状态隔离的 lockstep 流上复用；非破坏性静音门控 + 全双工权重对称。
- **主要结果**：<1% 参数更新、文本通路零漂移、4.30 倍实时、160ms 首听、超越 130B 单体 Chimera-130B、并泛化到视频扩散（Wan2.1）与机器人策略（pi0.5，LIBERO -15%）。

## 研究背景与动机

### 领域现状
把 LLM 扩展到语音、视频、机器人等连续模态是当下核心方向。主流有两条路线：
1. **模态吞入（swallow）**：把连续信号 token 化后直接喂给 LLM 做对齐训练，往往损害原有推理能力，且训练成本高。
2. **文本桥接（text harness）**：用 ASR/TTS 等专家把语音转文本、文本转语音，冻结 LLM 只处理文本——但丢失副语言信息、梯度被切断、只能逐轮（turn-by-turn）交互，无法全双工。

### 现有方法的局限性
1. **对齐税**：粗暴多模态对齐会退化 LLM 的推理能力（"吞下"代价）。
2. **信息丢失**：文本桥接丢失韵律、情感等副语言线索。
3. **梯度断裂**：离散文本中继无法端到端回传梯度。
4. **半双工**：逐轮等待无法实现"边听边说"的自然全双工对话。

### 研究动机
利用"冻结线性层能精确回传输入-激活梯度"这一观察，构建一个**可微**的潜在 harness，让冻结 LLM 在不改动文本通路的前提下，通过可微的潜在表征桥接语音等模态，并支持全双工。

## 研究问题

核心研究问题：**能否用一个可微的潜在 harness，在不微调冻结 LLM 文本通路的前提下，把语音/视频/机器人等连续模态"桥接"到同一个冻结 LLM 上，实现低参数量、零文本漂移、全双工的跨模态能力？**

## 方法概述

### 核心思想
**Bridge, Don't Swallow（桥接而非吞入）**。关键观察有两点：
1. 冻结的线性层能精确回传"输入-激活梯度"，为潜在表征提供可微的训练信号；
2. "边听边说"共享同一个语言-声学先验，只是跨越不同的因果历史。

于是用一个可微潜在 harness，把冻结 LLM 与轻量专家模块（语音塔）通过**逐层低秩加性投影**耦合，在潜在空间而非文本空间桥接模态。

### 方法框架

#### 整体架构

![[2612.27098_fig1.png|600]]

> 图 1：Skydive Duo 整体架构——冻结 LLM + 共享语音塔，四条状态隔离的 lockstep 流（论文 Fig. 1）。

![[2612.27098_fig2.png|600]]

> 图 2：逐层低秩加性投影与全双工权重对称机制（论文 Fig. 2）。

#### 关键步骤
1. **潜在桥接**：用逐层低秩加性投影（low-rank additive projection）把语音塔输出投影到冻结 LLM 的隐层，而非 token 层。
2. **状态隔离 lockstep 流**：四条流共享同一冻结 LLM 与语音塔，但各自状态隔离，实现"边听边说"。
3. **非破坏性静音门控**：用无损的 silence gating 处理双轨对话中的静音段。
4. **全双工权重对称**：复用权重对称性，把可训练参数再削减 44.7%，并实现 160ms 首听响应。

## 关键创新
1. **可微潜在 harness 范式**：用"桥接而非吞入"统一解决多模态接入的"对齐税"与"文本桥接的信息/梯度损失"两大矛盾。
2. **100% 冻结 LLM + <1% 参数更新**：文本通路零漂移，保留后训练智能。
3. **全双工语音**：状态隔离的 lockstep 流 + 权重对称，实现边听边说与 160ms 首听响应。
4. **跨模态泛化**：同一 harness 能桥接语音（Chimera-130B）、视频扩散（Wan2.1）、机器人策略（pi0.5），展示框架通用性。

## 实验结果

![[2612.27098_fig3.png|600]]

> 图 3：语音理解/合成与全双工实验对比（论文 Fig. 3）。

![[2612.27098_fig4.png|600]]

> 图 4：跨模态泛化——视频扩散与机器人策略桥接结果（论文 Fig. 4）。

- **效率**：27B / 313B MoE 基座上仅更新 <1% 参数，文本通路零漂移，4.30 倍实时统一语音理解与合成。
- **全双工**：权重对称削减可训练参数 44.7%，160ms 首听响应。
- **鲁棒性**：即使关闭听流文本发射（文本中继失效），潜在 harness 仍能回答未见口语查询。
- **语音超越单体**：桥接冻结语音专家，超越 130B 单体模型 Chimera-130B。
- **跨模态**：耦合冻结 Wan2.1 视频扩散与 pi0.5 策略，LIBERO 误差降低 15.0%。

## 深度分析

### 优点
1. **范式新颖**："Bridge, Don't Swallow"是对多模态 LLM 接入方式的一种清醒反思，直击"对齐税 + 信息/梯度损失"痛点。
2. **工程完整度高**：全双工、权重对称、静音门控、状态隔离流等细节考虑周全，且覆盖语音/视频/机器人三大模态验证。
3. **参数效率突出**：<1% 参数、零文本漂移、4.30 倍实时，对"冻结基座 + 轻量适配"路线有强说服力。

### 局限
1. **机构与基线细节缺失**：arXiv 版本未标注作者机构，部分对比（如 Chimera-130B）缺乏开源源代码/复现细节。
2. **全双工的真实性边界**：160ms 首听响应与 lockstep 流的实现细节需更多消融验证。
3. **泛化是否真的"通用"**：视频与机器人场景的桥接验证篇幅相对较少，跨模态结论仍需更大规模验证。

### 与多模态大模型领域的关系
本文处于"多模态大模型接入方式"这一关键分歧点上：**吞入式（原生多模态）vs 桥接式（冻结 LLM + 适配器）**。Skydive Duo 为桥接式路线提供了一个可微、可端到端、支持全双工的强方案，与 [[BLIP]]、[[CLIP]] 等早期桥接范式一脉相承，但把它推向了语音全双工与更通用的跨模态。

## 个人评价
一篇野心大、工程扎实的工作。"Bridge, Don't Swallow"的提法切中要害，<1% 参数 + 零文本漂移 + 全双工 + 跨三模态验证的组合非常完整。主要悬念在于复现性与机构透明度。对关注**多模态 LLM 接入、实时语音、参数高效微调（PEFT）**的读者值得精读。

**综合评分：8.5/10**（范式新颖、工程完整、跨模态验证充分；扣分在机构/复现细节与部分结论的规模边界）
