# Backlinks et vue en graphe

Ces deux fonctionnalités travaillent sur les liens entre les notes d'un espace de travail : les [wikilinks](markdown-basics.md?id=wikilinks) tels que `[[Note]]`, les liens vers un autre fichier Markdown, et les intégrations. Une note qui renvoie à la note que vous lisez est un _backlink_ de celle-ci.

## Backlinks

Les backlinks d'une note sont affichés à la fin de son aperçu :

- Cliquez sur le bouton en forme de maillon de chaîne `Toggle backlinks` dans la barre en bas de l'aperçu.
- Ou définissez `alwaysShowBacklinksInPreview` pour les afficher dans chaque aperçu. Le bouton épingle en haut des backlinks active ou désactive ce paramètre.
- Le bouton d'actualisation des backlinks les calcule de nouveau.

Pour chaque note qui renvoie à la note actuelle, le titre de cette note est affiché sous forme de lien, avec le texte de chaque endroit qui renvoie et un bouton qui ouvre la note à cette ligne. Les notes sont ordonnées par la date de leur dernier changement, la plus récente d'abord. Les backlinks ne sont pas affichés dans une [présentation](presentation.md).

## Vue en graphe

Exécutez `Markdown Preview Enhanced: Open Graph View`, ou choisissez `Open Graph View` dans le menu contextuel de l'aperçu ou de l'éditeur, ou cliquez sur le bouton dans la barre en bas de l'aperçu. Le graphe s'ouvre dans un volet à côté de l'éditeur.

Chaque note de l'espace de travail est un nœud, et chaque lien entre deux notes est une ligne. Plus une note a de liens, plus son nœud est grand. Le nœud du fichier actif est marqué, et le graphe est construit de nouveau lorsqu'un fichier Markdown est sauvegardé.

- **Rechercher des notes** : trouvez une note par son nom.
- **Global** : tout l'espace de travail. **Local** : seulement les notes reliées au fichier actuel. Le curseur définit à combien de liens de distance une note peut se trouver, de 1 à 5.
- La direction des liens : tous, seulement les liens du fichier actuel, les liens du fichier actuel vers les autres, ou les liens des autres fichiers vers le fichier actuel.
- **Colorer les nœuds par dossier**.
- Faites glisser le canevas pour le déplacer, et tournez la molette de la souris pour zoomer et dézoomer. Survolez un nœud pour mettre ses liens en surbrillance ; cliquez sur un nœud pour ouvrir la note — une note qui n'existe pas encore est créée.

[➔ Mathématiques](math.md)
