# 自定义 CSS

## style.less

要自定义 Markdown 文件的 CSS，请按 <kbd>cmd-shift-p</kbd>，然后运行 `Markdown Preview Enhanced: Customize CSS (Global)` 或 `Markdown Preview Enhanced: Customize CSS (Workspace)` 命令。

`style.less` 文件会被打开，你可以像这样覆盖已有的样式：

```less
.markdown-preview.markdown-preview {
  // 在这里编写你的样式
  // 例如：
  //  color: blue;          // 改变字体颜色
  //  font-size: 14px;      // 改变字体大小
  // 自定义 pdf 导出样式
  @media print {
  }

  // 自定义 prince pdf 导出样式
  &.prince {
  }

  // 自定义 presentation 样式
  .reveal .slides {
    // 修改所有幻灯片
  }

  .slides > section:nth-child(1) {
    // 这会修改 `第 1 个幻灯片`
  }
}

.md-sidebar-toc.md-sidebar-toc {
  // 边栏目录样式
}
```

## 本地样式

Markdown Preview Enhanced 还允许你为不同的 markdown 文件定义不同的样式。
你可以在 front-matter 设置 markdown 文档的 `id` 和 `class`。
你可以很轻松地在 markdown 文件中[引用](zh-cn/file-imports.md) `less` 或 `css` 文件：

```markdown
---
id: "my-id"
class: "my-class1 my-class2"
---

@import "my-style.less"

# Heading1
```

`my-style.less` 可以是这样：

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

每一次你修改了 `less` 文件，都可以点击预览右上角的刷新按钮，把 less 重新编译为 css。

![](https://cloud.githubusercontent.com/assets/1908863/22716917/c7088ae0-ed5d-11e6-8db9-e1ab035a3a2b.png)

## 改变字体

要改变预览的字体，你首先需要下载字体文件 `(.ttf)`，然后像下面这样修改 `style.less`：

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

> 不过，推荐使用 Google Fonts 之类的在线字体。

[➔ 扩展 Markdown Parser](zh-cn/extend-parser.md)
