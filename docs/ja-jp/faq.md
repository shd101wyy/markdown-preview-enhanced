# FAQ

1. **この拡張機能が見つかりませんか？**  
   完全な名前 `markdown-preview-enhanced` で検索してください。

2. **html ファイルをエクスポートして自分のリモートサーバーにデプロイしたいのですが、数式の組版（MathJax または KaTeX）が機能しません。どうすればよいですか？**  
   `HTML (offline)` でエクスポートしてください。スクリプトとスタイルがファイルの中に入ります。それでも MathJax は CDN から読み込まれるため、読み手はオンラインである必要があります。KaTeX なら、数式に必要なものはすべてファイルの中にあります。

3. **プレゼンテーションの html ファイルをエクスポートして、GitHub Pages に置いたりリモートにデプロイしたりしたいのですが？**  
   前の質問を確認してください。

4. **ダークスタイルのプレビューにするにはどうすればよいですか？**  
   プレビューを右クリックして `Preview Theme` からダークのテーマを選ぶか、設定 `previewTheme` を変更してください。  
   設定 `previewColorScheme` を使うと、VS Code またはシステムのカラーテーマに合わせて、プレビューのライトテーマとダークテーマを切り替えられます。  
   また、`Markdown Preview Enhanced: Customize CSS (Global)` コマンドを実行して、`style.less` ファイルを変更することもできます。[CSS の編集](ja-jp/customize-css.md) を参照してください。

5. **プレビューが非常に重いのですが？**  
   Markdown ファイルが大きすぎるときや、数式やグラフを大量に書いているときに発生することがあります。  
   `Live Update` 機能を無効にすることをお勧めします。  
   `Markdown Preview Enhanced: Toggle Live Update` を実行すると無効にできます。または、設定 `liveUpdateDebounceMs` の値を大きくしてください。

6. **キーボードショートカットが機能しないのですが?**  
   `Preferences: Open Keyboard Shortcuts` を実行してコマンドを検索し、別のコマンドが同じキーを使っていないか確認してください。原因が見つからない場合は、GitHub に issue を投稿してください。

7. **コード チャンクが実行されないのですが？**  
   コード チャンクは、設定 `enableScriptExecution` が有効な場合にのみ実行されます。[コード チャンク](ja-jp/code-chunk.md) を参照してください。

8. **PlantUML ダイアグラムが描画されないのですが？**  
   拡張機能には `plantuml.jar` は付属しません。`plantumlJarPath` または `plantumlServer` を設定してください。[ダイアグラム](ja-jp/diagrams.md) を参照してください。

9. **VS Code for the Web で使えるエクスポートがないのですが？**  
   Web 拡張機能はプログラムを実行できないため、エクスポートはありません。[VS Code へのインストール](ja-jp/vscode-installation.md) を参照してください。
