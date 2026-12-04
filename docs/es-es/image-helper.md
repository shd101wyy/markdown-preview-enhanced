# Ayudante de imágenes

El ayudante de imágenes te ayuda a copiar y subir tus imágenes rápidamente.

## Usos

Para abrir el ayudante de imágenes, puedes ejecutar el comando `Markdown Preview Enhanced: Image Helper`, o hacer clic derecho en la vista previa y elegir la opción `Image Helper`. El ayudante se abre dentro de la vista previa, así que tiene que haber un archivo Markdown abierto con su vista previa a la vista.

![Screen Shot 2017-08-06 at 10.06.48 PM](https://i.loli.net/2017/08/07/5987d95bae68b.png)

- **Link**: escribe la dirección de una imagen y pulsa <kbd>enter</kbd>. Se inserta un enlace a la imagen en el editor.
- **Copy image to … folder**: suelta archivos de imagen sobre la caja, o haz clic en ella para elegir archivos. Cada archivo se copia a la carpeta del ajuste `imageFolderPath` — `assets` en la raíz del espacio de trabajo por defecto — y se inserta un enlace a él.
- **Upload**: suelta archivos de imagen sobre la caja, o haz clic en ella para elegir archivos. Cada archivo se sube y se inserta un enlace a él. El cuadro desplegable elige el servicio, que es el ajuste `imageUploader`: `imgur`, `sm.ms` o `qiniu`. Qiniu necesita los ajustes `qiniuAccessKey`, `qiniuSecretKey`, `qiniuBucket` y `qiniuDomain`.

El comando `Markdown Preview Enhanced: Show Uploaded Images` abre el archivo `image_history.md` de la [carpeta de configuración global](config.md).

> Pegar una imagen en el editor, o soltar un archivo de imagen sobre el editor, no está soportado en VS Code. Usa para ello el ayudante de imágenes.

Los ajustes se describen en [Ajustes](settings.md).

[➔ Traducción con IA](ai-translation.md)
