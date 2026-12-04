# 配置

本扩展由它的[设置](zh-cn/settings.md)和四个文件配置：`config.js`、`style.less`、`parser.js` 和 `head.html`。每个文件都有全局和工作区两个版本。工作区的文件会被附加到全局文件之后，而这两者又会被附加到设置之后。

## 全局

有一个全局的 `config.js` 脚本，可以用于配置 Markdown Preview Enhanced 扩展。你可以运行 `Markdown Preview Enhanced: Open Config Script (Global)` 命令来打开它。

- 对于 Windows，它位于 `%USERPROFILE%\.crossnote\config.js`。
- 对于 macOS 和 Linux，如果设置了 `XDG_CONFIG_HOME` 变量，它位于 `$XDG_CONFIG_HOME/crossnote/config.js`，否则位于 `$HOME/.local/state/crossnote/config.js`。

设置 `configPath` 可以让扩展指向另一个文件夹。

以下是 `config.js` 脚本的示例：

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

这个脚本必须求值为一个对象，所以它写在圆括号中。它在沙箱中运行：既不能读取文件，也不能运行程序，只有它返回的对象会被使用。

你可以在此脚本中添加更多配置项。可用配置项的列表可以在[此处](https://github.com/shd101wyy/crossnote#notebook-configuration)找到。

## 工作区

你还可以为每个工作区配置 Markdown Preview Enhanced 扩展。你可以运行 `Markdown Preview Enhanced: Open Config Script (Workspace)` 命令来打开它。该文件是工作区文件夹中的 `.crossnote/config.js`。它的值排在全局脚本的值之后。

工作区的其他文件在同一个 `.crossnote` 文件夹中。每个文件都由一个 `Global` 命令和一个 `Workspace` 命令打开：

| 文件         | 作用                         | 页面                                           |
| ------------ | ---------------------------- | ---------------------------------------------- |
| `style.less` | 预览的样式。                 | [自定义 CSS](zh-cn/customize-css.md)           |
| `parser.js`  | 在预览渲染之前和之后运行。   | [扩展 Markdown Parser](zh-cn/extend-parser.md) |
| `head.html`  | 会被写入预览的 `<head>` 中。 | 本页                                           |

`head.html` 接受 `<style>`、`<link>` 和 `<meta>` 标签。只有当设置 `enablePreviewScripts` 开启、并且脚本是工作区内的文件或全局 `config.js` 旁边的文件时，`<script>` 标签才会运行。

## 一个 `config.js` 不能设置什么

工作区的 `config.js` 属于仓库所有，因此它不被信任去决定你的电脑上运行什么。这些键只从 VS Code 的[设置](zh-cn/settings.md)中读取。设置了它们的 `config.js`——全局的也一样——会被忽略：

```text
enableScriptExecution, chromePath, pandocPath, imageMagickPath, markdownYoBinaryPath,
pandocArguments, latexEngine, d2Path, plantumlJarPath, puppeteerArgs, mathjaxScriptSrc,
jsdelivrCdnHost
```

- 对于 `mathjaxConfig`，只有选择数学绘制方式的条目会被读取。MathJax 的加载地址由设置 `mathjaxScriptSrc` 决定。
- 预览的主题来自设置 `previewTheme`。
- 设置 `enableScriptExecution` 是唯一能让笔记运行程序的东西：一个 [Code Chunk](zh-cn/code-chunk.md)、笔记的 `pandoc_args`、它导入的 JavaScript 文件。只对你信任的文件开启它。

[➔ 自定义 CSS](zh-cn/customize-css.md)
