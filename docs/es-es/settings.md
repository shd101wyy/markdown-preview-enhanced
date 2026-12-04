# Ajustes

Todos los ajustes de la extensión son ajustes de VS Code. Ejecuta `Preferences: Open Settings` y busca `@ext:shd101wyy.markdown-preview-enhanced`, o edita `settings.json`, donde cada ajuste comienza con `markdown-preview-enhanced.`. Las tablas de abajo omiten ese prefijo.

El tema de la vista previa, el tema de los bloques de código y el tema de la presentación también se pueden cambiar desde el [menú contextual de la vista previa](usages.md?id=en-la-vista-previa).

## Vista previa

| Ajuste                                          | Por defecto                                                           | Descripción                                                                                                                                                                                                            |
| ----------------------------------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `previewMode`                                   | `Single Preview`                                                      | `Single Preview`: una vista previa para todos los editores. `Multiple Previews`: una vista previa por archivo. `Previews Only`: abre los archivos Markdown como vistas previas. Reinicia VS Code después de un cambio. |
| `showPreviewTabTitlePrefix`                     | `true`                                                                | Muestra el prefijo `Preview` en el título de una pestaña de vista previa.                                                                                                                                              |
| `automaticallyShowPreviewOfMarkdownBeingEdited` | `false`                                                               | Cuando un archivo pasa a estar activo, abre una vista previa al lado de un archivo Markdown que no tenga ninguna y muestra la vista previa de un archivo que sí la tenga.                                              |
| `automaticallyShowPreviewInSidePanel`           | `false`                                                               | Muestra la vista previa de cada archivo Markdown que abras en el panel lateral.                                                                                                                                        |
| `disableAutoPreviewForUriSchemes`               | `["vscode-notebook-cell"]`                                            | Los documentos con uno de estos esquemas URI no activan una vista previa automática.                                                                                                                                   |
| `disableAutoPreviewForFilePatterns`             | `[]`                                                                  | Nombres de archivo (con `*` como comodín) que no activan una vista previa automática.                                                                                                                                  |
| `scrollSync`                                    | `true`                                                                | Desplaza la vista previa junto con el editor, y el editor junto con la vista previa.                                                                                                                                   |
| `clickPreviewToRevealSource`                    | `false`                                                               | Un clic en la vista previa desplaza el editor a ese texto y mueve el cursor ahí; seleccionar texto en la vista previa lo selecciona en el editor. Vuelve a abrir la vista previa después de un cambio.                 |
| `highlightEditorSelectionInPreview`             | `true`                                                                | Resalta en la vista previa el texto seleccionado en el editor.                                                                                                                                                         |
| `liveUpdate`                                    | `true`                                                                | Renderiza la vista previa mientras escribes. Mientras está desactivado, la vista previa se renderiza al guardar el archivo.                                                                                            |
| `liveUpdateDebounceMs`                          | `300`                                                                 | Cuánto esperar, en milisegundos, tras un cambio antes de renderizar la vista previa. `0` renderiza de inmediato.                                                                                                       |
| `previewTheme`                                  | `github-light.css`                                                    | El tema de la vista previa, por ejemplo `github-light.css`, `one-dark.css` o `gothic.css`.                                                                                                                             |
| `previewColorScheme`                            | `selectedPreviewTheme`                                                | `selectedPreviewTheme`: siempre el `previewTheme`. `systemColorScheme`: alterna entre el tema claro y el oscuro de la vista previa según el sistema. `editorColorScheme`: lo mismo con el tema de color de VS Code.    |
| `codeBlockTheme`                                | `auto.css`                                                            | El tema de los bloques de código. `auto.css` elige el que coincide con el tema de la vista previa.                                                                                                                     |
| `enablePreviewZenMode`                          | `true`                                                                | Oculta lo que no es el contenido de la vista previa: los botones de un bloque, el editor dentro de la vista previa, el tiempo de lectura.                                                                              |
| `enablePreviewContextMenu`                      | `true`                                                                | Muestra el menú contextual propio de la extensión en la vista previa. Mientras está desactivado, se muestra el menú del navegador.                                                                                     |
| `enablePreviewContextMenuAnimation`             | `true`                                                                | Muestra y oculta el menú contextual con un fundido. Mientras está desactivado, el menú se abre y se cierra de inmediato.                                                                                               |
| `useVSCodeThemeForContextMenu`                  | `false`                                                               | Dibuja el menú contextual con los colores y la fuente del tema de VS Code.                                                                                                                                             |
| `enableImageLightbox`                           | `true`                                                                | Un clic en una imagen la muestra sobre toda la vista previa.                                                                                                                                                           |
| `mouseWheelZoom`                                | `true`                                                                | Hace zoom en la vista previa con la rueda del ratón mientras se mantiene pulsado `Ctrl` (o `Cmd` en macOS).                                                                                                            |
| `alwaysShowBacklinksInPreview`                  | `false`                                                               | Muestra los [retroenlaces (backlinks)](backlinks-and-graph.md) debajo de cada vista previa.                                                                                                                            |
| `markdownFileExtensions`                        | `.md`, `.markdown`, `.mdown`, `.mkdn`, `.mkd`, `.rmd`, `.qmd`, `.mdx` | Las extensiones de archivo que cuentan como Markdown.                                                                                                                                                                  |
| `maxNoteFileSize`                               | `5242880`                                                             | El archivo más grande, en bytes, que se indexa para wikilinks, retroenlaces y etiquetas. `0` significa sin límite.                                                                                                     |
| `hideDefaultVSCodeMarkdownPreviewButtons`       | `true`                                                                | Oculta los botones de la vista previa de Markdown que trae VS Code. Reinicia VS Code después de un cambio.                                                                                                             |

