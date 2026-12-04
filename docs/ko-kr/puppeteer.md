# Chrome (Puppeteer) 내보내기

## 설치

[Chrome 브라우저](https://www.google.com/chrome/) 가 설치되어 있어야 한다.

> chrome 실행 파일의 경로를 지정할 수 있는 `chromePath` 라는 확장 프로그램 설정이 있다. 기본적으로 수정할 필요가 없다. MPE 확장이 경로를 자동으로 찾는다.

이 내보내기는 웹용 VS Code에서는 사용할 수 없다.

## 사용법

미리보기에서 마우스 오른쪽 버튼을 클릭한 다음, `Chrome (Puppeteer)` 를 선택한다. 이어서 `PDF`, `PNG` 또는 `JPEG` 를 고른다. `<name>.pdf`, `<name>.png` 또는 `<name>.jpeg` 파일은 Markdown 파일 옆에 쓰인다.

프레젠테이션은 슬라이드마다 한 페이지씩 인쇄된다. [프레젠테이션](ko-kr/presentation.md)을 참조한다.

## puppeteer 구성

front-matter 내에서 [PDF](https://pptr.dev/api/puppeteer.pdfoptions) 및 [Screenshot](https://pptr.dev/api/puppeteer.screenshotoptions) 내보내기 구성을 작성할 수 있다. 예를 들면:

```yaml
---
puppeteer:
  landscape: true
  format: "A4"
  timeout: 3000 # <= 특수 설정, 3000 ms 동안 waitFor 하라는 뜻
---

```

기본적으로 PDF는 모든 면에 `1cm` 여백을 가지며, PNG나 JPEG 파일에는 페이지 전체가 쓰인다.

`chromePath`, `puppeteerArgs`, `puppeteerWaitForTimeout` 설정은 [설정](ko-kr/settings.md)에 설명되어 있다. PDF는 `printBackground` 가 켜져 있을 때만 배경을 인쇄한다.

## 저장 시 내보내기

```yaml
---
export_on_save:
  puppeteer: true # 저장할 때 PDF를 내보낸다
  # puppeteer: "png" # 저장할 때 PNG 파일을 내보낸다
  # puppeteer: ["pdf", "png"] # 저장할 때 둘 다 내보낸다
---

```

## CSS 사용자 정의

<kbd>cmd-shift-p</kbd> 를 누른 다음 `Markdown Preview Enhanced: Customize CSS (Global)` 명령을 실행하여 `style.less` 파일을 열고 다음 줄들을 추가하고 수정한다:

```less
.markdown-preview.markdown-preview {
  @media print {
    // your code here
  }
}
```
