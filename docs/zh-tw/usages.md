# 使用

打開 **Command Palette**（命令面板）(<kbd>ctrl-shift-p</kbd>，macOS 上為 <kbd>cmd-shift-p</kbd>)，輸入 `Markdown Preview Enhanced` 即可列出擴充功能的命令。在以其他語言執行的 VS Code 中，這些命令的名字已被翻譯，並以 `MPE:` 開頭。

> 本頁面介紹的是 VS Code 擴充功能。Atom 套件已[不再維護](zh-tw/installation.md)。

> 在 _Windows_ 和 _Linux_ 上，<kbd>cmd</kbd> 鍵就是 <kbd>ctrl</kbd>。

## 命令

### 打開預覽

- **Markdown Preview Enhanced: Open Preview**  
  <kbd>ctrl-shift-v</kbd>  
  在目前編輯器群組中打開預覽，並將焦點移到預覽。

- **Markdown Preview Enhanced: Open Preview to the Side**  
  <kbd>ctrl-k v</kbd>  
  在編輯器旁邊打開預覽，並保持編輯器的焦點。

- **Markdown Preview Enhanced: Open Locked Preview to the Side**  
  <kbd>ctrl-k shift-l</kbd>  
  同上，並把預覽鎖定到這個檔案。

- **Markdown Preview Enhanced: Toggle Preview Lock**  
  <kbd>ctrl-k ctrl-shift-l</kbd>  
  鎖定或解鎖預覽。鎖定的預覽不會跟隨你切換到另一個檔案；它的分頁標題會包含 `[Locked]`。

- **Markdown Preview Enhanced: Open Preview in Side Panel**  
  在次要側邊欄中顯示預覽，切換檔案時它會一直停留在那裡。面板的標題列上有鎖定、重新整理、打開來源檔案以及把預覽移到編輯器分頁的按鈕。設定 `automaticallyShowPreviewInSidePanel` 會把你打開的每個 Markdown 檔案的預覽顯示在那裡。

打開檔案時得到哪種預覽，由設定 `previewMode` 決定：

- **Single Preview**（預設）：所有編輯器共用一個預覽分頁。它顯示使用中編輯器的檔案，所以打開另一個檔案會改變它顯示的內容——除非它被鎖定。
- **Multiple Previews**：每個檔案都有自己的預覽分頁。
- **Previews Only**：Markdown 檔案以預覽而不是文字編輯器的方式打開。直接在預覽中編輯檔案：把滑鼠懸停在要更改的區塊上並選擇編輯按鈕，或右鍵點擊預覽並選擇 `Edit Markdown` → `Open In-preview Editor`。

更改設定後請重新啟動 VS Code。

### 操作筆記

- **Markdown Preview Enhanced: Open Graph View**  
  以圖譜的形式顯示工作區的筆記。請參見[反向連結與圖譜檢視](zh-tw/backlinks-and-graph.md)。

- **Markdown Preview Enhanced: Copy Block Reference**  
  在游標所在的段落沒有 `^block-id` 時為它添加一個，並複製指向它的連結。請參見[區塊引用](zh-tw/markdown-basics.md?id=區塊引用（block-id）)。只有當 `enableWikiLinkSyntax` 開啟時，這個命令才會列出。

- **Markdown Preview Enhanced: Copy Current Source Path**  
  **Markdown Preview Enhanced: Copy Current Source Relative Path**  
  複製預覽中顯示的檔案的路徑。

- **Markdown Preview Enhanced: Open Current Source in Editor**  
  **Markdown Preview Enhanced: Open Current Source in Editor and Close Preview**  
  在文字編輯器中打開預覽中顯示的檔案。

- **Markdown Preview Enhanced: Sync Preview**  
  <kbd>ctrl-shift-s</kbd>  
  把預覽捲動到編輯器中游標所在的行。

### 插入到編輯器

- **Markdown Preview Enhanced: Create TOC**  
  插入一個會在檔案儲存時更新的目錄。[文檔在這裡](zh-tw/toc.md)。

