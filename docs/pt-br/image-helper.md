# Auxiliar de Imagem

O auxiliar de imagem ajuda você a copiar e fazer upload de imagens rapidamente.

## Uso

Para abrir o auxiliar de imagem, você pode executar o comando `Markdown Preview Enhanced: Image Helper`, ou clicar com o botão direito na visualização e escolher a opção `Image Helper`. O auxiliar abre dentro da visualização, então um arquivo Markdown tem que estar aberto com a sua visualização mostrada.

![Screen Shot 2017-08-06 at 10.06.48 PM](https://i.loli.net/2017/08/07/5987d95bae68b.png)

- **Link**: digite o endereço de uma imagem e pressione <kbd>enter</kbd>. Um link para a imagem é inserido no editor.
- **Copy image to … folder**: arraste arquivos de imagem para a caixa, ou clique nela para escolher arquivos. Cada arquivo é copiado para a pasta da configuração `imageFolderPath` — `assets` na raiz do workspace por padrão — e um link para ele é inserido.
- **Upload**: arraste arquivos de imagem para a caixa, ou clique nela para escolher arquivos. Cada arquivo é enviado, e um link para ele é inserido. A caixa suspensa escolhe o serviço, que é a configuração `imageUploader`: `imgur`, `sm.ms` ou `qiniu`. O Qiniu precisa das configurações `qiniuAccessKey`, `qiniuSecretKey`, `qiniuBucket` e `qiniuDomain`.

O comando `Markdown Preview Enhanced: Show Uploaded Images` abre o arquivo `image_history.md` da [pasta de configuração global](config.md).

> Colar uma imagem no editor, ou arrastar um arquivo de imagem para o editor, não é suportado no VS Code. Use o auxiliar de imagem para isso.

As configurações estão descritas em [Configurações](settings.md).

[➔ Tradução por IA](ai-translation.md)
