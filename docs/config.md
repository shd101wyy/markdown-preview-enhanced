# Configuration

The extension is configured by its [settings](settings.md) and by four files: `config.js`, `style.less`, `parser.js` and `head.html`. Every file exists in a global and in a workspace version. A file of the workspace is added to the global one, and the two of them are added to the settings.

## Global

There is a global `config.js` script that could be used to configure the Markdown Preview Enhanced extension. You can run `Markdown Preview Enhanced: Open Config Script (Global)` command to open it.

- For Windows, it is located at `%USERPROFILE%\.crossnote\config.js`.
- For macOS and Linux, it is located at `$XDG_CONFIG_HOME/crossnote/config.js` if the variable `XDG_CONFIG_HOME` is set, otherwise at `$HOME/.local/state/crossnote/config.js`.

The setting `configPath` points the extension to another folder.

Below is an example of the `config.js` script:

```javascript
({
  katexConfig: {
    macros: {},
  },

  mathjaxConfig: {
    tex: {},
    options: {},
    loader: {},
  },

  mermaidConfig: {
    startOnLoad: false,
  },
});
```

The script has to evaluate to an object, so it is written in parentheses. It runs in a sandbox: it can neither read files nor run programs, and only the object it returns is used.

You can add more configurations to this script. A list of available configurations can be found [here](https://github.com/shd101wyy/crossnote#notebook-configuration).

## Workspace

You can also configure the Markdown Preview Enhanced extension for each workspace. You can run `Markdown Preview Enhanced: Open Config Script (Workspace)` command to open it. The file is `.crossnote/config.js` in the folder of the workspace. Its values come after the ones of the global script.

The other files of the workspace are in the same `.crossnote` folder. Each of them is opened by a `Global` and a `Workspace` command:

| File         | What it does                                   | Page                                       |
| ------------ | ---------------------------------------------- | ------------------------------------------ |
| `style.less` | The style of the preview.                      | [Customize CSS](customize-css.md)          |
| `parser.js`  | Runs before and after the preview is rendered. | [Extend Markdown Parser](extend-parser.md) |
| `head.html`  | Is written into the `<head>` of the preview.   | This page                                  |

`head.html` takes `<style>`, `<link>` and `<meta>` tags. A `<script>` tag runs only when the setting `enablePreviewScripts` is on and the script is a file inside the workspace or beside the global `config.js`.

## What a `config.js` cannot set

A `config.js` of a workspace belongs to the repository, so it is not trusted with what runs on your computer. These keys are read from the [settings](settings.md) of VS Code only. A `config.js` that sets them — the global one too — is ignored:

```text
enableScriptExecution, chromePath, pandocPath, imageMagickPath, markdownYoBinaryPath,
pandocArguments, latexEngine, d2Path, plantumlJarPath, puppeteerArgs, mathjaxScriptSrc,
jsdelivrCdnHost
```

- Of `mathjaxConfig`, only the entries that choose how math is drawn are read. Where MathJax is loaded from comes from the setting `mathjaxScriptSrc`.
- The theme of the preview comes from the setting `previewTheme`.
- The setting `enableScriptExecution` is the only thing that lets a note run a program: a [code chunk](code-chunk.md), the `pandoc_args` of a note, the JavaScript files it imports. Turn it on only for files you trust.

[➔ Customize CSS](customize-css.md)
