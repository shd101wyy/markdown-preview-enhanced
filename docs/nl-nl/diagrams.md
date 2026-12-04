# Diagrammen

**Markdown Preview Enhanced** ondersteunt het renderen van `flow charts`, `sequence diagrams`, `mermaid`, `pele`, `PlantUML`, `WaveDrom`, `Bitfield`, `GraphViz`, `Vega & Vega-lite`, `D2`, `TikZ`, `WebSequenceDiagrams` en `Kroki`-diagrammen.
U kunt ook `Python Matplotlib`, `Plotly` en allerlei andere grafieken en diagrammen renderen met behulp van [Code Chunk](code-chunk.md).

Een diagram wordt geschreven in een afgebakend codeblok waarvan de taal het diagram noemt. [Attributen](#attributen) tussen accolades na de taal veranderen hoe het wordt getekend. Hoe een diagram in een export terechtkomt, staat aan het eind van deze pagina beschreven.

## Mermaid

Markdown Preview Enhanced gebruikt [mermaid](https://github.com/knsv/mermaid) om stroomdiagrammen, sequentiediagrammen, klassendiagrammen, toestandsdiagrammen, gantt-diagrammen en meer te renderen.

- Een codeblok met `mermaid`-notatie wordt gerenderd door [mermaid](https://github.com/knsv/mermaid).
- Raadpleeg de [mermaid-documentatie](https://mermaid.js.org/intro/) voor meer informatie over de diagrammen en hoe u ze maakt.
  ![screen shot 2017-06-05 at 8 04 58 pm](https://cloud.githubusercontent.com/assets/1908863/26809423/42afb410-4a2a-11e7-8a18-57e7c67caa9f.png)

Het thema van de diagrammen komt uit de instelling `mermaidTheme`: `default`, `dark`, `forest`, `neutral` of `null`.

Om meer te veranderen, voegt u een `mermaidConfig`-object toe aan het [config.js](config.md)-script. Het wordt aan `mermaid.initialize` doorgegeven, en een `theme` erin gaat vóór de instelling `mermaidTheme`:

```javascript
({
  mermaidConfig: {
    theme: "base",
    themeVariables: {
      primaryColor: "#ffe8a3",
    },
  },
});
```

U kunt ook pictogramlogo's registreren in head.html (geopend via de opdracht `Markdown Preview Enhanced: Customize Preview Html Head (Global)` of `(Workspace)`). Het script wordt alleen uitgevoerd wanneer de instelling `enablePreviewScripts` aan staat:

```html
<script type="text/javascript">
  const configureMermaidIconPacks = () => {
    window["mermaid"].registerIconPacks([
      {
        name: "logos",
        loader: () =>
          fetch(
            "https://unpkg.com/@iconify-json/logos/icons.json",
          ).then((res) => res.json()),
      },
    ]);
  };

  if (document.readyState !== "loading") {
    configureMermaidIconPacks();
  } else {
    document.addEventListener("DOMContentLoaded", () => {
      configureMermaidIconPacks();
    });
  }
</script>
```

## Pele

Een `pele`-codeblok bevat dezelfde Mermaid-syntax, maar wordt getekend door [pele](https://pele.run) in plaats van mermaid.js. Pele is een kleine en snelle renderer van Mermaid-syntax; het ondersteunt elk diagramtype dat Mermaid heeft.

````markdown
```pele
flowchart LR
  A[Write] --> B[Preview] --> C[Export]
```
````

- Een diagram wordt in één keer getekend, samen met de rest van de pagina, en neemt zijn kleuren van de pagina, licht of donker.
- Een fence met dubbele punt (`:::pele`) en een import (`@import "diagram.pele"`, zie [Bestandsimport](file-imports.md)) werken ook.
- `{code_block=true}` toont de broncode in plaats van het diagram.
- Een `--pele-*`-variabele die in de stijl van de voorbeeldweergave wordt gezet, geeft de diagrammen een andere stijl, bijvoorbeeld in [style.less](customize-css.md):

```less
:root {
  --pele-accent: #e0820c;
  --pele-border: #e0820c;
}
```

- Een diagram dat niet getekend kan worden, toont zijn fout als tekst, met vermelding van de regel.

Pele werkt in de voorbeeldweergave, de [crossnote-server en de standalone wiki](serve-and-wiki.md), presentaties, de HTML-export en de Chrome-PDF-export. In de pandoc- en de Markdown-export wordt het een afbeelding.

## PlantUML

Markdown Preview Enhanced gebruikt [PlantUML](https://plantuml.com/) om meerdere soorten grafieken te maken.

- Een codeblok met `puml`- of `plantuml`-notatie wordt gerenderd door [PlantUML](https://plantuml.com/).
- U kunt [Graphviz](https://www.graphviz.org/) installeren (niet verplicht) om alle diagramtypen te genereren.
- Bij de extensie komt geen `plantuml.jar`. Stel ofwel `plantumlJarPath` in op het pad van `plantuml.jar` ([download](https://plantuml.com/download)); **Java** is er dan voor nodig — of stel `plantumlServer` in op een PlantUML-server, bijvoorbeeld `https://kroki.io/plantuml/svg/`. VS Code for the Web kan alleen de server gebruiken.

![screen shot 2017-06-05 at 8 05 55 pm](https://cloud.githubusercontent.com/assets/1908863/26809436/65414084-4a2a-11e7-91ee-7b03b0496513.png)

Als `@start...` niet wordt gevonden, wordt `@startuml ... @enduml` automatisch ingevoegd.

## WaveDrom

Markdown Preview Enhanced gebruikt [WaveDrom](https://wavedrom.com/) om digitale timingdiagrammen te maken.

- Een codeblok met `wavedrom`-notatie wordt gerenderd door [WaveDrom](https://github.com/drom/wavedrom).

![screen shot 2017-06-05 at 8 07 30 pm](https://cloud.githubusercontent.com/assets/1908863/26809462/9dc3eb96-4a2a-11e7-90e7-ad6bcb8dbdb1.png)

[Bitfield](https://github.com/wavedrom/bitfield)-diagrammen worden ook ondersteund. Gebruik `bitfield` of `bit-field` als taalidentifier.

## GraphViz

Markdown Preview Enhanced gebruikt [Viz.js](https://github.com/mdaines/viz.js) om [dot-taaldiagrammen](https://tinyurl.com/kjoouup) te renderen.

- Een codeblok met `viz`- of `dot`-notatie wordt gerenderd door [Viz.js](https://github.com/mdaines/viz.js).
- U kunt verschillende engines kiezen door `{engine="..."}` op te geven. De engines `circo`, `dot`, `neato`, `osage` of `twopi` worden ondersteund. De standaard engine is `dot`.

![screen shot 2018-03-18 at 3 18 17 pm](https://user-images.githubusercontent.com/1908863/37570596-a565306e-2abf-11e8-8904-d73306f675ec.png)

## D2

Markdown Preview Enhanced gebruikt [D2](https://d2lang.com/) om diagrammen te renderen. D2 is een declaratieve diagramtaal die tekst omzet in diagrammen.

- [D2](https://d2lang.com/) moet geïnstalleerd zijn en beschikbaar in uw `PATH` (of geconfigureerd via `d2Path` in de instellingen).
- Een codeblok met `d2`-notatie wordt gerenderd door [D2](https://d2lang.com/).
- Raadpleeg de [D2-documentatie](https://d2lang.com/tour/intro/) voor de volledige syntaxreferentie.

U kunt de lay-outengine, het thema en de schetsstijl per codeblok overschrijven:
![d2-test](https://github.com/user-attachments/assets/809cc0e7-e7a0-4637-9a4d-3992edab725d)

| Attribuut | Beschrijving                                                        | Standaard |
| --------- | ------------------------------------------------------------------- | --------- |
| `layout`  | Lay-outengine: `dagre`, `elk`, `tala`                               | `dagre`   |
| `theme`   | Thema ID-nummer (zie [D2-thema's](https://d2lang.com/tour/themes/)) | `0`       |
| `sketch`  | Renderen in handgetekende / schetsstijl                             | `false`   |

Globale standaardwaarden kunnen worden geconfigureerd in [pakketinstellingen](usages.md?id=pakketinstellingen):

| Instelling | Beschrijving                          | Standaard |
| ---------- | ------------------------------------- | --------- |
| `d2Path`   | Pad naar het uitvoerbare bestand `d2` | `d2`      |
| `d2Layout` | Standaard lay-outengine               | `dagre`   |
| `d2Theme`  | Standaard thema ID                    | `0`       |
| `d2Sketch` | Standaard schetsmodus                 | `false`   |

> **Opmerking:** D2-rendering vereist dat de `d2` CLI op uw machine is geïnstalleerd. Als deze niet wordt gevonden, wordt het codeblok weergegeven als platte tekst. Zie de [D2-installatiegids](https://d2lang.com/tour/install/) voor instructies. D2 is niet beschikbaar in VS Code for the Web.

## TikZ

Markdown Preview Enhanced ondersteunt het renderen van [TikZ](https://tikz.dev/)-diagrammen via `tikz`-afgebakende codeblokken.

- In Node.js (desktop VS Code): rendert TikZ naar SVG aan de serverzijde met behulp van [node-tikzjax](https://github.com/prinsss/node-tikzjax), met caching.
- In web (VS Code web-extensie) en HTML-export: valt terug op client-side rendering via [tikzjax.com](https://tikzjax.com).
- Als `\begin{document}...\end{document}` niet aanwezig is, wordt dit automatisch toegevoegd.
- Laadt automatisch de basis-TeX-pakketten: `amsmath`, `amssymb`, `amsfonts`, `amstext`, `array`.
- Detecteert en laadt automatisch gespecialiseerde pakketten: `tikz-cd` (voor `\begin{tikzcd}`), `pgfplots` (voor `\begin{axis}`), `circuitikz` (voor `\begin{circuitikz}`), `chemfig` (voor `\chemfig`), `tikz-3dplot` (voor `\tdplotsetmaincoords`).

Opties per blok, ondersteund in de info-tekenreeks van de fence:

| Optie                               | Beschrijving                                            | Geaccepteerde waarden         |
| ----------------------------------- | ------------------------------------------------------- | ----------------------------- |
| `texPackages` / `tex_packages`      | Aanvullende TeX-pakketten om te laden                   | Door komma's gescheiden lijst |
| `tikzLibraries` / `tikz_libraries`  | TikZ-bibliotheken om te laden                           | Door komma's gescheiden lijst |
| `addToPreamble` / `add_to_preamble` | Aangepaste LaTeX-code om aan de preambule toe te voegen | LaTeX-tekenreeks              |
| `showConsole` / `show_console`      | Console-uitvoer weergeven                               | `true` / `false`              |
| `embedFontCss` / `embed_font_css`   | Lettertype-CSS insluiten                                | `true` / `false`              |
| `fontCssUrl` / `font_css_url`       | Aangepaste lettertype-CSS-URL                           | URL-tekenreeks                |

> **Opmerking:** TikZ-rendering vereist netwerktoegang voor client-side rendering (tikzjax.com). Server-side rendering met node-tikzjax werkt offline na de initiële installatie.

## WebSequenceDiagrams

Markdown Preview Enhanced ondersteunt het renderen van [WebSequenceDiagrams](https://www.websequencediagrams.com/) via `wsd`-afgebakende codeblokken.

- Een codeblok met `wsd`-notatie wordt gerenderd door [WebSequenceDiagrams](https://www.websequencediagrams.com/).
- Het attribuut `style` kiest de vormgeving van het diagram: `default`, `modern-blue` of `napkin`, bijvoorbeeld `wsd {style="napkin"}`.
- De instellingen `webSequenceDiagramsApiKey` en `webSequenceDiagramsServer` staan bij de [pakketinstellingen](usages.md?id=pakketinstellingen). Voor brede diagrammen is een API-sleutel nodig.

> **Opmerking:** WebSequenceDiagrams-rendering vereist netwerktoegang tot websequencediagrams.com.

## Vega en Vega-lite

Markdown Preview Enhanced ondersteunt **statische** [vega](https://vega.github.io/vega/)- en [vega-lite](https://vega.github.io/vega-lite/)-diagrammen.

- Een codeblok met `vega`-notatie wordt gerenderd door [vega](https://vega.github.io/vega/).
- Een codeblok met `vega-lite`-notatie wordt gerenderd door [vega-lite](https://vega.github.io/vega-lite/).
- Zowel `JSON`- als `YAML`-invoer worden ondersteund.
- Voeg `{interactive=true}` toe zodat de lezer met het diagram kan interageren in de voorbeeldweergave en in presentaties.

![screen shot 2017-07-28 at 7 59 58 am](https://user-images.githubusercontent.com/1908863/28718265-d023e1c2-736a-11e7-8678-a29704f3a23c.png)

U kunt ook een `JSON`- of `YAML`-bestand via [@import](file-imports.md) als `vega`-diagram inlezen, bijvoorbeeld:

```markdown
@import "your_vega_source.json" {as="vega"}
@import "your_vega_lite_source.json" {as="vega-lite"}
```

## Kroki

Markdown Preview Enhanced ondersteunt [Kroki](https://kroki.io/), dat verschillende soorten diagrammen ondersteunt. Stel gewoon `kroki=true` of `kroki=DIAGRAM_TYPE` in de codeblokattributen in om het te activeren.

````markdown
```blockdiag {kroki=true}
blockdiag {
  Kroki -> generates -> "Block diagrams";
  Kroki -> is -> "very easy!";

  Kroki [color = "greenyellow"];
  "Block diagrams" [color = "pink"];
  "very easy!" [color = "orange"];
}
```

```javascript {kroki="wavedrom"}
{
  signal: [
    { name: "clk", wave: "p.....|..." },
    {
      name: "Data",
      wave: "x.345x|=.x",
      data: ["head", "body", "tail", "data"],
    },
    { name: "Request", wave: "0.1..0|1.0" },
    {},
    { name: "Acknowledge", wave: "1.....|01." },
  ];
}
```
````

## CSV

Een codeblok met `csv`-notatie wordt gerenderd als een tabel. De eerste rij is de tabelkop.

````markdown
```csv
name,city,note
Ali,Lahore,"big, busy"
Sara,Karachi,42
```
````

- Omring een waarde met dubbele aanhalingstekens als deze een komma bevat.
- Het scheidingsteken wordt automatisch gedetecteerd, dus data gescheiden door `;` werkt ook.
- Cellen worden als platte tekst weergegeven: HTML of Markdown in een cel wordt niet gerenderd.
- Als de CSV niet geparseerd kan worden, bijvoorbeeld door een niet-afgesloten aanhalingsteken, wordt de foutmelding in plaats van de tabel getoond.

Om een `.csv`-bestand als tabel te renderen, gebruikt u in plaats daarvan [@import](file-imports.md).

## Attributen

Als u grafieken niet wilt renderen maar alleen het codeblok wilt weergeven, kunt u `{code_block=true}` toevoegen zoals hieronder:

    ```mermaid {code_block=true}
    // uw mermaid-code hier
    ```

Elk diagram ondersteunt deze attributen:

| Attribuut        | Beschrijving                                                                     |
| ---------------- | -------------------------------------------------------------------------------- |
| `code_block`     | `true` toont de broncode in plaats van het diagram.                              |
| `hide`           | `true` verbergt de broncode; alleen het diagram wordt getoond.                   |
| `output_first`   | `true` zet het diagram vóór de broncode.                                         |
| `class`, `id`    | Worden naar het element rond het diagram geschreven.                             |
| `align`, `width` | Worden, zoals elk ander attribuut, naar het element rond het diagram geschreven. |

Bijvoorbeeld:

    ```puml {align="center"}
    a->b
    ```

hiermee wordt het puml-diagram in het midden van de voorbeeldweergave geplaatst.

## Diagrammen in exports

De HTML-export, de [Chrome (Puppeteer)-export](puppeteer.md) en de [standalone wiki](serve-and-wiki.md) tekenen elk diagram.

In de [pandoc](pandoc.md)-export en in de [GFM Markdown](markdown.md)-export worden de diagrammen die een script in de pagina tekent opgeslagen als PNG-afbeeldingen: `mermaid`, `pele`, `wavedrom`, `puml` en `plantuml`, `viz` en `dot`, `vega`, `vega-lite`. `d2`, `tikz`, `bitfield`, `wsd`, `csv` en Kroki blijven daar codeblokken.

De afbeeldingen worden opgeslagen in de map `image_dir` van het `markdown:`-blok van de front-matter, of in de `imageFolderPath` die in de pakketinstellingen is gedefinieerd.
U kunt de naam van het geëxporteerde afbeeldingsbestand bepalen door `{filename="your_file_name.png"}` te declareren.

Bijvoorbeeld:

    ```mermaid {filename="my_mermaid.png"}
    ...
    ```

> `mermaid` en `wavedrom` worden getekend door [`@mermaid-js/mermaid-cli`](https://github.com/mermaid-js/mermaid-cli) en [`wavedrom-cli`](https://github.com/wavedrom/cli), die via `npx` worden uitgevoerd en bij de eerste export worden gedownload.
>
> De [eBook](ebook.md)-export heeft geen scripts: `mermaid`, `pele`, `wavedrom` en een interactief Vega-diagram ontbreken daar, terwijl PlantUML, GraphViz en een statisch Vega-diagram worden getekend.

[➔ TOC](toc.md)
