# Exportation Chrome (Puppeteer)

## Installation

Vous devez avoir le [navigateur Chrome](https://www.google.com/chrome/) installé.

> Il existe un paramètre d'extension nommé `chromePath` qui vous permet de spécifier le chemin vers l'exécutable Chrome. Par défaut, vous n'avez pas besoin de le modifier. L'extension MPE recherchera automatiquement le chemin.

L'exportation n'est pas disponible dans VS Code pour le Web.

## Utilisation

Cliquez avec le bouton droit sur l'aperçu, puis choisissez `Chrome (Puppeteer)`. Puis choisissez `PDF`, `PNG` ou `JPEG`. Le fichier `<name>.pdf`, `<name>.png` ou `<name>.jpeg` est écrit à côté du fichier Markdown.

Une présentation est imprimée avec une page par diapositive. Voir [Présentation](presentation.md).

## Configurer puppeteer

Vous pouvez écrire la configuration d'exportation [PDF](https://pptr.dev/api/puppeteer.pdfoptions) et [Capture d'écran](https://pptr.dev/api/puppeteer.screenshotoptions) dans le front-matter. Par exemple :

```yaml
---
puppeteer:
  landscape: true
  format: "A4"
  timeout: 3000 # <= Configuration spéciale, signifie waitFor 3000 ms
---

```

Par défaut, un PDF a une marge de `1cm` sur chaque côté, et la page entière est écrite dans un fichier PNG ou JPEG.

Les paramètres `chromePath`, `puppeteerArgs` et `puppeteerWaitForTimeout` sont décrits dans [Paramètres](settings.md). Un PDF n'imprime son arrière-plan que lorsque `printBackground` est activé.

## Exporter à la sauvegarde

```yaml
---
export_on_save:
  puppeteer: true # exporte un PDF à la sauvegarde
  # puppeteer: "png" # exporte un fichier PNG à la sauvegarde
  # puppeteer: ["pdf", "png"] # exporte les deux à la sauvegarde
---

```

## Personnaliser le CSS

<kbd>cmd-shift-p</kbd> puis exécutez la commande `Markdown Preview Enhanced: Customize CSS (Global)` pour ouvrir le fichier `style.less`, puis ajoutez et modifiez les lignes suivantes :

```less
.markdown-preview.markdown-preview {
  @media print {
    // your code here
  }
}
```
