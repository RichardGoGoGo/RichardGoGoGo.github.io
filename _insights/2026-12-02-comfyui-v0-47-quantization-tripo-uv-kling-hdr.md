---
title: "ComfyUI 发布 v0.47：引入 w3/w5 低显存视频模型量化与小波色彩校正，合作节点接入 Tripo 智能 UV 与 Kling 4K HDR"
date: 2026-12-02
icat: 产品
source: "ComfyUI"
src: "https://github.com/comfyanonymous/ComfyUI/releases"
tags: [ComfyUI, 模型量化, Tripo, Kling-4.0, 3D工作流]
summary: "ComfyUI 于 12 月初更新至 v0.47 版本，新增 w3/w5 低比特权重量化支持，使大型本地视频与扩散模型可在 16GB 显存消费级显卡上流畅运行，并加入基于小波变换的放大偏色修复方法；Partner Nodes 同步接入 Tripo 3D 网格智能 UV 展开、可灵 Kling 4.0 4K HDR 视频输出与字节跳动 Seed Audio 1.5。"
sources:
  - { name: "ComfyUI GitHub Releases", url: "https://github.com/comfyanonymous/ComfyUI/releases", tier: official }
  - { name: "ComfyUI Blog", url: "https://blog.comfy.org/", tier: official }
reason: "w3/w5 量化进一步压低了本地运行重型视频生成模型的显存门槛，而 Tripo 智能 UV 展开节点的加入则让生成式 3D 网格在节点流中直接具备贴图烘焙与引擎导入条件。"
topics: [ComfyUI, 视频生成, 3D 与世界模型]
weight: 3
---

开源节点式工作流平台 ComfyUI 于 2026 年 12 月 2 日前后发布 v0.47 版本，围绕低显存本地推理优化与跨模态合作节点进行了大幅扩充。在本地推理底层，v0.47 引入了 `w3` 与 `w5` 权重量化加载支持，有效压缩了大参数视频生成与扩散模型在采样时的显存占用，使 16GB 显存级别的消费级 GPU 能够本地运行以往需工作站显卡承载的工作流；同时新增了基于小波分解的「Transfer Color」色彩传递机制，解决了高倍率图像与视频超分放大时常见的色调漂移问题。在官方合作节点（Partner Nodes）生态方面，本版本新增了面向三维资产管线的 Tripo Smart UV 智能网格自动展 UV 节点、支持 4K HDR 高动态范围视频输出的可灵 Kling 4.0 节点、字节跳动 Seed Audio 1.5 音频节点以及新版 Ideogram 图像节点。

> w3/w5 量化进一步压低了本地运行重型视频生成模型的显存门槛，而 Tripo 智能 UV 展开节点的加入则让生成式 3D 网格在节点流中直接具备贴图烘焙与引擎导入条件。
