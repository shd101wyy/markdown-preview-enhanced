# 사용자 정의 CSS

## style.less

Markdown 파일의 CSS를 사용자 정의하려면 <kbd>cmd-shift-p</kbd>를 누르고 `Markdown Preview Enhanced: Customize CSS (Global)` 또는 `Markdown Preview Enhanced: Customize CSS (Workspace)` 명령을 실행하세요.

그러면 `style.less` 파일이 열리고, 다음과 같이 기존의 스타일을 덮어쓸 수 있다:

```less
.markdown-preview.markdown-preview {
  // please write your custom style here
  // eg:
  //  color: blue;          // change font color
  //  font-size: 14px;      // change font size
  // custom pdf output style
  @media print {
  }

  // custom prince pdf export style
  &.prince {
  }

  // custom presentation style
  .reveal .slides {
    // modify all slides
  }

  .slides > section:nth-child(1) {
    // this will modify `the first slide`
  }
}

.md-sidebar-toc.md-sidebar-toc {
  // sidebar TOC style
}
```

## Local style

Markdown Preview Enhanced 에서는 각각의 markdown 파일에 대해 다른 스타일을 정의할 수도 있다.  
`id` 와 `class` 를 파일의 front-matter에 설정할 수 있다. 그리고 markdown 파일에 `less` 또는 `css` 파일을 [가져오기](ko-kr/file-imports.md) 할 수 있다:

```markdown
---
id: "my-id"
class: "my-class1 my-class2"
---

@import "my-style.less"

# Heading1
```

`my-style.less` 은 다음과 같을 수 있다.

```less
#my-id {
  background-color: #222;
  color: #fff;

  h1,
  h2,
  h3,
  h4,
  h5,
  h6 {
    color: #fff;
  }
}
```

`less` 파일을 바꿀 때마다 미리보기 오른쪽 위 모서리의 새로 고침 버튼을 눌러 less를 css로 다시 컴파일할 수 있다.

![](https://cloud.githubusercontent.com/assets/1908863/22716917/c7088ae0-ed5d-11e6-8db9-e1ab035a3a2b.png)

## font family 변경

미리보기의 font family를 변경하려면 먼저 글꼴 파일 `(.ttf)` 을 내려받은 다음 `style.less` 를 아래와 같이 수정한다:

```less
@font-face {
  font-family: "your-font-family";
  src: url("your-font-file-url");
}

.markdown-preview.markdown-preview {
  font-family: "your-font-family", sans-serif;

  h1,
  h2,
  h3,
  h4,
  h5,
  h6,
  pre,
  code {
    font-family: "your-font-family", sans-serif;
  }
}
```

> 다만 Google Fonts 같은 온라인 글꼴을 사용하는 것이 좋다.

[➔ Markdown Parser 확장](ko-kr/extend-parser.md)
