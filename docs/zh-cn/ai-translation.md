# AI 翻译

Markdown Preview Enhanced 可以在预览中显示由你选择的 AI 提供商翻译成中文的笔记。翻译会取代预览中的原文；文件本身不会被改动。

## 设置

1. 设置 `aiTranslationProvider` 和 `aiTranslationModel`，例如 `openai` 和 `gpt-4o-mini`。提供商是 [`@earendil-works/pi-ai`](https://www.npmjs.com/package/@earendil-works/pi-ai) 的提供商列表中的一个 id，例如 `openai`、`anthropic`、`deepseek`、`minimax-cn`、`google`、`groq`、`mistral`、`openrouter`、`xai` 或 `zai`。
2. 运行 `Markdown Preview Enhanced: Set AI Translation API Key`，然后输入该提供商的密钥。密钥保存在 VS Code 的机密存储（secret storage）中，而不是保存在文件里。

在你翻译一篇笔记之前，不会向提供商发送任何内容。

## 翻译笔记

打开一篇笔记的预览，然后运行 `Markdown Preview Enhanced: Translate Current Preview`，或者右键点击预览并选择 `Translate`。

- 一篇笔记的第一次翻译会把整个文档放在一个请求中发送。翻译在到达时便显示在预览中。
- 之后的翻译只发送自上次翻译以来改动过的块。已翻译的块会按照翻译它们的提供商和模型缓存在[全局配置文件夹](zh-cn/config.md)的 `ai-translation-cache/blocks` 文件夹中。
- 预览的目录是被翻译后的文档的目录。[导出](zh-cn/html.md)写入的是磁盘上的原始文件；翻译不会被导出。
- 请求会被写入输出通道（output channel）`MPE AI Translation`。

开启设置 `aiTranslationAutoUpdate` 后，在预览显示翻译期间，改动过的块会在你停止输入 3 秒后重新翻译。它默认是关闭的，这样不会在你没有进行操作时发出请求。

## 显示原文

运行 `Markdown Preview Enhanced: Show Original Translation`，或者右键点击预览并选择 `Show Original`。刷新预览的按钮同样会结束翻译。

> 翻译的语言是中文，无法更改。
>
> `Translate` 菜单项在 VS Code for the Web 中不会显示。

[➔ 设置](zh-cn/settings.md)
