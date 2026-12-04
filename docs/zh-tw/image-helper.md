# 圖片助手

圖片助手幫助你快速地複製以及上傳圖片。

## 使用

你可以執行 `Markdown Preview Enhanced: Image Helper` 命令來打開圖片助手，或者右鍵點擊預覽，然後選擇 `Image Helper` 選項。圖片助手在預覽內打開，所以必須有一個 Markdown 檔案被打開並顯示其預覽。

![Screen Shot 2017-08-06 at 10.06.48 PM](https://i.loli.net/2017/08/07/5987d95bae68b.png)

- **Link**：輸入圖片的位址，然後按 <kbd>enter</kbd>。指向該圖片的連結會被插入編輯器。
- **Copy image to … folder**：把圖片檔案拖放到方框上，或點擊方框選擇檔案。每個檔案都會被複製到設定 `imageFolderPath` 所指的資料夾——預設為工作區根目錄下的 `assets`——並插入指向它的連結。
- **Upload**：把圖片檔案拖放到方框上，或點擊方框選擇檔案。每個檔案都會被上傳，並插入指向它的連結。下拉選單選擇服務，即設定 `imageUploader`：`imgur`、`sm.ms` 或 `qiniu`。Qiniu 需要設定 `qiniuAccessKey`、`qiniuSecretKey`、`qiniuBucket` 和 `qiniuDomain`。

命令 `Markdown Preview Enhanced: Show Uploaded Images` 會打開[全域配置資料夾](zh-tw/config.md)中的 `image_history.md` 檔案。

> 在 VS Code 中不支援把圖片貼上到編輯器，或把圖片檔案拖放到編輯器上。請使用圖片助手來完成。

這些設定記錄在[設定](zh-tw/settings.md)中。

[➔ AI 翻譯](zh-tw/ai-translation.md)
