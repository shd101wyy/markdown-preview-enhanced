# 設定

擴充功能的所有設定都是 VS Code 的設定。執行 `Preferences: Open Settings` 並搜尋 `@ext:shd101wyy.markdown-preview-enhanced`，或編輯 `settings.json`（其中每個設定都以 `markdown-preview-enhanced.` 開頭）。下面的表格省略了這個前綴。

預覽主題、程式碼區塊主題和幻燈片主題也可以從[預覽的右鍵選單](zh-tw/usages.md?id=預覽中)更改。

## 預覽

| Setting                                         | Default                                                               | Description                                                                                                                                                          |
| ----------------------------------------------- | --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `previewMode`                                   | `Single Preview`                                                      | `Single Preview`：所有編輯器共用一個預覽。`Multiple Previews`：每個檔案一個預覽。`Previews Only`：以預覽的方式打開 Markdown 檔案。更改後請重新啟動 VS Code。         |
| `showPreviewTabTitlePrefix`                     | `true`                                                                | 在預覽分頁的標題中顯示 `Preview` 前綴。                                                                                                                              |
| `automaticallyShowPreviewOfMarkdownBeingEdited` | `false`                                                               | 當 Markdown 檔案成為使用中的檔案時，若它還沒有預覽，就在旁邊打開一個；若已經有預覽，則顯示它。                                                                       |
| `automaticallyShowPreviewInSidePanel`           | `false`                                                               | 在側邊面板中顯示你打開的每個 Markdown 檔案的預覽。                                                                                                                   |
| `disableAutoPreviewForUriSchemes`               | `["vscode-notebook-cell"]`                                            | 具有這些 URI scheme 之一的文件不會觸發自動預覽。                                                                                                                     |
| `disableAutoPreviewForFilePatterns`             | `[]`                                                                  | 不會觸發自動預覽的檔案名稱（`*` 為萬用字元）。                                                                                                                       |
| `scrollSync`                                    | `true`                                                                | 讓預覽跟隨編輯器捲動，編輯器也跟隨預覽捲動。                                                                                                                         |
| `clickPreviewToRevealSource`                    | `false`                                                               | 在預覽中點擊會把編輯器捲動到該文字並把游標移到那裡；在預覽中選取文字也會在編輯器中選取它。更改後請重新打開預覽。                                                     |
| `highlightEditorSelectionInPreview`             | `true`                                                                | 在預覽中高亮編輯器裡選取的文字。                                                                                                                                     |
| `liveUpdate`                                    | `true`                                                                | 輸入時即時渲染預覽。關閉時，預覽在檔案儲存時渲染。                                                                                                                   |
| `liveUpdateDebounceMs`                          | `300`                                                                 | 更改後等待多少毫秒才渲染預覽。`0` 表示立即渲染。                                                                                                                     |
| `previewTheme`                                  | `github-light.css`                                                    | 預覽的主題，例如 `github-light.css`、`one-dark.css` 或 `gothic.css`。                                                                                                |
| `previewColorScheme`                            | `selectedPreviewTheme`                                                | `selectedPreviewTheme`：始終使用 `previewTheme`。`systemColorScheme`：跟隨系統在預覽的淺色與深色主題之間切換。`editorColorScheme`：同上，但跟隨 VS Code 的色彩主題。 |
| `codeBlockTheme`                                | `auto.css`                                                            | 程式碼區塊的主題。`auto.css` 會選擇與預覽主題相符的主題。                                                                                                            |
| `enablePreviewZenMode`                          | `true`                                                                | 隱藏預覽中不是內容的部分：區塊的按鈕、預覽內的編輯器、閱讀時間。                                                                                                     |
| `enablePreviewContextMenu`                      | `true`                                                                | 在預覽中顯示擴充功能自己的右鍵選單。關閉時，顯示瀏覽器的選單。                                                                                                       |
| `enablePreviewContextMenuAnimation`             | `true`                                                                | 讓右鍵選單淡入淡出。關閉時，選單立即開啟和關閉。                                                                                                                     |
| `useVSCodeThemeForContextMenu`                  | `false`                                                               | 以 VS Code 主題的色彩與字體繪製右鍵選單。                                                                                                                            |
| `enableImageLightbox`                           | `true`                                                                | 點擊圖片會在整個預覽上方顯示它。                                                                                                                                     |
| `mouseWheelZoom`                                | `true`                                                                | 按住 `Ctrl`（macOS 上為 `Cmd`）時，用滑鼠滾輪縮放預覽。                                                                                                              |
| `alwaysShowBacklinksInPreview`                  | `false`                                                               | 在每個預覽下方顯示[反向連結](zh-tw/backlinks-and-graph.md)。                                                                                                         |
| `markdownFileExtensions`                        | `.md`, `.markdown`, `.mdown`, `.mkdn`, `.mkd`, `.rmd`, `.qmd`, `.mdx` | 視為 Markdown 的副檔名。                                                                                                                                             |
| `maxNoteFileSize`                               | `5242880`                                                             | 為 wikilink、反向連結和標籤建立索引的最大檔案大小（位元組）。`0` 表示沒有限制。                                                                                      |
| `hideDefaultVSCodeMarkdownPreviewButtons`       | `true`                                                                | 隱藏 VS Code 內建 Markdown 預覽的按鈕。更改後請重新啟動 VS Code。                                                                                                    |

