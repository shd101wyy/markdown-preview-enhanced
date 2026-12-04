# 配置

擴充功能透過它的[設定](zh-tw/settings.md)和四個檔案來配置：`config.js`、`style.less`、`parser.js` 和 `head.html`。每個檔案都有全域版本和工作區版本。工作區的檔案會附加在全域檔案之後，兩者再附加在設定之後。

## 全域

有一個全域的 `config.js` 腳本，可用於配置 Markdown Preview Enhanced 擴充功能。你可以執行 `Markdown Preview Enhanced: Open Config Script (Global)` 命令來打開它。

- 對於 Windows，它位於 `%USERPROFILE%\.crossnote\config.js`。
- 對於 macOS 和 Linux，如果設定了變數 `XDG_CONFIG_HOME`，它位於 `$XDG_CONFIG_HOME/crossnote/config.js`，否則位於 `$HOME/.local/state/crossnote/config.js`。

設定 `configPath` 可以讓擴充功能指向另一個資料夾。

以下是 `config.js` 腳本的範例：

```javascript
({
  katexConfig: {
    macros: {},
  },

  mathjaxConfig: {
    tex: {},
    options: {},
    loader: {},
  },

  mermaidConfig: {
    startOnLoad: false,
  },
});
```

這個腳本必須求值為一個物件，所以它被寫在括號中。它在沙盒中執行：它既不能讀取檔案也不能執行程式，只有它返回的物件會被使用。

你可以在此腳本中添加更多配置項。可用配置項的列表可以在[此處](https://github.com/shd101wyy/crossnote#notebook-configuration)找到。

## 工作區

你還可以為每個工作區配置 Markdown Preview Enhanced 擴充功能。你可以執行 `Markdown Preview Enhanced: Open Config Script (Workspace)` 命令來打開它。該檔案是工作區資料夾中的 `.crossnote/config.js`。它的值排在全域腳本的值之後。

工作區的其他檔案也在同一個 `.crossnote` 資料夾中。每個檔案都由一個 `Global` 和一個 `Workspace` 命令打開：

| 檔案         | 作用                       | 頁面                                           |
| ------------ | -------------------------- | ---------------------------------------------- |
| `style.less` | 預覽的樣式。               | [自定義 CSS](zh-tw/customize-css.md)           |
| `parser.js`  | 在預覽渲染之前和之後執行。 | [擴展 Markdown Parser](zh-tw/extend-parser.md) |
| `head.html`  | 被寫入預覽的 `<head>` 中。 | 本頁面                                         |

`head.html` 接受 `<style>`、`<link>` 和 `<meta>` 標籤。只有當設定 `enablePreviewScripts` 開啟，並且腳本是工作區內或全域 `config.js` 旁邊的檔案時，`<script>` 標籤才會執行。

## `config.js` 不能設定的內容

工作區的 `config.js` 屬於儲存庫的一部分，所以無法信任它來決定你的電腦上執行什麼。這些鍵只會從 VS Code 的[設定](zh-tw/settings.md)中讀取。設定了它們的 `config.js`（包括全域的）會被忽略：

```text
enableScriptExecution, chromePath, pandocPath, imageMagickPath, markdownYoBinaryPath,
pandocArguments, latexEngine, d2Path, plantumlJarPath, puppeteerArgs, mathjaxScriptSrc,
jsdelivrCdnHost
```

- 對於 `mathjaxConfig`，只有選擇數學如何繪製的條目會被讀取。MathJax 的載入來源由設定 `mathjaxScriptSrc` 決定。
- 預覽的主題來自設定 `previewTheme`。
- 設定 `enableScriptExecution` 是唯一能讓筆記執行程式的開關：[code chunk](zh-tw/code-chunk.md)、筆記的 `pandoc_args`、它引入的 JavaScript 檔案。只對你信任的檔案開啟它。

[➔ 自定義 CSS](zh-tw/customize-css.md)