- **Markdown Preview Enhanced: Insert New Slide**  
  插入 `<!-- slide -->` 並開始 [presentation 模式](zh-tw/presentation.md)。

- **Markdown Preview Enhanced: Insert Table**  
  插入一個 Markdown 表格。

- **Markdown Preview Enhanced: Insert Page Break**  
  插入 `<!-- pagebreak -->`。

### 自定義

每一個命令都會打開一個檔案；每個檔案都有全域版本和工作區版本。請參見[設定](zh-tw/config.md)。

- **Markdown Preview Enhanced: Customize CSS (Global)**、**(Workspace)**  
  預覽的樣式。這裡有一個[快速教程](zh-tw/customize-css.md)。

- **Markdown Preview Enhanced: Open Config Script (Global)**、**(Workspace)**  
  `config.js` 腳本。

- **Markdown Preview Enhanced: Extend Parser (Global)**、**(Workspace)**  
  `parser.js` 腳本。[文檔在這裡](zh-tw/extend-parser.md)。

- **Markdown Preview Enhanced: Customize Preview Html Head (Global)**、**(Workspace)**  
  `head.html` 檔案。

### 圖片

- **Markdown Preview Enhanced: Image Helper**  
  插入圖片的連結、把圖片檔案複製到工作區，或上傳圖片。[文檔在這裡](zh-tw/image-helper.md)。
  ![screen shot 2017-06-06 at 3 42 31 pm](https://user-images.githubusercontent.com/1908863/26850896-c43be8e2-4ace-11e7-802d-6a7b51bf3130.png)

- **Markdown Preview Enhanced: Show Uploaded Images**  
  打開[全域配置資料夾](zh-tw/config.md)中的 `image_history.md` 檔案。

### 運行程式碼

- **Markdown Preview Enhanced: Run Code Chunk**  
  <kbd>shift-enter</kbd>  
  運行游標所在的 [Code Chunk](zh-tw/code-chunk.md)。

- **Markdown Preview Enhanced: Run All Code Chunks**  
  <kbd>ctrl-shift-enter</kbd>  
  運行所有 [Code Chunks](zh-tw/code-chunk.md)。

只有當設定 `enableScriptExecution` 開啟時，code chunk 才會運行。

### 切換設定

- **Markdown Preview Enhanced: Toggle Scroll Sync**  
  開啟或關閉自動捲動同步。

- **Markdown Preview Enhanced: Toggle Live Update**  
  開啟或關閉即時更新。關閉時，預覽只在檔案儲存時才渲染。

- **Markdown Preview Enhanced: Toggle Break On Single New Line**  
  開啟或關閉單一換行時的斷行。

### 翻譯

- **Markdown Preview Enhanced: Set AI Translation API Key**
- **Markdown Preview Enhanced: Translate Current Preview**
- **Markdown Preview Enhanced: Show Original Translation**  
  使用你選擇的 AI 供應商把預覽翻譯成中文。[文檔在這裡](zh-tw/ai-translation.md)。

### 架設與導出 wiki

- **Markdown Preview Enhanced: Start Crossnote Server**、**Stop Crossnote Server**  
  在瀏覽器中瀏覽工作區的筆記。

- **Markdown Preview Enhanced: Build standalone Wiki (HTML)**  
  把工作區的筆記打包成一個 HTML 檔案。[文檔在這裡](zh-tw/serve-and-wiki.md)。

## 預覽中

**右鍵點擊**預覽即可打開它的右鍵選單：

![context menu](https://user-images.githubusercontent.com/1908863/28199502-b9ba39c6-682b-11e7-8bb9-89661100389e.png)

- `Copy`（選取文字時）、`Open Graph View`、`Open in Browser`、`Translate` / `Show Original`。
- `Export`：`HTML`、`Chrome (Puppeteer)`、`PDF (Prince)`、`eBook`、`Pandoc`、`Save as Markdown` 和 `Wiki`。請參見[文檔導出](zh-tw/html.md)。
- `Edit Markdown`：在編輯器中打開檔案，或在預覽內的編輯器中打開。
- `Zen Mode`：隱藏區塊的按鈕、預覽內的編輯器和閱讀時間。
- `Image Helper`、`Sync Source`、`Zoom`。
- `Preview Theme`、`Code Block Theme`、`Reveal.js Theme`：在使用者設定中更改同名設定。

預覽周圍：

- 右上角的按鈕（滑鼠移到預覽上時顯示）可以捲回頂部、重新整理預覽（清除快取並重新渲染檔案），以及開關目錄。
- 底部的列顯示閱讀時間，並有圖譜檢視、[反向連結](zh-tw/backlinks-and-graph.md)、縮放和選單的按鈕。
- <kbd>esc</kbd> 開關預覽側邊的目錄。在幻燈片中則開關總覽。
- 預覽取得焦點時按 <kbd>ctrl-shift-s</kbd> 會把編輯器捲動到你正在閱讀的文字——即選單中的 `Sync Source` 項目。
- 按住 <kbd>ctrl</kbd>（或 <kbd>cmd</kbd>）並轉動滑鼠滾輪即可縮放預覽。縮放範圍為 20% 到 500%；選單和底部的列上也有對應的按鈕。設定 `mouseWheelZoom` 可關閉滾輪縮放。
- 點擊圖片會在全視窗顯示它。<kbd>esc</kbd> 或點擊背景即可關閉。
- 把滑鼠懸停在區塊上可以複製它的 Markdown、在預覽中編輯它，或把它以圖片的形式複製到剪貼簿。

捲動同步預設開啟：預覽跟隨編輯器中的游標，捲動預覽也會捲動編輯器。設定 `scrollSync`、`clickPreviewToRevealSource` 和 `highlightEditorSelectionInPreview` 決定同步的內容。

## 快捷鍵

| Shortcuts                             | Functionality                                  |
| ------------------------------------- | ---------------------------------------------- |
| <kbd>ctrl-shift-v</kbd>               | 打開預覽                                       |
| <kbd>ctrl-k v</kbd>                   | 在旁邊打開預覽                                 |
| <kbd>ctrl-k shift-l</kbd>             | 在旁邊打開鎖定的預覽                           |
| <kbd>ctrl-k ctrl-shift-l</kbd>        | 開關預覽鎖定                                   |
| <kbd>ctrl-shift-s</kbd>               | 同步預覽（在編輯器中）/ 同步原始碼（在預覽中） |
| <kbd>shift-enter</kbd>                | 運行 code chunk                                |
| <kbd>ctrl-shift-enter</kbd>           | 運行所有 code chunks                           |
| <kbd>esc</kbd>（在預覽中）            | 開關目錄                                       |
| <kbd>ctrl</kbd>/<kbd>cmd</kbd> + 滾輪 | 縮放預覽                                       |

## 插件設置

### VS Code

執行 `Preferences: Open Settings`，搜尋 `@ext:shd101wyy.markdown-preview-enhanced` 即可看到擴充功能的每一個設定。在 `settings.json` 中，設定以 `markdown-preview-enhanced.` 開頭。

![package settings](https://user-images.githubusercontent.com/1908863/28199551-2719acb8-682c-11e7-8163-e064ad8fe41c.png)

所有設定都記錄在[設定](zh-tw/settings.md)中。

### Atom

要打開插件設置，請按 <kbd>cmd-shift-p</kbd>，然後選擇 `Settings View: Open`，再點擊 `Packages`。

在 `Installed Packages` 下面搜索 `markdown-preview-enhanced`：  
![screen shot 2017-06-06 at 3 57 22 pm](https://user-images.githubusercontent.com/1908863/26851561-d6b1ca30-4ad0-11e7-96fd-6e436b5de45b.png)

點擊 `Settings` 按鈕：

![screen shot 2017-07-14 at 12 35 13 am](https://user-images.githubusercontent.com/1908863/28199574-50595dbc-682c-11e7-9d94-264e46387da8.png)

[➔ Markdown 基本要素](zh-tw/markdown-basics.md)
