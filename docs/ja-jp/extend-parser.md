# Markdown Parser の拡張

`Markdown Preview Enhanced: Extend Parser (Global)` または `Markdown Preview Enhanced: Extend Parser (Workspace)` コマンドを実行してから、`parser.js` ファイルを編集してください。この 2 つのファイルについては[設定](ja-jp/config.md) で説明しています。

> `onDidParseMarkdown` が返すものは、プレビューの他のすべてと同じようにサニタイズされます。スクリプトとイベントハンドラーは取り除かれます。

```javascript
({
  /**
   * Markdown を解析する前に Markdown コードを変更するフック。
   *
   * @param {String} markdown 元の Markdown コード。
   * @returns {String} 変更後の Markdown コード。
   */
  onWillParseMarkdown: async function(markdown) {
    return markdown;
  },

  /**
   * パーサーの HTML 出力を変更するフック。
   *
   * @param {String} html パーサーが返した HTML コード。
   * @returns {String} 変更後の HTML コード。
   */
  onDidParseMarkdown: async function(html) {
    return html;
  },
});
```

たとえば、すべての見出しの前に `😀` を付ける場合は、次のように `onWillParseMarkdown` を編集します。

```javascript
  onWillParseMarkdown: async function(markdown) {
      return markdown.replace(/#+\s+/gm, ($0) => $0 + "😀 ");
  },
```

![screen shot 2017-07-14 at 1 04 19 am](https://user-images.githubusercontent.com/1908863/28200243-78e1a10a-6830-11e7-836b-2defc528ee07.png)

たとえば、mermaid ダイアグラムに `<div class="mermaid"></div>` を使用したい場合。

```javascript
  onWillParseMarkdown: async function(markdown) {
    return markdown.replace(
      /\<div\s*class\=\"mermaid\"\>([\w\W]+?)\<\/div\>/g,
      (whole, content) => `
\`\`\`mermaid
${content}
\`\`\`
      `,
    );
  },
```

![screen shot 2017-07-22 at 6 25 01 pm](https://user-images.githubusercontent.com/1908863/28495177-1a307b18-6f0b-11e7-9bfc-23213d7b2e35.png)

[➔ Image Helper](ja-jp/image-helper.md)
