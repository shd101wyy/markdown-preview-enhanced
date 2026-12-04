# Configurações

Todas as configurações da extensão são configurações do VS Code. Execute `Preferences: Open Settings` e pesquise `@ext:shd101wyy.markdown-preview-enhanced`, ou edite o `settings.json`, onde cada configuração começa com `markdown-preview-enhanced.`. As tabelas abaixo omitem esse prefixo.

O tema da visualização, o tema dos blocos de código e o tema da apresentação também podem ser alterados no [menu de contexto da visualização](usages.md?id=na-visualização).

## Visualização

| Configuração                                    | Padrão                                                                | Descrição                                                                                                                                                                                                                   |
| ----------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `previewMode`                                   | `Single Preview`                                                      | `Single Preview`: uma visualização para todos os editores. `Multiple Previews`: uma visualização para cada arquivo. `Previews Only`: abre arquivos Markdown como visualizações. Reinicie o VS Code depois de uma alteração. |
| `showPreviewTabTitlePrefix`                     | `true`                                                                | Mostra o prefixo `Preview` no título de uma aba de visualização.                                                                                                                                                            |
| `automaticallyShowPreviewOfMarkdownBeingEdited` | `false`                                                               | Abre uma visualização ao lado de um arquivo Markdown que não tem uma, e mostra a visualização de um arquivo que tem uma, quando o arquivo se torna ativo.                                                                   |
| `automaticallyShowPreviewInSidePanel`           | `false`                                                               | Mostra a visualização de todo arquivo Markdown que você abrir no Side Panel.                                                                                                                                                |
| `disableAutoPreviewForUriSchemes`               | `["vscode-notebook-cell"]`                                            | Documentos com um destes esquemas de URI não acionam uma visualização automática.                                                                                                                                           |
| `disableAutoPreviewForFilePatterns`             | `[]`                                                                  | Nomes de arquivo (com `*` como curinga) que não acionam uma visualização automática.                                                                                                                                        |
| `scrollSync`                                    | `true`                                                                | Rola a visualização junto com o editor, e o editor junto com a visualização.                                                                                                                                                |
| `clickPreviewToRevealSource`                    | `false`                                                               | Um clique na visualização rola o editor para aquele texto e move o cursor para lá; selecionar texto na visualização o seleciona no editor. Reabra a visualização depois de uma alteração.                                   |
| `highlightEditorSelectionInPreview`             | `true`                                                                | Destaca na visualização o texto que está selecionado no editor.                                                                                                                                                             |
| `liveUpdate`                                    | `true`                                                                | Renderiza a visualização enquanto você digita. Enquanto estiver desativada, a visualização é renderizada quando o arquivo é salvo.                                                                                          |
| `liveUpdateDebounceMs`                          | `300`                                                                 | Quanto tempo, em milissegundos, esperar depois de uma alteração antes que a visualização seja renderizada. `0` renderiza de imediato.                                                                                       |
| `previewTheme`                                  | `github-light.css`                                                    | O tema da visualização, por exemplo `github-light.css`, `one-dark.css` ou `gothic.css`.                                                                                                                                     |
| `previewColorScheme`                            | `selectedPreviewTheme`                                                | `selectedPreviewTheme`: sempre o `previewTheme`. `systemColorScheme`: alterna entre o tema claro e o tema escuro da visualização conforme o sistema. `editorColorScheme`: o mesmo com o tema de cores do VS Code.           |
| `codeBlockTheme`                                | `auto.css`                                                            | O tema dos blocos de código. `auto.css` escolhe o que combina com o tema da visualização.                                                                                                                                   |
| `enablePreviewZenMode`                          | `true`                                                                | Oculta o que não é o conteúdo da visualização: os botões de um bloco, o editor dentro da visualização, o tempo de leitura.                                                                                                  |
| `enablePreviewContextMenu`                      | `true`                                                                | Mostra o menu de contexto da própria extensão na visualização. Enquanto estiver desativado, o menu do navegador é mostrado.                                                                                                 |
| `enablePreviewContextMenuAnimation`             | `true`                                                                | Faz o menu de contexto surgir e desaparecer com um efeito de esmaecimento. Enquanto estiver desativada, o menu abre e fecha de imediato.                                                                                    |
| `useVSCodeThemeForContextMenu`                  | `false`                                                               | Desenha o menu de contexto nas cores e na fonte do tema do VS Code.                                                                                                                                                         |
| `enableImageLightbox`                           | `true`                                                                | Um clique em uma imagem a mostra sobre a visualização inteira.                                                                                                                                                              |
| `mouseWheelZoom`                                | `true`                                                                | Dá zoom na visualização com a roda do mouse enquanto `Ctrl` (ou `Cmd` no macOS) está pressionado.                                                                                                                           |
| `alwaysShowBacklinksInPreview`                  | `false`                                                               | Mostra os [backlinks](backlinks-and-graph.md) sob cada visualização.                                                                                                                                                        |
| `markdownFileExtensions`                        | `.md`, `.markdown`, `.mdown`, `.mkdn`, `.mkd`, `.rmd`, `.qmd`, `.mdx` | As extensões de arquivo que contam como Markdown.                                                                                                                                                                           |
| `maxNoteFileSize`                               | `5242880`                                                             | O maior arquivo, em bytes, que é indexado para wikilinks, backlinks e tags. `0` é sem limite.                                                                                                                               |
| `hideDefaultVSCodeMarkdownPreviewButtons`       | `true`                                                                | Oculta os botões da visualização de Markdown que vem com o VS Code. Reinicie o VS Code depois de uma alteração.                                                                                                             |

