# 開發者文檔

歡迎提交 pull request、回報 issue 或請求新功能！

## 為 VS Code 開發這個套件

- 擴充功能是 [vscode-markdown-preview-enhanced](https://github.com/shd101wyy/vscode-markdown-preview-enhanced)。複製（clone）它、執行 `pnpm install`、在 **vscode** 中打開資料夾，然後開始除錯。
- Markdown 的渲染——預覽本身、圖表、數學、導出——由它的引擎 [crossnote](https://github.com/shd101wyy/crossnote) 完成。要改變預覽顯示的內容，就要在那裡修改；擴充功能把它作為依賴載入。

這兩個儲存庫都在各自的 `AGENTS.md` 中說明了如何建置和測試它們。

## 文檔

這些頁面位於 [markdown-preview-enhanced](https://github.com/shd101wyy/markdown-preview-enhanced) 中，由 [docsify](https://docsify.js.org/) 顯示。英文頁面是 `docs/<name>.md`；翻譯是 `docs/<language>/<name>.md`。尚無翻譯的頁面會以英文打開。

[➔ 額外](zh-tw/extra.md)
