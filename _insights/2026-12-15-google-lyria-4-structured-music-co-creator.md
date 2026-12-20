---
title: "Google 发布音乐协同创作模型 Lyria 4：先规划分段曲式大纲再合成 5 分钟 48kHz 立体声，支持分轨替换与保旋律跨语种译词"
date: 2026-12-15
icat: 模型
source: "Google Blog"
src: "https://blog.google/technology/ai/"
tags: [Google, Lyria-4, AI音乐, 分轨编辑, 音频与音乐]
summary: "Google 于 12 月 15 日在 Google Flow Music、Gemini API、AI Studio 与 YouTube 上线新一代音乐生成与编辑模型 Lyria 4：在合成音频前先输出带时间戳与 BPM 的曲式编曲大纲，支持生成最长 5 分钟 48kHz 立体声完整曲目；用户可参考哼唱或音频片段，对单一段落局部重编、单独抽换乐器或人声分轨（Stems），并在保留原曲旋律与歌手音色的前提下跨英、日、法、西等多语种转译演唱歌词，API 定价为每首 $0.10。"
sources:
  - { name: "Google Blog", url: "https://blog.google/technology/ai/", tier: official }
  - { name: "Google AI for Developers", url: "https://ai.google.dev/", tier: official }
reason: "把 AI 音乐从「抽卡式整首重生成」推进到「先审曲式结构图、再做局部段落与乐器分轨精修」的录音室协同流程，并解决了多语种配乐本地化中保留原旋律与声线的痛点。"
topics: [Google, 音频与音乐]
weight: 5
pinned: true
pin_until: 2026-12-28
editor_pick: true
---

Google 于 2026 年 12 月 15 日正式发布第四代音乐生成与协同制作模型 Lyria 4，上线 Google Flow Music、Gemini API、Google AI Studio、YouTube（Dream Track）以及 Gemini 应用预览版。Lyria 4 定位为录音室级别的编曲协作者，打破了以往单次文本直出音频的「黑盒」模式：在正式合成声音前，模型会先生成一份结构化曲式方案（Structured Song Plan），按时间戳清晰列出前奏、主歌、副歌、桥段与尾奏的速度（BPM）、配器编制、曲风走向及歌词供创作者审阅调整。音频规格上，模型支持结合 5 至 20 秒的参考音频、人声哼唱旋律或干声采样，输出时长 45 秒至 5 分钟不等的 48 kHz 高保真立体声音乐。在后期精修阶段，创作者无需推倒重来即可单独重绘某一个小节、替换特定乐器或人声分轨（Stems）、切换流派编曲，甚至将歌词在英语、日语、法语、西班牙语、意大利语和葡萄牙语之间直接转译重唱，同时保持原有旋律线条与演唱者音色一致。Gemini API 中的调用定价为每首生成曲目 0.10 美元。

> 把 AI 音乐从「抽卡式整首重生成」推进到「先审曲式结构图、再做局部段落与乐器分轨精修」的录音室协同流程，并解决了多语种配乐本地化中保留原旋律与声线的痛点。
