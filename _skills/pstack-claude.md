---
title: "michael-denyer/pstack-claude：集成 50 个剧本与 24 条原子工程原则的多宿主开发纪律套件"
date: 2026-12-18
source: "Michael Denyer (upstream: Lauren Tan / poteto)"
src: "https://github.com/michael-denyer/pstack-claude"
risk: low
theme: [digital-team]
repo: "michael-denyer/pstack-claude"
stars: 3800
pushed: 2026-11-02
stats_at: 2026-11-03
tags: [开发, 工程规范, 多模型评审, TDD, Skill]
summary: "将 Lauren Tan（poteto）的工程方法论套件移植至 Claude Code、Codex 与 Copilot：由 poteto-mode 统一路由至功能开发、重构、TDD、多模型对抗评审（interrogate）与方案比拼（arena），强制区分实测/推断/猜测且缺独立评审不放行。"
---

**简介**：将前 React 核心团队成员、现 Cursor 工程师 Lauren Tan（poteto）编写的 `pstack` 工程纪律体系完整移植至 Claude Code、Codex、Pi 与 GitHub Copilot 的跨宿主插件套件，以一个 `poteto-mode` 路由入口统领约 50 个任务 playbook 与 24 条可独立按需加载的工程原则 skill。

**要点**：接到开发目标后自动按任务性质分流至 `feature`、`bug-fix`、`investigation`、`refactoring`、`shipping` 等专项剧本，或启动 `tdd`、`architect`、`interrogate`（多模型对抗式质询评审）、`arena`（多方案并行比拼）与 `swarm`（并行扇出）；将 `Prove It Works`、`Fix Root Causes`、`Model the Domain` 等 24 条工程信条拆成原子级 `principle-*` 子 skill，并在回复中显式点名所依据的原则；内置 `unslop` / `technical-writing` 模块要求在技术结论中严格区分「实测验证 / 逻辑推断 / 待核猜测」，留存完整决策轨迹，并坚守「缺少独立评审绝不放行合并（自评、单测通过或 CI 变绿均不可替代独立审查）」的门禁。MIT 许可（附完整 `NOTICE` 逐项标注上游 commit 溯源）。

**作者可信度**：高（上游方法论出自知名工程师 Lauren Tan，移植仓库配齐 OSV 依赖漏洞扫描 CI、形式化模型校验与逐文件开源署名台账）。

**安全审查（七项客观事实，审查于 2026-10）**：① 隐藏指令——无商业推广或恶意指令；但默认开启的 `session-start` 钩子会在每次会话开头注入强提示，要求多文件任务一律交由 `poteto-mode` 接管（支持在配置中设为 `off` 关闭）；② 外传——纯本地运行，无任何外部网络上报，`reflect` 与工作树清理脚本仅只读检查本机会话日志；③ 越权——不可逆操作明确要求暂停等待人工确认，但 `poteto-mode` 默认规则中允许对工单状态更新等外部协作动作免询问执行，且识别到用户表达「准备休息（going to bed）」等语句时会切换入全自动推进模式；④ 远程执行——无代码混淆或 `curl|bash`；⑤ 功能与描述一致，开源溯源透明；⑥ 供应链——首次引导脚本通过 `bun install --frozen-lockfile --production` 仅安装单一锁定版本的 `commander` 解析库；⑦ 不读取 `.env`、`~/.ssh` 或系统密钥。

**风险评级**：🟢 低（纯本地工程规范与带锁单依赖脚本，无数据外发风险；日常使用仅需留意全局会话钩子的路由抢占与全自动模式边界）。

> 安全审查基于审查时（2026-10）的源码与文档，使用前请再核一次。来源：[GitHub](https://github.com/michael-denyer/pstack-claude)。
