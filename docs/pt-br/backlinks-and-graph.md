# Backlinks e Graph View

Ambos os recursos trabalham sobre os links entre as notas de um workspace: [wikilinks](markdown-basics.md?id=wikilinks) como `[[Note]]`, links para outro arquivo Markdown e embeds. Uma nota que faz um link para a nota que você está lendo é um _backlink_ dela.

## Backlinks

Os backlinks de uma nota são mostrados no final da sua visualização:

- Clique no botão de corrente `Toggle backlinks` na barra na parte inferior da visualização.
- Ou defina `alwaysShowBacklinksInPreview` para mostrá-los em toda visualização. O botão de fixar no topo dos backlinks ativa ou desativa essa configuração.
- O botão de atualização dos backlinks os calcula de novo.

Para cada nota que faz um link para a atual, o título dessa nota é mostrado como um link, com o texto de cada lugar que faz o link e um botão que abre a nota naquela linha. As notas são ordenadas pela hora da última alteração, as mais recentes primeiro. Os backlinks não são mostrados em uma [apresentação](presentation.md).

## Graph View

Execute `Markdown Preview Enhanced: Open Graph View`, ou escolha `Open Graph View` no menu de contexto da visualização ou do editor, ou clique no botão na barra na parte inferior da visualização. O grafo abre em um painel ao lado do editor.

Cada nota do workspace é um nó, e cada link entre duas notas é uma linha. Quanto mais links uma nota tem, maior o seu nó. O nó do arquivo ativo é marcado, e o grafo é construído de novo quando um arquivo Markdown é salvo.

- **Pesquisar notas**: encontre uma nota pelo seu nome.
- **Global**: todo o workspace. **Local**: apenas as notas conectadas ao arquivo atual. O controle deslizante define a quantos links de distância uma nota pode estar, de 1 a 5.
- A direção dos links: todos eles, apenas os links do arquivo atual, os links do arquivo atual para os outros, ou os links dos outros arquivos para o atual.
- **Colorir nós por pasta**.
- Arraste a área do grafo para movê-la e gire a roda do mouse para ampliar e reduzir o zoom. Passe o mouse sobre um nó para destacar seus links; clique em um nó para abrir a nota — uma nota que ainda não existe é criada.

[➔ Matemática](math.md)
