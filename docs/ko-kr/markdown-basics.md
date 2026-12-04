# Markdown 기본

이 글은 [GitHub Flavored Markdown writing](https://guides.github.com/features/mastering-markdown/) 에 대한 간략한 소개이다.

## Markdown 이란?

`Markdown` 은 웹에서 텍스트를 스타일링하는 기법이다. 사용자는 단어 형식을 굵게 또는 기울임꼴로 지정하거나 이미지 추가, 목록 생성 등의 작업을 이용해 문서 디스플레이를 조작할 수 있다. 대부분의 Markdown은 `#` 또는 `*`와 같은 알파벳이 아닌 문자를 이용하는 일반 텍스트이다.

## 구문 가이드

### 머리글(Header)

```markdown
# <h1> 태그

## <h2> 태그

### <h3> 태그

#### <h4> 태그

##### <h5> 태그

###### <h6> 태그
```

`id`와 `class`를 헤더에 추가하려면 `{#id .class1 .class2}`를 덧붙이면 된다.  
예시:

```markdown
# 이 머리글의 id는 1개 {#my_id}이다.

# 이 머리글에는 2개의 클래스 {.class1 .class2}가 있다.
```

> 위 예시는 MPE 확장 기능이다.

### 강조(Emphasis)

<!-- prettier-ignore -->
```markdown
*이 텍스트는 기울임꼴이다*
_이 텍스트 또한 기울임꼴이다_

**이 텍스트는 굵게 표시된다**
__이 텍스트 또한 굵게 표시된다__

_두 강조는 결합이 **가능**하다_

~~이 텍스트는 취소선이다.~~
```

### 목록(Lists)

#### 정렬되지 않은 목록(Unordered List)

```markdown
- Item 1
- Item 2
  - Item 2a
  - Item 2b
```

#### 정렬된 목록(Ordered List)

```markdown
1. Item 1
1. Item 2
1. Item 3
   1. Item 3a
   1. Item 3b
```

### 이미지(Images)

```markdown
![GitHub Logo](/images/logo.png)
Format: ![Alt Text](url)
```

### 링크(Links)

```markdown
https://github.com - automatic!
[GitHub](https://github.com)
```

### 블록 인용문(Blockquote)

```markdown
Kanye West가 말하길:

> We're living the future so
> the present is our past.

> [!NOTE]
> This is a note blockquote.

> [!WARNING]
> This is a warning blockquote.
```

### 수평줄

```markdown
세 개 이상...

---

Hyphens

---

Asterisks

---

Underscores
```

### 인라인코드(Inline Code)

```markdown
I think you should use an
`<addr>` element here instead.
```

### 펜스 코드 블록(Fenced code block)

코드 블록 앞과 뒤에 트리플 백틱 <code>\`\`\`</code>을 배치하여 펜스 코드 블록을 만들 수 있다.

#### 구문 강조(Syntax Highlighting)

선택적 언어 식별자를 추가하여 펜스 코드 블록에서 구문 강조를 사용할 수 있다.

루비 코드의 구문 강조 예시:

    ```ruby
    require 'redcarpet'
    markdown = Redcarpet.new("Hello World!")
    puts markdown.to_html
    ```

```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

#### 코드블록 클래스(Code block class) (MPE 확장 기능)

코드 블록에 `class`를 설정할 수 있다.

코드 블록에 `class1 class2`를 추가한 예시:

    ```javascript {.class1 .class}
    function add(x, y) {
      return x + y
    }
    ```

##### 줄 번호(line-numbers)

코드 블록에 대해 `line-numbers` 클래스를 추가해 라인 번호를 활성화할 수 있다.

예시:

````markdown
```javascript {.line-numbers}
function add(x, y) {
  return x + y;
}
```
````

![screen shot 2017-07-14 at 1 20 27 am](https://user-images.githubusercontent.com/1908863/28200587-a8582b0a-6832-11e7-83a7-6c3bb011322f.png)

##### 행 강조(highlighting rows)

`highlight` 특성을 추가하여 행을 강조할 수 있다.

````markdown
```javascript {highlight=10}
```

```javascript {highlight=10-20}
```

```javascript {highlight=[1-10,15,20-22]}
```
````

### 작업 목록(Task lists)

```markdown
- [x] @mentions, #refs, [links](), **formatting**, 및 <del>tags</del> 지원
- [x] 목록 구문 필요 (정렬되거나 정렬되지 않은 목록 둘 다 지원됨)
- [x] 완료된 품목
- [ ] 완료되지 않은 품목
```

### 테이블(Tables)

단어 목록을 조합하여 하이픈 `-`(첫 번째 행에 대해)으로 나눈 다음 각 열을 파이프 `|`로 구분하여 테이블을 만들 수 있다.

<!-- prettier-ignore -->
```markdown
첫 번째 머리글 | 두 번째 머리글
------------ | -------------
셀 1의 내용 | 셀 2의 내용
첫 번째 열의 내용 | 두 번째 열의 내용
```

## 확장 구문(Extended syntax)

### 테이블

> 확장 설정의 `enableExtendedTableSyntax`을 활성화시켜야 사용할 수 있다.

![screen shot 2017-07-15 at 8 16 45 pm](https://user-images.githubusercontent.com/1908863/28243710-945e3004-699a-11e7-9a5f-d74f6c944c3b.png)

### 이모티콘 & 폰트어썸(Emoji & Font-Awesome)

> `markdown-it parser`에서만 사용 가능하며 `pandoc parser`에는 사용할 수 없다.  
> 기본적으로 활성화되어 있으며 패키지 설정에서 비활성화시킬 수 있다.

```
:smile:
:fa-car:
```

### 위첨자(Superscript)

```markdown
30^th^
```

### 아래첨자(Subscript)

```markdown
H~2~O
```

### 각주(Footnotes)

```markdown
내용 [^1]

[^1]: 안녕! 나는 각주야.
```

### 약어(Abbreviation)

```
*[HTML]: Hyper Text Markup Language
*[W3C]: World Wide Web Consortium
The HTML specification
is maintained by the W3C.
```

### 표시(Mark)

```markdown
==marked==
```

### 비평가마크업(CriticMarkup)

CriticMarkup은 기본적으로 **비활성화**되어 있지만, 패키지 설정에서 사용하도록 설정할 수 있다.
CriticMarkup에 대한 자세한 내용은 [CriticMarkup 사용 설명서](https://criticmarkup.com/users-guide.php) 에서 찾아볼 수 있다.

Critic 표시의 5가지 유형:

- 추가 `{++ ++}`
- 삭제 `{-- --}`
- 대체 `{~~ ~> ~~}`
- 주석 `{>> <<}`
- 강조 `{== ==}{>> <<}`

> CriticMarkup은 markdown-it parser에서만 작동하며 pandoc parser에서는 작동하지 않는다.

### 훈계(Admonition)

```
!!! 참고. Admonition 제목
    Admonition 내용
```

> 자세한 내용은 [Admonition](https://squidfunk.github.io/mkdocs-material/reference/admonitions/) 에서 확인할 수 있다.

### 위키링크(Wikilinks)

> vscode-mpe 0.8.25 / crossnote 0.9.23 부터 사용 가능. Obsidian 스타일의 노트 링크.

```markdown
[[Note]] <!-- Note 로 링크 (기본적으로 Note.md 로 해석) -->
[[Note|표시 텍스트]] <!-- 표시 텍스트를 지정한 링크 -->
[[Note#Heading]] <!-- Note 안의 특정 제목으로 링크 -->
[[Note^block-id]] <!-- Note 안의 특정 ^block-id 로 링크 -->
[[Note#Heading^block-id]] <!-- 제목 + 블록 참조 결합 -->
[[#Heading]] <!-- 현재 노트의 제목으로 링크 -->
[[^block-id]] <!-- 현재 노트의 블록으로 링크 -->
```

미리보기에서 위키링크를 클릭하여 이동할 수 있다. 편집기에서는 alt+클릭(macOS 에서는 Ctrl+클릭)으로 링크를 따라간다. 위키링크 위에 마우스를 올리면 대상 내용(파일 시작 부분, 제목 섹션, 또는 블록 본문 — 링크가 가리키는 위치에 따라)의 미리보기가 표시된다.

`[[NewNote]]` 를 클릭했을 때 `NewNote.md` 가 아직 존재하지 않으면, `# NewNote` 골격으로 파일이 자동 생성되어 열린다 — Obsidian 의 "클릭하여 생성" 흐름과 동일하다.

설정:

- `enableWikiLinkSyntax` (기본값 `true`) — `[[...]]` 구문을 끈다. 파일의 임베드는 계속 동작한다.
- `wikiLinkResolution` (기본값 `relative`) — 폴더 이름을 쓰지 않은 링크를 어디에서 찾는가: 현재 노트 옆(`relative`), 워크스페이스 어디에서든 가장 짧은 경로로(`shortest`), 또는 워크스페이스 루트를 기준으로(`absolute`). `/` 로 시작하는 링크는 항상 루트에서 시작한다.
- `wikiLinkTargetFileExtension` (기본값 `.md`) — 링크에 확장자가 없을 때 추가되는 확장자. `.md` 가 아닌 노트북에서는 `.markdown` / `.mdx` / `.qmd` 등으로 설정한다.
- `useGitHubStylePipedLink` (기본값 `false`) — `true` 일 때 순서는 `[[display|link]]` (GitHub 스타일); `false` 일 때 `[[link|display]]` (Obsidian / Wikipedia 스타일).
- `wikiLinkTargetFileNameChangeCase` (기본값 `none`) — 링크가 이름 짓는 파일 이름의 대소문자를 바꾼다. 예를 들어 `kebabCase`.

모두 [설정](ko-kr/settings.md)에 설명되어 있다.

### 노트 임베드(`![[…]]`)

`!` 접두사를 붙이면 대상 내용을 그 자리에 임베드한다:

```markdown
![[Note]] <!-- 노트 전체 임베드 -->
![[Note#Heading]] <!-- 해당 제목 섹션만 임베드 -->
![[Note^block-id]] <!-- 해당 블록만 임베드 -->
![[Note|표시할 제목]] <!-- 노트를 임베드한다. 이미지라면 제목은 alt 텍스트가 된다 -->
![[image.png]] <!-- 일반 이미지 임베드 (모든 이미지 확장자) -->
```

임베드는 최대 3 단계까지 중첩될 수 있다 — 자기 자신을 임베드하는 노트는 거기서 멈추고, 미리보기는 경고를 표시한다. `[[Note]]` 링크와 `![[Note]]` 임베드는 `Note` 의 [백링크](ko-kr/backlinks-and-graph.md)이기도 하다.

### 블록 참조(`^block-id`)

문단이나 목록 항목의 끝에 `^block-id` 를 붙여 참조 가능한 블록으로 표시한다:

```markdown
이 문단은 참조될 수 있다. ^my-block

- 목록 항목도 가능하다. ^another-block
```

워크스페이스 어디서나 참조할 수 있다:

```markdown
[[Note^my-block]] 참조, 또는 임베드: ![[Note^my-block]]
```

명령 `Markdown Preview Enhanced: Copy Block Reference` (명령 팔레트)는 커서가 있는 문단에 `^id` 를 생성(또는 기존 것을 재사용)하고, 붙여넣기 가능한 `[[Note#^id]]` 링크를 클립보드에 복사한다.

### 태그(Tags)

본문 텍스트에서의 `#tag-name` 구문:

```markdown
이 생각에는 #important 와 #project/q1 태그가 붙어 있다.
```

- `/` 를 통한 **중첩 태그**: `#parent/child`, 더 깊은 단계도 (`#a/b/c`).
- 줄이 `#` 만으로 시작할 때는 태그가 작동하지 않는다 (그래서 `# Heading`, `## Heading` 등은 그대로 동작한다).
- 미리보기에서 태그를 클릭하면 해당 태그를 언급하는 모든 노트를 나열하는 Quick Pick 이 열린다.
- 설정 `enableTagSyntax` (기본값 `true`) 로 기능을 켜고 끌 수 있다.

## 참조 사항(References)

- [Mastering Markdown](https://guides.github.com/features/mastering-markdown/)
- [Daring Fireball: Markdown Basics](https://daringfireball.net/projects/markdown/basics)

[➔ 백링크와 그래프 뷰](ko-kr/backlinks-and-graph.md)
