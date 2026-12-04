# AI 翻譯

Markdown Preview Enhanced 可以用你選擇的 AI 供應商（provider）顯示翻譯成中文的筆記預覽。翻譯會取代預覽中的原文；檔案本身不會被更改。

## 設定方法

1. 設定 `aiTranslationProvider` 和 `aiTranslationModel`，例如 `openai` 和 `gpt-4o-mini`。供應商是 [`@earendil-works/pi-ai`](https://www.npmjs.com/package/@earendil-works/pi-ai) 的供應商列表中的一個 id，例如 `openai`、`anthropic`、`deepseek`、`minimax-cn`、`google`、`groq`、`mistral`、`openrouter`、`xai` 或 `zai`。
2. 執行 `Markdown Preview Enhanced: Set AI Translation API Key` 並輸入該供應商的金鑰。金鑰保存在 VS Code 的祕密儲存體中，而不是檔案裡。

在你翻譯筆記之前，不會向供應商發送任何內容。

## 翻譯筆記

打開筆記的預覽，然後執行 `Markdown Preview Enhanced: Translate Current Preview`，或者右鍵點擊預覽並選擇 `Translate`。

- 筆記的第一次翻譯會在一個請求中發送整份文件。翻譯在送達時即顯示在預覽中。
- 之後的翻譯只發送自上次以來有更改的區塊。已翻譯的區塊會按翻譯它們的供應商與模型，快取在[全域配置資料夾](zh-tw/config.md)的 `ai-translation-cache/blocks` 資料夾中。
- 預覽的目錄是翻譯後文件的目錄。[導出](zh-tw/html.md)寫入的是磁碟上的原始檔案；翻譯不會被導出。
- 請求會寫入輸出頻道 `MPE AI Translation`。

開啟設定 `aiTranslationAutoUpdate` 後，當預覽顯示翻譯時，有更改的區塊會在你停止輸入 3 秒後被再次翻譯。它預設為關閉，這樣不會在你沒有操作時發出請求。

## 顯示原文

執行 `Markdown Preview Enhanced: Show Original Translation`，或者右鍵點擊預覽並選擇 `Show Original`。重新整理預覽的按鈕也會結束翻譯。

> 翻譯的語言是中文，無法更改。
>
> 選單中的 `Translate` 項目在 VS Code for the Web 中不會顯示。

[➔ 設定](zh-tw/settings.md)
