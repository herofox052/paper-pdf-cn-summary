# Paper PDF CN Summary

`paper-pdf-cn-summary` 是一个用于阅读 PDF 格式学术论文并生成中文精读总结的 Codex skill。它适合需要“按论文结构梳理 + 标注数据来源 + 保留关键英文术语”的论文阅读场景。

## 功能

- 阅读上传或工作区中的 PDF 论文，并用中文总结。
- 对专有名词、模型名、数据集名、协议名、指标名保留英文全称或缩写。
- 首先给出总体概括：领域、研究动机、研究内容、解决方法和重要成果。
- 按论文原始层级总结：`section`、`subsection`、`subsubsection`；如果论文没有更细层级，则使用实际存在的最低标题层级。
- 重要数据、结论、methodology 细节必须标注来源，例如 `Table N`、`Figure N` 或正文。
- 实验部分必须明确列出原始数据/数据集、metrics、baselines、主要结果和 ablation/sensitivity 结果。

## 适用场景

当你希望 Codex 对 PDF 论文做中文精读、总结、解读或结构化阅读笔记时使用，尤其适合论文中有大量实验表格、图、指标和方法细节的情况。

示例：

```text
$paper-pdf-cn-summary 阅读这个 PDF 并用中文总结
```

## 输出要求

skill 会要求 Codex 先输出：

```markdown
## 总体概括

这篇文章的大致领域是...
它要解决的问题是...
研究动机是...
作者的核心方法是...
重要成果包括...
```

然后按论文原文结构继续总结：

```markdown
## 1. Section Title

### 1.1 Subsection Title

#### 1.1.1 Subsubsection Title

中文总结段落...
```

重要数字应类似这样标注来源：

```text
模型在数据集 A 上达到 82.1% accuracy（来源：Table 2）。
趋势在 5-shot 后明显趋于稳定（来源：Figure 4）。
该设置仅在正文描述，未出现在图表中（来源：正文，Section 3.2）。
```

## 仓库结构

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

## 已生成结果

`runs/usenix-security-26-cycle1/` 保存了一次基于 USENIX Security '26 官方 Cycle 1 Accepted Papers 页面公开论文运行 `paper-pdf-cn-summary` 的结果：

- 来源页面：https://www.usenix.org/conference/usenixsecurity26/cycle1-accepted-papers
- 运行日期：2026-06-05
- 解析官方条目：165 篇
- 从 USENIX 官方论文页面下载的公开 PDF：156 份
- 生成的 Markdown summary 或 PDF 暂不可用说明：165 份

USENIX 官方页面说明 Security '26 有两个 submission deadlines，Cycle 1 页面提供的是第一轮 submission deadline accepted papers 的预印本。因此该结果对应 2026-06-05 可公开访问的官方 Cycle 1 accepted-papers 页面，不等同于所有 cycle 完成后的最终完整会议 program。

## 安装方式

将本仓库克隆或复制到 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
git clone <repo-url> ~/.codex/skills/paper-pdf-cn-summary
```

之后可以显式调用：

```text
$paper-pdf-cn-summary
```

## 注意事项

这个 skill 需要配合 PDF 论文使用。如果 PDF 是双栏排版、表格抽取错位，或重要结果只出现在图中，Codex 应渲染对应页面并检查图表，而不是只依赖纯文本抽取。
