# Custom 文檔

## 概覽

**Custom Document** 給予你 `pandoc` 的所有力量。  
創建自定義文檔，你需要在 markdown 文件中的 front-matter 裡聲明 `custom_document` 的輸出類型，並且 `path` 項是**必須**被定義的：

下面的是一個展示了類似於 [PDF 文檔導出](zh-tw/pdf.md) 的例子：

```yaml
---
title: "Habits"
author: John Doe
date: March 22, 2005
output:
  custom_document:
    path: /Exports/test.pdf
    toc: true
---

```

下面的是一個展示了類似於 [beamer presentation](zh-tw/pandoc-beamer.md) 的例子：

```yaml
---
title: "Habits"
author: John Doe
date: March 22, 2005
output:
  custom_document:
    path: /Exports/test.pdf
    pandoc_args: ["-t", "beamer"]
---

```

## Pandoc Arguments

如果你想要使用的 pandoc 特性在上面的 YAML 選項中沒有對應的項，你仍然可以透過傳遞自定義的 `pandoc_args` 來使用它們。例如：

```yaml
---
title: "Habits"
output:
  custom_document:
    path: /Exports/test.pdf
    pandoc_args: ["--no-tex-ligatures"]
---

```

## Shared Options

如果你想指定一組預設選項，讓同一個目錄中的多個文檔共用，你可以在該目錄中包含一個名為 `_output.yaml` 的文件。請注意，這個文件中不使用 YAML 分隔符，也不使用包裹的 output 物件。例如：

**\_output.yaml**

```yaml
custom_document:
  toc: true
  highlight: zenburn
```

位於與 `_output.yaml` 相同目錄中的所有文檔都會繼承它的選項。文檔中明確定義的選項會覆蓋共享選項文件中指定的選項。
