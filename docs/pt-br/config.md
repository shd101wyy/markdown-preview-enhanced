# Configuração

A extensão é configurada por suas [configurações](settings.md) e por quatro arquivos: `config.js`, `style.less`, `parser.js` e `head.html`. Cada arquivo existe em uma versão global e em uma versão de workspace. Um arquivo do workspace é acrescentado ao global, e os dois são acrescentados às configurações.

## Global

Há um script global `config.js` que pode ser usado para configurar a extensão Markdown Preview Enhanced. Você pode executar o comando `Markdown Preview Enhanced: Open Config Script (Global)` para abri-lo.

- No Windows, está localizado em `%USERPROFILE%\.crossnote\config.js`.
- No macOS e no Linux, está localizado em `$XDG_CONFIG_HOME/crossnote/config.js` se a variável `XDG_CONFIG_HOME` estiver definida; caso contrário, em `$HOME/.local/state/crossnote/config.js`.

A configuração `configPath` aponta a extensão para outra pasta.

Abaixo está um exemplo do script `config.js`:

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

O script tem que avaliar para um objeto, por isso é escrito entre parênteses. Ele é executado em um sandbox: não pode ler arquivos nem executar programas, e apenas o objeto que ele retorna é usado.

Você pode adicionar mais configurações a este script. Uma lista de configurações disponíveis pode ser encontrada [aqui](https://github.com/shd101wyy/crossnote#notebook-configuration).

## Workspace

Você também pode configurar a extensão Markdown Preview Enhanced para cada workspace. Você pode executar o comando `Markdown Preview Enhanced: Open Config Script (Workspace)` para abri-lo. O arquivo é `.crossnote/config.js` na pasta do workspace. Os valores dele vêm depois dos do script global.

Os outros arquivos do workspace estão na mesma pasta `.crossnote`. Cada um deles é aberto por um comando `Global` e um `Workspace`:

| Arquivo      | O que faz                                                    | Página                                         |
| ------------ | ------------------------------------------------------------ | ---------------------------------------------- |
| `style.less` | O estilo da visualização.                                    | [Personalizar CSS](customize-css.md)           |
| `parser.js`  | É executado antes e depois que a visualização é renderizada. | [Estender o Parser Markdown](extend-parser.md) |
| `head.html`  | É escrito no `<head>` da visualização.                       | Esta página                                    |

O `head.html` aceita tags `<style>`, `<link>` e `<meta>`. Uma tag `<script>` só é executada quando a configuração `enablePreviewScripts` está ativada e o script é um arquivo dentro do workspace ou ao lado do `config.js` global.

## O que um `config.js` não pode definir

Um `config.js` de um workspace pertence ao repositório, então não se confia a ele o que é executado no seu computador. Estas chaves são lidas apenas das [configurações](settings.md) do VS Code. Um `config.js` que as define — o global também — é ignorado:

```text
enableScriptExecution, chromePath, pandocPath, imageMagickPath, markdownYoBinaryPath,
pandocArguments, latexEngine, d2Path, plantumlJarPath, puppeteerArgs, mathjaxScriptSrc,
jsdelivrCdnHost
```

- De `mathjaxConfig`, apenas as entradas que escolhem como a matemática é desenhada são lidas. De onde o MathJax é carregado vem da configuração `mathjaxScriptSrc`.
- O tema da visualização vem da configuração `previewTheme`.
- A configuração `enableScriptExecution` é a única coisa que permite que uma nota execute um programa: um [code chunk](code-chunk.md), os `pandoc_args` de uma nota, os arquivos JavaScript que ela importa. Ative-a apenas para arquivos em que confia.

[➔ Personalizar CSS](customize-css.md)
