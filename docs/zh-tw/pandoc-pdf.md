# PDF 文檔

## 概覽

創建 PDF 文檔，你需要在 markdown 文件中的 front-matter 裡聲明 `pdf_document` 的輸出類型：

```yaml
---
title: "Habits"
author: John Doe
date: March 22, 2005
output: pdf_document
---

```

## 輸出路徑

你可以通過 `path` 來定義文檔的輸出路徑。例如：

```yaml
---
title: "Habits"
output:
  pdf_document:
    path: /Exports/Habits.pdf
---

```

如果 `path` 沒有被定義，那麼 PDF 將會在相同的文件夾下生成。

## 目錄

你可以通過 `toc` 選項來添加目錄，以及 `toc_depth` 來控制目錄的等級。例如：

```yaml
---
title: "Habits"
output:
  pdf_document:
    toc: true
    toc_depth: 2
---

```

如果目錄的深度沒有被明確指定，那麼預設為 3（意味著等級 1，2，和 3 的標題都會被包含在目錄中）。

_注意：_ 這個 TOC 和用 **Markdown Preview Enhanced** `<!-- toc -->` 生成的是不同的。

你可以使用 `number_sections` 選項為標題添加章節編號：

```yaml
---
title: "Habits"
output:
  pdf_document:
    toc: true
    number_sections: true
---

```

## 語法高亮

`highlight` 選項定義了高亮的樣式。支持的樣式包括 「default」，「tango」，「pygments」，「kate」，「monochrome」，「espresso」，「zenburn」，以及 「haddock」 （設置 null 來禁用語法高亮）：

例如：

```yaml
---
title: "Habits"
output:
  pdf_document:
    highlight: tango
---

```

## LaTeX 選項

你可以用 YAML metadata 來定義你的 LaTeX 模版（注意這些選項不是出現在 `output` 部分下的，但是出現在最上層）。例如

```yaml
---
title: "Crop Analysis Q3 2013"
output: pdf_document
fontsize: 11pt
geometry: margin=1in
---

```

支持的 metadata 變量包括：

| 變量                           | 描述                                                                                      |
| ------------------------------ | ----------------------------------------------------------------------------------------- |
| papersize                      | 紙張大小，e.g. `letter`, `A4`                                                             |
| lang                           | Document language code                                                                    |
| fontsize                       | 字體大小 (e.g. 10pt, 11pt, 12pt)                                                          |
| documentclass                  | LaTeX document class (e.g. article)                                                       |
| classoption                    | Option for documentclass (e.g. oneside); may be repeated                                  |
| geometry                       | Options for geometry class (e.g. margin=1in); may be repeated                             |
| linkcolor, urlcolor, citecolor | Color for internal, external, and citation links (red, green, magenta, cyan, blue, black) |
| thanks                         | specifies contents of acknowledgments footnote after document title.                      |

更多的可用變量請查看 [這裡](https://pandoc.org/MANUAL.html#variables-for-latex).

### LaTeX Packages for Citations

預設情況下，引用由 pandoc 本身（`--citeproc`）處理，適用於所有輸出格式。對於 PDF 輸出，有時使用 LaTeX 套件來處理引用會更好，例如 `natbib` 或 `biblatex`。要使用其中一個套件，只需把選項 `citation_package` 設為 `natbib` 或 `biblatex`，例如

```yaml
---
output:
  pdf_document:
    citation_package: natbib
---

```

## 高級自定義

### LaTeX Engine

預設情況下 PDF 文檔由 `pdflatex` 生成。你可以用 `latex_engine` 選項來指定你想用的引擎。可用的引擎有 "pdflatex"、"xelatex" 以及 "lualatex"。例如：

```yaml
---
title: "Habits"
output:
  pdf_document:
    latex_engine: xelatex
---

```

### Include

你可以通過包含額外的 LaTeX 指令和／或內容，或者完全替換 pandoc 的核心模板，來對 PDF 輸出做更高級的自定義。要在文檔的 header 中或文檔主體的前面／後面包含內容，可以如下使用 `includes` 選項：

```yaml
---
title: "Habits"
output:
  pdf_document:
    includes:
      in_header: header.tex
      before_body: doc_prefix.tex
      after_body: doc_suffix.tex
---

```

### 自定義模版

你可以替代 pandoc 的基礎模版通過 `template` 選項：

```yaml
---
title: "Habits"
output:
  pdf_document:
    template: quarterly_report.tex
---

```

請參考 [pandoc 模版](https://pandoc.org/README.html#templates) 文檔了解更多關於模版的信息。你還可以學習 [default LaTeX template](https://github.com/jgm/pandoc-templates/blob/master/default.latex) 作為一個例子。

### Pandoc Arguments

如果有一些 pandoc 的特性你想要使用，但上面的 YAML 選項中沒有對應的項，你仍然可以通過傳遞自定義的 `pandoc_args` 來使用它們。例如：

```yaml
---
title: "Habits"
output:
  pdf_document:
    pandoc_args: ["--no-tex-ligatures"]
---

```

## Shared Options

If you want to specify a set of default options to be shared by multiple documents within a directory you can include a file named `_output.yaml` within the directory. Note that no YAML delimeters or enclosing output object are used in this file. For example:

**\_output.yaml**

```yaml
pdf_document:
  toc: true
  highlight: zenburn
```

All documents located in the same directory as `_output.yaml` will inherit it』s options. Options defined explicitly within documents will override those specified in the shared options file.
