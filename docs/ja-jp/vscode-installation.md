# VS Code へのインストール

このパッケージをインストールするにはいくつかの方法があります。

## VS Code からインストール（推奨）

**VS Code** を開き、`Extensions` で `markdown-preview-enhanced` を検索して、`Install` ボタンをクリックします。この拡張機能には VS Code `1.82` 以降が必要です。

VS Code for the Web にもこの拡張機能をインストールできます。単に [VS Code for the web](https://vscode.dev/) を開き、`Extensions` で `markdown-preview-enhanced` を検索し、`Install` ボタンをクリックしてください。

![screen shot 2017-07-14 at 12 23 32 am](https://user-images.githubusercontent.com/1908863/28199365-bb03a570-682a-11e7-8f65-d7d2b258d583.png)

## VS Code for the Web

[VS Code for the Web](https://vscode.dev/) では、プレビュー、ダイアグラム、数式、Wikilink、バックリンク、グラフビューは、デスクトップの VS Code と同じように動作します。Web 拡張機能はあなたのコンピューターでプログラムを実行できないため、次のものは使えません：

- すべての[エクスポート](ja-jp/html.md)、および `Open in Browser`
- `pandoc` パーサー、および [D2](ja-jp/diagrams.md?id=d2) ダイアグラム
- [Image Helper](ja-jp/image-helper.md)、[crossnote サーバーとスタンドアロン Wiki](ja-jp/serve-and-wiki.md)
- コマンド `Create TOC`、`Show Uploaded Images`、および設定ファイルを開くコマンド：`Customize CSS`、`Open Config Script`、`Extend Parser`、`Customize Preview Html Head`。ワークスペースの `.crossnote` フォルダーのファイルは、自分で作成すれば有効になります。

## GitHub からインストール

- [Releases](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/releases) から `markdown-preview-enhanced-*.vsix` をダウンロードします。
- **VS Code** を開き、`Extension: Install from VSIX` を実行して、ダウンロードした `*.vsix` ファイルを選択します。

## DevContainer のセットアップ

[DocuKit](https://github.com/logwolvy/docukit) を使うと、MPE と必要な依存関係を手動でインストールすることなく、すぐに使える環境が得られます。

[➔ 使い方](ja-jp/usages.md)
