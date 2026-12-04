# HTML 导出

## 使用

右键点击预览，然后点击 `HTML` 标签。  
接着选择：

- `HTML (offline)`
  选择这个选项如果你要离线使用这个 html 文件。
- `HTML (cdn hosted)`
  选择这个选项如果你要远程或在服务器上使用这个 html 文件。

![screen shot 2017-07-14 at 1 14 28 am](https://user-images.githubusercontent.com/1908863/28200455-d5a12d60-6831-11e7-8572-91d3845ce8cf.png)

文件 `<name>.html` 会写在这个 Markdown 文件的旁边。`HTML (offline)` 会把脚本和样式都放进文件中；即便如此，MathJax 仍然是从 CDN 加载的。

## 设置

默认：

```yaml
---
html:
  embed_local_images: false
  embed_svg: true
  offline: false
  toc: undefined
  export_color_scheme: theme

print_background: false
---

```

如果 `embed_local_images` 被设置为 `true`，那么所有的本地图片将会被嵌入为 `base64` 格式。

要生成边栏目录，你需要在扩展的设置中开启 [enableScriptExecution](zh-cn/settings.md)。

如果 `toc` 被设置为 `false`，那么边栏目录将会被隐藏。如果 `toc` 被设置为 `true`，那么边栏目录将会被缺省启动并显示。如果 `toc` 没有被设置，那么缺省边栏目录将会被启动，但是并不显示。

`export_color_scheme` 是 `theme` 或 `auto`，如同设置 [exportColorScheme](zh-cn/settings.md)。`auto` 让文件跟随读者系统的配色。

在 VS Code for the Web 中无法使用这个导出。

## 保存时自动导出

添加 front-matter 如下：

```yaml
---
export_on_save:
  html: true
---

```

这样当你保存你的 markdown 文件时，html 文件将会被自动导出。
