# FAQ

1. **我找不到这个扩展？**  
   请搜索它的完整名称：`markdown-preview-enhanced`。

2. **我导出了一个 html 文件，想把它部署到我自己的远程服务器上。但是数学排版（MathJax 或 KaTeX）不工作，该怎么办？**  
   使用 `HTML (offline)` 导出：它会把脚本和样式都放进文件里。即便如此，MathJax 仍然从 CDN 加载，所以读者必须在线才能显示它。使用 KaTeX 时，数学所需的全部内容都在文件之中。

3. **我导出了一个幻灯片的 html 文件，想把它放到我的 Github Page 上或者远程部署？**  
   请查看上一个问题。

4. **怎么得到深色风格的预览？**  
   右键点击预览，然后选择 `Preview Theme` 和一个深色主题。或者更改设置 `previewTheme`。  
   设置 `previewColorScheme` 会跟随 VS Code 或系统的颜色主题，在预览的浅色和深色主题之间切换。  
   你也可以运行 `Markdown Preview Enhanced: Customize CSS (Global)` 命令，然后修改 `style.less` 文件。参见[自定义 CSS](zh-cn/customize-css.md)。

5. **预览非常非常卡？**  
   当你的 Markdown 文件太大，或者你写了太多的数学表达式或图表时，可能会发生这种情况。  
   因此我建议你关闭 `Live Update` 功能。  
   你可以运行 `Markdown Preview Enhanced: Toggle Live Update` 来关闭它。或者调高设置 `liveUpdateDebounceMs`。

6. **键盘快捷键不起作用？**  
   运行 `Preferences: Open Keyboard Shortcuts` 并搜索该命令，看看是否有另一个命令占用了相同的按键。如果找不到原因，请在 GitHub 上发一个 issue。

7. **一个 Code Chunk 运行不了？**  
   只有在设置 `enableScriptExecution` 开启时，Code Chunk 才会运行。参见 [Code Chunk](zh-cn/code-chunk.md)。

8. **一个 PlantUML 图画不出来？**  
   扩展不附带 `plantuml.jar`。请设置 `plantumlJarPath` 或 `plantumlServer`。参见[图表](zh-cn/diagrams.md)。

9. **在 VS Code for the Web 中没有提供某种导出？**  
   Web 扩展无法运行程序，所以那里没有导出。参见[在 VS Code 上安装](zh-cn/vscode-installation.md)。
