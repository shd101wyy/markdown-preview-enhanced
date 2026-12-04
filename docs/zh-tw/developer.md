# 開發者文檔

歡迎提交 pull request、回報 issue 或請求新功能！

## 為 VS Code 開發這個套件

- 擴充功能是 [vscode-markdown-preview-enhanced](https://github.com/shd101wyy/vscode-markdown-preview-enhanced)。Clone 它，執行 `pnpm install`，在 **vscode** 中打開資料夾，然後開始除錯。
- Markdown 的渲染——預覽本身、圖像、數學、導出——由它的引擎 [crossnote](https://github.com/shd101wyy/crossnote) 完成。預覽所顯示內容的更改是在那裡進行的；擴充功能把它作為依賴載入。

這兩個儲存庫都在它們的 `AGENTS.md` 中描述了如何建立和測試。

## 文檔

這些頁面位於 [markdown-preview-enhanced](https://github.com/shd101wyy/markdown-preview-enhanced) 中，由 [docsify](https://docsify.js.org/) 顯示。英文頁面是 `docs/<name>.md`；翻譯是 `docs/<language>/<name>.md`。尚無翻譯的頁面會以英文打開。

[➔ 額外](zh-tw/extra.md)
