# 설정

확장의 모든 설정은 VS Code 설정이다. `Preferences: Open Settings` 를 실행하고 `@ext:shd101wyy.markdown-preview-enhanced` 를 검색하거나, `settings.json` 을 편집한다. 모든 설정은 `markdown-preview-enhanced.` 로 시작하며, 아래 표에서는 이 접두사를 생략했다.

미리보기 테마, 코드 블록 테마, 프레젠테이션 테마는 [미리보기의 컨텍스트 메뉴](ko-kr/usages.md?id=미리보기에서)에서도 바꿀 수 있다.

## 미리보기

| 설정                                            | 기본값                                                                | 설명                                                                                                                                                                                                        |
| ----------------------------------------------- | --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `previewMode`                                   | `Single Preview`                                                      | `Single Preview`: 모든 편집기가 하나의 미리보기를 공유한다. `Multiple Previews`: 파일마다 하나의 미리보기. `Previews Only`: Markdown 파일을 미리보기로 연다. 바꾼 뒤에는 VS Code를 다시 시작한다.           |
| `showPreviewTabTitlePrefix`                     | `true`                                                                | 미리보기 탭 제목에 `Preview` 접두사를 표시한다.                                                                                                                                                             |
| `automaticallyShowPreviewOfMarkdownBeingEdited` | `false`                                                               | 파일이 활성화될 때, 미리보기가 없는 Markdown 파일에는 옆에 미리보기를 열고, 미리보기가 있는 파일에는 그 미리보기를 표시한다.                                                                                |
| `automaticallyShowPreviewInSidePanel`           | `false`                                                               | 사이드 패널에서 연 모든 Markdown 파일의 미리보기를 표시한다.                                                                                                                                                |
| `disableAutoPreviewForUriSchemes`               | `["vscode-notebook-cell"]`                                            | 여기에 속한 URI 스킴을 가진 문서는 자동 미리보기를 일으키지 않는다.                                                                                                                                         |
| `disableAutoPreviewForFilePatterns`             | `[]`                                                                  | 자동 미리보기를 일으키지 않는 파일 이름(`*` 을 와일드카드로 사용).                                                                                                                                          |
| `scrollSync`                                    | `true`                                                                | 미리보기를 편집기와 함께, 편집기를 미리보기와 함께 스크롤한다.                                                                                                                                              |
| `clickPreviewToRevealSource`                    | `false`                                                               | 미리보기에서 클릭하면 편집기가 그 텍스트로 스크롤되고 커서가 그곳으로 옮겨진다. 미리보기에서 텍스트를 선택하면 편집기에서도 선택된다. 바꾼 뒤에는 미리보기를 다시 연다.                                     |
| `highlightEditorSelectionInPreview`             | `true`                                                                | 편집기에서 선택한 텍스트를 미리보기에서 강조한다.                                                                                                                                                           |
| `liveUpdate`                                    | `true`                                                                | 입력하는 동안 미리보기를 렌더링한다. 꺼져 있으면 파일이 저장될 때 미리보기가 렌더링된다.                                                                                                                    |
| `liveUpdateDebounceMs`                          | `300`                                                                 | 변경 후 미리보기가 렌더링되기까지 기다리는 시간(밀리초). `0` 이면 즉시 렌더링한다.                                                                                                                          |
| `previewTheme`                                  | `github-light.css`                                                    | 미리보기의 테마. 예: `github-light.css`, `one-dark.css`, `gothic.css`.                                                                                                                                      |
| `previewColorScheme`                            | `selectedPreviewTheme`                                                | `selectedPreviewTheme`: 항상 `previewTheme`. `systemColorScheme`: 시스템에 따라 미리보기의 라이트 테마와 다크 테마 사이를 전환한다. `editorColorScheme`: VS Code의 색상 테마에 따라 같은 방식으로 전환한다. |
| `codeBlockTheme`                                | `auto.css`                                                            | 코드 블록의 테마. `auto.css` 는 미리보기 테마와 어울리는 것을 고른다.                                                                                                                                       |
| `enablePreviewZenMode`                          | `true`                                                                | 미리보기 내용이 아닌 것을 숨긴다: 블록의 버튼, 미리보기 안의 편집기, 읽기 시간.                                                                                                                             |
| `enablePreviewContextMenu`                      | `true`                                                                | 미리보기에서 확장 고유의 우클릭 메뉴를 표시한다. 꺼져 있으면 브라우저의 메뉴가 표시된다.                                                                                                                    |
| `enablePreviewContextMenuAnimation`             | `true`                                                                | 우클릭 메뉴를 서서히 나타내고 사라지게 한다. 꺼져 있으면 메뉴가 즉시 열리고 닫힌다.                                                                                                                         |
| `useVSCodeThemeForContextMenu`                  | `false`                                                               | 우클릭 메뉴를 VS Code 테마의 색과 글꼴로 그린다.                                                                                                                                                            |
| `enableImageLightbox`                           | `true`                                                                | 이미지를 클릭하면 미리보기 전체에 표시한다.                                                                                                                                                                 |
| `mouseWheelZoom`                                | `true`                                                                | `Ctrl`(macOS에서는 `Cmd`)을 누른 채 마우스 휠로 미리보기를 확대/축소한다.                                                                                                                                   |
| `alwaysShowBacklinksInPreview`                  | `false`                                                               | 모든 미리보기 아래에 [백링크](ko-kr/backlinks-and-graph.md)를 표시한다.                                                                                                                                     |
| `markdownFileExtensions`                        | `.md`, `.markdown`, `.mdown`, `.mkdn`, `.mkd`, `.rmd`, `.qmd`, `.mdx` | Markdown으로 취급되는 파일 확장자.                                                                                                                                                                          |
| `maxNoteFileSize`                               | `5242880`                                                             | 위키링크, 백링크, 태그를 위해 색인되는 파일의 최대 크기(바이트). `0` 은 제한 없음.                                                                                                                          |
| `hideDefaultVSCodeMarkdownPreviewButtons`       | `true`                                                                | VS Code에 기본으로 포함된 Markdown 미리보기의 버튼을 숨긴다. 바꾼 뒤에는 VS Code를 다시 시작한다.                                                                                                           |

