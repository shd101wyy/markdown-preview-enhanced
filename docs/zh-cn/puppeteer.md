# Chrome (Puppeteer) 导出

## 准备

你需要预先安装好 [Chrome 浏览器](https://www.google.com/chrome/)。

> 有一个名为 `chromePath` 的扩展设置，可以让你指定 Chrome 可执行文件的路径。默认情况下你不需要修改它。MPE 扩展会自动寻找这个路径。

在 VS Code for the Web 中无法使用这个导出。

## 使用

右键点击预览，选择 `Chrome (Puppeteer)`。接着选择 `PDF`、`PNG` 或 `JPEG`。文件 `<name>.pdf`、`<name>.png` 或 `<name>.jpeg` 会写在这个 Markdown 文件的旁边。

幻灯片打印时每张幻灯片一页。参见[幻灯片](zh-cn/presentation.md)。

## 设置 Puppeteer

你可以在 front-matter 中编写 [PDF](https://pptr.dev/api/puppeteer.pdfoptions) 和 [Screenshot](https://pptr.dev/api/puppeteer.screenshotoptions) 的导出配置。例如：

```yaml
---
puppeteer:
  landscape: true
  format: "A4"
  timeout: 3000 # <= 特殊设置，意味着等待（waitFor） 3000 毫秒
---

```

默认情况下，PDF 的每一边都有 `1cm` 的页边距，而 PNG 或 JPEG 文件会写入整个页面。

设置 `chromePath`、`puppeteerArgs` 和 `puppeteerWaitForTimeout` 在[设置](zh-cn/settings.md)中有说明。只有在 `printBackground` 开启时，PDF 才会打印背景。

## 保存时自动导出

```yaml
---
export_on_save:
  puppeteer: true # 保存时导出一个 PDF
  # puppeteer: "png" # 保存时导出一个 PNG 文件
  # puppeteer: ["pdf", "png"] # 保存时导出两者
---

```

## 自定义 CSS

<kbd>cmd-shift-p</kbd> 然后运行 `Markdown Preview Enhanced: Customize CSS (Global)` 命令打开 `style.less` 文件后，添加并修改以下的代码：

```less
.markdown-preview.markdown-preview {
  @media print {
    // your code here
  }
}
```
