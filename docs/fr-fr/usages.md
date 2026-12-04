# Utilisation

Ouvrez la **Palette de commandes** (<kbd>ctrl-shift-p</kbd>, ou <kbd>cmd-shift-p</kbd> sur macOS) et tapez `Markdown Preview Enhanced` pour lister les commandes de l'extension. Dans un VS Code qui fonctionne dans une autre langue, les commandes portent des noms traduits et commencent par `MPE:`.

> Cette page concerne l'extension VS Code. Le paquet Atom n'est [plus maintenu](installation.md).

> La touche <kbd>cmd</kbd> pour _Windows_ et _Linux_ correspond à <kbd>ctrl</kbd>.

## Commandes

### Ouvrir un aperçu

- **Markdown Preview Enhanced: Open Preview**  
  <kbd>ctrl-shift-v</kbd>  
  Ouvre l'aperçu dans le groupe d'éditeurs actuel et lui donne le focus.

- **Markdown Preview Enhanced: Open Preview to the Side**  
  <kbd>ctrl-k v</kbd>  
  Ouvre l'aperçu à côté de l'éditeur, en gardant le focus sur l'éditeur.

- **Markdown Preview Enhanced: Open Locked Preview to the Side**  
  <kbd>ctrl-k shift-l</kbd>  
  Pareil, et verrouille l'aperçu sur ce fichier.

- **Markdown Preview Enhanced: Toggle Preview Lock**  
  <kbd>ctrl-k ctrl-shift-l</kbd>  
  Verrouille ou déverrouille l'aperçu. Un aperçu verrouillé ne vous suit pas vers un autre fichier ; le titre de son onglet contient `[Locked]`.

- **Markdown Preview Enhanced: Open Preview in Side Panel**  
  Affiche l'aperçu dans la barre latérale secondaire (Secondary Side Bar), où il reste lorsque vous passez d'un fichier à un autre. La barre de titre du panneau comporte des boutons pour le verrouiller, l'actualiser, ouvrir le fichier source et déplacer l'aperçu dans un onglet d'éditeur. Le paramètre `automaticallyShowPreviewInSidePanel` affiche l'aperçu de chaque fichier Markdown que vous y ouvrez.

L'aperçu obtenu à l'ouverture d'un fichier est décidé par le paramètre `previewMode` :

- **Single Preview** (par défaut) : un seul onglet d'aperçu est partagé par tous les éditeurs. Il affiche le fichier de l'éditeur actif, donc l'ouverture d'un autre fichier change ce qu'il affiche — sauf s'il est verrouillé.
- **Multiple Previews** : chaque fichier a son propre onglet d'aperçu.
- **Previews Only** : un fichier Markdown s'ouvre comme un aperçu au lieu d'un éditeur de texte. Modifiez le fichier dans l'aperçu lui-même : survolez le bloc à modifier et choisissez le bouton d'édition, ou cliquez avec le bouton droit sur l'aperçu et choisissez `Edit Markdown` → `Open In-preview Editor`.

Redémarrez VS Code après avoir modifié ce paramètre.

### Travailler avec les notes

- **Markdown Preview Enhanced: Open Graph View**  
  Affiche les notes de l'espace de travail sous forme de graphe. Voir [Backlinks et vue en graphe](backlinks-and-graph.md).

- **Markdown Preview Enhanced: Copy Block Reference**  
  Ajoute un `^block-id` au paragraphe à la position du curseur, s'il n'en a pas, et copie un lien vers celui-ci. Voir [Références de bloc](markdown-basics.md?id=références-de-bloc-block-id). La commande n'est listée que lorsque `enableWikiLinkSyntax` est activé.

- **Markdown Preview Enhanced: Copy Current Source Path**  
  **Markdown Preview Enhanced: Copy Current Source Relative Path**  
  Copie le chemin du fichier affiché dans l'aperçu.

- **Markdown Preview Enhanced: Open Current Source in Editor**  
  **Markdown Preview Enhanced: Open Current Source in Editor and Close Preview**  
  Ouvre le fichier affiché dans l'aperçu dans un éditeur de texte.

- **Markdown Preview Enhanced: Sync Preview**  
  <kbd>ctrl-shift-s</kbd>  
  Fait défiler l'aperçu jusqu'à la ligne du curseur dans l'éditeur.

### Insérer dans l'éditeur

- **Markdown Preview Enhanced: Create TOC**  
  Insère une table des matières mise à jour à la sauvegarde du fichier. [La documentation est ici](toc.md).

