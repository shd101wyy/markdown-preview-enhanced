# 图表

**Markdown Preview Enhanced** 支持渲染 `flow charts`、`sequence diagrams`、`mermaid`、`pele`、`PlantUML`、`WaveDrom`、`Bitfield`、`GraphViz`、`Vega & Vega-lite`、`D2`、`TikZ`、`WebSequenceDiagrams` 和 `Kroki` 图表。
你也可以通过使用 [Code Chunk](zh-cn/code-chunk.md) 来渲染 `Python Matplotlib`、`Plotly` 以及其他各种图形和图表。

图表写在一个围栏代码块中，由代码块的语言标明它的种类。语言后面花括号中的[属性](#属性)会改变图表的绘制方式。图表在导出中的呈现方式在本页末尾说明。

## Mermaid

Markdown Preview Enhanced 使用 [mermaid](https://github.com/knsv/mermaid) 来渲染流程图、时序图、类图、状态图、甘特图等等。

- `mermaid` 代码块中的内容将会由 [mermaid](https://github.com/knsv/mermaid) 渲染。
- 查看 [mermaid 文档](https://mermaid.js.org/intro/) 了解更多关于这些图表以及如何创建它们的信息。
  ![screen shot 2017-06-05 at 8 04 58 pm](https://cloud.githubusercontent.com/assets/1908863/26809423/42afb410-4a2a-11e7-8a18-57e7c67caa9f.png)

图表的主题来自设置 `mermaidTheme`：`default`、`dark`、`forest`、`neutral` 或 `null`。

要修改更多选项，可以在 [config.js](zh-cn/config.md) 脚本中添加一个 `mermaidConfig` 对象。它会被传给 `mermaid.initialize`，其中的 `theme` 优先于设置 `mermaidTheme`：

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

此外，你可以在 head.html 中注册图标 logo（通过 `Markdown Preview Enhanced: Customize Preview Html Head (Global)` 或 `(Workspace)` 命令打开）。只有设置 `enablePreviewScripts` 开启时脚本才会运行：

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

`pele` 代码块使用与 Mermaid 相同的语法，但由 [pele](https://pele.run) 而不是 mermaid.js 绘制。Pele 是一个小巧、快速的 Mermaid 语法渲染器；它支持 Mermaid 拥有的每一种图表类型。

````markdown
```pele
flowchart LR
  A[Write] --> B[Preview] --> C[Export]
```
````

- 图表与页面的其余部分一起即时绘制，并且从页面取色（浅色或深色）。
- 冒号围栏（`:::pele`）和导入（`@import "diagram.pele"`，参见[文件引用](zh-cn/file-imports.md)）也可以使用。
- `{code_block=true}` 显示源代码而不是图表。
- 在预览样式中设置的 `--pele-*` 变量可以改变图表的样式，例如在 [style.less](zh-cn/customize-css.md) 中：

```less
:root {
  --pele-accent: #e0820c;
  --pele-border: #e0820c;
}
```

- 无法绘制的图表会以文字形式显示它的错误，并指出出错的行。

Pele 可用于预览、[crossnote 服务器和独立 wiki](zh-cn/serve-and-wiki.md)、幻灯片、HTML 导出和 Chrome PDF 导出。在 pandoc 和 Markdown 导出中它会变成图片。

## PlantUML

Markdown Preview Enhanced 使用 [PlantUML](https://plantuml.com/) 来创建多种图表。

- `puml` 或者 `plantuml` 代码块中的内容将会被 [PlantUML](https://plantuml.com/) 渲染。
- 你可以安装 [Graphviz](https://www.graphviz.org/)（非必需）来生成所有类型的图表。
- 扩展不附带 `plantuml.jar`。你可以把 `plantumlJarPath` 设置为 `plantuml.jar` 的路径（[下载](https://plantuml.com/download)），这需要安装 **Java**；或者把 `plantumlServer` 设置为一个 PlantUML 服务器，例如 `https://kroki.io/plantuml/svg/`。VS Code for the Web 只能使用服务器。

![screen shot 2017-06-05 at 8 05 55 pm](https://cloud.githubusercontent.com/assets/1908863/26809436/65414084-4a2a-11e7-91ee-7b03b0496513.png)

如果代码中 `@start...` 没有被找到，那么 `@startuml ... @enduml` 将会被自动添加。

## WaveDrom

Markdown Preview Enhanced 使用 [WaveDrom](https://wavedrom.com/) 来渲染 digital timing diagram（数字时序图）。

- `wavedrom` 代码块中的内容将会被 [WaveDrom](https://github.com/drom/wavedrom) 渲染。

![screen shot 2017-06-05 at 8 07 30 pm](https://cloud.githubusercontent.com/assets/1908863/26809462/9dc3eb96-4a2a-11e7-90e7-ad6bcb8dbdb1.png)

支持 [Bitfield](https://github.com/wavedrom/bitfield) 图表。请使用 `bitfield` 或 `bit-field` 作为语言标识符。

## GraphViz

Markdown Preview Enhanced 使用 [Viz.js](https://github.com/mdaines/viz.js) 来渲染 [dot 语言](https://tinyurl.com/kjoouup) 图表。

- `viz` 或者 `dot` 代码块中的内容将会被 [Viz.js](https://github.com/mdaines/viz.js) 渲染。
- 你可以通过 `{engine="..."}` 来选择不同的渲染引擎。支持 `circo`、`dot`、`neato`、`osage` 或 `twopi` 引擎。默认引擎是 `dot`。

![screen shot 2018-03-18 at 3 18 17 pm](https://user-images.githubusercontent.com/1908863/37570596-a565306e-2abf-11e8-8904-d73306f675ec.png)

## D2

Markdown Preview Enhanced 使用 [D2](https://d2lang.com/) 来渲染图表。D2 是一种声明式图表语言，可以将文本转换为图表。

- [D2](https://d2lang.com/) 必须已安装并位于你的 `PATH` 环境变量中（或通过设置中的 `d2Path` 配置）。
- `d2` 代码块中的内容将会被 [D2](https://d2lang.com/) 渲染。
- 查看 [D2 文档](https://d2lang.com/tour/intro/) 了解完整的语法参考。

你可以为每个代码块覆盖布局引擎、主题和草图样式：
![d2-test](https://github.com/user-attachments/assets/809cc0e7-e7a0-4637-9a4d-3992edab725d)

| 属性     | 描述                                                            | 默认值  |
| -------- | --------------------------------------------------------------- | ------- |
| `layout` | 布局引擎：`dagre`、`elk`、`tala`                                | `dagre` |
| `theme`  | 主题 ID 编号（参见 [D2 主题](https://d2lang.com/tour/themes/)） | `0`     |
| `sketch` | 以手绘/草图风格渲染                                             | `false` |

全局默认值可以在[插件设置](zh-cn/usages.md?id=插件设置)中配置：

| 设置       | 描述                  | 默认值  |
| ---------- | --------------------- | ------- |
| `d2Path`   | `d2` 可执行文件的路径 | `d2`    |
| `d2Layout` | 默认布局引擎          | `dagre` |
| `d2Theme`  | 默认主题 ID           | `0`     |
| `d2Sketch` | 默认草图模式          | `false` |

> **注意：** D2 渲染需要在你的机器上安装 `d2` CLI。如果未找到，代码块将显示为纯文本。请参阅 [D2 安装指南](https://d2lang.com/tour/install/) 了解安装说明。D2 在 VS Code for the Web 中不可用。

## TikZ

Markdown Preview Enhanced 支持通过 `tikz` 围栏代码块渲染 [TikZ](https://tikz.dev/) 图表。

- 在 Node.js（桌面版 VS Code）中：使用 [node-tikzjax](https://github.com/prinsss/node-tikzjax) 在服务端将 TikZ 渲染为 SVG，并带有缓存。
- 在 Web（VS Code Web 扩展）和 HTML 导出中：回退到通过 [tikzjax.com](https://tikzjax.com) 进行客户端渲染。
- 如果代码中没有 `\begin{document}...\end{document}`，将自动添加。
- 自动加载基础 TeX 包：`amsmath`、`amssymb`、`amsfonts`、`amstext`、`array`。
- 自动检测并加载专用包：`tikz-cd`（用于 `\begin{tikzcd}`）、`pgfplots`（用于 `\begin{axis}`）、`circuitikz`（用于 `\begin{circuitikz}`）、`chemfig`（用于 `\chemfig`）、`tikz-3dplot`（用于 `\tdplotsetmaincoords`）。

围栏信息字符串中支持的每个代码块的选项：

| 选项                                | 描述                            | 可接受的值       |
| ----------------------------------- | ------------------------------- | ---------------- |
| `texPackages` / `tex_packages`      | 额外加载的 TeX 包               | 逗号分隔列表     |
| `tikzLibraries` / `tikz_libraries`  | 加载的 TikZ 库                  | 逗号分隔列表     |
| `addToPreamble` / `add_to_preamble` | 添加到导言区的自定义 LaTeX 代码 | LaTeX 字符串     |
| `showConsole` / `show_console`      | 显示控制台输出                  | `true` / `false` |
| `embedFontCss` / `embed_font_css`   | 嵌入字体 CSS                    | `true` / `false` |
| `fontCssUrl` / `font_css_url`       | 自定义字体 CSS URL              | URL 字符串       |

> **注意：** TikZ 渲染在客户端渲染（tikzjax.com）时需要网络访问。使用 node-tikzjax 的服务端渲染在初始设置后可离线工作。

## WebSequenceDiagrams

Markdown Preview Enhanced 支持通过 `wsd` 围栏代码块渲染 [WebSequenceDiagrams](https://www.websequencediagrams.com/) 图表。

- `wsd` 代码块中的内容将会被 [WebSequenceDiagrams](https://www.websequencediagrams.com/) 渲染。
- 属性 `style` 选择图表的外观：`default`、`modern-blue` 或 `napkin`，例如 `wsd {style="napkin"}`。
- 设置 `webSequenceDiagramsApiKey` 和 `webSequenceDiagramsServer` 可以在[插件设置](zh-cn/usages.md?id=插件设置)中找到。绘制较宽的图表需要 API 密钥。

> **注意：** WebSequenceDiagrams 渲染需要网络访问 websequencediagrams.com。

## Vega 和 Vega-lite

Markdown Preview Enhanced 支持 [vega](https://vega.github.io/vega/) 以及 [vega-lite](https://vega.github.io/vega-lite/) 的**静态**图表。

- `vega` 代码块中的内容将会被 [vega](https://vega.github.io/vega/) 渲染。
- `vega-lite` 代码块中的内容将会被 [vega-lite](https://vega.github.io/vega-lite/) 渲染。
- `JSON` 以及 `YAML` 的输入是支持的。
- 添加 `{interactive=true}` 让读者在预览和幻灯片中与图表交互。

![screen shot 2017-07-28 at 7 59 58 am](https://user-images.githubusercontent.com/1908863/28718265-d023e1c2-736a-11e7-8678-a29704f3a23c.png)

你也可以 [@import](zh-cn/file-imports.md) 一个 `JSON` 或者 `YAML` 文件作为 `vega` 图表，例如：

```markdown
@import "your_vega_source.json" {as="vega"}
@import "your_vega_lite_source.json" {as="vega-lite"}
```

## Kroki

Markdown Preview Enhanced 支持 [Kroki](https://kroki.io/)，它支持不同类型的图表。只需在代码块属性中设置 `kroki=true` 或 `kroki=DIAGRAM_TYPE` 即可启用它。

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

`csv` 表示法的代码块将被渲染为表格。第一行是表头。

````markdown
```csv
name,city,note
Ali,Lahore,"big, busy"
Sara,Karachi,42
```
````

- 如果值中包含逗号，请用双引号将它包裹起来。
- 分隔符会被自动检测，因此使用 `;` 分隔的数据也可以。
- 单元格以纯文本显示：单元格中的 HTML 或 Markdown 不会被渲染。
- 如果 CSV 无法解析（例如引号未闭合），将显示错误信息而不是表格。

要将 `.csv` 文件渲染为表格，请改用 [@import](zh-cn/file-imports.md)。

## 属性

如果你只是想要显示代码块而不想画图，则只要像下面这样添加 `{code_block=true}` 即可：

    ```mermaid {code_block=true}
    // 你的 mermaid 代码
    ```

每个图表都可以接受这些属性：

| 属性             | 描述                                       |
| ---------------- | ------------------------------------------ |
| `code_block`     | `true` 显示源代码而不是图表。              |
| `hide`           | `true` 隐藏源代码，只显示图表。            |
| `output_first`   | `true` 把图表放在源代码之前。              |
| `class`, `id`    | 会被写到图表外围的元素上。                 |
| `align`, `width` | 和其他属性一样，会被写到图表外围的元素上。 |

例如：

    ```puml {align="center"}
    a->b
    ```

将会把 puml 的图表放在预览的中间。

## 导出中的图表

HTML 导出、[Chrome (Puppeteer) 导出](zh-cn/puppeteer.md)和[独立 wiki](zh-cn/serve-and-wiki.md)会绘制每一个图表。

在 [pandoc](zh-cn/pandoc.md) 导出和 [GFM Markdown](zh-cn/markdown.md) 导出中，由脚本在页面中绘制的图表会被保存为 PNG 图片：`mermaid`、`pele`、`wavedrom`、`puml` 和 `plantuml`、`viz` 和 `dot`、`vega`、`vega-lite`。`d2`、`tikz`、`bitfield`、`wsd`、`csv` 和 Kroki 在其中保持为代码块。

图片会被保存到 front matter 中 `markdown:` 块的 `image_dir` 文件夹，或者保存到插件设置中定义的 `imageFolderPath`。你可以通过声明 `{filename="your_file_name.png"}` 来控制导出图片的文件名。

例如：

    ```mermaid {filename="my_mermaid.png"}
    ...
    ```

> `mermaid` 和 `wavedrom` 由 [`@mermaid-js/mermaid-cli`](https://github.com/mermaid-js/mermaid-cli) 和 [`wavedrom-cli`](https://github.com/wavedrom/cli) 绘制，它们通过 `npx` 运行，并在第一次导出时下载。
>
> [eBook](zh-cn/ebook.md) 导出没有脚本：`mermaid`、`pele`、`wavedrom` 和交互式 Vega 图表在其中缺失，而 PlantUML、GraphViz 和静态 Vega 图表会被绘制。

[➔ TOC](zh-cn/toc.md)
