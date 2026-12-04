# 수식(Math)

**Markdown Preview Enhanced**는 [KaTeX](https://github.com/Khan/KaTeX) 또는 [MathJax](https://github.com/mathjax/MathJax)를 사용하여 수학 표현식을 렌더링한다.

KaTeX는 MathJax보다 빠르지만, MathJax에 비해 가지고 있는 기능 수가 부족하다. 자세한 내용은 [KaTeX 지원 기능/기호](https://khan.github.io/KaTeX/function-support.html) 에서 확인할 수 있다.

기본적으로:

- `$...$` 또는 `\(...\)` 내의 식은 인라인으로 렌더링된다.
- `$$...$$`, `\[...\]`, 또는 <code>```math</code>내의 식은 블록으로 렌더링된다.

![](https://cloud.githubusercontent.com/assets/1908863/14398210/0e408954-fda8-11e5-9eb4-562d7c0ca431.gif)

수식 렌더링 방법 선택 및 산술 구분 기호를 변경은 [패키지 설정 패널](ko-kr/usages.md?id=패키지-설정) 에서 확인할 수 있다.

MathJax와 KaTeX의 옵션은 [config.js](ko-kr/config.md) 스크립트에서 바뀐다: `mathjaxConfig` 는 MathJax에 전달되고, `katexConfig` 는 KaTeX에 전달된다. MathJax는 `mathjaxScriptSrc` 설정의 주소에서 불러온다.

[➔ Diagrams](ko-kr/diagrams.md)
