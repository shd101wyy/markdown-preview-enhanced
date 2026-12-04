# Traducción con IA

Markdown Preview Enhanced puede mostrar la vista previa de una nota traducida al chino por un proveedor de IA que elijas. La traducción ocupa el lugar del texto original en la vista previa; el archivo no se cambia.

## Puesta en marcha

1. Establece los ajustes `aiTranslationProvider` y `aiTranslationModel`, por ejemplo `openai` y `gpt-4o-mini`. El proveedor es un identificador de la lista de proveedores de [`@earendil-works/pi-ai`](https://www.npmjs.com/package/@earendil-works/pi-ai), por ejemplo `openai`, `anthropic`, `deepseek`, `minimax-cn`, `google`, `groq`, `mistral`, `openrouter`, `xai` o `zai`.
2. Ejecuta `Markdown Preview Enhanced: Set AI Translation API Key` e introduce la clave de ese proveedor. La clave se guarda en el almacenamiento secreto de VS Code, no en un archivo.

No se envía nada al proveedor hasta que traduces una nota.

## Traducir una nota

Abre la vista previa de una nota y ejecuta `Markdown Preview Enhanced: Translate Current Preview`, o haz clic derecho en la vista previa y elige `Translate`.

- La primera traducción de una nota envía el documento entero en una sola petición. La vista previa muestra la traducción mientras llega.
- Una traducción posterior solo envía los bloques que cambiaron desde la anterior. Los bloques traducidos se guardan en caché en la carpeta `ai-translation-cache/blocks` de la [carpeta de configuración global](config.md), para el proveedor y el modelo que los tradujo.
- La tabla de contenidos de la vista previa es la del documento traducido. Las [exportaciones](html.md) escriben el archivo original del disco; la traducción no se exporta.
- Las peticiones se escriben en el canal de salida `MPE AI Translation`.

Con el ajuste `aiTranslationAutoUpdate` activado, los bloques que cambiaron se traducen de nuevo 3 segundos después de que dejes de escribir, mientras la vista previa muestra una traducción. Está desactivado por defecto, para que no se haga ninguna petición sin tu acción.

## Mostrar el original

Ejecuta `Markdown Preview Enhanced: Show Original Translation`, o haz clic derecho en la vista previa y elige `Show Original`. El botón que actualiza la vista previa también termina una traducción.

> El idioma de la traducción es el chino. No se puede cambiar.
>
> El elemento `Translate` del menú no se muestra en VS Code para la Web.

[➔ Ajustes](settings.md)
