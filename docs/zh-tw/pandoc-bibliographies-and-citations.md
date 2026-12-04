# Bibliographies 以及 Citations

## Bibliographies

### 定義一個 Bibliography

[Pandoc](https://pandoc.org/MANUAL.html#citations) 可以自動生成不同樣式的引用。為了使用這一特性，你需要通過在 YAML metadata 部分中的 `bibliography` 定義裡面制定一個 bibliography 文件。例如：

```yaml
---
title: "Sample Document"
output: pdf_document
bibliography: bibliography.bib
---

```

如果你想要包含多個 bibliography 文件，那麼你也可以如下定義：

```yaml
---
bibliography: [bibliography1.bib, bibliography2.bib]
---

```

bibliography 文件可以有以下類型：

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

### 行內引用

你還可以直接在 YAML metadata 裡使用 `references` 項。這個應該包含了一數組的 YAML-encoded 引用，例如：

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

Bibliographies 將會被放在文檔的最後面。通常情況下愛，你會想要在文檔的最後添上一個合適的標題：

```markdown
last paragraph...

# References
```

Bibliography 將會被插入在這個標題之後。

## Citations

### Citation 語法

Citations go inside square brackets and are separated by semicolons. Each citation must have a key, composed of 『@』 + the citation identifier from the database, and may optionally have a prefix, a locator, and a suffix. Here are some examples:

```
Blah blah [see @doe99, pp. 33-35; also @smith04, ch. 1].

Blah blah [@doe99, pp. 33-35, 38-39 and *passim*].

Blah blah [@smith04; @doe99].
```

在 `@` 之前的一個減號 `(-)` 會在引用中省略對作者的提及。當作者已經在正文中被提到時，這會很有用：

```
Smith says blah [-@smith04].
```

You can also write an in-text citation, as follows:

```
@smith04 says blah.

@smith04 [p. 33] says blah.
```

### Unused References (nocite)

如果你想把一些條目包含在 bibliography 中但實際上不在正文中引用它們，你可以定義一個虛擬的 `nocite` metadata 項，並把引用放在那裡：

```
---
nocite: |
  @item1, @item2
...

@item3
```

在這個例子中，文檔將只包含 `item3` 的引用，但 bibliography 將包含 `item1`、`item2` 和 `item3` 的條目。

### Citation Styles

預設情況下，pandoc 會對引用和參考文獻使用 Chicago author-date 格式。要使用其他樣式，你需要在 `csl` metadata 欄位中指定一個 CSL 1.0 樣式檔案。例如：

```yaml
---
title: "Sample Document"
output: pdf_document
bibliography: bibliography.bib
csl: biomed-central.csl
---

```

A primer on creating and modifying CSL styles can be found [here](https://citationstyles.org/downloads/primer.html). A repository of CSL styles can be found [here](https://github.com/citation-style-language/styles). See also https://zotero.org/styles for easy browsing.

### Citations for PDF Output

預設情況下，引用由 pandoc 本身生成，適用於所有輸出格式。當輸出為 LaTeX/PDF 時，你也可以使用 LaTeX 套件（例如 natbib）來生成引用；詳情請參見 [PDF 文檔](zh-tw/pandoc-pdf.md)。
