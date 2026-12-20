---
title: "ComfyUI 发布桌面端 Comfy Desktop v1.2 与 Comfy Cloud 自定义环境，并在 v0.46 新增视频去闪烁与拼接节点"
date: 2026-11-23
icat: 产品
source: "ComfyUI Blog"
src: "https://blog.comfy.org/"
tags: [ComfyUI, Comfy-Desktop, Comfy-Cloud, 视频工作流, 设计工具]
summary: "Comfy Org 于 11 月 23 日推出桌面客户端 Comfy Desktop v1.2（重构深色界面与模型断点续传下载），同时在 Comfy Cloud 上线自定义节点、模型与 LoRA 环境打包支持；内核同步更新至 v0.46，新增视频逐帧去闪烁（Video Deflicker）、多片段拼接、浮点帧率控制与全屏边界框编辑器。"
sources:
  - { name: "ComfyUI Blog", url: "https://blog.comfy.org/", tier: official }
  - { name: "ComfyUI GitHub Releases", url: "https://github.com/comfyanonymous/ComfyUI/releases", tier: official }
reason: "桌面端下载管理升级与云端自定义节点环境打通了「本地调工作流、云端租算力协作」的混合管线，而原生去闪烁与浮点帧率节点则补齐了 AI 视频后期合成的基础设施。"
topics: [ComfyUI, 视频生成, 设计工具]
weight: 4
editor_pick: true
---

Comfy Org 于 2026 年 11 月 23 日发布桌面应用程序 Comfy Desktop v1.2 及云端与内核系列更新。桌面端 Comfy Desktop v1.2 从早期的轻量启动器升级为完整工作台，采用全新深色界面设计，并大幅优化了大体积模型权重的下载速度与断点续传稳定性。云端方面，Comfy Cloud 正式支持运行自定义 ComfyUI 环境（Custom ComfyUI），允许团队将本地配置好的第三方自定义节点、私有检查点模型、LoRA 权重及 Python 依赖打包部署至云端指定 GPU 进行多人复用与协作。与此同时，ComfyUI 核心更新至 v0.46 版本，针对视频与局部编辑工作流新增了逐帧闪烁消除节点（Video Deflicker）、多格式视频片段无缝拼接节点（Concatenate Video）、支持 `FLOAT` 浮点数的精确帧率（FPS）参数控制以及全屏边界框（Bounding Boxes）交互编辑器。

> 桌面端下载管理升级与云端自定义节点环境打通了「本地调工作流、云端租算力协作」的混合管线，而原生去闪烁与浮点帧率节点则补齐了 AI 视频后期合成的基础设施。
