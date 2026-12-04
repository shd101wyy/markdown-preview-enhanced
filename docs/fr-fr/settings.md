# Paramètres

Tous les paramètres de l'extension sont des paramètres VS Code. Exécutez `Preferences: Open Settings` et recherchez `@ext:shd101wyy.markdown-preview-enhanced`, ou modifiez `settings.json`, où chaque paramètre commence par `markdown-preview-enhanced.`. Les tableaux ci-dessous omettent ce préfixe.

Le thème de l'aperçu, le thème des blocs de code et le thème des présentations peuvent également être modifiés depuis le [menu contextuel de l'aperçu](usages.md?id=dans-laperçu).

## Aperçu

| Paramètre                                       | Défaut                                                                | Description                                                                                                                                                                                                                 |
| ----------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `previewMode`                                   | `Single Preview`                                                      | `Single Preview` : un seul aperçu pour tous les éditeurs. `Multiple Previews` : un aperçu par fichier. `Previews Only` : ouvre les fichiers Markdown comme des aperçus. Redémarrez VS Code après un changement.             |
| `showPreviewTabTitlePrefix`                     | `true`                                                                | Affiche le préfixe `Preview` dans le titre d'un onglet d'aperçu.                                                                                                                                                            |
| `automaticallyShowPreviewOfMarkdownBeingEdited` | `false`                                                               | Ouvre un aperçu à côté d'un fichier Markdown qui n'en a pas, et affiche l'aperçu d'un fichier qui en a un, lorsque le fichier devient actif.                                                                                |
| `automaticallyShowPreviewInSidePanel`           | `false`                                                               | Affiche l'aperçu de chaque fichier Markdown que vous ouvrez dans la barre latérale.                                                                                                                                         |
| `disableAutoPreviewForUriSchemes`               | `["vscode-notebook-cell"]`                                            | Les documents avec l'un de ces schémas URI ne déclenchent pas d'aperçu automatique.                                                                                                                                         |
| `disableAutoPreviewForFilePatterns`             | `[]`                                                                  | Les noms de fichiers (avec `*` comme joker) qui ne déclenchent pas d'aperçu automatique.                                                                                                                                    |
| `scrollSync`                                    | `true`                                                                | Fait défiler l'aperçu avec l'éditeur, et l'éditeur avec l'aperçu.                                                                                                                                                           |
| `clickPreviewToRevealSource`                    | `false`                                                               | Un clic dans l'aperçu fait défiler l'éditeur jusqu'à ce texte et y déplace le curseur ; la sélection de texte dans l'aperçu la sélectionne dans l'éditeur. Rouvrez l'aperçu après un changement.                            |
| `highlightEditorSelectionInPreview`             | `true`                                                                | Surligne dans l'aperçu le texte sélectionné dans l'éditeur.                                                                                                                                                                 |
| `liveUpdate`                                    | `true`                                                                | Rend l'aperçu pendant que vous tapez. Lorsqu'il est désactivé, l'aperçu est rendu à la sauvegarde du fichier.                                                                                                               |
| `liveUpdateDebounceMs`                          | `300`                                                                 | Durée d'attente, en millisecondes, après un changement avant que l'aperçu soit rendu. `0` rend immédiatement.                                                                                                               |
| `previewTheme`                                  | `github-light.css`                                                    | Le thème de l'aperçu, par exemple `github-light.css`, `one-dark.css` ou `gothic.css`.                                                                                                                                       |
| `previewColorScheme`                            | `selectedPreviewTheme`                                                | `selectedPreviewTheme` : toujours le `previewTheme`. `systemColorScheme` : bascule entre le thème clair et le thème sombre de l'aperçu selon le système. `editorColorScheme` : pareil avec le thème de couleurs de VS Code. |
| `codeBlockTheme`                                | `auto.css`                                                            | Le thème des blocs de code. `auto.css` choisit celui qui correspond au thème de l'aperçu.                                                                                                                                   |
| `enablePreviewZenMode`                          | `true`                                                                | Masque ce qui n'est pas le contenu de l'aperçu : les boutons d'un bloc, l'éditeur à l'intérieur de l'aperçu, le temps de lecture.                                                                                           |
| `enablePreviewContextMenu`                      | `true`                                                                | Affiche le menu contextuel propre à l'extension dans l'aperçu. Lorsqu'il est désactivé, le menu du navigateur est affiché.                                                                                                  |
| `enablePreviewContextMenuAnimation`             | `true`                                                                | Fait apparaître et disparaître le menu contextuel en fondu. Lorsqu'elle est désactivée, le menu s'ouvre et se ferme instantanément.                                                                                         |
| `useVSCodeThemeForContextMenu`                  | `false`                                                               | Dessine le menu contextuel avec les couleurs et la police du thème VS Code.                                                                                                                                                 |
| `enableImageLightbox`                           | `true`                                                                | Un clic sur une image l'affiche sur tout l'aperçu.                                                                                                                                                                          |
| `mouseWheelZoom`                                | `true`                                                                | Zoom sur l'aperçu avec la molette de la souris pendant que `Ctrl` (ou `Cmd` sur macOS) est maintenue.                                                                                                                       |
| `alwaysShowBacklinksInPreview`                  | `false`                                                               | Affiche les [backlinks](backlinks-and-graph.md) sous chaque aperçu.                                                                                                                                                         |
| `markdownFileExtensions`                        | `.md`, `.markdown`, `.mdown`, `.mkdn`, `.mkd`, `.rmd`, `.qmd`, `.mdx` | Les extensions de fichier considérées comme du Markdown.                                                                                                                                                                    |
| `maxNoteFileSize`                               | `5242880`                                                             | La taille maximale, en octets, d'un fichier indexé pour les wikilinks, les backlinks et les tags. `0` signifie aucune limite.                                                                                               |
| `hideDefaultVSCodeMarkdownPreviewButtons`       | `true`                                                                | Masque les boutons de l'aperçu Markdown fourni avec VS Code. Redémarrez VS Code après un changement.                                                                                                                        |

