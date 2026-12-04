# RTF 文檔

## 概覽

創建 RTF 文檔，你需要在 markdown 文件中的 front-matter 裡聲明 `rtf_document` 的輸出類型：

```yaml
---
title: "Habits"
author: John Doe
date: March 22, 2005
output: rtf_document
---

```

## 輸出路徑

你可以通過 `path` 來定義文檔的輸出路徑。例如：

```yaml
---
title: "Habits"
output:
  rtf_document:
    path: /Exports/Habits.rtf
---

```

如果 `path` 沒有被定義，那麼 RTF 將會在相同的文件夾下生成。

## Table of Contents

你可以通過 `toc` 選項來添加目錄，以及 `toc_depth` 來控制目錄的等級。例如：

```yaml
---
title: "Habits"
output:
  rtf_document:
    toc: true
    toc_depth: 2
---

```

如果目錄深度沒有被明確指定，那麼預設為 3（意味著等級 1、2 和 3 的標題都會被包含在目錄中）。

_注意：_ 這個 TOC 和用 **Markdown Preview Enhanced** `<!-- toc -->` 生成的是不同的。

## Pandoc Arguments

如果你想要使用的 pandoc 特性在上面的 YAML 選項中沒有對應的項，你仍然可以透過傳遞自定義的 `pandoc_args` 來使用它們。例如：

```yaml
---
title: "Habits"
output:
  rtf_document:
    pandoc_args: ["--csl", "/var/csl/acs-nano.csl"]
---

```

## Shared Options

如果你想指定一組預設選項，讓同一個目錄中的多個文檔共用，你可以在該目錄中包含一個名為 `_output.yaml` 的文件。請注意，這個文件中不使用 YAML 分隔符，也不使用包裹的 output 物件。例如：

**\_output.yaml**

```yaml
rtf_document:
  toc: true
```

位於與 `_output.yaml` 相同目錄中的所有文檔都會繼承它的選項。文檔中明確定義的選項會覆蓋共享選項文件中指定的選項。
