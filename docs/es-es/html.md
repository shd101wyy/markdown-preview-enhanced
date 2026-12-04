# Exportación HTML

## Uso

Haz clic derecho en la vista previa, haz clic en la pestaña `HTML`.  
Luego elige:

- `HTML (offline)`
  Elige esta opción si solo vas a usar este archivo HTML localmente.
- `HTML (cdn hosted)`
  Elige esta opción si deseas desplegar tu archivo HTML de forma remota.

![screen shot 2017-07-14 at 1 14 28 am](https://user-images.githubusercontent.com/1908863/28200455-d5a12d60-6831-11e7-8572-91d3845ce8cf.png)

El archivo `<name>.html` se escribe junto al archivo Markdown. `HTML (offline)` mete los scripts y los estilos en el archivo; aun así MathJax se carga de un CDN.

## Configuración

Valores predeterminados:

```yaml
---
html:
  embed_local_images: false
  embed_svg: true
  offline: false
  toc: undefined
  export_color_scheme: theme

print_background: false
---

```

Si `embed_local_images` se establece en `true`, todas las imágenes locales se incrustarán en formato `base64`.

Para generar el TOC en la barra lateral necesitas establecer [enableScriptExecution](settings.md) en los ajustes de la extensión.

Si `toc` se establece en `false`, el TOC de la barra lateral estará desactivado. Si `toc` se establece en `true`, el TOC de la barra lateral estará habilitado y visible. Si `toc` no se especifica, el TOC de la barra lateral estará habilitado pero no visible.

`export_color_scheme` es `theme` o `auto`, como el ajuste [exportColorScheme](settings.md). `auto` hace que el archivo siga el esquema de color del sistema del lector.

La exportación no está disponible en VS Code para la Web.

## Exportar al guardar

Agrega el front-matter como se muestra a continuación:

```yaml
---
export_on_save:
  html: true
---

```

Así, el archivo HTML se generará cada vez que guardes tu archivo Markdown.
