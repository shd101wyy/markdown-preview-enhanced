# Servidor crossnote e wiki standalone

Ambos os recursos trabalham sobre os arquivos Markdown das pastas do workspace. Nenhum deles está disponível no VS Code para a Web.

## Servidor crossnote

Execute `Markdown Preview Enhanced: Start Crossnote Server` para navegar e editar as notas do workspace em uma aba do navegador. O VS Code mostra a mensagem `crossnote server is running at http://127.0.0.1:3000` com o botão `Open in browser`.

A página é a mesma visualização da extensão, com a [configuração](config.md) do workspace, em um editor próprio:

- Escolha um arquivo com <kbd>ctrl-p</kbd> (ou <kbd>cmd-p</kbd> no macOS), abra-o em abas, divida a página em painéis e alterne para o modo zen.
- A visualização segue o arquivo: ela é renderizada de novo quando o arquivo muda no disco, qualquer que seja o programa que o mudou.
- Edite a nota no editor dentro da visualização; o arquivo é gravado de imediato. Um clique na caixa de um item de lista de tarefas grava o arquivo também.
- [Code chunks](code-chunk.md) podem ser executados, as [exportações](html.md) do menu de contexto funcionam e há um [graph view](backlinks-and-graph.md) de todo o workspace.

O servidor escuta apenas em `127.0.0.1`, então ele não pode ser alcançado de outro computador, e ele não pede senha. A porta vem da configuração `crossnoteServePort` (`3000` por padrão). Quando a porta padrão está ocupada, a próxima livre é usada; uma porta que você mesmo escolheu tem que estar livre.

Execute `Markdown Preview Enhanced: Stop Crossnote Server` para pará-lo. Ele também para quando o VS Code é fechado.

## Wiki standalone

Execute `Markdown Preview Enhanced: Build standalone Wiki (HTML)`, ou escolha `Export` → `Wiki` no menu de contexto da visualização, para empacotar as notas do workspace em **um único arquivo HTML**. O arquivo abre em qualquer navegador: sem servidor, sem extensão.

- Ele contém todo arquivo Markdown das pastas do workspace (`.md`, `.markdown`, `.mdx`), cada um renderizado antecipadamente. `node_modules`, `.git` e as pastas que começam com um ponto são deixadas de fora, assim como o que o `.gitignore` exclui.
- Ele abre com o mesmo editor do servidor crossnote: abas, painéis divididos, o seletor de arquivos de <kbd>ctrl-p</kbd> (<kbd>cmd-p</kbd>), o modo zen.
- Links entre notas, [wikilinks](markdown-basics.md?id=wikilinks), diagramas, matemática, o TOC lateral, o zoom, o graph view e os backlinks funcionam. Os temas da visualização, dos blocos de código e das apresentações podem ser alternados no menu de contexto.
- Imagens locais são embutidas no arquivo. Imagens da web são baixadas uma vez e embutidas também (até 8 MB cada); uma que não puder ser obtida mantém seu endereço.
- A wiki é somente leitura: notas não podem ser editadas, code chunks não podem ser executados e não há exportação.

Uma nota que não puder ser renderizada é deixada de fora. Para uma coleção grande de notas o arquivo fica grande, pois cada nota e cada imagem estão nele. A matemática que o MathJax desenha é carregada de uma CDN, então o leitor precisa estar online; o KaTeX faz parte do arquivo.

[➔ Configuração](config.md)
