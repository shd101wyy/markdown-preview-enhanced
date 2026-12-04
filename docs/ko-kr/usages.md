# 사용법

**커맨드 팔레트**(<kbd>ctrl-shift-p</kbd>, macOS에서는 <kbd>cmd-shift-p</kbd>)를 열고 `Markdown Preview Enhanced` 를 입력하면 확장의 명령어 목록이 나타난다. 다른 언어로 실행되는 VS Code에서는 명령어 이름이 번역되어 있고 `MPE:` 로 시작한다.

> 이 페이지는 VS Code 확장에 관한 것이다. Atom 패키지는 [더 이상 유지 관리되지 않는다](ko-kr/installation.md).

> _Windows_ 와 _Linux_ 에서 <kbd>cmd</kbd> 키는 <kbd>ctrl</kbd>이다.

## 명령어

### 미리보기 열기

- **Markdown Preview Enhanced: Open Preview**  
  <kbd>ctrl-shift-v</kbd>  
  현재 편집기 그룹에서 미리보기를 열고 포커스를 맞춘다.

- **Markdown Preview Enhanced: Open Preview to the Side**  
  <kbd>ctrl-k v</kbd>  
  편집기 옆에 미리보기를 열고, 포커스는 편집기에 유지한다.

- **Markdown Preview Enhanced: Open Locked Preview to the Side**  
  <kbd>ctrl-k shift-l</kbd>  
  같은 방식으로 미리보기를 열고, 그 미리보기를 이 파일에 잠근다.

- **Markdown Preview Enhanced: Toggle Preview Lock**  
  <kbd>ctrl-k ctrl-shift-l</kbd>  
  미리보기를 잠그거나 잠금을 해제한다. 잠긴 미리보기는 다른 파일을 따라가지 않으며, 탭 제목에 `[Locked]` 가 포함된다.

- **Markdown Preview Enhanced: Open Preview in Side Panel**  
  미리보기를 보조 사이드 바(Secondary Side Bar)에 표시한다. 파일 사이를 전환하는 동안에도 미리보기는 그곳에 유지된다. 패널의 제목 표시줄에는 미리보기를 잠그는 버튼, 새로 고치는 버튼, 원본 파일을 여는 버튼, 미리보기를 편집기 탭으로 옮기는 버튼이 있다. `automaticallyShowPreviewInSidePanel` 설정을 켜면 그곳에서 연 모든 Markdown 파일의 미리보기가 표시된다.

파일을 열 때 어떤 미리보기가 열리는지는 `previewMode` 설정이 결정한다:

- **Single Preview**(기본값): 하나의 미리보기 탭을 모든 편집기가 공유한다. 활성 편집기의 파일을 표시하므로, 다른 파일을 열면 표시 내용이 바뀐다 — 미리보기가 잠겨 있지 않다면.
- **Multiple Previews**: 파일마다 자체 미리보기 탭이 생긴다.
- **Previews Only**: Markdown 파일이 텍스트 편집기 대신 미리보기로 열린다. 미리보기 안에서 파일을 편집한다: 바꾸려는 블록에 마우스를 올리고 편집 버튼을 고르거나, 미리보기를 우클릭해 `Edit Markdown` → `Open In-preview Editor` 를 고른다.

설정을 바꾼 뒤에는 VS Code를 다시 시작한다.

### 노트 다루기

- **Markdown Preview Enhanced: Open Graph View**  
  워크스페이스의 노트를 그래프로 표시한다. [백링크와 그래프 뷰](ko-kr/backlinks-and-graph.md)를 참조한다.

- **Markdown Preview Enhanced: Copy Block Reference**  
  커서가 있는 문단에 `^block-id` 가 없으면 추가하고, 그 문단으로의 링크를 복사한다. [블록 참조](ko-kr/markdown-basics.md?id=블록-참조block-id)를 참조한다. 이 명령어는 `enableWikiLinkSyntax` 가 켜져 있을 때만 목록에 나타난다.

- **Markdown Preview Enhanced: Copy Current Source Path**  
  **Markdown Preview Enhanced: Copy Current Source Relative Path**  
  미리보기에 표시된 파일의 경로를 복사한다.

- **Markdown Preview Enhanced: Open Current Source in Editor**  
  **Markdown Preview Enhanced: Open Current Source in Editor and Close Preview**  
  미리보기에 표시된 파일을 텍스트 편집기로 연다.

- **Markdown Preview Enhanced: Sync Preview**  
  <kbd>ctrl-shift-s</kbd>  
  편집기에서 커서가 있는 줄로 미리보기를 스크롤한다.

### 편집기에 삽입

