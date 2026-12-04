# Wiskunde

**Markdown Preview Enhanced** gebruikt [KaTeX](https://github.com/Khan/KaTeX) of [MathJax](https://github.com/mathjax/MathJax) om wiskundige expressies te renderen.

KaTeX is sneller dan MathJax, maar mist veel functies die MathJax wel heeft. U kunt de [door KaTeX ondersteunde functies/symbolen](https://khan.github.io/KaTeX/function-support.html) raadplegen.

Standaard:

- Expressies binnen `$...$` of `\(...\)` worden inline gerenderd.
- Expressies binnen `$$...$$` of `\[...\]` of <code>```math</code> worden als blok gerenderd.

![](https://cloud.githubusercontent.com/assets/1908863/14398210/0e408954-fda8-11e5-9eb4-562d7c0ca431.gif)

U kunt uw wiskundige rendermethode kiezen en wiskundige scheidingstekens wijzigen via het [instellingenpaneel van het pakket](usages.md?id=pakketinstellingen).

De opties van MathJax en van KaTeX worden gewijzigd in het [config.js](config.md)-script: `mathjaxConfig` wordt aan MathJax gegeven, en `katexConfig` aan KaTeX. MathJax wordt geladen vanaf het adres van de instelling `mathjaxScriptSrc`.

[➔ Diagrammen](diagrams.md)
