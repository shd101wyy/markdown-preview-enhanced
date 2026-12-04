# Instellingen

Alle instellingen van de extensie zijn VS Code-instellingen. Voer `Preferences: Open Settings` uit en zoek naar `@ext:shd101wyy.markdown-preview-enhanced`, of bewerk `settings.json`, waar elke instelling begint met `markdown-preview-enhanced.`. De tabellen hieronder laten dat voorvoegsel weg.

Het thema van de voorbeeldweergave, het codeblokthema en het presentatiethema kunnen ook worden gewijzigd vanuit het [contextmenu van de voorbeeldweergave](usages.md?id=in-de-voorbeeldweergave).

## Voorbeeldweergave

| Instelling                                      | Standaard                                                             | Beschrijving                                                                                                                                                                                                                           |
| ----------------------------------------------- | --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `previewMode`                                   | `Single Preview`                                                      | `Single Preview`: één voorbeeldweergave voor alle editors. `Multiple Previews`: één voorbeeldweergave per bestand. `Previews Only`: Markdown-bestanden openen als voorbeeldweergave. Start VS Code opnieuw op na een wijziging.        |
| `showPreviewTabTitlePrefix`                     | `true`                                                                | Toon het voorvoegsel `Preview` in de titel van een voorbeeldweergavetabblad.                                                                                                                                                           |
| `automaticallyShowPreviewOfMarkdownBeingEdited` | `false`                                                               | Open een voorbeeldweergave naast een Markdown-bestand dat er nog geen heeft, en toon de voorbeeldweergave van een bestand die er wel een heeft, wanneer het bestand actief wordt.                                                      |
| `automaticallyShowPreviewInSidePanel`           | `false`                                                               | Toon de voorbeeldweergave van elk Markdown-bestand dat u opent in het zijpaneel.                                                                                                                                                       |
| `disableAutoPreviewForUriSchemes`               | `["vscode-notebook-cell"]`                                            | Documenten met een van deze URI-schema's activeren geen automatische voorbeeldweergave.                                                                                                                                                |
| `disableAutoPreviewForFilePatterns`             | `[]`                                                                  | Bestandsnamen (met `*` als jokerteken) die geen automatische voorbeeldweergave activeren.                                                                                                                                              |
| `scrollSync`                                    | `true`                                                                | Scroll de voorbeeldweergave mee met de editor, en de editor mee met de voorbeeldweergave.                                                                                                                                              |
| `clickPreviewToRevealSource`                    | `false`                                                               | Een klik in de voorbeeldweergave scrollt de editor naar die tekst en verplaatst de cursor ernaartoe; het selecteren van tekst in de voorbeeldweergave selecteert die in de editor. Open de voorbeeldweergave opnieuw na een wijziging. |
| `highlightEditorSelectionInPreview`             | `true`                                                                | Markeer in de voorbeeldweergave de tekst die in de editor is geselecteerd.                                                                                                                                                             |
| `liveUpdate`                                    | `true`                                                                | Render de voorbeeldweergave terwijl u typt. Als het is uitgeschakeld, wordt de voorbeeldweergave weergegeven wanneer het bestand wordt opgeslagen.                                                                                     |
| `liveUpdateDebounceMs`                          | `300`                                                                 | Hoe lang, in milliseconden, er na een wijziging wordt gewacht voordat de voorbeeldweergave wordt gerenderd. `0` rendert meteen.                                                                                                        |
| `previewTheme`                                  | `github-light.css`                                                    | Het thema van de voorbeeldweergave, bijvoorbeeld `github-light.css`, `one-dark.css` of `gothic.css`.                                                                                                                                   |
| `previewColorScheme`                            | `selectedPreviewTheme`                                                | `selectedPreviewTheme`: altijd de `previewTheme`. `systemColorScheme`: wissel mee met het systeem tussen het lichte en het donkere thema van de voorbeeldweergave. `editorColorScheme`: hetzelfde met het kleurenthema van VS Code.    |
| `codeBlockTheme`                                | `auto.css`                                                            | Het thema van codeblokken. `auto.css` kiest het thema dat bij het thema van de voorbeeldweergave past.                                                                                                                                 |
| `enablePreviewZenMode`                          | `true`                                                                | Verberg wat niet de inhoud van de voorbeeldweergave is: de knoppen van een blok, de editor binnen de voorbeeldweergave, de leestijd.                                                                                                   |
| `enablePreviewContextMenu`                      | `true`                                                                | Toon het eigen rechtermuisknopmenu van de extensie in de voorbeeldweergave. Als het is uitgeschakeld, wordt het menu van de browser getoond.                                                                                           |
| `enablePreviewContextMenuAnimation`             | `true`                                                                | Laat het rechtermuisknopmenu in- en uitfaden. Als het is uitgeschakeld, opent en sluit het menu meteen.                                                                                                                                |
| `useVSCodeThemeForContextMenu`                  | `false`                                                               | Teken het rechtermuisknopmenu in de kleuren en het lettertype van het VS Code-thema.                                                                                                                                                   |
| `enableImageLightbox`                           | `true`                                                                | Een klik op een afbeelding toont die over de hele voorbeeldweergave.                                                                                                                                                                   |
| `mouseWheelZoom`                                | `true`                                                                | Zoom op de voorbeeldweergave met het muiswiel terwijl `Ctrl` (of `Cmd` op macOS) is ingedrukt.                                                                                                                                         |
| `alwaysShowBacklinksInPreview`                  | `false`                                                               | Toon de [backlinks](backlinks-and-graph.md) onder elke voorbeeldweergave.                                                                                                                                                              |
| `markdownFileExtensions`                        | `.md`, `.markdown`, `.mdown`, `.mkdn`, `.mkd`, `.rmd`, `.qmd`, `.mdx` | De bestandsextensies die als Markdown gelden.                                                                                                                                                                                          |
| `maxNoteFileSize`                               | `5242880`                                                             | Het grootste bestand, in bytes, dat wordt geïndexeerd voor wikilinks, backlinks en tags. `0` is geen limiet.                                                                                                                           |
| `hideDefaultVSCodeMarkdownPreviewButtons`       | `true`                                                                | Verberg de knoppen van de Markdown-voorbeeldweergave die bij VS Code hoort. Start VS Code opnieuw op na een wijziging.                                                                                                                 |