## Markdown

| Ajuste                       | Por defecto                                            | Descripción                                                                                                                                                                                                             |
| ---------------------------- | ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `markdownParser`             | `markdown-it`                                          | `markdown-it`: el analizador integrado. `pandoc`: renderiza con [pandoc](pandoc.md?id=analizador-pandoc), que hay que tener instalado; no en VS Code para la Web. `markdown-yo`: un renderizador experimental y rápido. |
| `breakOnSingleNewLine`       | `true`                                                 | Termina una línea con un solo salto de línea, como en GitHub. Sin él, un solo salto de línea no rompe la línea.                                                                                                         |
| `enableLinkify`              | `true`                                                 | Convierte en enlace una dirección escrita en el texto.                                                                                                                                                                  |
| `enableTypographer`          | `false`                                                | Convierte `"` y `--` en comillas y guiones tipográficos.                                                                                                                                                                |
| `enableEmojiSyntax`          | `true`                                                 | `:smile:` y los iconos de Font Awesome como `:fa-car:`. No con el analizador `pandoc`.                                                                                                                                  |
| `enableExtendedTableSyntax`  | `false`                                                | Combina celdas de tabla. Consulta [Sintaxis extendida](markdown-basics.md?id=sintaxis-extendida).                                                                                                                       |
| `enableCriticMarkupSyntax`   | `false`                                                | [CriticMarkup](https://criticmarkup.com/users-guide.php). No con el analizador `pandoc`.                                                                                                                                |
| `frontMatterRenderingOption` | `none`                                                 | Muestra el front matter en la vista previa: `none`, `table`, `vertical table` o `code block`.                                                                                                                           |
| `enableHTML5Embed`           | `false`                                                | Convierte un enlace a un archivo de audio o de vídeo en un reproductor.                                                                                                                                                 |
| `HTML5EmbedUseImageSyntax`   | `true`                                                 | El reproductor también se escribe para `![](...)`.                                                                                                                                                                      |
| `HTML5EmbedUseLinkSyntax`    | `false`                                                | El reproductor también se escribe para un enlace normal `[...](...)`.                                                                                                                                                   |
| `HTML5EmbedIsAllowedHttp`    | `false`                                                | También incrusta un archivo que viene de una dirección `http://`.                                                                                                                                                       |
| `HTML5EmbedAudioAttributes`  | `controls preload="metadata" width="320"`              | Los atributos de la etiqueta `<audio>`.                                                                                                                                                                                 |
| `HTML5EmbedVideoAttributes`  | `controls preload="metadata" width="320" height="240"` | Los atributos de la etiqueta `<video>`.                                                                                                                                                                                 |

## Wikilinks y etiquetas

| Ajuste                             | Por defecto | Descripción                                                                                                                                                                                 |
| ---------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableWikiLinkSyntax`             | `true`      | Enlaces `[[Note]]`. Mientras está desactivado, `[[...]]` se queda como está escrito; las inserciones `![[Note]]` siguen funcionando. Consulta [Wikilinks](markdown-basics.md?id=wikilinks). |
| `useGitHubStylePipedLink`          | `false`     | Por defecto `[[Note|Text]]`. Activado: el orden de GitHub, `[[Text|Note]]`.                                                                                                                 |
| `wikiLinkResolution`               | `relative`  | `relative`: busca la nota junto a la actual. `shortest`: la encuentra en cualquier parte del espacio de trabajo, por la ruta más corta. `absolute`: desde la raíz del espacio de trabajo.   |
| `wikiLinkTargetFileExtension`      | `.md`       | La extensión que recibe un wikilink cuando no indica ninguna.                                                                                                                               |
| `wikiLinkTargetFileNameChangeCase` | `none`      | Cambia las mayúsculas y minúsculas del nombre de archivo que nombra un wikilink, por ejemplo a `kebabCase`.                                                                                 |
| `enableTagSyntax`                  | `true`      | `#tag` en el texto. Consulta [Etiquetas](markdown-basics.md?id=etiquetas-tags).                                                                                                             |

## Matemáticas

| Ajuste                       | Por defecto                                               | Descripción                                                                                        |
| ---------------------------- | --------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `mathRenderingOption`        | `KaTeX`                                                   | `KaTeX`, `MathJax` o `None` para desactivar las matemáticas. Consulta [Matemáticas](math.md).      |
| `mathInlineDelimiters`       | `$...$` y `\(...\)`                                       | Los delimitadores de una expresión dentro de una línea de texto.                                   |
| `mathBlockDelimiters`        | `$$...$$` y `\[...\]`                                     | Los delimitadores de una expresión en líneas propias.                                              |
| `mathjaxScriptSrc`           | `https://cdn.jsdelivr.net/npm/mathjax@4/tex-mml-chtml.js` | Desde dónde se carga MathJax. Déjalo vacío para este valor por defecto.                            |
| `mathRenderingOnlineService` | `https://latex.codecogs.com/gif.latex`                    | El servicio que convierte una expresión en una imagen para la [exportación Markdown](markdown.md). |

`mathjaxV3ScriptSrc` es el nombre antiguo de `mathjaxScriptSrc`.

## Diagramas

| Ajuste                      | Por defecto                           | Descripción                                                                                                      |
| --------------------------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `mermaidTheme`              | `default`                             | El tema de los diagramas Mermaid: `default`, `dark`, `forest`, `neutral` o `null`.                               |
| `plantumlServer`            | _empty_                               | Renderiza PlantUML en un servidor, por ejemplo `https://kroki.io/plantuml/svg/`, en lugar de con `plantuml.jar`. |
| `plantumlJarPath`           | _empty_                               | La ruta de `plantuml.jar`. Hay que tener Java instalado.                                                         |
| `krokiServer`               | `https://kroki.io`                    | El servidor de [Kroki](https://kroki.io/).                                                                       |
| `d2Path`                    | `d2`                                  | El programa de D2. No en VS Code para la Web.                                                                    |
| `d2Layout`                  | `dagre`                               | El motor de diseño de D2: `dagre`, `elk` o `tala`.                                                               |
| `d2Theme`                   | `0`                                   | El tema de D2, por su número.                                                                                    |
| `d2Sketch`                  | `false`                               | Dibuja los diagramas D2 en estilo dibujado a mano.                                                               |
| `webSequenceDiagramsServer` | `https://www.websequencediagrams.com` | El servidor de WebSequenceDiagrams.                                                                              |
| `webSequenceDiagramsApiKey` | _empty_                               | La clave de API de WebSequenceDiagrams, necesaria para los diagramas anchos.                                     |

Consulta [Diagramas](diagrams.md).

## Presentación

| Ajuste          | Por defecto | Descripción                                                                                      |
| --------------- | ----------- | ------------------------------------------------------------------------------------------------ |
| `revealjsTheme` | `white.css` | El tema de las presentaciones, por ejemplo `white.css`, `black.css`, `dracula.css` o `none.css`. |

Consulta [Presentación](presentation.md).

## Imágenes

| Ajuste            | Por defecto | Descripción                                                                                                                        |
| ----------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `imageFolderPath` | `/assets`   | Dónde copia las imágenes el Ayudante de imágenes. Una `/` inicial es la raíz del espacio de trabajo; si no, la carpeta de la nota. |
| `imageUploader`   | `imgur`     | El servicio al que sube imágenes el Ayudante de imágenes: `imgur`, `sm.ms` o `qiniu`.                                              |
| `qiniuAccessKey`  | _empty_     | La clave de acceso de Qiniu.                                                                                                       |
| `qiniuSecretKey`  | _empty_     | La clave secreta de Qiniu.                                                                                                         |
| `qiniuBucket`     | _empty_     | El bucket de Qiniu.                                                                                                                |
| `qiniuDomain`     | `http://`   | El dominio de Qiniu.                                                                                                               |

Consulta [Ayudante de imágenes](image-helper.md).

## Exportación

| Ajuste                    | Por defecto                                  | Descripción                                                                                                                                                                                                                                                                                                                          |
| ------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `printBackground`         | `false`                                      | Imprime los colores y las imágenes de fondo de un PDF. Mientras está desactivado, un PDF se imprime con el tema `github-light`. El front matter `print_background` lo decide para un solo archivo.                                                                                                                                   |
| `exportColorScheme`       | `theme`                                      | Para las exportaciones a HTML y navegador: `theme` conserva los temas elegidos. `auto` incrusta su variante clara y su variante oscura y sigue el esquema de color del sistema del lector. Un PDF impreso por Chrome o Prince no se ve afectado. El front matter `html: {export_color_scheme: auto}` lo decide para un solo archivo. |
| `chromePath`              | _empty_                                      | El programa Chrome para la [exportación Chrome (Puppeteer)](puppeteer.md). Se encuentra automáticamente mientras esto esté vacío.                                                                                                                                                                                                    |
| `puppeteerArgs`           | `[]`                                         | Argumentos que se dan a Chrome cuando arranca.                                                                                                                                                                                                                                                                                       |
| `puppeteerWaitForTimeout` | `0`                                          | Cuánto espera Chrome, en milisegundos, antes de exportar un archivo.                                                                                                                                                                                                                                                                 |
| `pandocPath`              | `pandoc`                                     | El programa pandoc.                                                                                                                                                                                                                                                                                                                  |
| `pandocMarkdownFlavor`    | `markdown-raw_tex+tex_math_single_backslash` | El sabor de Markdown que lee pandoc.                                                                                                                                                                                                                                                                                                 |
| `pandocArguments`         | `[]`                                         | Argumentos para pandoc mientras se usa como analizador. Usa nombres de argumento largos.                                                                                                                                                                                                                                             |
| `latexEngine`             | `pdflatex`                                   | El motor LaTeX para la exportación PDF con pandoc y para los Code Chunks de LaTeX.                                                                                                                                                                                                                                                   |
| `imageMagickPath`         | _empty_                                      | El programa ImageMagick (`magick` o `convert`), usado para convertir SVG en PNG en la exportación con pandoc y la exportación Markdown. Se usa el conversor integrado mientras esto esté vacío.                                                                                                                                      |

## Scripts y seguridad

| Ajuste                  | Por defecto                                          | Descripción                                                                                                                                                                                                                                                                                                                                                           |
| ----------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableScriptExecution` | `false`                                              | Permite que una nota ejecute programas: [Code Chunks](code-chunk.md), los `pandoc_args` de una nota, los archivos JavaScript que importa. Actívalo solo para archivos de confianza.                                                                                                                                                                                   |
| `enablePreviewScripts`  | `false`                                              | Ejecuta las etiquetas `<script>` de un `head.html` y los archivos `.js` que importa una nota. Solo se cargan archivos dentro del espacio de trabajo o junto al `config.js` global; los scripts en línea y las direcciones remotas nunca se ejecutan. Solo se puede establecer en los ajustes de usuario, y se ignora en un espacio de trabajo que no es de confianza. |
| `protocolsWhiteList`    | `http://, https://, atom://, file://, mailto:, tel:` | Los protocolos que puede tener un enlace.                                                                                                                                                                                                                                                                                                                             |
| `jsdelivrCdnHost`       | `cdn.jsdelivr.net`                                   | El CDN desde el que se cargan librerías como MathJax, por ejemplo `fastly.jsdelivr.net`.                                                                                                                                                                                                                                                                              |

Los ajustes de esta tabla que nombran un programa o deciden qué se ejecuta no se pueden establecer en un `config.js`: consulta [Configuración](config.md).

## Traducción con IA

| Ajuste                    | Por defecto | Descripción                                                                     |
| ------------------------- | ----------- | ------------------------------------------------------------------------------- |
| `aiTranslationProvider`   | _empty_     | El proveedor de la traducción, por ejemplo `openai`, `anthropic` o `deepseek`.  |
| `aiTranslationModel`      | _empty_     | Un modelo de ese proveedor, por ejemplo `gpt-4o-mini`.                          |
| `aiTranslationAutoUpdate` | `false`     | Traduce los bloques que cambiaron, 3 segundos después de que dejes de escribir. |

Consulta [Traducción con IA](ai-translation.md).

## Herramientas

| Ajuste                 | Por defecto | Descripción                                                                                                                                                                                                                  |
| ---------------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `crossnoteServePort`   | `3000`      | El puerto del [servidor crossnote](serve-and-wiki.md). Cuando el puerto por defecto está ocupado, se usa el siguiente libre.                                                                                                 |
| `configPath`           | _empty_     | La carpeta de los archivos de configuración globales. Por defecto `%USERPROFILE%\.crossnote` en Windows, `$XDG_CONFIG_HOME/crossnote` o `~/.local/state/crossnote` en otros sistemas. Reinicia VS Code después de un cambio. |
| `markdownYoBinaryPath` | _empty_     | El binario nativo del analizador `markdown-yo`, usado en lugar del módulo WebAssembly que viene con la extensión.                                                                                                            |

[➔ Desarrollador](developer.md)
