# 自定義 CSS

## style.less

要自訂 Markdown 檔案的 CSS，請按 <kbd>cmd-shift-p</kbd>，然後運行 `Markdown Preview Enhanced: Customize CSS (Global)` 或 `Markdown Preview Enhanced: Customize CSS (Workspace)` 命令。

`style.less` 檔案將會被打開，然後你就可以像這樣覆寫現有的樣式：

```less
.markdown-preview.markdown-preview {
  // 在這裡編寫你的自訂樣式
  // 例如：
  //  color: blue;          // 改變字體顏色
  //  font-size: 14px;      // 改變字體大小
  // 自訂 pdf 導出樣式
  @media print {
  }

  // 自訂 prince pdf 導出樣式
  &.prince {
  }

  // 自訂簡報樣式
  .reveal .slides {
    // 修改所有幻燈片
  }

  // 自訂簡報樣式
  .slides > section:nth-child(1) {
    // 這會修改「第一張幻燈片」
  }
}

.md-sidebar-toc.md-sidebar-toc {
  // 邊欄目錄樣式
}
```

## 本地樣式

Markdown Preview Enhanced 也允許你對不同的 markdown 檔案定義不同的樣式。  
你可以在 front-matter 中配置 `id` 和 `class`。
你可以在你的 markdown 檔案中非常簡單地 [引入](zh-tw/file-imports.md) `less` 或 `css` 檔案。

```markdown
---
id: "my-id"
class: "my-class1 my-class2"
---

@import "my-style.less"

# Heading1
```

`my-style.less` 可以像這樣：

```less
#my-id {
  background-color: #222;
  color: #fff;

  h1,
  h2,
  h3,
  h4,
  h5,
  h6 {
    color: #fff;
  }
}
```

每次你更改了 `less` 檔案，你都可以點擊預覽右上角的重新整理按鈕來把 less 重新編譯為 css。

![](https://cloud.githubusercontent.com/assets/1908863/22716917/c7088ae0-ed5d-11e6-8db9-e1ab035a3a2b.png)

## 改編字體

要更改預覽的字體家族，你需要先下載字體檔案 `(.ttf)`，然後像下面這樣編輯 `style.less`：

```less
@font-face {
  font-family: "your-font-family";
  src: url("your-font-file-url");
}

.markdown-preview.markdown-preview {
  font-family: "your-font-family", sans-serif;

  h1,
  h2,
  h3,
  h4,
  h5,
  h6,
  pre,
  code {
    font-family: "your-font-family", sans-serif;
  }
}
```

> 不過，建議使用 Google Fonts 之類的線上字體。

[➔ 擴展 Markdown Parser](zh-tw/extend-parser.md)
