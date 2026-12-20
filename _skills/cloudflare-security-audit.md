---
title: "cloudflare/security-audit-skill：发现者与验证者分离的零依赖代码安全审计 skill"
date: 2026-12-18
source: "Cloudflare"
src: "https://github.com/cloudflare/security-audit-skill"
risk: low
theme: [digital-team]
repo: "cloudflare/security-audit-skill"
stars: 57414
pushed: 2026-09-14
stats_at: 2026-11-03
stars_7d: 9155
tags: [开发, 安全审计, 代码审查, Cloudflare, Skill]
summary: "Cloudflare 官方开源的多子智能体代码安全审计 skill：按侦察、覆盖账本寻洞、独立验证（强制尝试推翻候选漏洞）与 JSON Schema 零依赖校验出报告，默认只给只读指导且严禁探测线上端点。"
---

**简介**：Cloudflare 官方开源的工程与代码安全审计 skill，通过多个相互隔离的子智能体依次执行代码库边界侦察、按覆盖率账本排查安全漏洞、独立复核验证，并最终生成经过严格 Schema 校验的结构化审计报告；同样适用于审查第三方开源 agent skill 的潜在风险。

**要点**：核心机制在于「发现者与验证者严格分离」——只认定真正跨越信任边界的实质性漏洞，每个候选发现必须移交全新的独立验证子智能体「尝试推翻（disprove）」，结论划分为 `confirmed`、`needs_validation` 与 `rejected` 三种状态；配备 `quick`、`standard`、`deep` 三档深度与预算上限，并内置零外部依赖的本地 Node 校验脚本核对发现条目与覆盖账本一致性；默认处于只读建议模式，仅在用户显式要求完整审计时才运行全流程，且强制要求若需运行目标代码必须在断网操作系统沙箱内进行。Apache-2.0 / MIT 开源许可。

**作者可信度**：高（Cloudflare 官方安全工程团队开源维护）。

**安全审查（七项客观事实，审查于 2026-10）**：① 隐藏指令——无任何商业推广、遥测或隐藏覆盖指令；② 外传——内置两个 `.cjs` 校验脚本仅读取本地审计产物文件，无任何网络请求，SKILL.md 明令禁止智能体探测线上生产端点；③ 越权——默认运行于低权限指导模式，要求审计临时产物写于目标仓库之外，且运行被审代码前必须确认具备 OS 级断网沙箱；④ 远程执行——无编码载荷、无 `curl|bash` 或动态远程拉取；⑤ 功能与描述完全一致；⑥ 供应链——校验脚本仅用 Node 标准库、零第三方依赖；⑦ 明令禁止智能体抓取或记录环境变量与密钥凭证。

**风险评级**：🟢 低（零外部依赖、无任何联网行为，且在规则层面主动约束了越权探测与凭证接触）。

> 安全审查基于审查时（2026-10）的源码与文档，使用前请再核一次。来源：[GitHub](https://github.com/cloudflare/security-audit-skill)。
