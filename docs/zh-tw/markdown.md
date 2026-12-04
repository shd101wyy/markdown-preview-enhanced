# 保存為 Markdown

**Markdown Preview Enhanced** 支援編譯到 **GitHub Flavored Markdown**。這麼做是為了使導出的 markdown 文件可以包含所有的繪制的圖形（為 png 圖片），code chunks，以及數學表達式（圖片形式）等等以方便於發布到 GitHub。

## 使用

右鍵點擊預覽，然後選擇 `Save as Markdown`。

[Code Chunks](zh-tw/code-chunk.md) 不會被此導出再次運行：請先在預覽中運行它們，它們最後一次的輸出會被寫入檔案。

## 設置

你可以通過 front-matter 來設置圖片的保存路徑以及輸出路徑。

```yaml
---
markdown:
  image_dir: /assets
  path: output.md
  ignore_from_front_matter: true
  absolute_image_path: false
---

```

**image_dir** `可選`  
定義了哪裡將保存你的圖片。例如，`/assets` 意味著所有的圖片將會被保存到項目目錄下的 `assets` 文件夾內。如果 **image_dir** 沒有被定義，那麼設定 `imageFolderPath` 將會被使用。預設為 `/assets`。

**path** `可選`  
定義了哪裡輸出你的 markdown 文件。如果 **path** 沒有被定義，`filename_.md` 將會被使用。

**ignore_from_front_matter** `可選`  
如果設置為 `false`，那麼 `markdown` 將會被包含於導出的文件中的 front-matter 中。

**absolute_image_path** `可選`  
是否使用絕對（相對於項目文件夾）圖片路徑。

數學表達式會變成來自設定 `mathRenderingOnlineService` 之服務的圖片。

## 圖像

在預覽中由腳本繪製的圖像會被存成 PNG 圖片：`mermaid`、`pele`、`wavedrom`、`puml` 和 `plantuml`、`viz` 和 `dot`、`vega`、`vega-lite`。`d2`、`tikz`、`bitfield`、`wsd` 和 Kroki 圖像則保持為程式碼區塊。請參見[圖像](zh-tw/diagrams.md)。

## 保存時自動導出

添加 front-matter 如下：

```yaml
---
export_on_save:
  markdown: true
---

```

這樣每次當你保存你的 markdown 文件時，目標 markdown 將會自動被導出。

## 已知問題

- 數學表達式可能顯示有問題。

[➔ crossnote 伺服器與獨立 wiki](zh-tw/serve-and-wiki.md)
