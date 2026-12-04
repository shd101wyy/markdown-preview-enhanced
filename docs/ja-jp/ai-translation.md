# AI 翻訳

Markdown Preview Enhanced は、選択した AI プロバイダーによって中国語に翻訳されたノートのプレビューを表示できます。プレビューでは翻訳が元のテキストに代わって表示されます。ファイルそのものは変更されません。

## セットアップ

1. 設定 `aiTranslationProvider` と `aiTranslationModel` を指定します。たとえば `openai` と `gpt-4o-mini` です。プロバイダーは、[`@earendil-works/pi-ai`](https://www.npmjs.com/package/@earendil-works/pi-ai) のプロバイダーリストの id です。たとえば `openai`、`anthropic`、`deepseek`、`minimax-cn`、`google`、`groq`、`mistral`、`openrouter`、`xai`、`zai` があります。
2. `Markdown Preview Enhanced: Set AI Translation API Key` を実行し、そのプロバイダーのキーを入力します。キーはファイルではなく、VS Code のシークレットストレージ (secret storage) に保存されます。

ノートを翻訳するまで、プロバイダーには何も送信されません。

## ノートを翻訳する

ノートのプレビューを開き、`Markdown Preview Enhanced: Translate Current Preview` を実行するか、プレビューを右クリックして `Translate` を選択します。

- ノートの最初の翻訳では、ドキュメント全体が 1 つのリクエストで送信されます。翻訳は届きながらプレビューに表示されます。
- その後の翻訳では、前回から変更のあったブロックだけが送信されます。翻訳されたブロックは、それを翻訳したプロバイダーとモデルごとに、[グローバル設定フォルダー](ja-jp/config.md) の `ai-translation-cache/blocks` フォルダーにキャッシュされます。
- プレビューの目次は、翻訳後のドキュメントの目次です。[エクスポート](ja-jp/html.md) はディスク上の元のファイルから書き出すため、翻訳はエクスポートされません。
- リクエストは、出力チャネル (output channel) `MPE AI Translation` に書き込まれます。

設定 `aiTranslationAutoUpdate` が有効な場合、プレビューが翻訳を表示している間は、入力を止めてから 3 秒後に変更のあったブロックが翻訳し直されます。既定ではオフなので、あなたが操作しない限りリクエストは行われません。

## 原文を表示する

`Markdown Preview Enhanced: Show Original Translation` を実行するか、プレビューを右クリックして `Show Original` を選択します。プレビューを更新するボタンも翻訳を終了します。

> 翻訳の言語は中国語です。変更はできません。
>
> メニューの `Translate` 項目は、VS Code for the Web では表示されません。

[➔ 設定（Settings）](ja-jp/settings.md)