## Markdown

| Paramètre                    | Défaut                                                 | Description                                                                                                                                                                                               |
| ---------------------------- | ------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `markdownParser`             | `markdown-it`                                          | `markdown-it` : le parseur intégré. `pandoc` : rend avec [pandoc](pandoc.md?id=parseur-pandoc), qui doit être installé ; pas dans VS Code pour le Web. `markdown-yo` : un parseur expérimental et rapide. |
| `breakOnSingleNewLine`       | `true`                                                 | Termine une ligne par un seul saut de ligne, comme sur GitHub. Sans cela, un seul saut de ligne ne coupe pas la ligne.                                                                                    |
| `enableLinkify`              | `true`                                                 | Transforme une adresse écrite dans le texte en lien.                                                                                                                                                      |
| `enableTypographer`          | `false`                                                | Transforme `"` et `--` en guillemets et tirets typographiques.                                                                                                                                            |
| `enableEmojiSyntax`          | `true`                                                 | `:smile:` et les icônes Font Awesome telles que `:fa-car:`. Pas avec le parseur `pandoc`.                                                                                                                 |
| `enableExtendedTableSyntax`  | `false`                                                | Fusionne les cellules des tableaux. Voir [Syntaxe étendue](markdown-basics.md?id=syntaxe-étendue).                                                                                                        |
| `enableCriticMarkupSyntax`   | `false`                                                | [CriticMarkup](https://criticmarkup.com/users-guide.php). Pas avec le parseur `pandoc`.                                                                                                                   |
| `frontMatterRenderingOption` | `none`                                                 | Affiche le front matter dans l'aperçu : `none`, `table`, `vertical table` ou `code block`.                                                                                                                |
| `enableHTML5Embed`           | `false`                                                | Transforme un lien vers un fichier audio ou vidéo en lecteur.                                                                                                                                             |
| `HTML5EmbedUseImageSyntax`   | `true`                                                 | Le lecteur est également écrit pour `![](...)`.                                                                                                                                                           |
| `HTML5EmbedUseLinkSyntax`    | `false`                                                | Le lecteur est également écrit pour un lien simple `[...](...)`.                                                                                                                                          |
| `HTML5EmbedIsAllowedHttp`    | `false`                                                | Intègre aussi un fichier provenant d'une adresse `http://`.                                                                                                                                               |
| `HTML5EmbedAudioAttributes`  | `controls preload="metadata" width="320"`              | Les attributs de la balise `<audio>`.                                                                                                                                                                     |
| `HTML5EmbedVideoAttributes`  | `controls preload="metadata" width="320" height="240"` | Les attributs de la balise `<video>`.                                                                                                                                                                     |

## Wikilinks et tags

| Paramètre                          | Défaut     | Description                                                                                                                                                                                                    |
| ---------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableWikiLinkSyntax`             | `true`     | Liens `[[Note]]`. Lorsqu'il est désactivé, `[[...]]` reste tel quel ; les intégrations `![[Note]]` continuent de fonctionner. Voir [Wikilinks](markdown-basics.md?id=wikilinks).                               |
| `useGitHubStylePipedLink`          | `false`    | `[[Note|Text]]` par défaut. Activé : l'ordre GitHub, `[[Text|Note]]`.                                                                                                                                          |
| `wikiLinkResolution`               | `relative` | `relative` : cherche la note à côté de la note actuelle. `shortest` : la trouve n'importe où dans l'espace de travail, par le chemin le plus court. `absolute` : à partir de la racine de l'espace de travail. |
| `wikiLinkTargetFileExtension`      | `.md`      | L'extension qu'obtient un wikilink lorsqu'il n'en indique aucune.                                                                                                                                              |
| `wikiLinkTargetFileNameChangeCase` | `none`     | Change la casse du nom de fichier qu'un wikilink nomme, par exemple en `kebabCase`.                                                                                                                            |
| `enableTagSyntax`                  | `true`     | `#tag` dans le texte. Voir [Tags](markdown-basics.md?id=tags).                                                                                                                                                 |

## Mathématiques

| Paramètre                    | Défaut                                                    | Description                                                                                     |
| ---------------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `mathRenderingOption`        | `KaTeX`                                                   | `KaTeX`, `MathJax`, ou `None` pour désactiver les mathématiques. Voir [Mathématiques](math.md). |
| `mathInlineDelimiters`       | `$...$` et `\(...\)`                                      | Les délimiteurs d'une expression à l'intérieur d'une ligne de texte.                            |
| `mathBlockDelimiters`        | `$$...$$` et `\[...\]`                                    | Les délimiteurs d'une expression sur ses propres lignes.                                        |
| `mathjaxScriptSrc`           | `https://cdn.jsdelivr.net/npm/mathjax@4/tex-mml-chtml.js` | L'adresse d'où MathJax est chargé. Laissez vide pour cette valeur par défaut.                   |
| `mathRenderingOnlineService` | `https://latex.codecogs.com/gif.latex`                    | Le service qui transforme une expression en image pour l'[exportation Markdown](markdown.md).   |

`mathjaxV3ScriptSrc` est l'ancien nom de `mathjaxScriptSrc`.

## Diagrammes

| Paramètre                   | Défaut                                | Description                                                                                                       |
| --------------------------- | ------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `mermaidTheme`              | `default`                             | Le thème des diagrammes Mermaid : `default`, `dark`, `forest`, `neutral` ou `null`.                               |
| `plantumlServer`            | _empty_                               | Rend PlantUML sur un serveur, par exemple `https://kroki.io/plantuml/svg/`, au lieu de passer par `plantuml.jar`. |
| `plantumlJarPath`           | _empty_                               | Le chemin de `plantuml.jar`. Java doit être installé.                                                             |
| `krokiServer`               | `https://kroki.io`                    | Le serveur [Kroki](https://kroki.io/).                                                                            |
| `d2Path`                    | `d2`                                  | Le programme D2. Pas dans VS Code pour le Web.                                                                    |
| `d2Layout`                  | `dagre`                               | Le moteur de mise en page de D2 : `dagre`, `elk` ou `tala`.                                                       |
| `d2Theme`                   | `0`                                   | Le thème de D2, par son numéro.                                                                                   |
| `d2Sketch`                  | `false`                               | Dessine les diagrammes D2 dans le style dessiné à la main.                                                        |
| `webSequenceDiagramsServer` | `https://www.websequencediagrams.com` | Le serveur WebSequenceDiagrams.                                                                                   |
| `webSequenceDiagramsApiKey` | _empty_                               | La clé API de WebSequenceDiagrams, nécessaire pour les diagrammes larges.                                         |

Voir [Diagrammes](diagrams.md).

## Présentation

| Paramètre       | Défaut      | Description                                                                                    |
| --------------- | ----------- | ---------------------------------------------------------------------------------------------- |
| `revealjsTheme` | `white.css` | Le thème des présentations, par exemple `white.css`, `black.css`, `dracula.css` ou `none.css`. |

Voir [Présentation](presentation.md).

## Images

| Paramètre         | Défaut    | Description                                                                                                                      |
| ----------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `imageFolderPath` | `/assets` | Là où l'aide aux images copie les images. Un `/` initial désigne la racine de l'espace de travail ; sinon le dossier de la note. |
| `imageUploader`   | `imgur`   | Le service vers lequel l'aide aux images téléverse : `imgur`, `sm.ms` ou `qiniu`.                                                |
| `qiniuAccessKey`  | _empty_   | La clé d'accès de Qiniu.                                                                                                         |
| `qiniuSecretKey`  | _empty_   | La clé secrète de Qiniu.                                                                                                         |
| `qiniuBucket`     | _empty_   | Le bucket de Qiniu.                                                                                                              |
| `qiniuDomain`     | `http://` | Le domaine de Qiniu.                                                                                                             |

Voir [Aide aux images](image-helper.md).

## Exportation

| Paramètre                 | Défaut                                       | Description                                                                                                                                                                                                                                                                                                                      |
| ------------------------- | -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `printBackground`         | `false`                                      | Imprime les couleurs et les images d'arrière-plan d'un PDF. Lorsqu'il est désactivé, un PDF est imprimé dans le thème `github-light`. Le front matter `print_background` le décide pour un seul fichier.                                                                                                                         |
| `exportColorScheme`       | `theme`                                      | Pour les exportations HTML et navigateur : `theme` conserve les thèmes choisis. `auto` intègre leurs variantes claire et sombre et suit le schéma de couleurs du système du lecteur. Un PDF imprimé par Chrome ou Prince n'est pas concerné. Le front matter `html: {export_color_scheme: auto}` le décide pour un seul fichier. |
| `chromePath`              | _empty_                                      | Le programme Chrome pour l'[exportation Chrome (Puppeteer)](puppeteer.md). Il est trouvé automatiquement tant que ce paramètre est vide.                                                                                                                                                                                         |
| `puppeteerArgs`           | `[]`                                         | Arguments donnés à Chrome au démarrage.                                                                                                                                                                                                                                                                                          |
| `puppeteerWaitForTimeout` | `0`                                          | Durée, en millisecondes, pendant laquelle Chrome attend avant d'exporter un fichier.                                                                                                                                                                                                                                             |
| `pandocPath`              | `pandoc`                                     | Le programme pandoc.                                                                                                                                                                                                                                                                                                             |
| `pandocMarkdownFlavor`    | `markdown-raw_tex+tex_math_single_backslash` | La saveur Markdown que lit pandoc.                                                                                                                                                                                                                                                                                               |
| `pandocArguments`         | `[]`                                         | Arguments pour pandoc lorsqu'il est utilisé comme parseur. Utilisez les noms d'arguments longs.                                                                                                                                                                                                                                  |
| `latexEngine`             | `pdflatex`                                   | Le moteur LaTeX pour l'exportation PDF pandoc et pour les Code Chunks LaTeX.                                                                                                                                                                                                                                                     |
| `imageMagickPath`         | _empty_                                      | Le programme ImageMagick (`magick` ou `convert`), utilisé pour convertir du SVG en PNG dans les exportations pandoc et Markdown. Le convertisseur intégré est utilisé tant que ce paramètre est vide.                                                                                                                            |

## Scripts et sécurité

| Paramètre               | Défaut                                               | Description                                                                                                                                                                                                                                                                                                                                                                                |
| ----------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `enableScriptExecution` | `false`                                              | Permet à une note d'exécuter des programmes : les [Code Chunks](code-chunk.md), les `pandoc_args` d'une note, les fichiers JavaScript qu'elle importe. Ne l'activez que pour des fichiers de confiance.                                                                                                                                                                                    |
| `enablePreviewScripts`  | `false`                                              | Exécute les balises `<script>` d'un `head.html` et les fichiers `.js` qu'une note importe. Seuls les fichiers à l'intérieur de l'espace de travail ou à côté du `config.js` global sont chargés ; les scripts en ligne et les adresses distantes ne s'exécutent jamais. Il ne peut être défini que dans les paramètres utilisateur, et il est ignoré dans un espace de travail non fiable. |
| `protocolsWhiteList`    | `http://, https://, atom://, file://, mailto:, tel:` | Les protocoles qu'un lien peut avoir.                                                                                                                                                                                                                                                                                                                                                      |
| `jsdelivrCdnHost`       | `cdn.jsdelivr.net`                                   | Le CDN depuis lequel des bibliothèques telles que MathJax sont chargées, par exemple `fastly.jsdelivr.net`.                                                                                                                                                                                                                                                                                |

Les paramètres de ce tableau qui nomment un programme ou décident de ce qui s'exécute ne peuvent pas être définis dans un `config.js` : voir [Configuration](config.md).

## Traduction par IA

| Paramètre                 | Défaut  | Description                                                                       |
| ------------------------- | ------- | --------------------------------------------------------------------------------- |
| `aiTranslationProvider`   | _empty_ | Le fournisseur de la traduction, par exemple `openai`, `anthropic` ou `deepseek`. |
| `aiTranslationModel`      | _empty_ | Un modèle de ce fournisseur, par exemple `gpt-4o-mini`.                           |
| `aiTranslationAutoUpdate` | `false` | Traduit les blocs qui ont changé, 3 secondes après l'arrêt de la frappe.          |

Voir [Traduction par IA](ai-translation.md).

## Outils

| Paramètre              | Défaut  | Description                                                                                                                                                                                                       |
| ---------------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `crossnoteServePort`   | `3000`  | Le port du [serveur crossnote](serve-and-wiki.md). Lorsque le port par défaut est pris, le suivant libre est utilisé.                                                                                             |
| `configPath`           | _empty_ | Le dossier des fichiers de configuration globaux. Par défaut `%USERPROFILE%\.crossnote` sur Windows, `$XDG_CONFIG_HOME/crossnote` ou `~/.local/state/crossnote` ailleurs. Redémarrez VS Code après un changement. |
| `markdownYoBinaryPath` | _empty_ | Le binaire natif du parseur `markdown-yo`, utilisé à la place du module WebAssembly fourni avec l'extension.                                                                                                      |

[➔ Développeur](developer.md)
