---
name: paper-pdf-cn-summary
description: "Read uploaded academic paper PDFs and produce rigorous Chinese summaries. Use when the user asks to read, summarize, translate-summarize, 精读, 解读, or 中文总结 a PDF-format research paper, especially when the output must preserve English technical terms, follow the paper's section/subsection/subsubsection structure, cite important numbers to Figure/Table/text sources, and include methodology, experiment data, metrics, and conclusions."
---

# Paper PDF Chinese Summary

## Overview

Summarize an uploaded academic paper PDF in Chinese with evidence-aware structure. Preserve English full names or abbreviations for technical terms when useful, and ground important numbers, methodology details, and conclusions in the PDF's figures, tables, or text.

## Workflow

1. Locate the PDF supplied by the user. If no PDF is available or the target PDF is ambiguous, ask for the file.
2. Extract enough content to understand the whole paper:
   - Text from title, abstract, introduction, related work, methodology, experiments, results, discussion, limitations, and conclusion.
   - Section hierarchy down to `subsubsection` when present.
   - Captions and surrounding discussion for all figures and tables.
   - Tables containing experiment settings, datasets, raw results, metrics, ablations, comparisons, or statistics.
3. Inspect figures/tables directly when their captions or nearby text contain important results but the extracted text is incomplete. Use PDF screenshots or page images when needed.
4. Build a source map for evidence:
   - `Figure N`: figure caption plus any result text that interprets it.
   - `Table N`: table caption, rows/columns, metrics, and values.
   - `Text`: paragraph-only evidence with section/page if available.
5. Write the final answer in Chinese using the required output structure below.

## PDF Handling Guidance

- Prefer structured extraction first: `pdfinfo` for metadata/page count, `pdftotext -layout` or an available PDF parser for full text, and targeted page extraction for tables.
- Render pages or use screenshots for figures/tables when text extraction is reordered by two-column layout, omits symbols, or loses table alignment.
- Cross-check every figure/table number used in the answer against the caption and nearby text.
- If the PDF has no explicit `subsection` or `subsubsection`, follow the lowest heading level that actually exists instead of inventing headings.

## Required Output Structure

Start with a concise global overview:

```markdown
## 总体概括

这篇文章的大致领域是...
它要解决的问题是...
研究动机是...
作者的核心方法是...
重要成果包括...
```

Then summarize the paper by its original hierarchy:

```markdown
## 1. Section Title

### 1.1 Subsection Title

#### 1.1.1 Subsubsection Title

中文总结段落...
```

Use `subsubsection` as the minimum unit when the paper has `subsubsection` headings. If a section has no lower-level headings, summarize at the lowest heading level that exists in the paper.

## Content Requirements

- The global overview must cover the field, research motivation, research content, solution approach, and most important findings.
- Each section-level summary must explain what the authors are doing in that part and why it matters to the paper's argument.
- Include important data, numerical results, settings, dataset sizes, model sizes, sample sizes, baselines, hyperparameters, and quantitative conclusions when they appear in the paper.
- For every important number or conclusion tied to empirical evidence, state its source:
  - Use `(来源：Table N)` for table-derived values.
  - Use `(来源：Figure N)` for figure-derived trends or values.
  - Use `(来源：正文，Section/Page if known)` when the value appears only in prose.
  - If a group of values shares one source, cite once after the group.
- For methodology details, name the corresponding figure/table when the paper uses one to present the method architecture, pipeline, algorithm, dataset construction, or evaluation setup.
- For experimental sections, explicitly list:
  - Original data or datasets used.
  - Metrics used to judge performance.
  - Baselines or comparison methods.
  - Main numerical results.
  - Ablation or sensitivity results, if present.
- Preserve English full names and abbreviations for important technical terms, datasets, models, methods, and metrics when Chinese translation may reduce precision.

## Evidence Rules

- Do not invent numbers, datasets, metrics, figure/table IDs, or section names.
- If a number is visible only in a figure and exact extraction is uncertain, say it is approximate, for example `约 82%（来源：Figure 3，读图估计）`.
- If the paper states a conclusion without a figure/table, cite it as prose evidence rather than forcing a figure/table source.
- If extraction quality is poor, say which parts are uncertain and continue with the reliable content.
- Keep the summary faithful to the paper. Do not add external background unless the user asks for it.

## Final Check

Before answering, verify that:

- The first section is the global overview, not a section-by-section summary.
- The section summary follows the paper's actual hierarchy.
- Important empirical numbers have explicit Figure/Table/text sources.
- Methodology and experiment sections mention their relevant figures/tables.
- Experimental data, metrics, baselines, and raw results are included when present.
