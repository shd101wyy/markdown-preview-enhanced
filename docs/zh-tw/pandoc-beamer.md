# Beamer 文檔

## 概覽

要從 **Markdown Preview Enhanced** 建立 Beamer 簡報，你需要在 markdown 文件中的 front-matter 裡聲明 `beamer_presentation` 的輸出類型。  
你可以使用 `#` 和 `##` 標題標籤來建立按章節劃分的幻燈片（你也可以使用分割線 (`----`) 建立一張沒有標題的新幻燈片）。
例如，下面是一個簡單的幻燈片範例：

```markdown
---
title: "Habits"
author: John Doe
date: March 22, 2005
output: beamer_presentation
---

# In the morning

## Getting up

- Turn off alarm
- Get out of bed

## Breakfast

- Eat eggs
- Drink coffee

# In the evening

## Dinner

- Eat spaghetti
- Drink wine

---

![picture of spaghetti](images/spaghetti.jpg)

## Going to sleep

- Get in bed
- Count sheep
```

## 輸出路徑

你可以通過 `path` 來定義文檔的輸出路徑。例如：

```yaml
---
title: "Habits"
output:
  beamer_presentation:
    path: /Exports/Habits.pdf
---

```

如果 `path` 沒有被定義，那麼文檔將會在相同的文件夾下生成。

## Incremental Bullets

你可以透過新增 `incremental` 選項來逐步渲染項目符號：

```yaml
---
output:
  beamer_presentation:
    incremental: true
---

```

如果你只想讓某些幻燈片逐步渲染項目符號，而其他幻燈片不這樣，可以使用以下語法：

```markdown
> - Eat eggs
> - Drink coffee
```

## Themes

你可以使用 `theme`、`colortheme` 和 `fonttheme` 選項來指定 Beamer 主題：

```yaml
---
output:
  beamer_presentation:
    theme: "AnnArbor"
    colortheme: "dolphin"
    fonttheme: "structurebold"
---

```

## Table of Contents

`toc` 選項指定在簡報開頭包含一個目錄（目錄中只會包含 1 級標題）。例如：

```yaml
---
output:
  beamer_presentation:
    toc: true
---

```

## Slide Level

`slide_level` 選項定義用來劃分個別幻燈片的標題層級。預設情況下，這個層級是文檔中某處緊接著內容而不是另一個標題的最高標題層級。可以透過明確指定 `slide_level` 來覆蓋這個預設值：

```yaml
---
output:
  beamer_presentation:
    slide_level: 2
---

```

## 語法高亮

`highlight` 選項定義了高亮的樣式。支持的樣式包括 「default」，「tango」，「pygments」，「kate」，「monochrome」，「espresso」，「zenburn」，以及 「haddock」 （設置 null 來禁用語法高亮）：

例如：

```yaml
---
title: "Habits"
output:
  beamer_presentation:
    highlight: tango
---

```

## Pandoc Arguments

如果你想要使用的 pandoc 特性在上面的 YAML 選項中沒有對應的項，你仍然可以透過傳遞自定義的 `pandoc_args` 來使用它們。例如：

```yaml
---
title: "Habits"
output:
  beamer_presentation:
    pandoc_args: ["--no-tex-ligatures"]
---

```

## Shared Options

如果你想指定一組預設選項，讓同一個目錄中的多個文檔共用，你可以在該目錄中包含一個名為 `_output.yaml` 的文件。請注意，這個文件中不使用 YAML 分隔符，也不使用包裹的 output 物件。例如：

**\_output.yaml**

```yaml
beamer_presentation:
  toc: true
```

位於與 `_output.yaml` 相同目錄中的所有文檔都會繼承它的選項。文檔中明確定義的選項會覆蓋共享選項文件中指定的選項。
