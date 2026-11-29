[English](README.md) · **简体中文** · [繁體中文](README.zh-TW.md)

<div align="center">

# shumoskill · 国赛 CUMCM A/B/C 题工作流 Skill

**把 72 小时的全国大学生数学建模竞赛组织成 10 个可恢复、可检查的阶段**

[![License](https://img.shields.io/badge/license-MIT-22c55e)](./LICENSE)
![Version](https://img.shields.io/badge/version-6.1-6f42c1)
![Contest](https://img.shields.io/badge/CUMCM-A%20%2F%20B%20%2F%20C-f97316)
![Rules](https://img.shields.io/badge/rules-2026%20baseline-0ea5e9)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Agents](https://img.shields.io/badge/Claude%20Code%20·%20Codex-supported-D97757)

</div>

---

## 简介

`cumcm-abc` 是面向**全国大学生数学建模竞赛（CUMCM）本科组 A/B/C 题**的 Agent Skill，支持 Claude Code 与 Codex。它不是一次性生成整篇论文的提示词，而是一套工作流：把选题、拆题、建模、求解、稳健性分析、论文装配和提交终审组织成 10 个阶段，用一份共享决策日志保存项目状态，让队员轮换、工具切换后仍能沿同一条主线继续。

**与上游的关系**：工作流骨架来自 [`handsomeZR-netizen/mathmodel-skill`](https://github.com/handsomeZR-netizen/mathmodel-skill)（MIT）。本仓库**只做国赛 ABC 题**，删除了美赛和电工杯部分，并**重做了全部经验数据层**。美赛版见 [`zhy-ai0626/meisai_skill`](https://github.com/zhy-ai0626/meisai_skill)。

## 相对上游的改进

| 方面 | 上游 | 本仓库 |
|---|---|---|
| 经验语料 | 91 份论文，59 份可提取文本 | **112 篇 ABC 题论文（44 篇官方展示 + 68 篇社区），2020–2025** |
| 官方讲评 | 无 | **18 份官方讲评全文**（约 42 万字），反模式条目都能追溯到命题人原话 |
| 规则基线 | 2025 版，正文“限 30 页” | **2026 规则 + 2026 AI 使用规定**，修正为官方的“尽量 20 页以内” |
| 反模式 | 42 条 | **66 条**（新增 24 条国赛专项，每条附官方原文或演练实测出处） |
| 图表 | — | 中文字体、灰度打印可读的色板、按题型的范例图、可编辑 pptx 技术路线图 |
| 评分表 | 散在多处、维度名不一致 | `config/rubric.json` 作为唯一数据源，文档表格自动生成并校验 |

## 它解决什么问题

数学建模比赛很少因为“缺一个更聪明的回答”而失败，更常见的是：

- 模型换了，摘要还没更新；第二问重新求解后，第三问仍在引用旧结果
- 关键假设只存在于聊天记录里
- 直到提交前才发现页数、匿名或 AI 使用声明不符合要求
- 图表呈现不清楚——2022A 官方讲评列出的 9 条评阅问题中，5 条与建模无关，而是“结果呈现与分析”

本 Skill 的做法：

- **共享决策日志** `state/decision_log.json`：记录选题、候选模型与淘汰理由、假设与符号、各阶段评分、规则核对和 AI 使用台账
- **阶段评分**：最低分和加权均分同时检查，关键维度不能被平均数掩盖；某一问失败时只回修该问（`refine_partial`）
- **确定性脚本**：评分重算、模板装配、环境诊断、AI 披露生成、合规检查由脚本完成，模型只负责需要判断的部分
- **问答式交互**：团队只需回答编号选项，不必手写命令或 JSON

## 10 个阶段

| 阶段 | 任务 | 关键产物 |
|---:|---|---|
| 0 | 团队启动与资料预扫 | 角色、时限、环境、2026 规则基线 |
| 1 | 多题比较与选题 | 选择理由、放弃项、题型判断 |
| 2 | 问题拆解 | 子问、变量、约束、依赖图 |
| 3 | 模型选型 | 候选模型、证据与淘汰理由 |
| 4 | 假设与符号 | 假设表、符号表、术语表 |
| 5 | 逐问求解 Q1…Qn | 模型、代码、结果、图表，逐问评分 |
| 6 | 稳健性分析 | 灵敏度、稳健区间、失败边界 |
| 7 | 模型评价 | 优点、局限、改进方向 |
| 8 | 论文装配 | Markdown 章节 → XeLaTeX PDF、AI 使用台账 |
| 9 | 提交前终审 | 合规门、证据链检查、多视角评审 |

三种反馈模式共用同一流程：`fast`（快速试跑）、`standard`（默认）、`championship`（终稿深度评审）。

## 快速开始

需要 Python ≥ 3.10、Pandoc、TeX Live 或 MiKTeX（含 ctex，使用 XeLaTeX 编译）。

```bash
# Claude Code
git clone https://github.com/zhy-ai0626/shumoskill ~/.claude/skills/cumcm-abc
python ~/.claude/skills/cumcm-abc/scripts/doctor.py

# Codex
git clone https://github.com/zhy-ai0626/shumoskill ~/.agents/skills/cumcm-abc
```

`doctor.py` 会真正编译一次测试文档、并给提交检查脚本喂入有问题的样例，确认工具链可用，而不只是检查文件是否存在。

在比赛目录中启动 Agent，说：

```text
开始建模。三道题在 problems/ 下，我们 3 人……
```

**不装 Skill 也能用**：`kit/` 是一套独立交付包——

| 文件 | 用途 |
|---|---|
| `kit/0_开赛操作手册.md` | 开赛当天的完整操作清单 |
| `kit/2_提示词模板.md` | 按阶段的独立提示词，另有按题型深挖的 5 条 |
| `kit/3_LaTeX模板/` | 论文模板（`xelatex` 编译两遍）与 AI 工具使用详情模板 |
| `kit/4_知识点总结_题型与模型.md` | 判题型 → 选方法速查、近五年逐题实况、一等奖量化画像 |
| `kit/5_算法讲解手册.md` | 57 个国赛真实出现过的算法，每个按“何时用 / 核心 / 参数与坑 / 出处 / 代码骨架 / 何时别用”讲解 |

## 项目结构

```text
shumoskill/
├── SKILL.md                  # 入口：触发边界、阶段加载、收敛准则
├── AGENTS.md                 # Codex 项目指导
├── references/               # 10 个阶段文档、4 层反馈、评分说明、模型目录
├── competitions/cumcm/       # 国赛层：2026 规则、反模式、摘要写法、实证分位、题型与算法对照
├── config/                   # rubric.json（评分表唯一数据源）、维度权重
├── scripts/                  # doctor、渲染、合规 / 数值 / 图表 / 自检门、AI 披露、评分
├── templates/latex/cumcm/    # 原创 ctexart 论文模板
├── templates/shared/         # 决策日志、AI 台账、假设表、符号表、代码起手式
├── figures/                  # 绘图样式、范例图库、起手式、pptx 流程图
├── code-templates/           # 30 个算法模板（Python / MATLAB）+ 12 个 playbook
├── assets/official/          # 官方原件：2026 参赛规则、论文格式规范、AI 使用规定
├── kit/                      # 不装 Skill 时使用的交付包
└── tests/
```

## 边界与可信度

- **当届官方通知与题目要求永远优先**。仓库保存的是最近一次核对的规则基线。
- 经验分位只用于提示“这篇是否明显异常”，**不是评分线，也不预测获奖**。
- 蒸馏文档来自 OCR：文字结论可信，但**公式不能直接引用**，需回原 PDF 核对。
- 官方讲评全文和优秀论文原件体积大、版权属于原作者，不随仓库分发。
- AI 生成的公式、代码、事实和引用必须由团队复核；按 2026 规定，用了 AI 需要在参考文献前声明，并提交 `AI工具使用详情.pdf`。

## 致谢与许可证

- 工作流骨架：[handsomeZR-netizen/mathmodel-skill](https://github.com/handsomeZR-netizen/mathmodel-skill)（MIT）
- 算法模板：[Lupynow/math-modeling-skills](https://github.com/Lupynow/math-modeling-skills)（MIT）

MIT，见 [LICENSE](LICENSE)。第三方来源与边界见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
