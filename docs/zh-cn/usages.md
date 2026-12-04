# 使用

打开**命令面板**（<kbd>ctrl-shift-p</kbd>，macOS 上为 <kbd>cmd-shift-p</kbd>），输入 `Markdown Preview Enhanced` 即可列出本扩展的所有命令。在以其他语言运行的 VS Code 中，命令的名称是被翻译过的，并以 `MPE:` 开头。

> 本页介绍的是 VS Code 扩展。Atom 包已经[不再维护](zh-cn/installation.md)。

> 在 _Windows_ 和 _Linux_ 上，<kbd>cmd</kbd> 键就是 <kbd>ctrl</kbd>。

## 命令

### 打开预览

- **Markdown Preview Enhanced: Open Preview**  
  <kbd>ctrl-shift-v</kbd>  
  在当前编辑器组中打开预览，并将焦点移到预览上。

- **Markdown Preview Enhanced: Open Preview to the Side**  
  <kbd>ctrl-k v</kbd>  
  在编辑器旁边打开预览，编辑器保持焦点。

- **Markdown Preview Enhanced: Open Locked Preview to the Side**  
  <kbd>ctrl-k shift-l</kbd>  
  同上，并将预览锁定到这个文件。

- **Markdown Preview Enhanced: Toggle Preview Lock**  
  <kbd>ctrl-k ctrl-shift-l</kbd>  
  锁定或解锁预览。锁定的预览不会跟随你切换到另一个文件；它的标签页标题中包含 `[Locked]`。

- **Markdown Preview Enhanced: Open Preview in Side Panel**  
  在次侧边栏（Secondary Side Bar）中显示预览，这样当你切换到其他文件时它会一直保留。面板的标题栏上有按钮，可以锁定预览、刷新预览、打开源文件，以及把预览移动到编辑器标签页中。设置 `automaticallyShowPreviewInSidePanel` 会把你打开的每个 Markdown 文件的预览都显示在那里。

打开文件时得到哪种预览由设置 `previewMode` 决定：

- **Single Preview**（默认）：所有编辑器共用一个预览标签页。它显示活动编辑器的文件，所以打开另一个文件会改变它显示的内容——除非它被锁定。
- **Multiple Previews**：每个文件都有自己的预览标签页。
- **Previews Only**：Markdown 文件直接作为预览打开，而不是文本编辑器。直接在预览中编辑文件：把鼠标悬停在要修改的块上并选择编辑按钮，或者右键点击预览并选择 `Edit Markdown` → `Open In-preview Editor`。

更改该设置后需要重启 VS Code。

### 操作笔记

- **Markdown Preview Enhanced: Open Graph View**  
  把工作区中的笔记以图谱形式显示。参见[反向链接与图谱视图](zh-cn/backlinks-and-graph.md)。

- **Markdown Preview Enhanced: Copy Block Reference**  
  如果光标所在的段落还没有 `^block-id`，就为它添加一个，并拷贝指向它的链接。参见[块引用](zh-cn/markdown-basics.md?id=块引用（block-id）)。只有当 `enableWikiLinkSyntax` 开启时才会列出该命令。

- **Markdown Preview Enhanced: Copy Current Source Path**  
  **Markdown Preview Enhanced: Copy Current Source Relative Path**  
  拷贝预览中正在显示的文件的路径。

- **Markdown Preview Enhanced: Open Current Source in Editor**  
  **Markdown Preview Enhanced: Open Current Source in Editor and Close Preview**  
  在文本编辑器中打开预览中正在显示的文件。

- **Markdown Preview Enhanced: Sync Preview**  
  <kbd>ctrl-shift-s</kbd>  
  将预览滚动到编辑器中光标所在的行。

### 在编辑器中插入

- **Markdown Preview Enhanced: Create TOC**  
  插入一个在文件保存时更新的目录（TOC）。[文档在这里](zh-cn/toc.md)。

