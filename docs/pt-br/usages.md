# Uso

Abra a **Paleta de Comandos** (<kbd>ctrl-shift-p</kbd>, ou <kbd>cmd-shift-p</kbd> no macOS) e digite `Markdown Preview Enhanced` para listar os comandos da extensão. Em um VS Code que executa em outro idioma, os comandos têm nomes traduzidos e começam com `MPE:`.

> Esta página é sobre a extensão do VS Code. O pacote Atom [não é mais mantido](installation.md).

> A tecla <kbd>cmd</kbd> no _Windows_ e no _Linux_ é <kbd>ctrl</kbd>.

## Comandos

### Abrir uma visualização

- **Markdown Preview Enhanced: Open Preview**  
  <kbd>ctrl-shift-v</kbd>  
  Abre a visualização no grupo de editores atual e a coloca em foco.

- **Markdown Preview Enhanced: Open Preview to the Side**  
  <kbd>ctrl-k v</kbd>  
  Abre a visualização ao lado do editor e mantém o editor em foco.

- **Markdown Preview Enhanced: Open Locked Preview to the Side**  
  <kbd>ctrl-k shift-l</kbd>  
  O mesmo, e trava a visualização neste arquivo.

- **Markdown Preview Enhanced: Toggle Preview Lock**  
  <kbd>ctrl-k ctrl-shift-l</kbd>  
  Trava ou destrava a visualização. Uma visualização travada não o segue para outro arquivo; o título da sua aba contém `[Locked]`.

- **Markdown Preview Enhanced: Open Preview in Side Panel**  
  Mostra a visualização na Secondary Side Bar, onde ela permanece enquanto você alterna entre arquivos. A barra de título do painel tem botões para travá-la, atualizá-la, abrir o arquivo de origem e mover a visualização para uma aba de editor. A configuração `automaticallyShowPreviewInSidePanel` mostra a visualização de todo arquivo Markdown que você abrir lá.

Qual visualização você obtém ao abrir um arquivo é decidido pela configuração `previewMode`:

- **Single Preview** (o padrão): uma aba de visualização é compartilhada por todos os editores. Ela mostra o arquivo do editor ativo, então abrir outro arquivo muda o que ela mostra — a menos que esteja travada.
- **Multiple Previews**: cada arquivo tem uma aba de visualização própria.
- **Previews Only**: um arquivo Markdown abre como uma visualização em vez de um editor de texto. Edite o arquivo na própria visualização: passe o mouse sobre o bloco que quer alterar e escolha o botão de edição, ou clique com o botão direito na visualização e escolha `Edit Markdown` → `Open In-preview Editor`.

Reinicie o VS Code depois de alterar a configuração.

### Trabalhar com notas

- **Markdown Preview Enhanced: Open Graph View**  
  Mostra as notas do workspace como um grafo. Veja [Backlinks e Graph View](backlinks-and-graph.md).

- **Markdown Preview Enhanced: Copy Block Reference**  
  Adiciona um `^block-id` ao parágrafo no cursor, se ele não tiver um, e copia um link para ele. Veja [Referências de bloco](markdown-basics.md?id=referências-de-bloco-block-id). O comando é listado apenas enquanto `enableWikiLinkSyntax` está ativado.

- **Markdown Preview Enhanced: Copy Current Source Path**  
  **Markdown Preview Enhanced: Copy Current Source Relative Path**  
  Copiam o caminho do arquivo mostrado na visualização.

- **Markdown Preview Enhanced: Open Current Source in Editor**  
  **Markdown Preview Enhanced: Open Current Source in Editor and Close Preview**  
  Abrem o arquivo mostrado na visualização em um editor de texto.

- **Markdown Preview Enhanced: Sync Preview**  
  <kbd>ctrl-shift-s</kbd>  
  Rola a visualização para a linha do cursor no editor.

### Inserir no editor

- **Markdown Preview Enhanced: Create TOC**  
  Insere um TOC que é atualizado quando o arquivo é salvo. [documentação aqui](toc.md).

