---
name: paper-reading
description: Read an academic PDF paper and produce a bilingual (EN/ZH) HTML reading note with dual-column layout, tab navigation, and structured content extraction. For CS/AI conference papers. Use when the user asks to read a paper, distill a PDF, or create bilingual paper notes.
---

# Paper Reading Skill

Read an academic paper PDF and produce a beautiful bilingual HTML reading note,
suitable for personal study, lab sharing, or thesis literature review.

## Workflow

### Step 1: Read the Paper

Read the PDF provided by the user. Extract all key information.

### Step 2: Determine Color Scheme

Pick a CSS color scheme. For variety across multiple papers, rotate through these 10 schemes
rather than always using the same conference-based color:

| # | Name | Accent | Gradient |
|---|---|---|---|
| 1 | Green (ACL/NAACL/EMNLP) | `#2d7a4f` | `#1a3a1a → #2d5a2d → #2d7a4f` |
| 2 | Purple (NeurIPS/ICLR/ICML) | `#7c4daa` | `#1a1a2e → #2d1b4e → #7c4daa` |
| 3 | Blue (ICSE/FSE/ASE) | `#1a6fb5` | `#0b1e3a → #1a3d6b → #1a6fb5` |
| 4 | Amber | `#c06a2b` | `#2a1a0b → #5a3d1a → #c06a2b` |
| 5 | Teal | `#0d9488` | `#0a1a1a → #0a4a4a → #0d9488` |
| 6 | Rose | `#be185d` | `#2a0a1a → #5a1a3a → #be185d` |
| 7 | Indigo | `#4f46e5` | `#0a0a2a → #1a1a5a → #4f46e5` |
| 8 | Slate | `#475569` | `#1a1e2a → #2d3545 → #475569` |
| 9 | Emerald | `#059669` | `#0a1a15 → #0a4030 → #059669` |
| 10 | Crimson | `#b91c1c` | `#2a0a0b → #5a1a1a → #b91c1c` |

### Step 3: Extract and Structure Content

From the paper, identify and structure these sections:

1. **Header Info**: Conference+venue badge, full title, authors, affiliations
2. **Stats Row**: 4 key numbers (e.g., dataset size, models evaluated, tasks, sources)
3. **Abstract**: Full EN abstract + Chinese translation (translate yourself, don't just copy if the paper has a Chinese abstract)
4. **Sections**: Map each major section (Introduction, Method, Experiments, Results, Discussion, Conclusion) to a tab
5. **Key Findings**: Distill into a numbered list (F1, F2, ...) with bilingual descriptions
6. **Tables**: Reproduce key result tables in HTML
7. **Personal Relevance**: If the user is a student/researcher, add a section connecting the paper to their work

### Step 4: HTML Composition Rules

- **Every row is bilingual**: Left column = English (original or paraphrased), right column = Chinese translation
- **Chinese side can add commentary**: Use `note-box` for explanations, `warn-box` for practical implications — these only go in the zh column when they're extra insights beyond direct translation
- **Tables go in both columns**: EN side has the raw table, ZH side has a note-box or warn-box with interpretation
- **Keep English concise**: Paraphrase long paragraphs into bullet points or short paragraphs
- **Chinese translation should be natural**: Not word-for-word, but idiomatic academic Chinese

### Step 5: Save the Output

Save as `{conference}/{paper_slug}_bilingual.html` relative to the paper directory.
Example: `NAACL2025/coderag_bench_bilingual.html`

Always place the HTML file next to the PDF in the same conference directory.

## Tab Structure

Use these tabs (adapt based on paper content):
- 摘要 (Abstract)
- 引言与动机 (Introduction & Motivation)
- 方法/技术方案 (Method / Technical Approach)
- 实验与结果 (Experiments & Results)
- 关键发现 (Key Findings)
- 与你的研究 (Relevance to Your Research)

## HTML Template Reference

See `examples/template.html` for the complete CSS framework, or refer to `examples/repoexec_bilingual.html` for a finished example.

## Content Quality Standards

1. **Translation quality**: Produce natural, idiomatic academic Chinese — not literal word-for-word translation. Use proper CS terminology (e.g., "检索增强生成" not "检索增强的生成").
2. **Information density**: Each row should convey one clear point. Don't cram multiple arguments into one row.
3. **Table reproduction**: Reproduce key result tables exactly. Bold the best result with `class="best"`.
4. **Personal relevance**: If you know the user's research direction, add a final section connecting the paper's findings to their work — concrete experimental suggestions, baseline choices, ablation ideas.
5. **Cross-reference**: If the user has read related papers, add cross-reference notes.

## Complete Color Scheme Reference

Full CSS variable sets for all 10 color schemes are in `examples/color-schemes.css`.
