# HTML 導出

## 使用

在預覽上按右鍵，點擊 `HTML` 分頁。  
然後選擇：

- `HTML (offline)`
  如果你只打算在本地使用這個 html 檔案，就選擇這個選項。
- `HTML (cdn hosted)`
  如果你想遠端部署你的 html 檔案，就選擇這個選項。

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

如果 `embed_local_images` 設為 `true`，所有本地圖片都會以 `base64` 格式嵌入。

要生成側邊目錄，你需要在擴充功能的設定中設定 [enableScriptExecution](zh-tw/settings.md)。

如果 `toc` 設為 `false`，側邊目錄就會停用。如果 `toc` 設為 `true`，側邊目錄就會啟用並顯示。如果沒有指定 `toc`，側邊目錄就會啟用，但不顯示。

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

這樣每次你保存 markdown 檔案時，就會自動生成 html 檔案。
