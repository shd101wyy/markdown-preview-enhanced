# 导入外部文件

![doc-imports](https://cloud.githubusercontent.com/assets/1908863/22716507/f352a4b6-ed5b-11e6-9bac-88837f111de0.gif)

## 咋使呢？

仅仅

`@import "your_file"`

就可以了，很简单对吧～ <code>d(\`･∀･)b</code>

`<!-- @import "your_file" -->` 的写法也是支持的，它必须写在一行之内。

或者

```markdown
- image like syntax
  ![](file/path/to/your_file)

- wikilink like syntax
  ![[ file/path/to/your_file ]]
  ![[ my_file ]]
```

## 刷新按钮

预览的右上角现在有一个刷新按钮。
点击它会清空文件缓存并刷新预览。
如果你想清除图片缓存，它会很有用。[#144](https://github.com/shd101wyy/markdown-preview-enhanced/issues/144) [#249](https://github.com/shd101wyy/markdown-preview-enhanced/issues/249)

![screen shot 2017-02-07 at 5 48 52 pm](https://cloud.githubusercontent.com/assets/1908863/22716917/c7088ae0-ed5d-11e6-8db9-e1ab035a3a2b.png)

## 支持的文件类型

- `.jpeg(.jpg), .gif, .png, .apng, .svg, .bmp, .webp, .avif` 文件会被当作 markdown 图片处理。
- `.csv` 文件将会被转换成 markdown 表格。
- `.mermaid` 和 `.pele` 文件将会被 mermaid 和 [pele](zh-cn/diagrams.md?id=pele) 渲染。
- `.dot` 文件将会被 viz.js (graphviz) 渲染。
- `.plantuml(.puml)` 文件将会被 PlantUML 渲染。
- `.html` 文件会被直接嵌入。
- `.js` 将会被引用为 `<script src="your_js"></script>`。这需要设置 `enableScriptExecution`；在预览中还需要设置 `enablePreviewScripts`。
- `.less` 和 `.css` 将会被引用为 style。目前 `less` 只支持本地文件。`.css` 文件将会被引用为 `<link rel="stylesheet" href="your_css">`。
- `.pdf` 文件会由 `pdf2svg` 转换为 `svg` 文件，然后被嵌入。
- `markdown` 文件会被解析并直接嵌入。
- 所有其他文件都会被渲染为代码块。

## 设置图片

```markdown
@import "test.png" {width="300px" height="200px" title="图片的标题" alt="我的 alt"}

![](test.png){width="300px" height="200px"}

![[ test.png ]]{width="300px" height="200px"}
```

## 引用在线文件

例如：

```markdown
@import "https://raw.githubusercontent.com/shd101wyy/markdown-preview-enhanced/master/LICENSE.md"
```

## 引用 PDF 文件

如果你要引用 PDF 文件，你需要事先安装好 [pdf2svg](zh-cn/extra.md)。
Markdown Preview Enhanced 支持引用本地或者在线的 PDF 文件。
但是，不推荐引用大的 PDF 文件。
例如：

```markdown
@import "test.pdf"
```

### PDF 设置

- **page_no**
  显示 PDF 的第 `nth` 页，页码从 1 开始。例如 `{page_no=1}` 将显示 PDF 文件的第 1 页。
- **page_begin**, **page_end**
  包含边界。例如 `{page_begin=2 page_end=4}` 将会显示第 2、3、4 页。

## 强制渲染为代码块

```markdown
@import "test.puml" {code_block=true class="line-numbers"}
@import "test.py" {class="line-numbers"}
```

## As（作为）代码块

```markdown
@import "test.json" {as="vega-lite"}
```

## 导入特定行数

```markdown
@import "test.md" {line_begin=2}
@import "test.md" {line_begin=2 line_end=10}
@import "test.md" {line_end=-4}
```

## 导入 Markdown 文件的一部分

一个 Markdown 文件的标题或块可以被单独导入：

```markdown
@import "test.md#Heading"
@import "test.md#^block-id"
```

标题会连同属于它的全部内容一起被导入，直到下一个同级或更高级别的标题为止。块是带有 `^block-id` 的那个段落；参见[块引用](zh-cn/markdown-basics.md?id=块引用（block-id）)。

## 引用文件作为 Code Chunk

```markdown
@import "test.py" {cmd="python3"}
```

[➔ Code Chunk](zh-cn/code-chunk.md)
