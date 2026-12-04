# 保存为 Markdown

**Markdown Preview Enhanced** 支持编译成 **GitHub Flavored Markdown**，这样导出的 markdown 文件会包含所有的图表（以 png 图片形式）、code chunk（隐藏代码，只包含结果）、数学排版（以图片显示）等等，并且可以发布到 GitHub 上。

## 使用

右键点击预览，然后选择 `Save as Markdown`。

[Code Chunks](zh-cn/code-chunk.md) 不会被这个导出重新运行：请先在预览中运行它们，它们最后一次的输出会被写入文件。

## 设置

你可以通过 front-matter 来设置图片的保存路径以及输出路径。

```yaml
---
markdown:
  image_dir: /assets
  path: output.md
  ignore_from_front_matter: true
  absolute_image_path: false
---

```

**image_dir** `可选`  
定义了你想把生成的图片保存在哪里。例如，`/assets` 意味着所有的图片将会被保存到项目目录下的 `assets` 文件夹内。如果 **image_dir** 没有被提供，就会使用设置 `imageFolderPath`。默认为 `/assets`。

**path** `可选`  
定义了你想把 markdown 文件输出到哪里。如果 **path** 没有被指定，就会使用 `filename_.md` 作为目标文件。

**ignore_from_front_matter** `可选`  
如果设置为 `false`，那么 `markdown` 将会被包含于导出的文件中的 front-matter 中。

**absolute_image_path** `可选`  
确定使用绝对还是相对的图片路径。

数学表达式会变成来自设置 `mathRenderingOnlineService` 所指服务的图片。

## 图表

在预览中由脚本绘制的图表会被保存为 PNG 图片：`mermaid`、`pele`、`wavedrom`、`puml` 和 `plantuml`、`viz` 和 `dot`、`vega`、`vega-lite`。`d2`、`tikz`、`bitfield`、`wsd` 和 Kroki 图表则保持为代码块。参见[图表](zh-cn/diagrams.md)。

## 保存时自动导出

添加 front-matter 如下：

```yaml
---
export_on_save:
  markdown: true
---

```

这样每次当你保存你的 markdown 文件时，目标 markdown 将会自动被导出。

## 已知问题

- 数学表达式可能显示有问题。

[➔ crossnote 服务器与独立 wiki](zh-cn/serve-and-wiki.md)
