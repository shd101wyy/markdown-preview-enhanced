# Installation sur VS Code

Il existe plusieurs façons d'installer ce paquet.

## Installer depuis VS Code (Recommandé)

Ouvrez l'éditeur **vscode**, puis recherchez `markdown-preview-enhanced` dans `Extensions`, puis cliquez sur le bouton `Install`. L'extension nécessite VS Code `1.82` ou supérieur.

Vous pouvez également installer cette extension sur VS Code pour le Web. Il suffit d'ouvrir [VS Code pour le web](https://vscode.dev/), puis de rechercher `markdown-preview-enhanced` dans `Extensions`, puis de cliquer sur le bouton `Install`.

![screen shot 2017-07-14 at 12 23 32 am](https://user-images.githubusercontent.com/1908863/28199365-bb03a570-682a-11e7-8f65-d7d2b258d583.png)

## VS Code pour le Web

Dans [VS Code pour le Web](https://vscode.dev/), l'aperçu, les diagrammes, les mathématiques, les wikilinks, les backlinks et la vue en graphe fonctionnent comme dans la version de bureau de VS Code. Une extension web ne peut pas exécuter de programmes sur votre ordinateur, il manque donc dans ce cas :

- toutes les [exportations](html.md), et `Open in Browser` ;
- le parseur `pandoc`, et les diagrammes [D2](diagrams.md?id=d2) ;
- l'[aide aux images](image-helper.md), le [serveur crossnote et le wiki autonome](serve-and-wiki.md) ;
- les commandes `Create TOC`, `Show Uploaded Images`, et celles qui ouvrent un fichier de configuration : `Customize CSS`, `Open Config Script`, `Extend Parser`, `Customize Preview Html Head`. Les fichiers du dossier `.crossnote` de l'espace de travail prennent effet lorsque vous les créez vous-même.

## Installer depuis GitHub

- Téléchargez le fichier `markdown-preview-enhanced-*.vsix` depuis les [Releases](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/releases).
- Ouvrez **vscode**, exécutez `Extension: Install from VSIX`, puis choisissez le fichier `*.vsix` que vous venez de télécharger.

## Configuration DevContainer

[DocuKit](https://github.com/logwolvy/docukit) permet une expérience transparente sans installation manuelle de MPE et des dépendances requises.

[➔ Utilisation](usages.md)
