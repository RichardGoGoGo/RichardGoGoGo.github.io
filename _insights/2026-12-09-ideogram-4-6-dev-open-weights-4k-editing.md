---
title: "Ideogram 开放 9.3B 图像生成与精准编辑模型 Ideogram 4.6 Dev 权重：融合 Qwen3-VL，单卡 24GB 可跑原生 4K 局部改图"
date: 2026-12-09
icat: 模型
source: "Ideogram / Hugging Face"
src: "https://huggingface.co/ideogram-ai"
tags: [Ideogram, Ideogram-4.6-Dev, 开源权重, 图像编辑, ComfyUI]
summary: "Ideogram 于 12 月 9 日在 Hugging Face 与 GitHub 发布开放权重图像生成与编辑模型 Ideogram 4.6 Dev：采用 93 亿参数单流扩散 Transformer（DiT）架构并内嵌 Qwen3-VL-8B 视觉语言编码器，支持最高 4096×4096 原生分辨率生成与低像素漂移的多轮自然语言局部改图，提供 fp8/nf4/GGUF 量化版本可在单张 24GB 及中端显卡与 ComfyUI 本地运行，年营收百万美元以下主体可免费商用。"
sources:
  - { name: "Ideogram", url: "https://ideogram.ai/", tier: official }
  - { name: "Hugging Face Ideogram", url: "https://huggingface.co/ideogram-ai", tier: official }
reason: "擅长文字排版与局部改图的 Ideogram 首次将 9.3B 原生 4K 双功能模型开放本地权重并向中小团队免授权费，填补了消费级单卡运行高精字体排版与无痕局部编辑的空白。"
topics: [图像生成, 设计工具]
weight: 4
editor_pick: true
---

继 11 月上线云端版 Ideogram 4.6 后，Ideogram 于 2026 年 12 月 9 日在 Hugging Face 与 GitHub 正式发布开放权重版本 Ideogram 4.6 Dev。技术架构上，该模型采用 93 亿参数（9.3B）的全单流扩散 Transformer（Single-Stream DiT）设计，并将 `Qwen3-VL-8B-Instruct` 视觉语言模型直接融合进 Transformer 层作为多尺度语义与构图编码器。能力方面，Ideogram 4.6 Dev 原生支持最高 4096×4096（4K）分辨率输出，除延续 Ideogram 在平面海报文字排版上的优势外，重点强化了精准局部编辑（Precision Image Editing）——用户可通过自然语言指令或参考图像修改特定服饰色彩、表面材质或画面文字，同时最大限度抑制非编辑区域的像素漂移。官方同步提供了全精度、8-bit（`fp8`）与 4-bit（`nf4`）量化权重并兼容 Hugging Face Diffusers 与 ComfyUI（社区亦迅速推出低至 3.6GB–8GB 的 GGUF 量化包），可在单张 24GB 乃至更低显存的消费级显卡上流畅运行；许可证对个人及年营收低于 100 万美元的企业免费开放商业使用。

> 擅长文字排版与局部改图的 Ideogram 首次将 9.3B 原生 4K 双功能模型开放本地权重并向中小团队免授权费，填补了消费级单卡运行高精字体排版与无痕局部编辑的空白。
