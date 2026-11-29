[English](README.md) · [简体中文](README.zh-CN.md) · **繁體中文**

<div align="center">

# shumoskill · 國賽 CUMCM A/B/C 題工作流 Skill

**把 72 小時的全國大學生數學建模競賽組織成 10 個可恢復、可檢查的階段**

[![License](https://img.shields.io/badge/license-MIT-22c55e)](./LICENSE)
![Version](https://img.shields.io/badge/version-6.1-6f42c1)
![Contest](https://img.shields.io/badge/CUMCM-A%20%2F%20B%20%2F%20C-f97316)
![Rules](https://img.shields.io/badge/rules-2026%20baseline-0ea5e9)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Agents](https://img.shields.io/badge/Claude%20Code%20·%20Codex-supported-D97757)

</div>

---

## 簡介

`cumcm-abc` 是面向**全國大學生數學建模競賽（CUMCM）本科組 A/B/C 題**的 Agent Skill，支援 Claude Code 與 Codex。它不是一次性生成整篇論文的提示詞，而是一套工作流：把選題、拆題、建模、求解、穩健性分析、論文裝配和提交終審組織成 10 個階段，用一份共享決策日誌儲存專案狀態，讓隊員輪換、工具切換後仍能沿同一條主線繼續。

**與上游的關係**：工作流骨架來自 [`handsomeZR-netizen/mathmodel-skill`](https://github.com/handsomeZR-netizen/mathmodel-skill)（MIT）。本儲存庫**只做國賽 ABC 題**，刪除了美賽和電工杯部分，並**重做了全部經驗資料層**。美賽版見 [`zhy-ai0626/meisai_skill`](https://github.com/zhy-ai0626/meisai_skill)。

## 相對上游的改進

| 方面 | 上游 | 本儲存庫 |
|---|---|---|
| 經驗語料 | 91 份論文，59 份可提取文本 | **112 篇 ABC 題論文（44 篇官方展示 + 68 篇社群），2020–2025** |
| 官方講評 | 無 | **18 份官方講評全文**（約 42 萬字），反模式條目都能追溯到命題人原話 |
| 規則基線 | 2025 版，正文「限 30 頁」 | **2026 規則 + 2026 AI 使用規定**，修正為官方的「儘量 20 頁以內」 |
| 反模式 | 42 條 | **66 條**（新增 24 條國賽專項，每條附官方原文或演練實測出處） |
| 圖表 | — | 中文字型、灰度列印可讀的色板、按題型的範例圖、可編輯 pptx 技術路線圖 |
| 評分表 | 散在多處、維度名不一致 | `config/rubric.json` 作為唯一資料來源，文件表格自動生成並校驗 |

## 它解決什麼問題

數學建模比賽很少因為「缺一個更聰明的回答」而失敗，更常見的是：

- 模型換了，摘要還沒更新；第二問重新求解後，第三問仍在引用舊結果
- 關鍵假設只存在於聊天記錄裡
- 直到提交前才發現頁數、匿名或 AI 使用宣告不符合要求
- 圖表呈現不清楚——2022A 官方講評列出的 9 條評閱問題中，5 條與建模無關，而是「結果呈現與分析」

本 Skill 的做法：

- **共享決策日誌** `state/decision_log.json`：記錄選題、候選模型與淘汰理由、假設與符號、各階段評分、規則核對和 AI 使用臺帳
- **階段評分**：最低分和加權均分同時檢查，關鍵維度不能被平均數掩蓋；某一問失敗時只回修該問（`refine_partial`）
- **確定性指令碼**：評分重算、模板裝配、環境診斷、AI 披露生成、合規檢查由指令碼完成，模型只負責需要判斷的部分
- **問答式互動**：團隊只需回答編號選項，不必手寫命令或 JSON

## 10 個階段

| 階段 | 任務 | 關鍵產物 |
|---:|---|---|
| 0 | 團隊啟動與資料預掃 | 角色、時限、環境、2026 規則基線 |
| 1 | 多題比較與選題 | 選擇理由、放棄項、題型判斷 |
| 2 | 問題拆解 | 子問、變數、約束、依賴圖 |
| 3 | 模型選型 | 候選模型、證據與淘汰理由 |
| 4 | 假設與符號 | 假設表、符號表、術語表 |
| 5 | 逐問求解 Q1…Qn | 模型、程式碼、結果、圖表，逐問評分 |
| 6 | 穩健性分析 | 靈敏度、穩健區間、失敗邊界 |
| 7 | 模型評價 | 優點、侷限、改進方向 |
| 8 | 論文裝配 | Markdown 章節 → XeLaTeX PDF、AI 使用臺帳 |
| 9 | 提交前終審 | 合規門、證據鏈檢查、多視角評審 |

三種反饋模式共用同一流程：`fast`（快速試跑）、`standard`（預設）、`championship`（終稿深度評審）。

## 快速開始

需要 Python ≥ 3.10、Pandoc、TeX Live 或 MiKTeX（含 ctex，使用 XeLaTeX 編譯）。

```bash
# Claude Code
git clone https://github.com/zhy-ai0626/shumoskill ~/.claude/skills/cumcm-abc
python ~/.claude/skills/cumcm-abc/scripts/doctor.py

# Codex
git clone https://github.com/zhy-ai0626/shumoskill ~/.agents/skills/cumcm-abc
```

`doctor.py` 會真正編譯一次測試文件、並給提交檢查指令碼喂入有問題的樣例，確認工具鏈可用，而不只是檢查檔案是否存在。

在比賽目錄中啟動 Agent，說：

```text
開始建模。三道題在 problems/ 下，我們 3 人……
```

**不裝 Skill 也能用**：`kit/` 是一套獨立交付包——

| 檔案 | 用途 |
|---|---|
| `kit/0_开赛操作手册.md` | 開賽當天的完整操作清單 |
| `kit/2_提示词模板.md` | 按階段的獨立提示詞，另有按題型深挖的 5 條 |
| `kit/3_LaTeX模板/` | 論文模板（`xelatex` 編譯兩遍）與 AI 工具使用詳情模板 |
| `kit/4_知识点总结_题型与模型.md` | 判題型 → 選方法速查、近五年逐題實況、一等獎量化畫像 |
| `kit/5_算法讲解手册.md` | 57 個國賽真實出現過的演算法，每個按「何時用 / 核心 / 參數與坑 / 出處 / 程式碼骨架 / 何時別用」講解 |

## 專案結構

```text
shumoskill/
├── SKILL.md                  # 入口：觸發邊界、階段載入、收斂準則
├── AGENTS.md                 # Codex 專案指導
├── references/               # 10 個階段文件、4 層反饋、評分說明、模型目錄
├── competitions/cumcm/       # 國賽層：2026 規則、反模式、摘要寫法、實證分位、題型與演算法對照
├── config/                   # rubric.json（評分表唯一資料來源）、維度權重
├── scripts/                  # doctor、渲染、合規 / 數值 / 圖表 / 自檢門、AI 披露、評分
├── templates/latex/cumcm/    # 原創 ctexart 論文模板
├── templates/shared/         # 決策日誌、AI 臺帳、假設表、符號表、程式碼起手式
├── figures/                  # 繪圖樣式、範例相簿、起手式、pptx 流程圖
├── code-templates/           # 30 個演算法模板（Python / MATLAB）+ 12 個 playbook
├── assets/official/          # 官方原件：2026 參賽規則、論文格式規範、AI 使用規定
├── kit/                      # 不裝 Skill 時使用的交付包
└── tests/
```

## 邊界與可信度

- **當屆官方通知與題目要求永遠優先**。儲存庫儲存的是最近一次核對的規則基線。
- 經驗分位只用於提示「這篇是否明顯異常」，**不是評分線，也不預測獲獎**。
- 蒸餾文件來自 OCR：文字結論可信，但**公式不能直接引用**，需回原 PDF 核對。
- 官方講評全文和優秀論文原件體積大、版權屬於原作者，不隨儲存庫分發。
- AI 生成的公式、程式碼、事實和引用必須由團隊複核；按 2026 規定，用了 AI 需要在參考文獻前宣告，並提交 `AI工具使用详情.pdf`。

## 致謝與授權條款

- 工作流骨架：[handsomeZR-netizen/mathmodel-skill](https://github.com/handsomeZR-netizen/mathmodel-skill)（MIT）
- 演算法模板：[Lupynow/math-modeling-skills](https://github.com/Lupynow/math-modeling-skills)（MIT）

MIT，見 [LICENSE](LICENSE)。第三方來源與邊界見 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
