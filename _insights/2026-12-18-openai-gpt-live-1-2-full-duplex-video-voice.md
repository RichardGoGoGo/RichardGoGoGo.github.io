---
title: "OpenAI 发布实时多模态模型 GPT-Live-1.2：引入原生全双工实时视频与语音流，支持边看屏幕或镜头边同步对话打断"
date: 2026-12-18
icat: 模型
source: "OpenAI"
src: "https://openai.com/"
tags: [OpenAI, GPT-Live-1.2, 全双工视频, 实时语音, 多模态交互]
summary: "OpenAI 于 12 月 18 日推出新一代实时交互模型 GPT-Live-1.2（全面取代旧版高级语音模式）：首次实现原生全双工实时视频与语音同步流处理，可在连续读取手机摄像头或电脑共享屏幕画面的同时自然对话与随时打断而无需停顿截帧；音色库扩充至覆盖 11 种语言的 41 款声音，并在 API 中开放 speech_eagerness 开口积极度控制参数。"
sources:
  - { name: "OpenAI", url: "https://openai.com/", tier: official }
  - { name: "OpenAI Platform Docs", url: "https://platform.openai.com/docs/", tier: official }
reason: "全双工视频流消除了「先截图上传、停顿等理解、再开口回答」的割裂感，让实时屏幕设计评审、软件实操陪练与现场空间导览具备同步视听交互能力。"
topics: [OpenAI, 大模型, 音频与音乐]
weight: 4
editor_pick: true
---

OpenAI 于 2026 年 12 月 18 日正式发布实时音视频交互模型 `GPT-Live-1.2`，在客户端全面接替早期的 Advanced Voice Mode，并同步向开发者开放实时 API。此次升级的核心突破是引入原生全双工视频支持（Native Full-Duplex Video）：模型在维持低延迟双向语音通话的同时，可连续、无间断地处理来自智能手机摄像头或桌面屏幕共享的实时视频流，真正实现「边看、边听、边说」——当用户在屏幕上拖动设计图层或移动镜头展示实物时，模型无需暂停对话去处理静态快照，即可在半句话之间根据最新画面即时自我纠正或响应用户打断。在表现力与开发控制方面，GPT-Live-1.2 新增 15 款人声音色（总数达 41 款，覆盖 11 种语言及多地区口音），并在 API 中新增 `speech_eagerness` 参数，供开发者精确调节模型在实时协作场景中主动接话与等待停顿的灵敏度。

> 全双工视频流消除了「先截图上传、停顿等理解、再开口回答」的割裂感，让实时屏幕设计评审、软件实操陪练与现场空间导览具备同步视听交互能力。
