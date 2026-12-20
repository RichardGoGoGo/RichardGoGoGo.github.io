---
title: "MiniMax 发布 2.74 万亿参数多模态旗舰模型 MiniMax M4：结合稀疏注意力 MSA2 与 SSD 缓存卸载支撑百万上下文推理"
date: 2026-12-03
icat: 模型
source: "MiniMax"
src: "https://www.minimaxi.com/"
tags: [MiniMax, MiniMax-M4, MoE, 稀疏注意力, 多模态模型, 大模型]
summary: "MiniMax 于 12 月 3 日在 API 与 MiniMax Code 上线新一代旗舰混合专家模型 MiniMax M4：总参数规模达 2.74 万亿、单 token 激活 660 亿参数，采用自研稀疏注意力 MSA2 与 MFlashKV 内存卸载技术，支持 100 万 token 文本、视觉与音频联合推理，API 定价低至每百万 token 输入 $0.80、输出 $3.10。"
sources:
  - { name: "MiniMax 开放平台", url: "https://www.minimaxi.com/", tier: official }
  - { name: "Vals.ai", url: "https://www.vals.ai/", tier: media }
reason: "通过稀疏注意力与 KV 缓存向 SSD 卸载的架构创新，在近 3 万亿参数规模上将百万级多模态长上下文 API 输入成本控制在 1 美元以内。"
topics: [大模型]
weight: 3
---

MiniMax 于 2026 年 12 月 3 日发布其第四代旗舰多模态基础模型 MiniMax M4（及高速变体 M4-Highspeed）。该模型采用大规模混合专家（MoE）架构，总参数量达 2.74 万亿（2.74T），每 token 推理激活 660 亿（66B）参数，原生支持 100 万 token 上下文窗口内的文本、图像视觉与音频信号联合理解与推理。为解决超长多模态上下文带来的显存瓶颈，MiniMax M4 引入了自研的第二代稀疏注意力机制（MSA2）以及 MFlashKV 缓存管理系统，支持将历史 KV-Cache 数据块高效卸载至高速固态硬盘（SSD），大幅削减了单 token 显存开销。MiniMax M4 率先通过 MiniMax API、M Plan 与 MiniMax Code 对外提供服务，定价为每百万输入 token 0.80 美元、每百万输出 token 3.10 美元。

> 通过稀疏注意力与 KV 缓存向 SSD 卸载的架构创新，在近 3 万亿参数规模上将百万级多模态长上下文 API 输入成本控制在 1 美元以内。
