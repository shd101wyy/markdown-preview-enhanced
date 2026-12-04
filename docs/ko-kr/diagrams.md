# 다이어그램

**Markdown Preview Enhanced** 는 `flow charts`, `sequence diagrams`, `mermaid`, `pele`, `PlantUML`, `WaveDrom`, `Bitfield`, `GraphViz`, `Vega & Vega-lite`, `D2`, `TikZ`, `WebSequenceDiagrams`, `Kroki` 다이어그램 렌더링을 지원한다. 또한 [Code Chunk](ko-kr/code-chunk.md) 를 사용하여 `Python Matplotlib`, `Plotly` 및 각종 그래프와 다이어그램을 렌더링할 수도 있다.

다이어그램은 자신의 언어 이름이 붙은 펜스 코드 블록 안에 쓴다. 언어 뒤의 중괄호 안 [속성](#속성)이 그리는 방식을 바꾼다. 내보내기에서 다이어그램이 어떻게 나오는지는 이 페이지의 끝에 설명되어 있다.

## Mermaid

Markdown Preview Enhanced는 [mermaid](https://github.com/knsv/mermaid) 를 사용하여 flow chart, sequence diagram, class diagram, state diagram, gantt chart 등을 렌더링한다.

- `mermaid` 표기법의 코드 블록은 [mermaid](https://github.com/knsv/mermaid) 에 의해 렌더링된다.
- 다이어그램과 그 만드는 방법에 대한 자세한 내용은 [mermaid doc](https://mermaid.js.org/intro/) 을 참조하기 바란다.
  ![screen shot 2017-06-05 at 8 04 58 pm](https://cloud.githubusercontent.com/assets/1908863/26809423/42afb410-4a2a-11e7-8a18-57e7c67caa9f.png)

다이어그램의 테마는 `mermaidTheme` 설정에서 온다: `default`, `dark`, `forest`, `neutral`, `null`.

더 바꾸려면 [config.js](ko-kr/config.md) 스크립트에 `mermaidConfig` 객체를 추가한다. 이 객체는 `mermaid.initialize` 에 전달되며, 그 안의 `theme` 은 `mermaidTheme` 설정보다 앞선다:

```javascript
({
  mermaidConfig: {
    theme: "base",
    themeVariables: {
      primaryColor: "#ffe8a3",
    },
  },
});
```

또한 head.html(`Markdown Preview Enhanced: Customize Preview Html Head (Global)` 또는 `(Workspace)` 명령으로 열리는)에 아이콘 로고를 등록할 수도 있다. 이 스크립트는 `enablePreviewScripts` 설정이 켜져 있을 때만 실행된다:

```html
<script type="text/javascript">
  const configureMermaidIconPacks = () => {
    window["mermaid"].registerIconPacks([
      {
        name: "logos",
        loader: () =>
          fetch(
            "https://unpkg.com/@iconify-json/logos/icons.json",
          ).then((res) => res.json()),
      },
    ]);
  };

  if (document.readyState !== "loading") {
    configureMermaidIconPacks();
  } else {
    document.addEventListener("DOMContentLoaded", () => {
      configureMermaidIconPacks();
    });
  }
</script>
```

## Pele

`pele` 코드 블록은 같은 Mermaid 문법을 담지만, mermaid.js 대신 [pele](https://pele.run) 이 그린다. Pele는 Mermaid 문법의 작고 빠른 렌더러이며, Mermaid가 가진 모든 다이어그램 타입을 지원한다.

````markdown
```pele
flowchart LR
  A[Write] --> B[Preview] --> C[Export]
```
````

- 다이어그램은 페이지의 나머지 부분과 함께 한 번에 그려지며, 페이지가 라이트인지 다크인지에 따라 페이지에서 색을 가져온다.
- 콜론 펜스(`:::pele`)와 import(`@import "diagram.pele"`, [외부 파일 가져오기](ko-kr/file-imports.md) 참조)도 동작한다.
- `{code_block=true}` 는 다이어그램 대신 소스를 보여준다.
- 미리보기 스타일에서 지정한 `--pele-*` 변수가 다이어그램의 스타일을 다시 정한다. 예를 들어 [style.less](ko-kr/customize-css.md) 에서:

```less
:root {
  --pele-accent: #e0820c;
  --pele-border: #e0820c;
}
```

- 그릴 수 없는 다이어그램은 줄을 밝히며 오류를 텍스트로 보여준다.

Pele는 미리보기, [crossnote 서버와 스탠드얼론 위키](ko-kr/serve-and-wiki.md), 프레젠테이션, HTML 내보내기, Chrome PDF 내보내기에서 동작한다. pandoc 내보내기와 Markdown 내보내기에서는 이미지가 된다.

## PlantUML

Markdown Preview Enhanced는 [PlantUML](https://plantuml.com/) 을 사용하여 여러 유형의 그래프를 만든다.

- `puml` 또는 `plantuml` 표기법의 코드 블록은 [PlantUML](https://plantuml.com/) 에 의해 렌더링된다.
- 모든 종류의 다이어그램을 생성하려면 [Graphviz](https://www.graphviz.org/) (필수는 아님)를 설치할 수 있다.
- 확장에는 `plantuml.jar` 가 포함되어 있지 않다. `plantumlJarPath` 를 `plantuml.jar` 의 경로([다운로드](https://plantuml.com/download))로 설정하면 된다 — 이에는 **Java**가 필요하다 — 또는 `plantumlServer` 를 PlantUML 서버, 예를 들어 `https://kroki.io/plantuml/svg/` 로 설정한다. 웹용 VS Code에서는 서버만 사용할 수 있다.

![screen shot 2017-06-05 at 8 05 55 pm](https://cloud.githubusercontent.com/assets/1908863/26809436/65414084-4a2a-11e7-91ee-7b03b0496513.png)

만약 `@start...` 가 없으면 `@startuml ... @enduml` 이 자동으로 삽입된다.

## WaveDrom

Markdown Preview Enhanced는 [WaveDrom](https://wavedrom.com/) 을 사용하여 digital timing diagram을 만든다.

- `wavedrom` 표기법의 코드 블록은 [WaveDrom](https://github.com/drom/wavedrom) 에 의해 렌더링된다.

![screen shot 2017-06-05 at 8 07 30 pm](https://cloud.githubusercontent.com/assets/1908863/26809462/9dc3eb96-4a2a-11e7-90e7-ad6bcb8dbdb1.png)

[Bitfield](https://github.com/wavedrom/bitfield) 다이어그램도 지원됩니다. 언어 식별자로 `bitfield` 또는 `bit-field` 를 사용하십시오.

## GraphViz

Markdown Preview Enhanced는 [Viz.js](https://github.com/mdaines/viz.js) 를 사용하여 [dot language](https://tinyurl.com/kjoouup) diagram을 렌더링한다.

- `viz` 또는 `dot` 표기법의 코드 블록은 [Viz.js](https://github.com/mdaines/viz.js) 에 의해 렌더링된다.
- `{engine="..."}` 을 지정하여 엔진을 선택할 수 있다. `circo`, `dot`, `neato`, `osage`, `twopi` 엔진이 지원된다. 기본 엔진은 `dot` 이다.

![screen shot 2018-03-18 at 3 18 17 pm](https://user-images.githubusercontent.com/1908863/37570596-a565306e-2abf-11e8-8904-d73306f675ec.png)

## D2

Markdown Preview Enhanced는 [D2](https://d2lang.com/)를 사용하여 다이어그램을 렌더링합니다. D2는 텍스트를 다이어그램으로 변환하는 선언형 다이어그래밍 언어입니다.

- [D2](https://d2lang.com/)가 설치되어 `PATH`에 있어야 합니다(또는 설정에서 `d2Path`로 구성 가능).
- `d2` 표기법의 코드 블록은 [D2](https://d2lang.com/)에 의해 렌더링됩니다.
- 전체 구문 참조는 [D2 문서](https://d2lang.com/tour/intro/)를 확인하세요.

코드 블록별로 레이아웃 엔진, 테마 및 스케치 스타일을 재정의할 수 있습니다:
![d2-test](https://github.com/user-attachments/assets/809cc0e7-e7a0-4637-9a4d-3992edab725d)

| 속성     | 설명                                                           | 기본값  |
| -------- | -------------------------------------------------------------- | ------- |
| `layout` | 레이아웃 엔진: `dagre`, `elk`, `tala`                          | `dagre` |
| `theme`  | 테마 ID 번호 ([D2 테마](https://d2lang.com/tour/themes/) 참조) | `0`     |
| `sketch` | 손그림/스케치 스타일로 렌더링                                  | `false` |

전역 기본값은 [패키지 설정](ko-kr/usages.md?id=패키지-설정)에서 구성할 수 있습니다:

| 설정       | 설명                  | 기본값  |
| ---------- | --------------------- | ------- |
| `d2Path`   | `d2` 실행 파일의 경로 | `d2`    |
| `d2Layout` | 기본 레이아웃 엔진    | `dagre` |
| `d2Theme`  | 기본 테마 ID          | `0`     |
| `d2Sketch` | 기본 스케치 모드      | `false` |

> **참고:** D2 렌더링을 위해서는 머신에 `d2` CLI가 설치되어 있어야 합니다. 찾을 수 없는 경우 코드 블록이 일반 텍스트로 표시됩니다. 설치 안내는 [D2 설치 가이드](https://d2lang.com/tour/install/)를 참조하세요. D2는 웹용 VS Code에서는 사용할 수 없습니다.

## TikZ

Markdown Preview Enhanced는 `tikz` 펜스 코드 블록을 통해 [TikZ](https://tikz.dev/) 다이어그램 렌더링을 지원합니다.

- Node.js(데스크톱 VS Code): [node-tikzjax](https://github.com/prinsss/node-tikzjax)를 사용하여 서버 측에서 TikZ를 SVG로 렌더링하며 캐싱합니다.
- 웹(VS Code 웹 확장) 및 HTML 내보내기: [tikzjax.com](https://tikzjax.com)을 통한 클라이언트 측 렌더링으로 폴백합니다.
- 코드에 `\begin{document}...\end{document}`가 없으면 자동으로 추가됩니다.
- 기본 TeX 패키지를 자동 로드: `amsmath`, `amssymb`, `amsfonts`, `amstext`, `array`.
- 특수 패키지를 자동 감지 및 로드: `tikz-cd`(`\begin{tikzcd}` 용), `pgfplots`(`\begin{axis}` 용), `circuitikz`(`\begin{circuitikz}` 용), `chemfig`(`\chemfig` 용), `tikz-3dplot`(`\tdplotsetmaincoords` 용).

펜스 정보 문자열에서 지원하는 블록별 옵션:

| 옵션                                | 설명                            | 허용 값            |
| ----------------------------------- | ------------------------------- | ------------------ |
| `texPackages` / `tex_packages`      | 추가로 로드할 TeX 패키지        | 쉼표로 구분된 목록 |
| `tikzLibraries` / `tikz_libraries`  | 로드할 TikZ 라이브러리          | 쉼표로 구분된 목록 |
| `addToPreamble` / `add_to_preamble` | 전문에 추가할 사용자 LaTeX 코드 | LaTeX 문자열       |
| `showConsole` / `show_console`      | 콘솔 출력 표시                  | `true` / `false`   |
| `embedFontCss` / `embed_font_css`   | 폰트 CSS 포함                   | `true` / `false`   |
| `fontCssUrl` / `font_css_url`       | 사용자 정의 폰트 CSS URL        | URL 문자열         |

> **참고:** TikZ 렌더링은 클라이언트 측 렌더링(tikzjax.com)을 위해 네트워크 액세스가 필요합니다. node-tikzjax를 사용한 서버 측 렌더링은 초기 설정 후 오프라인에서도 작동합니다.

## WebSequenceDiagrams

Markdown Preview Enhanced는 `wsd` 펜스 코드 블록을 통해 [WebSequenceDiagrams](https://www.websequencediagrams.com/) 렌더링을 지원합니다.

- `wsd` 표기법의 코드 블록은 [WebSequenceDiagrams](https://www.websequencediagrams.com/)에 의해 렌더링됩니다.
- `style` 속성이 다이어그램의 모양을 고릅니다: `default`, `modern-blue`, `napkin`. 예: `wsd {style="napkin"}`.
- `webSequenceDiagramsApiKey` 와 `webSequenceDiagramsServer` 설정은 [패키지 설정](ko-kr/usages.md?id=패키지-설정)에 있습니다. 넓은 다이어그램에는 API 키가 필요합니다.

> **참고:** WebSequenceDiagrams 렌더링에는 websequencediagrams.com에 대한 네트워크 액세스가 필요합니다.

## Vega and Vega-lite

Markdown Preview Enhanced는 [vega](https://vega.github.io/vega/) 와 [vega-lite](https://vega.github.io/vega-lite/) **정적** 그래프를 지원한다.

- `vega` 표기법의 코드 블록은 [vega](https://vega.github.io/vega/) 에 의해 렌더링된다.
- `vega-lite` 표기법의 코드 블록은 [vega-lite](https://vega.github.io/vega-lite/) 에 의해 렌더링된다.
- `JSON` 및 `YAML` 입력이 모두 지원된다.
- 미리보기와 프레젠테이션에서 읽는 이가 다이어그램과 상호작용하려면 `{interactive=true}` 를 추가한다.

![screen shot 2017-07-28 at 7 59 58 am](https://user-images.githubusercontent.com/1908863/28718265-d023e1c2-736a-11e7-8678-a29704f3a23c.png)

`JSON` 또는 `YAML` 파일을 `vega` 다이어그램으로 [@import](ko-kr/file-imports.md) 할 수도 있다. 예:

```markdown
@import "your_vega_source.json" {as="vega"}
@import "your_vega_lite_source.json" {as="vega-lite"}
```

## Kroki

Markdown Preview Enhanced는 [Kroki](https://kroki.io/)를 지원하며 다양한 종류의 다이어그램을 지원합니다. 코드 블록 속성에서 `kroki=true` 또는 `kroki=DIAGRAM_TYPE`을 설정하여 활성화하세요.

````markdown
```blockdiag {kroki=true}
blockdiag {
  Kroki -> generates -> "Block diagrams";
  Kroki -> is -> "very easy!";

  Kroki [color = "greenyellow"];
  "Block diagrams" [color = "pink"];
  "very easy!" [color = "orange"];
}
```

```javascript {kroki="wavedrom"}
{
  signal: [
    { name: "clk", wave: "p.....|..." },
    {
      name: "Data",
      wave: "x.345x|=.x",
      data: ["head", "body", "tail", "data"],
    },
    { name: "Request", wave: "0.1..0|1.0" },
    {},
    { name: "Acknowledge", wave: "1.....|01." },
  ];
}
```
````

## CSV

`csv` 표기법의 코드 블록은 표로 렌더링됩니다. 첫 번째 행이 헤더가 됩니다.

````markdown
```csv
name,city,note
Ali,Lahore,"big, busy"
Sara,Karachi,42
```
````

- 값에 쉼표가 포함된 경우 큰따옴표로 묶으세요.
- 구분 기호는 자동으로 감지되므로 `;`로 구분된 데이터도 사용할 수 있습니다.
- 셀은 일반 텍스트로 표시되며, 셀 안의 HTML이나 Markdown은 렌더링되지 않습니다.
- CSV를 파싱할 수 없는 경우(예: 닫히지 않은 따옴표) 표 대신 오류가 표시됩니다.

`.csv` 파일을 표로 렌더링하려면 대신 [@import](ko-kr/file-imports.md)를 사용하세요.

## 속성

그래프를 렌더링하지 않고 코드 블록만 표시하려면 아래와 같이 `{code_block=true}` 를 추가한다:

    ```mermaid {code_block=true}
    // your mermaid code here
    ```

모든 다이어그램은 다음 속성을 받는다:

| 속성             | 설명                                                      |
| ---------------- | --------------------------------------------------------- |
| `code_block`     | `true` 는 다이어그램 대신 소스를 보여준다.                |
| `hide`           | `true` 는 소스를 숨기고 다이어그램만 표시한다.            |
| `output_first`   | `true` 는 다이어그램을 소스 앞에 놓는다.                  |
| `class`, `id`    | 다이어그램을 감싸는 요소에 쓰인다.                        |
| `align`, `width` | 다른 속성과 마찬가지로 다이어그램을 감싸는 요소에 쓰인다. |

예:

    ```puml {align="center"}
    a->b
    ```

이 경우 미리보기 중앙에 puml 다이어그램이 배치된다.

## 내보내기에서의 다이어그램

HTML 내보내기, [Chrome (Puppeteer) 내보내기](ko-kr/puppeteer.md), [스탠드얼론 위키](ko-kr/serve-and-wiki.md)는 모든 다이어그램을 그린다.

[pandoc](ko-kr/pandoc.md) 내보내기와 [GFM Markdown](ko-kr/markdown.md) 내보내기에서는 스크립트가 페이지에서 그리는 다이어그램이 PNG 이미지로 저장된다: `mermaid`, `pele`, `wavedrom`, `puml`과 `plantuml`, `viz`와 `dot`, `vega`, `vega-lite`. `d2`, `tikz`, `bitfield`, `wsd`, `csv`, Kroki는 거기서 코드 블록으로 남는다.

이미지는 front matter의 `markdown:` 블록에 있는 `image_dir` 폴더나, 패키지 설정에 정의된 `imageFolderPath` 에 저장된다. `{filename="your_file_name.png"}` 를 선언하여 내보낼 이미지의 파일 이름을 제어할 수 있다.

예:

    ```mermaid {filename="my_mermaid.png"}
    ...
    ```

> `mermaid` 와 `wavedrom` 은 [`@mermaid-js/mermaid-cli`](https://github.com/mermaid-js/mermaid-cli) 와 [`wavedrom-cli`](https://github.com/wavedrom/cli) 가 그리며, 이들은 `npx` 를 통해 실행되고 첫 내보내기 때 내려받아진다.
>
> [eBook](ko-kr/ebook.md) 내보내기에는 스크립트가 없다: `mermaid`, `pele`, `wavedrom`과 인터랙티브한 Vega 다이어그램은 빠져 있고, PlantUML, GraphViz, 정적 Vega 다이어그램은 그려진다.

[➔ 목차](ko-kr/toc.md)
