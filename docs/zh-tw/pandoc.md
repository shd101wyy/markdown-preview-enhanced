# Pandoc

**Markdown Preview Enhanced** 支援類似於 `RStudio Markdown` 的 `pandoc document export` 特性。  
要使用這項功能，你需要安裝好 [pandoc](https://pandoc.org/)。  
Pandoc 的安裝說明可以在[這裡](https://pandoc.org/installing.html)找到。  
右鍵點擊預覽即可使用 `pandoc document export`，你會在右鍵選單中看到它。

---

## Pandoc Parser

預設情況下， **Markdown Preview Enhanced** 使用 [markdown-it](https://github.com/markdown-it/markdown-it) 來轉換 markdown。  
你也可以通過設定 `markdownParser` 把它設為 `pandoc` 解析器。`pandoc` 解析器在 VS Code for the Web 中不可用。

![Screen Shot 2017-03-07 at 10:05.25 PM](https://i.imgur.com/NdCJBgR.png)

你也可以透過編寫 front-matter 為個別檔案設定 pandoc 參數：

```markdown
---
pandoc_args: ["--toc", "--toc-depth=2"]
---
```

筆記的 `pandoc_args` 只有在設定 `enableScriptExecution` 開啟時才會被使用，因為它們讓筆記選擇 pandoc 要執行的程式。設定 `pandocArguments` 則一律會被使用。

請注意，如果你的 front-matter 中有 `references` 或 `bibliography`，就會自動加上 `--citeproc`。

**請注意**：這項功能仍處於實驗階段。歡迎隨時提出問題或建議。  
**已知的問題 & 局限**：

1. `ebook` 導出有問題。
2. `Code Chunk` 有時候有問題。

## Front-Matter

`pandoc document export` 要求編寫 `front-matter`。  
如果你想了解更多的關於如何編寫 `front-matter` 的資訊，請查看 [這裡](https://jekyllrb.com/docs/frontmatter/)。

## 文檔導出

你不一定要使用上面提到的 `Pandoc Parser` 才能導出檔案。

目前支援以下格式，**未來會支援更多格式。**  
（一些例子引用於 [RStudio Markdown](https://rmarkdown.rstudio.com/formats.html)）  
點擊以下的連結查看如何導出相應的檔案類型。

- [PDF](zh-tw/pandoc-pdf.md)
- [Word](zh-tw/pandoc-word.md)
- [RTF](zh-tw/pandoc-rtf.md)
- [Beamer](zh-tw/pandoc-beamer.md)

你還可以創建你自己的自定義文檔：

- [custom](zh-tw/pandoc-custom.md)

## 保存時自動導出

添加 front-matter 如下：

```yaml
---
export_on_save:
  pandoc: true
---

```

這樣每次當你保存你的 markdown 檔案時，pandoc 將會自動運行。這需要設定 `enableScriptExecution`：沒有它，保存不會啟動 pandoc 導出。

## 文章

- [Bibliographies and Citations](zh-tw/pandoc-bibliographies-and-citations.md)

## 注意

在預覽中由腳本繪製的圖表——`mermaid`、`pele`、`wavedrom`、`Vega` 和 `Vega-lite`——會像 `PlantUML` 和 `GraphViz` 一樣被導出為 PNG 圖片。`d2`、`tikz` 和其餘的則保持為程式碼區塊。請參見[圖表](zh-tw/diagrams.md)。  
[code chunk](zh-tw/code-chunk.md) 與 `pandoc document export` 部分相容：chunks 不會被此導出再次運行，它們在預覽中最後一次的輸出會被寫入檔案。  
[幻燈片](zh-tw/presentation.md)的 `<!-- slide -->` 標記會被省略。
