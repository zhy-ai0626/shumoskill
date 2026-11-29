**English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

<div align="center">

# shumoskill · CUMCM Problems A/B/C Workflow Skill

**Organizes the 72-hour China Undergraduate Mathematical Contest in Modeling into 10 resumable, checkable stages**

[![License](https://img.shields.io/badge/license-MIT-22c55e)](./LICENSE)
![Version](https://img.shields.io/badge/version-6.1-6f42c1)
![Contest](https://img.shields.io/badge/CUMCM-A%20%2F%20B%20%2F%20C-f97316)
![Rules](https://img.shields.io/badge/rules-2026%20baseline-0ea5e9)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Agents](https://img.shields.io/badge/Claude%20Code%20·%20Codex-supported-D97757)

</div>

---

## Overview

`cumcm-abc` is an Agent Skill for **problems A, B and C (undergraduate track) of the China Undergraduate Mathematical Contest in Modeling (CUMCM)**, supporting Claude Code and Codex. It is not a prompt that writes the whole paper in one go; it is a workflow that organizes problem selection, decomposition, modeling, solving, robustness analysis, paper assembly and final review into 10 stages. A shared decision log keeps the project state, so work can continue on the same track when teammates rotate or the team switches tools.

The skill, its documents and the generated paper are in Chinese, matching the contest.

**Relation to upstream**: the workflow skeleton comes from [`handsomeZR-netizen/mathmodel-skill`](https://github.com/handsomeZR-netizen/mathmodel-skill) (MIT). This repository **covers CUMCM A/B/C only** — the MCM/ICM and Diangong Cup parts are removed — and **rebuilds the entire empirical layer**. For MCM/ICM see [`zhy-ai0626/meisai_skill`](https://github.com/zhy-ai0626/meisai_skill).

## Improvements Over Upstream

| Area | Upstream | This repository |
|---|---|---|
| Paper corpus | 91 papers, 59 with extractable text | **112 A/B/C papers (44 officially showcased + 68 community), 2020–2025** |
| Official commentary | None | **18 full official commentaries** (~420k Chinese characters); every anti-pattern traces back to the problem setters' own words |
| Rules baseline | 2025, "30-page limit" | **2026 rules + 2026 AI usage rules**, corrected to the official "within 20 pages where possible" |
| Anti-patterns | 42 | **66** (24 new CUMCM-specific items, each with an official quote or a rehearsal-tested source) |
| Figures | — | Chinese fonts, grayscale-safe palette, example figures per problem type, editable pptx roadmap diagrams |
| Rubric | Scattered across files with mismatched dimension names | `config/rubric.json` as the single source of truth; doc tables are generated and validated |

## What It Solves

Modeling teams rarely fail for lack of "a smarter answer". More often:

- The model changed but the abstract didn't; Q2 was re-solved but Q3 still cites the old result
- Key assumptions exist only in chat history
- Page count, anonymity or the AI usage statement turns out wrong right before submission
- Results are poorly presented — in the official 2022A commentary, 5 of the 9 grading issues had nothing to do with modeling and were about "presenting and analyzing results"

What the skill does:

- **Shared decision log** `state/decision_log.json`: problem choice, candidate models and why they were dropped, assumptions and notation, per-stage scores, rule checks and an AI usage ledger
- **Stage scoring**: checks both the minimum and the weighted average, so a weak key dimension can't hide behind the mean; if one sub-question fails, only that one is reworked (`refine_partial`)
- **Deterministic scripts**: score recomputation, template assembly, environment diagnosis, AI disclosure and compliance checks are done by scripts; the model only handles judgment calls
- **Q&A interaction**: the team answers numbered options instead of typing commands or JSON

## 10 Stages

| Stage | Task | Key outputs |
|---:|---|---|
| 0 | Kickoff and material scan | Roles, deadlines, environment, 2026 rules baseline |
| 1 | Compare problems and choose | Rationale, rejected options, problem type |
| 2 | Decomposition | Sub-questions, variables, constraints, dependency graph |
| 3 | Model selection | Candidates, evidence and reasons for rejection |
| 4 | Assumptions and notation | Assumption table, notation table, glossary |
| 5 | Solve Q1…Qn | Model, code, results, figures, scored per question |
| 6 | Robustness | Sensitivity, robust ranges, failure boundaries |
| 7 | Model evaluation | Strengths, limitations, improvements |
| 8 | Paper assembly | Markdown sections → XeLaTeX PDF, AI usage ledger |
| 9 | Final review | Compliance gate, evidence-chain check, multi-perspective panel |

Three feedback modes share the same flow: `fast` (quick trial), `standard` (default), `championship` (deep review of the final draft).

## Quick Start

Requires Python ≥ 3.10, Pandoc and TeX Live or MiKTeX (with ctex, compiled with XeLaTeX).

```bash
# Claude Code
git clone https://github.com/zhy-ai0626/shumoskill ~/.claude/skills/cumcm-abc
python ~/.claude/skills/cumcm-abc/scripts/doctor.py

# Codex
git clone https://github.com/zhy-ai0626/shumoskill ~/.agents/skills/cumcm-abc
```

`doctor.py` actually compiles a test document and feeds deliberately broken samples to the submission gates to confirm the toolchain works — not just that the files exist.

Start the agent in your contest folder and say (in Chinese) something like "Start modeling. The three problems are in problems/, we are a team of 3 …".

**Without installing the skill**, `kit/` is a standalone package:

| File | Purpose |
|---|---|
| `kit/0_开赛操作手册.md` | Contest-day checklist |
| `kit/2_提示词模板.md` | Standalone per-stage prompts, plus 5 deep-dive prompts by problem type |
| `kit/3_LaTeX模板/` | Paper template (run `xelatex` twice) and the AI usage details template |
| `kit/4_知识点总结_题型与模型.md` | Problem type → method cheat sheet, the last five years problem by problem, quantitative profile of first-prize papers |
| `kit/5_算法讲解手册.md` | 57 algorithms that actually appeared in CUMCM, each covering when to use / core idea / parameters and pitfalls / source / code skeleton / when not to use |

## Project Structure

```text
shumoskill/
├── SKILL.md                  # Entry: trigger scope, stage loading, convergence rules
├── AGENTS.md                 # Codex project instructions
├── references/               # 10 stage docs, 4 feedback layers, scoring notes, model catalog
├── competitions/cumcm/       # CUMCM layer: 2026 rules, anti-patterns, abstract guide, empirical percentiles, type-to-algorithm map
├── config/                   # rubric.json (single source of truth), dimension weights
├── scripts/                  # doctor, rendering, compliance / number / figure / self-check gates, AI disclosure, scoring
├── templates/latex/cumcm/    # Original ctexart paper template
├── templates/shared/         # Decision log, AI ledger, assumption / notation tables, code starters
├── figures/                  # Plot style, example gallery, starters, pptx flowcharts
├── code-templates/           # 30 algorithm templates (Python / MATLAB) + 12 playbooks
├── assets/official/          # Official documents: 2026 rules, paper format spec, AI usage rules
├── kit/                      # Standalone package for use without the skill
└── tests/
```

## Limits

- **The current year's official notices and problem statements always win.** The repository holds the most recently checked baseline.
- Empirical percentiles only flag papers that look clearly abnormal. They are **not a grading threshold and do not predict awards**.
- Distilled documents come from OCR: prose conclusions are reliable, but **formulas must not be cited directly** — check the original PDF.
- Full official commentaries and award-winning papers are large and copyrighted by their authors, so they are not redistributed.
- AI-generated formulas, code, facts and citations must be reviewed by the team. Under the 2026 rules, AI use must be declared before the references and an `AI工具使用详情.pdf` submitted.

## Acknowledgements & License

- Workflow skeleton: [handsomeZR-netizen/mathmodel-skill](https://github.com/handsomeZR-netizen/mathmodel-skill) (MIT)
- Algorithm templates: [Lupynow/math-modeling-skills](https://github.com/Lupynow/math-modeling-skills) (MIT)

MIT, see [LICENSE](LICENSE). Third-party sources and boundaries are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
