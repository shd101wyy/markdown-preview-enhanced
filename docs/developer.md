# Developer

Feel free to post pull requests, report issues, or request new features!

## Develop this package for VS Code

- The extension is [vscode-markdown-preview-enhanced](https://github.com/shd101wyy/vscode-markdown-preview-enhanced). Clone it, run `pnpm install`, open the folder in **vscode**, and start debugging.
- The rendering of the Markdown — the preview itself, the diagrams, the math, the exports — is done by its engine [crossnote](https://github.com/shd101wyy/crossnote). A change of what the preview shows is a change there; the extension loads it as a dependency.

Both repositories describe how to build and test them in their `AGENTS.md`.

## The documentation

These pages are in [markdown-preview-enhanced](https://github.com/shd101wyy/markdown-preview-enhanced) and are shown by [docsify](https://docsify.js.org/). The English page is `docs/<name>.md`; a translation is `docs/<language>/<name>.md`. A page that has no translation yet opens in English.

[➔ Extra](extra.md)