## Markdown

| Configuração                 | Padrão                                                 | Descrição                                                                                                                                                                                                           |
| ---------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `markdownParser`             | `markdown-it`                                          | `markdown-it`: o parser embutido. `pandoc`: renderiza com o [pandoc](pandoc.md?id=analisador-pandoc), que precisa estar instalado; não no VS Code para a Web. `markdown-yo`: um renderizador experimental e rápido. |
| `breakOnSingleNewLine`       | `true`                                                 | Termina uma linha com uma única nova linha, como no GitHub. Sem isso, uma única nova linha não quebra a linha.                                                                                                      |
| `enableLinkify`              | `true`                                                 | Transforma um endereço escrito no texto em um link.                                                                                                                                                                 |
| `enableTypographer`          | `false`                                                | Transforma `"` e `--` em aspas e travessões tipográficos.                                                                                                                                                           |
| `enableEmojiSyntax`          | `true`                                                 | `:smile:` e os ícones Font Awesome como `:fa-car:`. Não com o parser `pandoc`.                                                                                                                                      |
| `enableExtendedTableSyntax`  | `false`                                                | Mescla células de tabela. Veja [Sintaxe estendida](markdown-basics.md?id=sintaxe-estendida).                                                                                                                        |
| `enableCriticMarkupSyntax`   | `false`                                                | [CriticMarkup](https://criticmarkup.com/users-guide.php). Não com o parser `pandoc`.                                                                                                                                |
| `frontMatterRenderingOption` | `none`                                                 | Mostra o front matter na visualização: `none`, `table`, `vertical table` ou `code block`.                                                                                                                           |
| `enableHTML5Embed`           | `false`                                                | Transforma um link para um arquivo de áudio ou vídeo em um player.                                                                                                                                                  |
| `HTML5EmbedUseImageSyntax`   | `true`                                                 | O player também é escrito para `![](...)`.                                                                                                                                                                          |
| `HTML5EmbedUseLinkSyntax`    | `false`                                                | O player também é escrito para um link simples `[...](...)`.                                                                                                                                                        |
| `HTML5EmbedIsAllowedHttp`    | `false`                                                | Também incorpora um arquivo que vem de um endereço `http://`.                                                                                                                                                       |
| `HTML5EmbedAudioAttributes`  | `controls preload="metadata" width="320"`              | Os atributos da tag `<audio>`.                                                                                                                                                                                      |
| `HTML5EmbedVideoAttributes`  | `controls preload="metadata" width="320" height="240"` | Os atributos da tag `<video>`.                                                                                                                                                                                      |

## Wikilinks e tags

| Configuração                       | Padrão     | Descrição                                                                                                                                                                        |
| ---------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableWikiLinkSyntax`             | `true`     | Links `[[Note]]`. Enquanto estiver desativado, `[[...]]` permanece como escrito; os embeds `![[Note]]` continuam funcionando. Veja [Wikilinks](markdown-basics.md?id=wikilinks). |
| `useGitHubStylePipedLink`          | `false`    | `[[Note|Text]]` por padrão. Ativado: a ordem do GitHub, `[[Text|Note]]`.                                                                                                         |
| `wikiLinkResolution`               | `relative` | `relative`: procura a nota ao lado da atual. `shortest`: a encontra em qualquer lugar do workspace, pelo caminho mais curto. `absolute`: a partir da raiz do workspace.          |
| `wikiLinkTargetFileExtension`      | `.md`      | A extensão que um wikilink recebe quando não nomeia nenhuma.                                                                                                                     |
| `wikiLinkTargetFileNameChangeCase` | `none`     | Altera a capitalização do nome do arquivo que um wikilink nomeia, por exemplo para `kebabCase`.                                                                                  |
| `enableTagSyntax`                  | `true`     | `#tag` no texto. Veja [Tags](markdown-basics.md?id=tags).                                                                                                                        |

## Matemática

| Configuração                 | Padrão                                                    | Descrição                                                                                       |
| ---------------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `mathRenderingOption`        | `KaTeX`                                                   | `KaTeX`, `MathJax` ou `None` para desativar a matemática. Veja [Matemática](math.md).           |
| `mathInlineDelimiters`       | `$...$` e `\(...\)`                                       | Os delimitadores de uma expressão dentro de uma linha de texto.                                 |
| `mathBlockDelimiters`        | `$$...$$` e `\[...\]`                                     | Os delimitadores de uma expressão em linhas próprias.                                           |
| `mathjaxScriptSrc`           | `https://cdn.jsdelivr.net/npm/mathjax@4/tex-mml-chtml.js` | De onde o MathJax é carregado. Deixe vazio para este padrão.                                    |
| `mathRenderingOnlineService` | `https://latex.codecogs.com/gif.latex`                    | O serviço que transforma uma expressão em uma imagem para a [exportação Markdown](markdown.md). |

`mathjaxV3ScriptSrc` é o nome antigo de `mathjaxScriptSrc`.

## Diagramas

| Configuração                | Padrão                                | Descrição                                                                                                      |
| --------------------------- | ------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `mermaidTheme`              | `default`                             | O tema dos diagramas Mermaid: `default`, `dark`, `forest`, `neutral` ou `null`.                                |
| `plantumlServer`            | _empty_                               | Renderiza PlantUML em um servidor, por exemplo `https://kroki.io/plantuml/svg/`, em vez de com `plantuml.jar`. |
| `plantumlJarPath`           | _empty_                               | O caminho de `plantuml.jar`. O Java precisa estar instalado.                                                   |
| `krokiServer`               | `https://kroki.io`                    | O servidor [Kroki](https://kroki.io/).                                                                         |
| `d2Path`                    | `d2`                                  | O programa D2. Não no VS Code para a Web.                                                                      |
| `d2Layout`                  | `dagre`                               | O mecanismo de layout do D2: `dagre`, `elk` ou `tala`.                                                         |
| `d2Theme`                   | `0`                                   | O tema do D2, pelo seu número.                                                                                 |
| `d2Sketch`                  | `false`                               | Desenha diagramas D2 no estilo desenhado à mão.                                                                |
| `webSequenceDiagramsServer` | `https://www.websequencediagrams.com` | O servidor WebSequenceDiagrams.                                                                                |
| `webSequenceDiagramsApiKey` | _empty_                               | A chave de API do WebSequenceDiagrams, necessária para diagramas largos.                                       |

Veja [Diagramas](diagrams.md).

## Apresentação

| Configuração    | Padrão      | Descrição                                                                                    |
| --------------- | ----------- | -------------------------------------------------------------------------------------------- |
| `revealjsTheme` | `white.css` | O tema das apresentações, por exemplo `white.css`, `black.css`, `dracula.css` ou `none.css`. |

Veja [Apresentação](presentation.md).

## Imagens

| Configuração      | Padrão    | Descrição                                                                                             |
| ----------------- | --------- | ----------------------------------------------------------------------------------------------------- |
| `imageFolderPath` | `/assets` | Para onde o Image Helper copia imagens. Um `/` inicial é a raiz do workspace; senão, a pasta da nota. |
| `imageUploader`   | `imgur`   | O serviço para o qual o Image Helper faz upload: `imgur`, `sm.ms` ou `qiniu`.                         |
| `qiniuAccessKey`  | _empty_   | A chave de acesso do Qiniu.                                                                           |
| `qiniuSecretKey`  | _empty_   | A chave secreta do Qiniu.                                                                             |
| `qiniuBucket`     | _empty_   | O bucket do Qiniu.                                                                                    |
| `qiniuDomain`     | `http://` | O domínio do Qiniu.                                                                                   |

Veja [Image Helper](image-helper.md).

## Exportação

| Configuração              | Padrão                                       | Descrição                                                                                                                                                                                                                                                                                                               |
| ------------------------- | -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `printBackground`         | `false`                                      | Imprime as cores e imagens de fundo de um PDF. Enquanto estiver desativada, um PDF é impresso no tema `github-light`. O front matter `print_background` decide isso para um arquivo.                                                                                                                                    |
| `exportColorScheme`       | `theme`                                      | Para exportações HTML e de navegador: `theme` mantém os temas escolhidos. `auto` incorpora a variante clara e a escura deles e segue o esquema de cores do sistema do leitor. Um PDF impresso pelo Chrome ou pelo Prince não é afetado. O front matter `html: {export_color_scheme: auto}` decide isso para um arquivo. |
| `chromePath`              | _empty_                                      | O programa Chrome para a [exportação Chrome (Puppeteer)](puppeteer.md). Ele é encontrado automaticamente enquanto este campo está vazio.                                                                                                                                                                                |
| `puppeteerArgs`           | `[]`                                         | Argumentos dados ao Chrome quando ele inicia.                                                                                                                                                                                                                                                                           |
| `puppeteerWaitForTimeout` | `0`                                          | Quanto tempo, em milissegundos, o Chrome espera antes de exportar um arquivo.                                                                                                                                                                                                                                           |
| `pandocPath`              | `pandoc`                                     | O programa pandoc.                                                                                                                                                                                                                                                                                                      |
| `pandocMarkdownFlavor`    | `markdown-raw_tex+tex_math_single_backslash` | O sabor de Markdown que o pandoc lê.                                                                                                                                                                                                                                                                                    |
| `pandocArguments`         | `[]`                                         | Argumentos para o pandoc enquanto ele é usado como parser. Use nomes longos de argumentos.                                                                                                                                                                                                                              |
| `latexEngine`             | `pdflatex`                                   | O mecanismo LaTeX para a exportação PDF do pandoc e para code chunks LaTeX.                                                                                                                                                                                                                                             |
| `imageMagickPath`         | _empty_                                      | O programa ImageMagick (`magick` ou `convert`), usado para transformar SVG em PNG na exportação pandoc e Markdown. O conversor embutido é usado enquanto este campo está vazio.                                                                                                                                         |

## Scripts e segurança

| Configuração            | Padrão                                               | Descrição                                                                                                                                                                                                                                                                                                                           |
| ----------------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableScriptExecution` | `false`                                              | Permite que uma nota execute programas: [code chunks](code-chunk.md), os `pandoc_args` de uma nota, os arquivos JavaScript que ela importa. Ative apenas para arquivos em que confia.                                                                                                                                               |
| `enablePreviewScripts`  | `false`                                              | Executa as tags `<script>` de um `head.html` e os arquivos `.js` que uma nota importa. Apenas arquivos dentro do workspace ou ao lado do `config.js` global são carregados; scripts inline e endereços remotos nunca são executados. Só pode ser definida nas configurações do usuário, e é ignorada em um workspace não confiável. |
| `protocolsWhiteList`    | `http://, https://, atom://, file://, mailto:, tel:` | Os protocolos que um link pode ter.                                                                                                                                                                                                                                                                                                 |
| `jsdelivrCdnHost`       | `cdn.jsdelivr.net`                                   | A CDN de onde bibliotecas como o MathJax são carregadas, por exemplo `fastly.jsdelivr.net`.                                                                                                                                                                                                                                         |

As configurações desta tabela que nomeiam um programa ou decidem o que é executado não podem ser definidas em um `config.js`: veja [Configuração](config.md).

## Tradução por IA

| Configuração              | Padrão  | Descrição                                                                 |
| ------------------------- | ------- | ------------------------------------------------------------------------- |
| `aiTranslationProvider`   | _empty_ | O provedor da tradução, por exemplo `openai`, `anthropic` ou `deepseek`.  |
| `aiTranslationModel`      | _empty_ | Um modelo desse provedor, por exemplo `gpt-4o-mini`.                      |
| `aiTranslationAutoUpdate` | `false` | Traduz os blocos que mudaram, 3 segundos depois que você para de digitar. |

Veja [Tradução por IA](ai-translation.md).

## Ferramentas

| Configuração           | Padrão  | Descrição                                                                                                                                                                                                          |
| ---------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `crossnoteServePort`   | `3000`  | A porta do [servidor crossnote](serve-and-wiki.md). Quando a porta padrão está ocupada, a próxima livre é usada.                                                                                                   |
| `configPath`           | _empty_ | A pasta dos arquivos de configuração globais. Por padrão `%USERPROFILE%\.crossnote` no Windows, `$XDG_CONFIG_HOME/crossnote` ou `~/.local/state/crossnote` nos demais. Reinicie o VS Code depois de uma alteração. |
| `markdownYoBinaryPath` | _empty_ | O binário nativo do parser `markdown-yo`, usado em vez do módulo WebAssembly que vem com a extensão.                                                                                                               |

[➔ Para Desenvolvedores](developer.md)
