---
date: "2026-12-17"
paper_id: "arXiv:2612.25038"
title: "Multi-Agent Zero Trust Framework for Cyber Attacks Detection and Mitigation"
authors: "Shovan Roy, Lopamudra Praharaj, Maanak Gupta"
domain: "强化学习与智能体"
tags:
  - 论文笔记
  - 多智能体
  - LLM-Agent
  - 零信任
  - 网络安全
  - RAG
quality_score: "9.9/10"
related_papers: []
created: "2026-12-17"
updated: "2026-12-17"
status: analyzed
---

# Multi-Agent Zero Trust Framework for Cyber Attacks Detection and Mitigation

## 核心信息
- **论文ID**：arXiv:2612.25038
- **作者**：Shovan Roy, Lopamudra Praharaj, Maanak Gupta
- **机构**：Tennessee Technological University（Maanak Gupta 团队）
- **发布时间**：2026-12-15
- **会议/期刊**：arXiv 预印本（cs.CR / cs.AI / cs.LG / cs.MA / cs.NI）
- **链接**：[arXiv](https://arxiv.org/abs/2612.25038) | [PDF](https://arxiv.org/pdf/2612.25038)
- **引用**：--

## 摘要翻译

### 英文摘要
Zero Trust Architecture (ZTA) requires continuous verification of users, devices, and active sessions to enforce least-privilege access. However, most existing access control approaches evaluate trust only at initial authorization, leaving active sessions vulnerable to post-authentication cyber attacks such as device posture drift, credential cloning, insider command injection, and sensor telemetry fabrication. Extending their prior Agentic-ZTA framework, this paper presents a Retrieval-Augmented Generation (RAG) grounded multi-agent architecture for continuous cyber attack detection and autonomous threat mitigation. A central Policy Engine (PE) agent orchestrates specialized core and supporting LLM agents that continuously monitor live session telemetry, retrieve relevant security policies, system logs, and cyber threat intelligence (CTI), and fuse risk assessments through a confidence-weighted trust algorithm to trigger automated containment actions. Evaluated on a five-zone Internet of Battlefield Things (IoBT) coalition testbed across four MITRE ATT&CK-mapped post-authentication attack scenarios, Agentic-ZTA achieves 95.7% overall detection accuracy, 94.9% precision, 97.7% recall, and 96.2% F1-score with a 6.9% false positive rate.

### 中文翻译
零信任架构（ZTA）要求对用户、设备和活跃会话进行持续验证以强制最小权限访问。然而现有的大多数访问控制方法只在初始授权时评估信任，导致活跃会话容易受到认证后网络攻击，如设备姿态漂移、凭据克隆、内部命令注入和传感器遥测伪造。本文在作者先前提出的 Agentic-ZTA 框架基础上，提出了一种基于检索增强生成（RAG）的多智能体架构，用于持续网络攻击检测与自主威胁缓解。一个中央策略引擎（Policy Engine, PE）智能体编排专门的核心与支持型 LLM 智能体，持续监控实时会话遥测，检索相关安全策略、系统日志和网络威胁情报（CTI），并通过置信度加权的信任算法融合风险评估以触发自动化遏制动作。在五区战场物联网（IoBT）联盟测试台上，针对四种 MITRE ATT&CK 映射的认证后攻击场景，Agentic-ZTA 实现了 95.7% 的整体检测准确率、94.9% 精确率、97.7% 召回率和 96.2% F1 分数，误报率仅 6.9%。

### 核心要点提炼
- **研究背景**：零信任架构强调"永不信任、持续验证"，但主流方案仅在认证时刻评估信任，认证后的活跃会话缺乏持续防护。
- **研究动机**：认证后攻击（姿态漂移、凭据克隆、命令注入、遥测伪造）难以被静态访问控制发现，需要持续的动态检测与响应。
- **核心方法**：RAG 支撑的多智能体架构，中央 Policy Engine 编排多个 LLM 智能体，融合置信度加权信任算法驱动自动遏制。
- **主要结果**：IoBT 五区测试台上 95.7% 检测准确率、96.2% F1，误报率 6.9%。
- **研究意义**：为"认证后防御"提供了可审计、自主化的多智能体零信任范式。

## 研究背景与动机

### 领域现状
零信任架构（ZTA）已成为现代企业、军事和关键基础设施安全的核心范式，其核心是持续验证身份、设备和会话。美国国防部等已将其列为强制标准。然而，绝大多数 ZTA 实现将信任评估集中在"初始授权"这一时间点。

### 现有方法的局限性
1. **只评估初始授权**：授权之后，活跃会话不再被持续校验，攻击者一旦通过认证即可长期潜伏。
2. **静态策略难以覆盖动态攻击**：基于规则的访问控制无法应对认证后攻击模式的快速演化。
3. **缺少自主响应能力**：检测到异常后仍依赖人工处置，响应滞后。

### 研究动机
将大语言模型智能体（LLM Agent）引入零信任架构，利用其理解、推理与检索能力，实现认证后阶段对活跃会话的**持续**、**自主**、**可审计**的检测与缓解。

## 研究问题

核心研究问题：**如何在零信任架构下，用多智能体 LLM 系统实现认证后（post-authentication）攻击的持续检测与自主缓解？**

具体子问题：
1. 如何设计一个可编排多个 LLM 智能体的策略引擎？
2. 如何利用 RAG 将安全策略、系统日志、CTI 等异构信息融合为可信的风险评估？
3. 如何将多源风险评估融合为自动化遏制决策？

## 方法概述

### 核心思想
用"中央策略引擎 + 多专用 LLM 智能体"的组合替代单一静态访问控制。每个智能体负责一类信号（会话遥测、策略检索、日志分析、威胁情报），由策略引擎用置信度加权的方式融合它们的判断，最终触发自动遏制。

### 方法框架

#### 整体架构

![[threat_model.png|600]]

> 图1：多智能体零信任框架的威胁模型与整体架构——中央 Policy Engine 编排多个核心/支持型 LLM 智能体，持续监控会话遥测并融合风险评估。

#### 各模块详细说明

**模块1：中央策略引擎（Policy Engine, PE）智能体**
- **功能**：编排、协调所有其他智能体，汇总风险评估并做出遏制决策。
- **输入**：各智能体输出的风险证据与置信度。
- **输出**：自动化的遏制动作（会话终止、权限收回等）。
- **关键技术**：置信度加权信任融合算法。

**模块2：核心 LLM 智能体**
- **功能**：分别负责实时会话遥测监控、安全策略检索、系统日志分析。
- **输入**：来自目标系统的动态遥测数据。
- **输出**：结构化的异常/风险信号。

**模块3：支持型智能体（RAG）**
- **功能**：检索网络威胁情报（CTI）、历史事件与策略库，为风险判断提供外部知识支撑。
- **关键技术**：检索增强生成（RAG），将检索到的安全知识与实时遥测结合。

### 关键创新
1. **认证后持续检测**：把零信任的验证从"初始授权"延伸到整个活跃会话生命周期。
2. **多智能体编排**：中央 PE 智能体协调异构 LLM 智能体，各司其职、可审计。
3. **置信度加权信任融合**：用可解释的信任算法融合多源风险信号，而非单一黑盒判断。

## 实验结果

### 实验设置
- **测试台**：五区战场物联网（IoBT）联盟测试台（![[IoBT_Testbed.png|400]]）。
- **攻击场景**：四种 MITRE ATT&CK 映射的认证后攻击——设备姿态漂移、凭据克隆、内部命令注入、传感器遥测伪造。
- **评估样本**：602 个评估样本。

### 主要结果
- **检测准确率**：95.7%
- **精确率（Precision）**：94.9%
- **召回率（Recall）**：97.7%
- **F1 分数**：96.2%
- **误报率（FPR）**：6.9%

![[performance_evaluation.jpg|600]]

> 图2：Agentic-ZTA 在不同攻击场景下的检测性能评估结果。

![[performance_evaluation_latency.png|500]]

> 图3：检测与响应的时延评估。

### 结果分析
该框架在保持较高召回率（97.7%）的同时控制住误报率（6.9%），说明多智能体 + 置信度加权融合在认证后攻击检测上具有较强的鲁棒性。相比单一静态访问控制，自主遏制动作显著缩短了从检测到响应的时延。

## 深度分析

### 研究价值
- **理论贡献**：将 LLM 多智能体范式引入零信任安全，提出了"认证后持续检测"这一被忽视但关键的问题。
- **实际应用**：可部署于军事 IoBT、企业零信任、关键基础设施等对安全要求高的场景。
- **领域影响**：为"AI 驱动的自主防御"提供了可复现的框架与评估基准。

### 优势
- 覆盖认证后阶段这一真实攻击面。
- 多智能体各司其职，可审计、可解释。
- 自主遏制动作减少人工响应滞后。

### 局限性
- 在 IoBT 测试台和仿真环境中评估，真实生产环境部署的泛化性待验证。
- 依赖 LLM 推理，存在延迟与推理成本问题。
- 仅覆盖四种攻击场景，攻击面覆盖有限。

### 适用场景
- 军事/联盟网络（IoBT）的持续安全监控。
- 企业零信任环境中的认证后异常检测与自主响应。

## 技术路线定位

本文属于 **LLM Agent × 网络安全** 交叉方向，延续作者此前的 Agentic-ZTA 工作，核心贡献在于把"多智能体 + RAG + 置信度加权信任融合"系统地引入认证后检测，属于该路线中"自主防御"这一子方向的关键节点。

## 未来工作建议
1. 扩展到更多 MITRE ATT&CK 攻击类别与真实生产数据。
2. 研究降低 LLM 推理延迟与成本的方法，满足实时防御需求。
3. 增强对未知攻击（zero-day）的泛化能力。

## 我的综合评价

### 价值评分
- **总体评分**：9.9/10（推荐评分）
- **创新性**：8/10 —— 多智能体+零信任的交叉应用有新意，但组件相对成熟。
- **技术质量**：8/10 —— 方法清晰，实验充分（602 样本、4 场景、多指标）。
- **实验充分性**：8/10 —— 有完整指标与多场景评估，但缺少与强基线的充分对比。
- **写作质量**：8/10 —— 结构清晰。
- **实用性**：9/10 —— 安全领域实际价值高。

### 突出亮点
- 认证后持续检测这一被忽视的问题定位。
- 置信度加权信任融合的可解释决策。
- IoBT 测试台上的扎实实验验证。

### 重点关注
- 多智能体编排与信任融合算法的具体实现。
- 自主遏制动作的触发机制与误报权衡。

## 我的笔记

%% 用户阅读后手动补充 %%

## 相关论文
- [[Agentic_Zero_Trust|Agentic-ZTA]] - 本文的前作，改进关系
- [[多智能体安全相关]] - 背景相关

## 外部资源
- [arXiv 论文页](https://arxiv.org/abs/2612.25038)
- [PDF](https://arxiv.org/pdf/2612.25038)
