# eBook 導出

靈感來自 _GitBook_  
**Markdown Preview Enhanced** 可以導出 ePub，Mobi，PDF，HTML 的電子書。

![Screen Shot 2016-09-08 at 9.42.43 PM](https://ooo.0o0.ooo/2016/09/09/57d221c0a618a.png)

要導出電子書，你需要事先安裝好 `ebook-convert`。

## 安裝 ebook-convert

**macOS**  
下載 [Calibre Application](https://calibre-ebook.com/download)。  
在把 `calibre.app` 移動到 Applications 資料夾之後，建立一個指向 `ebook-convert` 工具的符號連結（symbolic link）：

```shell
$ sudo ln -s ~/Applications/calibre.app/Contents/MacOS/ebook-convert /usr/local/bin
```

**Windows**  
下載並安裝 [Calibre Application](https://calibre-ebook.com/download)。  
把 `ebook-convert` 添加到你的 `$PATH`。

## eBook 例子

一個電子書項目的例子可以查看 [這裡](https://github.com/shd101wyy/ebook-example)。

## 開始編寫 eBook

你可以在你的 markdown 檔案中添加 `ebook front-matter` 來設置你的電子書。

```yaml
---
ebook:
  theme: github-light.css
  title: My eBook
  authors: shd101wyy
---

```

---

## Demo

`SUMMARY.md` 是一個範例主文件。它應該也有一個目錄來協助組織書的結構：

```markdown
---
ebook:
  theme: github-light.css
  title: Markdown Preview Enhanced
  author: shd101wyy
---

# 前言

這個是前言，但是不是必須的。

# 目錄

- [章 1](/chapter1/README.md)
  - [Markdown Preview Enhanced 的介紹](/chapter1/intro.md)
  - [特性](/chapter1/feature.md)
- [章 2](/chapter2/README.md)
  - [已知問題](/chapter2/issues.md)
```

最後一個清單會被視為目錄（TOC）。

連結的標題會被用作章節的標題，連結的目標則是指向該章節檔案的路徑。

---

如果你要導出一個電子書，在打開預覽的狀態下打開 `SUMMARY.md`。然後右鍵點擊預覽，選擇 `Export`，再選擇 `eBook`，然後選擇格式。此導出在 VS Code for the Web 中不可用。

### Metadata

- **theme**
  電子書要使用的主題。預設情況下會使用預覽主題。可用主題的清單可以在[這個文檔](https://github.com/shd101wyy/crossnote/#notebook-configuration)的 `previewTheme` 部分找到。
- **title**  
  你的書的標題。
- **authors**  
  作者 1 & 作者 2 & ...
- **cover**  
  https://path-to-image.png
- **comments**  
  設定電子書的描述。
- **publisher**  
  發行者是誰？
- **book-producer**  
  書籍製作人是誰？
- **pubdate**  
  出版日期。
- **language**  
  設定語言。
- **isbn**  
  書籍的 ISBN。
- **tags**  
  設定書籍的標籤。應該是一個以逗號分隔的清單。
- **series**  
  設定這本電子書所屬的系列。
- **rating**  
  設定評分。應該是 1 到 5 之間的數字。
- **include_toc**  
  `預設：true` 是否包含主文件中所寫的目錄（TOC）。

例如：

```yaml
ebook:
  title: My eBook
  author: shd101wyy
  rating: 5
```

### 感覺和外觀

以下選項用來協助控制輸出的外觀：

- **asciiize** `[true/false]`  
  `預設：false`，把 unicode 字元轉寫為 ASCII 表示。請謹慎使用，因為這會用 ASCII 字元替換 unicode 字元。
- **base-font-size** `[number]`  
  基本字體大小，單位 pts。所有產生的書中的字體大小都會根據這個大小重新縮放。選擇更大的大小可以讓輸出中的字體更大，反之亦然。預設情況下，基本字體大小取決於你選擇的輸出設定檔（output profile）。
- **disable-font-rescaling** `[true/false]`  
  `預設：false` 停用所有字體大小的縮放。
- **line-height** `[number]`  
  行高，單位 pts，控制連續文字行之間的間距。只作用於沒有自行定義行高的元素。大多數情況下，最小行高選項更有用。預設情況下不進行行高調整。
- **margin-top** `[number]`  
  `預設：72.0` 設定上邊距，單位 pts。預設值為 72。把它設為小於零的值將不會設定邊距（原文檔中的邊距設定會被保留）。注意：72 pts 等於 1 英寸
- **margin-right** `[number]`  
  `預設：72.0`
- **margin-bottom** `[number]`  
  `預設：72.0`
- **margin-left** `[number]`  
  `預設：72.0`
- **margin** `[number/array]`  
  `預設：72.0`  
  你也可以同時定義 **margin top/right/bottom/left**。例如：

```yaml
ebook:
  margin: 5 # margin-top = margin-right = margin-bottom = margin-left = 5
```

```yaml
ebook:
  margin: [4, 8] # margin-top = margin-bottom = 4, margin-left = margin-right = 8
```

```yaml
ebook:
  margin: [1, 2, 3, 4] # margin-top=1, margin-right=2, margin-bottom=3, margin-left=4
```

例如：

```yaml
ebook:
  title: My eBook
  base-font-size: 8
  margin: 72
```

## 輸出類型

目前你可以把電子書輸出為 `ePub`、`mobi`、`pdf`、`html` 格式。

### ePub

要設置 `ePub` 的輸出，在 `ebook` 之後添加 `epub`。

```yaml
---
ebook:
  epub:
    no-default-epub-cover: true
    pretty-print: true
---

```

可進行的設置如下：

- **no-default-epub-cover** `[true/false]`  
  通常情況下，如果輸入檔案沒有封面，而你也沒有指定封面，就會自動生成一個帶有書名、作者等資訊的預設封面。這個選項會停用這個封面的生成。
- **no-svg-cover** `[true/false]`  
  不要使用 SVG 作為書籍封面。如果你的 EPUB 將要在不支援 SVG 的裝置上使用，例如 iPhone 或 JetBook Lite，請使用這個選項。沒有這個選項，這類裝置會把封面顯示為空白頁。
- **pretty-print** `[true/false]`  
  如果指定了這個選項，輸出外掛會盡量產生人類可讀的輸出。對某些輸出外掛可能沒有任何效果。

### PDF

要設置 `pdf` 的輸出，在 `ebook` 之後添加 `pdf`。

```yaml
ebook:
  pdf:
    paper-size: letter
    default-font-size: 12
    header-template: "<span> Written by shd101wyy _PAGENUM_ </span>"
```

可進行的設置如下：

- **paper-size**  
  紙張的大小。當使用非預設的輸出設定檔時，這個大小會被覆蓋。預設是 letter。可選項有：`a0`、`a1`、`a2`、`a3`、`a4`、`a5`、`a6`、`b0`、`b1`、`b2`、`b3`、`b4`、`b5`、`b6`、`legal`、`letter`
- **default-font-size** `[number]`  
  預設字體大小
- **footer-template**  
  用於在每一頁生成 footer 的 HTML 模版。字串 `_PAGENUM_`、`_TITLE_`、`_AUTHOR_` 和 `_SECTION_` 將會被替換為它們目前的值。
- **header-template**  
  用於在每一頁生成 header 的 HTML 模版。字串 `_PAGENUM_`、`_TITLE_`、`_AUTHOR_` 和 `_SECTION_` 將會被替換為它們目前的值。
- **page-numbers** `[true/false]`  
  `預設：false`  
  在生成的 PDF 檔案的每一頁底部加入頁碼。如果你指定了 footer 模版，它的優先順序會高於這個選項。
- **pretty-print** `[true/false]`  
  如果指定了這個選項，輸出外掛會盡量產生人類可讀的輸出。對某些輸出外掛可能沒有任何效果。

### HTML

導出 `.html` 不依賴於 `ebook-convert`。  
如果你要導出 `.html` 檔案，那麼所有的本地圖片都會以 `base64` 資料的形式包含在單一的 `html` 檔案中。  
要設置 `html` 的輸出，在 `ebook` 之後添加 `html`。

```yaml
ebook:
  html:
    cdn: true
```

- **cdn**  
  從 `cdn.js` 載入 css 和 javascript 檔案。這個選項只在導出 `.html` 檔案時使用。

## ebook-convert 參數

如果你想要使用一些 `ebook-convert` 的特性，而上面描述的 YAML 選項中沒有對應的項，你仍然可以通過傳遞自定義的 `args` 來使用它們。例如：

```yaml
---
ebook:
  title: My eBook
  args: ["--embed-all-fonts", "--embed-font-family"]
---

```

你可以在 [ebook-convert 手冊](https://manual.calibre-ebook.com/generated/en/ebook-convert.html) 中找到一系列的參數。

`args` 會按它們書寫的原樣被傳給 `ebook-convert`。由保存啟動的導出只有在設定 `enableScriptExecution` 開啟時才會使用它們。

## 保存時自動導出

添加 front-matter 如下：

```yaml
---
export_on_save:
  ebook: true # 保存時導出 ePub 檔案
  # ebook: "pdf" # 或者 "epub"，"mobi"，"html"
  # ebook: ["pdf", "html"] # 導出其中每一個
---

```

這樣當你保存你的 markdown 檔案時，電子書將會被自動導出。

## 已知問題 & 局限

- 這個特性還在開發中。
- 由頁面腳本繪製的圖表——`mermaid`、`pele`、`wavedrom`，以及帶有 `interactive=true` 的 `Vega` 和 `Vega-lite`——在電子書中缺失。`PlantUML`、`GraphViz` 和靜態的 `Vega`、`Vega-lite` 圖表會被繪製。請參見[圖表](zh-tw/diagrams.md)。
- 只有 **KaTeX** 可以在電子書中使用。  
  生成的電子書中的數學表達式無法在 **iBook** 顯示。
- **PDF** 以及 **Mobi** 導出有些問題。
- **Code Chunk** 無法在電子書中工作。
