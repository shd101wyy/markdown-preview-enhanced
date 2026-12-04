# 개발자에게

부담 없이 pull request를 보내거나, issue를 보고하거나, 새로운 기능을 요청해 주기 바란다!

## VS Code 용 패키지 개발

- 확장은 [vscode-markdown-preview-enhanced](https://github.com/shd101wyy/vscode-markdown-preview-enhanced) 이다. clone 한 뒤 `pnpm install` 을 실행하고, 폴더를 **vscode** 에서 열면 디버깅을 시작할 수 있다.
- Markdown의 렌더링 — 미리보기 자체, 다이어그램, 수식, 내보내기 — 은 그 엔진인 [crossnote](https://github.com/shd101wyy/crossnote) 가 한다. 미리보기가 표시하는 것을 바꾸는 일은 그곳에서 하는 일이며, 확장은 그것을 의존성으로 불러온다.

두 저장소 모두 각자의 `AGENTS.md` 에 빌드와 테스트 방법을 적어 놓고 있다.

## 문서

이 페이지들은 [markdown-preview-enhanced](https://github.com/shd101wyy/markdown-preview-enhanced) 에 있으며 [docsify](https://docsify.js.org/) 로 표시된다. 영어 페이지는 `docs/<name>.md` 이고, 번역은 `docs/<language>/<name>.md` 이다. 아직 번역이 없는 페이지는 영어로 열린다.

[➔ 추가기능](ko-kr/extra.md)
