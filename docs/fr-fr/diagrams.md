# Diagrammes

**Markdown Preview Enhanced** prend en charge le rendu des diagrammes `flow charts`, `sequence diagrams`, `mermaid`, `pele`, `PlantUML`, `WaveDrom`, `Bitfield`, `GraphViz`, `Vega & Vega-lite`, `D2`, `TikZ`, `WebSequenceDiagrams` et `Kroki`.
Vous pouvez également rendre `Python Matplotlib`, `Plotly` et toutes sortes d'autres graphiques et diagrammes en utilisant [Code Chunk](code-chunk.md).

Un diagramme s'écrit dans un bloc de code délimité dont le langage le nomme. Les [Attributs](#attributs) entre accolades, après le langage, changent la façon dont il est dessiné. La façon dont un diagramme ressort dans une exportation est décrite à la fin de cette page.

## Mermaid

Markdown Preview Enhanced utilise [mermaid](https://github.com/knsv/mermaid) pour rendre les organigrammes, les diagrammes de séquence, les diagrammes de classes, les diagrammes d'état, les diagrammes de Gantt, et plus encore.

- Les blocs de code avec la notation `mermaid` seront rendus par [mermaid](https://github.com/knsv/mermaid).
- Consultez la [documentation mermaid](https://mermaid.js.org/intro/) pour plus d'informations sur les diagrammes et la façon de les créer
  ![screen shot 2017-06-05 at 8 04 58 pm](https://cloud.githubusercontent.com/assets/1908863/26809423/42afb410-4a2a-11e7-8a18-57e7c67caa9f.png)

Le thème des diagrammes vient du paramètre `mermaidTheme` : `default`, `dark`, `forest`, `neutral` ou `null`.

Pour changer davantage de choses, ajoutez un objet `mermaidConfig` au script [config.js](config.md). Il est donné à `mermaid.initialize`, et un `theme` qu'il contient passe avant le paramètre `mermaidTheme` :

```javascript
({
  mermaidConfig: {
    theme: "base",
    themeVariables: {
      primaryColor: "#ffe8a3",
    },
  },
});
```

Vous pouvez également enregistrer des logos d'icônes dans head.html (ouvert via la commande `Markdown Preview Enhanced: Customize Preview Html Head (Global)` ou `(Workspace)`). Le script ne s'exécute que lorsque le paramètre `enablePreviewScripts` est activé :

```html
<script type="text/javascript">
  const configureMermaidIconPacks = () => {
    window["mermaid"].registerIconPacks([
      {
        name: "logos",
        loader: () =>
          fetch(
            "https://unpkg.com/@iconify-json/logos/icons.json",
          ).then((res) => res.json()),
      },
    ]);
  };

  if (document.readyState !== "loading") {
    configureMermaidIconPacks();
  } else {
    document.addEventListener("DOMContentLoaded", () => {
      configureMermaidIconPacks();
    });
  }
</script>
```

## Pele

Un bloc de code `pele` contient la même syntaxe Mermaid, mais est dessiné par [pele](https://pele.run) au lieu de mermaid.js. Pele est un petit et rapide moteur de rendu de la syntaxe Mermaid ; il prend en charge tous les types de diagrammes que Mermaid possède.

````markdown
```pele
flowchart LR
  A[Write] --> B[Preview] --> C[Export]
```
````

- Un diagramme est dessiné d'un coup, avec le reste de la page, et prend ses couleurs de la page, en clair comme en sombre.
- Une clôture en deux-points (`:::pele`) et une importation (`@import "diagram.pele"`, voir [Importer des fichiers externes](file-imports.md)) fonctionnent aussi.
- `{code_block=true}` affiche la source au lieu du diagramme.
- Une variable `--pele-*` définie dans le style de l'aperçu restyle les diagrammes, par exemple dans [style.less](customize-css.md) :

```less
:root {
  --pele-accent: #e0820c;
  --pele-border: #e0820c;
}
```

- Un diagramme qui ne peut pas être dessiné affiche son erreur sous forme de texte, en nommant la ligne.

Pele fonctionne dans l'aperçu, le [serveur crossnote et le wiki autonome](serve-and-wiki.md), les présentations, l'exportation HTML et l'exportation PDF Chrome. Dans les exportations pandoc et Markdown, il devient une image.

## PlantUML

Markdown Preview Enhanced utilise [PlantUML](https://plantuml.com/) pour créer différents types de graphiques.

- Les blocs de code avec la notation `puml` ou `plantuml` seront rendus par [PlantUML](https://plantuml.com/).
- Vous pouvez installer [Graphviz](https://www.graphviz.org/) (non obligatoire) pour générer tous les types de diagrammes.
- Aucun `plantuml.jar` n'est fourni avec l'extension. Définissez soit `plantumlJarPath` avec le chemin de `plantuml.jar` ([téléchargement](https://plantuml.com/download)) ; **Java** est nécessaire pour cela — soit `plantumlServer` avec un serveur PlantUML, par exemple `https://kroki.io/plantuml/svg/`. VS Code pour le Web ne peut utiliser que le serveur.

![screen shot 2017-06-05 at 8 05 55 pm](https://cloud.githubusercontent.com/assets/1908863/26809436/65414084-4a2a-11e7-91ee-7b03b0496513.png)

Si `@start...` n'est pas trouvé, alors `@startuml ... @enduml` sera automatiquement inséré.

## WaveDrom

Markdown Preview Enhanced utilise [WaveDrom](https://wavedrom.com/) pour créer des diagrammes de timing numériques.

- Les blocs de code avec la notation `wavedrom` seront rendus par [WaveDrom](https://github.com/drom/wavedrom).

![screen shot 2017-06-05 at 8 07 30 pm](https://cloud.githubusercontent.com/assets/1908863/26809462/9dc3eb96-4a2a-11e7-90e7-ad6bcb8dbdb1.png)

Les diagrammes [Bitfield](https://github.com/wavedrom/bitfield) sont également pris en charge. Veuillez utiliser `bitfield` ou `bit-field` comme identifiant de langage.

## GraphViz

Markdown Preview Enhanced utilise [Viz.js](https://github.com/mdaines/viz.js) pour rendre les diagrammes en [langage dot](https://tinyurl.com/kjoouup).

- Les blocs de code avec la notation `viz` ou `dot` seront rendus par [Viz.js](https://github.com/mdaines/viz.js).
- Vous pouvez choisir différents moteurs en spécifiant `{engine="..."}`. Les moteurs `circo`, `dot`, `neato`, `osage` ou `twopi` sont pris en charge. Le moteur par défaut est `dot`.

![screen shot 2018-03-18 at 3 18 17 pm](https://user-images.githubusercontent.com/1908863/37570596-a565306e-2abf-11e8-8904-d73306f675ec.png)

## D2

Markdown Preview Enhanced utilise [D2](https://d2lang.com/) pour rendre des diagrammes. D2 est un langage de diagrammation déclaratif qui transforme le texte en diagrammes.

- [D2](https://d2lang.com/) doit être installé et disponible dans votre `PATH` (ou configuré via `d2Path` dans les paramètres).
- Les blocs de code avec la notation `d2` seront rendus par [D2](https://d2lang.com/).
- Consultez la [documentation D2](https://d2lang.com/tour/intro/) pour la référence complète de la syntaxe.

Vous pouvez remplacer le moteur de mise en page, le thème et le style sketch par bloc de code :
![d2-test](https://github.com/user-attachments/assets/809cc0e7-e7a0-4637-9a4d-3992edab725d)

| Attribut | Description                                                              | Défaut  |
| -------- | ------------------------------------------------------------------------ | ------- |
| `layout` | Moteur de mise en page : `dagre`, `elk`, `tala`                          | `dagre` |
| `theme`  | Numéro d'ID du thème (voir [thèmes D2](https://d2lang.com/tour/themes/)) | `0`     |
| `sketch` | Rendu en style dessiné à la main / sketch                                | `false` |

Les valeurs par défaut globales peuvent être configurées dans les [paramètres du paquet](usages.md?id=paramètres-du-paquet) :

| Paramètre  | Description                       | Défaut  |
| ---------- | --------------------------------- | ------- |
| `d2Path`   | Chemin vers l'exécutable `d2`     | `d2`    |
| `d2Layout` | Moteur de mise en page par défaut | `dagre` |
| `d2Theme`  | ID de thème par défaut            | `0`     |
| `d2Sketch` | Mode sketch par défaut            | `false` |

> **Remarque :** Le rendu D2 nécessite que la CLI `d2` soit installée sur votre machine. Si elle n'est pas trouvée, le bloc de code sera affiché en texte brut. Consultez le [guide d'installation de D2](https://d2lang.com/tour/install/) pour les instructions. D2 n'est pas disponible dans VS Code pour le Web.

## TikZ

Markdown Preview Enhanced prend en charge le rendu des diagrammes [TikZ](https://tikz.dev/) via des blocs de code délimités par `tikz`.

- Dans Node.js (VS Code desktop) : rend TikZ en SVG côté serveur en utilisant [node-tikzjax](https://github.com/prinsss/node-tikzjax), avec mise en cache.
- Dans le web (extension web VS Code) et l'exportation HTML : recourt au rendu côté client via [tikzjax.com](https://tikzjax.com).
- Si `\begin{document}...\end{document}` n'est pas présent, il est automatiquement ajouté.
- Charge automatiquement les paquets TeX de base : `amsmath`, `amssymb`, `amsfonts`, `amstext`, `array`.
- Détecte et charge automatiquement les paquets spécialisés : `tikz-cd` (pour `\begin{tikzcd}`), `pgfplots` (pour `\begin{axis}`), `circuitikz` (pour `\begin{circuitikz}`), `chemfig` (pour `\chemfig`), `tikz-3dplot` (pour `\tdplotsetmaincoords`).

Options par bloc prises en charge dans la chaîne d'information du délimiteur :

| Option                              | Description                                    | Valeurs acceptées              |
| ----------------------------------- | ---------------------------------------------- | ------------------------------ |
| `texPackages` / `tex_packages`      | Paquets TeX supplémentaires à charger          | Liste séparée par des virgules |
| `tikzLibraries` / `tikz_libraries`  | Bibliothèques TikZ à charger                   | Liste séparée par des virgules |
| `addToPreamble` / `add_to_preamble` | Code LaTeX personnalisé à ajouter au préambule | Chaîne LaTeX                   |
| `showConsole` / `show_console`      | Afficher la sortie de la console               | `true` / `false`               |
| `embedFontCss` / `embed_font_css`   | Intégrer le CSS des polices                    | `true` / `false`               |
| `fontCssUrl` / `font_css_url`       | URL personnalisée du CSS des polices           | Chaîne URL                     |

> **Remarque :** Le rendu TikZ nécessite un accès réseau pour le rendu côté client (tikzjax.com). Le rendu côté serveur avec node-tikzjax fonctionne hors ligne après la configuration initiale.

## WebSequenceDiagrams

Markdown Preview Enhanced prend en charge le rendu de [WebSequenceDiagrams](https://www.websequencediagrams.com/) via des blocs de code délimités par `wsd`.

- Les blocs de code avec la notation `wsd` seront rendus par [WebSequenceDiagrams](https://www.websequencediagrams.com/).
- L'attribut `style` choisit l'apparence du diagramme : `default`, `modern-blue` ou `napkin`, par exemple `wsd {style="napkin"}`.
- Les paramètres `webSequenceDiagramsApiKey` et `webSequenceDiagramsServer` se trouvent dans les [paramètres du paquet](usages.md?id=paramètres-du-paquet). Une clé API est nécessaire pour les diagrammes larges.

> **Remarque :** Le rendu WebSequenceDiagrams nécessite un accès réseau à websequencediagrams.com.

## Vega et Vega-lite

Markdown Preview Enhanced prend en charge les diagrammes **statiques** [vega](https://vega.github.io/vega/) et [vega-lite](https://vega.github.io/vega-lite/).

- Les blocs de code avec la notation `vega` seront rendus par [vega](https://vega.github.io/vega/).
- Les blocs de code avec la notation `vega-lite` seront rendus par [vega-lite](https://vega.github.io/vega-lite/).
- Les entrées `JSON` et `YAML` sont toutes deux prises en charge.
- Ajoutez `{interactive=true}` pour laisser le lecteur interagir avec le diagramme dans l'aperçu et dans les présentations.

![screen shot 2017-07-28 at 7 59 58 am](https://user-images.githubusercontent.com/1908863/28718265-d023e1c2-736a-11e7-8678-a29704f3a23c.png)

Vous pouvez également [@importer](file-imports.md) un fichier `JSON` ou `YAML` comme diagramme `vega`, par exemple :

```markdown
@import "your_vega_source.json" {as="vega"}
@import "your_vega_lite_source.json" {as="vega-lite"}
```

## Kroki

Markdown Preview Enhanced prend en charge [Kroki](https://kroki.io/), qui supporte différents types de diagrammes. Il suffit de définir `kroki=true` ou `kroki=DIAGRAM_TYPE` dans les attributs du bloc de code pour l'activer.

````markdown
```blockdiag {kroki=true}
blockdiag {
  Kroki -> generates -> "Block diagrams";
  Kroki -> is -> "very easy!";

  Kroki [color = "greenyellow"];
  "Block diagrams" [color = "pink"];
  "very easy!" [color = "orange"];
}
```

```javascript {kroki="wavedrom"}
{
  signal: [
    { name: "clk", wave: "p.....|..." },
    {
      name: "Data",
      wave: "x.345x|=.x",
      data: ["head", "body", "tail", "data"],
    },
    { name: "Request", wave: "0.1..0|1.0" },
    {},
    { name: "Acknowledge", wave: "1.....|01." },
  ];
}
```
````

## CSV

Un bloc de code avec la notation `csv` sera rendu sous forme de tableau. La première ligne est l'en-tête.

````markdown
```csv
name,city,note
Ali,Lahore,"big, busy"
Sara,Karachi,42
```
````

- Entourez une valeur de guillemets doubles si elle contient une virgule.
- Le délimiteur est détecté automatiquement, donc les données séparées par `;` fonctionnent aussi.
- Les cellules sont affichées en texte brut : le HTML ou le Markdown dans une cellule n'est pas rendu.
- Si le CSV ne peut pas être analysé, par exemple à cause d'un guillemet non fermé, l'erreur est affichée à la place du tableau.

Pour rendre un fichier `.csv` sous forme de tableau, utilisez plutôt [@import](file-imports.md).

## Attributs

Si vous ne souhaitez pas rendre les graphiques mais seulement afficher le bloc de code, vous pouvez ajouter `{code_block=true}` comme ci-dessous :

    ```mermaid {code_block=true}
    // votre code mermaid ici
    ```

Chaque diagramme accepte ces attributs :

| Attribut         | Description                                                                |
| ---------------- | -------------------------------------------------------------------------- |
| `code_block`     | `true` affiche la source au lieu du diagramme.                             |
| `hide`           | `true` masque la source ; le diagramme seul est affiché.                   |
| `output_first`   | `true` place le diagramme avant la source.                                 |
| `class`, `id`    | Sont écrits dans l'élément autour du diagramme.                            |
| `align`, `width` | Sont écrits dans l'élément autour du diagramme, comme tout autre attribut. |

Par exemple :

    ```puml {align="center"}
    a->b
    ```

mettra le diagramme puml au centre de l'aperçu.

## Diagrammes dans les exportations

L'exportation HTML, l'[exportation Chrome (Puppeteer)](puppeteer.md) et le [wiki autonome](serve-and-wiki.md) dessinent tous les diagrammes.

Dans l'exportation [pandoc](pandoc.md) et dans l'exportation [GFM Markdown](markdown.md), les diagrammes qu'un script dessine dans la page sont enregistrés comme images PNG : `mermaid`, `pele`, `wavedrom`, `puml` et `plantuml`, `viz` et `dot`, `vega`, `vega-lite`. `d2`, `tikz`, `bitfield`, `wsd`, `csv` et Kroki y restent des blocs de code.

Les images sont enregistrées dans le dossier `image_dir` du bloc `markdown:` du front matter, ou dans le `imageFolderPath` défini dans les paramètres du paquet. Vous pouvez contrôler le nom du fichier image exporté en déclarant `{filename="your_file_name.png"}`.

Par exemple :

    ```mermaid {filename="my_mermaid.png"}
    ...
    ```

> `mermaid` et `wavedrom` sont dessinés par [`@mermaid-js/mermaid-cli`](https://github.com/mermaid-js/mermaid-cli) et [`wavedrom-cli`](https://github.com/wavedrom/cli), qui sont exécutés via `npx` et téléchargés à la première exportation.
>
> L'exportation [eBook](ebook.md) n'a pas de scripts : `mermaid`, `pele`, `wavedrom` et un diagramme Vega interactif y manquent, tandis que PlantUML, GraphViz et un diagramme Vega statique sont dessinés.

[➔ TOC](toc.md)
