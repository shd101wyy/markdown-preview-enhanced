# VS Code 版本安装教程

这里有如下方式安装此插件：

## 通过 VS Code 安装（推荐）

打开 **vscode** 编辑器，在 `Extensions` 中搜索 `markdown-preview-enhanced`，接着点击 `Install` 按钮。本扩展需要 VS Code `1.82` 或更新的版本。

您还可以在 VS Code for the Web 上安装此扩展。只需打开[VS Code for the web](https://vscode.dev/)，然后在 `Extensions` 中搜索 `markdown-preview-enhanced`，然后单击 `Install` 按钮。

![screen shot 2017-07-14 at 12 23 32 am](https://user-images.githubusercontent.com/1908863/28199365-bb03a570-682a-11e7-8f65-d7d2b258d583.png)

## VS Code for the Web

在 [VS Code for the Web](https://vscode.dev/) 中，预览、图表、数学、Wiki 链接、反向链接和图谱视图都与桌面版 VS Code 中一样工作。Web 扩展无法在你的电脑上运行程序，所以有一些东西在那里是缺失的：

- 每一种[导出](zh-cn/html.md)，以及 `Open in Browser`；
- `pandoc` 解析器，以及 [D2](zh-cn/diagrams.md?id=d2) 图表；
- [图片助手](zh-cn/image-helper.md)、[crossnote 服务器和独立 wiki](zh-cn/serve-and-wiki.md)；
- 命令 `Create TOC`、`Show Uploaded Images`，以及打开配置文件的那些命令：`Customize CSS`、`Open Config Script`、`Extend Parser`、`Customize Preview Html Head`。工作区的 `.crossnote` 文件夹中的文件在你自己创建它们时就会生效。

## 通过 GitHub 安装

- 从 [Releases](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/releases) 下载 `markdown-preview-enhanced-*.vsix` 文件。
- 打开 **vscode**，运行 `Extension: Install from VSIX` 命令，然后选择你刚刚下载好的 `*.vsix` 文件。

## DevContainer 设置

[DocuKit](https://github.com/logwolvy/docukit) 无需手动安装 MPE 和所需的依赖，就能提供无缝的开箱即用体验。

[➔ 使用](zh-cn/usages.md)
