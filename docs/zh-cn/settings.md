# 设置

本扩展的所有设置都是 VS Code 设置。运行 `Preferences: Open Settings` 命令并搜索 `@ext:shd101wyy.markdown-preview-enhanced`，或者直接编辑 `settings.json`——在其中每个设置都以 `markdown-preview-enhanced.` 开头。下面的表格省略了这个前缀。

预览主题、代码块主题和幻灯片主题也可以在[预览的右键菜单](zh-cn/usages.md?id=在预览中)中修改。

## 预览

| 设置                                            | 默认值                                                                | 描述                                                                                                                                                                             |
| ----------------------------------------------- | --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `previewMode`                                   | `Single Preview`                                                      | `Single Preview`：所有编辑器共用一个预览。`Multiple Previews`：每个文件一个预览。`Previews Only`：将 Markdown 文件作为预览打开。更改后需要重启 VS Code。                         |
| `showPreviewTabTitlePrefix`                     | `true`                                                                | 在预览标签页的标题中显示 `Preview` 前缀。                                                                                                                                        |
| `automaticallyShowPreviewOfMarkdownBeingEdited` | `false`                                                               | 当一个 Markdown 文件成为活动文件时，如果它还没有预览，就在它旁边打开一个预览；如果它已有预览，则显示它的预览。                                                                   |
| `automaticallyShowPreviewInSidePanel`           | `false`                                                               | 把你打开的每个 Markdown 文件的预览都显示在侧边栏中。                                                                                                                             |
| `disableAutoPreviewForUriSchemes`               | `["vscode-notebook-cell"]`                                            | 拥有这些 URI scheme 之一的文档不会触发自动预览。                                                                                                                                 |
| `disableAutoPreviewForFilePatterns`             | `[]`                                                                  | 不会触发自动预览的文件名（`*` 为通配符）。                                                                                                                                       |
| `scrollSync`                                    | `true`                                                                | 预览随编辑器滚动，编辑器也随预览滚动。                                                                                                                                           |
| `clickPreviewToRevealSource`                    | `false`                                                               | 在预览中点击会把编辑器滚动到对应的文字并把光标移到那里；在预览中选中文字也会在编辑器中选中它。更改后需要重新打开预览。                                                           |
| `highlightEditorSelectionInPreview`             | `true`                                                                | 在预览中高亮编辑器中选中的文字。                                                                                                                                                 |
| `liveUpdate`                                    | `true`                                                                | 输入时实时渲染预览。关闭时，保存文件时才渲染预览。                                                                                                                               |
| `liveUpdateDebounceMs`                          | `300`                                                                 | 改动之后等待多少毫秒才渲染预览。`0` 表示立即渲染。                                                                                                                               |
| `previewTheme`                                  | `github-light.css`                                                    | 预览的主题，例如 `github-light.css`、`one-dark.css` 或 `gothic.css`。                                                                                                            |
| `previewColorScheme`                            | `selectedPreviewTheme`                                                | `selectedPreviewTheme`：始终使用 `previewTheme`。`systemColorScheme`：随系统在预览的浅色和深色主题之间切换。`editorColorScheme`：同样在两者之间切换，但跟随 VS Code 的颜色主题。 |
| `codeBlockTheme`                                | `auto.css`                                                            | 代码块的主题。`auto.css` 会选择与预览主题相配的那一个。                                                                                                                          |
| `enablePreviewZenMode`                          | `true`                                                                | 隐藏预览中不属于内容的部分：块上的按钮、预览内的编辑器、阅读时间。                                                                                                               |
| `enablePreviewContextMenu`                      | `true`                                                                | 在预览中显示扩展自己的右键菜单。关闭时，显示的是浏览器的菜单。                                                                                                                   |
| `enablePreviewContextMenuAnimation`             | `true`                                                                | 右键菜单淡入淡出。关闭时，菜单立即打开和关闭。                                                                                                                                   |
| `useVSCodeThemeForContextMenu`                  | `false`                                                               | 用 VS Code 主题的颜色和字体绘制右键菜单。                                                                                                                                        |
| `enableImageLightbox`                           | `true`                                                                | 点击图片会在整个预览上显示它。                                                                                                                                                   |
| `mouseWheelZoom`                                | `true`                                                                | 按住 `Ctrl`（macOS 上为 `Cmd`）时用鼠标滚轮缩放预览。                                                                                                                            |
| `alwaysShowBacklinksInPreview`                  | `false`                                                               | 在每个预览下方显示[反向链接](zh-cn/backlinks-and-graph.md)。                                                                                                                     |
| `markdownFileExtensions`                        | `.md`, `.markdown`, `.mdown`, `.mkdn`, `.mkd`, `.rmd`, `.qmd`, `.mdx` | 被视为 Markdown 的文件扩展名。                                                                                                                                                   |
| `maxNoteFileSize`                               | `5242880`                                                             | 为 Wiki 链接、反向链接和标签建立索引的文件的最大大小（字节）。`0` 表示没有限制。                                                                                                 |
| `hideDefaultVSCodeMarkdownPreviewButtons`       | `true`                                                                | 隐藏 VS Code 自带的 Markdown 预览的按钮。更改后需要重启 VS Code。                                                                                                                |

