# Paper Reading Skill for Claude Code

A Claude Code skill that reads academic PDF papers and produces beautiful bilingual (EN/ZH) HTML reading notes. Designed for CS/AI conference papers — perfect for personal study, lab sharing, or thesis literature review.

## Features

- **Bilingual dual-column layout**: English left, Chinese right — every row is paired
- **Tab navigation**: Abstract, Introduction, Method, Experiments, Key Findings, Personal Relevance
- **10 color schemes**: Rotate through Green, Purple, Blue, Amber, Teal, Rose, Indigo, Slate, Emerald, Crimson
- **Stats dashboard**: 4 key metrics at a glance
- **Result tables**: Reproduced in HTML with best-results bolded
- **Commentary boxes**: `note-box` (explanations) and `warn-box` (practical implications) on the Chinese side
- **Responsive**: Works on mobile, tablet, and desktop
- **Self-contained**: Single HTML file, no dependencies beyond Google Fonts

## Quick Start

1. Copy `SKILL.md` to `~/.claude/skills/paper-reading/SKILL.md`
2. Restart Claude Code (or it auto-discovers new skills)
3. Invoke: `/paper-reading` or say "read this paper"

```
User: /paper-reading
Claude: Which paper would you like me to read?
User: path/to/NeurIPS2024/attention_is_all_you_need.pdf
Claude: [reads PDF, produces neurips2024/attention_bilingual.html]
```

## Output Example

![screenshot](examples/screenshot.png)

See `examples/repoexec_bilingual.html` for a finished example.

## Color Schemes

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

## File Structure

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

## Translation Quality

The skill produces idiomatic academic Chinese, not literal translations. CS terminology follows
standard conventions:
- "retrieval-augmented generation" → "检索增强生成"
- "dependency invocation" → "依赖调用"
- "instruction tuning" → "指令微调"

## Requirements

- Claude Code (any recent version)
- Python packages for PDF extraction are auto-installed by the skill (PyMuPDF)

## License

MIT — see [LICENSE](LICENSE) for details.

## Author

Created for personal use in paper reading workflow for code generation / RAG research.
