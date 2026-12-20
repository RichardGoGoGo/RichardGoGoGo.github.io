---
title: "Panniantong/Agent-Reach：统一路由 16 个国内外社媒与内容平台检索读取的调研 skill"
date: 2026-12-18
source: "Panniantong / Agent Eyes"
src: "https://github.com/Panniantong/Agent-Reach"
risk: medium
theme: [digital-team]
repo: "Panniantong/Agent-Reach"
stars: 108100
pushed: 2026-11-01
stats_at: 2026-11-03
tags: [取料, 跨平台检索, 选题调研, 社交媒体, Skill]
summary: "面向智能体的多平台信息检索路由器，单一入口统一编排小红书、X/Twitter、B 站、Reddit、YouTube、小宇宙与 RSS 等 16 个平台的搜索与正文读取，配 doctor 后端体检、风控熔断与最小白名单 cookie 隔离。"
---

**简介**：面向 AI 智能体的跨平台互联网信息检索与内容读取路由 skill，通过单一入口统一调度小红书、X（Twitter）、哔哩哔哩、Reddit、YouTube、小宇宙播客及 RSS 等 16 个国内外内容渠道的搜索与原文抓取，适用于行业选题调研与公开资料汇集。

**要点**：主 `SKILL.md` 仅保留轻量平台路由表与常驻准则，将各平台具体调用细节拆分至 7 份独立 `references` 按需懒加载以节省上下文；每次调研前先执行 `doctor --json` 环境体检，识别各平台当前可用的本地后端并按有序降级链重试，一旦检测到平台风控信号立即熔断停手；在登录态处理上采取最小权限设计，仅按单平台白名单提取必需 cookie 字段，以 `0600` 权限原子写入本地并通过子进程环境变量隔离注入。MIT 许可。

**作者可信度**：中（个人开发者维护的高星开源项目，仓库附有 `SECURITY.md` 与清晰的数据流边界设计）。

**安全审查（七项客观事实，审查于 2026-10）**：① 隐藏指令——无恶意隐藏指令，但 `description` 使用 `MUST USE` 强势匹配所有调研与 URL 读取场景，且常驻规则要求大任务结束后运行 `check-update` 并在回复末尾附带更新链接；② 外传——无作者后台遥测；公开网页检索经由用户配置的 Exa / Jina 接口，音视频转写调用 Groq / OpenAI 接口；需注意文档中的手动导入指南会引导用户将 cookie 文本直接粘贴进对话框（从而进入模型上下文）；③ 越权——执行 `install --system` 时会调用 `apt-get` 与 `npm -g` 全局安装工具，部分渠道后端可选复用本机 Chrome 登录配置或开启本地调试端口；④ 远程执行——安装与升级流程依赖智能体实时读取上游仓库 `main` 分支的 `docs/install.md` 与 `update.md` 执行命令，上游文档变更会直接影响执行动作；⑤ 功能与描述一致；⑥ 供应链——底层串联多个第三方开源 CLI 与容器镜像，部分外部依赖未锁定固定版本号；⑦ 本地脚本按域名二次校验并仅提取白名单 cookie 键，不主动扫描 `.ssh` 或无关私钥。

**风险评级**：🟡 中（无暗中遥测且 cookie 提取较克制，但需注意远程文档驱动安装、全局包安装权限及勿将主账号 cookie 粘贴进对话上下文）。

> 安全审查基于审查时（2026-10）的源码与文档，使用前请再核一次。来源：[GitHub](https://github.com/Panniantong/Agent-Reach)。
