# Settings

All settings of the extension are VS Code settings. Run `Preferences: Open Settings` and search `@ext:shd101wyy.markdown-preview-enhanced`, or edit `settings.json`, where every setting starts with `markdown-preview-enhanced.`. The tables below leave that prefix out.

The preview theme, the code block theme and the presentation theme can also be changed from the [context menu of the preview](usages.md?id=in-the-preview).

## Preview

| Setting                                         | Default                                                               | Description                                                                                                                                                                                                        |
| ----------------------------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `previewMode`                                   | `Single Preview`                                                      | `Single Preview`: one preview for all editors. `Multiple Previews`: one preview for each file. `Previews Only`: open Markdown files as previews. Restart VS Code after a change.                                   |
| `showPreviewTabTitlePrefix`                     | `true`                                                                | Show the `Preview` prefix in the title of a preview tab.                                                                                                                                                           |
| `automaticallyShowPreviewOfMarkdownBeingEdited` | `false`                                                               | Open a preview to the side of a Markdown file that has none, and show the preview of a file that has one, when the file becomes active.                                                                            |
| `automaticallyShowPreviewInSidePanel`           | `false`                                                               | Show the preview of every Markdown file you open in the Side Panel.                                                                                                                                                |
| `disableAutoPreviewForUriSchemes`               | `["vscode-notebook-cell"]`                                            | Documents with one of these URI schemes do not trigger an automatic preview.                                                                                                                                       |
| `disableAutoPreviewForFilePatterns`             | `[]`                                                                  | File names (with `*` as a wildcard) that do not trigger an automatic preview.                                                                                                                                      |
| `scrollSync`                                    | `true`                                                                | Scroll the preview with the editor, and the editor with the preview.                                                                                                                                               |
| `clickPreviewToRevealSource`                    | `false`                                                               | A click in the preview scrolls the editor to that text and moves the cursor there; selecting text in the preview selects it in the editor. Reopen the preview after a change.                                      |
| `highlightEditorSelectionInPreview`             | `true`                                                                | Highlight in the preview the text that is selected in the editor.                                                                                                                                                  |
| `liveUpdate`                                    | `true`                                                                | Render the preview while you type. While it is off, the preview is rendered when the file is saved.                                                                                                                |
| `liveUpdateDebounceMs`                          | `300`                                                                 | How long, in milliseconds, to wait after a change before the preview is rendered. `0` renders at once.                                                                                                             |
| `previewTheme`                                  | `github-light.css`                                                    | The theme of the preview, for example `github-light.css`, `one-dark.css` or `gothic.css`.                                                                                                                          |
| `previewColorScheme`                            | `selectedPreviewTheme`                                                | `selectedPreviewTheme`: always the `previewTheme`. `systemColorScheme`: switch between the light and the dark theme of the preview with the system. `editorColorScheme`: the same with the color theme of VS Code. |
| `codeBlockTheme`                                | `auto.css`                                                            | The theme of code blocks. `auto.css` picks the one that matches the preview theme.                                                                                                                                 |
| `enablePreviewZenMode`                          | `true`                                                                | Hide what is not the content of the preview: the buttons of a block, the editor inside the preview, the reading time.                                                                                              |
| `enablePreviewContextMenu`                      | `true`                                                                | Show the extension's own right-click menu in the preview. While it is off, the menu of the browser is shown.                                                                                                       |
| `enablePreviewContextMenuAnimation`             | `true`                                                                | Fade the right-click menu in and out. While it is off, the menu opens and closes at once.                                                                                                                          |
| `useVSCodeThemeForContextMenu`                  | `false`                                                               | Draw the right-click menu in the colors and the font of the VS Code theme.                                                                                                                                         |
| `enableImageLightbox`                           | `true`                                                                | A click on an image shows it over the whole preview.                                                                                                                                                               |
| `mouseWheelZoom`                                | `true`                                                                | Zoom the preview with the mouse wheel while `Ctrl` (or `Cmd` on macOS) is held.                                                                                                                                    |
| `alwaysShowBacklinksInPreview`                  | `false`                                                               | Show the [backlinks](backlinks-and-graph.md) under every preview.                                                                                                                                                  |
| `markdownFileExtensions`                        | `.md`, `.markdown`, `.mdown`, `.mkdn`, `.mkd`, `.rmd`, `.qmd`, `.mdx` | The file extensions that count as Markdown.                                                                                                                                                                        |
| `maxNoteFileSize`                               | `5242880`                                                             | The largest file, in bytes, that is indexed for wikilinks, backlinks and tags. `0` is no limit.                                                                                                                    |
| `hideDefaultVSCodeMarkdownPreviewButtons`       | `true`                                                                | Hide the buttons of the Markdown preview that comes with VS Code. Restart VS Code after a change.                                                                                                                  |

