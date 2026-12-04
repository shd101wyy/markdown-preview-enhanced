# crossnote 伺服器與獨立 wiki

這兩個功能都作用於工作區資料夾中的 Markdown 檔案。兩者在 VS Code for the Web 中都不可用。

## crossnote 伺服器

執行 `Markdown Preview Enhanced: Start Crossnote Server`，即可在瀏覽器分頁中瀏覽和編輯工作區的筆記。VS Code 會顯示訊息 `crossnote server is running at http://127.0.0.1:3000` 以及 `Open in browser` 按鈕。

這個頁面就是擴充功能的那個預覽，套用工作區的[配置](zh-tw/config.md)，並且有自己的編輯器：

- 用 <kbd>ctrl-p</kbd>（macOS 上為 <kbd>cmd-p</kbd>）選擇檔案，用分頁打開檔案，把頁面分割成窗格，並切換到 zen mode。
- 預覽跟隨檔案：當檔案在磁碟上被更改時——無論是哪個程式更改的——它都會重新渲染。
- 在預覽內的編輯器中編輯筆記；更改會立即寫入檔案。點擊任務清單的方框也會寫入檔案。
- 可以運行 [Code Chunks](zh-tw/code-chunk.md)，右鍵選單中的[導出](zh-tw/html.md)可以使用，還有整個工作區的[圖譜檢視](zh-tw/backlinks-and-graph.md)。

伺服器只監聽 `127.0.0.1`，所以無法從另一台電腦存取，而且它不要求密碼。連接埠來自設定 `crossnoteServePort`（預設為 `3000`）。預設連接埠被占用時，會使用下一個空閒的；自己選擇的連接埠必須是空閒的。

執行 `Markdown Preview Enhanced: Stop Crossnote Server` 即可停止它。關閉 VS Code 時它也會停止。

## 獨立 wiki

執行 `Markdown Preview Enhanced: Build standalone Wiki (HTML)`，或在預覽的右鍵選單中選擇 `Export` → `Wiki`，把工作區的筆記打包成**一個 HTML 檔案**。這個檔案在任何瀏覽器中都能打開：不需要伺服器，也不需要擴充功能。

- 它包含工作區資料夾中的每一個 Markdown 檔案（`.md`、`.markdown`、`.mdx`），每個都預先渲染好。`node_modules`、`.git` 和以點開頭的資料夾會被排除，`.gitignore` 排除的內容也一樣。
- 它打開時的編輯器與 crossnote 伺服器的相同：分頁、分割窗格、<kbd>ctrl-p</kbd>（<kbd>cmd-p</kbd>）的檔案選擇器，以及 zen mode。
- 筆記之間的連結、[Wiki 連結](zh-tw/markdown-basics.md?id=wiki-連結（wikilinks）)、圖像、數學、側邊的目錄、縮放、圖譜檢視和反向連結都可以使用。預覽、程式碼區塊和幻燈片的主題可以在右鍵選單中切換。
- 本地圖片會嵌入檔案中。來自網路的圖片也會被下載一次並嵌入（每張最多 8 MB）；無法取得的圖片保留它的位址。
- 這個 wiki 是唯讀的：不能編輯筆記，不能運行 code chunks，也沒有導出。

無法渲染的筆記會被排除。對於大量的筆記，檔案會變得很大，因為每一篇筆記和每一張圖片都在裡面。由 MathJax 繪製的數學是從 CDN 載入的，所以讀者必須在線；KaTeX 則是檔案的一部分。

[➔ 配置](zh-tw/config.md)
