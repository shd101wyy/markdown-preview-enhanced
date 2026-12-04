# Salvar como Markdown

**Markdown Preview Enhanced** suporta compilação para **GitHub Flavored Markdown**, de modo que o arquivo Markdown exportado incluirá todos os gráficos (como imagens png), code chunks (ocultos e incluindo apenas os resultados), composições matemáticas (mostradas como imagem) etc. e pode ser publicado no GitHub.

## Uso

Clique com o botão direito na visualização, depois escolha `Save as Markdown`.

Os [code chunks](code-chunk.md) não são executados de novo pela exportação: execute-os na visualização antes, e a última saída deles é escrita no arquivo.

## Configurações

Você pode configurar o diretório de imagens e o caminho de saída via front-matter:

```yaml
---
markdown:
  image_dir: /assets
  path: output.md
  ignore_from_front_matter: true
  absolute_image_path: false
---

```

**image_dir** `opcional`  
Especifica onde você quer salvar as imagens geradas. Por exemplo, `/assets` significa que todas as imagens serão salvas no diretório `assets` sob a pasta do projeto. Se **image_dir** não for fornecido, a configuração `imageFolderPath` será usada. O padrão é `/assets`.

**path** `opcional`  
Especifica onde você quer gerar seu arquivo Markdown. Se **path** não for especificado, `filename_.md` será usado como destino.

**ignore_from_front_matter** `opcional`  
Se definido como `false`, o campo `markdown` será incluído no front-matter.

**absolute_image_path** `opcional`  
Determina se deve usar caminho de imagem absoluto ou relativo.

As expressões matemáticas viram imagens do serviço da configuração `mathRenderingOnlineService`.

## Diagramas

Os diagramas que um script desenha na visualização são salvos como imagens PNG: `mermaid`, `pele`, `wavedrom`, `puml` e `plantuml`, `viz` e `dot`, `vega`, `vega-lite`. Diagramas `d2`, `tikz`, `bitfield`, `wsd` e Kroki permanecem como blocos de código. Veja [Diagramas](diagrams.md).

## Exportar ao salvar

Adicione o front-matter como abaixo:

```yaml
---
export_on_save:
  markdown: true
---

```

Assim o arquivo Markdown será gerado toda vez que você salvar seu arquivo Markdown de origem.

## Problemas conhecidos

- A exibição de composições matemáticas pode estar incorreta.

[➔ Servidor crossnote e wiki standalone](serve-and-wiki.md)
