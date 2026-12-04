# Éditeur de présentations

![screen shot 2017-07-14 at 12 33 14 pm](https://user-images.githubusercontent.com/1908863/28223480-2c61461c-6891-11e7-9389-5adec0588c32.png)

Markdown Preview Enhanced utilise [reveal.js](https://github.com/hakimel/reveal.js) pour rendre de belles présentations.

[Cliquez ici](https://shd101wyy.github.io/markdown-preview-enhanced/presentation-intro.html) pour voir l'introduction (**Recommandé**). C'est la présentation [`presentation-intro.md`](presentation-intro.md), exportée en HTML.

![presentation](https://user-images.githubusercontent.com/1908863/28202176-caf103c4-6839-11e7-8776-942679f3698b.gif)

## Diapositives

Exécutez `Markdown Preview Enhanced: Insert New Slide`, ou écrivez le marqueur vous-même : tout ce qui suit un commentaire `<!-- slide -->` est une diapositive. L'aperçu se transforme en présentation dès que le fichier a une diapositive.

```markdown
<!-- slide -->

Vos diapositives ici...

<!-- slide -->

## La deuxième diapositive
```

- Ce qui précède la première occurrence de `<!-- slide -->` n'est pas affiché.
- `<!-- slide vertical=true -->` crée une diapositive placée sous la diapositive qui la précède.
- Appuyez sur <kbd>esc</kbd> dans l'aperçu pour voir toutes les diapositives à la fois.

## Front-Matter de présentation

Vous pouvez configurer votre présentation en ajoutant un front-matter à votre fichier Markdown.  
Vous devez écrire vos paramètres sous la section `presentation`.  
Par exemple :

```markdown
---
presentation:
  width: 800
  height: 600
---

<!-- slide -->

Vos diapositives ici...
```

La présentation ci-dessus aura une taille de `800x600`

### Paramètres

Le bloc `presentation` entier est donné à reveal.js, donc toutes les [options de reveal.js](https://revealjs.com/config/) fonctionnent. Par exemple :

```yaml
---
presentation:
  # thème de la présentation
  # === thèmes disponibles ===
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

  # La taille "normale" de la présentation, le ratio d'aspect sera préservé
  # lorsque la présentation est mise à l'échelle pour différentes résolutions. Peut être
  # spécifié en unités de pourcentage.
  width: 960
  height: 700

  # Facteur de la taille d'affichage devant rester vide autour du contenu
  margin: 0.1

  # Limites pour la plus petite/grande échelle possible à appliquer au contenu
  minScale: 0.2
  maxScale: 1.5

  # Afficher les contrôles dans le coin inférieur droit
  controls: true

  # Afficher une barre de progression de la présentation
  progress: true

  # Afficher le numéro de page de la diapositive actuelle
  slideNumber: false

  # Pousser chaque changement de diapositive dans l'historique du navigateur
  history: false

  # Activer les raccourcis clavier pour la navigation
  keyboard: true

  # Activer le mode de vue d'ensemble des diapositives
  overview: true

  # Centrage vertical des diapositives
  center: true

  # Active la navigation tactile sur les appareils avec entrée tactile
  touch: true

  # Mettre en boucle la présentation
  loop: false

  # Changer la direction de la présentation en RTL
  rtl: false

  # Randomise l'ordre des diapositives à chaque chargement de la présentation
  shuffle: false

  # Active/désactive les fragments globalement
  fragments: true

  # Indique si la présentation fonctionne en mode intégré,
  # c'est-à-dire dans une portion limitée de l'écran
  embedded: false

  # Indique si une aide contextuelle doit être affichée lorsque la touche
  # point d'interrogation est pressée
  help: true

  # Affiche les notes du conférencier à tous les spectateurs.
  # Dans une exportation PDF, "separate-page" imprime les notes sur des pages à part.
  showNotes: false

  # Nombre de millisecondes entre le passage automatique à la
  # diapositive suivante, désactivé lorsque défini à 0, cette valeur peut être écrasée
  # en utilisant un attribut data-autoslide sur vos diapositives
  autoSlide: 0

  # Arrêter le défilement automatique après une saisie utilisateur
  autoSlideStoppable: true

  # Activer la navigation par diapositives via la molette de la souris
  mouseWheel: false

  # Ouvre les liens dans un aperçu iframe
  previewLinks: false

  # Style de transition
  transition: "slide" # none/fade/slide/convex/concave/zoom

  # Vitesse de transition
  transitionSpeed: "default" # default/fast/slow

  # Style de transition pour les arrière-plans de diapositives plein écran
  backgroundTransition: "fade" # none/fade/slide/convex/concave/zoom

  # Nombre de diapositives à partir de la position actuelle qui sont visibles
  viewDistance: 3

  # Image d'arrière-plan parallaxe
  parallaxBackgroundImage: "" # ex. "https://s3.amazonaws.com/hakim-static/reveal-js/reveal-parallax-1.jpg"

  # Taille de l'arrière-plan parallaxe
  parallaxBackgroundSize: "" # Syntaxe CSS, ex. "2100px 900px" - seuls les pixels sont actuellement pris en charge (n'utilisez pas % ou auto)

  # Nombre de pixels pour déplacer l'arrière-plan parallaxe par diapositive
  # - Calculé automatiquement sauf si spécifié
  # - Définir à 0 pour désactiver le mouvement sur un axe
  parallaxBackgroundHorizontal: 200
  parallaxBackgroundVertical: 50

  # Charge le plugin des notes du conférencier dans l'exportation HTML,
  # afin que la touche "s" ouvre la fenêtre du conférencier
  enableSpeakerNotes: false
---

```

Le thème peut également être modifié depuis le menu contextuel de l'aperçu (`Reveal.js Theme`) ; cela change le paramètre `revealjsTheme`.

## Personnaliser le style des diapositives

Vous pouvez ajouter un `id` et une `class` à une diapositive spécifique comme ceci :

```markdown
<!-- slide id="my-id" class="my-class1 my-class2" -->
```

Tout autre attribut est également écrit dans la diapositive. reveal.js lit l'arrière-plan, la transition et les notes du conférencier d'une diapositive à partir de tels attributs :

```markdown
<!-- slide data-background-image="/assets/cover.jpg" data-transition="zoom" -->
```

Ou si vous souhaitez uniquement personnaliser la `nième` diapositive, modifiez votre fichier `less` comme ceci :

```less
.markdown-preview.markdown-preview {
  // style de présentation personnalisé
  .reveal .slides {
    // modifier toutes les diapositives
  }

  .slides > section:nth-child(1) {
    // ceci modifiera `la première diapositive`
  }
}
```

## Fragments et notes du conférencier

Une liste dont les éléments apparaissent l'un après l'autre est marquée comme ceci :

```markdown
- Le premier point <!-- .element: class="fragment" -->
- Le deuxième point
- Le troisième point
```

Les notes du conférencier s'écrivent comme un attribut de la diapositive, ou comme du Markdown dans un `aside` de la diapositive :

```markdown
<!-- slide data-notes="Saluez d'abord." -->

<!-- slide -->

<aside class="notes" data-markdown>

Ces **notes** sont pour le conférencier uniquement.

</aside>

## La diapositive
```

L'aperçu n'affiche pas les notes. Elles sont utilisées par les exportations : une exportation HTML les montre dans la fenêtre du conférencier lorsque `enableSpeakerNotes` est activé, et une exportation PDF les imprime lorsque `showNotes` est défini.

## Exportation

- `Export` → `HTML (offline)` écrit un seul fichier qui contient toute la présentation. Ouvrez-le dans un navigateur pour présenter.
- `Export` → `Chrome (Puppeteer)` → `PDF` imprime une page par diapositive.
- `PDF (Prince)` ne peut pas imprimer une présentation. Il donne à la place un lien : ouvrez-le dans Chrome et imprimez la page à partir de là.
- L'exportation [pandoc](pandoc.md) laisse de côté les marqueurs de diapositives, et l'exportation [eBook](ebook.md) ne fait pas de présentation du fichier.

[➔ Pandoc](pandoc.md)
