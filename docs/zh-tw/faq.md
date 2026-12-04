# FAQ

1. **找不到這個擴充功能？**  
   請搜尋它的全名：`markdown-preview-enhanced`。

2. **我導出了一個 html 檔案，想把它部署到自己的遠端伺服器上，但是數學排版（MathJax 或 KaTeX）不能正常顯示，該怎麼辦？**  
   用 `HTML (offline)` 導出：它會把腳本和樣式放進檔案裡。即使這樣，MathJax 仍然是從 CDN 載入的，所以讀者必須保持連線。KaTeX 所需的一切都在檔案裡。

3. **我導出了一個 presentation 的 html 檔案，想把它放到我的 GitHub Page 上或遠端部署？**  
   請參考上一個問題。

4. **我想要深色風格的預覽，該怎麼做？**  
   右鍵點擊預覽，選擇 `Preview Theme` 和一個深色主題。或者更改設定 `previewTheme`。  
   設定 `previewColorScheme` 會跟隨 VS Code 或系統的色彩主題，在預覽的淺色與深色主題之間切換。  
   你也可以執行 `Markdown Preview Enhanced: Customize CSS (Global)` 命令，然後修改 `style.less` 檔案。請參見[自定義 CSS](zh-tw/customize-css.md)。

5. **預覽特別特別卡，該怎麼做？**  
   當你的 Markdown 檔案太大，或者寫了太多數學式或圖表時，可能會出現這種情況。  
   因此我建議你關閉 `Live Update` 功能。  
   可以執行 `Markdown Preview Enhanced: Toggle Live Update` 來關閉它。或者調高設定 `liveUpdateDebounceMs`。

6. **快捷鍵沒用啊？**  
   執行 `Preferences: Open Keyboard Shortcuts` 並搜尋該命令，看看是否有另一個命令占用了相同的按鍵。如果找不到原因，請在 GitHub 上發個 issue。

7. **code chunk 運行不了？**  
   只有當設定 `enableScriptExecution` 開啟時，code chunk 才會運行。請參見 [Code Chunk](zh-tw/code-chunk.md)。

8. **PlantUML 圖表畫不出來？**  
   擴充功能本身不附帶 `plantuml.jar`。請設定 `plantumlJarPath` 或 `plantumlServer`。請參見[圖表](zh-tw/diagrams.md)。

9. **VS Code for the Web 中沒有提供某個導出？**  
   Web 擴充功能無法運行程式，所以那裡沒有導出。請參見[VS Code 版安裝](zh-tw/vscode-installation.md)。
