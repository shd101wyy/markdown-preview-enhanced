# Usos

Abre la **Paleta de Comandos** (<kbd>ctrl-shift-p</kbd>, o <kbd>cmd-shift-p</kbd> en macOS) y escribe `Markdown Preview Enhanced` para listar los comandos de la extensión. En un VS Code que se ejecuta en otro idioma, los comandos tienen nombres traducidos y comienzan con `MPE:`.

> Esta página trata sobre la extensión de VS Code. El paquete de Atom [ya no se mantiene](installation.md).

> La tecla <kbd>cmd</kbd> en _Windows_ y _Linux_ es <kbd>ctrl</kbd>.

## Comandos

### Abrir una vista previa

- **Markdown Preview Enhanced: Open Preview**  
  <kbd>ctrl-shift-v</kbd>  
  Abre la vista previa en el grupo de editores actual y la enfoca.

- **Markdown Preview Enhanced: Open Preview to the Side**  
  <kbd>ctrl-k v</kbd>  
  Abre la vista previa junto al editor y mantiene el editor enfocado.

- **Markdown Preview Enhanced: Open Locked Preview to the Side**  
  <kbd>ctrl-k shift-l</kbd>  
  Lo mismo, y bloquea la vista previa a este archivo.

- **Markdown Preview Enhanced: Toggle Preview Lock**  
  <kbd>ctrl-k ctrl-shift-l</kbd>  
  Bloquea o desbloquea la vista previa. Una vista previa bloqueada no te sigue a otro archivo; el título de su pestaña contiene `[Locked]`.

- **Markdown Preview Enhanced: Open Preview in Side Panel**  
  Muestra la vista previa en la barra lateral secundaria (Secondary Side Bar), donde permanece mientras cambias de archivo. La barra de título del panel tiene botones para bloquearla, actualizarla, abrir el archivo fuente y mover la vista previa a una pestaña de editor. El ajuste `automaticallyShowPreviewInSidePanel` muestra la vista previa de cada archivo Markdown que abras ahí.

Qué vista previa obtienes al abrir un archivo lo decide el ajuste `previewMode`:

- **Single Preview** (el predeterminado): una pestaña de vista previa compartida por todos los editores. Muestra el archivo del editor activo, así que abrir otro archivo cambia lo que muestra, a menos que esté bloqueada.
- **Multiple Previews**: cada archivo tiene su propia pestaña de vista previa.
- **Previews Only**: un archivo Markdown se abre como vista previa en lugar de como editor de texto. Edita el archivo en la propia vista previa: pasa el ratón por el bloque que quieras cambiar y elige el botón de editar, o haz clic derecho en la vista previa y elige `Edit Markdown` → `Open In-preview Editor`.

Reinicia VS Code después de cambiar el ajuste.

### Trabajar con las notas

- **Markdown Preview Enhanced: Open Graph View**  
  Muestra las notas del espacio de trabajo como un grafo. Consulta [Retroenlaces y vista de grafo](backlinks-and-graph.md).

- **Markdown Preview Enhanced: Copy Block Reference**  
  Añade un `^block-id` al párrafo del cursor, si no tiene ninguno, y copia un enlace hacia él. Consulta [Referencias de bloque](markdown-basics.md?id=referencias-de-bloque-block-id). El comando aparece en la lista solo mientras `enableWikiLinkSyntax` está activado.

- **Markdown Preview Enhanced: Copy Current Source Path**  
  **Markdown Preview Enhanced: Copy Current Source Relative Path**  
  Copia la ruta del archivo que se muestra en la vista previa.

- **Markdown Preview Enhanced: Open Current Source in Editor**  
  **Markdown Preview Enhanced: Open Current Source in Editor and Close Preview**  
  Abre el archivo que se muestra en la vista previa en un editor de texto.

- **Markdown Preview Enhanced: Sync Preview**  
  <kbd>ctrl-shift-s</kbd>  
  Desplaza la vista previa a la línea del cursor en el editor.

### Insertar en el editor

- **Markdown Preview Enhanced: Create TOC**  
  Inserta una tabla de contenidos que se actualiza al guardar el archivo. [La documentación está aquí](toc.md).