## Markdown

| 설정                         | 기본값                                                 | 설명                                                                                                                                                                                       |
| ---------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `markdownParser`             | `markdown-it`                                          | `markdown-it`: 기본 내장 파서. `pandoc`: 설치가 필요한 [pandoc](ko-kr/pandoc.md?id=pandoc-parser) 으로 렌더링한다. 웹용 VS Code에서는 사용할 수 없다. `markdown-yo`: 실험적인 빠른 렌더러. |
| `breakOnSingleNewLine`       | `true`                                                 | GitHub처럼 줄 하나가 하나의 newline으로 끝난다. 꺼져 있으면 하나의 newline은 줄을 바꾸지 않는다.                                                                                           |
| `enableLinkify`              | `true`                                                 | 텍스트에 쓴 주소를 링크로 만든다.                                                                                                                                                          |
| `enableTypographer`          | `false`                                                | `"` 과 `--` 를 인쇄용 따옴표와 대시로 바꾼다.                                                                                                                                              |
| `enableEmojiSyntax`          | `true`                                                 | `:smile:` 과 `:fa-car:` 같은 Font Awesome 아이콘. `pandoc` 파서에서는 동작하지 않는다.                                                                                                     |
| `enableExtendedTableSyntax`  | `false`                                                | 표 셀을 병합한다. [확장 구문](ko-kr/markdown-basics.md?id=확장-구문extended-syntax)을 참조한다.                                                                                            |
| `enableCriticMarkupSyntax`   | `false`                                                | [CriticMarkup](https://criticmarkup.com/users-guide.php). `pandoc` 파서에서는 동작하지 않는다.                                                                                             |
| `frontMatterRenderingOption` | `none`                                                 | front matter를 미리보기에 표시한다: `none`, `table`, `vertical table`, `code block`.                                                                                                       |
| `enableHTML5Embed`           | `false`                                                | 오디오나 비디오 파일로의 링크를 플레이어로 바꾼다.                                                                                                                                         |
| `HTML5EmbedUseImageSyntax`   | `true`                                                 | `![](...)` 에서도 플레이어가 만들어진다.                                                                                                                                                   |
| `HTML5EmbedUseLinkSyntax`    | `false`                                                | 일반 링크 `[...](...)` 에서도 플레이어가 만들어진다.                                                                                                                                       |
| `HTML5EmbedIsAllowedHttp`    | `false`                                                | `http://` 주소에서 오는 파일도 포함한다.                                                                                                                                                   |
| `HTML5EmbedAudioAttributes`  | `controls preload="metadata" width="320"`              | `<audio>` 태그의 속성.                                                                                                                                                                     |
| `HTML5EmbedVideoAttributes`  | `controls preload="metadata" width="320" height="240"` | `<video>` 태그의 속성.                                                                                                                                                                     |

## 위키링크와 태그

| 설정                               | 기본값     | 설명                                                                                                                                                                  |
| ---------------------------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableWikiLinkSyntax`             | `true`     | `[[Note]]` 링크. 꺼져 있으면 `[[...]]` 는 쓰인 그대로 남고, `![[Note]]` 임베드는 계속 동작한다. [위키링크](ko-kr/markdown-basics.md?id=위키링크wikilinks)를 참조한다. |
| `useGitHubStylePipedLink`          | `false`    | 기본값은 `[[Note\|Text]]`. 켜면 GitHub 순서인 `[[Text\|Note]]` 가 된다.                                                                                               |
| `wikiLinkResolution`               | `relative` | `relative`: 현재 노트 옆에서 찾는다. `shortest`: 워크스페이스 어디에서든 가장 짧은 경로로 찾는다. `absolute`: 워크스페이스 루트를 기준으로 찾는다.                    |
| `wikiLinkTargetFileExtension`      | `.md`      | 위키링크가 확장자를 지정하지 않을 때 붙는 확장자.                                                                                                                     |
| `wikiLinkTargetFileNameChangeCase` | `none`     | 위키링크가 가리키는 파일 이름의 대소문자를 바꾼다. 예: `kebabCase`.                                                                                                   |
| `enableTagSyntax`                  | `true`     | 텍스트에서 `#tag`. [태그](ko-kr/markdown-basics.md?id=태그tags)를 참조한다.                                                                                           |

## 수식

| 설정                         | 기본값                                                    | 설명                                                                           |
| ---------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `mathRenderingOption`        | `KaTeX`                                                   | `KaTeX`, `MathJax`, 또는 수식을 끄는 `None`. [수식](ko-kr/math.md)을 참조한다. |
| `mathInlineDelimiters`       | `$...$` 와 `\(...\)`                                      | 텍스트 한 줄 안에 있는 식의 구분 기호.                                         |
| `mathBlockDelimiters`        | `$$...$$` 와 `\[...\]`                                    | 자체 줄을 가지는 식의 구분 기호.                                               |
| `mathjaxScriptSrc`           | `https://cdn.jsdelivr.net/npm/mathjax@4/tex-mml-chtml.js` | MathJax를 불러오는 주소. 비워 두면 이 기본값이 사용된다.                       |
| `mathRenderingOnlineService` | `https://latex.codecogs.com/gif.latex`                    | [Markdown 내보내기](ko-kr/markdown.md)에서 식을 이미지로 바꾸는 서비스.        |

`mathjaxV3ScriptSrc` 는 `mathjaxScriptSrc` 의 이전 이름이다.

## 다이어그램

| 설정                        | 기본값                                | 설명                                                                                      |
| --------------------------- | ------------------------------------- | ----------------------------------------------------------------------------------------- |
| `mermaidTheme`              | `default`                             | Mermaid 다이어그램의 테마: `default`, `dark`, `forest`, `neutral`, `null`.                |
| `plantumlServer`            | _empty_                               | `plantuml.jar` 대신 서버에서 PlantUML을 렌더링한다. 예: `https://kroki.io/plantuml/svg/`. |
| `plantumlJarPath`           | _empty_                               | `plantuml.jar` 의 경로. Java가 설치되어 있어야 한다.                                      |
| `krokiServer`               | `https://kroki.io`                    | [Kroki](https://kroki.io/) 서버.                                                          |
| `d2Path`                    | `d2`                                  | D2 프로그램. 웹용 VS Code에서는 사용할 수 없다.                                           |
| `d2Layout`                  | `dagre`                               | D2의 레이아웃 엔진: `dagre`, `elk`, `tala`.                                               |
| `d2Theme`                   | `0`                                   | D2의 테마(번호로 지정).                                                                   |
| `d2Sketch`                  | `false`                               | D2 다이어그램을 손그림 스타일로 그린다.                                                   |
| `webSequenceDiagramsServer` | `https://www.websequencediagrams.com` | WebSequenceDiagrams 서버.                                                                 |
| `webSequenceDiagramsApiKey` | _empty_                               | WebSequenceDiagrams의 API 키. 넓은 다이어그램에 필요하다.                                 |

[다이어그램](ko-kr/diagrams.md)을 참조한다.

## 프레젠테이션

| 설정            | 기본값      | 설명                                                                          |
| --------------- | ----------- | ----------------------------------------------------------------------------- |
| `revealjsTheme` | `white.css` | 프레젠테이션의 테마. 예: `white.css`, `black.css`, `dracula.css`, `none.css`. |

[프레젠테이션](ko-kr/presentation.md)을 참조한다.

## 이미지

| 설정              | 기본값    | 설명                                                                                                      |
| ----------------- | --------- | --------------------------------------------------------------------------------------------------------- |
| `imageFolderPath` | `/assets` | Image Helper가 이미지를 복사해 넣는 곳. `/` 로 시작하면 워크스페이스의 루트이고, 그 외에는 노트의 폴더다. |
| `imageUploader`   | `imgur`   | Image Helper가 업로드하는 서비스: `imgur`, `sm.ms`, `qiniu`.                                              |
| `qiniuAccessKey`  | _empty_   | Qiniu의 access key.                                                                                       |
| `qiniuSecretKey`  | _empty_   | Qiniu의 secret key.                                                                                       |
| `qiniuBucket`     | _empty_   | Qiniu의 bucket.                                                                                           |
| `qiniuDomain`     | `http://` | Qiniu의 domain.                                                                                           |

[Image Helper](ko-kr/image-helper.md)를 참조한다.

## 내보내기

| 설정                      | 기본값                                       | 설명                                                                                                                                                                                                                                                                                        |
| ------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `printBackground`         | `false`                                      | PDF의 배경 색과 이미지를 인쇄한다. 꺼져 있으면 `github-light` 테마로 PDF가 인쇄된다. 개별 파일은 front matter의 `print_background` 로 결정한다.                                                                                                                                             |
| `exportColorScheme`       | `theme`                                      | HTML과 브라우저 내보내기: `theme` 은 선택한 테마를 유지한다. `auto` 는 그 테마의 라이트 변형과 다크 변형을 함께 포함하고 읽는 이의 시스템 색상 스킴을 따른다. Chrome이나 Prince가 인쇄하는 PDF에는 영향이 없다. 개별 파일은 front matter의 `html: {export_color_scheme: auto}` 로 결정한다. |
| `chromePath`              | _empty_                                      | [Chrome (Puppeteer) 내보내기](ko-kr/puppeteer.md)에 사용되는 Chrome 프로그램. 비워 두는 동안에는 자동으로 찾는다.                                                                                                                                                                           |
| `puppeteerArgs`           | `[]`                                         | Chrome이 시작될 때 주어지는 전달인자.                                                                                                                                                                                                                                                       |
| `puppeteerWaitForTimeout` | `0`                                          | Chrome이 파일을 내보내기 전에 기다리는 시간(밀리초).                                                                                                                                                                                                                                        |
| `pandocPath`              | `pandoc`                                     | pandoc 프로그램.                                                                                                                                                                                                                                                                            |
| `pandocMarkdownFlavor`    | `markdown-raw_tex+tex_math_single_backslash` | pandoc이 읽는 Markdown 플레이버.                                                                                                                                                                                                                                                            |
| `pandocArguments`         | `[]`                                         | pandoc이 파서로 사용되는 동안의 전달인자. 긴 형태의 전달인자 이름을 사용한다.                                                                                                                                                                                                               |
| `latexEngine`             | `pdflatex`                                   | pandoc PDF 내보내기와 LaTeX Code Chunk에 사용되는 LaTeX 엔진.                                                                                                                                                                                                                               |
| `imageMagickPath`         | _empty_                                      | ImageMagick 프로그램(`magick` 또는 `convert`). pandoc 내보내기와 Markdown 내보내기에서 SVG를 PNG로 바꾸는 데 사용된다. 비워 두는 동안에는 내장 변환기가 사용된다.                                                                                                                           |

## 스크립트와 보안

| 설정                    | 기본값                                               | 설명                                                                                                                                                                                                                                                                         |
| ----------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableScriptExecution` | `false`                                              | 노트가 프로그램을 실행하게 한다: [Code Chunk](ko-kr/code-chunk.md), 노트의 `pandoc_args`, 노트가 import하는 JavaScript 파일. 신뢰하는 파일에만 켠다.                                                                                                                         |
| `enablePreviewScripts`  | `false`                                              | `head.html` 의 `<script>` 태그와 노트가 import하는 `.js` 파일을 실행한다. 워크스페이스 안의 파일이나 전역 `config.js` 곁의 파일만 불러오며, 인라인 스크립트와 원격 주소는 결코 실행되지 않는다. 사용자 설정에서만 지정할 수 있고, 신뢰하지 않는 워크스페이스에서는 무시된다. |
| `protocolsWhiteList`    | `http://, https://, atom://, file://, mailto:, tel:` | 링크가 가질 수 있는 프로토콜.                                                                                                                                                                                                                                                |
| `jsdelivrCdnHost`       | `cdn.jsdelivr.net`                                   | MathJax 같은 라이브러리를 불러오는 CDN. 예: `fastly.jsdelivr.net`.                                                                                                                                                                                                           |

이 표의 설정 중 프로그램 이름을 지정하거나 무엇이 실행되는지를 정하는 것들은 `config.js` 에서 설정할 수 없다. [설정](ko-kr/config.md)을 참조한다.

## AI 번역

| 설정                      | 기본값  | 설명                                                           |
| ------------------------- | ------- | -------------------------------------------------------------- |
| `aiTranslationProvider`   | _empty_ | 번역에 사용하는 제공자. 예: `openai`, `anthropic`, `deepseek`. |
| `aiTranslationModel`      | _empty_ | 그 제공자의 모델. 예: `gpt-4o-mini`.                           |
| `aiTranslationAutoUpdate` | `false` | 입력을 멈춘 뒤 3초 후에 바뀐 블록을 번역한다.                  |

[AI 번역](ko-kr/ai-translation.md)을 참조한다.

## 도구

| 설정                   | 기본값  | 설명                                                                                                                                                                                          |
| ---------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `crossnoteServePort`   | `3000`  | [crossnote 서버](ko-kr/serve-and-wiki.md)의 포트. 기본 포트가 사용 중이면 그다음 빈 포트가 사용된다.                                                                                          |
| `configPath`           | _empty_ | 전역 설정 파일들의 폴더. 기본값은 Windows에서 `%USERPROFILE%\.crossnote`, 그 외에서는 `$XDG_CONFIG_HOME/crossnote` 또는 `~/.local/state/crossnote` 이다. 바꾼 뒤에는 VS Code를 다시 시작한다. |
| `markdownYoBinaryPath` | _empty_ | `markdown-yo` 파서의 네이티브 바이너리. 확장에 포함된 WebAssembly 모듈 대신 사용된다.                                                                                                         |

[➔ 개발자에게](ko-kr/developer.md)
