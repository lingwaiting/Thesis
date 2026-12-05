---
date: "2026-12-05"
paper_id: "arXiv:2612.06141"
title: "USC AIHub: Design and Empirical Characterization of Shared Generative AI Infrastructure for Higher Education"
authors: "Nathan Elger, Jun Zhou, Ben Torkian, Adam Frederiksen, Myk Milligan, Bob Doran, David Reddy, Beth Woods, Harry Jenkins, Chris Drake, Austin Blackwell, Paul Sagona"
domain: "大语言模型"
tags:
  - 论文笔记
  - 大模型
  - AI基础设施
  - 生成式AI服务
  - 推理部署
quality_score: "7.5/10"
related_papers: []
created: "2026-12-05"
updated: "2026-12-05"
status: analyzed
---

# USC AIHub: Design and Empirical Characterization of Shared Generative AI Infrastructure for Higher Education

## 核心信息
- **论文ID**：arXiv:2612.06141
- **作者**：Nathan Elger, Jun Zhou, Ben Torkian, Adam Frederiksen, Myk Milligan, Bob Doran, David Reddy, Beth Woods, Harry Jenkins, Chris Drake, Austin Blackwell, Paul Sagona
- **机构**：University of Southern California (USC)
- **发布时间**：2026-12-03
- **会议/期刊**：arXiv 预印本（cs.AI / cs.CL）
- **链接**：[arXiv](https://arxiv.org/abs/2612.06141) | [PDF](https://arxiv.org/pdf/2612.06141)
- **引用**：--

## 摘要翻译

### 英文摘要
Universities face growing demand for generative AI while managing constraints in GPU capacity, service governance, and model integration. The authors present USC AIHub, a university-hosted generative AI service integrating Open WebUI, LiteLLM, Ollama, and vLLM on a server with four NVIDIA H100 GPUs. They characterize the platform through four representative workload families — academic question answering, agentic programming, retrieval-augmented generation (RAG), and multimodal image understanding — plus a concurrent inference benchmark. On 1,500 MMLU requests across five models, Nemotron achieves 92.7% end-to-end task success, while GPT-OSS-20B achieves 91.3% at a median latency of 0.62s. Direct GPT-OSS-20B generation passes 92.1% of HumanEval tasks. RAG improves task success from 93.9% to 99.0% on knowledge-covered SciQ questions and from 14.6% to 53.1% on recent institutional-document questions. Both evaluated multimodal models correctly answer all 360 controlled synthetic visual questions and appropriately abstain when visual evidence is unavailable. A local vLLM benchmark shows a 16.8× increase in output-token throughput across concurrency limits of 1–64, with increased first-token latency. The study provides an empirical foundation for institutional AI service deployment and capacity planning.

### 中文翻译
高校对生成式 AI 的需求日益增长，但受到 GPU 容量、服务治理与模型集成等多重约束。作者提出 USC AIHub，一个部署在配备四块 NVIDIA H100 GPU 的服务器上的高校自托管生成式 AI 服务，集成 Open WebUI、LiteLLM、Ollama 与 vLLM。他们通过四类代表性工作负载刻画该平台：学术问答、agentic 编程、检索增强生成（RAG）与多模态图像理解，并辅以并发推理基准。在 1,500 条跨五个模型的 MMLU 请求上，Nemotron 达到 92.7% 的端到端任务成功率，GPT-OSS-20B 达到 91.3%（中位延迟 0.62 秒）。GPT-OSS-20B 直出生成通过 92.1% 的 HumanEval 任务，优于所评测的 Codex 配置且更省资源。RAG 将知识覆盖的 SciQ 任务成功率从 93.9% 提升到 99.0%，将近期机构文档任务从 14.6% 提升到 53.1%。两个多模态模型全部正确回答 360 个受控合成视觉问题，并在无视觉证据时正确拒答。本地 vLLM 基准显示，在 1–64 的并发限制下输出 token 吞吐提升 16.8 倍（但首 token 延迟增加）。该研究为高校 AI 服务部署与容量规划提供了实证基础。

### 核心要点提炼
- **研究背景**：高校生成式 AI 需求增长，但受 GPU 容量、治理、模型集成约束。
- **研究动机**：用有限 GPU（4×H100）搭建共享校园 AI 服务并系统实证刻画。
- **核心方法**：集成 Open WebUI + LiteLLM + Ollama + vLLM，用四类 workload 加并发基准评测。
- **主要结果**：Nemotron 92.7% 任务成功率；GPT-OSS-20B 91.3%（0.62s 中位延迟）；RAG 显著提升机构知识问答。
- **研究意义**：为高校/机构 AI 基础设施部署与容量规划提供实证依据。

## 研究问题

如何在有限 GPU 资源下，为高校搭建一个可治理、可扩展的共享生成式 AI 服务，并用系统化基准刻画其能力边界与吞吐权衡？

## 方法概述

### 核心思想
在 4 块 H100 上部署一套开放组件栈（Open WebUI 作前端、LiteLLM 作网关、Ollama 与 vLLM 作推理后端），用四类代表性 workload 与并发基准实证刻画平台的正确性、覆盖率、检索有效性与推理效率。

### 方法框架

![[2612.06141_fig1.png|600]]

> 图1：USC AIHub 平台架构与 workload 评测示意

#### 关键步骤
1. **部署**：搭建 Open WebUI + LiteLLM + Ollama + vLLM 的开放组件栈。
2. **学术问答评测**：MMLU（1,500 请求 / 5 模型）测端到端任务成功率与延迟。
3. **agentic 编程评测**：HumanEval 对比直出与 Codex 配置。
4. **RAG 消融**：SciQ 与机构文档任务，测检索对成功率的增益。
5. **多模态评测**：360 个受控合成视觉问题 + 拒答能力。
6. **并发基准**：vLLM 在并发 1–64 下的吞吐与延迟。

### 关键创新
- 面向高校场景的共享 AI 基础设施系统化实证刻画，公开部署方法与评测结果，为同类机构提供可复制的参考。

## 实验结果

### 主要结果
- **MMLU**：Nemotron 92.7% 端到端成功；GPT-OSS-20B 91.3%（中位延迟 0.62s）。
- **HumanEval**：GPT-OSS-20B 直出 92.1% 通过，优于所评 Codex 配置且更省资源/更少 token。
- **RAG**：SciQ 成功率 93.9%→99.0%；机构文档 14.6%→53.1%（AI 辅助评分）。
- **多模态**：两个模型全部正确回答 360 个合成视觉问题，无证据时正确拒答。
- **并发**：vLLM 输出 token 吞吐提升 16.8×（并发 1–64），但首 token 延迟增加（后端-only，排除网关开销）。

### 结果分析
结果刻画了共享高校 AI 服务在正确性、响应覆盖率、检索有效性与推理效率之间的 workload 相关权衡：RAG 对机构知识问答增益显著，多模态模型在可拒答设定下表现可靠，而并发吞吐提升以首 token 延迟为代价。

## 深度分析

### 研究价值评估
- **理论贡献**：提供高校 AI 服务部署的实证基准与 workload 权衡分析方法。
- **实际应用**：为其他高校/机构的 AI 基础设施规划与容量估算提供直接参考。

### 方法优势
- 组件栈完全开放、可复制；评测覆盖真实 workload 而非仅合成基准。

### 局限性
- 单机构、单硬件配置的部署经验，外部效度有限。
- 部分评分依赖 AI 辅助；并发基准为后端-only，排除网关开销。

## 我的综合评价

| 评分维度 | 分数 | 评分理由 |
|----------|------|----------|
| 创新性 | 6/10 | 工程集成与实证刻画为主，方法学新颖性有限 |
| 技术质量 | 8/10 | 评测设计系统、指标覆盖全面 |
| 实验充分性 | 8/10 | 四类 workload + 并发基准，较充分 |
| 写作质量 | 8/10 | 结构清晰、数据翔实 |
| 实用性 | 8/10 | 对高校 AI 落地有直接参考价值 |

**总体评分：7.5/10**

> [!tip] 关键启示
> 用开放组件栈（Open WebUI + LiteLLM + Ollama + vLLM）即可在少量 H100 上支撑全校级生成式 AI；RAG 对机构知识问答提升显著（14.6%→53.1%）。

> [!success] 推荐指数
> ⭐⭐⭐ 推荐给关注 AI 基础设施、推理部署与高校信息化落地的人。
