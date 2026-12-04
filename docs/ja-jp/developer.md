# 開発者の方へ

pull request の投稿、issue の報告、新機能のリクエストをぜひお願いします！

## VS Code 向けパッケージの開発

- 拡張機能は [vscode-markdown-preview-enhanced](https://github.com/shd101wyy/vscode-markdown-preview-enhanced) です。クローンし、`pnpm install` を実行し、そのフォルダーを **VS Code** で開くと、デバッグを始められます。
- Markdown のレンダリング（プレビューそのもの、ダイアグラム、数式、エクスポート）は、そのエンジンである [crossnote](https://github.com/shd101wyy/crossnote) が行います。プレビューの表示内容の変更は crossnote での変更であり、拡張機能はそれを依存関係として読み込みます。

どちらのリポジトリも、`AGENTS.md` にビルドとテストの方法が説明されています。

## ドキュメント

これらのページは [markdown-preview-enhanced](https://github.com/shd101wyy/markdown-preview-enhanced) にあり、[docsify](https://docsify.js.org/) によって表示されます。英語のページは `docs/<name>.md` で、翻訳は `docs/<language>/<name>.md` です。まだ翻訳がないページは英語で開きます。

[➔ Extra](ja-jp/extra.md)
