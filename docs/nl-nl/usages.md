# Toepassingen

Open het **opdrachtenpalet** (<kbd>ctrl-shift-p</kbd>, of <kbd>cmd-shift-p</kbd> op macOS) en typ `Markdown Preview Enhanced` om de opdrachten van de extensie te tonen. In een VS Code die in een andere taal draait, hebben de opdrachten vertaalde namen en beginnen ze met `MPE:`.

> Deze pagina gaat over de VS Code-extensie. Het Atom-pakket wordt [niet langer onderhouden](installation.md).

> De <kbd>cmd</kbd>-toets is voor _Windows_ en _Linux_ de <kbd>ctrl</kbd>-toets.

## Opdrachten

### Een voorbeeldweergave openen

- **Markdown Preview Enhanced: Open Preview**  
  <kbd>ctrl-shift-v</kbd>  
  Open de voorbeeldweergave in de huidige editorgroep en geef die de focus.

- **Markdown Preview Enhanced: Open Preview to the Side**  
  <kbd>ctrl-k v</kbd>  
  Open de voorbeeldweergave naast de editor en houd de editor gefocust.

- **Markdown Preview Enhanced: Open Locked Preview to the Side**  
  <kbd>ctrl-k shift-l</kbd>  
  Hetzelfde, en vergrendel de voorbeeldweergave aan dit bestand.

- **Markdown Preview Enhanced: Toggle Preview Lock**  
  <kbd>ctrl-k ctrl-shift-l</kbd>  
  Vergrendel of ontgrendel de voorbeeldweergave. Een vergrendelde voorbeeldweergave springt niet met u mee naar een ander bestand; de titel van het tabblad bevat `[Locked]`.

- **Markdown Preview Enhanced: Open Preview in Side Panel**  
  Toon de voorbeeldweergave in de secundaire zijbalk (Secondary Side Bar), waar die blijft terwijl u tussen bestanden wisselt. De titelbalk van het paneel heeft knoppen om de weergave te vergrendelen, te verversen, het bronbestand te openen en de voorbeeldweergave naar een editortabblad te verplaatsen. De instelling `automaticallyShowPreviewInSidePanel` toont daar de voorbeeldweergave van elk Markdown-bestand dat u opent.

Welke voorbeeldweergave u krijgt wanneer u een bestand opent, wordt bepaald door de instelling `previewMode`:

- **Single Preview** (standaard): één voorbeeldweergavetabblad wordt gedeeld door alle editors. Het toont het bestand van de actieve editor, dus het openen van een ander bestand verandert wat het toont — tenzij het is vergrendeld.
- **Multiple Previews**: elk bestand heeft een eigen voorbeeldweergavetabblad.
- **Previews Only**: een Markdown-bestand wordt geopend als voorbeeldweergave in plaats van als teksteditor. Bewerk het bestand in de voorbeeldweergave zelf: beweeg de muis over het blok dat u wilt wijzigen en kies de bewerkknop, of klik met de rechtermuisknop op de voorbeeldweergave en kies `Edit Markdown` → `Open In-preview Editor`.

Start VS Code opnieuw op nadat u de instelling hebt gewijzigd.

### Met notities werken

- **Markdown Preview Enhanced: Open Graph View**  
  Toon de notities van de werkruimte als een graaf. Zie [Backlinks en graafweergave](backlinks-and-graph.md).

- **Markdown Preview Enhanced: Copy Block Reference**  
  Voeg een `^block-id` toe aan de alinea op de cursorpositie, als die er nog geen heeft, en kopieer een koppeling ernaartoe. Zie [Blokverwijzingen](markdown-basics.md?id=blokverwijzingen-block-id). De opdracht wordt alleen vermeld wanneer `enableWikiLinkSyntax` aan staat.

- **Markdown Preview Enhanced: Copy Current Source Path**  
  **Markdown Preview Enhanced: Copy Current Source Relative Path**  
  Kopieer het pad van het bestand dat in de voorbeeldweergave wordt getoond.

- **Markdown Preview Enhanced: Open Current Source in Editor**  
  **Markdown Preview Enhanced: Open Current Source in Editor and Close Preview**  
  Open het bestand dat in de voorbeeldweergave wordt getoond in een teksteditor.

- **Markdown Preview Enhanced: Sync Preview**  
  <kbd>ctrl-shift-s</kbd>  
  Scroll de voorbeeldweergave naar de regel van de cursor in de editor.

### In de editor invoegen

