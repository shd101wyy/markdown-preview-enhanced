# PDF 文档

## 概览

要创建 PDF 文档，你需要在文档的 front-matter 中声明 `pdf_document` 输出格式：

```yaml
---
title: "Habits"
author: John Doe
date: March 22, 2005
output: pdf_document
---

```

## 输出路径

你可以通过 `path` 来定义文档的输出路径。例如：

```yaml
---
title: "Habits"
output:
  pdf_document:
    path: /Exports/Habits.pdf
---

```

如果 `path` 没有被定义，那么 PDF 将会在相同的文件夹下生成。

## 目录

你可以通过 `toc` 选项来添加目录，以及 `toc_depth` 来控制目录的等级。例如：

```yaml
---
title: "Habits"
output:
  pdf_document:
    toc: true
    toc_depth: 2
---

```

如果目录的深度没有被显式地指定，那么默认为 3（意味着等级 1、2 和 3 的标题将会被包含在目录中）。

_注意：_ 这个 TOC 和用 **Markdown Preview Enhanced** `<!-- toc -->` 生成的是不同的。

你可以使用 `number_sections` 选项为标题添加章节编号：

```yaml
---
title: "Habits"
output:
  pdf_document:
    toc: true
    number_sections: true
---

```

## 语法高亮

`highlight` 选项定义了高亮的样式。支持的样式包括 “default”，“tango”，“pygments”，“kate”，“monochrome”，“espresso”，“zenburn”，以及 “haddock” （设置 null 来禁用语法高亮）：

例如：

```yaml
---
title: "Habits"
output:
  pdf_document:
    highlight: tango
---

```

## LaTeX 选项

用于创建 PDF 文档的 LaTeX 模版的许多部分都可以通过顶层 YAML metadata 来自定义（注意这些选项不出现在 `output` 部分下，而是与 title、author 等一起出现在顶层）。例如：

```yaml
---
title: "Crop Analysis Q3 2013"
output: pdf_document
fontsize: 11pt
geometry: margin=1in
---

```

支持的 metadata 变量包括：

| 变量                           | 描述                                                                 |
| ------------------------------ | -------------------------------------------------------------------- |
| papersize                      | 纸张大小，例如 `letter`、`A4`                                        |
| lang                           | 文档语言代码                                                         |
| fontsize                       | 字体大小（例如 10pt、11pt、12pt）                                    |
| documentclass                  | LaTeX 文档类（例如 article）                                         |
| classoption                    | documentclass 的选项（例如 oneside）；可以重复                       |
| geometry                       | geometry 类的选项（例如 margin=1in）；可以重复                       |
| linkcolor, urlcolor, citecolor | 内部、外部和引用链接的颜色（red、green、magenta、cyan、blue、black） |
| thanks                         | 指定文档标题之后致谢脚注的内容。                                     |

更多可用变量请查看[这里](https://pandoc.org/MANUAL.html#variables-for-latex)。

### 用于引用的 LaTeX 包

默认情况下，引用由 pandoc 本身（`--citeproc`）处理，它对所有输出格式都有效。对于 PDF 输出，有时使用 LaTeX 包来处理引用更好，例如 `natbib` 或 `biblatex`。要使用其中一个包，只需把选项 `citation_package` 设置为 `natbib` 或 `biblatex`，例如：

```yaml
---
output:
  pdf_document:
    citation_package: natbib
---

```

## 高级自定义

### LaTeX Engine

默认情况下 PDF 文档由 `pdflatex` 生成。你可以用 `latex_engine` 选项来定义你想用的引擎。支持的引擎有 “pdflatex”、“xelatex” 和 “lualatex”。例如：

```yaml
---
title: "Habits"
output:
  pdf_document:
    latex_engine: xelatex
---

```

### 引入内容

你可以通过引入额外的 LaTeX 指令和／或内容，或者完全替换 pandoc 的核心模版，来对 PDF 输出做更高级的自定义。要把内容包含到文档的 header 中，或者文档 body 的前／后，你可以如下使用 `includes` 选项：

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

### 自定义模版

你也可以通过 `template` 选项替换 pandoc 的底层模版：

```yaml
---
title: "Habits"
output:
  pdf_document:
    template: quarterly_report.tex
---

```

请参阅 [pandoc 模版](https://pandoc.org/README.html#templates) 文档，了解关于模版的更多细节。你还可以研究 [默认 LaTeX 模版](https://github.com/jgm/pandoc-templates/blob/master/default.latex) 作为示例。

### Pandoc 参数

如果你想要使用的 pandoc 特性在上面的 YAML 选项中没有对应的等价物，你可以通过传递自定义的 `pandoc_args` 来使用它们。例如：

```yaml
---
title: "Habits"
output:
  pdf_document:
    pandoc_args: ["--no-tex-ligatures"]
---

```

## 共享选项

如果你想要定义一组默认选项，让同一个目录中的多个文档共享，你可以在该目录中包含一个名为 `_output.yaml` 的文件。注意这个文件中不使用 YAML 分隔符，也不使用包裹的 output 对象。例如：

**\_output.yaml**

```yaml
pdf_document:
  toc: true
  highlight: zenburn
```

位于与 `_output.yaml` 相同目录中的所有文档都会继承它的选项。文档中显式定义的选项会覆盖共享选项文件中指定的选项。
