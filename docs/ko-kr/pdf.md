# PDF 내보내기

> [Chrome (Puppeteer) 를 사용하여 PDF 내보내기](ko-kr/puppeteer.md) 를 사용하는 것이 좋다.

## 사용법

미리보기에서 마우스 오른쪽 버튼을 클릭한 다음, `Open in Browser` 를 선택한다. 미리보기는 시스템의 임시 폴더에 파일로 쓰이고, 그 파일이 기본 브라우저로 열린다. 브라우저에서 PDF로 인쇄한다.

![screen shot 2017-07-14 at 1 46 39 am](https://user-images.githubusercontent.com/1908863/28201366-536dbc0a-6836-11e7-866f-db9a5d12de16.png)

## CSS 사용자 정의

<kbd>cmd-shift-p</kbd> 을 누른 다음 `Markdown Preview Enhanced: Customize CSS (Global)` 명령을 실행하여 `style.less` 파일을 열고 다음 행을 추가하고 수정한다:

```less
.markdown-preview.markdown-preview {
  @media print {
    // your code here
  }
}
```

---

[puppeteer](ko-kr/puppeteer.md) 나 [prince](ko-kr/prince.md)로, 또는 [pandoc](ko-kr/pandoc-pdf.md)를 통해 PDF 파일을 생성할 수도 있다