- **Markdown Preview Enhanced: Create TOC**  
  Voeg een inhoudsopgave in die wordt bijgewerkt wanneer het bestand wordt opgeslagen. [documentatie hier](toc.md).

- **Markdown Preview Enhanced: Insert New Slide**  
  Voeg `<!-- slide -->` in en start de [presentatiemodus](presentation.md).

- **Markdown Preview Enhanced: Insert Table**  
  Voeg een Markdown-tabel in.

- **Markdown Preview Enhanced: Insert Page Break**  
  Voeg `<!-- pagebreak -->` in.

### Aanpassen

Elk van deze opdrachten opent een bestand; elk bestand bestaat in een globale en een werkruimteversie. Zie [Configuratie](config.md).

- **Markdown Preview Enhanced: Customize CSS (Global)**, **(Workspace)**  
  De stijl van de voorbeeldweergave. Hier is een korte [handleiding](customize-css.md).

- **Markdown Preview Enhanced: Open Config Script (Global)**, **(Workspace)**  
  Het `config.js`-script.

- **Markdown Preview Enhanced: Extend Parser (Global)**, **(Workspace)**  
  Het `parser.js`-script. [documentatie hier](extend-parser.md).

- **Markdown Preview Enhanced: Customize Preview Html Head (Global)**, **(Workspace)**  
  Het `head.html`-bestand.

### Afbeeldingen

