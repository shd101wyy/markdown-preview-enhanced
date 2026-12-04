# PDF 文檔

## 概覽

要建立 PDF 文檔，你需要在 markdown 檔案的 front-matter 中指定 `pdf_document` 輸出格式：

```yaml
---
title: "Habits"
author: John Doe
date: March 22, 2005
output: pdf_document
---

```

## 輸出路徑

你可以透過 `path` 選項定義文檔的輸出路徑。例如：

```yaml
---
title: "Habits"
output:
  pdf_document:
    path: /Exports/Habits.pdf
---

```

如果沒有定義 `path`，文檔會在相同的目錄下生成。

## 目錄

你可以使用 `toc` 選項加入目錄，並用 `toc_depth` 選項指定它適用的標題層級。例如：

```yaml
---
title: "Habits"
output:
  pdf_document:
    toc: true
    toc_depth: 2
---

```

如果目錄的深度沒有被明確指定，那麼預設為 3（意味著等級 1、2 和 3 的標題都會被包含在目錄中）。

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

`highlight` 選項定義了高亮的樣式。支援的樣式包括 「default」，「tango」，「pygments」，「kate」，「monochrome」，「espresso」，「zenburn」，以及 「haddock」 （設置 null 來禁用語法高亮）：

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

你可以用最上層的 YAML metadata 來自定義用於創建 PDF 文檔的 LaTeX 模版的許多方面（注意這些選項不是出現在 `output` 部分下，而是與 title、author 等一起出現在最上層）。例如

```yaml
---
title: "Crop Analysis Q3 2013"
output: pdf_document
fontsize: 11pt
geometry: margin=1in
---

```

支援的 metadata 變量包括：

| 變量                           | 描述                                                                 |
| ------------------------------ | -------------------------------------------------------------------- |
| papersize                      | 紙張大小，例如 `letter`、`A4`                                        |
| lang                           | 文檔語言代碼                                                         |
| fontsize                       | 字體大小（例如 10pt、11pt、12pt）                                    |
| documentclass                  | LaTeX 文檔類（例如 article）                                         |
| classoption                    | documentclass 的選項（例如 oneside）；可以重複                       |
| geometry                       | geometry 類的選項（例如 margin=1in）；可以重複                       |
| linkcolor, urlcolor, citecolor | 內部、外部和引用連結的顏色（red、green、magenta、cyan、blue、black） |
| thanks                         | 指定文檔標題之後致謝腳註的內容。                                     |

更多的可用變量請查看 [這裡](https://pandoc.org/MANUAL.html#variables-for-latex)。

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

你可以加入額外的 LaTeX 指令和／或內容，或完全替換 pandoc 的核心模版，來進一步自訂 PDF 輸出。要把內容加入文檔的 header 或文檔主體之前／之後，可以如下使用 `includes` 選項：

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

你可以通過 `template` 選項替換 pandoc 的基礎模版：

```yaml
---
title: "Habits"
output:
  pdf_document:
    template: quarterly_report.tex
---

```

關於模版的更多細節，請參考 [pandoc 模版](https://pandoc.org/README.html#templates) 文件。你也可以研究 [預設 LaTeX 模版](https://github.com/jgm/pandoc-templates/blob/master/default.latex) 作為範例。

### Pandoc Arguments

如果你想使用某些 pandoc 功能，但上面描述的 YAML 選項沒有對應項，你仍然可以傳遞自訂的 `pandoc_args` 來使用它們。例如：

```yaml
---
title: "Habits"
output:
  pdf_document:
    pandoc_args: ["--no-tex-ligatures"]
---

```

## Shared Options

如果你想指定一組預設選項，讓同一個目錄中的多個文檔共用，你可以在該目錄中包含一個名為 `_output.yaml` 的檔案。請注意，這個檔案中不使用 YAML 分隔符，也不使用包裹的 output 物件。例如：

**\_output.yaml**

```yaml
pdf_document:
  toc: true
  highlight: zenburn
```

位於與 `_output.yaml` 相同目錄中的所有文檔都會繼承它的選項。文檔中明確定義的選項會覆蓋共享選項檔案中指定的選項。
