# Diagramas

**Markdown Preview Enhanced** admite la renderización de diagramas de `flujo`, `secuencia`, `mermaid`, `pele`, `PlantUML`, `WaveDrom`, `Bitfield`, `GraphViz`, `Vega & Vega-lite`, `D2`, `TikZ`, `WebSequenceDiagrams` y `Kroki`.
También puedes renderizar `Python Matplotlib`, `Plotly` y todo tipo de otros gráficos y diagramas usando [Code Chunk](code-chunk.md).

Un diagrama se escribe en un bloque de código delimitado cuyo lenguaje lo nombra. Los [atributos](#atributos) entre llaves después del lenguaje cambian cómo se dibuja. Cómo sale un diagrama en una exportación se describe al final de esta página.

## Mermaid

Markdown Preview Enhanced usa [mermaid](https://github.com/knsv/mermaid) para renderizar diagramas de flujo, de secuencia, de clases, de estado, diagramas de Gantt y más.

- Los bloques de código con la notación `mermaid` serán renderizados por [mermaid](https://github.com/knsv/mermaid).
- Consulta la [documentación de mermaid](https://mermaid.js.org/intro/) para más información sobre los diagramas y cómo crearlos
  ![screen shot 2017-06-05 at 8 04 58 pm](https://cloud.githubusercontent.com/assets/1908863/26809423/42afb410-4a2a-11e7-8a18-57e7c67caa9f.png)

El tema de los diagramas viene del ajuste `mermaidTheme`: `default`, `dark`, `forest`, `neutral` o `null`.

Para cambiar más cosas, añade un objeto `mermaidConfig` al script [config.js](config.md). Se le pasa a `mermaid.initialize`, y un `theme` dentro de él va antes que el ajuste `mermaidTheme`:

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

También puedes registrar logotipos de iconos en head.html (que se abre con el comando `Markdown Preview Enhanced: Customize Preview Html Head (Global)` o `(Workspace)`). El script solo se ejecuta cuando el ajuste `enablePreviewScripts` está activado:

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

Un bloque de código `pele` contiene la misma sintaxis de Mermaid, pero lo dibuja [pele](https://pele.run) en lugar de mermaid.js. Pele es un renderizador pequeño y rápido de sintaxis Mermaid; admite todos los tipos de diagrama que Mermaid tiene.

````markdown
```pele
flowchart LR
  A[Write] --> B[Preview] --> C[Export]
```
````

- Un diagrama se dibuja a la vez que el resto de la página y toma sus colores de la página, clara u oscura.
- Un bloque delimitado con dos puntos (`:::pele`) y una importación (`@import "diagram.pele"`, consulta [Importar archivos](file-imports.md)) también funcionan.
- `{code_block=true}` muestra el código fuente en lugar del diagrama.
- Una variable `--pele-*` establecida en el estilo de la vista previa cambia el estilo de los diagramas, por ejemplo en [style.less](customize-css.md):

```less
:root {
  --pele-accent: #e0820c;
  --pele-border: #e0820c;
}
```

- Un diagrama que no se puede dibujar muestra su error como texto, indicando la línea.

Pele funciona en la vista previa, en el [servidor crossnote y la wiki independiente](serve-and-wiki.md), en presentaciones, en la exportación HTML y en la exportación PDF con Chrome. En la exportación con pandoc y en la exportación Markdown se convierte en una imagen.

## PlantUML

Markdown Preview Enhanced usa [PlantUML](https://plantuml.com/) para crear múltiples tipos de gráficos.

- Los bloques de código con la notación `puml` o `plantuml` serán renderizados por [PlantUML](https://plantuml.com/).
- Puedes instalar [Graphviz](https://www.graphviz.org/) (no obligatorio) para generar todos los tipos de diagramas.
- La extensión no trae ningún `plantuml.jar`. O bien establece `plantumlJarPath` con la ruta de `plantuml.jar` ([descarga](https://plantuml.com/download)); para ello se requiere **Java** — o bien establece `plantumlServer` con un servidor de PlantUML, por ejemplo `https://kroki.io/plantuml/svg/`. VS Code para la Web solo puede usar el servidor.

![screen shot 2017-06-05 at 8 05 55 pm](https://cloud.githubusercontent.com/assets/1908863/26809436/65414084-4a2a-11e7-91ee-7b03b0496513.png)

Si no se encuentra `@start...`, se insertará automáticamente `@startuml ... @enduml`.

## WaveDrom

Markdown Preview Enhanced usa [WaveDrom](https://wavedrom.com/) para crear diagramas de temporización digital.

- Los bloques de código con la notación `wavedrom` serán renderizados por [WaveDrom](https://github.com/drom/wavedrom).

![screen shot 2017-06-05 at 8 07 30 pm](https://cloud.githubusercontent.com/assets/1908863/26809462/9dc3eb96-4a2a-11e7-90e7-ad6bcb8dbdb1.png)

Los diagramas [Bitfield](https://github.com/wavedrom/bitfield) también son compatibles. Usa `bitfield` o `bit-field` como identificador de lenguaje.

## GraphViz

Markdown Preview Enhanced usa [Viz.js](https://github.com/mdaines/viz.js) para renderizar diagramas en [lenguaje dot](https://tinyurl.com/kjoouup).

- Los bloques de código con la notación `viz` o `dot` serán renderizados por [Viz.js](https://github.com/mdaines/viz.js).
- Puedes elegir diferentes motores especificando `{engine="..."}`. Los motores `circo`, `dot`, `neato`, `osage` o `twopi` son compatibles. El motor predeterminado es `dot`.

![screen shot 2018-03-18 at 3 18 17 pm](https://user-images.githubusercontent.com/1908863/37570596-a565306e-2abf-11e8-8904-d73306f675ec.png)

## D2

Markdown Preview Enhanced usa [D2](https://d2lang.com/) para renderizar diagramas. D2 es un lenguaje de diagramación declarativo que convierte texto en diagramas.

- [D2](https://d2lang.com/) debe estar instalado y disponible en su `PATH` (o configurado mediante `d2Path` en los ajustes).
- Los bloques de código con la notación `d2` serán renderizados por [D2](https://d2lang.com/).
- Consulte la [documentación de D2](https://d2lang.com/tour/intro/) para la referencia completa de sintaxis.

Puede sobrescribir el motor de diseño, el tema y el estilo de boceto por bloque de código:
![d2-test](https://github.com/user-attachments/assets/809cc0e7-e7a0-4637-9a4d-3992edab725d)

| Atributo | Descripción                                                             | Por defecto |
| -------- | ----------------------------------------------------------------------- | ----------- |
| `layout` | Motor de diseño: `dagre`, `elk`, `tala`                                 | `dagre`     |
| `theme`  | Número de ID del tema (ver [temas D2](https://d2lang.com/tour/themes/)) | `0`         |
| `sketch` | Renderizar en estilo dibujado a mano / boceto                           | `false`     |

Los valores predeterminados globales se pueden configurar en la [configuración del paquete](usages.md?id=configuración-del-paquete):

| Ajuste     | Descripción                    | Por defecto |
| ---------- | ------------------------------ | ----------- |
| `d2Path`   | Ruta al ejecutable `d2`        | `d2`        |
| `d2Layout` | Motor de diseño predeterminado | `dagre`     |
| `d2Theme`  | ID de tema predeterminado      | `0`         |
| `d2Sketch` | Modo boceto predeterminado     | `false`     |

> **Nota:** El renderizado de D2 requiere que la CLI de `d2` esté instalada en su máquina. Si no se encuentra, el bloque de código se mostrará como texto plano. Consulte la [guía de instalación de D2](https://d2lang.com/tour/install/) para obtener instrucciones. D2 no está disponible en VS Code para la Web.

## TikZ

Markdown Preview Enhanced admite la renderización de diagramas [TikZ](https://tikz.dev/) mediante bloques de código delimitados con `tikz`.

- En Node.js (VS Code de escritorio): renderiza TikZ a SVG del lado del servidor usando [node-tikzjax](https://github.com/prinsss/node-tikzjax), con caché.
- En web (extensión web de VS Code) y exportación HTML: recurre a la renderización del lado del cliente mediante [tikzjax.com](https://tikzjax.com).
- Si no está presente, se agrega automáticamente `\begin{document}...\end{document}`.
- Carga automáticamente los paquetes TeX base: `amsmath`, `amssymb`, `amsfonts`, `amstext`, `array`.
- Detecta y carga automáticamente paquetes especializados: `tikz-cd` (para `\begin{tikzcd}`), `pgfplots` (para `\begin{axis}`), `circuitikz` (para `\begin{circuitikz}`), `chemfig` (para `\chemfig`), `tikz-3dplot` (para `\tdplotsetmaincoords`).

Opciones por bloque admitidas en la cadena de información del delimitador:

| Opción                              | Descripción                                          | Valores aceptados        |
| ----------------------------------- | ---------------------------------------------------- | ------------------------ |
| `texPackages` / `tex_packages`      | Paquetes TeX adicionales a cargar                    | Lista separada por comas |
| `tikzLibraries` / `tikz_libraries`  | Librerías TikZ a cargar                              | Lista separada por comas |
| `addToPreamble` / `add_to_preamble` | Código LaTeX personalizado para agregar al preámbulo | Cadena LaTeX             |
| `showConsole` / `show_console`      | Mostrar la salida de la consola                      | `true` / `false`         |
| `embedFontCss` / `embed_font_css`   | Incrustar CSS de fuentes                             | `true` / `false`         |
| `fontCssUrl` / `font_css_url`       | URL personalizada de CSS de fuentes                  | Cadena URL               |

> **Nota:** La renderización de TikZ requiere acceso a la red para la renderización del lado del cliente (tikzjax.com). La renderización del lado del servidor con node-tikzjax funciona sin conexión después de la configuración inicial.

## WebSequenceDiagrams

Markdown Preview Enhanced admite la renderización de [WebSequenceDiagrams](https://www.websequencediagrams.com/) mediante bloques de código delimitados con `wsd`.

- Los bloques de código con la notación `wsd` serán renderizados por [WebSequenceDiagrams](https://www.websequencediagrams.com/).
- El atributo `style` elige el aspecto del diagrama: `default`, `modern-blue` o `napkin`, por ejemplo `wsd {style="napkin"}`.
- Los ajustes `webSequenceDiagramsApiKey` y `webSequenceDiagramsServer` se encuentran en la [configuración del paquete](usages.md?id=configuración-del-paquete). Se necesita una clave de API para los diagramas anchos.

> **Nota:** La renderización de WebSequenceDiagrams requiere acceso a la red a websequencediagrams.com.

## Vega y Vega-lite

Markdown Preview Enhanced admite diagramas **estáticos** de [vega](https://vega.github.io/vega/) y [vega-lite](https://vega.github.io/vega-lite/).

- Los bloques de código con la notación `vega` serán renderizados por [vega](https://vega.github.io/vega/).
- Los bloques de código con la notación `vega-lite` serán renderizados por [vega-lite](https://vega.github.io/vega-lite/).
- Se admiten entradas en formato `JSON` y `YAML`.
- Añade `{interactive=true}` para que el lector interactúe con el diagrama en la vista previa y en las presentaciones.

![screen shot 2017-07-28 at 7 59 58 am](https://user-images.githubusercontent.com/1908863/28718265-d023e1c2-736a-11e7-8678-a29704f3a23c.png)

También puedes [@import](file-imports.md) un archivo `JSON` o `YAML` como diagrama `vega`, por ejemplo:

```markdown
@import "your_vega_source.json" {as="vega"}
@import "your_vega_lite_source.json" {as="vega-lite"}
```

## Kroki

Markdown Preview Enhanced admite [Kroki](https://kroki.io/), que soporta diferentes tipos de diagramas. Simplemente establece `kroki=true` o `kroki=DIAGRAM_TYPE` en los atributos del bloque de código para habilitarlo.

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

El bloque de código con la notación `csv` se renderizará como una tabla. La primera fila es el encabezado.

````markdown
```csv
name,city,note
Ali,Lahore,"big, busy"
Sara,Karachi,42
```
````

- Envuelve un valor entre comillas dobles si contiene una coma.
- El delimitador se detecta automáticamente, así que los datos separados por `;` también funcionan.
- Las celdas se muestran como texto sin formato: el HTML o el Markdown dentro de una celda no se renderiza.
- Si el CSV no se puede analizar, por ejemplo por una comilla sin cerrar, se muestra el error en lugar de la tabla.

Para renderizar un archivo `.csv` como tabla, usa [@import](file-imports.md) en su lugar.

## Atributos

Si no deseas renderizar gráficos sino solo mostrar el bloque de código, puedes agregar `{code_block=true}` de la siguiente manera:

    ```mermaid {code_block=true}
    // tu código mermaid aquí
    ```

Todos los diagramas aceptan estos atributos:

| Atributo         | Descripción                                                                     |
| ---------------- | ------------------------------------------------------------------------------- |
| `code_block`     | `true` muestra el código fuente en lugar del diagrama.                          |
| `hide`           | `true` oculta el código fuente; se muestra solo el diagrama.                    |
| `output_first`   | `true` pone el diagrama antes del código fuente.                                |
| `class`, `id`    | Se escriben en el elemento que rodea al diagrama.                               |
| `align`, `width` | Se escriben en el elemento que rodea al diagrama, como cualquier otro atributo. |

Por ejemplo:

    ```puml {align="center"}
    a->b
    ```

colocará el diagrama puml en el centro de la vista previa.

## Diagramas en exportaciones

La exportación HTML, la [exportación Chrome (Puppeteer)](puppeteer.md) y la [wiki independiente](serve-and-wiki.md) dibujan todos los diagramas.

En la exportación [pandoc](pandoc.md) y en la exportación [GFM Markdown](markdown.md), los diagramas que un script dibuja en la página se guardan como imágenes PNG: `mermaid`, `pele`, `wavedrom`, `puml` y `plantuml`, `viz` y `dot`, `vega`, `vega-lite`. `d2`, `tikz`, `bitfield`, `wsd`, `csv` y Kroki se quedan ahí como bloques de código.

Las imágenes se guardan en la carpeta `image_dir` del bloque `markdown:` del front matter, o en el `imageFolderPath` definido en la configuración del paquete. Puedes controlar el nombre del archivo de imagen exportado declarando `{filename="your_file_name.png"}`.

Por ejemplo:

    ```mermaid {filename="my_mermaid.png"}
    ...
    ```

> `mermaid` y `wavedrom` se dibujan con [`@mermaid-js/mermaid-cli`](https://github.com/mermaid-js/mermaid-cli) y [`wavedrom-cli`](https://github.com/wavedrom/cli), que se ejecutan mediante `npx` y se descargan en la primera exportación.
>
> La exportación [eBook](ebook.md) no tiene scripts: ahí faltan `mermaid`, `pele`, `wavedrom` y un diagrama Vega interactivo, mientras que PlantUML, GraphViz y un diagrama Vega estático se dibujan.

[➔ TOC](toc.md)
