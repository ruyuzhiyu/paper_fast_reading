# Paper Reading Skill for Claude Code / 论文阅读技能

[English](#english) | [中文](#中文)

---

## English

A Claude Code skill that reads academic PDF papers and produces beautiful bilingual (EN/ZH) HTML reading notes. Designed for CS/AI conference papers — perfect for personal study, lab sharing, or thesis literature review.

### Features

- **Bilingual dual-column layout**: English left, Chinese right — every row is paired
- **Tab navigation**: Abstract, Introduction, Method, Experiments, Key Findings, Personal Relevance
- **10 color schemes**: Rotate through Green, Purple, Blue, Amber, Teal, Rose, Indigo, Slate, Emerald, Crimson
- **Stats dashboard**: 4 key metrics at a glance
- **Result tables**: Reproduced in HTML with best-results bolded
- **Commentary boxes**: `note-box` (explanations) and `warn-box` (practical implications) on the Chinese side
- **Responsive**: Works on mobile, tablet, and desktop
- **Self-contained**: Single HTML file, no dependencies beyond Google Fonts

### Quick Start

1. Copy `SKILL.md` to `~/.claude/skills/paper-reading/SKILL.md`
2. Restart Claude Code (or it auto-discovers new skills)
3. Invoke: `/paper-reading` or say "read this paper"

```
User: /paper-reading
Claude: Which paper would you like me to read?
User: path/to/NeurIPS2024/attention_is_all_you_need.pdf
Claude: [reads PDF, produces neurips2024/attention_bilingual.html]
```

### Color Schemes

| # | Name | Accent | Best For |
|---|---|---|---|
| 1 | Green | `#2d7a4f` | ACL/NAACL/EMNLP |
| 2 | Purple | `#7c4daa` | NeurIPS/ICLR/ICML |
| 3 | Blue | `#1a6fb5` | ICSE/FSE/ASE |
| 4 | Amber | `#c06a2b` | Other conferences |
| 5 | Teal | `#0d9488` | Fresh variation |
| 6 | Rose | `#be185d` | Distinctive look |
| 7 | Indigo | `#4f46e5` | Modern feel |
| 8 | Slate | `#475569` | Muted/professional |
| 9 | Emerald | `#059669` | Rich green alt |
| 10 | Crimson | `#b91c1c` | High contrast |

### File Structure

```
paper-reading-skill/
  SKILL.md                          # Claude Code skill definition
  README.md                         # This file
  LICENSE                           # MIT
  examples/
    template.html                   # Bare template for new papers
    repoexec_bilingual.html         # Finished example (RepoExec, NAACL 2025)
    color-schemes.css               # All 10 color schemes as CSS custom properties
```

### Translation Quality

The skill produces idiomatic academic Chinese, not literal translations. CS terminology follows standard conventions:
- "retrieval-augmented generation" → "检索增强生成"
- "dependency invocation" → "依赖调用"
- "instruction tuning" → "指令微调"

### Requirements

- Claude Code (any recent version)
- Python packages for PDF extraction are auto-installed by the skill (PyMuPDF)

### License

MIT — see [LICENSE](LICENSE) for details.

---

## 中文

一个用于 Claude Code 的学术论文阅读技能，读取 PDF 论文并生成精美的双栏双语（英/中）HTML 阅读笔记。面向 CS/AI 领域会议论文，适用于个人学习、组内分享或毕业论文学术文献整理。

### 功能特性

- **双语双栏布局**：左侧英文、右侧中文，逐行对照
- **标签页导航**：摘要、引言与动机、方法/技术方案、实验与结果、关键发现、与你的研究
- **10 套配色方案**：绿、紫、蓝、琥珀、青、玫红、靛蓝、岩灰、翡翠、深红，轮换使用避免单调
- **统计仪表盘**：4 个关键指标一览
- **结果表格**：原样复现关键实验结果表格，最优结果加粗标注
- **评注框**：中文侧可添加 `note-box`（解释说明）和 `warn-box`（实践启示）
- **响应式设计**：适配手机、平板和桌面端
- **自包含**：单个 HTML 文件，除 Google Fonts 外无任何外部依赖

### 快速开始

1. 将 `SKILL.md` 复制到 `~/.claude/skills/paper-reading/SKILL.md`
2. 重启 Claude Code（或等待自动发现新技能）
3. 输入 `/paper-reading` 或直接说「读这篇论文」

```
用户: /paper-reading
Claude: 你想读哪篇论文？
用户: path/to/NeurIPS2024/attention_is_all_you_need.pdf
Claude: [读取 PDF，生成 neurips2024/attention_bilingual.html]
```

### 配色方案

| # | 名称 | 强调色 | 适用场景 |
|---|---|---|---|
| 1 | 绿 | `#2d7a4f` | ACL/NAACL/EMNLP |
| 2 | 紫 | `#7c4daa` | NeurIPS/ICLR/ICML |
| 3 | 蓝 | `#1a6fb5` | ICSE/FSE/ASE |
| 4 | 琥珀 | `#c06a2b` | 其他会议 |
| 5 | 青 | `#0d9488` | 清新变换 |
| 6 | 玫红 | `#be185d` | 醒目区分 |
| 7 | 靛蓝 | `#4f46e5` | 现代风格 |
| 8 | 岩灰 | `#475569` | 沉稳专业 |
| 9 | 翡翠 | `#059669` | 浓郁绿意 |
| 10 | 深红 | `#b91c1c` | 高对比度 |

### 文件结构

```
paper-reading-skill/
  SKILL.md                          # Claude Code 技能定义
  README.md                         # 本文件（双语说明）
  LICENSE                           # MIT 许可证
  examples/
    template.html                   # 空白模板，可直接填入内容
    repoexec_bilingual.html         # 成品示例（RepoExec, NAACL 2025）
    color-schemes.css               # 10 套配色方案的 CSS 变量
```

### 翻译质量

技能产出的是地道的学术中文，而非逐字直译。CS 专业术语遵循学界惯例：
- "retrieval-augmented generation" → "检索增强生成"
- "dependency invocation" → "依赖调用"
- "instruction tuning" → "指令微调"

### 依赖要求

- Claude Code（任意较新版本即可）
- PDF 解析所需的 Python 包（PyMuPDF）由技能自动安装

### 许可证

MIT — 详见 [LICENSE](LICENSE)。
