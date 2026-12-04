# Diyagramlar

**Markdown Preview Enhanced**, `flow charts`, `sequence diagrams`, `mermaid`, `pele`, `PlantUML`, `WaveDrom`, `Bitfield`, `GraphViz`, `Vega & Vega-lite`, `D2`, `TikZ`, `WebSequenceDiagrams` ve `Kroki` diyagramlarını işlemeyi destekler.
[Code Chunk](code-chunk.md) kullanarak `Python Matplotlib`, `Plotly` ve daha birçok grafik ve diyagram türünü de işleyebilirsiniz.

Bir diyagram, kendi dilini ad olarak taşıyan çitli bir kod bloğunda yazılır. Dilden sonra gelen, süslü parantez içindeki [öznitelikler](#Öznitelikler) diyagramın nasıl çizileceğini değiştirir. Bir diyagramın bir dışa aktarmada nasıl göründüğü bu sayfanın sonunda anlatılır.

## Mermaid

Markdown Preview Enhanced, akış şemalarını, sıra diyagramlarını, sınıf diyagramlarını, durum diyagramlarını, gantt şemalarını ve daha fazlasını işlemek için [mermaid](https://github.com/knsv/mermaid) kullanır.

- `mermaid` notasyonlu kod bloğu [mermaid](https://github.com/knsv/mermaid) tarafından işlenecektir.
- Diyagramlar ve bunların nasıl oluşturulacağı hakkında daha fazla bilgi için [mermaid belgesine](https://mermaid.js.org/intro/) bakın
  ![screen shot 2017-06-05 at 8 04 58 pm](https://cloud.githubusercontent.com/assets/1908863/26809423/42afb410-4a2a-11e7-8a18-57e7c67caa9f.png)

Diyagramların teması `mermaidTheme` ayarından gelir: `default`, `dark`, `forest`, `neutral` veya `null`.

Daha fazlasını değiştirmek için [config.js](config.md) betiğine bir `mermaidConfig` nesnesi ekleyin. Bu nesne `mermaid.initialize`'e verilir ve içindeki bir `theme`, `mermaidTheme` ayarından önce gelir:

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

Ayrıca head.html'e (`Markdown Preview Enhanced: Customize Preview Html Head (Global)` veya `(Workspace)` komutuyla açılır) simge logolarını kaydedebilirsiniz. Betik yalnızca `enablePreviewScripts` ayarı açıkken çalışır:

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

Bir `pele` kod bloğu aynı Mermaid sözdizimini taşır, ancak mermaid.js yerine [pele](https://pele.run) tarafından çizilir. Pele, küçük ve hızlı bir Mermaid sözdizimi işleyicisidir; Mermaid'in sahip olduğu her diyagram türünü destekler.

````markdown
```pele
flowchart LR
  A[Write] --> B[Preview] --> C[Export]
```
````

- Bir diyagram, sayfanın geri kalanıyla birlikte tek seferde çizilir ve renklerini sayfadan alır; açık ya da koyu.
- Bir iki nokta çiti (`:::pele`) ve bir içe aktarma (`@import "diagram.pele"`, [Dosya İçe Aktarma](file-imports.md) sayfasına bakın) da çalışır.
- `{code_block=true}`, diyagram yerine kaynağı gösterir.
- Önizlemenin stilinde ayarlanan bir `--pele-*` değişkeni diyagramları yeniden stillendirir; örneğin [style.less](customize-css.md) içinde:

```less
:root {
  --pele-accent: #e0820c;
  --pele-border: #e0820c;
}
```

- Çizilemeyen bir diyagram, hatasını satırı belirterek metin olarak gösterir.

Pele; önizlemede, [crossnote sunucusunda ve bağımsız wiki'de](serve-and-wiki.md), sunumlarda, HTML dışa aktarmasında ve Chrome PDF dışa aktarmasında çalışır. pandoc ve Markdown dışa aktarmalarında bir görsele dönüşür.

## PlantUML

Markdown Preview Enhanced, birçok grafik türü oluşturmak için [PlantUML](https://plantuml.com/) kullanır.

- `puml` veya `plantuml` notasyonlu kod bloğu [PlantUML](https://plantuml.com/) tarafından işlenecektir.
- Tüm diyagram türlerini oluşturmak için [Graphviz](https://www.graphviz.org/) kurabilirsiniz (zorunlu değil).
- Uzantıyla birlikte bir `plantuml.jar` gelmez. Ya `plantumlJarPath` değerini `plantuml.jar` dosyasının yoluna ayarlayın ([indirme](https://plantuml.com/download)); bunun için **Java** gerekir — ya da `plantumlServer` değerini bir PlantUML sunucusuna ayarlayın, örneğin `https://kroki.io/plantuml/svg/`. VS Code for the Web yalnızca sunucuyu kullanabilir.

![screen shot 2017-06-05 at 8 05 55 pm](https://cloud.githubusercontent.com/assets/1908863/26809436/65414084-4a2a-11e7-91ee-7b03b0496513.png)

`@start...` bulunamazsa, otomatik olarak `@startuml ... @enduml` eklenecektir.

## WaveDrom

Markdown Preview Enhanced, dijital zamanlama diyagramları oluşturmak için [WaveDrom](https://wavedrom.com/) kullanır.

- `wavedrom` notasyonlu kod bloğu [WaveDrom](https://github.com/drom/wavedrom) tarafından işlenecektir.

![screen shot 2017-06-05 at 8 07 30 pm](https://cloud.githubusercontent.com/assets/1908863/26809462/9dc3eb96-4a2a-11e7-90e7-ad6bcb8dbdb1.png)

[Bitfield](https://github.com/wavedrom/bitfield) diyagramları da desteklenmektedir. Dil tanımlayıcısı olarak `bitfield` veya `bit-field` kullanın.

## GraphViz

Markdown Preview Enhanced, [dot dili](https://tinyurl.com/kjoouup) diyagramlarını işlemek için [Viz.js](https://github.com/mdaines/viz.js) kullanır.

- `viz` veya `dot` notasyonlu kod bloğu [Viz.js](https://github.com/mdaines/viz.js) tarafından işlenecektir.
- `{engine="..."}` belirterek farklı motorlar seçebilirsiniz. Desteklenen motorlar: `circo`, `dot`, `neato`, `osage` veya `twopi`. Varsayılan motor `dot`'tur.

![screen shot 2018-03-18 at 3 18 17 pm](https://user-images.githubusercontent.com/1908863/37570596-a565306e-2abf-11e8-8904-d73306f675ec.png)

## D2

Markdown Preview Enhanced, diyagramları işlemek için [D2](https://d2lang.com/) kullanır. D2, metni diyagramlara dönüştüren bildirimsel bir diyagramlama dilidir.

- [D2](https://d2lang.com/) kurulu olmalı ve `PATH`'inizde bulunmalıdır (veya ayarlarda `d2Path` ile yapılandırılabilir).
- `d2` notasyonlu kod bloğu [D2](https://d2lang.com/) tarafından işlenecektir.
- Tam söz dizimi referansı için [D2 belgelerine](https://d2lang.com/tour/intro/) bakın.

Her kod bloğu için düzen motorunu, temayı ve çizim stilini geçersiz kılabilirsiniz:
![d2-test](https://github.com/user-attachments/assets/809cc0e7-e7a0-4637-9a4d-3992edab725d)

| Öznitelik | Açıklama                                                                  | Varsayılan |
| --------- | ------------------------------------------------------------------------- | ---------- |
| `layout`  | Düzen motoru: `dagre`, `elk`, `tala`                                      | `dagre`    |
| `theme`   | Tema ID numarası ([D2 temaları](https://d2lang.com/tour/themes/)na bakın) | `0`        |
| `sketch`  | Elle çizilmiş / karakalem stilinde işleme                                 | `false`    |

Genel varsayılanlar [paket ayarlarında](usages.md?id=paket-ayarları) yapılandırılabilir:

| Ayar       | Açıklama                           | Varsayılan |
| ---------- | ---------------------------------- | ---------- |
| `d2Path`   | `d2` yürütülebilir dosyasının yolu | `d2`       |
| `d2Layout` | Varsayılan düzen motoru            | `dagre`    |
| `d2Theme`  | Varsayılan tema ID'si              | `0`        |
| `d2Sketch` | Varsayılan karakalem modu          | `false`    |

> **Not:** D2 işleme, makinenizde `d2` CLI'nin kurulu olmasını gerektirir. Bulunamazsa, kod bloğu düz metin olarak görüntülenecektir. Kurulum talimatları için [D2 kurulum kılavuzuna](https://d2lang.com/tour/install/) bakın. D2, VS Code for the Web'de kullanılamaz.

## TikZ

Markdown Preview Enhanced, `tikz` çitli kod blokları aracılığıyla [TikZ](https://tikz.dev/) diyagramlarının işlenmesini destekler.

- Node.js'de (masaüstü VS Code): [node-tikzjax](https://github.com/prinsss/node-tikzjax) kullanarak TikZ'yi sunucu tarafında SVG'ye dönüştürür ve önbelleğe alır.
- Web'de (VS Code web uzantısı) ve HTML dışa aktarmada: [tikzjax.com](https://tikzjax.com) aracılığıyla istemci tarafı işlemeye geri döner.
- Kodda `\begin{document}...\end{document}` yoksa otomatik olarak eklenir.
- Temel TeX paketlerini otomatik yükler: `amsmath`, `amssymb`, `amsfonts`, `amstext`, `array`.
- Özel paketleri otomatik algılar ve yükler: `tikz-cd` (`\begin{tikzcd}` için), `pgfplots` (`\begin{axis}` için), `circuitikz` (`\begin{circuitikz}` için), `chemfig` (`\chemfig` için), `tikz-3dplot` (`\tdplotsetmaincoords` için).

Çit bilgi dizesinde desteklenen blok başına seçenekler:

| Seçenek                             | Açıklama                            | Kabul edilen değerler   |
| ----------------------------------- | ----------------------------------- | ----------------------- |
| `texPackages` / `tex_packages`      | Yüklenecek ek TeX paketleri         | Virgülle ayrılmış liste |
| `tikzLibraries` / `tikz_libraries`  | Yüklenecek TikZ kütüphaneleri       | Virgülle ayrılmış liste |
| `addToPreamble` / `add_to_preamble` | Ön bölüme eklenecek özel LaTeX kodu | LaTeX dizesi            |
| `showConsole` / `show_console`      | Konsol çıktısını göster             | `true` / `false`        |
| `embedFontCss` / `embed_font_css`   | Yazı tipi CSS'ini göm               | `true` / `false`        |
| `fontCssUrl` / `font_css_url`       | Özel yazı tipi CSS URL'si           | URL dizesi              |

> **Not:** TikZ işleme, istemci tarafı işleme (tikzjax.com) için ağ erişimi gerektirir. node-tikzjax ile sunucu tarafı işleme, ilk kurulumdan sonra çevrimdışı çalışır.

## WebSequenceDiagrams

Markdown Preview Enhanced, `wsd` çitli kod blokları aracılığıyla [WebSequenceDiagrams](https://www.websequencediagrams.com/) işlenmesini destekler.

- `wsd` notasyonlu kod bloğu [WebSequenceDiagrams](https://www.websequencediagrams.com/) tarafından işlenecektir.
- `style` özniteliği diyagramın görünümünü seçer: `default`, `modern-blue` veya `napkin`; örneğin `wsd {style="napkin"}`.
- `webSequenceDiagramsApiKey` ve `webSequenceDiagramsServer` ayarları [paket ayarlarında](usages.md?id=paket-ayarları) bulunur. Geniş diyagramlar için bir API anahtarı gerekir.

> **Not:** WebSequenceDiagrams işleme, websequencediagrams.com'a ağ erişimi gerektirir.

## Vega ve Vega-lite

Markdown Preview Enhanced, [vega](https://vega.github.io/vega/) ve [vega-lite](https://vega.github.io/vega-lite/) **statik** diyagramlarını destekler.

- `vega` notasyonlu kod bloğu [vega](https://vega.github.io/vega/) tarafından işlenecektir.
- `vega-lite` notasyonlu kod bloğu [vega-lite](https://vega.github.io/vega-lite/) tarafından işlenecektir.
- Hem `JSON` hem de `YAML` girişleri desteklenmektedir.
- Okuyucunun önizlemede ve sunumlarda diyagramla etkileşim kurması için `{interactive=true}` ekleyin.

![screen shot 2017-07-28 at 7 59 58 am](https://user-images.githubusercontent.com/1908863/28718265-d023e1c2-736a-11e7-8678-a29704f3a23c.png)

Ayrıca `JSON` veya `YAML` dosyalarını `vega` diyagramı olarak [@import](file-imports.md) ile içe aktarabilirsiniz, örneğin:

```markdown
@import "your_vega_source.json" {as="vega"}
@import "your_vega_lite_source.json" {as="vega-lite"}
```

## Kroki

Markdown Preview Enhanced, farklı diyagram türlerini destekleyen [Kroki](https://kroki.io/)'yi destekler. Etkinleştirmek için kod bloğu özniteliklerinde `kroki=true` veya `kroki=DIAGRAM_TYPE` ayarlayın.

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

`csv` notasyonlu kod bloğu tablo olarak işlenecektir. İlk satır başlık satırıdır.

````markdown
```csv
name,city,note
Ali,Lahore,"big, busy"
Sara,Karachi,42
```
````

- Bir değer virgül içeriyorsa çift tırnak içine alın.
- Sınırlayıcı otomatik olarak algılanır, bu yüzden `;` ile ayrılmış veriler de çalışır.
- Hücreler düz metin olarak gösterilir: hücre içindeki HTML veya Markdown işlenmez.
- CSV ayrıştırılamazsa, örneğin kapatılmamış bir tırnak nedeniyle, tablo yerine hata gösterilir.

Bir `.csv` dosyasını tablo olarak işlemek için bunun yerine [@import](file-imports.md) kullanın.

## Öznitelikler

Grafikleri işlemek yerine yalnızca kod bloğunu göstermek istiyorsanız, aşağıdaki gibi `{code_block=true}` ekleyebilirsiniz:

    ```mermaid {code_block=true}
    // mermaid kodunuz buraya
    ```

Her diyagram şu öznitelikleri alır:

| Öznitelik        | Açıklama                                                      |
| ---------------- | ------------------------------------------------------------- |
| `code_block`     | `true`, diyagram yerine kaynağı gösterir.                     |
| `hide`           | `true` kaynağı gizler; yalnızca diyagram gösterilir.          |
| `output_first`   | `true` diyagramı kaynağın önüne koyar.                        |
| `class`, `id`    | Diyagramı çevreleyen öğeye yazılır.                           |
| `align`, `width` | Diğer her öznitelik gibi, diyagramı çevreleyen öğeye yazılır. |

Örneğin:

    ```puml {align="center"}
    a->b
    ```

puml diyagramını önizlemede ortaya hizalayacaktır.

## Dışa aktarmalarda diyagramlar

HTML dışa aktarması, [Chrome (Puppeteer) dışa aktarması](puppeteer.md) ve [bağımsız wiki](serve-and-wiki.md) her diyagramı çizer.

[pandoc](pandoc.md) dışa aktarmasında ve [GFM Markdown](markdown.md) dışa aktarmasında, bir betiğin sayfada çizdiği diyagramlar PNG görsel olarak kaydedilir: `mermaid`, `pele`, `wavedrom`, `puml` ve `plantuml`, `viz` ve `dot`, `vega`, `vega-lite`. `d2`, `tikz`, `bitfield`, `wsd`, `csv` ve Kroki orada kod bloğu olarak kalır.

Görseller, front matter'ın `markdown:` bloğunun `image_dir` klasörüne veya paket ayarlarında tanımlanan `imageFolderPath` dizinine kaydedilir. Dışa aktarılan görsel dosyasının adını `{filename="your_file_name.png"}` bildirerek kontrol edebilirsiniz.

Örneğin:

    ```mermaid {filename="my_mermaid.png"}
    ...
    ```

> `mermaid` ve `wavedrom`; `npx` ile çalıştırılan ve ilk dışa aktarmada indirilen [`@mermaid-js/mermaid-cli`](https://github.com/mermaid-js/mermaid-cli) ve [`wavedrom-cli`](https://github.com/wavedrom/cli) tarafından çizilir.
>
> [eBook](ebook.md) dışa aktarmasının betikleri yoktur: orada `mermaid`, `pele`, `wavedrom` ve etkileşimli bir Vega diyagramı eksiktir; PlantUML, GraphViz ve statik bir Vega diyagramı ise çizilir.

[➔ TOC](toc.md)