- **Markdown Preview Enhanced: Insert New Slide**  
  Insere `<!-- slide -->` e começa o [modo de apresentação](presentation.md).

- **Markdown Preview Enhanced: Insert Table**  
  Insere uma tabela Markdown.

- **Markdown Preview Enhanced: Insert Page Break**  
  Insere `<!-- pagebreak -->`.

### Personalizar

Cada um destes comandos abre um arquivo; cada um existe em uma versão global e em uma versão de workspace. Veja [Configuração](config.md).

- **Markdown Preview Enhanced: Customize CSS (Global)**, **(Workspace)**  
  O estilo da visualização. Aqui está um [tutorial](customize-css.md) rápido.

- **Markdown Preview Enhanced: Open Config Script (Global)**, **(Workspace)**  
  O script `config.js`.

- **Markdown Preview Enhanced: Extend Parser (Global)**, **(Workspace)**  
  O script `parser.js`. [documentação aqui](extend-parser.md).

- **Markdown Preview Enhanced: Customize Preview Html Head (Global)**, **(Workspace)**  
  O arquivo `head.html`.

### Imagens

- **Markdown Preview Enhanced: Image Helper**  
  Insere o link de uma imagem, copia um arquivo de imagem para o workspace ou faz upload de uma. [documentação aqui](image-helper.md).
  ![screen shot 2017-06-06 at 3 42 31 pm](https://user-images.githubusercontent.com/1908863/26850896-c43be8e2-4ace-11e7-802d-6a7b51bf3130.png)

- **Markdown Preview Enhanced: Show Uploaded Images**  
  Abre o arquivo `image_history.md` da [pasta de configuração global](config.md).

### Executar código

- **Markdown Preview Enhanced: Run Code Chunk**  
  <kbd>shift-enter</kbd>  
  Executa o [Code Chunk](code-chunk.md) em que o cursor está.

- **Markdown Preview Enhanced: Run All Code Chunks**  
  <kbd>ctrl-shift-enter</kbd>  
  Executa todos os [Code Chunks](code-chunk.md).

Os code chunks só são executados quando a configuração `enableScriptExecution` está ativada.

### Alternar uma configuração

- **Markdown Preview Enhanced: Toggle Scroll Sync**  
  Ativa ou desativa a sincronização automática de rolagem.

- **Markdown Preview Enhanced: Toggle Live Update**  
  Ativa ou desativa a atualização ao vivo. Enquanto estiver desativada, a visualização só é renderizada quando o arquivo é salvo.

- **Markdown Preview Enhanced: Toggle Break On Single New Line**  
  Ativa ou desativa a quebra de linha em uma única nova linha.

### Traduzir

- **Markdown Preview Enhanced: Set AI Translation API Key**
- **Markdown Preview Enhanced: Translate Current Preview**
- **Markdown Preview Enhanced: Show Original Translation**  
  Traduz a visualização para o chinês com um provedor de IA à sua escolha. [documentação aqui](ai-translation.md).

### Servir e exportar uma wiki

- **Markdown Preview Enhanced: Start Crossnote Server**, **Stop Crossnote Server**  
  Navegue pelas notas do workspace em um navegador.

- **Markdown Preview Enhanced: Build standalone Wiki (HTML)**  
  Empacota as notas do workspace em um único arquivo HTML. [documentação aqui](serve-and-wiki.md).

## Na visualização

**Clique com o botão direito** na visualização para abrir o menu de contexto:

![context menu](https://user-images.githubusercontent.com/1908863/28199502-b9ba39c6-682b-11e7-8bb9-89661100389e.png)

- `Copy` (quando há texto selecionado), `Open Graph View`, `Open in Browser`, `Translate` / `Show Original`.
- `Export`: `HTML`, `Chrome (Puppeteer)`, `PDF (Prince)`, `eBook`, `Pandoc`, `Save as Markdown` e `Wiki`. Veja [Exportação de documentos](html.md).
- `Edit Markdown`: abre o arquivo no editor, ou no editor dentro da visualização.
- `Zen Mode`: oculta os botões dos blocos, o editor dentro da visualização e o tempo de leitura.
- `Image Helper`, `Sync Source`, `Zoom`.
- `Preview Theme`, `Code Block Theme`, `Reveal.js Theme`: alteram a configuração de mesmo nome, nas configurações do usuário.

Ao redor da visualização:

- Os botões no canto superior direito, exibidos enquanto o mouse está sobre a visualização, rolam de volta ao topo, atualizam a visualização (seus caches são limpos e o arquivo é renderizado novamente) e alternam o TOC lateral.
- A barra na parte inferior mostra o tempo de leitura e tem botões para o graph view, os [backlinks](backlinks-and-graph.md), o zoom e o menu.
- <kbd>esc</kbd> alterna o TOC lateral da visualização. Em uma apresentação, alterna a visão geral.
- <kbd>ctrl-shift-s</kbd> com a visualização em foco rola o editor para o texto que você está lendo — o item `Sync Source` do menu.
- Segure <kbd>ctrl</kbd> (ou <kbd>cmd</kbd>) e gire a roda do mouse para dar zoom na visualização. O zoom vai de 20% a 500%; o menu e a barra inferior também têm botões para isso. A configuração `mouseWheelZoom` desativa a roda.
- Clique em uma imagem para mostrá-la sobre a janela inteira. <kbd>esc</kbd> ou um clique no fundo a fecha.
- Passe o mouse sobre um bloco para copiar seu Markdown, editá-lo na visualização ou copiá-lo para a área de transferência como imagem.

A sincronização de rolagem vem ativada por padrão: a visualização segue o cursor no editor, e rolar a visualização rola o editor. As configurações `scrollSync`, `clickPreviewToRevealSource` e `highlightEditorSelectionInPreview` decidem o que é sincronizado.

## Atalhos de Teclado

| Atalho                                | Funcionalidade                                                             |
| ------------------------------------- | -------------------------------------------------------------------------- |
| <kbd>ctrl-shift-v</kbd>               | Abrir visualização                                                         |
| <kbd>ctrl-k v</kbd>                   | Abrir visualização ao lado                                                 |
| <kbd>ctrl-k shift-l</kbd>             | Abrir visualização travada ao lado                                         |
| <kbd>ctrl-k ctrl-shift-l</kbd>        | Alternar trava da visualização                                             |
| <kbd>ctrl-shift-s</kbd>               | Sincronizar visualização (no editor) / sincronizar fonte (na visualização) |
| <kbd>shift-enter</kbd>                | Executar code chunk                                                        |
| <kbd>ctrl-shift-enter</kbd>           | Executar todos os code chunks                                              |
| <kbd>esc</kbd> (na visualização)      | Alternar TOC lateral                                                       |
| <kbd>ctrl</kbd>/<kbd>cmd</kbd> + roda | Dar zoom na visualização                                                   |

## Configurações do Pacote

### VS Code

Execute `Preferences: Open Settings` e pesquise `@ext:shd101wyy.markdown-preview-enhanced` para ver todas as configurações da extensão. No `settings.json`, as configurações começam com `markdown-preview-enhanced.`.

![package settings](https://user-images.githubusercontent.com/1908863/28199551-2719acb8-682c-11e7-8163-e064ad8fe41c.png)

Todas as configurações estão descritas em [Configurações](settings.md).

### Atom

Para abrir as configurações do pacote, pressione <kbd>cmd-shift-p</kbd> e escolha `Settings View: Open`, depois clique em `Packages`.

Pesquise `markdown-preview-enhanced` em `Installed Packages`:  
![screen shot 2017-06-06 at 3 57 22 pm](https://user-images.githubusercontent.com/1908863/26851561-d6b1ca30-4ad0-11e7-96fd-6e436b5de45b.png)

Clique no botão `Settings`:

![screen shot 2017-07-14 at 12 35 13 am](https://user-images.githubusercontent.com/1908863/28199574-50595dbc-682c-11e7-9d94-264e46387da8.png)

[➔ Fundamentos do Markdown](markdown-basics.md)
