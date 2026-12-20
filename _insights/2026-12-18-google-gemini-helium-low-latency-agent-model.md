---
title: "Google 发布高效率低延迟模型 Gemini Helium：接替 Hydrogen 面向高频前端迭代与并行子智能体，输出 token 精简逾 40%"
date: 2026-12-18
icat: 模型
source: "Google Blog"
src: "https://blog.google/technology/ai/"
tags: [Google, Gemini-Helium, 编程智能体, 低延迟, 大模型]
summary: "Google 于 12 月 18 日发布新一代轻量高吞吐模型 Gemini Helium，作为 Gemini Hydrogen 的升级继任者同步上线 Gemini 应用、API、AI Studio 与 Antigravity；支持 100 万 token 上下文窗口，在保持前沿编程与工具调用基准得分的同时将冗余输出 token 消耗削减超过 40%，API 定价维持每百万 token 输入 $1.50、输出 $7.50。"
sources:
  - { name: "Google Blog", url: "https://blog.google/technology/ai/", tier: official }
  - { name: "Google Antigravity", url: "https://antigravity.google/", tier: official }
reason: "在维持单价不变的前提下将输出 token 量压缩逾四成，相当于直接缩短了交互原型实时改稿与多子智能体并行扇出时的端到端等待耗时与实际账单。"
topics: [Google, 大模型, 智能体与工作流]
weight: 3
---

Google 于 2026 年 12 月 18 日推出新一代高效率、低延迟多模态主力模型 Gemini Helium，正式接棒 11 月发布的 Gemini 4 Hydrogen，在全球范围内上线 Gemini 应用、Gemini API、Google AI Studio 与 Google Antigravity 开发环境。Gemini Helium 专为实时代码库高频迭代、交互式 UI 快速改稿以及大规模并行子智能体（Subagents）执行场景打造，配备 100 万 token 上下文窗口。据 Google 官方公布的评测数据，Gemini Helium 在对齐旗舰级代码与工具调用智能基准的同时，大幅优化了推理与表达紧凑度，完成同等开发任务所需的输出 token 数量较前代减少超过 40%，从而显著提升了实际响应吞吐率。API 定价维持平坦费率不变，为每百万输入 token 1.50 美元、每百万输出 token 7.50 美元；Google 同月亦对云端模型路由进行了梳理，将早期 `gemini-4-argon` 请求平滑整合至 `gemini-4-carbon` 旗舰架构体系。

> 在维持单价不变的前提下将输出 token 量压缩逾四成，相当于直接缩短了交互原型实时改稿与多子智能体并行扇出时的端到端等待耗时与实际账单。
