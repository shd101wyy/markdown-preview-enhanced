# VS Code 에 설치

이 패키지를 설치하는 방법에는 여러 가지가 있다.

## VS Code에서 설치 (권장)

**vscode** 에디터를 열고 `Extensions`에서 `markdown-preview-enhanced`를 검색한 다음 `Install` 버튼을 클릭한다. 이 확장은 VS Code `1.82` 이상이 필요하다.

이 확장 프로그램은 웹용 VS Code에도 설치할 수 있습니다. [VS Code for the web](https://vscode.dev/)을 열고 `Extensions`에서 `markdown-preview-enhanced`를 검색한 다음 `설치` 버튼을 클릭하면 됩니다.

![screen shot 2017-07-14 at 12 23 32 am](https://user-images.githubusercontent.com/1908863/28199365-bb03a570-682a-11e7-8f65-d7d2b258d583.png)

## VS Code for the Web

[VS Code for the Web](https://vscode.dev/) 에서는 미리보기, 다이어그램, 수식, 위키링크, 백링크, 그래프 뷰가 데스크톱의 VS Code에서와 같이 동작한다. 웹 확장은 여러분의 컴퓨터에서 프로그램을 실행할 수 없으므로, 다음 것들이 빠져 있다:

- 모든 [내보내기](ko-kr/html.md)와 `Open in Browser`
- `pandoc` 파서와 [D2](ko-kr/diagrams.md?id=d2) 다이어그램
- [Image Helper](ko-kr/image-helper.md), [crossnote 서버와 스탠드얼론 위키](ko-kr/serve-and-wiki.md)
- `Create TOC`, `Show Uploaded Images` 명령과, 구성 파일을 여는 명령들: `Customize CSS`, `Open Config Script`, `Extend Parser`, `Customize Preview Html Head`. 워크스페이스의 `.crossnote` 폴더의 파일들은 여러분이 직접 만들 때 효력을 가진다.

## GitHub에서 설치

- [Releases](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/releases) 에서 `markdown-preview-enhanced-*.vsix` 파일을 다운로드한다.
- **vscode** 를 열고, `Extension: Install from VSIX` 를 실행한 다음, 방금 다운로드한 `*.vsix` 파일을 선택한다.

## DevContainer 설정

[DocuKit](https://github.com/logwolvy/docukit) 을 사용하면 MPE와 필요한 의존성을 직접 설치하지 않고도 매끄럽게 바로 사용할 수 있다.

[➔ 사용법](ko-kr/usages.md)
