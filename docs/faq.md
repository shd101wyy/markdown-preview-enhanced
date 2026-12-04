# FAQ

1. **I am not able to find this extension?**  
   Please search for the full name of it: `markdown-preview-enhanced`.

2. **I exported a html file, and I want to deploy it on my own remote server. But math typesetting (MathJax or KaTeX) doesn't work, what should I do?**  
   Export with `HTML (offline)`: it puts the scripts and the styles into the file. MathJax is loaded from a CDN even then, so the reader has to be online for it. With KaTeX everything the math needs is in the file.

3. **I exported a presentation html file, and I want to put it on my Github Page or deploy remotely?**  
   Please check the last question.

4. **How do I get dark style preview?**  
   Right-click the preview, then choose `Preview Theme` and a dark theme. Or change the setting `previewTheme`.  
   The setting `previewColorScheme` switches between the light and the dark theme of the preview with the color theme of VS Code or of the system.  
   You can also run `Markdown Preview Enhanced: Customize CSS (Global)` command, then modify the `style.less` file. See [Customize CSS](customize-css.md).

5. **The preview is super super lagging?**  
   This might happen when your markdown file is too big, or you are writing too many math or graphs.  
   Therefore I would like to recommend you to disable `Live Update` functionality.  
   You can run `Markdown Preview Enhanced: Toggle Live Update` to disable it. Or raise the setting `liveUpdateDebounceMs`.

6. **Keyboard Shortcut doesn't work?**  
   Run `Preferences: Open Keyboard Shortcuts` and search for the command, to see whether another command takes the same keys. If you cannot find the cause, post an issue on GitHub.

7. **A code chunk does not run?**  
   Code chunks run only when the setting `enableScriptExecution` is on. See [Code Chunk](code-chunk.md).

8. **A PlantUML diagram is not drawn?**  
   No `plantuml.jar` comes with the extension. Set `plantumlJarPath` or `plantumlServer`. See [Diagrams](diagrams.md).

9. **An export is not offered in VS Code for the Web?**  
   The web extension cannot run programs, so there are no exports there. See [Installation on VS Code](vscode-installation.md).
