# Configuration

L'extension est configurée par ses [paramètres](settings.md) et par quatre fichiers : `config.js`, `style.less`, `parser.js` et `head.html`. Chaque fichier existe en version globale et en version d'espace de travail. Un fichier de l'espace de travail s'ajoute au fichier global, et les deux s'ajoutent aux paramètres.

## Globale

Il existe un script global `config.js` qui peut être utilisé pour configurer l'extension Markdown Preview Enhanced. Vous pouvez exécuter la commande `Markdown Preview Enhanced: Open Config Script (Global)` pour l'ouvrir.

- Pour Windows, il se trouve à `%USERPROFILE%\.crossnote\config.js`.
- Pour macOS et Linux, il se trouve à `$XDG_CONFIG_HOME/crossnote/config.js` si la variable `XDG_CONFIG_HOME` est définie, sinon à `$HOME/.local/state/crossnote/config.js`.

Le paramètre `configPath` fait pointer l'extension vers un autre dossier.

Voici un exemple du script `config.js` :

```javascript
({
  katexConfig: {
    macros: {},
  },

  mathjaxConfig: {
    tex: {},
    options: {},
    loader: {},
  },

  mermaidConfig: {
    startOnLoad: false,
  },
});
```

Le script doit s'évaluer en un objet, c'est pourquoi il est écrit entre parenthèses. Il s'exécute dans un bac à sable (sandbox) : il ne peut ni lire des fichiers ni exécuter des programmes, et seul l'objet qu'il retourne est utilisé.

Vous pouvez ajouter d'autres configurations à ce script. Une liste des configurations disponibles peut être trouvée [ici](https://github.com/shd101wyy/crossnote#notebook-configuration).

## Espace de travail

Vous pouvez également configurer l'extension Markdown Preview Enhanced pour chaque espace de travail. Vous pouvez exécuter la commande `Markdown Preview Enhanced: Open Config Script (Workspace)` pour l'ouvrir. Le fichier est `.crossnote/config.js` dans le dossier de l'espace de travail. Ses valeurs passent après celles du script global.

Les autres fichiers de l'espace de travail se trouvent dans le même dossier `.crossnote`. Chacun d'eux est ouvert par une commande `Global` et une commande `Workspace` :

| Fichier      | Ce qu'il fait                                  | Page                                            |
| ------------ | ---------------------------------------------- | ----------------------------------------------- |
| `style.less` | Le style de l'aperçu.                          | [Personnaliser le CSS](customize-css.md)        |
| `parser.js`  | S'exécute avant et après le rendu de l'aperçu. | [Étendre le parseur Markdown](extend-parser.md) |
| `head.html`  | Est écrit dans le `<head>` de l'aperçu.        | Cette page                                      |

`head.html` accepte des balises `<style>`, `<link>` et `<meta>`. Une balise `<script>` ne s'exécute que lorsque le paramètre `enablePreviewScripts` est activé et que le script est un fichier à l'intérieur de l'espace de travail ou à côté du `config.js` global.

## Ce qu'un `config.js` ne peut pas définir

Un `config.js` d'espace de travail appartient au dépôt, donc on ne lui fait pas confiance pour ce qui s'exécute sur votre ordinateur. Ces clés ne sont lues que depuis les [paramètres](settings.md) de VS Code. Un `config.js` qui les définit — le global aussi — est ignoré :

```text
enableScriptExecution, chromePath, pandocPath, imageMagickPath, markdownYoBinaryPath,
pandocArguments, latexEngine, d2Path, plantumlJarPath, puppeteerArgs, mathjaxScriptSrc,
jsdelivrCdnHost
```

- De `mathjaxConfig`, seules les entrées qui choisissent comment les mathématiques sont dessinées sont lues. L'endroit d'où MathJax est chargé vient du paramètre `mathjaxScriptSrc`.
- Le thème de l'aperçu vient du paramètre `previewTheme`.
- Le paramètre `enableScriptExecution` est la seule chose qui permet à une note d'exécuter un programme : un [Code Chunk](code-chunk.md), les `pandoc_args` d'une note, les fichiers JavaScript qu'elle importe. Ne l'activez que pour des fichiers de confiance.

[➔ Personnaliser le CSS](customize-css.md)
