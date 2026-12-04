# Instalación en VS Code

Hay varias formas de instalar este paquete.

## Instalar desde VS Code (Recomendado)

Abre el editor **vscode**, busca `markdown-preview-enhanced` en `Extensions`, luego haz clic en el botón `Install`. La extensión necesita VS Code `1.82` o posterior.

También puedes instalar esta extensión en VS Code para la Web. Abre [VS Code for the web](https://vscode.dev/), busca `markdown-preview-enhanced` en `Extensions`, luego haz clic en el botón `Install`.

![screen shot 2017-07-14 at 12 23 32 am](https://user-images.githubusercontent.com/1908863/28199365-bb03a570-682a-11e7-8f65-d7d2b258d583.png)

## VS Code para la Web

En [VS Code for the Web](https://vscode.dev/) la vista previa, los diagramas, las matemáticas, los wikilinks, los retroenlaces y la vista de grafo funcionan como en VS Code de escritorio. Una extensión web no puede ejecutar programas en tu ordenador, así que ahí faltan algunas cosas:

- toda [exportación](html.md), y `Open in Browser`;
- el analizador `pandoc`, y los diagramas [D2](diagrams.md?id=d2);
- el [Ayudante de imágenes](image-helper.md), el [servidor crossnote y la wiki independiente](serve-and-wiki.md);
- los comandos `Create TOC`, `Show Uploaded Images`, y los que abren un archivo de configuración: `Customize CSS`, `Open Config Script`, `Extend Parser`, `Customize Preview Html Head`. Los archivos de la carpeta `.crossnote` del espacio de trabajo surten efecto cuando los creas tú mismo.

## Instalar desde GitHub

- Descarga el archivo `markdown-preview-enhanced-*.vsix` desde [Releases](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/releases).
- Abre **vscode**, ejecuta `Extension: Install from VSIX`, luego elige el archivo `*.vsix` que acabas de descargar.

## Configuración con DevContainer

[DocuKit](https://github.com/logwolvy/docukit) permite una experiencia sin complicaciones sin necesidad de instalar manualmente MPE y sus dependencias.

[➔ Usos](usages.md)
