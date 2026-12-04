# 設定

拡張機能は、[設定（Settings）](ja-jp/settings.md) と、`config.js`、`style.less`、`parser.js`、`head.html` の 4 つのファイルによって構成されます。どのファイルにもグローバル版とワークスペース版があります。ワークスペースのファイルはグローバルのファイルに追加され、その 2 つは設定に追加されます。

## グローバル

Markdown Preview Enhanced 拡張機能を設定するために使用できる `config.js` スクリプトがあります。これを開くには `Markdown Preview Enhanced: Open Config Script (Global)` コマンドを実行します。

- Windows の場合、`%USERPROFILE%\.crossnote\config.js` にあります。
- macOS と Linux の場合、変数 `XDG_CONFIG_HOME` が設定されていれば `$XDG_CONFIG_HOME/crossnote/config.js` に、そうでなければ `$HOME/.local/state/crossnote/config.js` にあります。

設定 `configPath` で、別のフォルダーを指定できます。

以下は `config.js` スクリプトの例です：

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

このスクリプトはオブジェクトとして評価される必要があるため、括弧の中に書きます。スクリプトはサンドボックス内で実行されます：ファイルを読むこともプログラムを実行することもできず、返したオブジェクトだけが使われます。

このスクリプトにさらに設定を追加できます。使用可能な設定のリストは[こちら](https://github.com/shd101wyy/crossnote#notebook-configuration)で確認できます。

## ワークスペース

ワークスペースごとに Markdown Preview Enhanced 拡張機能を設定することもできます。これを開くには `Markdown Preview Enhanced: Open Config Script (Workspace)` コマンドを実行します。ファイルは、ワークスペースのフォルダー内の `.crossnote/config.js` です。その値は、グローバルスクリプトの値の後に適用されます。

ワークスペースの他のファイルも同じ `.crossnote` フォルダーにあります。それぞれ `Global` コマンドと `Workspace` コマンドで開かれます：

| ファイル     | 役割                                                 | ページ                                           |
| ------------ | ---------------------------------------------------- | ------------------------------------------------ |
| `style.less` | プレビューのスタイル。                               | [CSS の編集](ja-jp/customize-css.md)             |
| `parser.js`  | プレビューがレンダリングされる前と後に実行されます。 | [Markdown Parser の拡張](ja-jp/extend-parser.md) |
| `head.html`  | プレビューの `<head>` に書き込まれます。             | このページ                                       |

`head.html` は `<style>`、`<link>`、`<meta>` タグを受け付けます。`<script>` タグは、設定 `enablePreviewScripts` が有効で、スクリプトがワークスペース内のファイル、またはグローバルの `config.js` の隣にあるファイルである場合にのみ実行されます。

## `config.js` に設定できないもの

ワークスペースの `config.js` はリポジトリに属するため、あなたのコンピューターで実行されることについては信頼されていません。これらのキーは VS Code の[設定（Settings）](ja-jp/settings.md)からだけ読み込まれます。それらを設定している `config.js`（グローバルのものも含む）は無視されます：

```text
enableScriptExecution, chromePath, pandocPath, imageMagickPath, markdownYoBinaryPath,
pandocArguments, latexEngine, d2Path, plantumlJarPath, puppeteerArgs, mathjaxScriptSrc,
jsdelivrCdnHost
```

- `mathjaxConfig` は、数式の描き方を選ぶエントリーだけが読み込まれます。MathJax の読み込み元は設定 `mathjaxScriptSrc` から決まります。
- プレビューのテーマは設定 `previewTheme` から決まります。
- 設定 `enableScriptExecution` は、ノートにプログラムを実行させる唯一の仕組みです：[コード チャンク](ja-jp/code-chunk.md)、ノートの `pandoc_args`、ノートが import する JavaScript ファイル。信頼できるファイルに対してのみ有効にしてください。

[➔ CSS の編集](ja-jp/customize-css.md)
