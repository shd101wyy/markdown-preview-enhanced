# Markdown 基本要素

這篇文件意在簡要介紹 [GitHub Flavored Markdown 寫作](https://guides.github.com/features/mastering-markdown/)。

## 什麼是 Markdown?

`Markdown` 是一種文本格式。你可以用它來控制文檔的顯示。使用 markdown，你可以創建粗體的文字，斜體的文字，添加圖片，並且創建列表 等等。基本上來講，Markdown 就是普通的文字加上 `#` 或者 `*` 等符號。

## 語法說明

### 標題

```markdown
# 這是 <h1> 一級標題

## 這是 <h2> 二級標題

### 這是 <h3> 三級標題

#### 這是 <h4> 四級標題

##### 這是 <h5> 五級標題

###### 這是 <h6> 六級標題
```

如果你想要給你的標題添加 `id` 或者 `class`，請在標題最後添加 `{#id .class1 .class2}`。例如：

```markdown
# 這個標題擁有 1 個 id {#my_id}

# 這個標題有 2 個 classes {.class1 .class2}
```

> 這是一個 MPE 擴展的特性。

### 強調

<!-- prettier-ignore -->
```markdown
*這會是 斜體 的文字*
_這會是 斜體 的文字_

**這會是 粗體 的文字**
__這會是 粗體 的文字__

_你也 **組合** 這些符號_

~~這個文字將會被橫線刪除~~
```

### 列表

#### 無序列表

```markdown
- Item 1
- Item 2
  - Item 2a
  - Item 2b
```

#### 有序列表

```markdown
1. Item 1
1. Item 2
1. Item 3
   1. Item 3a
   1. Item 3b
```

### 添加圖片

```markdown
![GitHub Logo](/images/logo.png)
Format: ![Alt Text](url)
```

### 鏈接

```markdown
https://github.com - 自動生成！
[GitHub](https://github.com)
```

### 引用

```markdown
正如 Kanye West 所說：

> We're living the future so
> the present is our past.

> [!NOTE]
> This is a note blockquote.

> [!WARNING]
> This is a warning blockquote.
```

### 分割線

```markdown
如下，三個或者更多的

---

連字符

---

星號

---

下劃線
```

### 行內代碼

```markdown
我覺得你應該在這裡使用
`<addr>` 才對。
```

### 代碼塊

你可以在你的代碼上面和下面添加 <code>\`\`\`</code> 來表示代碼塊。

#### 語法高亮

你可以給你的代碼塊添加任何一種語言的語法高亮

例如，給 ruby 代碼添加語法高亮：

    ```ruby
    require 'redcarpet'
    markdown = Redcarpet.new("Hello World!")
    puts markdown.to_html
    ```

會得到下面的效果：

```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

#### 代碼塊 class（MPE 擴展的特性）

你可以給你的代碼塊設置 `class`。

例如，添加 `class1 class2` 到一個 代碼塊：

    ```javascript {.class1 .class}
    function add(x, y) {
      return x + y
    }
    ```

##### 代碼行數

如果你想要你的代碼塊顯示代碼行數，只要添加 `line-numbers` class 就可以了。

例如：

````markdown
```javascript {.line-numbers}
function add(x, y) {
  return x + y;
}
```
````

![screen shot 2017-07-14 at 1 20 27 am](https://user-images.githubusercontent.com/1908863/28200587-a8582b0a-6832-11e7-83a7-6c3bb011322f.png)

##### 高亮代碼行數

你可以通過添加 `highlight` 屬性的方式來高亮代碼行數：

````markdown
```javascript {highlight=10}
```

```javascript {highlight=10-20}
```

```javascript {highlight=[1-10,15,20-22]}
```
````

### 任務列表

```markdown
- [x] @mentions, #refs, [links](), **formatting**, and <del>tags</del> supported
- [x] list syntax required (any unordered or ordered list supported)
- [x] this is a complete item
- [ ] this is an incomplete item
```

### 表格

你可以把一系列單詞組合起來，用連字符 `-` 分隔（位於第一行的下方），然後用管道符 `|` 分隔每一列，以此建立表格：

<!-- prettier-ignore -->
```markdown
First Header | Second Header
------------ | -------------
Content from cell 1 | Content from cell 2
Content in the first column | Content in the second column
```

## 擴展的語法

### 表格

> 需要在插件設置中打開 `enableExtendedTableSyntax` 選項來使其工作。

![screen shot 2017-07-15 at 8 16 45 pm](https://user-images.githubusercontent.com/1908863/28243710-945e3004-699a-11e7-9a5f-d74f6c944c3b.png)

### Emoji & Font-Awesome

> 只適用於 `markdown-it parser` 而不適用於 `pandoc parser`。  
> 缺省下是啟用的。你可以在插件設置裡禁用此功能。

```
:smile:
:fa-car:
```

### 上標

```markdown
30^th^
```

### 下標

```markdown
H~2~O
```

### 腳注

```markdown
Content [^1]

[^1]: Hi! This is a footnote
```

### 縮略

```
*[HTML]: Hyper Text Markup Language
*[W3C]: World Wide Web Consortium
The HTML specification
is maintained by the W3C.
```

### 標記

```markdown
==marked==
```

### CriticMarkup

CriticMarkup 缺省是禁用的，你可以通過插件設置來啟動它。  
有關 CriticMarkup 的更多信息，請查看 [CriticMarkup 用戶指南](https://criticmarkup.com/users-guide.php).

這裡有 5 種基本語法：

- 添加 `{++ ++}`
- 刪除 `{-- --}`
- 替換 `{~~ ~> ~~}`
- 注釋 `{>> <<}`
- 高亮 `{== ==}{>> <<}`

> CriticMarkup 僅可用於 markdown-it parser，不與 pandoc parser 兼容。

### Admonition

```
!!! note This is the admonition title
    This is the admonition body
```

> 请在 https://squidfunk.github.io/mkdocs-material/reference/admonitions/ 查看更多信息

### Wiki 連結（Wikilinks）

> 自 vscode-mpe 0.8.25 / crossnote 0.9.23 起支援。Obsidian 風格的筆記連結。

```markdown
[[Note]] <!-- 連結到 Note（預設解析為 Note.md） -->
[[Note|顯示文字]] <!-- 自訂顯示文字的連結 -->
[[Note#Heading]] <!-- 連結到 Note 中的某個標題 -->
[[Note^block-id]] <!-- 連結到 Note 中的某個 ^block-id -->
[[Note#Heading^block-id]] <!-- 同時指定標題 + 區塊引用 -->
[[#Heading]] <!-- 連結到目前筆記中的標題 -->
[[^block-id]] <!-- 連結到目前筆記中的區塊 -->
```

在預覽中點擊任一 wiki 連結即可跳轉。在編輯器中按住 alt 點擊（macOS 為 Ctrl+點擊）以跟隨連結。將滑鼠懸停在 wiki 連結上可預覽目標內容（整篇檔案開頭、標題所在小節，或被引用的區塊——視連結所指而定）。

如果點擊 `[[NewNote]]` 而 `NewNote.md` 尚未存在,則會自動建立一個帶有 `# NewNote` 佔位標題的新檔案並開啟它——與 Obsidian 的「點擊建立」一致。

設定：

- `enableWikiLinkSyntax`（預設 `true`）——關閉 `[[...]]` 語法。檔案的嵌入仍然有效。
- `wikiLinkResolution`（預設 `relative`）——未指名資料夾的連結在哪裡尋找：目前筆記旁邊（`relative`），工作區中任何地方以最短路徑（`shortest`），或從工作區的根目錄（`absolute`）。以 `/` 開頭的連結始終從根目錄開始。
- `wikiLinkTargetFileExtension`（預設 `.md`）——當連結未指定副檔名時附加的副檔名。對於非 `.md` 的筆記本,可設為 `.markdown` / `.mdx` / `.qmd` 等。
- `useGitHubStylePipedLink`（預設 `false`）——為 `true` 時,順序為 `[[display|link]]`（GitHub 風格）;為 `false` 時為 `[[link|display]]`（Obsidian / 維基百科風格）。
- `wikiLinkTargetFileNameChangeCase`（預設 `none`）——改變連結所指檔案名稱的大小寫形式，例如設為 `kebabCase`。

所有這些都記錄在[設定](zh-tw/settings.md)中。

### 筆記嵌入（`![[…]]`）

帶 `!` 前綴的寫法會將目標內容直接嵌入到目前位置:

```markdown
![[Note]] <!-- 嵌入整篇筆記 -->
![[Note#Heading]] <!-- 僅嵌入對應的標題小節 -->
![[Note^block-id]] <!-- 僅嵌入對應的區塊 -->
![[Note|要顯示的標題]] <!-- 嵌入筆記；對圖片而言，標題是它的 alt 文字 -->
![[image.png]] <!-- 一般圖片嵌入（支援各種圖片副檔名） -->
```

嵌入最多可以嵌套 3 層——自我嵌入的筆記會在那裡停止，並且預覽會顯示警告。`[[Note]]` 連結和 `![[Note]]` 嵌入同時也是 `Note` 的[反向連結](zh-tw/backlinks-and-graph.md)。

### 區塊引用（`^block-id`）

在段落或清單項目末尾附加 `^block-id`,將它標記為可被引用的區塊:

```markdown
這一段可以被引用。 ^my-block

- 清單項目也可以。 ^another-block
```

之後可以在工作區任何位置引用它:

```markdown
請見 [[Note^my-block]],或者直接嵌入:![[Note^my-block]]
```

命令 `Markdown Preview Enhanced: Copy Block Reference`（命令面板）會為游標所在段落產生(或重用已有的)`^id`,並把可直接貼上使用的 `[[Note#^id]]` 連結複製到剪貼簿。

### 標籤（Tags）

正文中的 `#tag-name` 語法:

```markdown
這個想法被標記為 #important 和 #project/q1。
```

- 透過 `/` 實作**巢狀標籤**:`#parent/child`,可以更深（`#a/b/c`）。
- 行首僅有 `#` 時不會觸發標籤（所以 `# Heading`、`## Heading` 等正常運作）。
- 在預覽中點擊某個標籤,會開啟 Quick Pick 列出所有提及該標籤的筆記。
- 透過 `enableTagSyntax` 設定（預設 `true`）開關此功能。

## 參考

- [Mastering Markdown](https://guides.github.com/features/mastering-markdown/)
- [Daring Fireball: Markdown Basics](https://daringfireball.net/projects/markdown/basics)

[➔ 反向連結與圖譜檢視](zh-tw/backlinks-and-graph.md)
