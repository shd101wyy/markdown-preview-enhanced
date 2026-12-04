# crossnote 서버와 스탠드얼론 위키

두 기능 모두 워크스페이스 폴더들의 Markdown 파일에 대해 동작한다. 웹용 VS Code에서는 둘 다 사용할 수 없다.

## crossnote 서버

`Markdown Preview Enhanced: Start Crossnote Server` 를 실행하면 워크스페이스의 노트를 브라우저 탭에서 열람하고 편집할 수 있다. VS Code는 `Open in browser` 버튼과 함께 `crossnote server is running at http://127.0.0.1:3000` 메시지를 표시한다.

그 페이지는 이 확장의 미리보기와 같은 미리보기이며, 워크스페이스의 [설정](ko-kr/config.md)을 따르고, 자체 편집기를 갖는다:

- <kbd>ctrl-p</kbd>(macOS에서는 <kbd>cmd-p</kbd>)로 파일을 고르고, 탭으로 열고, 페이지를 분할 창으로 나누고, 젠 모드로 전환한다.
- 미리보기는 파일을 따라간다: 어떤 프로그램이 바꾸었든, 디스크에서 파일이 바뀌면 다시 렌더링된다.
- 미리보기 안의 편집기에서 노트를 편집한다. 파일은 곧바로 쓰인다. 작업 목록의 상자를 클릭해도 파일이 쓰인다.
- [Code Chunk](ko-kr/code-chunk.md) 를 실행할 수 있고, 컨텍스트 메뉴의 [내보내기](ko-kr/html.md)가 동작하며, 워크스페이스 전체의 [그래프 뷰](ko-kr/backlinks-and-graph.md)가 있다.

서버는 `127.0.0.1` 에서만 대기하므로 다른 컴퓨터에서는 접근할 수 없고, 암호도 묻지 않는다. 포트는 `crossnoteServePort` 설정에서 온다(기본값 `3000`). 기본 포트가 사용 중이면 그다음 빈 포트가 사용되고, 직접 고른 포트는 비어 있어야 한다.

서버를 멈추려면 `Markdown Preview Enhanced: Stop Crossnote Server` 를 실행한다. VS Code를 닫을 때도 멈춘다.

## 스탠드얼론 위키

`Markdown Preview Enhanced: Build standalone Wiki (HTML)` 을 실행하거나, 미리보기의 컨텍스트 메뉴에서 `Export` → `Wiki` 를 골라서, 워크스페이스의 노트를 **하나의 HTML 파일**로 묶는다. 그 파일은 어떤 브라우저에서도 열린다: 서버도, 확장도 필요 없다.

- 워크스페이스 폴더들의 모든 Markdown 파일(`.md`, `.markdown`, `.mdx`)이, 각각 미리 렌더링되어 담긴다. `node_modules`, `.git`, 점으로 시작하는 폴더는 빠지고, `.gitignore` 가 제외하는 것도 빠진다.
- crossnote 서버와 같은 편집기로 열린다: 탭, 분할 창, <kbd>ctrl-p</kbd>(<kbd>cmd-p</kbd>)의 파일 선택기, 젠 모드.
- 노트 사이의 링크, [위키링크](ko-kr/markdown-basics.md?id=위키링크wikilinks), 다이어그램, 수식, 옆의 목차, 확대/축소, 그래프 뷰, 백링크가 동작한다. 미리보기, 코드 블록, 프레젠테이션의 테마는 컨텍스트 메뉴에서 바꿀 수 있다.
- 로컬 이미지는 파일 안에 포함된다. 웹의 이미지도 한 번 내려받아 포함된다(각각 최대 8 MB). 가져올 수 없는 이미지는 주소를 그대로 둔다.
- 위키는 읽기 전용이다: 노트를 편집할 수 없고, Code Chunk를 실행할 수 없으며, 내보내기도 없다.

렌더링할 수 없는 노트는 빠진다. 노트가 많으면 모든 노트와 모든 이미지가 그 안에 담기므로 파일이 커진다. MathJax가 그리는 수식은 CDN에서 불러오므로 읽는 이가 온라인이어야 한다. KaTeX는 파일의 일부다.

[➔ 설정](ko-kr/config.md)
