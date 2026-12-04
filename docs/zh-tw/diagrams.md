# 圖像

**Markdown Preview Enhanced** 支援渲染 `flow charts`、`sequence diagrams`、`mermaid`、`pele`、`PlantUML`、`WaveDrom`、`Bitfield`、`GraphViz`、`Vega & Vega-lite`、`D2`、`TikZ`、`WebSequenceDiagrams` 以及 `Kroki` 圖像。
你也可以使用 [Code Chunk](zh-tw/code-chunk.md) 來渲染 `Python Matplotlib`、`Plotly` 以及其他各種圖形和圖像。

圖像寫在一個以語言名稱標明的圍欄程式碼區塊中。語言之後大括號裡的[屬性](#屬性)可以改變圖像的繪製方式。圖像在各種導出中的呈現方式見本頁末尾。

## Mermaid

Markdown Preview Enhanced 使用 [mermaid](https://github.com/knsv/mermaid) 來渲染流程圖、時序圖、類別圖、狀態圖、甘特圖等等。

- `mermaid` 代碼塊中的內容將會渲染 [mermaid](https://github.com/knsv/mermaid) 圖像。
- 查看 [mermaid 文檔](https://mermaid.js.org/intro/) 了解更多關於這些圖像以及如何創建它們
  ![screen shot 2017-06-05 at 8 04 58 pm](https://cloud.githubusercontent.com/assets/1908863/26809423/42afb410-4a2a-11e7-8a18-57e7c67caa9f.png)

圖像的主題來自設定 `mermaidTheme`：`default`、`dark`、`forest`、`neutral` 或 `null`。

若要更改更多，可以在 [config.js](zh-tw/config.md) 腳本中添加一個 `mermaidConfig` 物件。它會被傳給 `mermaid.initialize`，其中的 `theme` 優先於設定 `mermaidTheme`：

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

此外，你還可以在 head.html 中註冊圖標標誌（透過 `Markdown Preview Enhanced: Customize Preview Html Head (Global)` 或 `(Workspace)` 命令打開）。只有當設定 `enablePreviewScripts` 開啟時，腳本才會執行：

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

`pele` 代碼塊中使用的是與 Mermaid 相同的語法，但由 [pele](https://pele.run) 而不是 mermaid.js 來繪製。Pele 是一個小巧快速的 Mermaid 語法渲染器；它支援 Mermaid 所有的圖像類型。

````markdown
```pele
flowchart LR
  A[Write] --> B[Preview] --> C[Export]
```
````

- 圖像會與頁面的其餘部分一起繪製，並從頁面取得顏色（淺色或深色）。
- 冒號圍欄（`:::pele`）和引入（`@import "diagram.pele"`，見[文件引用](zh-tw/file-imports.md)）也可以使用。
- `{code_block=true}` 會顯示原始碼而不是圖像。
- 在預覽樣式中設定的 `--pele-*` 變數可以重新設定圖像的樣式，例如在 [style.less](zh-tw/customize-css.md) 中：

```less
:root {
  --pele-accent: #e0820c;
  --pele-border: #e0820c;
}
```

- 無法繪製的圖像會以文字顯示錯誤，並指出行號。

Pele 可用於預覽、[crossnote 伺服器和獨立 wiki](zh-tw/serve-and-wiki.md)、幻燈片、HTML 導出和 Chrome PDF 導出。在 pandoc 和 Markdown 導出中，它會變成圖片。

## PlantUML

Markdown Preview Enhanced 使用 [PlantUML](https://plantuml.com/) 來創建多種圖形。

- `puml` 或者 `plantuml` 代碼塊中的內容將會被 [PlantUML](https://plantuml.com/) 渲染。
- 你可以安裝 [Graphviz](https://www.graphviz.org/)（非必需）來輔助生成各種圖形。
- 擴充功能本身不附帶 `plantuml.jar`。要麼把 `plantumlJarPath` 設為 `plantuml.jar` 的路徑（[下載](https://plantuml.com/download)），此時需要 **Java**；要麼把 `plantumlServer` 設為一個 PlantUML 伺服器，例如 `https://kroki.io/plantuml/svg/`。VS Code for the Web 只能使用伺服器。

![screen shot 2017-06-05 at 8 05 55 pm](https://cloud.githubusercontent.com/assets/1908863/26809436/65414084-4a2a-11e7-91ee-7b03b0496513.png)

如果代碼中 `@start...` 沒有被找到，那麼 `@startuml ... @enduml` 將會被自動添加。

## WaveDrom

Markdown Preview Enhanced 使用 [WaveDrom](https://wavedrom.com/) 來渲染 digital timing diagram.

- `wavedrom` 代碼塊中的內容將會被 [WaveDrom](https://github.com/drom/wavedrom) 渲染。

![screen shot 2017-06-05 at 8 07 30 pm](https://cloud.githubusercontent.com/assets/1908863/26809462/9dc3eb96-4a2a-11e7-90e7-ad6bcb8dbdb1.png)

支援[Bitfield](https://github.com/wavedrom/bitfield)圖表。請使用 `bitfield` 或 `bit-field` 作為語言識別符。

## GraphViz

Markdown Preview Enhanced 使用 [Viz.js](https://github.com/mdaines/viz.js) 來渲染 [dot 語言](https://tinyurl.com/kjoouup) 圖形。

- `viz` 或者 `dot` 代碼塊中的內容將會被 [Viz.js](https://github.com/mdaines/viz.js) 渲染。
- 你可以通過 `{engine="..."}` 來選擇不同的渲染引擎。 引擎 `circo`，`dot`，`neato`，`osage`，或者 `twopi` 是被支持的。默認下，使用 `dot` 引擎。

![screen shot 2018-03-18 at 3 18 17 pm](https://user-images.githubusercontent.com/1908863/37570596-a565306e-2abf-11e8-8904-d73306f675ec.png)

## D2

Markdown Preview Enhanced 使用 [D2](https://d2lang.com/) 來渲染圖表。D2 是一種宣告式圖表語言，可以將文字轉換為圖表。

- [D2](https://d2lang.com/) 必須已安裝並位於您的 `PATH` 環境變數中（或透過設定中的 `d2Path` 配置）。
- `d2` 程式碼區塊中的內容將會被 [D2](https://d2lang.com/) 渲染。
- 查看 [D2 文件](https://d2lang.com/tour/intro/) 了解完整的語法參考。

您可以為每個程式碼區塊覆蓋佈局引擎、主題和草圖樣式：
![d2-test](https://github.com/user-attachments/assets/809cc0e7-e7a0-4637-9a4d-3992edab725d)

| 屬性     | 描述                                                            | 預設值  |
| -------- | --------------------------------------------------------------- | ------- |
| `layout` | 佈局引擎：`dagre`、`elk`、`tala`                                | `dagre` |
| `theme`  | 主題 ID 編號（參見 [D2 主題](https://d2lang.com/tour/themes/)） | `0`     |
| `sketch` | 以手繪/草圖風格渲染                                             | `false` |

全域預設值可以在[插件設定](zh-tw/usages.md?id=插件設置)中配置：

| 設定       | 描述                  | 預設值  |
| ---------- | --------------------- | ------- |
| `d2Path`   | `d2` 可執行檔案的路徑 | `d2`    |
| `d2Layout` | 預設佈局引擎          | `dagre` |
| `d2Theme`  | 預設主題 ID           | `0`     |
| `d2Sketch` | 預設草圖模式          | `false` |

> **注意：** D2 渲染需要在您的機器上安裝 `d2` CLI。如果未找到，程式碼區塊將顯示為純文字。請參閱 [D2 安裝指南](https://d2lang.com/tour/install/) 了解安裝說明。D2 在 VS Code for the Web 中不可用。

## TikZ

Markdown Preview Enhanced 支援透過 `tikz` 圍欄程式碼區塊渲染 [TikZ](https://tikz.dev/) 圖表。

- 在 Node.js（桌面版 VS Code）中：使用 [node-tikzjax](https://github.com/prinsss/node-tikzjax) 在伺服端將 TikZ 渲染為 SVG，並帶有快取。
- 在 Web（VS Code Web 擴充功能）和 HTML 匯出中：回退到透過 [tikzjax.com](https://tikzjax.com) 進行客戶端渲染。
- 如果程式碼中沒有 `\begin{document}...\end{document}`，將自動新增。
- 自動載入基礎 TeX 套件：`amsmath`、`amssymb`、`amsfonts`、`amstext`、`array`。
- 自動偵測並載入專用套件：`tikz-cd`（用於 `\begin{tikzcd}`）、`pgfplots`（用於 `\begin{axis}`）、`circuitikz`（用於 `\begin{circuitikz}`）、`chemfig`（用於 `\chemfig`）、`tikz-3dplot`（用於 `\tdplotsetmaincoords`）。

圍欄資訊字串中支援的每個程式碼區塊選項：

| 選項                                | 描述                          | 可接受的值       |
| ----------------------------------- | ----------------------------- | ---------------- |
| `texPackages` / `tex_packages`      | 額外載入的 TeX 套件           | 逗號分隔清單     |
| `tikzLibraries` / `tikz_libraries`  | 載入的 TikZ 庫                | 逗號分隔清單     |
| `addToPreamble` / `add_to_preamble` | 新增到前言的自訂 LaTeX 程式碼 | LaTeX 字串       |
| `showConsole` / `show_console`      | 顯示控制台輸出                | `true` / `false` |
| `embedFontCss` / `embed_font_css`   | 嵌入字型 CSS                  | `true` / `false` |
| `fontCssUrl` / `font_css_url`       | 自訂字型 CSS URL              | URL 字串         |

> **注意：** TikZ 渲染在客戶端渲染（tikzjax.com）時需要網路存取。使用 node-tikzjax 的伺服端渲染在初始設定後可離線工作。

## WebSequenceDiagrams

Markdown Preview Enhanced 支援透過 `wsd` 圍欄程式碼區塊渲染 [WebSequenceDiagrams](https://www.websequencediagrams.com/) 圖表。

- `wsd` 程式碼區塊中的內容將會被 [WebSequenceDiagrams](https://www.websequencediagrams.com/) 渲染。
- 屬性 `style` 選擇圖像的外觀：`default`、`modern-blue` 或 `napkin`，例如 `wsd {style="napkin"}`。
- 設定 `webSequenceDiagramsApiKey` 和 `webSequenceDiagramsServer` 可以在[插件設置](zh-tw/usages.md?id=插件設置)中找到。繪製寬圖時需要 API 金鑰。

> **注意：** WebSequenceDiagrams 渲染需要網路存取 websequencediagrams.com。

## Vega 和 Vega-lite

Markdown Preview Enhanced 支持 [vega](https://vega.github.io/vega/) 以及 [vega-lite](https://vega.github.io/vega-lite/) 的**靜態**圖像。

- `vega` 代碼塊中的內容將會被 [vega](https://vega.github.io/vega/) 渲染。
- `vega-lite` 代碼塊中的內容將會被 [vega-lite](https://vega.github.io/vega-lite/) 渲染。
- `JSON` 以及 `YAML` 的輸入是支持的。
- 添加 `{interactive=true}` 讓讀者在預覽和幻燈片中與圖像互動。

![screen shot 2017-07-28 at 7 59 58 am](https://user-images.githubusercontent.com/1908863/28718265-d023e1c2-736a-11e7-8678-a29704f3a23c.png)

你也可以 [@import](zh-tw/file-imports.md) 一個 `JSON` 或者 `YAML` 文件作為 `vega` 圖像，例如：

```markdown
@import "your_vega_source.json" {as="vega"}
@import "your_vega_lite_source.json" {as="vega-lite"}
```

## Kroki

Markdown Preview Enhanced 支持 [Kroki](https://kroki.io/)，它支援不同種類的圖表。只需在程式碼區塊的屬性中設置 `kroki=true` 或 `kroki=DIAGRAM_TYPE` 即可啟用它。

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

`csv` 表示法的程式碼區塊將被渲染為表格。第一行是表頭。

````markdown
```csv
name,city,note
Ali,Lahore,"big, busy"
Sara,Karachi,42
```
````

- 如果值中包含逗號，請用雙引號將它包裹起來。
- 分隔符會被自動檢測，因此使用 `;` 分隔的資料也可以。
- 儲存格以純文字顯示：儲存格中的 HTML 或 Markdown 不會被渲染。
- 如果 CSV 無法解析（例如引號未閉合），將顯示錯誤訊息而不是表格。

要將 `.csv` 檔案渲染為表格，請改用 [@import](zh-tw/file-imports.md)。

## 屬性

如果你只是想要顯示代碼塊而不想畫圖，則只要在後面添加 `{code_block=true}` 即可：

    ```mermaid {code_block=true}
    // 你的 mermaid 代碼
    ```

每個圖像都接受這些屬性：

| Attribute        | Description                              |
| ---------------- | ---------------------------------------- |
| `code_block`     | `true` 顯示原始碼而不是圖像。            |
| `hide`           | `true` 隱藏原始碼；只顯示圖像。          |
| `output_first`   | `true` 把圖像放在原始碼之前。            |
| `class`, `id`    | 會被寫到圖像周圍的元素上。               |
| `align`, `width` | 和其他屬性一樣，被寫到圖像周圍的元素上。 |

例如：

    ```puml {align="center"}
    a->b
    ```

將會把 puml 的圖像放在中間。

## 導出中的圖像

HTML 導出、[Chrome (Puppeteer) 導出](zh-tw/puppeteer.md)和[獨立 wiki](zh-tw/serve-and-wiki.md)會繪製每一種圖像。

在 [pandoc](zh-tw/pandoc.md) 導出和 [GFM Markdown](zh-tw/markdown.md) 導出中，由頁面中的腳本繪製的圖像會被存成 PNG 圖片：`mermaid`、`pele`、`wavedrom`、`puml` 和 `plantuml`、`viz` 和 `dot`、`vega`、`vega-lite`。`d2`、`tikz`、`bitfield`、`wsd`、`csv` 和 Kroki 則保持為程式碼區塊。

圖片會被存到 front matter 中 `markdown:` 區塊的 `image_dir` 資料夾，或者存到插件設置中定義的 `imageFolderPath`。你可以透過聲明 `{filename="your_file_name.png"}` 來控制導出圖片的檔案名稱。

例如：

    ```mermaid {filename="my_mermaid.png"}
    ...
    ```

> `mermaid` 和 `wavedrom` 由 [`@mermaid-js/mermaid-cli`](https://github.com/mermaid-js/mermaid-cli) 和 [`wavedrom-cli`](https://github.com/wavedrom/cli) 繪製，它們透過 `npx` 執行，並在第一次導出時下載。
>
> [eBook](zh-tw/ebook.md) 導出沒有腳本：那裡缺少 `mermaid`、`pele`、`wavedrom` 和互動的 Vega 圖像，而 PlantUML、GraphViz 和靜態的 Vega 圖像會被繪製。

[➔ TOC](zh-tw/toc.md)
