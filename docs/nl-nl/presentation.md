# Presentatieschrijver

![screen shot 2017-07-14 at 12 33 14 pm](https://user-images.githubusercontent.com/1908863/28223480-2c61461c-6891-11e7-9389-5adec0588c32.png)

Markdown Preview Enhanced gebruikt [reveal.js](https://github.com/hakimel/reveal.js) om mooie presentaties te renderen.

[Klik hier](https://shd101wyy.github.io/markdown-preview-enhanced/presentation-intro.html) om de introductie te bekijken (**Aanbevolen**). Het is de presentatie [`presentation-intro.md`](presentation-intro.md), geëxporteerd naar HTML.

![presentation](https://user-images.githubusercontent.com/1908863/28202176-caf103c4-6839-11e7-8776-942679f3698b.gif)

## Dia's

Voer `Markdown Preview Enhanced: Insert New Slide` uit, of schrijf de marker zelf: alles wat volgt op een `<!-- slide -->`-commentaar is één dia. De voorbeeldweergave verandert in de presentatie zodra het bestand een dia heeft.

```markdown
<!-- slide -->

Uw dia's staan hier...

<!-- slide -->

## De tweede dia
```

- Wat vóór de eerste `<!-- slide -->` komt, wordt niet getoond.
- `<!-- slide vertical=true -->` maakt een dia die onder de dia ervoor ligt.
- Druk op <kbd>esc</kbd> in de voorbeeldweergave om alle dia's tegelijk te zien.

## Presentatie Front-Matter

U kunt uw presentatie configureren door front-matter aan uw markdown-bestand toe te voegen.  
U moet uw instellingen schrijven onder de sectie `presentation`.  
Bijvoorbeeld:

```markdown
---
presentation:
  width: 800
  height: 600
---

<!-- slide -->

Uw dia's staan hier...
```

De bovenstaande presentatie heeft de grootte `800x600`.

### Instellingen

Het hele `presentation`-blok wordt aan reveal.js doorgegeven, dus elke [optie van reveal.js](https://revealjs.com/config/) werkt. Bijvoorbeeld:

```yaml
---
presentation:
  # presentatiethema
  # === beschikbare thema's ===
  # "beige.css"
  # "black.css"
  # "black-contrast.css"
  # "blood.css"
  # "dracula.css"
  # "league.css"
  # "moon.css"
  # "night.css"
  # "serif.css"
  # "simple.css"
  # "sky.css"
  # "solarized.css"
  # "vscode.css"
  # "white.css"
  # "white-contrast.css"
  # "none.css"
  theme: white.css

  # De "normale" grootte van de presentatie, de beeldverhouding blijft behouden
  # wanneer de presentatie wordt geschaald naar verschillende resoluties. Kan
  # worden opgegeven in percentages.
  width: 960
  height: 700

  # Factor van de weergavegrootte die leeg moet blijven rondom de inhoud
  margin: 0.1

  # Grenzen voor de kleinste/grootste schaal die op de inhoud kan worden toegepast
  minScale: 0.2
  maxScale: 1.5

  # Besturingselementen weergeven in de rechteronderhoek
  controls: true

  # Een voortgangsbalk voor de presentatie weergeven
  progress: true

  # Het paginanummer van de huidige dia weergeven
  slideNumber: false

  # Elke diawissel naar de browsergeschiedenis pushen
  history: false

  # Sneltoetsen voor navigatie inschakelen
  keyboard: true

  # De dia-overzichtsmodus inschakelen
  overview: true

  # Verticaal centreren van dia's
  center: true

  # Aanraaknavigatie inschakelen op apparaten met aanraakinvoer
  touch: true

  # De presentatie herhalen
  loop: false

  # De presentatierichting wijzigen naar RTL
  rtl: false

  # Willekeurige volgorde van dia's bij elke keer dat de presentatie laadt
  shuffle: false

  # Fragmenten globaal in- en uitschakelen
  fragments: true

  # Vlag of de presentatie wordt uitgevoerd in een ingesloten modus,
  # d.w.z. beperkt tot een beperkt deel van het scherm
  embedded: false

  # Vlag of we een helpoverlay moeten tonen wanneer de vraagteken-
  # toets wordt ingedrukt
  help: true

  # De sprekernotities aan alle kijkers tonen.
  # In een PDF-export print "separate-page" de notities op pagina's van zichzelf.
  showNotes: false

  # Aantal milliseconden tussen automatisch doorgaan naar de
  # volgende dia, uitgeschakeld wanneer ingesteld op 0, deze waarde kan worden overschreven
  # door een data-autoslide-attribuut op uw dia's te gebruiken
  autoSlide: 0

  # Automatisch doorgaan stoppen na gebruikersinvoer
  autoSlideStoppable: true

  # Dianavigatie via muiswiel inschakelen
  mouseWheel: false

  # Opent koppelingen in een iframe-voorbeeldoverlay
  previewLinks: false

  # Overgangsstijl
  transition: "slide" # none/fade/slide/convex/concave/zoom

  # Overgangssnelheid
  transitionSpeed: "default" # default/fast/slow

  # Overgangsstijl voor achtergronden van volledige paginadia's
  backgroundTransition: "fade" # none/fade/slide/convex/concave/zoom

  # Aantal dia's vanaf de huidige dia die zichtbaar zijn
  viewDistance: 3

  # Parallax-achtergrondafbeelding
  parallaxBackgroundImage: "" # bijv. "https://s3.amazonaws.com/hakim-static/reveal-js/reveal-parallax-1.jpg"

  # Parallax-achtergrondgrootte
  parallaxBackgroundSize: "" # CSS-syntaxis, bijv. "2100px 900px" - momenteel worden alleen pixels ondersteund (gebruik geen % of auto)

  # Aantal pixels om de parallax-achtergrond per dia te verplaatsen
  # - Automatisch berekend tenzij opgegeven
  # - Instellen op 0 om beweging langs een as uit te schakelen
  parallaxBackgroundHorizontal: 200
  parallaxBackgroundVertical: 50

  # Laadt de plugin van de sprekernotities in de HTML-export,
  # zodat de "s"-toets het venster van de spreker opent
  enableSpeakerNotes: false
---

```

Het thema kan ook worden gewijzigd vanuit het contextmenu van de voorbeeldweergave (`Reveal.js Theme`); het wijzigt de instelling `revealjsTheme`.

## Diastijl aanpassen

U kunt `id` en `class` toevoegen aan een specifieke dia als volgt:

```markdown
<!-- slide id="my-id" class="my-class1 my-class2" -->
```

Elk ander attribuut wordt ook naar de dia geschreven. reveal.js leest de achtergrond, de overgang en de sprekernotities van een dia uit zulke attributen:

```markdown
<!-- slide data-background-image="/assets/cover.jpg" data-transition="zoom" -->
```

Of als u alleen de `nth` dia wilt aanpassen, wijzig dan uw `less`-bestand als volgt:

```less
.markdown-preview.markdown-preview {
  // aangepaste presentatiestijl
  .reveal .slides {
    // alle dia's aanpassen
  }

  .slides > section:nth-child(1) {
    // dit past `de eerste dia` aan
  }
}
```

## Fragmenten en sprekernotities

Een lijst waarvan de items één voor één verschijnen, wordt zo gemarkeerd:

```markdown
- Het eerste punt <!-- .element: class="fragment" -->
- Het tweede punt
- Het derde punt
```

De notities van de spreker worden geschreven als een attribuut van de dia, of als Markdown in een `aside` van de dia:

```markdown
<!-- slide data-notes="Zeg eerst hallo." -->

<!-- slide -->

<aside class="notes" data-markdown>

Deze **notities** zijn alleen voor de spreker.

</aside>

## De dia
```

De voorbeeldweergave toont de notities niet. Ze worden door de exports gebruikt: een HTML-export toont ze in het venster van de spreker wanneer `enableSpeakerNotes` aan staat, en een PDF-export print ze wanneer `showNotes` is ingesteld.

## Exporteren

- `Export` → `HTML (offline)` schrijft één bestand dat de hele presentatie bevat. Open het in een browser om te presenteren.
- `Export` → `Chrome (Puppeteer)` → `PDF` print één pagina per dia.
- `PDF (Prince)` kan geen presentatie printen. Het geeft in plaats daarvan een koppeling: open die in Chrome en print de pagina daar.
- De [pandoc](pandoc.md)-export laat de diamarkers weg, en de [eBook](ebook.md)-export maakt geen presentatie van het bestand.

[➔ Pandoc](pandoc.md)
