# Bibliographies 以及 Citations

## Bibliographies

### 定义一个 Bibliography

[Pandoc](https://pandoc.org/MANUAL.html#citations) 可以自动生成不同样式的引用。为了使用这一特性，你需要通过在 YAML metadata 部分中的 `bibliography` 定义里面制定一个 bibliography 文件。例如：

```yaml
---
title: "Sample Document"
output: pdf_document
bibliography: bibliography.bib
---

```

如果你想要包含多个 bibliography 文件，那么你也可以如下定义：

```yaml
---
bibliography: [bibliography1.bib, bibliography2.bib]
---

```

bibliography 文件可以有以下类型：

| Format      | File extension |
| ----------- | -------------- |
| BibLaTeX    | .bib           |
| BibTeX      | .bibtex        |
| Copac       | .copac         |
| CSL JSON    | .json          |
| CSL YAML    | .yaml          |
| EndNote     | .enl           |
| EndNote XML | .xml           |
| ISI         | .wos           |
| MEDLINE     | .medline       |
| MODS        | .mods          |
| RIS         | .ris           |

### 行内引用

你还可以直接在 YAML metadata 里使用 `references` 项。这个应该包含了一数组的 YAML-encoded 引用，例如：

```yaml
---
references:
  - id: fenner2012a
    title: One-click science marketing
    author:
      - family: Fenner
        given: Martin
    container-title: Nature Materials
    volume: 11
    URL: "https://dx.doi.org/10.1038/nmat3283"
    DOI: 10.1038/nmat3283
    issue: 4
    publisher: Nature Publishing Group
    page: 261-263
    type: article-journal
    issued:
      year: 2012
      month: 3
---

```

### Bibliography 放置

Bibliographies 将会被放在文档的最后面。通常情况下爱，你会想要在文档的最后添上一个合适的标题：

```markdown
last paragraph...

# References
```

Bibliography 将会被插入在这个标题之后。

## Citations

### Citation 语法

引用写在方括号之内，并以分号分隔。每一个引用都必须有一个 key，由 ‘@’ 加上数据库中的引用标识符组成，还可以可选地带有一个前缀、一个定位符（locator）和一个后缀。这里有一些例子：

```
Blah blah [see @doe99, pp. 33-35; also @smith04, ch. 1].

Blah blah [@doe99, pp. 33-35, 38-39 and *passim*].

Blah blah [@smith04; @doe99].
```

`@` 前面的减号 `(-)` 会让引用中不提及作者。当作者已经在文中被提及时，这会很有用：

```
Smith says blah [-@smith04].
```

你也可以如下这样写行内引用（in-text citation）：

```
@smith04 says blah.

@smith04 [p. 33] says blah.
```

### Unused References (nocite)

如果你想要把一些条目包含进 bibliography，但又不在正文中真正引用它们，你可以定义一个虚设的 `nocite` metadata 字段，并把引用放在那里：

```
---
nocite: |
  @item1, @item2
...

@item3
```

在这个例子中，文档将只包含 `item3` 的引用，但 bibliography 将会包含 `item1`、`item2` 和 `item3` 的条目。

### Citation Styles

默认情况下，pandoc 会为引用和参考文献使用 Chicago author-date 格式。要使用其他样式，你需要在 `csl` metadata 字段中指定一个 CSL 1.0 样式文件。例如：

```yaml
---
title: "Sample Document"
output: pdf_document
bibliography: bibliography.bib
csl: biomed-central.csl
---

```

关于创建和修改 CSL 样式的入门指南可以在[这里](https://citationstyles.org/downloads/primer.html)找到。CSL 样式的仓库可以在[这里](https://github.com/citation-style-language/styles)找到。也可以浏览 https://zotero.org/styles 来轻松查找样式。

### Citations for PDF Output

默认情况下，引用由 pandoc 本身生成，它对所有输出格式都有效。当输出为 LaTeX/PDF 时，你也可以使用 LaTeX 包（例如 natbib）来生成引用；详情参见 [PDF 文档](zh-cn/pandoc-pdf.md)。