## Markdown

| Setting                      | Default                                                | Description                                                                                                                                                                                           |
| ---------------------------- | ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `markdownParser`             | `markdown-it`                                          | `markdown-it`: the built-in parser. `pandoc`: render with [pandoc](pandoc.md?id=pandoc-parser), which has to be installed; not in VS Code for the Web. `markdown-yo`: an experimental, fast renderer. |
| `breakOnSingleNewLine`       | `true`                                                 | End a line with a single newline, as on GitHub. Without it, a single newline does not break the line.                                                                                                 |
| `enableLinkify`              | `true`                                                 | Turn an address written in the text into a link.                                                                                                                                                      |
| `enableTypographer`          | `false`                                                | Turn `"` and `--` into typographic quotes and dashes.                                                                                                                                                 |
| `enableEmojiSyntax`          | `true`                                                 | `:smile:` and the Font Awesome icons such as `:fa-car:`. Not with the `pandoc` parser.                                                                                                                |
| `enableExtendedTableSyntax`  | `false`                                                | Merge table cells. See [Extended syntax](markdown-basics.md?id=extended-syntax).                                                                                                                      |
| `enableCriticMarkupSyntax`   | `false`                                                | [CriticMarkup](https://criticmarkup.com/users-guide.php). Not with the `pandoc` parser.                                                                                                               |
| `frontMatterRenderingOption` | `none`                                                 | Show the front matter in the preview: `none`, `table`, `vertical table` or `code block`.                                                                                                              |
| `enableHTML5Embed`           | `false`                                                | Turn a link to an audio or a video file into a player.                                                                                                                                                |
| `HTML5EmbedUseImageSyntax`   | `true`                                                 | The player is also written for `![](...)`.                                                                                                                                                            |
| `HTML5EmbedUseLinkSyntax`    | `false`                                                | The player is also written for a plain link `[...](...)`.                                                                                                                                             |
| `HTML5EmbedIsAllowedHttp`    | `false`                                                | Also embed a file that comes from an `http://` address.                                                                                                                                               |
| `HTML5EmbedAudioAttributes`  | `controls preload="metadata" width="320"`              | The attributes of the `<audio>` tag.                                                                                                                                                                  |
| `HTML5EmbedVideoAttributes`  | `controls preload="metadata" width="320" height="240"` | The attributes of the `<video>` tag.                                                                                                                                                                  |

## Wikilinks and tags

| Setting                            | Default    | Description                                                                                                                                                             |
| ---------------------------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableWikiLinkSyntax`             | `true`     | `[[Note]]` links. While it is off, `[[...]]` stays as written; `![[Note]]` embeds keep working. See [Wikilinks](markdown-basics.md?id=wikilinks).                       |
| `useGitHubStylePipedLink`          | `false`    | `[[Note\|Text]]` by default. On: the GitHub order, `[[Text\|Note]]`.                                                                                                    |
| `wikiLinkResolution`               | `relative` | `relative`: look for the note next to the current one. `shortest`: find it anywhere in the workspace, by the shortest path. `absolute`: from the root of the workspace. |
| `wikiLinkTargetFileExtension`      | `.md`      | The extension a wikilink gets when it names none.                                                                                                                       |
| `wikiLinkTargetFileNameChangeCase` | `none`     | Change the case of the file name that a wikilink names, for example to `kebabCase`.                                                                                     |
| `enableTagSyntax`                  | `true`     | `#tag` in the text. See [Tags](markdown-basics.md?id=tags).                                                                                                             |

## Math

| Setting                      | Default                                                   | Description                                                                                |
| ---------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `mathRenderingOption`        | `KaTeX`                                                   | `KaTeX`, `MathJax`, or `None` to turn math off. See [Math](math.md).                       |
| `mathInlineDelimiters`       | `$...$` and `\(...\)`                                     | The delimiters of an expression inside a line of text.                                     |
| `mathBlockDelimiters`        | `$$...$$` and `\[...\]`                                   | The delimiters of an expression on lines of its own.                                       |
| `mathjaxScriptSrc`           | `https://cdn.jsdelivr.net/npm/mathjax@4/tex-mml-chtml.js` | Where MathJax is loaded from. Leave it empty for this default.                             |
| `mathRenderingOnlineService` | `https://latex.codecogs.com/gif.latex`                    | The service that turns an expression into an image for the [Markdown export](markdown.md). |

`mathjaxV3ScriptSrc` is the old name of `mathjaxScriptSrc`.

## Diagrams

| Setting                     | Default                               | Description                                                                                                |
| --------------------------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `mermaidTheme`              | `default`                             | The theme of Mermaid diagrams: `default`, `dark`, `forest`, `neutral` or `null`.                           |
| `plantumlServer`            | _empty_                               | Render PlantUML on a server, for example `https://kroki.io/plantuml/svg/`, instead of with `plantuml.jar`. |
| `plantumlJarPath`           | _empty_                               | The path of `plantuml.jar`. Java has to be installed.                                                      |
| `krokiServer`               | `https://kroki.io`                    | The [Kroki](https://kroki.io/) server.                                                                     |
| `d2Path`                    | `d2`                                  | The D2 program. Not in VS Code for the Web.                                                                |
| `d2Layout`                  | `dagre`                               | The layout engine of D2: `dagre`, `elk` or `tala`.                                                         |
| `d2Theme`                   | `0`                                   | The theme of D2, by its number.                                                                            |
| `d2Sketch`                  | `false`                               | Draw D2 diagrams in the hand-drawn style.                                                                  |
| `webSequenceDiagramsServer` | `https://www.websequencediagrams.com` | The WebSequenceDiagrams server.                                                                            |
| `webSequenceDiagramsApiKey` | _empty_                               | The API key of WebSequenceDiagrams, needed for wide diagrams.                                              |

See [Diagrams](diagrams.md).

## Presentation

| Setting         | Default     | Description                                                                                    |
| --------------- | ----------- | ---------------------------------------------------------------------------------------------- |
| `revealjsTheme` | `white.css` | The theme of presentations, for example `white.css`, `black.css`, `dracula.css` or `none.css`. |

See [Presentation](presentation.md).

## Images

| Setting           | Default   | Description                                                                                                            |
| ----------------- | --------- | ---------------------------------------------------------------------------------------------------------------------- |
| `imageFolderPath` | `/assets` | Where the Image Helper copies images to. A leading `/` is the root of the workspace; otherwise the folder of the note. |
| `imageUploader`   | `imgur`   | The service the Image Helper uploads to: `imgur`, `sm.ms` or `qiniu`.                                                  |
| `qiniuAccessKey`  | _empty_   | The access key of Qiniu.                                                                                               |
| `qiniuSecretKey`  | _empty_   | The secret key of Qiniu.                                                                                               |
| `qiniuBucket`     | _empty_   | The bucket of Qiniu.                                                                                                   |
| `qiniuDomain`     | `http://` | The domain of Qiniu.                                                                                                   |

See [Image Helper](image-helper.md).

## Export

| Setting                   | Default                                      | Description                                                                                                                                                                                                                                                                                               |
| ------------------------- | -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `printBackground`         | `false`                                      | Print the background colors and images of a PDF. While it is off, a PDF is printed in the `github-light` theme. The front matter `print_background` decides it for one file.                                                                                                                              |
| `exportColorScheme`       | `theme`                                      | For HTML and browser exports: `theme` keeps the chosen themes. `auto` embeds the light and the dark variant of them and follows the color scheme of the reader's system. A PDF printed by Chrome or Prince is not affected. The front matter `html: {export_color_scheme: auto}` decides it for one file. |
| `chromePath`              | _empty_                                      | The Chrome program for the [Chrome (Puppeteer) export](puppeteer.md). It is found automatically while this is empty.                                                                                                                                                                                      |
| `puppeteerArgs`           | `[]`                                         | Arguments given to Chrome when it starts.                                                                                                                                                                                                                                                                 |
| `puppeteerWaitForTimeout` | `0`                                          | How long, in milliseconds, Chrome waits before it exports a file.                                                                                                                                                                                                                                         |
| `pandocPath`              | `pandoc`                                     | The pandoc program.                                                                                                                                                                                                                                                                                       |
| `pandocMarkdownFlavor`    | `markdown-raw_tex+tex_math_single_backslash` | The Markdown flavor that pandoc reads.                                                                                                                                                                                                                                                                    |
| `pandocArguments`         | `[]`                                         | Arguments for pandoc while it is used as the parser. Use long argument names.                                                                                                                                                                                                                             |
| `latexEngine`             | `pdflatex`                                   | The LaTeX engine for the pandoc PDF export and for LaTeX code chunks.                                                                                                                                                                                                                                     |
| `imageMagickPath`         | _empty_                                      | The ImageMagick program (`magick` or `convert`), used to turn SVG into PNG in the pandoc and the Markdown export. The built-in converter is used while this is empty.                                                                                                                                     |

## Scripts and security

| Setting                 | Default                                              | Description                                                                                                                                                                                                                                                                                    |
| ----------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableScriptExecution` | `false`                                              | Let a note run programs: [code chunks](code-chunk.md), the `pandoc_args` of a note, the JavaScript files it imports. Turn it on only for files you trust.                                                                                                                                      |
| `enablePreviewScripts`  | `false`                                              | Run the `<script>` tags of a `head.html` and the `.js` files a note imports. Only files inside the workspace or beside the global `config.js` are loaded; inline scripts and remote addresses never run. It can be set in the user settings only, and it is ignored in an untrusted workspace. |
| `protocolsWhiteList`    | `http://, https://, atom://, file://, mailto:, tel:` | The protocols that a link may have.                                                                                                                                                                                                                                                            |
| `jsdelivrCdnHost`       | `cdn.jsdelivr.net`                                   | The CDN that libraries such as MathJax are loaded from, for example `fastly.jsdelivr.net`.                                                                                                                                                                                                     |

The settings of this table that name a program or decide what runs cannot be set in a `config.js`: see [Configuration](config.md).

## AI translation

| Setting                   | Default | Description                                                                       |
| ------------------------- | ------- | --------------------------------------------------------------------------------- |
| `aiTranslationProvider`   | _empty_ | The provider of the translation, for example `openai`, `anthropic` or `deepseek`. |
| `aiTranslationModel`      | _empty_ | A model of that provider, for example `gpt-4o-mini`.                              |
| `aiTranslationAutoUpdate` | `false` | Translate the blocks that changed, 3 seconds after you stop typing.               |

See [AI Translation](ai-translation.md).

## Tools

| Setting                | Default | Description                                                                                                                                                                                           |
| ---------------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `crossnoteServePort`   | `3000`  | The port of the [crossnote server](serve-and-wiki.md). When the default port is taken, the next free one is used.                                                                                     |
| `configPath`           | _empty_ | The folder of the global configuration files. By default `%USERPROFILE%\.crossnote` on Windows, `$XDG_CONFIG_HOME/crossnote` or `~/.local/state/crossnote` elsewhere. Restart VS Code after a change. |
| `markdownYoBinaryPath` | _empty_ | The native binary of the `markdown-yo` parser, used instead of the WebAssembly module that comes with the extension.                                                                                  |

[➔ For Developer](developer.md)
