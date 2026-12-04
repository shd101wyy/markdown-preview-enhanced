# Image Helper

Image Helper を使用すると、画像をすばやくコピーしたりアップロードしたりできます。

## 使い方

Image Helper を開くには、`Markdown Preview Enhanced: Image Helper` コマンドを実行するか、プレビューを右クリックして `Image Helper` オプションを選択します。Image Helper はプレビューの中で開くため、Markdown ファイルが開かれ、そのプレビューが表示されている必要があります。

![Screen Shot 2017-08-06 at 10.06.48 PM](https://i.loli.net/2017/08/07/5987d95bae68b.png)

- **Link**：画像のアドレスを入力して <kbd>enter</kbd> を押します。画像へのリンクがエディターに挿入されます。
- **Copy image to … folder**：画像ファイルをボックスの上にドロップするか、クリックしてファイルを選択します。各ファイルは設定 `imageFolderPath` のフォルダー（既定ではワークスペースのルートにある `assets`）にコピーされ、その画像へのリンクが挿入されます。
- **Upload**：画像ファイルをボックスの上にドロップするか、クリックしてファイルを選択します。各ファイルがアップロードされ、その画像へのリンクが挿入されます。ドロップダウンボックスでサービスを選択します。これは設定 `imageUploader` です：`imgur`、`sm.ms`、`qiniu`。Qiniu には設定 `qiniuAccessKey`、`qiniuSecretKey`、`qiniuBucket`、`qiniuDomain` が必要です。

コマンド `Markdown Preview Enhanced: Show Uploaded Images` は、[グローバル設定フォルダー](ja-jp/config.md) の `image_history.md` ファイルを開きます。

> エディターへの画像の貼り付けや、エディターへの画像ファイルのドロップは、VS Code ではサポートされていません。画像は Image Helper を使ってください。

設定については[設定（Settings）](ja-jp/settings.md) で説明しています。

[➔ AI 翻訳](ja-jp/ai-translation.md)
