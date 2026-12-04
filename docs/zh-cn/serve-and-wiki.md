# crossnote 服务器与独立 wiki

这两个功能都作用于工作区文件夹中的 Markdown 文件。它们在 VS Code for the Web 中都不可用。

## crossnote 服务器

运行 `Markdown Preview Enhanced: Start Crossnote Server`，即可在浏览器标签页中浏览和编辑工作区中的笔记。VS Code 会显示消息 `crossnote server is running at http://127.0.0.1:3000`，并带有 `Open in browser` 按钮。

这个页面与扩展的预览是同一个预览，带有工作区的[配置](zh-cn/config.md)，运行在一个属于自己的编辑器中：

- 用 <kbd>ctrl-p</kbd>（macOS 上为 <kbd>cmd-p</kbd>）选择文件，用标签页打开文件，把页面拆分成多个窗格，切换到 zen 模式。
- 预览跟随文件：文件在磁盘上被改动时——无论被哪个程序改动——它都会重新渲染。
- 在预览内的编辑器中编辑笔记；文件会立即写入。点击任务列表的复选框也会写入文件。
- [Code Chunk](zh-cn/code-chunk.md) 可以运行，右键菜单中的[导出](zh-cn/html.md)可以使用，还有一个整个工作区的[图谱视图](zh-cn/backlinks-and-graph.md)。

服务器只监听 `127.0.0.1`，因此无法从另一台电脑访问它，它也不询问密码。端口来自设置 `crossnoteServePort`（默认为 `3000`）。默认端口被占用时，会使用下一个空闲的端口；你自己选择的端口必须空闲。

运行 `Markdown Preview Enhanced: Stop Crossnote Server` 即可停止它。关闭 VS Code 时它也会停止。

## 独立 wiki

运行 `Markdown Preview Enhanced: Build standalone Wiki (HTML)`，或者在预览的右键菜单中选择 `Export` → `Wiki`，即可把工作区中的笔记打包成**一个 HTML 文件**。这个文件可以在任何浏览器中打开：不需要服务器，也不需要扩展。

- 它包含工作区文件夹中的每一个 Markdown 文件（`.md`、`.markdown`、`.mdx`），每个文件都预先渲染好。`node_modules`、`.git` 和以点开头的文件夹会被排除，`.gitignore` 排除的内容也同样被排除。
- 它以与 crossnote 服务器相同的编辑器打开：标签页、拆分窗格、<kbd>ctrl-p</kbd>（<kbd>cmd-p</kbd>）的文件选择器、zen 模式。
- 笔记之间的链接、[Wiki 链接](zh-cn/markdown-basics.md?id=wiki-链接（wikilinks）)、图表、数学、侧边的目录、缩放、图谱视图和反向链接都可以使用。预览、代码块和幻灯片的主题可以在右键菜单中切换。
- 本地图片会嵌入到文件中。来自网络的图片也会被下载一次然后嵌入（每张最多 8 MB）；无法获取的图片保留它的地址。
- 这个 wiki 是只读的：笔记不能编辑，Code Chunk 不能运行，也没有导出。

无法渲染的笔记会被排除在外。对于数量庞大的笔记集合，文件会变得很大，因为每一个笔记和每一张图片都在其中。由 MathJax 绘制的数学表达式从 CDN 加载，所以读者必须在线；KaTeX 则包含在文件之中。

[➔ 配置](zh-cn/config.md)
