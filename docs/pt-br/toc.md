# Índice (TOC)

**Markdown Preview Enhanced** pode criar `TOC` para seu arquivo Markdown.
Você pode pressionar <kbd>cmd-shift-p</kbd> e escolher `Markdown Preview Enhanced: Create TOC` para criar o `TOC`.
Múltiplos TOCs podem ser criados.
Para excluir um cabeçalho do `TOC`, acrescente `{ignore=true}` **após** seu cabeçalho.

![screen shot 2018-03-14 at 12 03 00 pm](https://user-images.githubusercontent.com/1908863/37418218-bb624e62-277f-11e8-88f5-8747a1c2e012.png)

> O TOC será atualizado quando você salvar o arquivo Markdown.
> Você precisa manter a visualização aberta para que o TOC seja atualizado.

O comando insere uma linha como esta no cursor; as opções dela são as da próxima seção:

```markdown
<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->
```

## Configuração

- **orderedList**
  Usar ou não lista ordenada.
- **depthFrom**, **depthTo**
  `[1~6]` inclusivo.
- **ignoreLink**
  Se definido como `true`, as entradas do TOC não serão hiperlinks.
- **tab**
  O recuo de um nível do `TOC`.

## [TOC]

Você também pode criar um `TOC` inserindo `[TOC]` no seu arquivo Markdown.
Por exemplo:

```markdown
[TOC]

# Cabeçalho 1

## Cabeçalho 2 {ignore=true}

O Cabeçalho 2 será ignorado no TOC.
```

No entanto, **desta forma o TOC só será exibido na visualização**, sem alterar o conteúdo do editor.

## Configuração do [TOC] e do TOC Lateral

Você pode configurar o `[TOC]` e o TOC lateral escrevendo front-matter:

```markdown
---
toc:
  depth_from: 1
  depth_to: 6
  ordered: false
---
```

[➔ Importar Arquivos](file-imports.md)
