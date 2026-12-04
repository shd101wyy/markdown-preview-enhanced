# 扩展 Markdown Parser

运行 `Markdown Preview Enhanced: Extend Parser (Global)` 或 `Markdown Preview Enhanced: Extend Parser (Workspace)` 命令，然后编辑 `parser.js` 文件。这两个文件在[配置](zh-cn/config.md)中有描述。

> `onDidParseMarkdown` 返回的内容会像预览中的其他一切一样被净化：其中的脚本和事件处理器会被去除。

```javascript
({
  /**
   * 在 Markdown 代码被解析之前修改它的钩子。
   *
   * @param {String} markdown 原始的 Markdown 代码。
   * @returns {String} 修改后的 Markdown 代码。
   */
  onWillParseMarkdown: async function(markdown) {
    return markdown;
  },

  /**
   * 修改解析器的 HTML 输出的钩子。
   *
   * @param {String} html 解析器返回的 HTML 代码。
   * @returns {String} 修改后的 HTML 代码。
   */
  onDidParseMarkdown: async function(html) {
    return html;
  },
});
```

例如，你想在每个标题前添加 `😀` ，那么你需要编辑 `onWillParseMarkdown` 如下：

```javascript
  onWillParseMarkdown: async function(markdown) {
      return markdown.replace(/#+\s+/gm, ($0) => $0 + "😀 ");
  },
```

![screen shot 2017-07-14 at 1 04 19 am](https://user-images.githubusercontent.com/1908863/28200243-78e1a10a-6830-11e7-836b-2defc528ee07.png)

再例如，你想要使用 `<div class="mermaid"></div>` 的写法来渲染 mermaid 图形。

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

[➔ 图片助手](zh-cn/image-helper.md)