## Markdown

| Instelling                   | Standaard                                              | Beschrijving                                                                                                                                                                                                 |
| ---------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `markdownParser`             | `markdown-it`                                          | `markdown-it`: de ingebouwde parser. `pandoc`: render met [pandoc](pandoc.md?id=pandoc-parser), dat geïnstalleerd moet zijn; niet in VS Code for the Web. `markdown-yo`: een experimentele, snelle renderer. |
| `breakOnSingleNewLine`       | `true`                                                 | Breek een regel af bij een enkele nieuwe regel, zoals op GitHub. Zonder deze instelling breekt een enkele nieuwe regel de regel niet af.                                                                     |
| `enableLinkify`              | `true`                                                 | Maak van een adres dat in de tekst staat een koppeling.                                                                                                                                                      |
| `enableTypographer`          | `false`                                                | Zet `"` en `--` om in typografische aanhalingstekens en streepjes.                                                                                                                                           |
| `enableEmojiSyntax`          | `true`                                                 | `:smile:` en de Font Awesome-iconen zoals `:fa-car:`. Niet met de `pandoc`-parser.                                                                                                                           |
| `enableExtendedTableSyntax`  | `false`                                                | Voeg tabelcellen samen. Zie [Uitgebreide syntaxis](markdown-basics.md?id=uitgebreide-syntaxis).                                                                                                              |
| `enableCriticMarkupSyntax`   | `false`                                                | [CriticMarkup](https://criticmarkup.com/users-guide.php). Niet met de `pandoc`-parser.                                                                                                                       |
| `frontMatterRenderingOption` | `none`                                                 | Toon de front-matter in de voorbeeldweergave: `none`, `table`, `vertical table` of `code block`.                                                                                                             |
| `enableHTML5Embed`           | `false`                                                | Maak van een koppeling naar een audio- of videobestand een speler.                                                                                                                                           |
| `HTML5EmbedUseImageSyntax`   | `true`                                                 | De speler wordt ook geschreven voor `![](...)`.                                                                                                                                                              |
| `HTML5EmbedUseLinkSyntax`    | `false`                                                | De speler wordt ook geschreven voor een gewone koppeling `[...](...)`.                                                                                                                                       |
| `HTML5EmbedIsAllowedHttp`    | `false`                                                | Sluit ook een bestand in dat van een `http://`-adres komt.                                                                                                                                                   |
| `HTML5EmbedAudioAttributes`  | `controls preload="metadata" width="320"`              | De attributen van de `<audio>`-tag.                                                                                                                                                                          |
| `HTML5EmbedVideoAttributes`  | `controls preload="metadata" width="320" height="240"` | De attributen van de `<video>`-tag.                                                                                                                                                                          |

## Wikilinks en tags

| Instelling                         | Standaard  | Beschrijving                                                                                                                                                                         |
| ---------------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `enableWikiLinkSyntax`             | `true`     | `[[Note]]`-koppelingen. Als het is uitgeschakeld, blijft `[[...]]` staan zoals geschreven; `![[Note]]`-inbeddingen blijven werken. Zie [Wikilinks](markdown-basics.md?id=wikilinks). |
| `useGitHubStylePipedLink`          | `false`    | `[[Note|Text]]` standaard. Aan: de GitHub-volgorde, `[[Text|Note]]`.                                                                                                                 |
| `wikiLinkResolution`               | `relative` | `relative`: zoek de notitie naast de huidige. `shortest`: vind die ergens in de werkruimte, via het kortste pad. `absolute`: vanaf de root van de werkruimte.                        |
| `wikiLinkTargetFileExtension`      | `.md`      | De extensie die een wikilink krijgt wanneer die er geen noemt.                                                                                                                       |
| `wikiLinkTargetFileNameChangeCase` | `none`     | Wijzig het hoofdlettergebruik van de bestandsnaam die een wikilink noemt, bijvoorbeeld naar `kebabCase`.                                                                             |
| `enableTagSyntax`                  | `true`     | `#tag` in de tekst. Zie [Tags](markdown-basics.md?id=tags).                                                                                                                          |

## Wiskunde

| Instelling                   | Standaard                                                 | Beschrijving                                                                                |
| ---------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `mathRenderingOption`        | `KaTeX`                                                   | `KaTeX`, `MathJax` of `None` om wiskunde uit te schakelen. Zie [Wiskunde](math.md).         |
| `mathInlineDelimiters`       | `$...$` en `\(...\)`                                      | De scheidingstekens van een expressie binnen een regel tekst.                               |
| `mathBlockDelimiters`        | `$$...$$` en `\[...\]`                                    | De scheidingstekens van een expressie op eigen regels.                                      |
| `mathjaxScriptSrc`           | `https://cdn.jsdelivr.net/npm/mathjax@4/tex-mml-chtml.js` | Waar MathJax vandaan wordt geladen. Laat het leeg voor deze standaardwaarde.                |
| `mathRenderingOnlineService` | `https://latex.codecogs.com/gif.latex`                    | De dienst die een expressie omzet in een afbeelding voor de [Markdown-export](markdown.md). |

`mathjaxV3ScriptSrc` is de oude naam van `mathjaxScriptSrc`.

## Diagrammen

| Instelling                  | Standaard                             | Beschrijving                                                                                                    |
| --------------------------- | ------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `mermaidTheme`              | `default`                             | Het thema van Mermaid-diagrammen: `default`, `dark`, `forest`, `neutral` of `null`.                             |
| `plantumlServer`            | _empty_                               | Render PlantUML op een server, bijvoorbeeld `https://kroki.io/plantuml/svg/`, in plaats van met `plantuml.jar`. |
| `plantumlJarPath`           | _empty_                               | Het pad van `plantuml.jar`. Java moet geïnstalleerd zijn.                                                       |
| `krokiServer`               | `https://kroki.io`                    | De [Kroki](https://kroki.io/)-server.                                                                           |
| `d2Path`                    | `d2`                                  | Het D2-programma. Niet in VS Code for the Web.                                                                  |
| `d2Layout`                  | `dagre`                               | De lay-outengine van D2: `dagre`, `elk` of `tala`.                                                              |
| `d2Theme`                   | `0`                                   | Het thema van D2, als nummer.                                                                                   |
| `d2Sketch`                  | `false`                               | Teken D2-diagrammen in de handgetekende stijl.                                                                  |
| `webSequenceDiagramsServer` | `https://www.websequencediagrams.com` | De WebSequenceDiagrams-server.                                                                                  |
| `webSequenceDiagramsApiKey` | _empty_                               | De API-sleutel van WebSequenceDiagrams, nodig voor brede diagrammen.                                            |

Zie [Diagrammen](diagrams.md).

## Presentatie

| Instelling      | Standaard   | Beschrijving                                                                                    |
| --------------- | ----------- | ----------------------------------------------------------------------------------------------- |
| `revealjsTheme` | `white.css` | Het thema van presentaties, bijvoorbeeld `white.css`, `black.css`, `dracula.css` of `none.css`. |

Zie [Presentatie](presentation.md).

## Afbeeldingen

| Instelling        | Standaard | Beschrijving                                                                                                                     |
| ----------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `imageFolderPath` | `/assets` | Waar de Image Helper afbeeldingen naartoe kopieert. Een voorloop-`/` is de root van de werkruimte; anders de map van de notitie. |
| `imageUploader`   | `imgur`   | De dienst waarnaar de Image Helper uploadt: `imgur`, `sm.ms` of `qiniu`.                                                         |
| `qiniuAccessKey`  | _empty_   | De toegangssleutel van Qiniu.                                                                                                    |
| `qiniuSecretKey`  | _empty_   | De geheime sleutel van Qiniu.                                                                                                    |
| `qiniuBucket`     | _empty_   | De bucket van Qiniu.                                                                                                             |
| `qiniuDomain`     | `http://` | Het domein van Qiniu.                                                                                                            |

Zie [Image Helper](image-helper.md).

## Export

| Instelling                | Standaard                                    | Beschrijving                                                                                                                                                                                                                                                                                                                              |
| ------------------------- | -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `printBackground`         | `false`                                      | Print de achtergrondkleuren en -afbeeldingen van een PDF. Als het is uitgeschakeld, wordt een PDF geprint in het `github-light`-thema. De front-matter `print_background` beslist dit voor één bestand.                                                                                                                                   |
| `exportColorScheme`       | `theme`                                      | Voor HTML- en browserexports: `theme` behoudt de gekozen thema's. `auto` sluit de lichte en de donkere variant ervan in en volgt het kleurenschema van het systeem van de lezer. Een PDF die door Chrome of Prince wordt geprint, wordt niet beïnvloed. De front-matter `html: {export_color_scheme: auto}` beslist dit voor één bestand. |
| `chromePath`              | _empty_                                      | Het Chrome-programma voor de [Chrome (Puppeteer)-export](puppeteer.md). Het wordt automatisch gevonden zolang dit leeg is.                                                                                                                                                                                                                |
| `puppeteerArgs`           | `[]`                                         | Argumenten die aan Chrome worden meegegeven bij het opstarten.                                                                                                                                                                                                                                                                            |
| `puppeteerWaitForTimeout` | `0`                                          | Hoe lang, in milliseconden, Chrome wacht voordat het een bestand exporteert.                                                                                                                                                                                                                                                              |
| `pandocPath`              | `pandoc`                                     | Het pandoc-programma.                                                                                                                                                                                                                                                                                                                     |
| `pandocMarkdownFlavor`    | `markdown-raw_tex+tex_math_single_backslash` | De Markdown-variant die pandoc leest.                                                                                                                                                                                                                                                                                                     |
| `pandocArguments`         | `[]`                                         | Argumenten voor pandoc wanneer het als parser wordt gebruikt. Gebruik lange argumentnamen.                                                                                                                                                                                                                                                |
| `latexEngine`             | `pdflatex`                                   | De LaTeX-engine voor de pandoc-PDF-export en voor LaTeX-Code Chunks.                                                                                                                                                                                                                                                                      |
| `imageMagickPath`         | _empty_                                      | Het ImageMagick-programma (`magick` of `convert`), gebruikt om SVG naar PNG om te zetten in de pandoc- en de Markdown-export. De ingebouwde converter wordt gebruikt zolang dit leeg is.                                                                                                                                                  |

## Scripts en beveiliging

| Instelling              | Standaard                                            | Beschrijving                                                                                                                                                                                                                                                                                                                                                                |
| ----------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableScriptExecution` | `false`                                              | Laat een notitie programma's uitvoeren: [Code Chunks](code-chunk.md), de `pandoc_args` van een notitie, de JavaScript-bestanden die het importeert. Schakel dit alleen in voor bestanden die u vertrouwt.                                                                                                                                                                   |
| `enablePreviewScripts`  | `false`                                              | Voer de `<script>`-tags van een `head.html` uit en de `.js`-bestanden die een notitie importeert. Alleen bestanden binnen de werkruimte of naast de globale `config.js` worden geladen; inline scripts en externe adressen worden nooit uitgevoerd. Het kan alleen in de gebruikersinstellingen worden ingesteld, en het wordt genegeerd in een niet-vertrouwde werkruimte. |
| `protocolsWhiteList`    | `http://, https://, atom://, file://, mailto:, tel:` | De protocollen die een koppeling mag hebben.                                                                                                                                                                                                                                                                                                                                |
| `jsdelivrCdnHost`       | `cdn.jsdelivr.net`                                   | Het CDN waar bibliotheken zoals MathJax vandaan worden geladen, bijvoorbeeld `fastly.jsdelivr.net`.                                                                                                                                                                                                                                                                         |

De instellingen van deze tabel die een programma noemen of bepalen wat wordt uitgevoerd, kunnen niet in een `config.js` worden ingesteld: zie [Configuratie](config.md).

## AI-vertaling

| Instelling                | Standaard | Beschrijving                                                                    |
| ------------------------- | --------- | ------------------------------------------------------------------------------- |
| `aiTranslationProvider`   | _empty_   | De provider van de vertaling, bijvoorbeeld `openai`, `anthropic` of `deepseek`. |
| `aiTranslationModel`      | _empty_   | Een model van die provider, bijvoorbeeld `gpt-4o-mini`.                         |
| `aiTranslationAutoUpdate` | `false`   | Vertaal de blokken die zijn gewijzigd, 3 seconden nadat u stopt met typen.      |

Zie [AI-vertaling](ai-translation.md).

## Hulpmiddelen

| Instelling             | Standaard | Beschrijving                                                                                                                                                                                                |
| ---------------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `crossnoteServePort`   | `3000`    | De poort van de [crossnote-server](serve-and-wiki.md). Als de standaardpoort in gebruik is, wordt de eerstvolgende vrije gebruikt.                                                                          |
| `configPath`           | _empty_   | De map van de globale configuratiebestanden. Standaard `%USERPROFILE%\.crossnote` op Windows, `$XDG_CONFIG_HOME/crossnote` of `~/.local/state/crossnote` elders. Start VS Code opnieuw op na een wijziging. |
| `markdownYoBinaryPath` | _empty_   | De native binary van de `markdown-yo`-parser, gebruikt in plaats van de WebAssembly-module die bij de extensie hoort.                                                                                       |

[➔ Ontwikkelaar](developer.md)
