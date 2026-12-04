# Exportar com Chrome (Puppeteer)

## Instalação

Você precisa ter o [navegador Chrome](https://www.google.com/chrome/) instalado.

> Há uma configuração de extensão chamada `chromePath` que permite especificar o caminho para o executável do Chrome. Por padrão, você não precisa modificá-la. A extensão MPE buscará o caminho automaticamente.

A exportação não está disponível no VS Code para a Web.

## Uso

Clique com o botão direito na visualização, depois escolha `Chrome (Puppeteer)`. Então escolha `PDF`, `PNG` ou `JPEG`. O arquivo `<name>.pdf`, `<name>.png` ou `<name>.jpeg` é escrito ao lado do arquivo Markdown.

Uma apresentação é impressa com uma página por slide. Veja [Apresentação](presentation.md).

## Configurar puppeteer

Você pode escrever a configuração de exportação de [PDF](https://pptr.dev/api/puppeteer.pdfoptions) e [Screenshot](https://pptr.dev/api/puppeteer.screenshotoptions) no front-matter. Por exemplo:

```yaml
---
puppeteer:
  landscape: true
  format: "A4"
  timeout: 3000 # <= Configuração especial, que significa aguardar 3000 ms
---

```

Por padrão, um PDF tem uma margem de `1cm` em todos os lados, e a página inteira é escrita em um arquivo PNG ou JPEG.

As configurações `chromePath`, `puppeteerArgs` e `puppeteerWaitForTimeout` estão descritas em [Configurações](settings.md). Um PDF só imprime seu fundo quando `printBackground` está ativada.

## Exportar ao salvar

```yaml
---
export_on_save:
  puppeteer: true # exporta um PDF ao salvar
  # puppeteer: "png" # exporta um arquivo PNG ao salvar
  # puppeteer: ["pdf", "png"] # exporta ambos ao salvar
---

```

## Personalizar CSS

<kbd>cmd-shift-p</kbd> e depois execute o comando `Markdown Preview Enhanced: Customize CSS (Global)` para abrir o arquivo `style.less`, então adicione e modifique as seguintes linhas:

```less
.markdown-preview.markdown-preview {
  @media print {
    // seu código aqui
  }
}
```
