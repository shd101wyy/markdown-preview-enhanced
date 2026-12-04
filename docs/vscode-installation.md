# Installation on VS Code

There are several ways of installing this package.

## Install from VS Code (Recommended)

Open **vscode** editor, then search `markdown-preview-enhanced` in `Extensions`, then click `Install` button. The extension needs VS Code `1.82` or later.

You can also install this extension on VS Code for the Web. Just open [VS Code for the web](https://vscode.dev/), then search `markdown-preview-enhanced` in `Extensions`, then click the `Install` button.

![screen shot 2017-07-14 at 12 23 32 am](https://user-images.githubusercontent.com/1908863/28199365-bb03a570-682a-11e7-8f65-d7d2b258d583.png)

## VS Code for the Web

In [VS Code for the Web](https://vscode.dev/) the preview, the diagrams, the math, the wikilinks, the backlinks and the graph view work as in VS Code on the desktop. A web extension cannot run programs on your computer, so some things are missing there:

- every [export](html.md), and `Open in Browser`;
- the `pandoc` parser, and [D2](diagrams.md?id=d2) diagrams;
- the [Image Helper](image-helper.md), the [crossnote server and the standalone wiki](serve-and-wiki.md);
- the commands `Create TOC`, `Show Uploaded Images`, and the ones that open a configuration file: `Customize CSS`, `Open Config Script`, `Extend Parser`, `Customize Preview Html Head`. The files of the `.crossnote` folder of the workspace take effect when you create them yourself.

## Install from GitHub

- Download `markdown-preview-enhanced-*.vsix` file from [Releases](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/releases).
- Open **vscode**, run `Extension: Install from VSIX`, then choose the `*.vsix` file you just downloaded.

## DevContainer Setup

[DocuKit](https://github.com/logwolvy/docukit) allows for seamless/out-of-box experience without manual installation of MPE and required dependencies.

[➔ Usages](usages.md)
