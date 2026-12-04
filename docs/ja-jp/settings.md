# 設定（Settings）

拡張機能のすべての設定は VS Code の設定です。`Preferences: Open Settings` を実行して `@ext:shd101wyy.markdown-preview-enhanced` を検索するか、`settings.json` を編集してください。すべての設定は `markdown-preview-enhanced.` で始まります。以下の表ではこの接頭辞を省いています。

プレビューのテーマ、コードブロックのテーマ、プレゼンテーションのテーマは、[プレビューのコンテキストメニュー](ja-jp/usages.md?id=プレビューの操作) からも変更できます。

## プレビュー

| 設定                                            | デフォルト                                                            | 説明                                                                                                                                                                                                                                       |
| ----------------------------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `previewMode`                                   | `Single Preview`                                                      | `Single Preview`：すべてのエディターで 1 つのプレビューを共有します。`Multiple Previews`：ファイルごとに 1 つのプレビューを持ちます。`Previews Only`：Markdown ファイルをプレビューとして開きます。変更後は VS Code を再起動してください。 |
| `showPreviewTabTitlePrefix`                     | `true`                                                                | プレビュータブのタイトルに `Preview` という接頭辞を表示します。                                                                                                                                                                            |
| `automaticallyShowPreviewOfMarkdownBeingEdited` | `false`                                                               | ファイルがアクティブになったとき、プレビューのない Markdown ファイルにはサイドにプレビューを開き、プレビューのあるファイルにはそのプレビューを表示します。                                                                                 |
| `automaticallyShowPreviewInSidePanel`           | `false`                                                               | 開いたすべての Markdown ファイルのプレビューをサイドパネルに表示します。                                                                                                                                                                   |
| `disableAutoPreviewForUriSchemes`               | `["vscode-notebook-cell"]`                                            | これらの URI スキームのいずれかを持つドキュメントは、自動プレビューの対象になりません。                                                                                                                                                    |
| `disableAutoPreviewForFilePatterns`             | `[]`                                                                  | 自動プレビューの対象にならないファイル名（`*` をワイルドカードとして使用できます）。                                                                                                                                                       |
| `scrollSync`                                    | `true`                                                                | エディターに合わせてプレビューをスクロールし、プレビューに合わせてエディターをスクロールします。                                                                                                                                           |
| `clickPreviewToRevealSource`                    | `false`                                                               | プレビュー内のクリックで、そのテキストの位置にエディターがスクロールし、カーソルがそこへ移動します。プレビュー内でテキストを選択すると、エディターでも選択されます。変更後はプレビューを開き直してください。                               |
| `highlightEditorSelectionInPreview`             | `true`                                                                | エディターで選択されているテキストをプレビュー内でハイライト表示します。                                                                                                                                                                   |
| `liveUpdate`                                    | `true`                                                                | 入力中もプレビューをレンダリングします。無効の場合、プレビューはファイルが保存されたときにレンダリングされます。                                                                                                                           |
| `liveUpdateDebounceMs`                          | `300`                                                                 | 変更後、プレビューがレンダリングされるまでの待ち時間（ミリ秒）。`0` では即時にレンダリングします。                                                                                                                                         |
| `previewTheme`                                  | `github-light.css`                                                    | プレビューのテーマ。たとえば `github-light.css`、`one-dark.css`、`gothic.css` など。                                                                                                                                                       |
| `previewColorScheme`                            | `selectedPreviewTheme`                                                | `selectedPreviewTheme`：常に `previewTheme` を使用します。`systemColorScheme`：システムに合わせてプレビューのライトテーマとダークテーマを切り替えます。`editorColorScheme`：VS Code のカラーテーマに合わせて同様に切り替えます。           |
| `codeBlockTheme`                                | `auto.css`                                                            | コードブロックのテーマ。`auto.css` はプレビューのテーマに合うものを選択します。                                                                                                                                                            |
| `enablePreviewZenMode`                          | `true`                                                                | プレビューの内容以外を非表示にします：ブロックのボタン、プレビュー内のエディター、読了時間。                                                                                                                                               |
| `enablePreviewContextMenu`                      | `true`                                                                | プレビューに拡張機能独自の右クリックメニューを表示します。無効の場合はブラウザーのメニューが表示されます。                                                                                                                                 |
| `enablePreviewContextMenuAnimation`             | `true`                                                                | 右クリックメニューをフェードイン/フェードアウトで表示します。無効の場合、メニューは即時に開閉します。                                                                                                                                      |
| `useVSCodeThemeForContextMenu`                  | `false`                                                               | 右クリックメニューを VS Code テーマの色とフォントで描画します。                                                                                                                                                                            |
| `enableImageLightbox`                           | `true`                                                                | 画像をクリックすると、プレビュー全体に表示します。                                                                                                                                                                                         |
| `mouseWheelZoom`                                | `true`                                                                | `Ctrl`（macOS では `Cmd`）を押しながらマウスホイールでプレビューをズームします。                                                                                                                                                           |
| `alwaysShowBacklinksInPreview`                  | `false`                                                               | すべてのプレビューの下に[バックリンク](ja-jp/backlinks-and-graph.md)を表示します。                                                                                                                                                         |
| `markdownFileExtensions`                        | `.md`, `.markdown`, `.mdown`, `.mkdn`, `.mkd`, `.rmd`, `.qmd`, `.mdx` | Markdown とみなされるファイル拡張子。                                                                                                                                                                                                      |
| `maxNoteFileSize`                               | `5242880`                                                             | Wikilink、バックリンク、タグのインデックス対象となるファイルの最大サイズ（バイト）。`0` は無制限です。                                                                                                                                     |
| `hideDefaultVSCodeMarkdownPreviewButtons`       | `true`                                                                | VS Code に付属の Markdown プレビューのボタンを非表示にします。変更後は VS Code を再起動してください。                                                                                                                                      |