- **Markdown Preview Enhanced: Insert New Slide**  
  Inserta `<!-- slide -->` y entra en el [modo presentación](presentation.md).

- **Markdown Preview Enhanced: Insert Table**  
  Inserta una tabla Markdown.

- **Markdown Preview Enhanced: Insert Page Break**  
  Inserta `<!-- pagebreak -->`.

### Personalizar

Cada uno de estos abre un archivo; todos existen en una versión global y en una del espacio de trabajo. Consulta [Configuración](config.md).

- **Markdown Preview Enhanced: Customize CSS (Global)**, **(Workspace)**  
  El estilo de la vista previa. Aquí tienes un [tutorial](customize-css.md) rápido.

- **Markdown Preview Enhanced: Open Config Script (Global)**, **(Workspace)**  
  El script `config.js`.

- **Markdown Preview Enhanced: Extend Parser (Global)**, **(Workspace)**  
  El script `parser.js`. [La documentación está aquí](extend-parser.md).

- **Markdown Preview Enhanced: Customize Preview Html Head (Global)**, **(Workspace)**  
  El archivo `head.html`.

### Imágenes

- **Markdown Preview Enhanced: Image Helper**  
  Inserta el enlace de una imagen, copia un archivo de imagen al espacio de trabajo o sube una. [La documentación está aquí](image-helper.md).
  ![screen shot 2017-06-06 at 3 42 31 pm](https://user-images.githubusercontent.com/1908863/26850896-c43be8e2-4ace-11e7-802d-6a7b51bf3130.png)

- **Markdown Preview Enhanced: Show Uploaded Images**  
  Abre el archivo `image_history.md` de la [carpeta de configuración global](config.md).

### Ejecutar código

- **Markdown Preview Enhanced: Run Code Chunk**  
  <kbd>shift-enter</kbd>  
  Ejecuta el [Code Chunk](code-chunk.md) donde está el cursor.

- **Markdown Preview Enhanced: Run All Code Chunks**  
  <kbd>ctrl-shift-enter</kbd>  
  Ejecuta todos los [Code Chunks](code-chunk.md).

Los Code Chunks solo se ejecutan cuando el ajuste `enableScriptExecution` está activado.

### Cambiar un ajuste

- **Markdown Preview Enhanced: Toggle Scroll Sync**  
  Activa o desactiva la sincronización automática del scroll.

- **Markdown Preview Enhanced: Toggle Live Update**  
  Activa o desactiva la actualización en tiempo real. Mientras está desactivada, la vista previa solo se renderiza al guardar el archivo.

- **Markdown Preview Enhanced: Toggle Break On Single New Line**  
  Activa o desactiva el salto de línea en una sola línea nueva.

### Traducir

- **Markdown Preview Enhanced: Set AI Translation API Key**
- **Markdown Preview Enhanced: Translate Current Preview**
- **Markdown Preview Enhanced: Show Original Translation**  
  Traduce la vista previa al chino con el proveedor de IA que elijas. [La documentación está aquí](ai-translation.md).

### Servir y exportar una wiki

- **Markdown Preview Enhanced: Start Crossnote Server**, **Stop Crossnote Server**  
  Consulta las notas del espacio de trabajo en un navegador.

- **Markdown Preview Enhanced: Build standalone Wiki (HTML)**  
  Empaqueta las notas del espacio de trabajo en un solo archivo HTML. [La documentación está aquí](serve-and-wiki.md).

## En la vista previa

Haz **clic derecho** en la vista previa para abrir su menú contextual:

![context menu](https://user-images.githubusercontent.com/1908863/28199502-b9ba39c6-682b-11e7-8bb9-89661100389e.png)

- `Copy` (cuando hay texto seleccionado), `Open Graph View`, `Open in Browser`, `Translate` / `Show Original`.
- `Export`: `HTML`, `Chrome (Puppeteer)`, `PDF (Prince)`, `eBook`, `Pandoc`, `Save as Markdown` y `Wiki`. Consulta [Exportación de documentos](html.md).
- `Edit Markdown`: abre el archivo en el editor o en el editor dentro de la vista previa.
- `Zen Mode`: oculta los botones de los bloques, el editor dentro de la vista previa y el tiempo de lectura.
- `Image Helper`, `Sync Source`, `Zoom`.
- `Preview Theme`, `Code Block Theme`, `Reveal.js Theme`: cambian el ajuste del mismo nombre, en los ajustes de usuario.

Alrededor de la vista previa:

- Los botones de la parte superior derecha, que se muestran mientras el ratón está sobre la vista previa, vuelven al principio, actualizan la vista previa (se borra su caché y el archivo se renderiza de nuevo) y muestran u ocultan la tabla de contenidos.
- La barra inferior muestra el tiempo de lectura y tiene botones para la vista de grafo, los [retroenlaces (backlinks)](backlinks-and-graph.md), el zoom y el menú.
- <kbd>esc</kbd> muestra u oculta la tabla de contenidos al lado de la vista previa. En una presentación alterna la vista general.
- <kbd>ctrl-shift-s</kbd> con la vista previa enfocada desplaza el editor al texto que estás leyendo: la opción `Sync Source` del menú.
- Mantén pulsado <kbd>ctrl</kbd> (o <kbd>cmd</kbd>) y gira la rueda del ratón para hacer zoom en la vista previa. El zoom va del 20% al 500%; el menú y la barra inferior también tienen botones para ello. El ajuste `mouseWheelZoom` desactiva el zoom con la rueda.
- Haz clic en una imagen para mostrarla sobre toda la ventana. <kbd>esc</kbd> o un clic en el fondo la cierra.
- Pasa el ratón por un bloque para copiar su Markdown, editarlo en la vista previa o copiarlo al portapapeles como imagen.

La sincronización del scroll está activada por defecto: la vista previa sigue al cursor del editor y, al desplazar la vista previa, se desplaza el editor. Los ajustes `scrollSync`, `clickPreviewToRevealSource` y `highlightEditorSelectionInPreview` deciden qué se sincroniza.

## Atajos de teclado

| Atajo                                  | Funcionalidad                                                         |
| -------------------------------------- | --------------------------------------------------------------------- |
| <kbd>ctrl-shift-v</kbd>                | Abrir vista previa                                                    |
| <kbd>ctrl-k v</kbd>                    | Abrir vista previa al lado                                            |
| <kbd>ctrl-k shift-l</kbd>              | Abrir vista previa bloqueada al lado                                  |
| <kbd>ctrl-k ctrl-shift-l</kbd>         | Bloquear o desbloquear la vista previa                                |
| <kbd>ctrl-shift-s</kbd>                | Sincronizar vista previa (en el editor) / fuente (en la vista previa) |
| <kbd>shift-enter</kbd>                 | Ejecutar Code Chunk                                                   |
| <kbd>ctrl-shift-enter</kbd>            | Ejecutar todos los Code Chunks                                        |
| <kbd>esc</kbd> (en la vista previa)    | Mostrar u ocultar la tabla de contenidos                              |
| <kbd>ctrl</kbd>/<kbd>cmd</kbd> + rueda | Hacer zoom en la vista previa                                         |

## Configuración del paquete

### VS Code

Ejecuta `Preferences: Open Settings` y busca `@ext:shd101wyy.markdown-preview-enhanced` para ver todos los ajustes de la extensión. En `settings.json` los ajustes comienzan con `markdown-preview-enhanced.`.

![package settings](https://user-images.githubusercontent.com/1908863/28199551-2719acb8-682c-11e7-8163-e064ad8fe41c.png)

Todos los ajustes se describen en [Ajustes](settings.md).

### Atom

Para abrir la configuración del paquete, presiona <kbd>cmd-shift-p</kbd> y elige `Settings View: Open`, luego haz clic en `Packages`.

Busca `markdown-preview-enhanced` en `Installed Packages`:  
![screen shot 2017-06-06 at 3 57 22 pm](https://user-images.githubusercontent.com/1908863/26851561-d6b1ca30-4ad0-11e7-96fd-6e436b5de45b.png)

Haz clic en el botón `Settings`:

![screen shot 2017-07-14 at 12 35 13 am](https://user-images.githubusercontent.com/1908863/28199574-50595dbc-682c-11e7-9d94-264e46387da8.png)

[➔ Conceptos básicos de Markdown](markdown-basics.md)
