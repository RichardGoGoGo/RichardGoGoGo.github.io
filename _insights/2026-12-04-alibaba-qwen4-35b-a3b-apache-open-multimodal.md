---
title: "阿里巴巴以 Apache 2.0 协议开源 Qwen4-35B-A3B 多模态模型：35B 总参数仅激活 3B，混合线性注意力支撑百万上下文"
date: 2026-12-04
icat: 模型
source: "Qwen Team / Alibaba Cloud"
src: "https://huggingface.co/Qwen"
tags: [阿里巴巴, 通义千问, Qwen4-35B-A3B, 开源模型, Apache-2.0, 多模态模型]
summary: "阿里通义千问团队于 12 月 4 日以 Apache 2.0 许可证发布 Qwen 4 世代首款开源权重多模态模型 Qwen4-35B-A3B：采用总参数 350 亿、每 token 仅激活 30 亿参数的稀疏 MoE 架构，结合 Gated DeltaNet 线性注意力与稀疏注意力混合层，原生支持 100 万上下文及文本、图像与视频输入。"
sources:
  - { name: "Qwen Hugging Face", url: "https://huggingface.co/Qwen", tier: official }
  - { name: "Alibaba Cloud", url: "https://www.alibabacloud.com/", tier: official }
reason: "仅 3B 激活参数配合线性注意力大幅降低了百万上下文视频理解与本地编程智能体的显存占用，并以宽松的 Apache 2.0 协议向个人工作站开放。"
topics: [阿里巴巴, 大模型]
weight: 4
editor_pick: true
---

继 11 月中旬发布闭源商业旗舰 Qwen4-Max 后，阿里巴巴通义千问团队于 2026 年 12 月 4 日兑现中小尺寸开源承诺，以宽松的 Apache 2.0 协议正式开源 Qwen 4 家族首款开放权重多模态模型 Qwen4-35B-A3B。该模型采用高压缩比的稀疏混合专家（MoE）架构，总参数约为 350 亿，而单 token 推理仅需激活 30 亿（3B）参数；在注意力层设计上，模型以 Gated DeltaNet（线性注意力）与 Qwen Sparse Attention 组成的混合注意力机制取代传统全注意力块，并结合 N-gram 嵌入层大幅压缩长序列推理时的缓存体积。尽管激活参数极小，Qwen4-35B-A3B 依然保留了原生 100 万 token 上下文窗口以及文本、静态图像与长视频的多模态输入能力，既可在本地消费级设备上部署，也在各大第三方 API 平台上以低至每百万输入 token 约 0.06 美元的价格提供托管调用。

> 仅 3B 激活参数配合线性注意力大幅降低了百万上下文视频理解与本地编程智能体的显存占用，并以宽松的 Apache 2.0 协议向个人工作站开放。
