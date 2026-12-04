# 설정

확장은 [설정](ko-kr/settings.md)과 네 개의 파일, 즉 `config.js`, `style.less`, `parser.js`, `head.html` 로 구성된다. 모든 파일에는 전역 버전과 워크스페이스 버전이 있다. 워크스페이스의 파일은 전역 파일에 더해지고, 그 둘은 설정에 더해진다.

## 전역 설정

Markdown Preview Enhanced 확장을 구성하는 데 사용할 수 있는 전역 `config.js` 스크립트가 있습니다. 이를 열려면 `Markdown Preview Enhanced: Open Config Script (Global)` 명령을 실행하십시오.

- Windows의 경우 `%USERPROFILE%\.crossnote\config.js`에 위치합니다.
- macOS와 Linux의 경우 `XDG_CONFIG_HOME` 변수가 설정되어 있으면 `$XDG_CONFIG_HOME/crossnote/config.js`에, 그렇지 않으면 `$HOME/.local/state/crossnote/config.js`에 위치합니다.

`configPath` 설정은 확장을 다른 폴더로 향하게 합니다.

아래는 `config.js` 스크립트의 예입니다:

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

이 스크립트는 객체로 평가되어야 하므로 괄호 안에 씁니다. 샌드박스에서 실행됩니다: 파일을 읽을 수도, 프로그램을 실행할 수도 없으며, 반환하는 객체만 사용됩니다.

이 스크립트에 더 많은 구성을 추가할 수 있습니다. 사용 가능한 구성 목록은 [여기](https://github.com/shd101wyy/crossnote#notebook-configuration)에서 확인할 수 있습니다.

## 워크스페이스 설정

각 워크스페이스에 대해 Markdown Preview Enhanced 확장을 구성할 수도 있습니다. 이를 열려면 `Markdown Preview Enhanced: Open Config Script (Workspace)` 명령을 실행하십시오. 이 파일은 워크스페이스 폴더 안의 `.crossnote/config.js` 입니다. 그 값은 전역 스크립트의 값 뒤에 적용됩니다.

워크스페이스의 다른 파일들도 같은 `.crossnote` 폴더에 있습니다. 각 파일은 `Global` 명령과 `Workspace` 명령으로 열립니다:

| 파일         | 하는 일                                     | 페이지                                         |
| ------------ | ------------------------------------------- | ---------------------------------------------- |
| `style.less` | 미리보기의 스타일.                          | [사용자 정의 CSS](ko-kr/customize-css.md)      |
| `parser.js`  | 미리보기가 렌더링되기 전과 후에 실행됩니다. | [Markdown Parser 확장](ko-kr/extend-parser.md) |
| `head.html`  | 미리보기의 `<head>` 안에 쓰입니다.          | 이 페이지                                      |

`head.html` 은 `<style>`, `<link>`, `<meta>` 태그를 받습니다. `<script>` 태그는 `enablePreviewScripts` 설정이 켜져 있고 그 스크립트가 워크스페이스 안의 파일이거나 전역 `config.js` 곁의 파일일 때만 실행됩니다.

## `config.js` 가 설정할 수 없는 것

워크스페이스의 `config.js` 는 저장소에 속하므로, 여러분의 컴퓨터에서 실행되는 것에 관해서는 신뢰되지 않습니다. 이 키들은 VS Code의 [설정](ko-kr/settings.md)에서만 읽힙니다. 이들을 설정하는 `config.js` — 전역 것도 마찬가지입니다 — 는 무시됩니다:

```text
enableScriptExecution, chromePath, pandocPath, imageMagickPath, markdownYoBinaryPath,
pandocArguments, latexEngine, d2Path, plantumlJarPath, puppeteerArgs, mathjaxScriptSrc,
jsdelivrCdnHost
```

- `mathjaxConfig` 에서는 수식을 어떻게 그리는지 고르는 항목만 읽힙니다. MathJax를 어디서 불러오는지는 `mathjaxScriptSrc` 설정에서 옵니다.
- 미리보기의 테마는 `previewTheme` 설정에서 옵니다.
- `enableScriptExecution` 설정만이 노트가 프로그램을 실행하게 합니다: [Code Chunk](ko-kr/code-chunk.md), 노트의 `pandoc_args`, 노트가 import하는 JavaScript 파일이 그렇습니다. 신뢰하는 파일에만 켜십시오.

[➔ 사용자 정의 CSS](ko-kr/customize-css.md)