## Markdown

| 设置                         | 默认值                                                 | 描述                                                                                                                                                                               |
| ---------------------------- | ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `markdownParser`             | `markdown-it`                                          | `markdown-it`：内置解析器。`pandoc`：用 [pandoc](zh-cn/pandoc.md?id=pandoc-parser) 渲染，需要安装 pandoc；在 VS Code for the Web 中不可用。`markdown-yo`：一个实验性的快速渲染器。 |
| `breakOnSingleNewLine`       | `true`                                                 | 单个换行符即换行，如同 GitHub。不开启时，单个换行符不会换行。                                                                                                                      |
| `enableLinkify`              | `true`                                                 | 把文字中写的地址变成链接。                                                                                                                                                         |
| `enableTypographer`          | `false`                                                | 把 `"` 和 `--` 转换成排版用的引号和破折号。                                                                                                                                        |
| `enableEmojiSyntax`          | `true`                                                 | `:smile:` 以及 `:fa-car:` 之类的 Font Awesome 图标。`pandoc` 解析器不支持。                                                                                                        |
| `enableExtendedTableSyntax`  | `false`                                                | 合并表格单元格。参见[扩展的语法](zh-cn/markdown-basics.md?id=扩展的语法)。                                                                                                         |
| `enableCriticMarkupSyntax`   | `false`                                                | [CriticMarkup](https://criticmarkup.com/users-guide.php)。`pandoc` 解析器不支持。                                                                                                  |
| `frontMatterRenderingOption` | `none`                                                 | 在预览中显示 front matter：`none`、`table`、`vertical table` 或 `code block`。                                                                                                     |
| `enableHTML5Embed`           | `false`                                                | 把指向音频或视频文件的链接变成播放器。                                                                                                                                             |
| `HTML5EmbedUseImageSyntax`   | `true`                                                 | 对 `![](...)` 也生成播放器。                                                                                                                                                       |
| `HTML5EmbedUseLinkSyntax`    | `false`                                                | 对普通链接 `[...](...)` 也生成播放器。                                                                                                                                             |
| `HTML5EmbedIsAllowedHttp`    | `false`                                                | 也嵌入来自 `http://` 地址的文件。                                                                                                                                                  |
| `HTML5EmbedAudioAttributes`  | `controls preload="metadata" width="320"`              | `<audio>` 标签的属性。                                                                                                                                                             |
| `HTML5EmbedVideoAttributes`  | `controls preload="metadata" width="320" height="240"` | `<video>` 标签的属性。                                                                                                                                                             |

## Wiki 链接与标签

| 设置                               | 默认值     | 描述                                                                                                                                          |
| ---------------------------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableWikiLinkSyntax`             | `true`     | `[[Note]]` 链接。关闭时，`[[...]]` 保持原样；`![[Note]]` 嵌入仍然有效。参见 [Wiki 链接](zh-cn/markdown-basics.md?id=wiki-链接（wikilinks）)。 |
| `useGitHubStylePipedLink`          | `false`    | 默认为 `[[Note\|Text]]`。开启时是 GitHub 的顺序，`[[Text\|Note]]`。                                                                           |
| `wikiLinkResolution`               | `relative` | `relative`：在当前笔记旁边查找笔记。`shortest`：按最短路径在工作区的任意位置查找。`absolute`：从工作区根目录解析。                            |
| `wikiLinkTargetFileExtension`      | `.md`      | Wiki 链接没有指明扩展名时使用的扩展名。                                                                                                       |
| `wikiLinkTargetFileNameChangeCase` | `none`     | 改变 Wiki 链接所指向的文件名的大小写，例如改为 `kebabCase`。                                                                                  |
| `enableTagSyntax`                  | `true`     | 文字中的 `#tag`。参见[标签](zh-cn/markdown-basics.md?id=标签（tags）)。                                                                       |

## 数学

| 设置                         | 默认值                                                    | 描述                                                                    |
| ---------------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------- |
| `mathRenderingOption`        | `KaTeX`                                                   | `KaTeX`、`MathJax`，或 `None` 关闭数学渲染。参见[数学](zh-cn/math.md)。 |
| `mathInlineDelimiters`       | `$...$` 与 `\(...\)`                                      | 一行文字之内数学表达式的分隔符。                                        |
| `mathBlockDelimiters`        | `$$...$$` 与 `\[...\]`                                    | 独占数行的数学表达式的分隔符。                                          |
| `mathjaxScriptSrc`           | `https://cdn.jsdelivr.net/npm/mathjax@4/tex-mml-chtml.js` | MathJax 的加载地址。留空即使用这个默认值。                              |
| `mathRenderingOnlineService` | `https://latex.codecogs.com/gif.latex`                    | 为 [Markdown 导出](zh-cn/markdown.md)把数学表达式变成图片的服务。       |

`mathjaxV3ScriptSrc` 是 `mathjaxScriptSrc` 的旧名称。

## 图表

| 设置                        | 默认值                                | 描述                                                                                        |
| --------------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------- |
| `mermaidTheme`              | `default`                             | Mermaid 图表的主题：`default`、`dark`、`forest`、`neutral` 或 `null`。                      |
| `plantumlServer`            | _empty_                               | 在服务器上渲染 PlantUML，例如 `https://kroki.io/plantuml/svg/`，而不是使用 `plantuml.jar`。 |
| `plantumlJarPath`           | _empty_                               | `plantuml.jar` 的路径。需要安装 Java。                                                      |
| `krokiServer`               | `https://kroki.io`                    | [Kroki](https://kroki.io/) 服务器。                                                         |
| `d2Path`                    | `d2`                                  | D2 程序。在 VS Code for the Web 中不可用。                                                  |
| `d2Layout`                  | `dagre`                               | D2 的布局引擎：`dagre`、`elk` 或 `tala`。                                                   |
| `d2Theme`                   | `0`                                   | D2 的主题（按编号）。                                                                       |
| `d2Sketch`                  | `false`                               | 以手绘风格绘制 D2 图表。                                                                    |
| `webSequenceDiagramsServer` | `https://www.websequencediagrams.com` | WebSequenceDiagrams 服务器。                                                                |
| `webSequenceDiagramsApiKey` | _empty_                               | WebSequenceDiagrams 的 API 密钥，绘制较宽的图表时需要它。                                   |

参见[图表](zh-cn/diagrams.md)。

## 幻灯片

| 设置            | 默认值      | 描述                                                                       |
| --------------- | ----------- | -------------------------------------------------------------------------- |
| `revealjsTheme` | `white.css` | 幻灯片的主题，例如 `white.css`、`black.css`、`dracula.css` 或 `none.css`。 |

参见[幻灯片制作](zh-cn/presentation.md)。

## 图片

| 设置              | 默认值    | 描述                                                                                |
| ----------------- | --------- | ----------------------------------------------------------------------------------- |
| `imageFolderPath` | `/assets` | 图片助手拷贝图片的目标文件夹。以 `/` 开头表示工作区根目录；否则是笔记所在的文件夹。 |
| `imageUploader`   | `imgur`   | 图片助手上传到的服务：`imgur`、`sm.ms` 或 `qiniu`。                                 |
| `qiniuAccessKey`  | _empty_   | 七牛云的 access key。                                                               |
| `qiniuSecretKey`  | _empty_   | 七牛云的 secret key。                                                               |
| `qiniuBucket`     | _empty_   | 七牛云的 bucket。                                                                   |
| `qiniuDomain`     | `http://` | 七牛云的域名。                                                                      |

参见[图片助手](zh-cn/image-helper.md)。

## 导出

| 设置                      | 默认值                                       | 描述                                                                                                                                                                                                                           |
| ------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `printBackground`         | `false`                                      | 打印 PDF 的背景颜色和图片。关闭时，PDF 以 `github-light` 主题打印。front matter 的 `print_background` 可以针对单个文件决定它。                                                                                                 |
| `exportColorScheme`       | `theme`                                      | 对 HTML 和浏览器导出：`theme` 保留所选的主题。`auto` 嵌入它们的浅色和深色两个版本，并跟随读者系统的配色。由 Chrome 或 Prince 打印的 PDF 不受影响。front matter 的 `html: {export_color_scheme: auto}` 可以针对单个文件决定它。 |
| `chromePath`              | _empty_                                      | [Chrome (Puppeteer) 导出](zh-cn/puppeteer.md)使用的 Chrome 程序。留空时会自动查找。                                                                                                                                            |
| `puppeteerArgs`           | `[]`                                         | Chrome 启动时附加给它的参数。                                                                                                                                                                                                  |
| `puppeteerWaitForTimeout` | `0`                                          | Chrome 在导出文件之前等待的时间（毫秒）。                                                                                                                                                                                      |
| `pandocPath`              | `pandoc`                                     | pandoc 程序。                                                                                                                                                                                                                  |
| `pandocMarkdownFlavor`    | `markdown-raw_tex+tex_math_single_backslash` | pandoc 读取的 Markdown flavor。                                                                                                                                                                                                |
| `pandocArguments`         | `[]`                                         | pandoc 作为解析器使用时附加给它的参数。请使用长参数名。                                                                                                                                                                        |
| `latexEngine`             | `pdflatex`                                   | pandoc PDF 导出和 LaTeX Code Chunk 使用的 LaTeX 引擎。                                                                                                                                                                         |
| `imageMagickPath`         | _empty_                                      | ImageMagick 程序（`magick` 或 `convert`），用于在 pandoc 和 Markdown 导出中把 SVG 转成 PNG。留空时使用内置的转换器。                                                                                                           |

## 脚本与安全

| 设置                    | 默认值                                               | 描述                                                                                                                                                                                              |
| ----------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableScriptExecution` | `false`                                              | 允许笔记运行程序：[Code Chunk](zh-cn/code-chunk.md)、笔记的 `pandoc_args`、它导入的 JavaScript 文件。只对你信任的文件开启。                                                                       |
| `enablePreviewScripts`  | `false`                                              | 运行 `head.html` 的 `<script>` 标签和笔记导入的 `.js` 文件。只加载工作区内或全局 `config.js` 旁边的文件；内联脚本和远程地址永远不会运行。它只能在用户设置中设置，并且在不受信任的工作区中被忽略。 |
| `protocolsWhiteList`    | `http://, https://, atom://, file://, mailto:, tel:` | 链接允许使用的协议。                                                                                                                                                                              |
| `jsdelivrCdnHost`       | `cdn.jsdelivr.net`                                   | MathJax 等库的加载来源 CDN，例如 `fastly.jsdelivr.net`。                                                                                                                                          |

这张表中指名程序或决定什么可以运行的设置不能在 `config.js` 中设置：参见[配置](zh-cn/config.md)。

## AI 翻译

| 设置                      | 默认值  | 描述                                                         |
| ------------------------- | ------- | ------------------------------------------------------------ |
| `aiTranslationProvider`   | _empty_ | 翻译使用的提供商，例如 `openai`、`anthropic` 或 `deepseek`。 |
| `aiTranslationModel`      | _empty_ | 该提供商的一个模型，例如 `gpt-4o-mini`。                     |
| `aiTranslationAutoUpdate` | `false` | 在你停止输入 3 秒后翻译改动过的块。                          |

参见 [AI 翻译](zh-cn/ai-translation.md)。

## 工具

| 设置                   | 默认值  | 描述                                                                                                                                                                     |
| ---------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `crossnoteServePort`   | `3000`  | [crossnote 服务器](zh-cn/serve-and-wiki.md)的端口。默认端口被占用时，会使用下一个空闲的端口。                                                                            |
| `configPath`           | _empty_ | 全局配置文件所在的文件夹。Windows 上默认为 `%USERPROFILE%\.crossnote`，其他平台上为 `$XDG_CONFIG_HOME/crossnote` 或 `~/.local/state/crossnote`。更改后需要重启 VS Code。 |
| `markdownYoBinaryPath` | _empty_ | `markdown-yo` 解析器的本地二进制文件，用它替代扩展自带的 WebAssembly 模块。                                                                                              |

[➔ 开发者](zh-cn/developer.md)
