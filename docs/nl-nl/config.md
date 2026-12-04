# Configuratie

De extensie wordt geconfigureerd door zijn [instellingen](settings.md) en door vier bestanden: `config.js`, `style.less`, `parser.js` en `head.html`. Elk bestand bestaat in een globale en een werkruimteversie. Een bestand van de werkruimte wordt toegevoegd aan het globale, en de twee samen worden toegevoegd aan de instellingen.

## Globaal

Er is een globaal `config.js`-script dat kan worden gebruikt om de Markdown Preview Enhanced-extensie te configureren. U kunt de opdracht `Markdown Preview Enhanced: Open Config Script (Global)` uitvoeren om het te openen.

- Voor Windows bevindt het zich op `%USERPROFILE%\.crossnote\config.js`.
- Voor macOS en Linux bevindt het zich op `$XDG_CONFIG_HOME/crossnote/config.js` als de variabele `XDG_CONFIG_HOME` is ingesteld, anders op `$HOME/.local/state/crossnote/config.js`.

De instelling `configPath` wijst de extensie naar een andere map.

Hieronder is een voorbeeld van het `config.js`-script:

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

Het script moet evalueren tot een object, daarom staat het tussen haakjes. Het draait in een sandbox: het kan geen bestanden lezen en geen programma's uitvoeren, en alleen het object dat het teruggeeft wordt gebruikt.

U kunt meer configuraties aan dit script toevoegen. Een lijst met beschikbare configuraties is [hier](https://github.com/shd101wyy/crossnote#notebook-configuration) te vinden.

## Werkruimte

U kunt de Markdown Preview Enhanced-extensie ook voor elke werkruimte configureren. U kunt de opdracht `Markdown Preview Enhanced: Open Config Script (Workspace)` uitvoeren om het te openen. Het bestand is `.crossnote/config.js` in de map van de werkruimte. Zijn waarden komen na die van het globale script.

De andere bestanden van de werkruimte staan in dezelfde `.crossnote`-map. Elk ervan wordt geopend door een `Global`- en een `Workspace`-opdracht:

| Bestand      | Wat het doet                                                            | Pagina                                         |
| ------------ | ----------------------------------------------------------------------- | ---------------------------------------------- |
| `style.less` | De stijl van de voorbeeldweergave.                                      | [CSS aanpassen](customize-css.md)              |
| `parser.js`  | Wordt uitgevoerd voordat en nadat de voorbeeldweergave wordt gerenderd. | [Markdown-parser uitbreiden](extend-parser.md) |
| `head.html`  | Wordt in de `<head>` van de voorbeeldweergave geschreven.               | Deze pagina                                    |

`head.html` accepteert `<style>`-, `<link>`- en `<meta>`-tags. Een `<script>`-tag wordt alleen uitgevoerd wanneer de instelling `enablePreviewScripts` aan staat en het script een bestand is binnen de werkruimte of naast de globale `config.js`.

## Wat een `config.js` niet kan instellen

Een `config.js` van een werkruimte hoort bij de repository, dus het wordt niet vertrouwd met wat op uw computer wordt uitgevoerd. Deze sleutels worden alleen uit de [instellingen](settings.md) van VS Code gelezen. Een `config.js` die ze instelt — het globale ook — wordt genegeerd:

```text
enableScriptExecution, chromePath, pandocPath, imageMagickPath, markdownYoBinaryPath,
pandocArguments, latexEngine, d2Path, plantumlJarPath, puppeteerArgs, mathjaxScriptSrc,
jsdelivrCdnHost
```

- Van `mathjaxConfig` worden alleen de items gelezen die bepalen hoe wiskunde wordt getekend. Waar MathJax vandaan wordt geladen, komt uit de instelling `mathjaxScriptSrc`.
- Het thema van de voorbeeldweergave komt uit de instelling `previewTheme`.
- De instelling `enableScriptExecution` is het enige dat een notitie een programma laat uitvoeren: een [Code Chunk](code-chunk.md), de `pandoc_args` van een notitie, de JavaScript-bestanden die het importeert. Schakel het alleen in voor bestanden die u vertrouwt.

[➔ CSS aanpassen](customize-css.md)
