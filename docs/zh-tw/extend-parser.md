# 擴展 Markdown Parser

執行 `Markdown Preview Enhanced: Extend Parser (Global)` 或 `Markdown Preview Enhanced: Extend Parser (Workspace)` 命令，然後編輯 `parser.js` 檔案。這兩個檔案在[配置](zh-tw/config.md)中有描述。

> `onDidParseMarkdown` 返回的內容會像預覽中的其他一切一樣被淨化：腳本和事件處理器會從中移除。

```javascript
({
  /**
   * 在 Markdown 代碼被解析之前修改它的鉤子。
   *
   * @param {String} markdown 原始的 Markdown 代碼。
   * @returns {String} 修改後的 Markdown 代碼。
   */
  onWillParseMarkdown: async function(markdown) {
    return markdown;
  },

  /**
   * 修改解析器的 HTML 輸出的鉤子。
   *
   * @param {String} html 解析器返回的 HTML 代碼。
   * @returns {String} 修改後的 HTML 代碼。
   */
  onDidParseMarkdown: async function(html) {
    return html;
  },
});
```

例如，你想在每個標題前添加 `😀` ，那麼你需要編輯 `onWillParseMarkdown` 如下：

```javascript
  onWillParseMarkdown: async function(markdown) {
      return markdown.replace(/#+\s+/gm, ($0) => $0 + "😀 ");
  },
```

![screen shot 2017-07-14 at 1 04 19 am](https://user-images.githubusercontent.com/1908863/28200243-78e1a10a-6830-11e7-836b-2defc528ee07.png)

再例如，你想要使用 `<div class="mermaid"></div>` 的寫法來渲染 mermaid 圖形。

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

[➔ 圖片助手](zh-tw/image-helper.md)