- **Markdown Preview Enhanced: Insert New Slide**  
  插入 `<!-- slide -->` 并开始[幻灯片模式](zh-cn/presentation.md)。

- **Markdown Preview Enhanced: Insert Table**  
  插入一个 Markdown 表格。

- **Markdown Preview Enhanced: Insert Page Break**  
  插入 `<!-- pagebreak -->`。

### 自定义

这些命令各自打开一个文件；每个文件都有全局和工作区两个版本。参见[配置](zh-cn/config.md)。

- **Markdown Preview Enhanced: Customize CSS (Global)**、**(Workspace)**  
  预览的样式。这里有一个[快速教程](zh-cn/customize-css.md)。

- **Markdown Preview Enhanced: Open Config Script (Global)**、**(Workspace)**  
  `config.js` 脚本。

- **Markdown Preview Enhanced: Extend Parser (Global)**、**(Workspace)**  
  `parser.js` 脚本。[文档在这里](zh-cn/extend-parser.md)。

- **Markdown Preview Enhanced: Customize Preview Html Head (Global)**、**(Workspace)**  
  `head.html` 文件。

### 图片

- **Markdown Preview Enhanced: Image Helper**  
  插入图片链接、把图片文件拷贝到工作区，或上传图片。[文档在这里](zh-cn/image-helper.md)。
  ![screen shot 2017-06-06 at 3 42 31 pm](https://user-images.githubusercontent.com/1908863/26850896-c43be8e2-4ace-11e7-802d-6a7b51bf3130.png)

- **Markdown Preview Enhanced: Show Uploaded Images**  
  打开[全局配置文件夹](zh-cn/config.md)中的 `image_history.md` 文件。

### 运行代码

- **Markdown Preview Enhanced: Run Code Chunk**  
  <kbd>shift-enter</kbd>  
  运行光标所在的 [Code Chunk](zh-cn/code-chunk.md)。

- **Markdown Preview Enhanced: Run All Code Chunks**  
  <kbd>ctrl-shift-enter</kbd>  
  运行所有 [Code Chunks](zh-cn/code-chunk.md)。

只有设置 `enableScriptExecution` 开启时，Code Chunk 才会运行。

### 切换设置

- **Markdown Preview Enhanced: Toggle Scroll Sync**  
  开／关自动滚动同步。

- **Markdown Preview Enhanced: Toggle Live Update**  
  开／关实时更新。关闭时，只有保存文件才会渲染预览。

- **Markdown Preview Enhanced: Toggle Break On Single New Line**  
  开／关单个换行符换行。

### 翻译

- **Markdown Preview Enhanced: Set AI Translation API Key**
- **Markdown Preview Enhanced: Translate Current Preview**
- **Markdown Preview Enhanced: Show Original Translation**  
  使用你选择的 AI 提供商将预览翻译成中文。[文档在这里](zh-cn/ai-translation.md)。

### 服务与导出 wiki

- **Markdown Preview Enhanced: Start Crossnote Server**、**Stop Crossnote Server**  
  在浏览器中浏览工作区中的笔记。

- **Markdown Preview Enhanced: Build standalone Wiki (HTML)**  
  把工作区中的笔记打包成一个 HTML 文件。[文档在这里](zh-cn/serve-and-wiki.md)。

## 在预览中

**右键点击**预览即可打开它的右键菜单：

![context menu](https://user-images.githubusercontent.com/1908863/28199502-b9ba39c6-682b-11e7-8bb9-89661100389e.png)

- `Copy`（选中文字时）、`Open Graph View`、`Open in Browser`、`Translate` / `Show Original`。
- `Export`：`HTML`、`Chrome (Puppeteer)`、`PDF (Prince)`、`eBook`、`Pandoc`、`Save as Markdown` 和 `Wiki`。参见[文档导出](zh-cn/html.md)。
- `Edit Markdown`：在编辑器中打开该文件，或在预览内的编辑器中打开它。
- `Zen Mode`：隐藏块上的按钮、预览内的编辑器和阅读时间。
- `Image Helper`、`Sync Source`、`Zoom`。
- `Preview Theme`、`Code Block Theme`、`Reveal.js Theme`：修改用户设置中同名的设置。

预览的四周：

- 右上角的按钮在鼠标悬停于预览上时显示，它们分别用于回到顶部、刷新预览（清空缓存并重新渲染文件），以及开／关目录。
- 底部的栏显示阅读时间，并有图谱视图、[反向链接](zh-cn/backlinks-and-graph.md)、缩放和菜单的按钮。
- <kbd>esc</kbd> 开／关预览侧边的目录。在幻灯片中则开／关概览。
- 在预览获得焦点时按 <kbd>ctrl-shift-s</kbd>，编辑器会滚动到你正在阅读的文字——即菜单中的 `Sync Source` 项。
- 按住 <kbd>ctrl</kbd>（或 <kbd>cmd</kbd>）并滚动鼠标滚轮即可缩放预览。缩放范围是 20% 到 500%；菜单和底部的栏中也有相应的按钮。设置 `mouseWheelZoom` 可以关闭滚轮缩放。
- 点击图片会在整个窗口上显示它。<kbd>esc</kbd> 或点击背景即可关闭。
- 把鼠标悬停在一个块上，可以拷贝它的 Markdown、在预览中编辑它，或把它作为图片拷贝到剪贴板。

滚动同步默认开启：预览跟随编辑器中的光标，滚动预览也会滚动编辑器。设置 `scrollSync`、`clickPreviewToRevealSource` 和 `highlightEditorSelectionInPreview` 决定同步的内容。

## 快捷键

| 快捷键                                | 功能                                       |
| ------------------------------------- | ------------------------------------------ |
| <kbd>ctrl-shift-v</kbd>               | 打开预览                                   |
| <kbd>ctrl-k v</kbd>                   | 打开预览到侧边                             |
| <kbd>ctrl-k shift-l</kbd>             | 打开锁定的预览到侧边                       |
| <kbd>ctrl-k ctrl-shift-l</kbd>        | 锁定／解锁预览                             |
| <kbd>ctrl-shift-s</kbd>               | 同步预览（在编辑器中）/ 同步源（在预览中） |
| <kbd>shift-enter</kbd>                | 运行 Code Chunk                            |
| <kbd>ctrl-shift-enter</kbd>           | 运行所有的 Code Chunks                     |
| <kbd>esc</kbd>（在预览中）            | 开／关目录                                 |
| <kbd>ctrl</kbd>/<kbd>cmd</kbd> + 滚轮 | 缩放预览                                   |

## 插件设置

### VS Code

运行 `Preferences: Open Settings` 命令，然后搜索 `@ext:shd101wyy.markdown-preview-enhanced` 即可查看本扩展的所有设置。在 `settings.json` 中，这些设置都以 `markdown-preview-enhanced.` 开头。

![package settings](https://user-images.githubusercontent.com/1908863/28199551-2719acb8-682c-11e7-8163-e064ad8fe41c.png)

所有设置都记录在[设置](zh-cn/settings.md)中。

### Atom

如果你想要打开插件设置，请按下 <kbd>cmd-shift-p</kbd> 然后选择 `Settings View: Open`，接着点击 `Packages`。

在 `Installed Packages` 下面搜索 `markdown-preview-enhanced`：  
![screen shot 2017-06-06 at 3 57 22 pm](https://user-images.githubusercontent.com/1908863/26851561-d6b1ca30-4ad0-11e7-96fd-6e436b5de45b.png)

点击 `Settings` 按钮：

![screen shot 2017-07-14 at 12 35 13 am](https://user-images.githubusercontent.com/1908863/28199574-50595dbc-682c-11e7-9d94-264e46387da8.png)

[➔ Markdown 基本要素](zh-cn/markdown-basics.md)
