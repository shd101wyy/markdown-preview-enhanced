# Serveur crossnote et wiki autonome

Ces deux fonctionnalités travaillent sur les fichiers Markdown des dossiers de l'espace de travail. Aucune des deux n'est disponible dans VS Code pour le Web.

## Serveur crossnote

Exécutez `Markdown Preview Enhanced: Start Crossnote Server` pour parcourir et modifier les notes de l'espace de travail dans un onglet de navigateur. VS Code affiche le message `crossnote server is running at http://127.0.0.1:3000` avec le bouton `Open in browser`.

La page est le même aperçu que celui de l'extension, avec la [configuration](config.md) de l'espace de travail, dans un éditeur qui lui est propre :

- Choisissez un fichier avec <kbd>ctrl-p</kbd> (ou <kbd>cmd-p</kbd> sur macOS), ouvrez-le en onglets, divisez la page en volets et passez en mode zen.
- L'aperçu suit le fichier : il est rendu de nouveau lorsque le fichier change sur le disque, quel que soit le programme qui l'a modifié.
- Modifiez la note dans l'éditeur à l'intérieur de l'aperçu ; le fichier est écrit aussitôt. Un clic sur la case d'une liste de tâches écrit aussi le fichier.
- Les [Code Chunks](code-chunk.md) peuvent être exécutés, les [exportations](html.md) du menu contextuel fonctionnent, et il y a une [vue en graphe](backlinks-and-graph.md) de tout l'espace de travail.

Le serveur n'écoute que sur `127.0.0.1`, il est donc inaccessible depuis un autre ordinateur, et il ne demande aucun mot de passe. Le port vient du paramètre `crossnoteServePort` (`3000` par défaut). Lorsque le port par défaut est pris, le suivant libre est utilisé ; un port que vous avez choisi vous-même doit être libre.

Exécutez `Markdown Preview Enhanced: Stop Crossnote Server` pour l'arrêter. Il s'arrête aussi lorsque VS Code est fermé.

## Wiki autonome

Exécutez `Markdown Preview Enhanced: Build standalone Wiki (HTML)`, ou choisissez `Export` → `Wiki` dans le menu contextuel de l'aperçu, pour regrouper les notes de l'espace de travail dans **un seul fichier HTML**. Le fichier s'ouvre dans n'importe quel navigateur : ni serveur, ni extension.

- Il contient chaque fichier Markdown des dossiers de l'espace de travail (`.md`, `.markdown`, `.mdx`), chacun rendu à l'avance. `node_modules`, `.git` et les dossiers qui commencent par un point sont laissés de côté, tout comme ce que `.gitignore` exclut.
- Il s'ouvre avec le même éditeur que le serveur crossnote : onglets, volets divisés, le sélecteur de fichiers de <kbd>ctrl-p</kbd> (<kbd>cmd-p</kbd>), le mode zen.
- Les liens entre notes, les [wikilinks](markdown-basics.md?id=wikilinks), les diagrammes, les mathématiques, la table des matières sur le côté, le zoom, la vue en graphe et les backlinks fonctionnent. Les thèmes de l'aperçu, des blocs de code et des présentations peuvent être changés dans le menu contextuel.
- Les images locales sont intégrées au fichier. Les images du web sont téléchargées une fois et intégrées aussi (jusqu'à 8 Mo chacune) ; celle qui ne peut pas être récupérée garde son adresse.
- Le wiki est en lecture seule : les notes ne peuvent pas être modifiées, les Code Chunks ne peuvent pas être exécutés, et il n'y a pas d'exportation.

Une note qui ne peut pas être rendue est laissée de côté. Pour une grande collection de notes, le fichier devient gros, car chaque note et chaque image s'y trouve. Les mathématiques dessinées par MathJax sont chargées depuis un CDN, le lecteur doit donc être en ligne ; KaTeX fait partie du fichier.

[➔ Configuration](config.md)
