# Diagramas

**Markdown Preview Enhanced** suporta a renderização de diagramas `flow charts`, `sequence diagrams`, `mermaid`, `pele`, `PlantUML`, `WaveDrom`, `Bitfield`, `GraphViz`, `Vega & Vega-lite`, `D2`, `TikZ`, `WebSequenceDiagrams` e `Kroki`.
Você também pode renderizar `Python Matplotlib`, `Plotly` e todos os tipos de outros gráficos e diagramas usando [Code Chunk](code-chunk.md).

Um diagrama é escrito em um bloco de código delimitado cuja linguagem o nomeia. [Atributos](#atributos) entre chaves após a linguagem alteram como ele é desenhado. Como um diagrama sai em uma exportação está descrito no final desta página.

## Mermaid

Markdown Preview Enhanced usa [mermaid](https://github.com/knsv/mermaid) para renderizar fluxogramas, diagramas de sequência, diagramas de classe, diagramas de estado, gráficos de gantt e mais.

- Blocos de código com notação `mermaid` serão renderizados pelo [mermaid](https://github.com/knsv/mermaid).
- Consulte a [documentação do mermaid](https://mermaid.js.org/intro/) para mais informações sobre os diagramas e como criá-los.
  ![screen shot 2017-06-05 at 8 04 58 pm](https://cloud.githubusercontent.com/assets/1908863/26809423/42afb410-4a2a-11e7-8a18-57e7c67caa9f.png)

O tema dos diagramas vem da configuração `mermaidTheme`: `default`, `dark`, `forest`, `neutral` ou `null`.

Para mudar mais, adicione um objeto `mermaidConfig` ao script [config.js](config.md). Ele é dado ao `mermaid.initialize`, e um `theme` nele vem antes da configuração `mermaidTheme`:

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

Você também pode registrar logotipos de ícones no head.html (aberto via comando `Markdown Preview Enhanced: Customize Preview Html Head (Global)` ou `(Workspace)`). O script só é executado quando a configuração `enablePreviewScripts` está ativada:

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

Um bloco de código `pele` contém a mesma sintaxe Mermaid, mas é desenhado pelo [pele](https://pele.run) em vez do mermaid.js. Pele é um renderizador pequeno e rápido de sintaxe Mermaid; ele suporta todos os tipos de diagrama que o Mermaid tem.

````markdown
```pele
flowchart LR
  A[Write] --> B[Preview] --> C[Export]
```
````

- Um diagrama é desenhado de uma vez, com o resto da página, e toma suas cores da página, clara ou escura.
- Um fence com dois-pontos (`:::pele`) e um import (`@import "diagram.pele"`, veja [Importar Arquivos](file-imports.md)) também funcionam.
- `{code_block=true}` mostra o código-fonte em vez do diagrama.
- Uma variável `--pele-*` definida no estilo da visualização reestiliza os diagramas, por exemplo no [style.less](customize-css.md):

```less
:root {
  --pele-accent: #e0820c;
  --pele-border: #e0820c;
}
```

- Um diagrama que não pode ser desenhado mostra seu erro como texto, nomeando a linha.

Pele funciona na visualização, no [servidor crossnote e na wiki standalone](serve-and-wiki.md), nas apresentações, na exportação HTML e na exportação PDF pelo Chrome. Na exportação pandoc e Markdown ele se torna uma imagem.

## PlantUML

Markdown Preview Enhanced usa [PlantUML](https://plantuml.com/) para criar vários tipos de gráficos.

- Blocos de código com notação `puml` ou `plantuml` serão renderizados pelo [PlantUML](https://plantuml.com/).
- Você pode instalar o [Graphviz](https://www.graphviz.org/) (opcional) para gerar todos os tipos de diagrama.
- Nenhum `plantuml.jar` vem com a extensão. Ou defina `plantumlJarPath` com o caminho de `plantuml.jar` ([download](https://plantuml.com/download)); para isso o **Java** é necessário — ou defina `plantumlServer` com um servidor PlantUML, por exemplo `https://kroki.io/plantuml/svg/`. O VS Code para a Web só pode usar o servidor.

![screen shot 2017-06-05 at 8 05 55 pm](https://cloud.githubusercontent.com/assets/1908863/26809436/65414084-4a2a-11e7-91ee-7b03b0496513.png)

Se `@start...` não for encontrado, então `@startuml ... @enduml` será inserido automaticamente.

## WaveDrom

Markdown Preview Enhanced usa [WaveDrom](https://wavedrom.com/) para criar diagramas de temporização digital.

- Blocos de código com notação `wavedrom` serão renderizados pelo [WaveDrom](https://github.com/drom/wavedrom).

![screen shot 2017-06-05 at 8 07 30 pm](https://cloud.githubusercontent.com/assets/1908863/26809462/9dc3eb96-4a2a-11e7-90e7-ad6bcb8dbdb1.png)

Diagramas [Bitfield](https://github.com/wavedrom/bitfield) também são suportados. Use `bitfield` ou `bit-field` como identificador de linguagem.

## GraphViz

Markdown Preview Enhanced usa [Viz.js](https://github.com/mdaines/viz.js) para renderizar diagramas em [linguagem dot](https://tinyurl.com/kjoouup).

- Blocos de código com notação `viz` ou `dot` serão renderizados pelo [Viz.js](https://github.com/mdaines/viz.js).
- Você pode escolher diferentes mecanismos especificando `{engine="..."}`. Os mecanismos `circo`, `dot`, `neato`, `osage` ou `twopi` são suportados. O mecanismo padrão é `dot`.

![screen shot 2018-03-18 at 3 18 17 pm](https://user-images.githubusercontent.com/1908863/37570596-a565306e-2abf-11e8-8904-d73306f675ec.png)

## D2

Markdown Preview Enhanced usa [D2](https://d2lang.com/) para renderizar diagramas. D2 é uma linguagem de diagramação declarativa que transforma texto em diagramas.

- [D2](https://d2lang.com/) deve estar instalado e disponível no seu `PATH` (ou configurado via `d2Path` nas configurações).
- Blocos de código com notação `d2` serão renderizados pelo [D2](https://d2lang.com/).
- Consulte a [documentação do D2](https://d2lang.com/tour/intro/) para a referência completa da sintaxe.

Você pode substituir o mecanismo de layout, tema e estilo de rascunho por bloco de código:
![d2-test](https://github.com/user-attachments/assets/809cc0e7-e7a0-4637-9a4d-3992edab725d)

| Atributo | Descrição                                                               | Padrão  |
| -------- | ----------------------------------------------------------------------- | ------- |
| `layout` | Mecanismo de layout: `dagre`, `elk`, `tala`                             | `dagre` |
| `theme`  | Número do ID do tema (veja [temas D2](https://d2lang.com/tour/themes/)) | `0`     |
| `sketch` | Renderizar em estilo desenhado à mão / rascunho                         | `false` |

Os padrões globais podem ser configurados nas [configurações do pacote](usages.md?id=configurações-do-pacote):

| Configuração | Descrição                      | Padrão  |
| ------------ | ------------------------------ | ------- |
| `d2Path`     | Caminho para o executável `d2` | `d2`    |
| `d2Layout`   | Mecanismo de layout padrão     | `dagre` |
| `d2Theme`    | ID do tema padrão              | `0`     |
| `d2Sketch`   | Modo rascunho padrão           | `false` |

> **Nota:** A renderização de D2 requer que a CLI `d2` esteja instalada em sua máquina. Se não for encontrada, o bloco de código será exibido como texto simples. Consulte o [guia de instalação do D2](https://d2lang.com/tour/install/) para obter instruções. O D2 não está disponível no VS Code para a Web.

## TikZ

Markdown Preview Enhanced suporta a renderização de diagramas [TikZ](https://tikz.dev/) através de blocos de código delimitados por `tikz`.

- No Node.js (VS Code desktop): renderiza TikZ para SVG no lado do servidor usando [node-tikzjax](https://github.com/prinsss/node-tikzjax), com cache.
- Na web (extensão web do VS Code) e exportação HTML: recorre à renderização no lado do cliente via [tikzjax.com](https://tikzjax.com).
- Se `\begin{document}...\end{document}` não estiver presente, é adicionado automaticamente.
- Carrega automaticamente os pacotes TeX base: `amsmath`, `amssymb`, `amsfonts`, `amstext`, `array`.
- Detecta e carrega automaticamente pacotes especializados: `tikz-cd` (para `\begin{tikzcd}`), `pgfplots` (para `\begin{axis}`), `circuitikz` (para `\begin{circuitikz}`), `chemfig` (para `\chemfig`), `tikz-3dplot` (para `\tdplotsetmaincoords`).

Opções por bloco suportadas na string de informação do delimitador:

| Opção                               | Descrição                                              | Valores aceitos             |
| ----------------------------------- | ------------------------------------------------------ | --------------------------- |
| `texPackages` / `tex_packages`      | Pacotes TeX adicionais para carregar                   | Lista separada por vírgulas |
| `tikzLibraries` / `tikz_libraries`  | Bibliotecas TikZ para carregar                         | Lista separada por vírgulas |
| `addToPreamble` / `add_to_preamble` | Código LaTeX personalizado para adicionar ao preâmbulo | String LaTeX                |
| `showConsole` / `show_console`      | Mostrar a saída do console                             | `true` / `false`            |
| `embedFontCss` / `embed_font_css`   | Incorporar CSS de fonte                                | `true` / `false`            |
| `fontCssUrl` / `font_css_url`       | URL personalizada do CSS de fonte                      | String URL                  |

> **Nota:** A renderização TikZ requer acesso à rede para renderização no lado do cliente (tikzjax.com). A renderização no lado do servidor com node-tikzjax funciona offline após a configuração inicial.

## WebSequenceDiagrams

Markdown Preview Enhanced suporta a renderização de [WebSequenceDiagrams](https://www.websequencediagrams.com/) através de blocos de código delimitados por `wsd`.

- Blocos de código com notação `wsd` serão renderizados pelo [WebSequenceDiagrams](https://www.websequencediagrams.com/).
- O atributo `style` escolhe a aparência do diagrama: `default`, `modern-blue` ou `napkin`, por exemplo `wsd {style="napkin"}`.
- As configurações `webSequenceDiagramsApiKey` e `webSequenceDiagramsServer` são encontradas nas [configurações do pacote](usages.md?id=configurações-do-pacote). Uma chave de API é necessária para diagramas largos.

> **Nota:** A renderização do WebSequenceDiagrams requer acesso à rede a websequencediagrams.com.

## Vega e Vega-lite

Markdown Preview Enhanced suporta diagramas **estáticos** [vega](https://vega.github.io/vega/) e [vega-lite](https://vega.github.io/vega-lite/).

- Blocos de código com notação `vega` serão renderizados pelo [vega](https://vega.github.io/vega/).
- Blocos de código com notação `vega-lite` serão renderizados pelo [vega-lite](https://vega.github.io/vega-lite/).
- Entradas `JSON` e `YAML` são suportadas.
- Adicione `{interactive=true}` para permitir que o leitor interaja com o diagrama na visualização e nas apresentações.

![screen shot 2017-07-28 at 7 59 58 am](https://user-images.githubusercontent.com/1908863/28718265-d023e1c2-736a-11e7-8678-a29704f3a23c.png)

Você também pode [@import](file-imports.md) um arquivo `JSON` ou `YAML` como diagrama `vega`, por exemplo:

```markdown
@import "your_vega_source.json" {as="vega"}
@import "your_vega_lite_source.json" {as="vega-lite"}
```

## Kroki

Markdown Preview Enhanced suporta [Kroki](https://kroki.io/), que suporta diferentes tipos de diagramas. Simplesmente defina `kroki=true` ou `kroki=DIAGRAM_TYPE` nos atributos do bloco de código para habilitá-lo.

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

O bloco de código com a notação `csv` será renderizado como uma tabela. A primeira linha é o cabeçalho.

````markdown
```csv
name,city,note
Ali,Lahore,"big, busy"
Sara,Karachi,42
```
````

- Coloque um valor entre aspas duplas se ele contiver uma vírgula.
- O delimitador é detectado automaticamente, então dados separados por `;` também funcionam.
- As células são exibidas como texto simples: o HTML ou o Markdown dentro de uma célula não é renderizado.
- Se o CSV não puder ser analisado, por exemplo por causa de uma aspa não fechada, o erro é exibido no lugar da tabela.

Para renderizar um arquivo `.csv` como tabela, use [@import](file-imports.md) em vez disso.

## Atributos

Se você não quiser renderizar gráficos, mas apenas exibir o bloco de código, você pode adicionar `{code_block=true}` como abaixo:

    ```mermaid {code_block=true}
    // seu código mermaid aqui
    ```

Todo diagrama aceita estes atributos:

| Atributo         | Descrição                                                                    |
| ---------------- | ---------------------------------------------------------------------------- |
| `code_block`     | `true` mostra o código-fonte em vez do diagrama.                             |
| `hide`           | `true` oculta o código-fonte; apenas o diagrama é exibido.                   |
| `output_first`   | `true` coloca o diagrama antes do código-fonte.                              |
| `class`, `id`    | São escritos no elemento ao redor do diagrama.                               |
| `align`, `width` | São escritos no elemento ao redor do diagrama, como qualquer outro atributo. |

Por exemplo:

    ```puml {align="center"}
    a->b
    ```

irá colocar o diagrama puml no centro da visualização.

## Diagramas nas exportações

A exportação HTML, a [exportação Chrome (Puppeteer)](puppeteer.md) e a [wiki standalone](serve-and-wiki.md) desenham todos os diagramas.

Na exportação [pandoc](pandoc.md) e na exportação [GFM Markdown](markdown.md), os diagramas que um script desenha na página são salvos como imagens PNG: `mermaid`, `pele`, `wavedrom`, `puml` e `plantuml`, `viz` e `dot`, `vega`, `vega-lite`. `d2`, `tikz`, `bitfield`, `wsd`, `csv` e Kroki permanecem como blocos de código ali.

As imagens são salvas na pasta `image_dir` do bloco `markdown:` do front matter, ou no `imageFolderPath` definido nas configurações do pacote.
Você pode controlar o nome do arquivo da imagem exportada declarando `{filename="your_file_name.png"}`.

Por exemplo:

    ```mermaid {filename="my_mermaid.png"}
    ...
    ```

> `mermaid` e `wavedrom` são desenhados pelo [`@mermaid-js/mermaid-cli`](https://github.com/mermaid-js/mermaid-cli) e pelo [`wavedrom-cli`](https://github.com/wavedrom/cli), que são executados via `npx` e baixados na primeira exportação.
>
> A exportação [eBook](ebook.md) não tem scripts: `mermaid`, `pele`, `wavedrom` e um diagrama Vega interativo estão ausentes lá, enquanto PlantUML, GraphViz e um diagrama Vega estático são desenhados.

[➔ TOC](toc.md)
