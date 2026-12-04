# Exportación con Chrome (Puppeteer)

## Instalación

Necesitas tener el [navegador Chrome](https://www.google.com/chrome/) instalado.

> Hay una configuración de extensión llamada `chromePath` que te permite especificar la ruta al ejecutable de Chrome. Por defecto no necesitas modificarla. La extensión MPE buscará la ruta automáticamente.

La exportación no está disponible en VS Code para la Web.

## Uso

Haz clic derecho en la vista previa, luego elige `Chrome (Puppeteer)`. Luego elige `PDF`, `PNG` o `JPEG`. El archivo `<name>.pdf`, `<name>.png` o `<name>.jpeg` se escribe junto al archivo Markdown.

Una presentación se imprime con una página por diapositiva. Consulta [Presentación](presentation.md).

## Configurar Puppeteer

Puedes escribir la configuración de exportación [PDF](https://pptr.dev/api/puppeteer.pdfoptions) y [Screenshot](https://pptr.dev/api/puppeteer.screenshotoptions) dentro del front-matter. Por ejemplo:

```yaml
---
puppeteer:
  landscape: true
  format: "A4"
  timeout: 3000 # <= Configuración especial, que significa esperar 3000 ms
---

```

Por defecto un PDF tiene un margen de `1cm` en cada lado, y la página entera se escribe en un archivo PNG o JPEG.

Los ajustes `chromePath`, `puppeteerArgs` y `puppeteerWaitForTimeout` se describen en [Ajustes](settings.md). Un PDF solo imprime su fondo cuando `printBackground` está activado.

## Exportar al guardar

```yaml
---
export_on_save:
  puppeteer: true # exporta un PDF al guardar
  # puppeteer: "png" # exporta un archivo PNG al guardar
  # puppeteer: ["pdf", "png"] # exporta ambos al guardar
---

```

## Personalizar CSS

<kbd>cmd-shift-p</kbd> luego ejecuta el comando `Markdown Preview Enhanced: Customize CSS (Global)` para abrir el archivo `style.less`, luego añade y modifica las siguientes líneas:

```less
.markdown-preview.markdown-preview {
  @media print {
    // tu código aquí
  }
}
```
