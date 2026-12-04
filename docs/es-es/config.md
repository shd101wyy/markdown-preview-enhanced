# Configuración

La extensión se configura mediante sus [ajustes](settings.md) y mediante cuatro archivos: `config.js`, `style.less`, `parser.js` y `head.html`. Cada archivo existe en una versión global y en una del espacio de trabajo. Un archivo del espacio de trabajo se añade al global, y los dos se añaden a los ajustes.

## Global

Hay un script global `config.js` que se puede usar para configurar la extensión Markdown Preview Enhanced. Puedes ejecutar el comando `Markdown Preview Enhanced: Open Config Script (Global)` para abrirlo.

- En Windows, se encuentra en `%USERPROFILE%\.crossnote\config.js`.
- En macOS y Linux, se encuentra en `$XDG_CONFIG_HOME/crossnote/config.js` si la variable `XDG_CONFIG_HOME` está establecida; si no, en `$HOME/.local/state/crossnote/config.js`.

El ajuste `configPath` apunta la extensión a otra carpeta.

A continuación se muestra un ejemplo del script `config.js`:

```javascript
({
  katexConfig: {
    macros: {},
  },

  mathjaxConfig: {
    tex: {},
    options: {},
    loader: {},
  },

  mermaidConfig: {
    startOnLoad: false,
  },
});
```

El script tiene que evaluar a un objeto, por eso se escribe entre paréntesis. Se ejecuta en un sandbox: no puede leer archivos ni ejecutar programas, y solo se usa el objeto que devuelve.

Puedes añadir más configuraciones a este script. Una lista de configuraciones disponibles se puede encontrar [aquí](https://github.com/shd101wyy/crossnote#notebook-configuration).

## Espacio de trabajo

También puedes configurar la extensión Markdown Preview Enhanced para cada espacio de trabajo. Puedes ejecutar el comando `Markdown Preview Enhanced: Open Config Script (Workspace)` para abrirlo. El archivo es `.crossnote/config.js` en la carpeta del espacio de trabajo. Sus valores van después de los del script global.

Los demás archivos del espacio de trabajo están en la misma carpeta `.crossnote`. Cada uno se abre con un comando `Global` y un comando `Workspace`:

| Archivo      | Qué hace                                                        | Página                                             |
| ------------ | --------------------------------------------------------------- | -------------------------------------------------- |
| `style.less` | El estilo de la vista previa.                                   | [Personalizar CSS](customize-css.md)               |
| `parser.js`  | Se ejecuta antes y después de que se renderice la vista previa. | [Extender el Parser de Markdown](extend-parser.md) |
| `head.html`  | Se escribe en el `<head>` de la vista previa.                   | Esta página                                        |

`head.html` acepta etiquetas `<style>`, `<link>` y `<meta>`. Una etiqueta `<script>` solo se ejecuta cuando el ajuste `enablePreviewScripts` está activado y el script es un archivo dentro del espacio de trabajo o junto al `config.js` global.

## Lo que un `config.js` no puede establecer

Un `config.js` de un espacio de trabajo pertenece al repositorio, así que no se le confía lo que se ejecuta en tu máquina. Estas claves se leen solo de los [ajustes](settings.md) de VS Code. Un `config.js` que las establece — también el global — se ignora:

```text
enableScriptExecution, chromePath, pandocPath, imageMagickPath, markdownYoBinaryPath,
pandocArguments, latexEngine, d2Path, plantumlJarPath, puppeteerArgs, mathjaxScriptSrc,
jsdelivrCdnHost
```

- De `mathjaxConfig`, solo se leen las entradas que eligen cómo se dibujan las matemáticas. De dónde se carga MathJax viene del ajuste `mathjaxScriptSrc`.
- El tema de la vista previa viene del ajuste `previewTheme`.
- El ajuste `enableScriptExecution` es lo único que permite que una nota ejecute un programa: un [Code Chunk](code-chunk.md), los `pandoc_args` de una nota, los archivos JavaScript que importa. Actívalo solo para archivos de confianza.

[➔ Personalizar CSS](customize-css.md)
