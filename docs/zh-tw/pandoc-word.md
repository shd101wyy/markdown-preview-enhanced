# Word 文檔

## 概覽

創建 Word 文檔，你需要在 markdown 文件中的 front-matter 裡聲明 word_document 的輸出類型：

```yaml
---
title: "Habits"
author: John Doe
date: March 22, 2005
output: word_document
---

```

## 輸出路徑

你可以通過 `path` 來定義文檔的輸出路徑。例如：

```yaml
---
title: "Habits"
output:
  word_document:
    path: /Exports/Habits.docx
---

```

如果 `path` 沒有被定義，那麼 Word 將會在相同的文件夾下生成。

## Syntax Highlighting

你可以使用 `highlight` 選項來控制語法高亮的主題。例如：

```yaml
---
title: "Habits"
output:
  word_document:
    highlight: "tango"
---

```

## Style Reference

使用指定的文件作為產生 docx 文件時的樣式參考。為了獲得最佳效果，參考 docx 應該是用 pandoc 產生的 docx 文件的修改版本。參考 docx 的內容會被忽略，但它的樣式表和文件屬性（包括頁邊距、頁面大小、頁首和頁尾）會被用於新的 docx。如果命令列中沒有指定參考 docx，pandoc 會在使用者資料目錄中尋找名為 `reference.docx` 的文件（參見 --data-dir）。如果也沒有找到這個文件，就會使用合理的預設值。

```yaml
---
title: "Habits"
output:
  word_document:
    reference_docx: mystyles.docx
---

```

## Pandoc Arguments

如果你想要使用的 pandoc 特性在上面的 YAML 選項中沒有對應的項，你仍然可以透過傳遞自定義的 `pandoc_args` 來使用它們。例如：

```yaml
---
title: "Habits"
output:
  word_document:
    pandoc_args: ["--csl", "/var/csl/acs-nano.csl"]
---

```

## Shared Options

如果你想指定一組預設選項，讓同一個目錄中的多個文檔共用，你可以在該目錄中包含一個名為 `_output.yaml` 的文件。請注意，這個文件中不使用 YAML 分隔符，也不使用包裹的 output 物件。例如：

**\_output.yaml**

```yaml
word_document:
  highlight: zenburn
```

位於與 `_output.yaml` 相同目錄中的所有文檔都會繼承它的選項。文檔中明確定義的選項會覆蓋共享選項文件中指定的選項。