## Markdown

| Setting                      | Default                                                | Description                                                                                                                                                                     |
| ---------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `markdownParser`             | `markdown-it`                                          | `markdown-it`：內建的解析器。`pandoc`：使用 [pandoc](zh-tw/pandoc.md?id=pandoc-parser) 渲染，需要另行安裝；在 VS Code for the Web 中不可用。`markdown-yo`：實驗性的快速渲染器。 |
| `breakOnSingleNewLine`       | `true`                                                 | 像 GitHub 一樣，單一換行符號即換行。關閉時，單一換行不會斷行。                                                                                                                  |
| `enableLinkify`              | `true`                                                 | 把文字中寫出的網址變成連結。                                                                                                                                                    |
| `enableTypographer`          | `false`                                                | 把 `"` 和 `--` 轉換成排版用的引號和破折號。                                                                                                                                     |
| `enableEmojiSyntax`          | `true`                                                 | `:smile:` 以及 Font Awesome 圖示，例如 `:fa-car:`。`pandoc` 解析器不支援。                                                                                                      |
| `enableExtendedTableSyntax`  | `false`                                                | 合併表格儲存格。請參見[擴展的語法](zh-tw/markdown-basics.md?id=擴展的語法)。                                                                                                    |
| `enableCriticMarkupSyntax`   | `false`                                                | [CriticMarkup](https://criticmarkup.com/users-guide.php)。`pandoc` 解析器不支援。                                                                                               |
| `frontMatterRenderingOption` | `none`                                                 | 在預覽中顯示 front matter：`none`、`table`、`vertical table` 或 `code block`。                                                                                                  |
| `enableHTML5Embed`           | `false`                                                | 把指向音訊或視訊檔案的連結變成播放器。                                                                                                                                          |
| `HTML5EmbedUseImageSyntax`   | `true`                                                 | 對 `![](...)` 也寫出播放器。                                                                                                                                                    |
| `HTML5EmbedUseLinkSyntax`    | `false`                                                | 對普通連結 `[...](...)` 也寫出播放器。                                                                                                                                          |
| `HTML5EmbedIsAllowedHttp`    | `false`                                                | 也嵌入來自 `http://` 位址的檔案。                                                                                                                                               |
| `HTML5EmbedAudioAttributes`  | `controls preload="metadata" width="320"`              | `<audio>` 標籤的屬性。                                                                                                                                                          |
| `HTML5EmbedVideoAttributes`  | `controls preload="metadata" width="320" height="240"` | `<video>` 標籤的屬性。                                                                                                                                                          |

## Wiki 連結與標籤

| Setting                            | Default    | Description                                                                                                                                    |
| ---------------------------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableWikiLinkSyntax`             | `true`     | `[[Note]]` 連結。關閉時，`[[...]]` 保持原樣；`![[Note]]` 嵌入仍然有效。請參見[Wiki 連結](zh-tw/markdown-basics.md?id=wiki-連結（wikilinks）)。 |
| `useGitHubStylePipedLink`          | `false`    | 預設為 `[[Note|Text]]`。開啟後為 GitHub 的順序 `[[Text|Note]]`。                                                                               |
| `wikiLinkResolution`               | `relative` | `relative`：在目前筆記旁邊尋找。`shortest`：在工作區的任何地方以最短路徑尋找。`absolute`：從工作區的根目錄尋找。                               |
| `wikiLinkTargetFileExtension`      | `.md`      | wikilink 未指名副檔名時使用的副檔名。                                                                                                          |
| `wikiLinkTargetFileNameChangeCase` | `none`     | 改變 wikilink 所指檔案名稱的大小寫形式，例如 `kebabCase`。                                                                                     |
| `enableTagSyntax`                  | `true`     | 文字中的 `#tag`。請參見[標籤](zh-tw/markdown-basics.md?id=標籤（tags）)。                                                                      |

## 數學

| Setting                      | Default                                                   | Description                                                                   |
| ---------------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `mathRenderingOption`        | `KaTeX`                                                   | `KaTeX`、`MathJax`，或 `None` 表示關閉數學渲染。請參見[數學](zh-tw/math.md)。 |
| `mathInlineDelimiters`       | `$...$` 與 `\(...\)`                                      | 一行文字之內的數學表達式的分隔符。                                            |
| `mathBlockDelimiters`        | `$$...$$` 與 `\[...\]`                                    | 獨立成行的數學表達式的分隔符。                                                |
| `mathjaxScriptSrc`           | `https://cdn.jsdelivr.net/npm/mathjax@4/tex-mml-chtml.js` | MathJax 的載入來源。留空即使用此預設值。                                      |
| `mathRenderingOnlineService` | `https://latex.codecogs.com/gif.latex`                    | 為 [Markdown 導出](zh-tw/markdown.md)把表達式轉成圖片的服務。                 |

`mathjaxV3ScriptSrc` 是 `mathjaxScriptSrc` 的舊名稱。

## 圖像

| Setting                     | Default                               | Description                                                                                 |
| --------------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------- |
| `mermaidTheme`              | `default`                             | Mermaid 圖像的主題：`default`、`dark`、`forest`、`neutral` 或 `null`。                      |
| `plantumlServer`            | _empty_                               | 在伺服器上渲染 PlantUML，例如 `https://kroki.io/plantuml/svg/`，而不是使用 `plantuml.jar`。 |
| `plantumlJarPath`           | _empty_                               | `plantuml.jar` 的路徑。需要安裝 Java。                                                      |
| `krokiServer`               | `https://kroki.io`                    | [Kroki](https://kroki.io/) 伺服器。                                                         |
| `d2Path`                    | `d2`                                  | D2 程式。在 VS Code for the Web 中不可用。                                                  |
| `d2Layout`                  | `dagre`                               | D2 的佈局引擎：`dagre`、`elk` 或 `tala`。                                                   |
| `d2Theme`                   | `0`                                   | D2 的主題（以編號表示）。                                                                   |
| `d2Sketch`                  | `false`                               | 以手繪風格繪製 D2 圖像。                                                                    |
| `webSequenceDiagramsServer` | `https://www.websequencediagrams.com` | WebSequenceDiagrams 伺服器。                                                                |
| `webSequenceDiagramsApiKey` | _empty_                               | WebSequenceDiagrams 的 API 金鑰，繪製寬圖時需要。                                           |

請參見[圖像](zh-tw/diagrams.md)。

## 幻燈片

| Setting         | Default     | Description                                                                |
| --------------- | ----------- | -------------------------------------------------------------------------- |
| `revealjsTheme` | `white.css` | 幻燈片的主題，例如 `white.css`、`black.css`、`dracula.css` 或 `none.css`。 |

請參見[幻燈片制作](zh-tw/presentation.md)。

## 圖片

| Setting           | Default   | Description                                                                       |
| ----------------- | --------- | --------------------------------------------------------------------------------- |
| `imageFolderPath` | `/assets` | 圖片助手複製圖片到的位置。以 `/` 開頭表示工作區的根目錄；否則是筆記所在的資料夾。 |
| `imageUploader`   | `imgur`   | 圖片助手上傳到的服務：`imgur`、`sm.ms` 或 `qiniu`。                               |
| `qiniuAccessKey`  | _empty_   | Qiniu 的 Access Key。                                                             |
| `qiniuSecretKey`  | _empty_   | Qiniu 的 Secret Key。                                                             |
| `qiniuBucket`     | _empty_   | Qiniu 的 bucket。                                                                 |
| `qiniuDomain`     | `http://` | Qiniu 的網域。                                                                    |

請參見[圖片助手](zh-tw/image-helper.md)。

## 導出

| Setting                   | Default                                      | Description                                                                                                                                                                                                                     |
| ------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `printBackground`         | `false`                                      | 列印 PDF 的背景色彩和圖片。關閉時，PDF 以 `github-light` 主題列印。front matter 的 `print_background` 可以針對單一檔案設定。                                                                                                    |
| `exportColorScheme`       | `theme`                                      | 對 HTML 和瀏覽器導出：`theme` 保持所選的主題。`auto` 會同時嵌入它們的淺色與深色版本，並跟隨讀者系統的色彩配置。Chrome 或 Prince 列印的 PDF 不受影響。front matter 的 `html: {export_color_scheme: auto}` 可以針對單一檔案設定。 |
| `chromePath`              | _empty_                                      | [Chrome (Puppeteer) 導出](zh-tw/puppeteer.md)所用的 Chrome 程式。留空時會自動尋找。                                                                                                                                             |
| `puppeteerArgs`           | `[]`                                         | Chrome 啟動時收到的參數。                                                                                                                                                                                                       |
| `puppeteerWaitForTimeout` | `0`                                          | Chrome 在導出檔案之前等待的時間（毫秒）。                                                                                                                                                                                       |
| `pandocPath`              | `pandoc`                                     | pandoc 程式。                                                                                                                                                                                                                   |
| `pandocMarkdownFlavor`    | `markdown-raw_tex+tex_math_single_backslash` | pandoc 讀取的 Markdown flavor。                                                                                                                                                                                                 |
| `pandocArguments`         | `[]`                                         | pandoc 作為解析器使用時的參數。請使用長參數名稱。                                                                                                                                                                               |
| `latexEngine`             | `pdflatex`                                   | pandoc PDF 導出和 LaTeX code chunk 使用的 LaTeX 引擎。                                                                                                                                                                          |
| `imageMagickPath`         | _empty_                                      | ImageMagick 程式（`magick` 或 `convert`），在 pandoc 和 Markdown 導出中用來把 SVG 轉成 PNG。留空時使用內建的轉換器。                                                                                                            |

## 腳本與安全

| Setting                 | Default                                              | Description                                                                                                                                                                                       |
| ----------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableScriptExecution` | `false`                                              | 允許筆記執行程式：[code chunk](zh-tw/code-chunk.md)、筆記的 `pandoc_args`、它引入的 JavaScript 檔案。只對你信任的檔案開啟它。                                                                     |
| `enablePreviewScripts`  | `false`                                              | 執行 `head.html` 的 `<script>` 標籤和筆記引入的 `.js` 檔案。只會載入工作區內或全域 `config.js` 旁邊的檔案；行內腳本和遠端位址一律不執行。只能在使用者設定中設定，並且在不受信任的工作區中被忽略。 |
| `protocolsWhiteList`    | `http://, https://, atom://, file://, mailto:, tel:` | 連結可以使用的通訊協定。                                                                                                                                                                          |
| `jsdelivrCdnHost`       | `cdn.jsdelivr.net`                                   | 載入 MathJax 等程式庫的 CDN，例如 `fastly.jsdelivr.net`。                                                                                                                                         |

這個表格中指名程式或決定什麼可以執行的設定，不能在 `config.js` 中設定：請參見[設定](zh-tw/config.md)。

## AI 翻譯

| Setting                   | Default | Description                                              |
| ------------------------- | ------- | -------------------------------------------------------- |
| `aiTranslationProvider`   | _empty_ | 翻譯的供應商，例如 `openai`、`anthropic` 或 `deepseek`。 |
| `aiTranslationModel`      | _empty_ | 該供應商的模型，例如 `gpt-4o-mini`。                     |
| `aiTranslationAutoUpdate` | `false` | 在你停止輸入 3 秒後，翻譯有更改的區塊。                  |

請參見[AI 翻譯](zh-tw/ai-translation.md)。

## 工具

| Setting                | Default | Description                                                                                                                                                          |
| ---------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `crossnoteServePort`   | `3000`  | [crossnote 伺服器](zh-tw/serve-and-wiki.md)的連接埠。預設連接埠被占用時，會使用下一個可用的。                                                                        |
| `configPath`           | _empty_ | 全域配置檔案的資料夾。Windows 上預設為 `%USERPROFILE%\.crossnote`，其他系統為 `$XDG_CONFIG_HOME/crossnote` 或 `~/.local/state/crossnote`。更改後請重新啟動 VS Code。 |
| `markdownYoBinaryPath` | _empty_ | `markdown-yo` 解析器的原生執行檔，用來取代擴充功能內附的 WebAssembly 模組。                                                                                          |

[➔ 開發者文檔](zh-tw/developer.md)
