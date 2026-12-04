# Markdown Parser 확장

`Markdown Preview Enhanced: Extend Parser (Global)` 또는 `Markdown Preview Enhanced: Extend Parser (Workspace)` 명령을 실행한 다음 `parser.js` 파일을 편집하세요. 두 파일은 [설정](ko-kr/config.md)에 설명되어 있다.

> `onDidParseMarkdown` 이 반환하는 것도 미리보기의 다른 모든 것처럼 보안 처리(sanitize)된다: script와 이벤트 핸들러가 그것에서 제거된다.

```javascript
({
  /**
   * Markdown 코드가 파싱되기 전에 수정하는 훅.
   *
   * @param {String} markdown 원본 Markdown 코드.
   * @returns {String} 수정된 Markdown 코드.
   */
  onWillParseMarkdown: async function(markdown) {
    return markdown;
  },

  /**
   * 파서의 HTML 출력을 수정하는 훅.
   *
   * @param {String} html 파서가 반환한 HTML 코드.
   * @returns {String} 수정된 HTML 코드.
   */
  onDidParseMarkdown: async function(html) {
    return html;
  },
});
```

예를 들어, 당신이 `😀`를 모든 헤더에 넣고 싶다면, 아래와 같이 `onWillParseMarkdown` 을 수정하면 된다.

```javascript
  onWillParseMarkdown: async function(markdown) {
      return markdown.replace(/#+\s+/gm, ($0) => $0 + "😀 ");
  },
```

![screen shot 2017-07-14 at 1 04 19 am](https://user-images.githubusercontent.com/1908863/28200243-78e1a10a-6830-11e7-836b-2defc528ee07.png)

당신이 mermaid 그래프를 표현하고자 `<div class="mermaid"></div>`을 사용하고 싶다면, 아래와 같이 수정하면 된다.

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

[➔ Image Helper](ko-kr/image-helper.md)
