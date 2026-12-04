# Chrome (Puppeteer)-export

## Installatie

U moet de [Chrome-browser](https://www.google.com/chrome/) geïnstalleerd hebben.

> Er is een extensie-instelling met de naam `chromePath` waarmee u het pad naar de Chrome-uitvoerbare kunt opgeven. Standaard hoeft u dit niet te wijzigen. De MPE-extensie zoekt automatisch naar het pad.

De export is niet beschikbaar in VS Code for the Web.

## Gebruik

Klik met de rechtermuisknop op de voorbeeldweergave en kies vervolgens `Chrome (Puppeteer)`. Kies daarna `PDF`, `PNG` of `JPEG`. Het bestand `<name>.pdf`, `<name>.png` of `<name>.jpeg` wordt naast het Markdown-bestand geschreven.

Een presentatie wordt geprint met één pagina per dia. Zie [Presentatie](presentation.md).

## Puppeteer configureren

U kunt [PDF](https://pptr.dev/api/puppeteer.pdfoptions)- en [Screenshot](https://pptr.dev/api/puppeteer.screenshotoptions)-exportconfiguratie schrijven in front-matter. Bijvoorbeeld:

```yaml
---
puppeteer:
  landscape: true
  format: "A4"
  timeout: 3000 # <= Speciale configuratie, wat betekent waitFor 3000 ms
---

```

Standaard heeft een PDF aan elke kant een marge van `1cm`, en de hele pagina wordt in een PNG- of JPEG-bestand geschreven.

De instellingen `chromePath`, `puppeteerArgs` en `puppeteerWaitForTimeout` worden beschreven bij [Instellingen](settings.md). Een PDF print zijn achtergrond alleen wanneer `printBackground` aan staat.

## Exporteren bij opslaan

```yaml
---
export_on_save:
  puppeteer: true # exporteert een PDF bij opslaan
  # puppeteer: "png" # exporteert een PNG-bestand bij opslaan
  # puppeteer: ["pdf", "png"] # exporteert beide bij opslaan
---

```

## CSS aanpassen

<kbd>cmd-shift-p</kbd> en voer vervolgens de opdracht `Markdown Preview Enhanced: Customize CSS (Global)` uit om het bestand `style.less` te openen, voeg dan de volgende regels toe en pas ze aan:

```less
.markdown-preview.markdown-preview {
  @media print {
    // uw code hier
  }
}
```