- **Markdown Preview Enhanced: Create TOC**  
  파일을 저장할 때 갱신되는 목차를 삽입한다. [문서는 여기](ko-kr/toc.md).

- **Markdown Preview Enhanced: Insert New Slide**  
  `<!-- slide -->` 를 삽입하여 [프레젠테이션 모드](ko-kr/presentation.md) 를 시작한다.

- **Markdown Preview Enhanced: Insert Table**  
  Markdown 표 삽입.

- **Markdown Preview Enhanced: Insert Page Break**  
  `<!-- pagebreak -->` 를 삽입한다.

### 커스터마이징

이 명령어들은 각각 파일을 연다. 모든 파일에는 전역 버전과 워크스페이스 버전이 있다. [설정](ko-kr/config.md)을 참조한다.

- **Markdown Preview Enhanced: Customize CSS (Global)**, **(Workspace)**  
  미리보기의 스타일. 간단한 [튜토리얼](ko-kr/customize-css.md)이 있다.

- **Markdown Preview Enhanced: Open Config Script (Global)**, **(Workspace)**  
  `config.js` 스크립트.

- **Markdown Preview Enhanced: Extend Parser (Global)**, **(Workspace)**  
  `parser.js` 스크립트. [문서는 여기](ko-kr/extend-parser.md).

- **Markdown Preview Enhanced: Customize Preview Html Head (Global)**, **(Workspace)**  
  `head.html` 파일.

### 이미지

