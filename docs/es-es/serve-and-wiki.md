# El servidor crossnote y la wiki independiente

Ambas funciones trabajan sobre los archivos Markdown de las carpetas del espacio de trabajo. Ninguna está disponible en VS Code para la Web.

## Servidor crossnote

Ejecuta `Markdown Preview Enhanced: Start Crossnote Server` para consultar y editar las notas del espacio de trabajo en una pestaña del navegador. VS Code muestra el mensaje `crossnote server is running at http://127.0.0.1:3000` con el botón `Open in browser`.

La página es la misma vista previa que la de la extensión, con la [configuración](config.md) del espacio de trabajo, en un editor propio:

- Elige un archivo con <kbd>ctrl-p</kbd> (o <kbd>cmd-p</kbd> en macOS), ábrelo en pestañas, divide la página en paneles y pasa al modo zen.
- La vista previa sigue al archivo: se renderiza de nuevo cuando el archivo cambia en el disco, lo haya cambiado el programa que sea.
- Edita la nota en el editor dentro de la vista previa; el archivo se escribe enseguida. Un clic en la casilla de una lista de tareas también escribe el archivo.
- Los [Code Chunks](code-chunk.md) se pueden ejecutar, las [exportaciones](html.md) del menú contextual funcionan y hay una [vista de grafo](backlinks-and-graph.md) de todo el espacio de trabajo.

El servidor escucha solo en `127.0.0.1`, así que no se puede alcanzar desde otro ordenador, y no pide contraseña. El puerto viene del ajuste `crossnoteServePort` (`3000` por defecto). Cuando el puerto por defecto está ocupado, se usa el siguiente libre; un puerto que elijas tú tiene que estar libre.

Ejecuta `Markdown Preview Enhanced: Stop Crossnote Server` para detenerlo. También se detiene al cerrar VS Code.

## Wiki independiente

Ejecuta `Markdown Preview Enhanced: Build standalone Wiki (HTML)`, o elige `Export` → `Wiki` en el menú contextual de la vista previa, para empaquetar las notas del espacio de trabajo en **un solo archivo HTML**. El archivo se abre en cualquier navegador: sin servidor, sin extensión.

- Contiene todos los archivos Markdown de las carpetas del espacio de trabajo (`.md`, `.markdown`, `.mdx`), cada uno renderizado por adelantado. `node_modules`, `.git` y las carpetas que empiezan por un punto se dejan fuera, igual que lo que excluye `.gitignore`.
- Se abre con el mismo editor que el servidor crossnote: pestañas, paneles divididos, el selector de archivos de <kbd>ctrl-p</kbd> (<kbd>cmd-p</kbd>), el modo zen.
- Los enlaces entre notas, los [wikilinks](markdown-basics.md?id=wikilinks), los diagramas, las matemáticas, la tabla de contenidos al lado, el zoom, la vista de grafo y los retroenlaces (backlinks) funcionan. Los temas de la vista previa, de los bloques de código y de las presentaciones se pueden cambiar en el menú contextual.
- Las imágenes locales se incrustan en el archivo. Las imágenes de la web se descargan una vez y también se incrustan (hasta 8 MB cada una); la que no se puede traer conserva su dirección.
- La wiki es de solo lectura: las notas no se pueden editar, los Code Chunks no se pueden ejecutar y no hay exportación.

Una nota que no se puede renderizar se deja fuera. Para una colección grande de notas el archivo crece mucho, ya que cada nota y cada imagen están en él. Las matemáticas que dibuja MathJax se cargan de un CDN, así que el lector tiene que estar en línea; KaTeX forma parte del archivo.

[➔ Configuración](config.md)
