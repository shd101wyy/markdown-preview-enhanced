# VS Code 版本安裝教程

這裡有如下方式安裝此插件：

## 通過 VS Code 安裝（推薦）

打開 **vscode** 編輯器，在 `Extensions` 中搜尋 `markdown-preview-enhanced`，接著點擊 `Install` 按鈕。該擴充功能需要 VS Code `1.82` 或更高版本。

您還可以在 VS Code for the Web 上安裝此擴充功能。只需打開 [VS Code for the web](https://vscode.dev/)，然後在 `Extensions` 中搜尋 `markdown-preview-enhanced`，然後點擊 `Install` 按鈕。

![screen shot 2017-07-14 at 12 23 32 am](https://user-images.githubusercontent.com/1908863/28199365-bb03a570-682a-11e7-8f65-d7d2b258d583.png)

## VS Code for the Web

在 [VS Code for the Web](https://vscode.dev/) 中，預覽、圖像、數學、Wiki 連結、反向連結和圖譜檢視都與桌面版 VS Code 中一樣運作。Web 擴充功能無法在你的電腦上運行程式，所以那裡缺少一些東西：

- 所有[導出](zh-tw/html.md)，以及 `Open in Browser`；
- `pandoc` 解析器，以及 [D2](zh-tw/diagrams.md?id=d2) 圖像；
- [圖片助手](zh-tw/image-helper.md)、[crossnote 伺服器和獨立 wiki](zh-tw/serve-and-wiki.md)；
- 命令 `Create TOC`、`Show Uploaded Images`，以及打開配置檔案的那些命令：`Customize CSS`、`Open Config Script`、`Extend Parser`、`Customize Preview Html Head`。工作區 `.crossnote` 資料夾中的檔案在你自己建立它們之後就會生效。

## 通過 GitHub 安裝

- 從 [Releases](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/releases) 下載 `markdown-preview-enhanced-*.vsix` 檔案。
- 打開 **vscode**，運行 `Extension: Install from VSIX` 命令，然後選擇你剛剛下載好的 `*.vsix` 檔案。

## DevContainer 設定

[DocuKit](https://github.com/logwolvy/docukit) 讓你無需手動安裝 MPE 和所需的依賴，就能獲得順暢、開箱即用的體驗。

[➔ 使用](zh-tw/usages.md)
