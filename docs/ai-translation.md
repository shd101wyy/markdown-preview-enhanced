# AI Translation

Markdown Preview Enhanced can show the preview of a note translated into Chinese by an AI provider of your choice. The translation takes the place of the original text in the preview; the file itself is not changed.

## Set it up

1. Set the settings `aiTranslationProvider` and `aiTranslationModel`, for example `openai` and `gpt-4o-mini`. The provider is an id of the provider list of [`@earendil-works/pi-ai`](https://www.npmjs.com/package/@earendil-works/pi-ai), for example `openai`, `anthropic`, `deepseek`, `minimax-cn`, `google`, `groq`, `mistral`, `openrouter`, `xai` or `zai`.
2. Run `Markdown Preview Enhanced: Set AI Translation API Key` and enter the key of that provider. The key is kept in the secret storage of VS Code, not in a file.

Nothing is sent to the provider until you translate a note.

## Translate a note

Open the preview of a note, then run `Markdown Preview Enhanced: Translate Current Preview`, or right-click the preview and choose `Translate`.

- The first translation of a note sends the whole document in one request. The preview shows the translation while it arrives.
- A translation that comes later sends only the blocks that changed since the last one. Translated blocks are cached in the folder `ai-translation-cache/blocks` of the [global configuration folder](config.md), for the provider and the model that translated them.
- The table of contents of the preview is that of the translated document. The [exports](html.md) write the original file from the disk; the translation is not exported.
- The requests are written to the output channel `MPE AI Translation`.

With the setting `aiTranslationAutoUpdate` on, the blocks that changed are translated again 3 seconds after you stop typing, while the preview shows a translation. It is off by default, so that no request is made without your action.

## Show the original

Run `Markdown Preview Enhanced: Show Original Translation`, or right-click the preview and choose `Show Original`. The button that refreshes the preview ends a translation too.

> The language of the translation is Chinese. It cannot be changed.
>
> The `Translate` item of the menu is not shown in VS Code for the Web.

[➔ Settings](settings.md)