- **Markdown Preview Enhanced: Insert New Slide**  
  Insère `<!-- slide -->` et démarre le [mode présentation](presentation.md).

- **Markdown Preview Enhanced: Insert Table**  
  Insère un tableau Markdown.

- **Markdown Preview Enhanced: Insert Page Break**  
  Insère `<!-- pagebreak -->`.

### Personnaliser

Chacune de ces commandes ouvre un fichier ; chacun existe en version globale et en version d'espace de travail. Voir [Configuration](config.md).

- **Markdown Preview Enhanced: Customize CSS (Global)**, **(Workspace)**  
  Le style de l'aperçu. Voici un [tutoriel](customize-css.md) rapide.

- **Markdown Preview Enhanced: Open Config Script (Global)**, **(Workspace)**  
  Le script `config.js`.

- **Markdown Preview Enhanced: Extend Parser (Global)**, **(Workspace)**  
  Le script `parser.js`. [La documentation est ici](extend-parser.md).

- **Markdown Preview Enhanced: Customize Preview Html Head (Global)**, **(Workspace)**  
  Le fichier `head.html`.

### Images

- **Markdown Preview Enhanced: Image Helper**  
  Insère le lien d'une image, copie un fichier image dans l'espace de travail ou en téléverse une. [La documentation est ici](image-helper.md).
  ![screen shot 2017-06-06 at 3 42 31 pm](https://user-images.githubusercontent.com/1908863/26850896-c43be8e2-4ace-11e7-802d-6a7b51bf3130.png)

- **Markdown Preview Enhanced: Show Uploaded Images**  
  Ouvre le fichier `image_history.md` du [dossier de configuration global](config.md).

### Exécuter du code

- **Markdown Preview Enhanced: Run Code Chunk**  
  <kbd>shift-enter</kbd>  
  Exécute le [Code Chunk](code-chunk.md) dans lequel se trouve le curseur.

- **Markdown Preview Enhanced: Run All Code Chunks**  
  <kbd>ctrl-shift-enter</kbd>  
  Exécute tous les [Code Chunks](code-chunk.md).

Les Code Chunks ne s'exécutent que lorsque le paramètre `enableScriptExecution` est activé.

### Basculer un paramètre

- **Markdown Preview Enhanced: Toggle Scroll Sync**  
  Active ou désactive la synchronisation automatique du défilement.

- **Markdown Preview Enhanced: Toggle Live Update**  
  Active ou désactive la mise à jour en direct. Lorsqu'elle est désactivée, l'aperçu n'est rendu qu'à la sauvegarde du fichier.

- **Markdown Preview Enhanced: Toggle Break On Single New Line**  
  Active ou désactive les sauts de ligne sur une seule nouvelle ligne.

### Traduire

- **Markdown Preview Enhanced: Set AI Translation API Key**
- **Markdown Preview Enhanced: Translate Current Preview**
- **Markdown Preview Enhanced: Show Original Translation**  
  Traduit l'aperçu en chinois via le fournisseur d'IA de votre choix. [La documentation est ici](ai-translation.md).

### Servir et exporter un wiki

- **Markdown Preview Enhanced: Start Crossnote Server**, **Stop Crossnote Server**  
  Parcourez les notes de l'espace de travail dans un navigateur.

- **Markdown Preview Enhanced: Build standalone Wiki (HTML)**  
  Regroupe les notes de l'espace de travail dans un seul fichier HTML. [La documentation est ici](serve-and-wiki.md).

## Dans l'aperçu

**Cliquez avec le bouton droit** sur l'aperçu pour ouvrir son menu contextuel :

![context menu](https://user-images.githubusercontent.com/1908863/28199502-b9ba39c6-682b-11e7-8bb9-89661100389e.png)

- `Copy` (lorsque du texte est sélectionné), `Open Graph View`, `Open in Browser`, `Translate` / `Show Original`.
- `Export` : `HTML`, `Chrome (Puppeteer)`, `PDF (Prince)`, `eBook`, `Pandoc`, `Save as Markdown` et `Wiki`. Voir [Exportation de documents](html.md).
- `Edit Markdown` : ouvre le fichier dans l'éditeur, ou dans l'éditeur à l'intérieur de l'aperçu.
- `Zen Mode` : masque les boutons des blocs, l'éditeur à l'intérieur de l'aperçu et le temps de lecture.
- `Image Helper`, `Sync Source`, `Zoom`.
- `Preview Theme`, `Code Block Theme`, `Reveal.js Theme` : modifient le paramètre du même nom, dans les paramètres utilisateur.

Autour de l'aperçu :

- Les boutons en haut à droite, affichés lorsque la souris survole l'aperçu, remontent en haut, actualisent l'aperçu (ses caches sont vidés et le fichier est de nouveau rendu) et affichent ou masquent la table des matières.
- La barre en bas affiche le temps de lecture et comporte des boutons pour la vue en graphe, les [backlinks](backlinks-and-graph.md), le zoom et le menu.
- <kbd>esc</kbd> affiche ou masque la table des matières à côté de l'aperçu. Dans une présentation, elle affiche ou masque la vue d'ensemble.
- <kbd>ctrl-shift-s</kbd> lorsque l'aperçu a le focus fait défiler l'éditeur jusqu'au texte que vous êtes en train de lire — l'élément `Sync Source` du menu.
- Maintenez <kbd>ctrl</kbd> (ou <kbd>cmd</kbd>) et tournez la molette de la souris pour zoomer sur l'aperçu. Le zoom va de 20 % à 500 % ; le menu et la barre en bas comportent aussi des boutons pour cela. Le paramètre `mouseWheelZoom` désactive le zoom à la molette.
- Cliquez sur une image pour l'afficher sur toute la fenêtre. <kbd>esc</kbd> ou un clic sur l'arrière-plan la ferme.
- Survolez un bloc pour copier son Markdown, l'éditer dans l'aperçu ou le copier dans le presse-papiers sous forme d'image.

La synchronisation du défilement est activée par défaut : l'aperçu suit le curseur dans l'éditeur, et le défilement de l'aperçu fait défiler l'éditeur. Les paramètres `scrollSync`, `clickPreviewToRevealSource` et `highlightEditorSelectionInPreview` décident de ce qui est synchronisé.

## Raccourcis clavier

| Raccourcis                               | Fonctionnalité                                                     |
| ---------------------------------------- | ------------------------------------------------------------------ |
| <kbd>ctrl-shift-v</kbd>                  | Ouvrir l'aperçu                                                    |
| <kbd>ctrl-k v</kbd>                      | Ouvrir l'aperçu à côté                                             |
| <kbd>ctrl-k shift-l</kbd>                | Ouvrir l'aperçu verrouillé à côté                                  |
| <kbd>ctrl-k ctrl-shift-l</kbd>           | Verrouiller ou déverrouiller l'aperçu                              |
| <kbd>ctrl-shift-s</kbd>                  | Synchroniser l'aperçu (dans l'éditeur) / la source (dans l'aperçu) |
| <kbd>shift-enter</kbd>                   | Exécuter le Code Chunk                                             |
| <kbd>ctrl-shift-enter</kbd>              | Exécuter tous les Code Chunks                                      |
| <kbd>esc</kbd> (dans l'aperçu)           | Afficher ou masquer la table des matières                          |
| <kbd>ctrl</kbd>/<kbd>cmd</kbd> + molette | Zoomer sur l'aperçu                                                |

## Paramètres du paquet

### VS Code

Exécutez `Preferences: Open Settings` et recherchez `@ext:shd101wyy.markdown-preview-enhanced` pour voir tous les paramètres de l'extension. Dans `settings.json`, les paramètres commencent par `markdown-preview-enhanced.`.

![package settings](https://user-images.githubusercontent.com/1908863/28199551-2719acb8-682c-11e7-8163-e064ad8fe41c.png)

Tous les paramètres sont décrits dans [Paramètres](settings.md).

### Atom

Pour ouvrir les paramètres du paquet, appuyez sur <kbd>cmd-shift-p</kbd> puis choisissez `Settings View: Open`, ensuite cliquez sur `Packages`.

Recherchez `markdown-preview-enhanced` sous `Installed Packages` :  
![screen shot 2017-06-06 at 3 57 22 pm](https://user-images.githubusercontent.com/1908863/26851561-d6b1ca30-4ad0-11e7-96fd-6e436b5de45b.png)

Cliquez sur le bouton `Settings` :

![screen shot 2017-07-14 at 12 35 13 am](https://user-images.githubusercontent.com/1908863/28199574-50595dbc-682c-11e7-9d94-264e46387da8.png)

[➔ Les bases de Markdown](markdown-basics.md)
