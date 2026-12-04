# Diagrams

**Markdown Preview Enhanced** supports rendering `flow charts`, `sequence diagrams`, `mermaid`, `pele`, `PlantUML`, `WaveDrom`, `Bitfield`, `GraphViz`, `Vega & Vega-lite`, `D2`, `TikZ`, `WebSequenceDiagrams` and `Kroki` diagrams.
You can also render `Python Matplotlib`, `Plotly` and all sorts of other graphs and diagrams by using [Code Chunk](code-chunk.md).

A diagram is written in a fenced code block whose language names it. [Attributes](#attributes) in braces after the language change how it is drawn. How a diagram comes out in an export is described at the end of this page.

## Mermaid

Markdown Preview Enhanced uses [mermaid](https://github.com/knsv/mermaid) to render flow charts, sequence diagrams, class diagrams, state diagrams, gantt charts, and more.

- code block with `mermaid` notation will be rendered by [mermaid](https://github.com/knsv/mermaid).
- check [mermaid doc](https://mermaid.js.org/intro/) for more information about the diagrams and how to create them
  ![screen shot 2017-06-05 at 8 04 58 pm](https://cloud.githubusercontent.com/assets/1908863/26809423/42afb410-4a2a-11e7-8a18-57e7c67caa9f.png)

The theme of the diagrams comes from the setting `mermaidTheme`: `default`, `dark`, `forest`, `neutral` or `null`.

To change more, add a `mermaidConfig` object to the [config.js](config.md) script. It is given to `mermaid.initialize`, and a `theme` in it comes before the setting `mermaidTheme`:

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

You can also register icon logos in head.html (opened via `Markdown Preview Enhanced: Customize Preview Html Head (Global)` or `(Workspace)` command). The script runs only when the setting `enablePreviewScripts` is on:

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

A `pele` code block holds the same Mermaid syntax, but is drawn by [pele](https://pele.run) instead of mermaid.js. Pele is a small and fast renderer of Mermaid syntax; it supports every diagram type that Mermaid has.

````markdown
```pele
flowchart LR
  A[Write] --> B[Preview] --> C[Export]
```
````

- A diagram is drawn at once, with the rest of the page, and takes its colors from the page, light or dark.
- A colon fence (`:::pele`) and an import (`@import "diagram.pele"`, see [File Imports](file-imports.md)) work too.
- `{code_block=true}` shows the source instead of the diagram.
- A `--pele-*` variable set in the style of the preview restyles the diagrams, for example in [style.less](customize-css.md):

```less
:root {
  --pele-accent: #e0820c;
  --pele-border: #e0820c;
}
```

- A diagram that cannot be drawn shows its error as text, naming the line.

Pele works in the preview, the [crossnote server and the standalone wiki](serve-and-wiki.md), presentations, the HTML export and the Chrome PDF export. In the pandoc and the Markdown export it becomes an image.

## PlantUML

Markdown Preview Enhanced uses [PlantUML](https://plantuml.com/) to create multiple kinds of graph.

- Code block with `puml` or `plantuml` notation will be rendered by [PlantUML](https://plantuml.com/).
- You can install [Graphviz](https://www.graphviz.org/) (not required) to generate all diagram types.
- No `plantuml.jar` comes with the extension. Either set `plantumlJarPath` to the path of `plantuml.jar` ([download](https://plantuml.com/download)); **Java** is required for it — or set `plantumlServer` to a PlantUML server, for example `https://kroki.io/plantuml/svg/`. VS Code for the Web can use the server only.

![screen shot 2017-06-05 at 8 05 55 pm](https://cloud.githubusercontent.com/assets/1908863/26809436/65414084-4a2a-11e7-91ee-7b03b0496513.png)

If `@start...` is not found, then `@startuml ... @enduml` will automatically be inserted.

## WaveDrom

Markdown Preview Enhanced uses [WaveDrom](https://wavedrom.com/) to create digital timing diagram.

- Code block with `wavedrom` notation will be rendered by [WaveDrom](https://github.com/drom/wavedrom).

![screen shot 2017-06-05 at 8 07 30 pm](https://cloud.githubusercontent.com/assets/1908863/26809462/9dc3eb96-4a2a-11e7-90e7-ad6bcb8dbdb1.png)

[Bitfield](https://github.com/wavedrom/bitfield) diagrams are also supported. Please use `bitfield` or `bit-field` as language identifier.

## GraphViz

Markdown Preview Enhanced uses [Viz.js](https://github.com/mdaines/viz.js) to render [dot language](https://tinyurl.com/kjoouup) diagram.

- Code block with `viz` or `dot` notation will be rendered by [Viz.js](https://github.com/mdaines/viz.js).
- You can choose different engines by specifying `{engine="..."}`. Engine `circo`, `dot`, `neato`, `osage`, or `twopi` are supported. Default engine is `dot`.

![screen shot 2018-03-18 at 3 18 17 pm](https://user-images.githubusercontent.com/1908863/37570596-a565306e-2abf-11e8-8904-d73306f675ec.png)

## D2

Markdown Preview Enhanced uses [D2](https://d2lang.com/) to render diagrams. D2 is a declarative diagramming language that turns text into diagrams.

- [D2](https://d2lang.com/) must be installed and available on your `PATH` (or configured via `d2Path` in settings).
- Code block with `d2` notation will be rendered by [D2](https://d2lang.com/).
- Check the [D2 docs](https://d2lang.com/tour/intro/) for the full syntax reference.

You can override the layout engine, theme, and sketch style per code block:
![d2-test](https://github.com/user-attachments/assets/809cc0e7-e7a0-4637-9a4d-3992edab725d)

| Attribute | Description                                                        | Default |
| --------- | ------------------------------------------------------------------ | ------- |
| `layout`  | Layout engine: `dagre`, `elk`, `tala`                              | `dagre` |
| `theme`   | Theme ID number (see [D2 themes](https://d2lang.com/tour/themes/)) | `0`     |
| `sketch`  | Render in hand-drawn / sketch style                                | `false` |

Global defaults can be configured in [package settings](usages.md?id=package-settings):

| Setting    | Description                 | Default |
| ---------- | --------------------------- | ------- |
| `d2Path`   | Path to the `d2` executable | `d2`    |
| `d2Layout` | Default layout engine       | `dagre` |
| `d2Theme`  | Default theme ID            | `0`     |
| `d2Sketch` | Default sketch mode         | `false` |

> **Note:** D2 rendering requires the `d2` CLI to be installed on your machine. If it is not found, the code block will be displayed as plain text. See the [D2 installation guide](https://d2lang.com/tour/install/) for instructions. D2 is not available in VS Code for the Web.

## TikZ

Markdown Preview Enhanced supports rendering [TikZ](https://tikz.dev/) diagrams via `tikz` fenced code blocks.

- In Node.js (desktop VS Code): renders TikZ to SVG server-side using [node-tikzjax](https://github.com/prinsss/node-tikzjax), with caching.
- In web (VS Code web extension) and HTML export: falls back to client-side rendering via [tikzjax.com](https://tikzjax.com).
- Automatically wraps code in `\begin{document}...\end{document}` if not present.
- Automatically loads base TeX packages: `amsmath`, `amssymb`, `amsfonts`, `amstext`, `array`.
- Auto-detects and loads specialized packages: `tikz-cd` (for `\begin{tikzcd}`), `pgfplots` (for `\begin{axis}`), `circuitikz` (for `\begin{circuitikz}`), `chemfig` (for `\chemfig`), `tikz-3dplot` (for `\tdplotsetmaincoords`).

Per-block options supported in the fence info string:

| Option                              | Description                              | Accepted Values      |
| ----------------------------------- | ---------------------------------------- | -------------------- |
| `texPackages` / `tex_packages`      | Additional TeX packages to load          | Comma-separated list |
| `tikzLibraries` / `tikz_libraries`  | TikZ libraries to load                   | Comma-separated list |
| `addToPreamble` / `add_to_preamble` | Custom LaTeX code to add to the preamble | LaTeX string         |
| `showConsole` / `show_console`      | Show the console output                  | `true` / `false`     |
| `embedFontCss` / `embed_font_css`   | Embed font CSS                           | `true` / `false`     |
| `fontCssUrl` / `font_css_url`       | Custom font CSS URL                      | URL string           |

> **Note:** TikZ rendering requires network access for client-side rendering (tikzjax.com). Server-side rendering with node-tikzjax works offline after initial setup.

## WebSequenceDiagrams

Markdown Preview Enhanced supports rendering [WebSequenceDiagrams](https://www.websequencediagrams.com/) via `wsd` fenced code blocks.

- Code block with `wsd` notation will be rendered by [WebSequenceDiagrams](https://www.websequencediagrams.com/).
- The attribute `style` chooses the look of the diagram: `default`, `modern-blue` or `napkin`, for example `wsd {style="napkin"}`.
- The settings `webSequenceDiagramsApiKey` and `webSequenceDiagramsServer` are found in [package settings](usages.md?id=package-settings). An API key is needed for wide diagrams.

> **Note:** WebSequenceDiagrams rendering requires network access to websequencediagrams.com.

## Vega and Vega-lite

Markdown Preview Enhanced supports [vega](https://vega.github.io/vega/) and [vega-lite](https://vega.github.io/vega-lite/) **static** diagrams.

- Code block with `vega` notation will be rendered by [vega](https://vega.github.io/vega/).
- Code block with `vega-lite` notation will be rendered by [vega-lite](https://vega.github.io/vega-lite/).
- Both `JSON` and `YAML` inputs are supported.
- Add `{interactive=true}` to let the reader interact with the diagram in the preview and in presentations.

![screen shot 2017-07-28 at 7 59 58 am](https://user-images.githubusercontent.com/1908863/28718265-d023e1c2-736a-11e7-8678-a29704f3a23c.png)

You can also [@import](file-imports.md) a `JSON` or `YAML` file as `vega` diagram, for example:

```markdown
@import "your_vega_source.json" {as="vega"}
@import "your_vega_lite_source.json" {as="vega-lite"}
```

## Kroki

Markdown Preview Enhanced supports [Kroki](https://kroki.io/), which supports different kinds of diagrams. Simply set `kroki=true` or `kroki=DIAGRAM_TYPE` in code block attributes to enable it.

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

Code block with `csv` notation will be rendered as a table. The first row is the header.

````markdown
```csv
name,city,note
Ali,Lahore,"big, busy"
Sara,Karachi,42
```
````

- Wrap a value in double quotes if it contains a comma.
- The delimiter is detected automatically, so `;` separated data works too.
- Cells are shown as plain text. HTML or Markdown inside a cell is not rendered.
- If the CSV can't be parsed, for example because of an unterminated quote, the error is shown instead of the table.

To render a `.csv` file as a table, [@import](file-imports.md) it instead.

## Attributes

If you don't want to render graphs but only display code block, then you can add `{code_block=true}` like below:

    ```mermaid {code_block=true}
    // your mermaid code here
    ```

Every diagram takes these attributes:

| Attribute        | Description                                                              |
| ---------------- | ------------------------------------------------------------------------ |
| `code_block`     | `true` shows the source instead of the diagram.                          |
| `hide`           | `true` hides the source; the diagram alone is shown.                     |
| `output_first`   | `true` puts the diagram before the source.                               |
| `class`, `id`    | Are written to the element around the diagram.                           |
| `align`, `width` | Are written to the element around the diagram, like any other attribute. |

For example:

    ```puml {align="center"}
    a->b
    ```

will put the puml diagram at the center of preview.

## Diagrams in exports

The HTML export, the [Chrome (Puppeteer) export](puppeteer.md) and the [standalone wiki](serve-and-wiki.md) draw every diagram.

In the [pandoc](pandoc.md) export and in the [GFM Markdown](markdown.md) export, the diagrams that a script draws in the page are saved as PNG images: `mermaid`, `pele`, `wavedrom`, `puml` and `plantuml`, `viz` and `dot`, `vega`, `vega-lite`. `d2`, `tikz`, `bitfield`, `wsd`, `csv` and Kroki stay as code blocks there.

The images are saved to the folder `image_dir` of the `markdown:` block of the front matter, or to the `imageFolderPath` defined in package settings. You can control the exported image filename by declaring `{filename="your_file_name.png"}`.

For example:

    ```mermaid {filename="my_mermaid.png"}
    ...
    ```

> `mermaid` and `wavedrom` are drawn by [`@mermaid-js/mermaid-cli`](https://github.com/mermaid-js/mermaid-cli) and [`wavedrom-cli`](https://github.com/wavedrom/cli), which are run through `npx` and downloaded at the first export.
>
> The [eBook](ebook.md) export has no scripts: `mermaid`, `pele`, `wavedrom` and an interactive Vega diagram are missing there, while PlantUML, GraphViz and a static Vega diagram are drawn.

[➔ TOC](toc.md)