- **Markdown Preview Enhanced: Image Helper**  
  이미지 링크를 삽입하거나, 이미지 파일을 워크스페이스로 복사하거나, 이미지를 업로드한다. [문서는 여기](ko-kr/image-helper.md).
  ![screen shot 2017-06-06 at 3 42 31 pm](https://user-images.githubusercontent.com/1908863/26850896-c43be8e2-4ace-11e7-802d-6a7b51bf3130.png)

- **Markdown Preview Enhanced: Show Uploaded Images**  
  [전역 설정 폴더](ko-kr/config.md)의 `image_history.md` 파일을 연다.

### 코드 실행

- **Markdown Preview Enhanced: Run Code Chunk**  
  <kbd>shift-enter</kbd>  
  커서가 있는 [Code Chunk](ko-kr/code-chunk.md) 를 실행한다.

- **Markdown Preview Enhanced: Run All Code Chunks**  
  <kbd>ctrl-shift-enter</kbd>  
  모든 [Code Chunks](ko-kr/code-chunk.md) 를 실행한다.

Code Chunk는 `enableScriptExecution` 설정이 켜져 있을 때만 실행된다.

### 설정 전환

- **Markdown Preview Enhanced: Toggle Scroll Sync**  
  자동 스크롤 동기화를 켜거나 끈다.

- **Markdown Preview Enhanced: Toggle Live Update**  
  라이브 업데이트를 켜거나 끈다. 꺼져 있는 동안에는 파일이 저장될 때만 미리보기가 렌더링된다.

- **Markdown Preview Enhanced: Toggle Break On Single New Line**  
  단일 줄 바꿈에서의 줄 바꿈을 켜거나 끈다.

### 번역

- **Markdown Preview Enhanced: Set AI Translation API Key**
- **Markdown Preview Enhanced: Translate Current Preview**
- **Markdown Preview Enhanced: Show Original Translation**  
  선택한 AI 제공자로 미리보기를 중국어로 번역한다. [문서는 여기](ko-kr/ai-translation.md).

### 위키 서버 실행 및 내보내기

- **Markdown Preview Enhanced: Start Crossnote Server**, **Stop Crossnote Server**  
  워크스페이스의 노트를 브라우저에서 본다.

- **Markdown Preview Enhanced: Build standalone Wiki (HTML)**  
  워크스페이스의 노트를 하나의 HTML 파일로 묶는다. [문서는 여기](ko-kr/serve-and-wiki.md).

## 미리보기에서

미리보기에서 **우클릭**하면 컨텍스트 메뉴가 열린다:

![context menu](https://user-images.githubusercontent.com/1908863/28199502-b9ba39c6-682b-11e7-8bb9-89661100389e.png)

- `Copy`(텍스트가 선택되어 있을 때), `Open Graph View`, `Open in Browser`, `Translate` / `Show Original`.
- `Export`: `HTML`, `Chrome (Puppeteer)`, `PDF (Prince)`, `eBook`, `Pandoc`, `Save as Markdown`과 `Wiki`. [문서 내보내기](ko-kr/html.md)를 참조한다.
- `Edit Markdown`: 파일을 편집기에서 열거나, 미리보기 안의 편집기에서 연다.
- `Zen Mode`: 블록의 버튼, 미리보기 안의 편집기, 읽기 시간을 숨긴다.
- `Image Helper`, `Sync Source`, `Zoom`.
- `Preview Theme`, `Code Block Theme`, `Reveal.js Theme`: 사용자 설정에서 같은 이름의 설정을 바꾼다.

미리보기 주변:

- 마우스를 미리보기 위에 올렸을 때 나타나는 오른쪽 위의 버튼들은 맨 위로 스크롤하고, 미리보기를 새로 고치고(캐시가 지워지고 파일이 다시 렌더링된다), 목차를 켜고 끈다.
- 아래쪽 막대는 읽기 시간을 표시하며, 그래프 뷰와 [백링크](ko-kr/backlinks-and-graph.md), 확대/축소, 메뉴의 버튼이 있다.
- <kbd>esc</kbd> 는 미리보기 옆의 목차를 켜고 끈다. 프레젠테이션에서는 개요를 켜고 끈다.
- 미리보기에 포커스가 있을 때 <kbd>ctrl-shift-s</kbd> 를 누르면 읽고 있는 텍스트로 편집기가 스크롤된다 — 메뉴의 `Sync Source` 항목이다.
- <kbd>ctrl</kbd>(또는 <kbd>cmd</kbd>)를 누른 채 마우스 휠을 돌리면 미리보기를 확대/축소한다. 20%에서 500%까지 확대/축소되며, 메뉴와 아래쪽 막대에도 그러한 버튼이 있다. `mouseWheelZoom` 설정은 휠 확대/축소를 끈다.
- 이미지를 클릭하면 창 전체에 표시된다. <kbd>esc</kbd> 나 배경 클릭으로 닫는다.
- 블록에 마우스를 올려 그 블록의 Markdown을 복사하거나, 미리보기에서 편집하거나, 이미지로 클립보드에 복사한다.

스크롤 동기화는 기본적으로 켜져 있다: 미리보기는 편집기의 커서를 따라가고, 미리보기를 스크롤하면 편집기도 스크롤된다. `scrollSync`, `clickPreviewToRevealSource`, `highlightEditorSelectionInPreview` 설정이 동기화되는 항목을 결정한다.

## 키보드 단축키

| 단축키                              | 기능                                                    |
| ----------------------------------- | ------------------------------------------------------- |
| <kbd>ctrl-shift-v</kbd>             | 미리보기 열기                                           |
| <kbd>ctrl-k v</kbd>                 | 미리보기를 옆에 열기                                    |
| <kbd>ctrl-k shift-l</kbd>           | 잠긴 미리보기를 옆에 열기                               |
| <kbd>ctrl-k ctrl-shift-l</kbd>      | 미리보기 잠금 전환                                      |
| <kbd>ctrl-shift-s</kbd>             | 미리보기 동기화(편집기에서) / 원본 동기화(미리보기에서) |
| <kbd>shift-enter</kbd>              | Code Chunk 실행                                         |
| <kbd>ctrl-shift-enter</kbd>         | 모든 Code Chunks 실행                                   |
| <kbd>esc</kbd> (미리보기에서)       | 목차 전환                                               |
| <kbd>ctrl</kbd>/<kbd>cmd</kbd> + 휠 | 미리보기 확대/축소                                      |

## 패키지 설정

### VS Code

`Preferences: Open Settings` 를 실행하고 `@ext:shd101wyy.markdown-preview-enhanced` 를 검색하면 확장의 모든 설정을 볼 수 있다. `settings.json` 에서는 설정이 `markdown-preview-enhanced.` 로 시작한다.

![package settings](https://user-images.githubusercontent.com/1908863/28199551-2719acb8-682c-11e7-8163-e064ad8fe41c.png)

모든 설정은 [설정](ko-kr/settings.md)에 설명되어 있다.

### Atom

패키지 설정을 열려면 <kbd>cmd-shift-p</kbd>를 누른 후, `Settings View: Open`를 선택해 `Packages`를 클릭한다.

`Installed Packages`에서 `markdown-preview-enhanced` 검색.  
![screen shot 2017-06-06 at 3 57 22 pm](https://user-images.githubusercontent.com/1908863/26851561-d6b1ca30-4ad0-11e7-96fd-6e436b5de45b.png)

`Settings` 버튼 클릭:

![screen shot 2017-07-14 at 12 35 13 am](https://user-images.githubusercontent.com/1908863/28199574-50595dbc-682c-11e7-9d94-264e46387da8.png)

[➔ Markdown 기본](ko-kr/markdown-basics.md)
