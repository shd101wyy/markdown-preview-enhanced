# Chrome (Puppeteer) 導出

## 准備

你需要預先安裝好 [Chrome 瀏覽器](https://www.google.com/chrome/)。

> 這裡有一個叫做 `chromePath`的插件設置允許你自定義 chrome 的運行路徑。預設條件下你無需修改它。MPE 插件會自動尋找 chrome 的運行路徑。

此導出在 VS Code for the Web 中不可用。

## 使用

右鍵點擊預覽，選擇 `Chrome (Puppeteer)`。接著選擇 `PDF`、`PNG` 或 `JPEG`。檔案 `<name>.pdf`、`<name>.png` 或 `<name>.jpeg` 會被寫在 Markdown 檔案的旁邊。

幻燈片列印時每張幻燈片一頁。請參見[幻燈片制作](zh-tw/presentation.md)。

## 設置 Puppeteer

你可以通過 front-matter 來設置 [PDF](https://pptr.dev/api/puppeteer.pdfoptions) 和 [Screenshot](https://pptr.dev/api/puppeteer.screenshotoptions) 的文件導出。例如：

```yaml
---
puppeteer:
  landscape: true
  format: "A4"
  timeout: 3000 # <= 特殊設置，意味著等待（waitFor） 3000 毫秒
---

```

預設情況下，PDF 的每一邊都有 `1cm` 的邊距，而整個頁面會被寫入一個 PNG 或 JPEG 檔案。

設定 `chromePath`、`puppeteerArgs` 和 `puppeteerWaitForTimeout` 記錄在[設定](zh-tw/settings.md)中。只有當 `printBackground` 開啟時，PDF 才會列印背景。

## 保存時自動導出

```yaml
---
export_on_save:
  puppeteer: true # 保存文件時導出 PDF
  # puppeteer: "png" # 保存文件時導出 PNG
  # puppeteer: ["pdf", "png"] # 保存文件時導出兩者
---

```

## 自定義 CSS

<kbd>cmd-shift-p</kbd> 然後運行 `Markdown Preview Enhanced: Customize CSS (Global)` 命令打開 `style.less` 文件後，添加並修改以下的代碼：

```less
.markdown-preview.markdown-preview {
  @media print {
    // your code here
  }
}
```
