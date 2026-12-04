# HTML 導出

## 使用

右鍵點擊預覽，然後點擊 `HTML` 標籤。  
接著選擇：

- `HTML (offline)`
  選擇這個選項如果你要離線使用這個 html 文件。
- `HTML (cdn hosted)`
  選擇這個選項如果你要遠端或在伺服器上使用這個 html 文件。

![screen shot 2017-07-14 at 1 14 28 am](https://user-images.githubusercontent.com/1908863/28200455-d5a12d60-6831-11e7-8572-91d3845ce8cf.png)

檔案 `<name>.html` 會被寫在 Markdown 檔案的旁邊。`HTML (offline)` 會把腳本和樣式放進檔案裡；即使這樣，MathJax 仍然是從 CDN 載入的。

## 設置

預設值：

```yaml
---
html:
  embed_local_images: false
  embed_svg: true
  offline: false
  toc: undefined
  export_color_scheme: theme

print_background: false
---

```

如果 `embed_local_images` 被設置為 `true`，那麼所有的本地圖片將會被嵌入為 `base64` 格式。

要在側邊顯示目錄，你需要在擴充功能的設定中設定 [enableScriptExecution](zh-tw/settings.md)。

如果 `toc` 被設置為 `false`，那麼邊欄目錄將會被隱藏。如果 `toc` 被設置為 `true`，那麼邊欄目錄將會被缺省啟動並顯示。如果 `toc` 沒有被設置，那麼缺省邊欄目錄將會被啟動，但是並不顯示。

`export_color_scheme` 是 `theme` 或 `auto`，如同設定 [exportColorScheme](zh-tw/settings.md)。`auto` 讓檔案跟隨讀者系統的色彩配置。

此導出在 VS Code for the Web 中不可用。

## 保存時自動導出

添加 front-matter 如下：

```yaml
---
export_on_save:
  html: true
---

```

這樣當你保存你的 markdown 文件時，html 文件將會被自動導出。
