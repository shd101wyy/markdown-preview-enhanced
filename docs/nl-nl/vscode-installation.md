# Installatie op VS Code

Er zijn verschillende manieren om dit pakket te installeren.

## Installeren vanuit VS Code (Aanbevolen)

Open de **vscode**-editor, zoek naar `markdown-preview-enhanced` in `Extensions` en klik vervolgens op de knop `Install`. De extensie heeft VS Code `1.82` of later nodig.

U kunt deze extensie ook installeren op VS Code voor het web. Open gewoon [VS Code voor het web](https://vscode.dev/), zoek naar `markdown-preview-enhanced` in `Extensions` en klik op de knop `Install`.

![screen shot 2017-07-14 at 12 23 32 am](https://user-images.githubusercontent.com/1908863/28199365-bb03a570-682a-11e7-8f65-d7d2b258d583.png)

## VS Code for the Web

In [VS Code for the Web](https://vscode.dev/) werken de voorbeeldweergave, de diagrammen, de wiskunde, de wikilinks, de backlinks en de graafweergave zoals in VS Code op de desktop. Een webextensie kan geen programma's op uw computer uitvoeren, dus een aantal dingen ontbreekt daar:

- elke [export](html.md), en `Open in Browser`;
- de `pandoc`-parser, en [D2](diagrams.md?id=d2)-diagrammen;
- de [Afbeeldingshulp](image-helper.md), de [crossnote-server en de standalone wiki](serve-and-wiki.md);
- de opdrachten `Create TOC`, `Show Uploaded Images`, en die die een configuratiebestand openen: `Customize CSS`, `Open Config Script`, `Extend Parser`, `Customize Preview Html Head`. De bestanden van de `.crossnote`-map van de werkruimte werken wanneer u ze zelf aanmaakt.

## Installeren vanuit GitHub

- Download het bestand `markdown-preview-enhanced-*.vsix` van [Releases](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/releases).
- Open **vscode**, voer `Extension: Install from VSIX` uit en kies vervolgens het `*.vsix`-bestand dat u zojuist heeft gedownload.

## DevContainer-installatie

[DocuKit](https://github.com/logwolvy/docukit) maakt een naadloze/kant-en-klare ervaring mogelijk zonder handmatige installatie van MPE en vereiste afhankelijkheden.

[➔ Toepassingen](usages.md)
