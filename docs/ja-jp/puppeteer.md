# Chrome (Puppeteer) 出力

## インストール

[Chrome ブラウザ](https://www.google.com/chrome/) がインストールされている必要があります。

> chrome の実行可能ファイルへのパスを指定できる `chromePath` という名前の拡張機能の設定があります。通常、変更する必要はありません。 Markdown Preview Enhanced は自動的にパスを探します。

このエクスポートは、VS Code for the Web では利用できません。

## 使い方

プレビューを右クリックして、`Chrome (Puppeteer)` を選択します。次に `PDF`、`PNG`、`JPEG` のいずれかを選びます。ファイル `<name>.pdf`、`<name>.png`、`<name>.jpeg` が Markdown ファイルの隣に書き込まれます。

プレゼンテーションはスライドごとに 1 ページで印刷されます。[プレゼンテーション](ja-jp/presentation.md) を参照してください。

## Puppeteer の設定

[PDF](https://pptr.dev/api/puppeteer.pdfoptions) と [Screenshot](https://pptr.dev/api/puppeteer.screenshotoptions) の出力設定をフロントマター内に書けます。例えば：

```yaml
---
puppeteer:
  landscape: true
  format: "A4"
  timeout: 3000 # <= 特別な設定で、3000 ミリ秒待つことを意味します
---

```

既定では、PDF はすべての辺に `1cm` の余白を持ち、PNG または JPEG ファイルにはページ全体が書き込まれます。

設定 `chromePath`、`puppeteerArgs`、`puppeteerWaitForTimeout` については[設定（Settings）](ja-jp/settings.md) で説明しています。PDF は `printBackground` が有効なときにだけ背景を印刷します。

## 保存時に出力する

```yaml
---
export_on_save:
  puppeteer: true # 保存時に PDF を出力します
  # puppeteer: "png" # 保存時に PNG ファイルを出力します
  # puppeteer: ["pdf", "png"] # 保存時に両方を出力します
---

```

## CSS のカスタマイズ

<kbd>cmd-shift-p</kbd> を押して `Markdown Preview Enhanced: Customize CSS (Global)` コマンドを実行し、`style.less` ファイルを開き、次の行を追加して変更します。

```less
.markdown-preview.markdown-preview {
  @media print {
    // your code here
  }
}
```
