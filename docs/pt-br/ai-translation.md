# Tradução por IA

Markdown Preview Enhanced pode mostrar a visualização de uma nota traduzida para o chinês por um provedor de IA à sua escolha. A tradução toma o lugar do texto original na visualização; o próprio arquivo não é alterado.

## Como configurar

1. Defina as configurações `aiTranslationProvider` e `aiTranslationModel`, por exemplo `openai` e `gpt-4o-mini`. O provedor é um id da lista de provedores do [`@earendil-works/pi-ai`](https://www.npmjs.com/package/@earendil-works/pi-ai), por exemplo `openai`, `anthropic`, `deepseek`, `minimax-cn`, `google`, `groq`, `mistral`, `openrouter`, `xai` ou `zai`.
2. Execute `Markdown Preview Enhanced: Set AI Translation API Key` e digite a chave desse provedor. A chave é guardada no armazenamento de segredos (secret storage) do VS Code, não em um arquivo.

Nada é enviado ao provedor até você traduzir uma nota.

## Traduzir uma nota

Abra a visualização de uma nota e execute `Markdown Preview Enhanced: Translate Current Preview`, ou clique com o botão direito na visualização e escolha `Translate`.

- A primeira tradução de uma nota envia o documento inteiro em uma única requisição. A visualização mostra a tradução enquanto ela chega.
- Uma tradução posterior envia apenas os blocos que mudaram desde a última. Os blocos traduzidos ficam em cache na pasta `ai-translation-cache/blocks` da [pasta de configuração global](config.md), para o provedor e o modelo que os traduziram.
- O TOC da visualização é o do documento traduzido. As [exportações](html.md) escrevem o arquivo original tal como está no disco; a tradução não é exportada.
- As requisições são escritas no canal de saída (output channel) `MPE AI Translation`.

Com a configuração `aiTranslationAutoUpdate` ativada, os blocos que mudaram são traduzidos de novo 3 segundos depois que você para de digitar, enquanto a visualização mostra uma tradução. Ela vem desativada por padrão, para que nenhuma requisição seja feita sem a sua ação.

## Mostrar o original

Execute `Markdown Preview Enhanced: Show Original Translation`, ou clique com o botão direito na visualização e escolha `Show Original`. O botão que atualiza a visualização também encerra uma tradução.

> O idioma da tradução é o chinês. Ele não pode ser alterado.
>
> O item `Translate` do menu não é mostrado no VS Code para a Web.

[➔ Configurações](settings.md)
