# 導入外部文件

![doc-imports](https://cloud.githubusercontent.com/assets/1908863/22716507/f352a4b6-ed5b-11e6-9bac-88837f111de0.gif)

## 咋使呢？

僅僅

`@import "your_file"`

就可以了，很簡單對吧～ <code>d(`･∀･)b</code>

`<!-- @import "your_file" -->` 的寫法也是支持的。它必須寫在一行內。

或者

```markdown
- image like syntax
  ![](file/path/to/your_file)

- wikilink like syntax
  ![[ file/path/to/your_file ]]
  ![[ my_file ]]
```

## 刷新按鈕

刷新按鈕可以在你的預覽右上角找到。
點擊它將會清空文件緩存並且刷新預覽。
這個功能將會十分有用如果你想要清除圖片緩存 [#144](https://github.com/shd101wyy/markdown-preview-enhanced/issues/144) [#249](https://github.com/shd101wyy/markdown-preview-enhanced/issues/249)。

![screen shot 2017-02-07 at 5 48 52 pm](https://cloud.githubusercontent.com/assets/1908863/22716917/c7088ae0-ed5d-11e6-8db9-e1ab035a3a2b.png)

## 支持的文件類型

- `.jpeg(.jpg), .gif, .png, .apng, .svg, .bmp, .webp, .avif` 文件將會直接被當作 markdown 圖片被引用。
- `.csv` 文件將會被轉換成 markdown 表格。
- `.mermaid` 和 `.pele` 將會被 mermaid 和 [pele](zh-tw/diagrams.md?id=pele) 渲染。
- `.dot` 文件將會被 viz.js (graphviz) 渲染。
- `.plantuml(.puml)` 文件將會被 PlantUML 渲染。
- `.html` 將會直接被引入。
- `.js` 將會被引用為 `<script src="your_js"></script>`。這需要設定 `enableScriptExecution`；在預覽中還需要設定 `enablePreviewScripts`。
- `.less` 和 `.css` 將會被引用為 style。目前 `less` 只支持本地文件。`.css` 文件將會被引用為 `<link rel="stylesheet" href="your_css">`。
- `.pdf` 文件將會被 `pdf2svg` 轉換為 `svg` 然後被引用。
- `markdown` 將會被分析處理然後被引用。
- 其他所有的文件都將被視為代碼塊。

## 設置圖片

```markdown
@import "test.png" {width="300px" height="200px" title="圖片的標題" alt="我的 alt"}

![](test.png){width="300px" height="200px"}

![[ test.png ]]{width="300px" height="200px"}
```

## 引用在線文件

例如：

```markdown
@import "https://raw.githubusercontent.com/shd101wyy/markdown-preview-enhanced/master/LICENSE.md"
```

## 引用 PDF 文件

如果你要引用 PDF 文件，你需要事先安裝好 [pdf2svg](zh-tw/extra.md)。
Markdown Preview Enhanced 支持引用本地或者在線的 PDF 文件。
但是，引用大的 PDF 文件是不推薦的。

例如：

```markdown
@import "test.pdf"
```

### PDF 設置

- **page_no**
  顯示第 `nth` 頁。例如 `{page_no=1}` 將會只顯示 PDF 文件的第 1 頁。
- **page_begin**, **page_end**
  包含的。例如 `{page_begin=2 page_end=4}` 將會顯示第 2，3，4 頁。

## 強制渲染為代碼塊

```markdown
@import "test.puml" {code_block=true class="line-numbers"}
@import "test.py" {class="line-numbers"}
```

## As（作為）代碼塊

```markdown
@import "test.json" {as="vega-lite"}
```

## 導入特定行數

```markdown
@import "test.md" {line_begin=2}
@import "test.md" {line_begin=2 line_end=10}
@import "test.md" {line_end=-4}
```

## 導入 Markdown 檔案的一部分

一個 Markdown 檔案的標題或一個區塊可以被單獨導入：

```markdown
@import "test.md#Heading"
@import "test.md#^block-id"
```

標題會連同屬於它的所有內容一起被導入，直到下一個相同或更高層級的標題為止。區塊是帶有 `^block-id` 的那個段落；請參見[區塊引用](zh-tw/markdown-basics.md?id=區塊引用（block-id）)。

## 引用文件作為 Code Chunk

```markdown
@import "test.py" {cmd="python3"}
```

[➔ Code Chunk](zh-tw/code-chunk.md)
