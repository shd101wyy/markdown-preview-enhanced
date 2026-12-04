# Table of content (목차)

**Markdown Preview Enhanced**는 markdown 파일에 대해 `TOC`를 만들 수 있다.
<kbd>cmd-shift-p</kbd>를 누른 후 `Markdown Preview Enhanced: Create TOC` 를 선택하여 `TOC`를 만든다.
TOC를 여러 개 만들 수 있다.
`TOC` 에서 heading을 제외하려면 heading **뒤에** `{ignore=true}`를 추가한다.

![screen shot 2018-03-14 at 12 03 00 pm](https://user-images.githubusercontent.com/1908863/37418218-bb624e62-277f-11e8-88f5-8747a1c2e012.png)

> TOC는 markdown 파일을 저장할 때 업데이트된다.
> TOC가 업데이트되려면 미리보기를 열어 두어야 한다.

이 명령은 커서 위치에 다음과 같은 줄을 삽입한다. 그 옵션들은 다음 절의 것이다:

```markdown
<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->
```

## Configuration

- **orderedList**
  orderedList를 사용할지 여부.
- **depthFrom**, **depthTo**
  `[1~6]`, 양 끝을 포함한다.
- **ignoreLink**
  `true`로 설정하면 TOC 항목이 하이퍼링크가 되지 않는다.
- **tab**
  `TOC` 의 한 수준의 들여쓰기.

## [TOC]

또한 markdown 파일에 `[TOC]`를 입력하여 `TOC`를 만들 수도 있다.

예를 들어:

```markdown
[TOC]

# Heading 1

## Heading 2 {ignore=true}

Heading 2는 TOC에서 무시된다.
```

그러나 **이 방법은 미리보기에서만 TOC를 표시하며**, 편집기 내용은 바뀌지 않는다.

## [TOC] and Sidebar TOC Configuration

front-matter를 작성하여 `[TOC]` 와 사이드바 TOC를 설정할 수 있다:

```markdown
---
toc:
  depth_from: 1
  depth_to: 6
  ordered: false
---
```

[➔ 외부 파일 가져오기](ko-kr/file-imports.md)
