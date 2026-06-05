# Paper PDF CN Summary

`paper-pdf-cn-summary` is a Codex skill for reading academic paper PDFs and producing rigorous Chinese summaries. It is designed for users who want a structured paper-reading output rather than a short abstract-level summary.

## What It Does

- Summarizes uploaded research papers in Chinese.
- Preserves important English full names and abbreviations when useful.
- Starts with a global overview of the field, motivation, method, and key findings.
- Follows the paper's original section hierarchy down to the lowest available heading level.
- Requires important numbers, methodology details, and conclusions to cite their source as `Figure N`, `Table N`, or prose text.
- Explicitly lists experimental datasets, raw results, metrics, baselines, and ablations when present.

## When To Use

Use this skill when asking Codex to read, summarize, or explain a PDF-format academic paper in Chinese, especially when you need evidence-aware section-by-section notes.

Example prompt:

```text
$paper-pdf-cn-summary Read this PDF and summarize it in Chinese.
```

## Repository Layout

```text
paper-pdf-cn-summary/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── runs/
    └── usenix-security-26-cycle1/
        ├── INDEX.md
        ├── README.md
        ├── meta/
        ├── pdfs/
        └── summary/
```

## Generated Runs

`runs/usenix-security-26-cycle1/` contains a completed run over the papers publicly available from the official USENIX Security '26 Cycle 1 Accepted Papers page:

- Source page: https://www.usenix.org/conference/usenixsecurity26/cycle1-accepted-papers
- Run date: 2026-06-05
- Official entries parsed: 165
- Public PDFs downloaded from official USENIX paper pages: 156
- Markdown summaries or PDF-unavailable notes generated: 165

USENIX states that Security '26 has two submission deadlines and that the Cycle 1 page provides prepublication versions of accepted papers from the first submission deadline. This run therefore reflects the officially published Cycle 1 accepted-papers page available on 2026-06-05, not necessarily the final full conference program after all cycles.

## Installation

Copy or clone this folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
git clone <repo-url> ~/.codex/skills/paper-pdf-cn-summary
```

Then invoke it explicitly with:

```text
$paper-pdf-cn-summary
```

## Notes

The skill expects a PDF paper to be available in the workspace or attached by the user. If the PDF contains complex tables, two-column layout, or figure-only numerical results, Codex should inspect rendered pages when text extraction is insufficient.
