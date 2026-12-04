# 참고 문헌 및 인용문

## 참고 문헌

### 참고 문헌 지정

[Pandoc](https://pandoc.org/MANUAL.html#citations) 은 인용과 참고 문헌을 여러 가지 스타일로 자동 생성할 수 있다.
이 기능을 사용하려면 YAML 메타데이터 섹션에서 `bibliography` 메타데이터 필드로 참고 문헌 파일을 지정해야 한다.
예시:

```yaml
---
title: "Sample Document"
output: pdf_document
bibliography: bibliography.bib
---

```

여러 참고 문헌 파일을 포함하려면 다음과 같이 정의하면 된다:

```yaml
---
bibliography: [bibliography1.bib, bibliography2.bib]
---

```

참고 문헌은 다음 형식 중 하나일 수 있다:

| 포맷        | 확장자명 |
| ----------- | -------- |
| BibLaTeX    | .bib     |
| BibTeX      | .bibtex  |
| Copac       | .copac   |
| CSL JSON    | .json    |
| CSL YAML    | .yaml    |
| EndNote     | .enl     |
| EndNote XML | .xml     |
| ISI         | .wos     |
| MEDLINE     | .medline |
| MODS        | .mods    |
| RIS         | .ris     |

### 인라인 참조

또는 문서의 YAML 메타데이터에서 `references` 필드를 사용할 수 있다. 여기에는 YAML로 인코딩된 참조 배열이 포함되어야 한다. 예를 들어:

```yaml
---
references:
  - id: fenner2012a
    title: One-click science marketing
    author:
      - family: Fenner
        given: Martin
    container-title: Nature Materials
    volume: 11
    URL: "https://dx.doi.org/10.1038/nmat3283"
    DOI: 10.1038/nmat3283
    issue: 4
    publisher: Nature Publishing Group
    page: 261-263
    type: article-journal
    issued:
      year: 2012
      month: 3
---

```

### 참고문헌 배치

참고 문헌은 문서의 끝에 배치된다. 보통 문서를 적절한 헤더로 끝내고 싶을 것이다:

```markdown
last paragraph...

# References
```

이 헤더 뒤에 참고 문헌이 삽입된다.

## 인용문

### 인용 구문

인용문은 대괄호 안에 들어가며 세미콜론으로 구분한다. 각 인용문에는 반드시 '@' + 데이터베이스의 인용 식별자로 구성된 키가 있어야 하며, 선택적으로 접두사, 로케이터, 접미사를 가질 수 있다.
예시:

```
Blah blah [see @doe99, pp. 33-35; also @smith04, ch. 1].

Blah blah [@doe99, pp. 33-35, 38-39 and *passim*].

Blah blah [@smith04; @doe99].
```

`@` 앞에 마이너스 기호 `(-)` 를 붙이면 인용에서 저자 언급을 억제한다. 저자가 이미 본문에 언급된 경우 유용하다.

```
Smith says blah [-@smith04].
```

다음과 같이 본문 내 인용을 작성할 수 있다.

```
@smith04 says blah.

@smith04 [p. 33] says blah.
```

### 사용되지 않은 참고 문헌 (nocite)

본문에서 실제로 인용하지 않고 참고 문헌에 포함시키고 싶은 경우, 더미 `nocite` 메타데이터 필드를 정의하고 거기에 인용문을 넣을 수 있다.

```
---
nocite: |
  @item1, @item2
...

@item3
```

위의 예시에서 문서는 `item3` 에 대한 인용만 담지만, 참고 문헌은 `item1`, `item2`, `item3` 에 대한 항목을 담는다.

### 인용 스타일

기본적으로 pandoc은 인용 및 참조에 Chicago author-date 형식을 사용한다. 다른 스타일을 사용하려면 `csl` 메타데이터 필드에 CSL 1.0 스타일 파일을 지정해야 한다. 예시:

```yaml
---
title: "Sample Document"
output: pdf_document
bibliography: bibliography.bib
csl: biomed-central.csl
---

```

CSL 스타일 생성 및 수정에 대한 기본 사항은 [여기](https://citationstyles.org/downloads/primer.html) 에서 확인할 수 있다. CSL 스타일 저장소는 [여기](https://github.com/citation-style-language/styles) 에서 찾을 수 있다. 손쉽게 둘러보려면 https://zotero.org/styles 도 참조한다.

### PDF 출력에 대한 인용문

기본적으로 인용문은 pandoc 자체에 의해 생성되며 모든 출력 형식에서 작동한다. 출력이 LaTeX/PDF인 경우에는 LaTeX 패키지(예: natbib)를 사용하여 인용문을 생성할 수도 있다. 자세한 내용은 [PDF 문서](ko-kr/pandoc-pdf.md)를 참조한다.
