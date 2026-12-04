# Ayarlar

Uzantının tüm ayarları VS Code ayarıdır. `Preferences: Open Settings` komutunu çalıştırıp `@ext:shd101wyy.markdown-preview-enhanced` arayın ya da her ayarın `markdown-preview-enhanced.` ile başladığı `settings.json` dosyasını düzenleyin. Aşağıdaki tablolar bu öneki yazmaz.

Önizleme teması, kod bloğu teması ve sunum teması ayrıca [önizlemenin bağlam menüsünden](usages.md?id=Önizlemede) de değiştirilebilir.

## Önizleme

| Ayar                                            | Varsayılan                                                            | Açıklama                                                                                                                                                                                                         |
| ----------------------------------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `previewMode`                                   | `Single Preview`                                                      | `Single Preview`: tüm editörler için tek önizleme. `Multiple Previews`: her dosya için bir önizleme. `Previews Only`: Markdown dosyalarını önizleme olarak açar. Değişiklikten sonra VS Code'u yeniden başlatın. |
| `showPreviewTabTitlePrefix`                     | `true`                                                                | Bir önizleme sekmesinin başlığındaki `Preview` önekini gösterir.                                                                                                                                                 |
| `automaticallyShowPreviewOfMarkdownBeingEdited` | `false`                                                               | Dosya etkinleştiğinde, önizlemesi olmayan bir Markdown dosyası için yanda bir önizleme açar; önizlemesi olan bir dosyanın önizlemesini gösterir.                                                                 |
| `automaticallyShowPreviewInSidePanel`           | `false`                                                               | Yan Panelde (Side Panel) açtığınız her Markdown dosyasının önizlemesini gösterir.                                                                                                                                |
| `disableAutoPreviewForUriSchemes`               | `["vscode-notebook-cell"]`                                            | Bu URI şemalarından birine sahip belgeler otomatik önizleme tetiklemez.                                                                                                                                          |
| `disableAutoPreviewForFilePatterns`             | `[]`                                                                  | Otomatik önizleme tetiklemeyen dosya adları (`*` joker karakteriyle).                                                                                                                                            |
| `scrollSync`                                    | `true`                                                                | Önizlemeyi editörle, editörü önizlemeyle kaydırır.                                                                                                                                                               |
| `clickPreviewToRevealSource`                    | `false`                                                               | Önizlemede bir tıklama, editörü o metne kaydırır ve imleci oraya taşır; önizlemede metin seçmek, onu editörde de seçer. Değişiklikten sonra önizlemeyi yeniden açın.                                             |
| `highlightEditorSelectionInPreview`             | `true`                                                                | Editörde seçili metni önizlemede vurgular.                                                                                                                                                                       |
| `liveUpdate`                                    | `true`                                                                | Yazarken önizlemeyi işler. Kapalıyken önizleme, dosya kaydedildiğinde işlenir.                                                                                                                                   |
| `liveUpdateDebounceMs`                          | `300`                                                                 | Bir değişiklikten sonra önizleme işlenene kadar beklenecek süre, milisaniye cinsinden. `0` hemen işler.                                                                                                          |
| `previewTheme`                                  | `github-light.css`                                                    | Önizlemenin teması; örneğin `github-light.css`, `one-dark.css` veya `gothic.css`.                                                                                                                                |
| `previewColorScheme`                            | `selectedPreviewTheme`                                                | `selectedPreviewTheme`: her zaman `previewTheme`. `systemColorScheme`: önizlemenin açık ve koyu teması arasında sistemle birlikte geçiş yapar. `editorColorScheme`: aynısı, VS Code'un renk temasıyla.           |
| `codeBlockTheme`                                | `auto.css`                                                            | Kod bloklarının teması. `auto.css`, önizleme temasına uyanı seçer.                                                                                                                                               |
| `enablePreviewZenMode`                          | `true`                                                                | Önizlemenin içeriği olmayan her şeyi gizler: bir bloğun düğmeleri, önizlemenin içindeki editör, okuma süresi.                                                                                                    |
| `enablePreviewContextMenu`                      | `true`                                                                | Önizlemede uzantının kendi sağ tık menüsünü gösterir. Kapalıyken tarayıcının menüsü gösterilir.                                                                                                                  |
| `enablePreviewContextMenuAnimation`             | `true`                                                                | Sağ tık menüsünü yumuşak bir geçişle açar ve kapatır. Kapalıyken menü anında açılır ve kapanır.                                                                                                                  |
| `useVSCodeThemeForContextMenu`                  | `false`                                                               | Sağ tık menüsünü VS Code temasının renkleri ve yazı tipiyle çizer.                                                                                                                                               |
| `enableImageLightbox`                           | `true`                                                                | Bir görsel üzerinde tıklama, onu tüm önizleme üzerinde gösterir.                                                                                                                                                 |
| `mouseWheelZoom`                                | `true`                                                                | `Ctrl` (macOS'ta `Cmd`) basılı tutulurken önizlemeyi fare tekerleğiyle yakınlaştırır.                                                                                                                            |
| `alwaysShowBacklinksInPreview`                  | `false`                                                               | [Geri bağlantıları](backlinks-and-graph.md) her önizlemenin altında gösterir.                                                                                                                                    |
| `markdownFileExtensions`                        | `.md`, `.markdown`, `.mdown`, `.mkdn`, `.mkd`, `.rmd`, `.qmd`, `.mdx` | Markdown sayılan dosya uzantıları.                                                                                                                                                                               |
| `maxNoteFileSize`                               | `5242880`                                                             | Wikilink'ler, geri bağlantılar ve etiketler için dizine alınan en büyük dosya, bayt cinsinden. `0` sınırsız demektir.                                                                                            |
| `hideDefaultVSCodeMarkdownPreviewButtons`       | `true`                                                                | VS Code ile gelen Markdown önizlemesinin düğmelerini gizler. Değişiklikten sonra VS Code'u yeniden başlatın.                                                                                                     |

## Markdown

| Ayar                         | Varsayılan                                             | Açıklama                                                                                                                                                                                                |
| ---------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `markdownParser`             | `markdown-it`                                          | `markdown-it`: yerleşik ayrıştırıcı. `pandoc`: kurulu olması gereken [pandoc](pandoc.md?id=pandoc-ayrıştırıcısı) ile işler; VS Code for the Web'de yoktur. `markdown-yo`: deneysel, hızlı bir işleyici. |
| `breakOnSingleNewLine`       | `true`                                                 | GitHub'daki gibi, tek bir satır sonuyla satırı bitirir. Bu ayar olmadan tek bir satır sonu satırı kırmaz.                                                                                               |
| `enableLinkify`              | `true`                                                 | Metinde yazılmış bir adresi bağlantıya dönüştürür.                                                                                                                                                      |
| `enableTypographer`          | `false`                                                | `"` ve `--` karakterlerini tipografik tırnak ve tirelere dönüştürür.                                                                                                                                    |
| `enableEmojiSyntax`          | `true`                                                 | `:smile:` ve `:fa-car:` gibi Font Awesome simgeleri. `pandoc` ayrıştırıcısıyla çalışmaz.                                                                                                                |
| `enableExtendedTableSyntax`  | `false`                                                | Tablo hücrelerini birleştirir. [Genişletilmiş sözdizimi](markdown-basics.md?id=genişletilmiş-sözdizimi) sayfasına bakın.                                                                                |
| `enableCriticMarkupSyntax`   | `false`                                                | [CriticMarkup](https://criticmarkup.com/users-guide.php). `pandoc` ayrıştırıcısıyla çalışmaz.                                                                                                           |
| `frontMatterRenderingOption` | `none`                                                 | Front matter'ı önizlemede gösterir: `none`, `table`, `vertical table` veya `code block`.                                                                                                                |
| `enableHTML5Embed`           | `false`                                                | Bir ses veya video dosyasına giden bağlantıyı bir oynatıcıya dönüştürür.                                                                                                                                |
| `HTML5EmbedUseImageSyntax`   | `true`                                                 | Oynatıcı `![](...)` için de yazılır.                                                                                                                                                                    |
| `HTML5EmbedUseLinkSyntax`    | `false`                                                | Oynatıcı düz bir `[...](...)` bağlantısı için de yazılır.                                                                                                                                               |
| `HTML5EmbedIsAllowedHttp`    | `false`                                                | `http://` adresinden gelen bir dosyayı da gömer.                                                                                                                                                        |
| `HTML5EmbedAudioAttributes`  | `controls preload="metadata" width="320"`              | `<audio>` etiketinin öznitelikleri.                                                                                                                                                                     |
| `HTML5EmbedVideoAttributes`  | `controls preload="metadata" width="320" height="240"` | `<video>` etiketinin öznitelikleri.                                                                                                                                                                     |

## Wikilink'ler ve etiketler

| Ayar                               | Varsayılan | Açıklama                                                                                                                                                                                           |
| ---------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableWikiLinkSyntax`             | `true`     | `[[Note]]` bağlantıları. Kapalıyken `[[...]]` yazıldığı gibi kalır; `![[Note]]` gömmeleri çalışmaya devam eder. [Wikilink'ler](markdown-basics.md?id=wiki-bağlantıları-wikilinks) sayfasına bakın. |
| `useGitHubStylePipedLink`          | `false`    | Varsayılan `[[Note\|Text]]`. Açıkken: GitHub sırası, `[[Text\|Note]]`.                                                                                                                             |
| `wikiLinkResolution`               | `relative` | `relative`: nota geçerli notun yanında bakar. `shortest`: onu çalışma alanında herhangi bir yerde, en kısa yolla bulur. `absolute`: çalışma alanının kökünden.                                     |
| `wikiLinkTargetFileExtension`      | `.md`      | Bir wikilink ad belirtmediğinde aldığı uzantı.                                                                                                                                                     |
| `wikiLinkTargetFileNameChangeCase` | `none`     | Bir wikilink'in adlandırdığı dosya adının büyük/küçük harf durumunu değiştirir; örneğin `kebabCase`.                                                                                               |
| `enableTagSyntax`                  | `true`     | Metinde `#tag`. [Etiketler](markdown-basics.md?id=etiketler-tags) sayfasına bakın.                                                                                                                 |

## Matematik

| Ayar                         | Varsayılan                                                | Açıklama                                                                                       |
| ---------------------------- | --------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `mathRenderingOption`        | `KaTeX`                                                   | `KaTeX`, `MathJax` veya matematiği kapatmak için `None`. [Matematik](math.md) sayfasına bakın. |
| `mathInlineDelimiters`       | `$...$` ve `\(...\)`                                      | Bir metin satırı içindeki ifadenin sınırlayıcıları.                                            |
| `mathBlockDelimiters`        | `$$...$$` ve `\[...\]`                                    | Kendine ait satırlarda duran bir ifadenin sınırlayıcıları.                                     |
| `mathjaxScriptSrc`           | `https://cdn.jsdelivr.net/npm/mathjax@4/tex-mml-chtml.js` | MathJax'ın yüklendiği adres. Bu varsayılan için boş bırakın.                                   |
| `mathRenderingOnlineService` | `https://latex.codecogs.com/gif.latex`                    | [Markdown dışa aktarması](markdown.md) için bir ifadeyi görsele dönüştüren hizmet.             |

`mathjaxV3ScriptSrc`, `mathjaxScriptSrc`'in eski adıdır.

## Diyagramlar

| Ayar                        | Varsayılan                            | Açıklama                                                                                                 |
| --------------------------- | ------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `mermaidTheme`              | `default`                             | Mermaid diyagramlarının teması: `default`, `dark`, `forest`, `neutral` veya `null`.                      |
| `plantumlServer`            | _empty_                               | PlantUML'i `plantuml.jar` yerine bir sunucuda, örneğin `https://kroki.io/plantuml/svg/` adresinde işler. |
| `plantumlJarPath`           | _empty_                               | `plantuml.jar` dosyasının yolu. Java kurulu olmalıdır.                                                   |
| `krokiServer`               | `https://kroki.io`                    | [Kroki](https://kroki.io/) sunucusu.                                                                     |
| `d2Path`                    | `d2`                                  | D2 programı. VS Code for the Web'de yoktur.                                                              |
| `d2Layout`                  | `dagre`                               | D2'nin düzen motoru: `dagre`, `elk` veya `tala`.                                                         |
| `d2Theme`                   | `0`                                   | D2'nin teması, numarasıyla.                                                                              |
| `d2Sketch`                  | `false`                               | D2 diyagramlarını elle çizilmiş stilde çizer.                                                            |
| `webSequenceDiagramsServer` | `https://www.websequencediagrams.com` | WebSequenceDiagrams sunucusu.                                                                            |
| `webSequenceDiagramsApiKey` | _empty_                               | Geniş diyagramlar için gereken WebSequenceDiagrams API anahtarı.                                         |

[Diyagramlar](diagrams.md) sayfasına bakın.

## Sunum

| Ayar            | Varsayılan  | Açıklama                                                                            |
| --------------- | ----------- | ----------------------------------------------------------------------------------- |
| `revealjsTheme` | `white.css` | Sunumların teması; örneğin `white.css`, `black.css`, `dracula.css` veya `none.css`. |

[Sunum](presentation.md) sayfasına bakın.

## Görseller

| Ayar              | Varsayılan | Açıklama                                                                                                               |
| ----------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------- |
| `imageFolderPath` | `/assets`  | Görsel Yardımcısı'nın görselleri kopyaladığı yer. Başındaki `/` çalışma alanının köküdür; aksi hâlde notun klasörüdür. |
| `imageUploader`   | `imgur`    | Görsel Yardımcısı'nın yüklediği hizmet: `imgur`, `sm.ms` veya `qiniu`.                                                 |
| `qiniuAccessKey`  | _empty_    | Qiniu erişim anahtarı.                                                                                                 |
| `qiniuSecretKey`  | _empty_    | Qiniu gizli anahtarı.                                                                                                  |
| `qiniuBucket`     | _empty_    | Qiniu bucket'ı.                                                                                                        |
| `qiniuDomain`     | `http://`  | Qiniu alan adı.                                                                                                        |

[Görsel Yardımcısı](image-helper.md) sayfasına bakın.

## Dışa aktarma

| Ayar                      | Varsayılan                                   | Açıklama                                                                                                                                                                                                                                                                                                          |
| ------------------------- | -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `printBackground`         | `false`                                      | Bir PDF'in arka plan renklerini ve görsellerini yazdırır. Kapalıyken bir PDF `github-light` temasında yazdırılır. Tek bir dosya için front matter'daki `print_background` karar verir.                                                                                                                            |
| `exportColorScheme`       | `theme`                                      | HTML ve tarayıcı dışa aktarmaları için: `theme` seçilen temaları korur. `auto`, onların açık ve koyu varyantlarını gömer ve okuyucunun sisteminin renk şemasını izler. Chrome veya Prince'in yazdırdığı bir PDF etkilenmez. Tek bir dosya için front matter'daki `html: {export_color_scheme: auto}` karar verir. |
| `chromePath`              | _empty_                                      | [Chrome (Puppeteer) dışa aktarması](puppeteer.md) için Chrome programı. Bu boşken otomatik olarak bulunur.                                                                                                                                                                                                        |
| `puppeteerArgs`           | `[]`                                         | Chrome başlarken ona verilen argümanlar.                                                                                                                                                                                                                                                                          |
| `puppeteerWaitForTimeout` | `0`                                          | Chrome'un bir dosyayı dışa aktarmadan önce beklediği süre, milisaniye cinsinden.                                                                                                                                                                                                                                  |
| `pandocPath`              | `pandoc`                                     | pandoc programı.                                                                                                                                                                                                                                                                                                  |
| `pandocMarkdownFlavor`    | `markdown-raw_tex+tex_math_single_backslash` | pandoc'un okuduğu Markdown lehçası.                                                                                                                                                                                                                                                                               |
| `pandocArguments`         | `[]`                                         | pandoc ayrıştırıcı olarak kullanılırken pandoc'a verilen argümanlar. Uzun argüman adlarını kullanın.                                                                                                                                                                                                              |
| `latexEngine`             | `pdflatex`                                   | pandoc PDF dışa aktarması ve LaTeX code chunk'ları için LaTeX motoru.                                                                                                                                                                                                                                             |
| `imageMagickPath`         | _empty_                                      | ImageMagick programı (`magick` veya `convert`); pandoc ve Markdown dışa aktarmasında SVG'yi PNG'ye dönüştürmek için kullanılır. Bu boşken yerleşik dönüştürücü kullanılır.                                                                                                                                        |

## Betikler ve güvenlik

| Ayar                    | Varsayılan                                           | Açıklama                                                                                                                                                                                                                                                                                                                                                  |
| ----------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enableScriptExecution` | `false`                                              | Bir notun program çalıştırmasına izin verir: [code chunk](code-chunk.md)'lar, bir notun `pandoc_args` değeri, içe aktardığı JavaScript dosyaları. Yalnızca güvendiğiniz dosyalar için açın.                                                                                                                                                               |
| `enablePreviewScripts`  | `false`                                              | Bir `head.html` dosyasının `<script>` etiketlerini ve bir notun içe aktardığı `.js` dosyalarını çalıştırır. Yalnızca çalışma alanının içindeki ya da global `config.js`'in yanındaki dosyalar yüklenir; satır içi betikler ve uzak adresler asla çalışmaz. Yalnızca kullanıcı ayarlarında ayarlanabilir ve güvenilmeyen bir çalışma alanında yok sayılır. |
| `protocolsWhiteList`    | `http://, https://, atom://, file://, mailto:, tel:` | Bir bağlantının sahip olabileceği protokoller.                                                                                                                                                                                                                                                                                                            |
| `jsdelivrCdnHost`       | `cdn.jsdelivr.net`                                   | MathJax gibi kütüphanelerin yüklendiği CDN; örneğin `fastly.jsdelivr.net`.                                                                                                                                                                                                                                                                                |

Bu tabloda bir programın adını veren ya da neyin çalışacağına karar veren ayarlar bir `config.js` içinde ayarlanamaz: [Yapılandırma](config.md) sayfasına bakın.

## AI çevirisi

| Ayar                      | Varsayılan | Açıklama                                                              |
| ------------------------- | ---------- | --------------------------------------------------------------------- |
| `aiTranslationProvider`   | _empty_    | Çevirinin sağlayıcısı; örneğin `openai`, `anthropic` veya `deepseek`. |
| `aiTranslationModel`      | _empty_    | O sağlayıcının bir modeli; örneğin `gpt-4o-mini`.                     |
| `aiTranslationAutoUpdate` | `false`    | Değişen blokları, yazmayı bıraktıktan 3 saniye sonra çevirir.         |

[AI Çevirisi](ai-translation.md) sayfasına bakın.

## Araçlar

| Ayar                   | Varsayılan | Açıklama                                                                                                                                                                                                                        |
| ---------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `crossnoteServePort`   | `3000`     | [crossnote sunucusunun](serve-and-wiki.md) bağlantı noktası. Varsayılan bağlantı noktası kullanımdayken bir sonraki boş olan kullanılır.                                                                                        |
| `configPath`           | _empty_    | Global yapılandırma dosyalarının klasörü. Varsayılan olarak Windows'ta `%USERPROFILE%\.crossnote`, başka yerlerde `$XDG_CONFIG_HOME/crossnote` veya `~/.local/state/crossnote`. Değişiklikten sonra VS Code'u yeniden başlatın. |
| `markdownYoBinaryPath` | _empty_    | `markdown-yo` ayrıştırıcısının yerel ikili dosyası; uzantıyla gelen WebAssembly modülü yerine kullanılır.                                                                                                                       |

[➔ Geliştirici](developer.md)
