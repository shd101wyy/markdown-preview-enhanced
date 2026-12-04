# ダイアグラム

**Markdown Preview Enhanced** は、`flow charts`、`sequence diagrams`、`mermaid`、`pele`、`PlantUML`、`WaveDrom`、`Bitfield`、`GraphViz`、`Vega & Vega-lite`、`D2`、`TikZ`、`WebSequenceDiagrams`、`Kroki` ダイアグラムのレンダリングをサポートします。
[コード チャンク](ja-jp/code-chunk.md) を使用して、`Python Matplotlib`、`Plotly`、その他のあらゆるグラフや図をレンダリングすることもできます。

ダイアグラムは、その言語名を持つフェンス付きコードブロックで記述します。言語の後に波括弧で書く[属性](#属性)で、描画方法を変更できます。エクスポートでダイアグラムがどうなるかは、このページの最後で説明します。

## Mermaid

Markdown Preview Enhanced は、[mermaid](https://github.com/knsv/mermaid) を使用して、フローチャート、シーケンス図、クラス図、状態図、ガントチャートなどをレンダリングします。

- `mermaid` 表記のコードブロックは [mermaid](https://github.com/knsv/mermaid) によってレンダリングされます。
- ダイアグラムの種類と作成方法の詳細については、[mermaid doc](https://mermaid.js.org/intro/) を参照してください
  ![screen shot 2017-06-05 at 8 04 58 pm](https://cloud.githubusercontent.com/assets/1908863/26809423/42afb410-4a2a-11e7-8a18-57e7c67caa9f.png)

ダイアグラムのテーマは設定 `mermaidTheme` から決まります：`default`、`dark`、`forest`、`neutral`、`null`。

さらに変更するには、[config.js](ja-jp/config.md) スクリプトに `mermaidConfig` オブジェクトを追加します。このオブジェクトは `mermaid.initialize` に渡され、その中の `theme` は設定 `mermaidTheme` よりも優先されます：

```javascript
({
  mermaidConfig: {
    theme: "base",
    themeVariables: {
      primaryColor: "#ffe8a3",
    },
  },
});
```

head.html ではアイコンロゴを登録することもできます（`Markdown Preview Enhanced: Customize Preview Html Head (Global)` または `(Workspace)` コマンドで開きます）。このスクリプトは、設定 `enablePreviewScripts` が有効なときにのみ実行されます：

```html
<script type="text/javascript">
  const configureMermaidIconPacks = () => {
    window["mermaid"].registerIconPacks([
      {
        name: "logos",
        loader: () =>
          fetch(
            "https://unpkg.com/@iconify-json/logos/icons.json",
          ).then((res) => res.json()),
      },
    ]);
  };

  if (document.readyState !== "loading") {
    configureMermaidIconPacks();
  } else {
    document.addEventListener("DOMContentLoaded", () => {
      configureMermaidIconPacks();
    });
  }
</script>
```

## Pele

`pele` コードブロックは Mermaid と同じ構文を扱いますが、mermaid.js の代わりに [pele](https://pele.run) によって描画されます。Pele は Mermaid のすべてのダイアグラムタイプをサポートする、小さく高速な Mermaid 構文のレンダラーです。

````markdown
```pele
flowchart LR
  A[Write] --> B[Preview] --> C[Export]
```
````

- ダイアグラムはページの他の部分と一緒に一度に描画され、ページのライト/ダークの色を受け取ります。
- コロンフェンス（`:::pele`）や import（`@import "diagram.pele"`。[外部 File の Import](ja-jp/file-imports.md) を参照）も使えます。
- `{code_block=true}` はダイアグラムの代わりにソースを表示します。
- プレビューのスタイルで設定した `--pele-*` 変数は、ダイアグラムのスタイルを変更します。たとえば [style.less](ja-jp/customize-css.md) で：

```less
:root {
  --pele-accent: #e0820c;
  --pele-border: #e0820c;
}
```

- 描画できないダイアグラムは、エラーをテキストとして表示し、行を示します。

Pele はプレビュー、[crossnote サーバーとスタンドアロン Wiki](ja-jp/serve-and-wiki.md)、プレゼンテーション、HTML エクスポート、Chrome PDF エクスポートで動作します。pandoc エクスポートと Markdown エクスポートでは画像になります。

## PlantUML

Markdown Preview Enhanced は、[PlantUML](https://plantuml.com/) を使用して複数の種類のグラフを作成します。

- `puml` または `plantuml` 表記のコードブロックは、[PlantUML](https://plantuml.com/) によってレンダリングされます。
- すべての種類の図を生成するために [Graphviz](https://www.graphviz.org/) をインストールすることもできます（必須ではありません）。
- 拡張機能には `plantuml.jar` は付属しません。`plantumlJarPath` に `plantuml.jar` のパスを設定してください（[ダウンロード](https://plantuml.com/download)）。これには **Java** が必要です。または、`plantumlServer` に `https://kroki.io/plantuml/svg/` のような PlantUML サーバーを設定してください。VS Code for the Web ではサーバーしか使えません。

![screen shot 2017-06-05 at 8 05 55 pm](https://cloud.githubusercontent.com/assets/1908863/26809436/65414084-4a2a-11e7-91ee-7b03b0496513.png)

`@start...` が見つからない場合、`@startuml ... @enduml` が自動的に挿入されます。

## WaveDrom

Markdown Preview Enhanced は、[WaveDrom](https://wavedrom.com/) を使用してデジタルタイミングチャートを作成します。

- `wavedrom` 表記のコードブロックは、[WaveDrom](https://github.com/drom/wavedrom) によってレンダリングされます。

![screen shot 2017-06-05 at 8 07 30 pm](https://cloud.githubusercontent.com/assets/1908863/26809462/9dc3eb96-4a2a-11e7-90e7-ad6bcb8dbdb1.png)

[Bitfield](https://github.com/wavedrom/bitfield) ダイアグラムもサポートされています。言語識別子として `bitfield` または `bit-field` を使用してください。

## GraphViz

Markdown Preview Enhanced は、[Viz.js](https://github.com/mdaines/viz.js) を使用して [dot 言語](https://tinyurl.com/kjoouup) ダイアグラムをレンダリングします。

- `viz` または `dot` 表記のコードブロックは [Viz.js](https://github.com/mdaines/viz.js) によってレンダリングされます。
- `{engine="..."}` を指定すると、描画エンジンを選択できます。`circo`、`dot`、`neato`、`osage`、`twopi` がサポートされています。既定の描画エンジンは `dot` です。

![screen shot 2018-03-18 at 3 18 17 pm](https://user-images.githubusercontent.com/1908863/37570596-a565306e-2abf-11e8-8904-d73306f675ec.png)

## D2

Markdown Preview Enhanced は [D2](https://d2lang.com/) を使用して図をレンダリングします。D2 はテキストを図に変換する宣言型ダイアグラム言語です。

- [D2](https://d2lang.com/) がインストールされ、`PATH` が通っている必要があります（または設定の `d2Path` で構成できます）。
- `d2` 表記のコードブロックは [D2](https://d2lang.com/) によってレンダリングされます。
- 完全な構文リファレンスについては、[D2 ドキュメント](https://d2lang.com/tour/intro/) を参照してください。

コードブロックごとにレイアウトエンジン、テーマ、スケッチスタイルを上書きできます：
![d2-test](https://github.com/user-attachments/assets/809cc0e7-e7a0-4637-9a4d-3992edab725d)

| 属性     | 説明                                                                  | デフォルト |
| -------- | --------------------------------------------------------------------- | ---------- |
| `layout` | レイアウトエンジン：`dagre`、`elk`、`tala`                            | `dagre`    |
| `theme`  | テーマ ID 番号（[D2 テーマ](https://d2lang.com/tour/themes/) を参照） | `0`        |
| `sketch` | 手描き/スケッチスタイルでレンダリング                                 | `false`    |

グローバルデフォルトは[パッケージ設定](ja-jp/usages.md?id=パッケージ設定)で構成できます：

| 設定       | 説明                           | デフォルト |
| ---------- | ------------------------------ | ---------- |
| `d2Path`   | `d2` 実行ファイルへのパス      | `d2`       |
| `d2Layout` | デフォルトのレイアウトエンジン | `dagre`    |
| `d2Theme`  | デフォルトのテーマ ID          | `0`        |
| `d2Sketch` | デフォルトのスケッチモード     | `false`    |

> **注：** D2 のレンダリングには、マシンに `d2` CLI がインストールされている必要があります。見つからない場合、コードブロックはプレーンテキストとして表示されます。インストール手順については、[D2 インストールガイド](https://d2lang.com/tour/install/) を参照してください。D2 は VS Code for the Web では利用できません。

## TikZ

Markdown Preview Enhanced は `tikz` フェンス付きコードブロックを介して [TikZ](https://tikz.dev/) 図のレンダリングをサポートします。

- Node.js（デスクトップ VS Code）: [node-tikzjax](https://github.com/prinsss/node-tikzjax) を使用してサーバーサイドで TikZ を SVG にレンダリングし、キャッシュします。
- Web（VS Code Web 拡張機能）および HTML エクスポート: [tikzjax.com](https://tikzjax.com) を介したクライアントサイドレンダリングにフォールバックします。
- コードに `\begin{document}...\end{document}` がない場合は自動的に挿入されます。
- ベース TeX パッケージを自動ロード: `amsmath`、`amssymb`、`amsfonts`、`amstext`、`array`。
- 特殊パッケージを自動検出してロード: `tikz-cd`（`\begin{tikzcd}` 用）、`pgfplots`（`\begin{axis}` 用）、`circuitikz`（`\begin{circuitikz}` 用）、`chemfig`（`\chemfig` 用）、`tikz-3dplot`（`\tdplotsetmaincoords` 用）。

フェンス情報文字列でサポートされるブロックごとのオプション：

| オプション                          | 説明                                        | 受け入れられる値   |
| ----------------------------------- | ------------------------------------------- | ------------------ |
| `texPackages` / `tex_packages`      | 追加でロードする TeX パッケージ             | カンマ区切りリスト |
| `tikzLibraries` / `tikz_libraries`  | ロードする TikZ ライブラリ                  | カンマ区切りリスト |
| `addToPreamble` / `add_to_preamble` | プリアンブルに追加するカスタム LaTeX コード | LaTeX 文字列       |
| `showConsole` / `show_console`      | コンソール出力を表示                        | `true` / `false`   |
| `embedFontCss` / `embed_font_css`   | フォント CSS を埋め込む                     | `true` / `false`   |
| `fontCssUrl` / `font_css_url`       | カスタムフォント CSS URL                    | URL 文字列         |

> **注：** TikZ レンダリングは、クライアントサイドレンダリング（tikzjax.com）のためにネットワークアクセスが必要です。node-tikzjax を使用したサーバーサイドレンダリングは、初期セットアップ後はオフラインでも動作します。

## WebSequenceDiagrams

Markdown Preview Enhanced は `wsd` フェンス付きコードブロックを介して [WebSequenceDiagrams](https://www.websequencediagrams.com/) のレンダリングをサポートします。

- `wsd` 表記のコードブロックは [WebSequenceDiagrams](https://www.websequencediagrams.com/) によってレンダリングされます。
- 属性 `style` でダイアグラムの見た目を選択します：`default`、`modern-blue`、`napkin`。たとえば `wsd {style="napkin"}`。
- 設定 `webSequenceDiagramsApiKey` と `webSequenceDiagramsServer` は[パッケージ設定](ja-jp/usages.md?id=パッケージ設定)にあります。幅の広いダイアグラムには API キーが必要です。

> **注：** WebSequenceDiagrams のレンダリングには、websequencediagrams.com へのネットワークアクセスが必要です。

## Vega and Vega-lite

Markdown Preview Enhanced は、[vega](https://vega.github.io/vega/) および [vega-lite](https://vega.github.io/vega-lite/) **静的**グラフをサポートしています。

- `vega` 表記のコードブロックは [vega](https://vega.github.io/vega/) によってレンダリングされます。
- `vega-lite` 表記のコードブロックは、[vega-lite](https://vega.github.io/vega-lite/) によってレンダリングされます。
- `JSON` と `YAML` の両方の入力がサポートされています。
- `{interactive=true}` を追加すると、プレビューやプレゼンテーションで読み手がダイアグラムを操作できるようになります。

![screen shot 2017-07-28 at 7 59 58 am](https://user-images.githubusercontent.com/1908863/28718265-d023e1c2-736a-11e7-8678-a29704f3a23c.png)

`JSON` または `YAML` ファイルを `vega` ダイアグラムとして [@import](ja-jp/file-imports.md) することもできます。
例：

```markdown
@import "your_vega_source.json" {as="vega"}
@import "your_vega_lite_source.json" {as="vega-lite"}
```

## Kroki

Markdown Preview Enhanced は [Kroki](https://kroki.io/) をサポートしており、さまざまな種類のダイアグラムをサポートしています。単にコードブロックの属性で `kroki=true` または `kroki=DIAGRAM_TYPE` を設定して有効にします。

````markdown
```blockdiag {kroki=true}
blockdiag {
  Kroki -> generates -> "Block diagrams";
  Kroki -> is -> "very easy!";

  Kroki [color = "greenyellow"];
  "Block diagrams" [color = "pink"];
  "very easy!" [color = "orange"];
}
```

```javascript {kroki="wavedrom"}
{
  signal: [
    { name: "clk", wave: "p.....|..." },
    {
      name: "Data",
      wave: "x.345x|=.x",
      data: ["head", "body", "tail", "data"],
    },
    { name: "Request", wave: "0.1..0|1.0" },
    {},
    { name: "Acknowledge", wave: "1.....|01." },
  ];
}
```
````

## CSV

`csv` 表記のコードブロックはテーブルとしてレンダリングされます。最初の行がヘッダーになります。

````markdown
```csv
name,city,note
Ali,Lahore,"big, busy"
Sara,Karachi,42
```
````

- 値にカンマが含まれる場合は、二重引用符で囲んでください。
- 区切り文字は自動的に検出されるため、`;` 区切りのデータも使用できます。
- セルはプレーンテキストとして表示され、セル内の HTML や Markdown はレンダリングされません。
- CSV を解析できない場合（例：引用符が閉じていないなど）、テーブルの代わりにエラーが表示されます。

`.csv` ファイルをテーブルとしてレンダリングするには、代わりに [@import](ja-jp/file-imports.md) を使用してください。

## 属性

グラフをレンダリングせずにコードブロックのみを表示する場合は、次のように `{code_block=true}` を追加できます。

    ```mermaid {code_block=true}
    // your mermaid code here
    ```

すべてのダイアグラムは次の属性を受け付けます：

| 属性             | 説明                                                        |
| ---------------- | ----------------------------------------------------------- |
| `code_block`     | `true` でダイアグラムの代わりにソースを表示します。         |
| `hide`           | `true` でソースを非表示にし、ダイアグラムだけを表示します。 |
| `output_first`   | `true` でソースの前にダイアグラムを配置します。             |
| `class`、`id`    | ダイアグラムを囲む要素に書き込まれます。                    |
| `align`、`width` | 他の属性と同様に、ダイアグラムを囲む要素に書き込まれます。  |

例：

    ```puml {align="center"}
    a->b
    ```

この場合、プレビューの中央に puml ダイアグラムが配置されます。

## エクスポート時のダイアグラム

HTML エクスポート、[Chrome (Puppeteer) エクスポート](ja-jp/puppeteer.md)、[スタンドアロン Wiki](ja-jp/serve-and-wiki.md) は、すべてのダイアグラムを描画します。

[pandoc](ja-jp/pandoc.md) エクスポートと [GFM Markdown](ja-jp/markdown.md) エクスポートでは、スクリプトがページ内に描画するダイアグラムは PNG 画像として保存されます：`mermaid`、`pele`、`wavedrom`、`puml` と `plantuml`、`viz` と `dot`、`vega`、`vega-lite`。`d2`、`tikz`、`bitfield`、`wsd`、`csv`、Kroki はコードブロックのまま残ります。

画像は、フロントマターの `markdown:` ブロックの `image_dir` フォルダー、またはパッケージ設定で定義された `imageFolderPath` に保存されます。`{filename="your_file_name.png"}` を宣言すると、エクスポートされる画像のファイル名を制御できます。

例：

    ```mermaid {filename="my_mermaid.png"}
    ...
    ```

> `mermaid` と `wavedrom` は、[`@mermaid-js/mermaid-cli`](https://github.com/mermaid-js/mermaid-cli) と [`wavedrom-cli`](https://github.com/wavedrom/cli) によって描画されます。これらは `npx` を通して実行され、最初のエクスポート時にダウンロードされます。
>
> [eBook](ja-jp/ebook.md) エクスポートにはスクリプトがないため、`mermaid`、`pele`、`wavedrom` とインタラクティブな Vega ダイアグラムは表示されません。一方、PlantUML、GraphViz、静的な Vega ダイアグラムは描画されます。

[➔ 目次](ja-jp/toc.md)