## Markdown

| 設定                         | デフォルト                                             | 説明                                                                                                                                                                                                                  |
| ---------------------------- | ------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `markdownParser`             | `markdown-it`                                          | `markdown-it`：組み込みのパーサー。`pandoc`：[pandoc](ja-jp/pandoc.md?id=pandoc-パーサー) でレンダリングします。インストールが必要で、VS Code for the Web では使用できません。`markdown-yo`：実験的な高速レンダラー。 |
| `breakOnSingleNewLine`       | `true`                                                 | GitHub のように、改行 1 つで行を折り返します。無効の場合、改行 1 つでは行は折り返されません。                                                                                                                         |
| `enableLinkify`              | `true`                                                 | テキスト中に書かれたアドレスをリンクにします。                                                                                                                                                                        |
| `enableTypographer`          | `false`                                                | `"` と `--` を組版用の引用符とダッシュに変換します。                                                                                                                                                                  |
| `enableEmojiSyntax`          | `true`                                                 | `:smile:` や `:fa-car:` のような Font Awesome アイコン。`pandoc` パーサーでは使用できません。                                                                                                                         |
| `enableExtendedTableSyntax`  | `false`                                                | 表のセルを結合します。[拡張構文](ja-jp/markdown-basics.md?id=拡張構文) を参照してください。                                                                                                                           |
| `enableCriticMarkupSyntax`   | `false`                                                | [CriticMarkup](https://criticmarkup.com/users-guide.php)。`pandoc` パーサーでは使用できません。                                                                                                                       |
| `frontMatterRenderingOption` | `none`                                                 | フロントマターをプレビューに表示します：`none`、`table`、`vertical table`、`code block`。                                                                                                                             |
| `enableHTML5Embed`           | `false`                                                | 音声ファイルや動画ファイルへのリンクをプレーヤーに変換します。                                                                                                                                                        |
| `HTML5EmbedUseImageSyntax`   | `true`                                                 | `![](...)` についてもプレーヤーを書き出します。                                                                                                                                                                       |
| `HTML5EmbedUseLinkSyntax`    | `false`                                                | 通常のリンク `[...](...)` についてもプレーヤーを書き出します。                                                                                                                                                        |
| `HTML5EmbedIsAllowedHttp`    | `false`                                                | `http://` アドレスのファイルも埋め込みます。                                                                                                                                                                          |
| `HTML5EmbedAudioAttributes`  | `controls preload="metadata" width="320"`              | `<audio>` タグの属性。                                                                                                                                                                                                |
| `HTML5EmbedVideoAttributes`  | `controls preload="metadata" width="320" height="240"` | `<video>` タグの属性。                                                                                                                                                                                                |

## Wikilink とタグ

| 設定                               | デフォルト | 説明                                                                                                                                                                                                 |
| ---------------------------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableWikiLinkSyntax`             | `true`     | `[[Note]]` 形式のリンク。無効の場合、`[[...]]` は書かれたとおりに表示されます。`![[Note]]` による埋め込みは引き続き機能します。[Wikilink](ja-jp/markdown-basics.md?id=wikilink) を参照してください。 |
| `useGitHubStylePipedLink`          | `false`    | 既定では `[[Note\|Text]]`。有効にすると GitHub の順序 `[[Text\|Note]]` になります。                                                                                                                  |
| `wikiLinkResolution`               | `relative` | `relative`：現在のノートの近くからノートを探します。`shortest`：ワークスペース内を最短パスで探します。`absolute`：ワークスペースのルートから探します。                                               |
| `wikiLinkTargetFileExtension`      | `.md`      | Wikilink が拡張子を指定しないときに付けられる拡張子。                                                                                                                                                |
| `wikiLinkTargetFileNameChangeCase` | `none`     | Wikilink が指すファイル名のケース（大文字/小文字の書式）を変換します。たとえば `kebabCase` のような形式へ。                                                                                          |
| `enableTagSyntax`                  | `true`     | テキスト中の `#tag`。[タグ](ja-jp/markdown-basics.md?id=タグ（tags）) を参照してください。                                                                                                           |

## 数式

| 設定                         | デフォルト                                                | 説明                                                                                          |
| ---------------------------- | --------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `mathRenderingOption`        | `KaTeX`                                                   | `KaTeX`、`MathJax`、または数式を無効にする `None`。[数式](ja-jp/math.md) を参照してください。 |
| `mathInlineDelimiters`       | `$...$` と `\(...\)`                                      | テキストの行内にある数式の区切り文字。                                                        |
| `mathBlockDelimiters`        | `$$...$$` と `\[...\]`                                    | 独立した行に書かれる数式の区切り文字。                                                        |
| `mathjaxScriptSrc`           | `https://cdn.jsdelivr.net/npm/mathjax@4/tex-mml-chtml.js` | MathJax の読み込み元。空にするとこのデフォルトが使われます。                                  |
| `mathRenderingOnlineService` | `https://latex.codecogs.com/gif.latex`                    | [Markdown エクスポート](ja-jp/markdown.md) のために数式を画像に変換するサービス。             |

`mathjaxV3ScriptSrc` は `mathjaxScriptSrc` の旧名です。

## ダイアグラム

| 設定                        | デフォルト                            | 説明                                                                                                                    |
| --------------------------- | ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `mermaidTheme`              | `default`                             | Mermaid ダイアグラムのテーマ：`default`、`dark`、`forest`、`neutral`、`null`。                                          |
| `plantumlServer`            | _empty_                               | `plantuml.jar` の代わりに、たとえば `https://kroki.io/plantuml/svg/` のようなサーバーで PlantUML をレンダリングします。 |
| `plantumlJarPath`           | _empty_                               | `plantuml.jar` のパス。Java のインストールが必要です。                                                                  |
| `krokiServer`               | `https://kroki.io`                    | [Kroki](https://kroki.io/) のサーバー。                                                                                 |
| `d2Path`                    | `d2`                                  | D2 のプログラム。VS Code for the Web では使用できません。                                                               |
| `d2Layout`                  | `dagre`                               | D2 のレイアウトエンジン：`dagre`、`elk`、`tala`。                                                                       |
| `d2Theme`                   | `0`                                   | D2 のテーマ（番号で指定します）。                                                                                       |
| `d2Sketch`                  | `false`                               | D2 ダイアグラムを手描きスタイルで描画します。                                                                           |
| `webSequenceDiagramsServer` | `https://www.websequencediagrams.com` | WebSequenceDiagrams のサーバー。                                                                                        |
| `webSequenceDiagramsApiKey` | _empty_                               | WebSequenceDiagrams の API キー。幅の広いダイアグラムに必要です。                                                       |

[ダイアグラム](ja-jp/diagrams.md) を参照してください。

## プレゼンテーション

| 設定            | デフォルト  | 説明                                                                                            |
| --------------- | ----------- | ----------------------------------------------------------------------------------------------- |
| `revealjsTheme` | `white.css` | プレゼンテーションのテーマ。たとえば `white.css`、`black.css`、`dracula.css`、`none.css` など。 |

[プレゼンテーション](ja-jp/presentation.md) を参照してください。

## 画像

| 設定              | デフォルト | 説明                                                                                                       |
| ----------------- | ---------- | ---------------------------------------------------------------------------------------------------------- |
| `imageFolderPath` | `/assets`  | Image Helper が画像をコピーする先。先頭の `/` はワークスペースのルート、それ以外はノートのフォルダーです。 |
| `imageUploader`   | `imgur`    | Image Helper がアップロードするサービス：`imgur`、`sm.ms`、`qiniu`。                                       |
| `qiniuAccessKey`  | _empty_    | Qiniu のアクセスキー。                                                                                     |
| `qiniuSecretKey`  | _empty_    | Qiniu のシークレットキー。                                                                                 |
| `qiniuBucket`     | _empty_    | Qiniu のバケット。                                                                                         |
| `qiniuDomain`     | `http://`  | Qiniu のドメイン。                                                                                         |

[Image Helper](ja-jp/image-helper.md) を参照してください。

## エクスポート

| 設定                      | デフォルト                                   | 説明                                                                                                                                                                                                                                                                                                                      |
| ------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `printBackground`         | `false`                                      | PDF の背景色と画像を印刷します。無効の場合、PDF は `github-light` テーマで印刷されます。ファイルごとにはフロントマターの `print_background` で指定できます。                                                                                                                                                              |
| `exportColorScheme`       | `theme`                                      | HTML とブラウザーのエクスポート：`theme` は選択したテーマをそのまま使います。`auto` はライトとダークの両方のバリエーションを埋め込み、読み手のシステムのカラースキームに従います。Chrome や Prince が印刷する PDF には影響しません。ファイルごとにはフロントマターの `html: {export_color_scheme: auto}` で指定できます。 |
| `chromePath`              | _empty_                                      | [Chrome (Puppeteer) エクスポート](ja-jp/puppeteer.md) で使う Chrome プログラム。空の間は自動的に検出されます。                                                                                                                                                                                                            |
| `puppeteerArgs`           | `[]`                                         | Chrome の起動時に渡される引数。                                                                                                                                                                                                                                                                                           |
| `puppeteerWaitForTimeout` | `0`                                          | Chrome がファイルをエクスポートする前に待つ時間（ミリ秒）。                                                                                                                                                                                                                                                               |
| `pandocPath`              | `pandoc`                                     | pandoc のプログラム。                                                                                                                                                                                                                                                                                                     |
| `pandocMarkdownFlavor`    | `markdown-raw_tex+tex_math_single_backslash` | pandoc が読み込む Markdown フレーバー。                                                                                                                                                                                                                                                                                   |
| `pandocArguments`         | `[]`                                         | パーサーとして使用するときの pandoc への引数。引数名は長い形式で指定してください。                                                                                                                                                                                                                                        |
| `latexEngine`             | `pdflatex`                                   | pandoc PDF エクスポートと LaTeX コード チャンクで使う LaTeX エンジン。                                                                                                                                                                                                                                                    |
| `imageMagickPath`         | _empty_                                      | ImageMagick のプログラム（`magick` または `convert`）。pandoc エクスポートと Markdown エクスポートで SVG を PNG に変換するのに使われます。空の間は組み込みのコンバーターが使われます。                                                                                                                                    |

## スクリプトとセキュリティ

| 設定                    | デフォルト                                           | 説明                                                                                                                                                                                                                                                                                                                       |
| ----------------------- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableScriptExecution` | `false`                                              | ノートがプログラムを実行できるようにします：[コード チャンク](ja-jp/code-chunk.md)、ノートの `pandoc_args`、ノートが import する JavaScript ファイル。信頼できるファイルに対してのみ有効にしてください。                                                                                                                   |
| `enablePreviewScripts`  | `false`                                              | `head.html` の `<script>` タグと、ノートが import する `.js` ファイルを実行します。読み込まれるのはワークスペース内、またはグローバルの `config.js` の隣にあるファイルだけで、インラインスクリプトやリモートのアドレスは決して実行されません。ユーザー設定でのみ設定でき、信頼されていないワークスペースでは無視されます。 |
| `protocolsWhiteList`    | `http://, https://, atom://, file://, mailto:, tel:` | リンクが持てるプロトコル。                                                                                                                                                                                                                                                                                                 |
| `jsdelivrCdnHost`       | `cdn.jsdelivr.net`                                   | MathJax などのライブラリの読み込み元 CDN。たとえば `fastly.jsdelivr.net` など。                                                                                                                                                                                                                                            |

この表の設定のうち、プログラムの名前や実行内容を決めるものは `config.js` には設定できません：[設定](ja-jp/config.md) を参照してください。

## AI 翻訳

| 設定                      | デフォルト | 説明                                                                  |
| ------------------------- | ---------- | --------------------------------------------------------------------- |
| `aiTranslationProvider`   | _empty_    | 翻訳のプロバイダー。たとえば `openai`、`anthropic`、`deepseek` など。 |
| `aiTranslationModel`      | _empty_    | そのプロバイダーのモデル。たとえば `gpt-4o-mini` など。               |
| `aiTranslationAutoUpdate` | `false`    | 入力を止めてから 3 秒後に、変更されたブロックを翻訳します。           |

[AI 翻訳](ja-jp/ai-translation.md) を参照してください。

## ツール

| 設定                   | デフォルト | 説明                                                                                                                                                                                                                 |
| ---------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `crossnoteServePort`   | `3000`     | [crossnote サーバー](ja-jp/serve-and-wiki.md) のポート。デフォルトのポートが使用中の場合は、次に空いているポートが使われます。                                                                                       |
| `configPath`           | _empty_    | グローバル設定ファイルのフォルダー。デフォルトでは、Windows では `%USERPROFILE%\.crossnote`、その他では `$XDG_CONFIG_HOME/crossnote` または `~/.local/state/crossnote` です。変更後は VS Code を再起動してください。 |
| `markdownYoBinaryPath` | _empty_    | `markdown-yo` パーサーのネイティブバイナリ。拡張機能に付属する WebAssembly モジュールの代わりに使用されます。                                                                                                        |

[➔ 開発者の方へ](ja-jp/developer.md)
