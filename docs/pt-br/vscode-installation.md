# Instalação no VS Code

Há várias formas de instalar este pacote.

## Instalar pelo VS Code (Recomendado)

Abra o editor **vscode**, pesquise `markdown-preview-enhanced` em `Extensions`, depois clique no botão `Install`. A extensão precisa do VS Code `1.82` ou posterior.

Você também pode instalar esta extensão no VS Code para a Web. Basta abrir o [VS Code para a Web](https://vscode.dev/), pesquisar `markdown-preview-enhanced` em `Extensions` e clicar no botão `Install`.

![screen shot 2017-07-14 at 12 23 32 am](https://user-images.githubusercontent.com/1908863/28199365-bb03a570-682a-11e7-8f65-d7d2b258d583.png)

## VS Code para a Web

No [VS Code para a Web](https://vscode.dev/), a visualização, os diagramas, a matemática, os wikilinks, os backlinks e o graph view funcionam como no VS Code no desktop. Uma extensão web não pode executar programas no seu computador, então algumas coisas faltam lá:

- toda [exportação](html.md), e `Open in Browser`;
- o parser `pandoc`, e diagramas [D2](diagrams.md?id=d2);
- o [Auxiliar de Imagem](image-helper.md), o [servidor crossnote e a wiki standalone](serve-and-wiki.md);
- os comandos `Create TOC`, `Show Uploaded Images`, e os que abrem um arquivo de configuração: `Customize CSS`, `Open Config Script`, `Extend Parser`, `Customize Preview Html Head`. Os arquivos da pasta `.crossnote` do workspace passam a ter efeito quando você mesmo os cria.

## Instalar pelo GitHub

- Baixe o arquivo `markdown-preview-enhanced-*.vsix` em [Releases](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/releases).
- Abra o **vscode**, execute `Extension: Install from VSIX`, depois selecione o arquivo `*.vsix` que você baixou.

## Configuração com DevContainer

[DocuKit](https://github.com/logwolvy/docukit) permite uma experiência perfeita e pronta para uso, sem necessidade de instalação manual do MPE e das dependências necessárias.

[➔ Uso](usages.md)