- **Markdown Preview Enhanced: Image Helper**  
  Voeg de koppeling van een afbeelding in, kopieer een afbeeldingsbestand naar de werkruimte of upload er een. [documentatie hier](image-helper.md).
  ![screen shot 2017-06-06 at 3 42 31 pm](https://user-images.githubusercontent.com/1908863/26850896-c43be8e2-4ace-11e7-802d-6a7b51bf3130.png)

- **Markdown Preview Enhanced: Show Uploaded Images**  
  Open het bestand `image_history.md` in de [globale configuratiemap](config.md).

### Code uitvoeren

- **Markdown Preview Enhanced: Run Code Chunk**  
  <kbd>shift-enter</kbd>  
  Voer de [Code Chunk](code-chunk.md) uit waarin de cursor zich bevindt.

- **Markdown Preview Enhanced: Run All Code Chunks**  
  <kbd>ctrl-shift-enter</kbd>  
  Voer alle [Code Chunks](code-chunk.md) uit.

Code Chunks worden alleen uitgevoerd wanneer de instelling `enableScriptExecution` aan staat.

### Een instelling omschakelen

- **Markdown Preview Enhanced: Toggle Scroll Sync**  
  Schakel de automatische scroll-synchronisatie in of uit.

- **Markdown Preview Enhanced: Toggle Live Update**  
  Schakel live bijwerken in of uit. Als het is uitgeschakeld, wordt de voorbeeldweergave alleen weergegeven wanneer het bestand wordt opgeslagen.

- **Markdown Preview Enhanced: Toggle Break On Single New Line**  
  Schakel regeleinden bij een enkele nieuwe regel in of uit.

### Vertalen

- **Markdown Preview Enhanced: Set AI Translation API Key**
- **Markdown Preview Enhanced: Translate Current Preview**
- **Markdown Preview Enhanced: Show Original Translation**  
  Vertaal de voorbeeldweergave naar het Chinees met een AI-provider naar keuze. [documentatie hier](ai-translation.md).

### Een wiki serveren en exporteren

- **Markdown Preview Enhanced: Start Crossnote Server**, **Stop Crossnote Server**  
  Blader door de notities van de werkruimte in een browser.

- **Markdown Preview Enhanced: Build standalone Wiki (HTML)**  
  Verpak de notities van de werkruimte in één HTML-bestand. [documentatie hier](serve-and-wiki.md).

## In de voorbeeldweergave

**Klik met de rechtermuisknop** op de voorbeeldweergave om het contextmenu te openen:

![context menu](https://user-images.githubusercontent.com/1908863/28199502-b9ba39c6-682b-11e7-8bb9-89661100389e.png)

- `Copy` (als tekst is geselecteerd), `Open Graph View`, `Open in Browser`, `Translate` / `Show Original`.
- `Export`: `HTML`, `Chrome (Puppeteer)`, `PDF (Prince)`, `eBook`, `Pandoc`, `Save as Markdown` en `Wiki`. Zie [Documentexport](html.md).
- `Edit Markdown`: open het bestand in de editor, of in de editor binnen de voorbeeldweergave.
- `Zen Mode`: verberg de knoppen van de blokken, de editor binnen de voorbeeldweergave en de leestijd.
- `Image Helper`, `Sync Source`, `Zoom`.
- `Preview Theme`, `Code Block Theme`, `Reveal.js Theme`: wijzig de instelling met dezelfde naam, in de gebruikersinstellingen.

Rondom de voorbeeldweergave:

- De knoppen rechtsboven, zichtbaar terwijl de muis boven de voorbeeldweergave staat, scrollen terug naar boven, verversen de voorbeeldweergave (de caches worden gewist en het bestand wordt opnieuw gerenderd) en schakelen de inhoudsopgave in of uit.
- De balk onderaan toont de leestijd en heeft knoppen voor de graafweergave, de [backlinks](backlinks-and-graph.md), de zoom en het menu.
- <kbd>esc</kbd> schakelt de inhoudsopgave naast de voorbeeldweergave in of uit. In een presentatie schakelt het het overzicht in of uit.
- <kbd>ctrl-shift-s</kbd> terwijl de voorbeeldweergave de focus heeft, scrollt de editor naar de tekst die u leest — het menu-item `Sync Source`.
- Houd <kbd>ctrl</kbd> (of <kbd>cmd</kbd>) ingedrukt en draai aan het muiswiel om in te zoomen op de voorbeeldweergave. Het zoomt van 20% tot 500%; ook het menu en de balk onderaan hebben knoppen ervoor. De instelling `mouseWheelZoom` schakelt het zoomen met het muiswiel uit.
- Klik op een afbeelding om die over het hele venster te tonen. <kbd>esc</kbd> of een klik op de achtergrond sluit die weer.
- Houd de muis boven een blok om zijn Markdown te kopiëren, het te bewerken in de voorbeeldweergave, of het als afbeelding naar het klembord te kopiëren.

De scroll-synchronisatie staat standaard aan: de voorbeeldweergave volgt de cursor in de editor, en het scrollen van de voorbeeldweergave scrollt de editor. De instellingen `scrollSync`, `clickPreviewToRevealSource` en `highlightEditorSelectionInPreview` bepalen wat wordt gesynchroniseerd.

## Sneltoetsen

| Sneltoets                                 | Functionaliteit                                                                                 |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------- |
| <kbd>ctrl-shift-v</kbd>                   | Voorbeeldweergave openen                                                                        |
| <kbd>ctrl-k v</kbd>                       | Voorbeeldweergave naast de editor openen                                                        |
| <kbd>ctrl-k shift-l</kbd>                 | Vergrendelde voorbeeldweergave naast de editor openen                                           |
| <kbd>ctrl-k ctrl-shift-l</kbd>            | Vergrendeling van de voorbeeldweergave omschakelen                                              |
| <kbd>ctrl-shift-s</kbd>                   | Voorbeeldweergave synchroniseren (in de editor) / bron synchroniseren (in de voorbeeldweergave) |
| <kbd>shift-enter</kbd>                    | Code Chunk uitvoeren                                                                            |
| <kbd>ctrl-shift-enter</kbd>               | Alle Code Chunks uitvoeren                                                                      |
| <kbd>esc</kbd> (in de voorbeeldweergave)  | De inhoudsopgave in- of uitschakelen                                                            |
| <kbd>ctrl</kbd>/<kbd>cmd</kbd> + muiswiel | Inzoomen op de voorbeeldweergave                                                                |

## Pakketinstellingen

### VS Code

Voer de opdracht `Preferences: Open Settings` uit en zoek naar `@ext:shd101wyy.markdown-preview-enhanced` om alle instellingen van de extensie te zien. In `settings.json` beginnen de instellingen met `markdown-preview-enhanced.`.

![package settings](https://user-images.githubusercontent.com/1908863/28199551-2719acb8-682c-11e7-8163-e064ad8fe41c.png)

Alle instellingen worden beschreven bij [Instellingen](settings.md).

### Atom

Om de pakketinstellingen te openen, drukt u op <kbd>cmd-shift-p</kbd> en kiest u `Settings View: Open`, klik vervolgens op `Packages`.

Zoek `markdown-preview-enhanced` onder `Installed Packages`:  
![screen shot 2017-06-06 at 3 57 22 pm](https://user-images.githubusercontent.com/1908863/26851561-d6b1ca30-4ad0-11e7-96fd-6e436b5de45b.png)

Klik op de knop `Settings`:

![screen shot 2017-07-14 at 12 35 13 am](https://user-images.githubusercontent.com/1908863/28199574-50595dbc-682c-11e7-9d94-264e46387da8.png)

[➔ Markdown-basisprincipes](markdown-basics.md)
