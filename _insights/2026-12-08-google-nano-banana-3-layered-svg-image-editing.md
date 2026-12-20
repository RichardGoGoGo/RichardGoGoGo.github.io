---
title: "Google 发布图像生成与编辑模型 Nano Banana 3：支持平涂图自动拆分层、透明通道直出、精准色值字体与分层可编辑 SVG"
date: 2026-12-08
icat: 模型
source: "Google Blog"
src: "https://blog.google/products/gemini/"
tags: [Google, Nano-Banana-3, 图层拆分, SVG, 图像编辑, 设计工具]
summary: "Google 于 12 月 8 日在 Gemini 应用、Google Flow、AI Studio、Vertex AI 与 Antigravity 中全面上线新一代图像模型 Nano Banana 3：支持将单张平面图像自动分离并补全为背景、主体、图形与文字等独立图层，原生输出带 Alpha 透明通道的 PNG，支持多达 14 张参考图锁定一致性，并在提示词与 API 中提供精确 HEX 色值、指定字体名称及含实时可编辑文本的分层 SVG 导出。"
sources:
  - { name: "Google Blog", url: "https://blog.google/products/gemini/", tier: official }
  - { name: "Google Antigravity", url: "https://antigravity.google/", tier: official }
reason: "将平面栅格图逆向拆解为背景自动补全的独立图层，并把品牌设计所需的精确 HEX 色值、具名排版字体与带实时文本的分层 SVG 原生纳入图像基础模型。"
topics: [Google, 图像生成, 设计工具]
weight: 5
editor_pick: true
---

Google 于 2026 年 12 月 8 日正式推出 Gemini 生态的新一代专业图像生成与结构化编辑模型 Nano Banana 3，同步覆盖 Gemini 应用、Google Flow 创意工具、Google AI Studio、Vertex AI 以及 Google Antigravity 开发环境。相比传统单次文生图模型，Nano Banana 3 围绕生产级设计工作流引入了四项关键能力：第一是自动图层拆解（Layer Decomposition），可将单张扁平图像自动分离为主体、装饰图形、文字与自动无缝补全后的背景图层；第二是原生 Alpha 透明背景直出，便于直接导出免抠图的产品摄影、贴纸与 UI 图标资产；第三是高稳定性局部编辑与多图参考，支持通过文字、手绘草图、标注或蒙版仅修改特定表面材质与局部元素，并可同时输入最多 14 张参考图像以维持多轮迭代中的角色与商品外观一致；第四是品牌级字体与色彩控制，用户可在提示词中强制指定精确的十六进制 HEX 色值与字体名称，开发者还可通过 API 直接输出带有实时可编辑文本（Live Text）和动态阴影反射效果的分层 SVG 矢量文件。

> 将平面栅格图逆向拆解为背景自动补全的独立图层，并把品牌设计所需的精确 HEX 色值、具名排版字体与带实时文本的分层 SVG 原生纳入图像基础模型。
