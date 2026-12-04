# Crossnote-server en standalone wiki

Beide functies werken op de Markdown-bestanden van de mappen van de werkruimte. Geen van beide is beschikbaar in VS Code for the Web.

## Crossnote-server

Voer `Markdown Preview Enhanced: Start Crossnote Server` uit om de notities van de werkruimte in een browsertabblad te doorbladeren en te bewerken. VS Code toont de melding `crossnote server is running at http://127.0.0.1:3000` met de knop `Open in browser`.

De pagina is dezelfde voorbeeldweergave als die van de extensie, met de [configuratie](config.md) van de werkruimte, in een editor van zichzelf:

- Kies een bestand met <kbd>ctrl-p</kbd> (of <kbd>cmd-p</kbd> op macOS), open het in tabbladen, splits de pagina in deelvensters en schakel naar de zen-modus.
- De voorbeeldweergave volgt het bestand: het wordt opnieuw gerenderd wanneer het bestand op de schijf verandert, welk programma het ook heeft gewijzigd.
- Bewerk de notitie in de editor binnen de voorbeeldweergave; het bestand wordt meteen weggeschreven. Een klik op het vakje van een taaklist schrijft het bestand ook.
- [Code Chunks](code-chunk.md) kunnen worden uitgevoerd, de [exports](html.md) van het contextmenu werken, en er is een [graafweergave](backlinks-and-graph.md) van de hele werkruimte.

De server luistert alleen op `127.0.0.1`, dus hij is niet bereikbaar vanaf een andere computer, en hij vraagt om geen wachtwoord. De poort komt uit de instelling `crossnoteServePort` (standaard `3000`). Wanneer de standaardpoort in gebruik is, wordt de eerstvolgende vrije gebruikt; een poort die u zelf kiest moet vrij zijn.

Voer `Markdown Preview Enhanced: Stop Crossnote Server` uit om hem te stoppen. Hij stopt ook wanneer VS Code wordt gesloten.

## Standalone wiki

Voer `Markdown Preview Enhanced: Build standalone Wiki (HTML)` uit, of kies `Export` → `Wiki` in het contextmenu van de voorbeeldweergave, om de notities van de werkruimte te verpakken in **één HTML-bestand**. Het bestand opent in elke browser: geen server, geen extensie.

- Het bevat elk Markdown-bestand van de mappen van de werkruimte (`.md`, `.markdown`, `.mdx`), elk vooraf gerenderd. `node_modules`, `.git` en de mappen die met een punt beginnen worden weggelaten, net als wat `.gitignore` uitsluit.
- Het opent met dezelfde editor als de crossnote-server: tabbladen, gesplitste deelvensters, de bestandskiezer van <kbd>ctrl-p</kbd> (<kbd>cmd-p</kbd>), de zen-modus.
- Koppelingen tussen notities, [wikilinks](markdown-basics.md?id=wikilinks), diagrammen, wiskunde, de inhoudsopgave aan de zijkant, het zoomen, de graafweergave en de backlinks werken. De thema's van de voorbeeldweergave, van de codeblokken en van de presentaties kunnen in het contextmenu worden gewisseld.
- Lokale afbeeldingen worden in het bestand ingesloten. Afbeeldingen van het web worden eenmaal gedownload en ook ingesloten (tot 8 MB per stuk); een afbeelding die niet kan worden opgehaald behoudt zijn adres.
- De wiki is alleen-lezen: notities kunnen niet worden bewerkt, Code Chunks kunnen niet worden uitgevoerd, en er is geen export.

Een notitie die niet kan worden gerenderd wordt weggelaten. Voor een grote verzameling notities wordt het bestand groot, want elke notitie en elke afbeelding zit erin. Wiskunde die MathJax tekent wordt van een CDN geladen, dus de lezer moet online zijn; KaTeX zit in het bestand.

[➔ Configuratie](config.md)
