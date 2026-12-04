# 保存為 Markdown

**Markdown Preview Enhanced** 支援編譯成 **GitHub Flavored Markdown**，讓導出的 markdown 檔案可以包含所有圖表（以 png 圖片呈現）、code chunks（隱藏起來，只包含結果）、數學排版（以圖片呈現）等等，以便發布到 GitHub。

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
指定要把生成的圖片保存在哪裡。例如，`/assets` 表示所有圖片都會存到專案資料夾下的 `assets` 目錄中。如果沒有提供 **image_dir**，就會使用設定 `imageFolderPath`。預設為 `/assets`。

**path** `可選`  
指定要把你的 markdown 檔案輸出到哪裡。如果沒有指定 **path**，就會以 `filename_.md` 作為輸出檔案。

**ignore_from_front_matter** `可選`  
如果設為 `false`，`markdown` 欄位就會被包含在 front-matter 中。

**absolute_image_path** `可選`  
決定使用絕對還是相對的圖片路徑。

數學表達式會變成來自設定 `mathRenderingOnlineService` 之服務的圖片。

## 圖表

在預覽中由腳本繪製的圖表會被存成 PNG 圖片：`mermaid`、`pele`、`wavedrom`、`puml` 和 `plantuml`、`viz` 和 `dot`、`vega`、`vega-lite`。`d2`、`tikz`、`bitfield`、`wsd` 和 Kroki 圖表則保持為程式碼區塊。請參見[圖表](zh-tw/diagrams.md)。

## 保存時自動導出

添加 front-matter 如下：

```yaml
---
export_on_save:
  markdown: true
---

```

這樣每次你保存 markdown 原始檔案時，都會生成 markdown 檔案。

## 已知問題

- 數學表達式可能顯示有問題。

[➔ crossnote 伺服器與獨立 wiki](zh-tw/serve-and-wiki.md)
