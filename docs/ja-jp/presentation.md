# プレゼンテーション出力

![screen shot 2017-07-14 at 12 33 14 pm](https://user-images.githubusercontent.com/1908863/28223480-2c61461c-6891-11e7-9389-5adec0588c32.png)

Markdown Preview Enhanced は、[reveal.js](https://github.com/hakimel/reveal.js) を使用して美しいプレゼンテーションをレンダリングします。

[ここをクリック](https://shd101wyy.github.io/markdown-preview-enhanced/presentation-intro.html) して概要をご覧ください（**推奨**）。これはプレゼンテーション [`presentation-intro.md`](presentation-intro.md) を HTML にエクスポートしたものです。

![presentation](https://user-images.githubusercontent.com/1908863/28202176-caf103c4-6839-11e7-8776-942679f3698b.gif)

## スライド

`Markdown Preview Enhanced: Insert New Slide` を実行するか、マーカーを自分で書いてください：`<!-- slide -->` コメントに続く内容がすべて 1 つのスライドになります。ファイルにスライドが含まれるとすぐに、プレビューがプレゼンテーションに変わります。

```markdown
<!-- slide -->

ここにスライドを書く

<!-- slide -->

## 2 つ目のスライド
```

- 最初の `<!-- slide -->` より前の内容は表示されません。
- `<!-- slide vertical=true -->` は、直前のスライドの下に位置するスライドを作ります。
- プレビューで <kbd>esc</kbd> を押すと、すべてのスライドを一度に見ることができます。

## プレゼンテーションのフロントマター

markdown ファイルにフロントマターを追加して、プレゼンテーションを構成できます。
`presentation` セクションに設定を書いてください。
例えば：

```markdown
---
presentation:
  width: 800
  height: 600
---

<!-- slide -->

ここにスライドを書く
```

上記のプレゼンテーションのサイズは `800x600` です

### 設定

`presentation` ブロック全体が reveal.js に渡されるため、[reveal.js のすべてのオプション](https://revealjs.com/config/) が動作します。例えば：

```yaml
---
presentation:
  # プレゼンテーションのテーマ
  # === 使用可能なテーマ ===
  # "beige.css"
  # "black.css"
  # "black-contrast.css"
  # "blood.css"
  # "dracula.css"
  # "league.css"
  # "moon.css"
  # "night.css"
  # "serif.css"
  # "simple.css"
  # "sky.css"
  # "solarized.css"
  # "vscode.css"
  # "white.css"
  # "white-contrast.css"
  # "none.css"
  theme: white.css

  # プレゼンテーションの「通常の」サイズ、アスペクト比は、
  # プレゼンテーションが異なる解像度に合うように拡大縮小されたときに
  # 保持されます。パーセント単位で指定できます。
  width: 960
  height: 700

  # コンテンツの周りで空のままにしておくべきディスプレイサイズの係数
  margin: 0.1

  # コンテンツに適用できる最小/最大の拡大倍率
  minScale: 0.2
  maxScale: 1.5

  # 右下隅にコントロールを表示
  controls: true

  # プレゼンテーションの進行状況バーを表示する
  progress: true

  # 現在のスライドのページ番号を表示
  slideNumber: false

  # スライドの各変更をブラウザの履歴にプッシュする
  history: false

  # ナビゲーションのキーボードショートカットを有効にする
  keyboard: true

  # スライド概要モードを有効にする
  overview: true

  # スライドの垂直方向の中央揃え
  center: true

  # タッチ入力を備えたデバイスでタッチナビゲーションを有効にする
  touch: true

  # プレゼンテーションをループする
  loop: false

  # 文字方向を右から左(RTL)に変更する
  rtl: false

  # プレゼンテーションが読み込まれるたびにスライドの順序をランダム化する
  shuffle: false

  # フラグメントをグローバルにオン/オフにします
  fragments: true

  # プレゼンテーションが埋め込みモードで実行する、
  # 例: 画面の限られた部分に埋め込む
  embedded: false

  # ?キーが押されたときにヘルプオーバーレイを表示する
  help: true

  # スピーカーノートをすべての視聴者に表示します。
  # PDF エクスポートでは、"separate-page" によりノートが専用のページに印刷されます。
  showNotes: false

  # 次のスライドに自動的に進むまでのミリ秒。
  # 0に設定すると無効になります。
  # この値はスライドのdata-autoslide属性を使用して上書きできます
  autoSlide: 0

  # ユーザー入力後に自動スライドを停止する
  autoSlideStoppable: true

  # マウスホイールによるスライドナビゲーションを有効にする
  mouseWheel: false

  # iframeプレビューオーバーレイでリンクを開く
  previewLinks: false

  # 遷移スタイル
  transition: "slide" # none/fade/slide/convex/concave/zoom

  # 遷移速度
  transitionSpeed: "default" # default/fast/slow

  # ページ全体のスライドの背景の遷移スタイル
  backgroundTransition: "fade" # none/fade/slide/convex/concave/zoom

  # 現在のスライドから表示するスライドの数
  viewDistance: 3

  # 視差背景画像
  parallaxBackgroundImage: "" # 例: "https://s3.amazonaws.com/hakim-static/reveal-js/reveal-parallax-1.jpg"

  # 視差背景サイズ
  parallaxBackgroundSize: "" # CSS構文, 例: "2100px 900px" - 現在のところ、Pixelのみサポートされています。(%とautoは使用しないでください)

  # スライドごとに視差背景を移動するピクセル数
  # - 指定されない限り自動的に計算されます
  # - 軸に沿った移動を無効にするには0に設定します
  parallaxBackgroundHorizontal: 200
  parallaxBackgroundVertical: 50

  # スピーカーノートのプラグインを HTML エクスポートに読み込み、
  # "s" キーでスピーカーのウィンドウを開けるようにします
  enableSpeakerNotes: false
---

```

テーマは、プレビューのコンテキストメニュー（`Reveal.js Theme`）からも変更できます。設定 `revealjsTheme` が変更されます。

## スライドスタイルのカスタマイズ

次のように、`id` と `class` を特定のスライドに追加できます。

```markdown
<!-- slide id="my-id" class="my-class1 my-class2" -->
```

その他の属性もスライドに書き込まれます。reveal.js は、スライドの背景、遷移、スピーカーノートをこれらの属性から読み取ります：

```markdown
<!-- slide data-background-image="/assets/cover.jpg" data-transition="zoom" -->
```

または、`nth` 番目のスライドのみをカスタマイズする場合、次のように `less` ファイルを変更します。

```less
.markdown-preview.markdown-preview {
  // custom presentation style
  .reveal .slides {
    // modify all slides
  }

  .slides > section:nth-child(1) {
    // this will modify `the first slide`
  }
}
```

## フラグメントとスピーカーノート

項目が順番に表示されるリストは、次のように印を付けます：

```markdown
- 1 つ目のポイント <!-- .element: class="fragment" -->
- 2 つ目のポイント
- 3 つ目のポイント
```

スピーカーノートは、スライドの属性として、またはスライドの `aside` 内の Markdown として書きます：

```markdown
<!-- slide data-notes="最初に挨拶してください。" -->

<!-- slide -->

<aside class="notes" data-markdown>

これらの**ノート**はスピーカー専用です。

</aside>

## スライド
```

プレビューにはノートは表示されません。ノートはエクスポートで使われます：HTML エクスポートでは `enableSpeakerNotes` が有効なときにスピーカーのウィンドウに表示され、PDF エクスポートでは `showNotes` が設定されているときに印刷されます。

## エクスポート

- `Export` → `HTML (offline)` は、プレゼンテーション全体を 1 つのファイルに書き出します。ブラウザーで開いて発表します。
- `Export` → `Chrome (Puppeteer)` → `PDF` は、スライドごとに 1 ページを印刷します。
- `PDF (Prince)` はプレゼンテーションを印刷できません。代わりにリンクが表示されるので、それを Chrome で開いて、そこからページを印刷してください。
- [pandoc](ja-jp/pandoc.md) エクスポートはスライドマーカーを取り除いて出力し、[eBook](ja-jp/ebook.md) エクスポートはファイルをプレゼンテーションにしません。

[➔ Pandoc](ja-jp/pandoc.md)
