# Pandoc

**Markdown Preview Enhanced** 支持類似於 `RStudio Markdown` 的 `pandoc document export` 特性。  
要使用這一特性，你需要安裝好 [pandoc](https://pandoc.org/)。  
Pandoc 的安裝說明可以參考 [這裡](https://pandoc.org/installing.html)。  
你可以通過右鍵點擊預覽來使用 `pandoc document export`，你會在右鍵選單中看到它。

---

## Pandoc Parser

預設情況下， **Markdown Preview Enhanced** 使用 [markdown-it](https://github.com/markdown-it/markdown-it) 來轉換 markdown。  
你也可以通過設定 `markdownParser` 把它設為 `pandoc` 解析器。`pandoc` 解析器在 VS Code for the Web 中不可用。

![Screen Shot 2017-03-07 at 10:05.25 PM](https://i.imgur.com/NdCJBgR.png)

你還可以為單獨的文件設置 pandoc 的參數通過編寫 front-matter：

```markdown
---
pandoc_args: ["--toc", "--toc-depth=2"]
---
```

筆記的 `pandoc_args` 只有在設定 `enableScriptExecution` 開啟時才會被使用，因為它們讓筆記選擇 pandoc 運行的程式。設定 `pandocArguments` 則始終被使用。

請注意，如果在你的 front-matter 中寫有 `references` 或者 `bibliography`，那麼 `--citeproc` 將會被自動添加。

**請注意**：這一特性依舊是實驗性質的。請隨意發表你的看法以及建議。  
**已知的問題 & 局限**:

1. `ebook` 導出有問題。
2. `Code Chunk` 有時候有問題。

## Front-Matter

`pandoc document export` 要求編寫 `front-matter`。  
如果你想了解更多的關於如何編寫 `front-matter` 的信息，請查看 [這裡](https://jekyllrb.com/docs/frontmatter/)。

## 文檔導出

你不是必須使用我上面提到的 `Pandoc Parser` 才可以使用 Pandoc 導出文件。

以下的文件類型是支持的，**更多的文件類型可能會在未來添加。**  
（一些例子引用於 [RStudio Markdown](https://rmarkdown.rstudio.com/formats.html)）  
點擊以下的鏈接查看如何導出相應的文件類型。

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

這樣每次當你保存你的 markdown 文件時，pandoc 將會自動運行。這需要設定 `enableScriptExecution`：沒有它，保存不會啟動 pandoc 導出。

## 文章

- [Bibliographies and Citations](zh-tw/pandoc-bibliographies-and-citations.md)

## 注意

在預覽中由腳本繪製的圖像——`mermaid`、`pele`、`wavedrom`、`Vega` 和 `Vega-lite`——會像 `PlantUML` 和 `GraphViz` 一樣被導出為 PNG 圖片。`d2`、`tikz` 和其餘的則保持為程式碼區塊。請參見[圖像](zh-tw/diagrams.md)。  
[code chunk](zh-tw/code-chunk.md) 與 `pandoc document export` 部分相容：chunks 不會被此導出再次運行，它們在預覽中最後一次的輸出會被寫入檔案。  
[幻燈片](zh-tw/presentation.md)的 `<!-- slide -->` 標記會被省略。
