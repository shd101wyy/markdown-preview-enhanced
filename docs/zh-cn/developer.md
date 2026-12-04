# 开发者文档

欢迎提交 pull request、报告问题或请求新功能！

## 为 VS Code 开发这个扩展

- 这个扩展是 [vscode-markdown-preview-enhanced](https://github.com/shd101wyy/vscode-markdown-preview-enhanced)。克隆它，运行 `pnpm install`，在 **vscode** 中打开这个文件夹，然后开始调试。
- Markdown 的渲染——预览本身、图表、数学、导出——由其引擎 [crossnote](https://github.com/shd101wyy/crossnote) 完成。要改动预览显示的内容，就要在那里改动；扩展把它作为依赖加载。

这两个仓库都在各自的 `AGENTS.md` 中描述了如何构建和测试它们。

## 文档

这些页面位于 [markdown-preview-enhanced](https://github.com/shd101wyy/markdown-preview-enhanced) 中，由 [docsify](https://docsify.js.org/) 展示。英文页面是 `docs/<name>.md`；译文位于 `docs/<language>/<name>.md`。还没有翻译的页面会以英文打开。

[➔ 额外](zh-cn/extra.md)
