# 使い方

**Command Palette**（<kbd>ctrl-shift-p</kbd>、macOS では <kbd>cmd-shift-p</kbd>）を開いて `Markdown Preview Enhanced` と入力すると、拡張機能のコマンド一覧が表示されます。他の言語で実行されている VS Code では、コマンド名は翻訳された名前になり、`MPE:` で始まります。

> このページは VS Code 拡張機能についてのページです。Atom パッケージは[もうメンテナンスされていません](ja-jp/installation.md)。

> _Windows_ と _Linux_ では、<kbd>cmd</kbd> キーは <kbd>ctrl</kbd> です。

## コマンド

### プレビューを開く

- **Markdown Preview Enhanced: Open Preview**  
  <kbd>ctrl-shift-v</kbd>  
  現在のエディターグループ内にプレビューを開き、そこにフォーカスを移します。

- **Markdown Preview Enhanced: Open Preview to the Side**  
  <kbd>ctrl-k v</kbd>  
  エディターの隣にプレビューを開きます。フォーカスはエディターに保たれます。

- **Markdown Preview Enhanced: Open Locked Preview to the Side**  
  <kbd>ctrl-k shift-l</kbd>  
  同じ操作を行い、さらにプレビューをこのファイルにロックします。

- **Markdown Preview Enhanced: Toggle Preview Lock**  
  <kbd>ctrl-k ctrl-shift-l</kbd>  
  プレビューをロック、またはロック解除します。ロックされたプレビューは別のファイルに追従しません。タブのタイトルに `[Locked]` が含まれます。

- **Markdown Preview Enhanced: Open Preview in Side Panel**  
  プレビューをセカンダリーサイドバーに表示します。ファイルを切り替えてもそこに表示され続けます。パネルのタイトルバーには、プレビューをロックする、更新する、ソースファイルを開く、プレビューをエディタータブへ移動するボタンがあります。設定 `automaticallyShowPreviewInSidePanel` を有効にすると、そこで開いたすべての Markdown ファイルのプレビューが表示されます。

ファイルを開いたときにどのプレビューになるかは、設定 `previewMode` で決まります：

- **Single Preview**（既定）：すべてのエディターで 1 つのプレビュータブを共有します。アクティブなエディターのファイルを表示するため、別のファイルを開くと表示内容が変わります。ただしロックされている場合は変わりません。
- **Multiple Previews**：ファイルごとに専用のプレビュータブを持ちます。
- **Previews Only**：Markdown ファイルはテキストエディターの代わりにプレビューとして開かれます。プレビュー上で直接ファイルを編集できます。変更したいブロックにホバーして編集ボタンを選ぶか、プレビューを右クリックして `Edit Markdown` → `Open In-preview Editor` を選択してください。

設定を変更した後は、VS Code を再起動してください。

### ノートを操作する

- **Markdown Preview Enhanced: Open Graph View**  
  ワークスペースのノートをグラフとして表示します。[バックリンクとグラフビュー](ja-jp/backlinks-and-graph.md) を参照してください。

- **Markdown Preview Enhanced: Copy Block Reference**  
  カーソルのある段落に `^block-id` がまだなければ追加し、その段落へのリンクをコピーします。[ブロック参照](ja-jp/markdown-basics.md?id=ブロック参照（block-id）) を参照してください。このコマンドは `enableWikiLinkSyntax` が有効なときにだけ一覧に表示されます。

- **Markdown Preview Enhanced: Copy Current Source Path**  
  **Markdown Preview Enhanced: Copy Current Source Relative Path**  
  プレビューに表示されているファイルのパスをコピーします。

- **Markdown Preview Enhanced: Open Current Source in Editor**  
  **Markdown Preview Enhanced: Open Current Source in Editor and Close Preview**  
  プレビューに表示されているファイルをテキストエディターで開きます。

- **Markdown Preview Enhanced: Sync Preview**  
  <kbd>ctrl-shift-s</kbd>  
  エディター内のカーソルの行に合わせてプレビューをスクロールします。

### エディターへの挿入

- **Markdown Preview Enhanced: Create TOC**  
  保存時に更新される目次を挿入します。[ドキュメントはこちら](ja-jp/toc.md)。

- **Markdown Preview Enhanced: Insert New Slide**  
  `<!-- slide -->` を挿入し、[プレゼンテーションモード](ja-jp/presentation.md) を開始します。

- **Markdown Preview Enhanced: Insert Table**  
  Markdown の表を挿入します。

- **Markdown Preview Enhanced: Insert Page Break**  
  `<!-- pagebreak -->` を挿入します。

### カスタマイズ

これらのコマンドはそれぞれファイルを開きます。どのファイルにもグローバル版とワークスペース版があります。[設定](ja-jp/config.md) を参照してください。

- **Markdown Preview Enhanced: Customize CSS (Global)**、**(Workspace)**  
  プレビューのスタイルです。簡単な[チュートリアル](ja-jp/customize-css.md) があります。

- **Markdown Preview Enhanced: Open Config Script (Global)**、**(Workspace)**  
  `config.js` スクリプトです。

- **Markdown Preview Enhanced: Extend Parser (Global)**、**(Workspace)**  
  `parser.js` スクリプトです。[ドキュメントはこちら](ja-jp/extend-parser.md)。

- **Markdown Preview Enhanced: Customize Preview Html Head (Global)**、**(Workspace)**  
  `head.html` ファイルです。

### 画像

- **Markdown Preview Enhanced: Image Helper**  
  画像へのリンクの挿入、画像ファイルのワークスペースへのコピー、アップロードができます。[ドキュメントはこちら](ja-jp/image-helper.md)。
  ![screen shot 2017-06-06 at 3 42 31 pm](https://user-images.githubusercontent.com/1908863/26850896-c43be8e2-4ace-11e7-802d-6a7b51bf3130.png)

- **Markdown Preview Enhanced: Show Uploaded Images**  
  [グローバル設定フォルダー](ja-jp/config.md) の `image_history.md` ファイルを開きます。

### コードの実行

- **Markdown Preview Enhanced: Run Code Chunk**  
  <kbd>shift-enter</kbd>  
  カーソルがある [コード チャンク](ja-jp/code-chunk.md) を実行します。

- **Markdown Preview Enhanced: Run All Code Chunks**  
  <kbd>ctrl-shift-enter</kbd>  
  すべての [コード チャンク](ja-jp/code-chunk.md) を実行します。

コード チャンクは、設定 `enableScriptExecution` が有効な場合にのみ実行されます。

### 設定の切り替え

- **Markdown Preview Enhanced: Toggle Scroll Sync**  
  自動スクロール同期のオン/オフを切り替えます。

- **Markdown Preview Enhanced: Toggle Live Update**  
  ライブ更新のオン/オフを切り替えます。無効の間は、ファイルが保存されたときにのみプレビューがレンダリングされます。

- **Markdown Preview Enhanced: Toggle Break On Single New Line**  
  単一の改行での改行のオン/オフを切り替えます。

### 翻訳

- **Markdown Preview Enhanced: Set AI Translation API Key**
- **Markdown Preview Enhanced: Translate Current Preview**
- **Markdown Preview Enhanced: Show Original Translation**  
  選択した AI プロバイダーを使って、プレビューを中国語に翻訳します。[ドキュメントはこちら](ja-jp/ai-translation.md)。

### Wiki の提供とエクスポート

- **Markdown Preview Enhanced: Start Crossnote Server**、**Stop Crossnote Server**  
  ワークスペースのノートをブラウザーで閲覧できます。

- **Markdown Preview Enhanced: Build standalone Wiki (HTML)**  
  ワークスペースのノートを 1 つの HTML ファイルにまとめます。[ドキュメントはこちら](ja-jp/serve-and-wiki.md)。

## プレビューの操作

プレビューを**右クリック**すると、コンテキストメニューが開きます：

![context menu](https://user-images.githubusercontent.com/1908863/28199502-b9ba39c6-682b-11e7-8bb9-89661100389e.png)

- `Copy`（テキスト選択時）、`Open Graph View`、`Open in Browser`、`Translate` / `Show Original`。
- `Export`：`HTML`、`Chrome (Puppeteer)`、`PDF (Prince)`、`eBook`、`Pandoc`、`Save as Markdown`、`Wiki`。[ドキュメントのエクスポート](ja-jp/html.md) を参照してください。
- `Edit Markdown`：ファイルをエディターで開きます。プレビュー内のエディターで開くこともできます。
- `Zen Mode`：ブロックのボタン、プレビュー内のエディター、読了時間を非表示にします。
- `Image Helper`、`Sync Source`、`Zoom`。
- `Preview Theme`、`Code Block Theme`、`Reveal.js Theme`：同じ名前の設定をユーザー設定で変更します。

プレビューのまわりには、次のものがあります：

- プレビューにマウスを重ねると表示される右上のボタンは、先頭へのスクロール、プレビューの更新（キャッシュがクリアされ、ファイルが再レンダリングされます）、目次の切り替えを行います。
- 下部のバーには読了時間が表示され、グラフビュー、[バックリンク](ja-jp/backlinks-and-graph.md)、ズーム、メニューのボタンがあります。
- <kbd>esc</kbd> はプレビューの横にある目次の表示を切り替えます。プレゼンテーションでは概要（オーバービュー）の表示を切り替えます。
- プレビューにフォーカスがあるときに <kbd>ctrl-shift-s</kbd> を押すと、読んでいるテキストの位置にエディターがスクロールします。メニューの `Sync Source` 項目です。
- <kbd>ctrl</kbd>（または <kbd>cmd</kbd>）を押しながらマウスホイールを回すと、プレビューをズームできます。ズームは 20% から 500% で、メニューと下部のバーにもそのボタンがあります。設定 `mouseWheelZoom` でホイールによるズームを無効にできます。
- 画像をクリックすると、ウィンドウ全体に表示されます。<kbd>esc</kbd> または背景のクリックで閉じます。
- ブロックにホバーすると、その Markdown のコピー、プレビュー内での編集、画像としてのクリップボードへのコピーができます。

スクロール同期は既定で有効です。プレビューはエディター内のカーソルに追従し、プレビューをスクロールするとエディターもスクロールします。何を同期するかは、設定 `scrollSync`、`clickPreviewToRevealSource`、`highlightEditorSelectionInPreview` で決まります。

## キーボードショートカット

| キーバインド                           | 機能                                                           |
| -------------------------------------- | -------------------------------------------------------------- |
| <kbd>ctrl-shift-v</kbd>                | プレビューを開く                                               |
| <kbd>ctrl-k v</kbd>                    | サイドにプレビューを開く                                       |
| <kbd>ctrl-k shift-l</kbd>              | サイドにロックされたプレビューを開く                           |
| <kbd>ctrl-k ctrl-shift-l</kbd>         | プレビューのロックを切り替える                                 |
| <kbd>ctrl-shift-s</kbd>                | プレビューと同期（エディター内）/ ソースと同期（プレビュー内） |
| <kbd>shift-enter</kbd>                 | コード チャンクを実行                                          |
| <kbd>ctrl-shift-enter</kbd>            | すべてのコード チャンクを実行                                  |
| <kbd>esc</kbd>（プレビュー内）         | 目次の表示を切り替える                                         |
| <kbd>ctrl</kbd>/<kbd>cmd</kbd> + wheel | プレビューをズームする                                         |

## パッケージ設定

### VS Code

`Preferences: Open Settings` を実行し、`@ext:shd101wyy.markdown-preview-enhanced` を検索すると、拡張機能のすべての設定が表示されます。`settings.json` では、設定は `markdown-preview-enhanced.` で始まります。

![package settings](https://user-images.githubusercontent.com/1908863/28199551-2719acb8-682c-11e7-8163-e064ad8fe41c.png)

すべての設定については、[設定（Settings）](ja-jp/settings.md) で説明しています。

### Atom

パッケージ設定を開くには、<kbd>cmd-shift-p</kbd> を押し、`Settings View: Open` を選択して、`Packages` をクリックします。

`Installed Packages` の下で `markdown-preview-enhanced` を検索します。  
![screen shot 2017-06-06 at 3 57 22 pm](https://user-images.githubusercontent.com/1908863/26851561-d6b1ca30-4ad0-11e7-96fd-6e436b5de45b.png)

`Settings` ボタンをクリックします：

![screen shot 2017-07-14 at 12 35 13 am](https://user-images.githubusercontent.com/1908863/28199574-50595dbc-682c-11e7-9d94-264e46387da8.png)

[➔ Markdown の基本](ja-jp/markdown-basics.md)
