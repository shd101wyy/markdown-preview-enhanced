# Yapılandırma

Uzantı, [ayarları](settings.md) ve dört dosya ile yapılandırılır: `config.js`, `style.less`, `parser.js` ve `head.html`. Her dosyanın bir global ve bir çalışma alanı sürümü vardır. Çalışma alanının dosyası global olana eklenir, ikisi de ayarlara eklenir.

## Global

Markdown Preview Enhanced uzantısını yapılandırmak için kullanılabilecek global bir `config.js` betiği vardır. Açmak için `Markdown Preview Enhanced: Open Config Script (Global)` komutunu çalıştırabilirsiniz.

- Windows için `%USERPROFILE%\.crossnote\config.js` konumundadır.
- macOS ve Linux için, `XDG_CONFIG_HOME` değişkeni ayarlıysa `$XDG_CONFIG_HOME/crossnote/config.js`, aksi hâlde `$HOME/.local/state/crossnote/config.js` konumundadır.

`configPath` ayarı uzantıyı başka bir klasöre yönlendirir.

Aşağıda `config.js` betiğinin bir örneği verilmektedir:

```javascript
({
  katexConfig: {
    macros: {},
  },

  mathjaxConfig: {
    tex: {},
    options: {},
    loader: {},
  },

  mermaidConfig: {
    startOnLoad: false,
  },
});
```

Betik bir nesne olarak değerlendirilmelidir, bu yüzden parantez içinde yazılır. Betik bir kum havuzunda (sandbox) çalışır: ne dosya okuyabilir ne de program çalıştırabilir; yalnızca döndürdüğü nesne kullanılır.

Bu betiğe daha fazla yapılandırma ekleyebilirsiniz. Mevcut yapılandırmaların listesi [burada](https://github.com/shd101wyy/crossnote#notebook-configuration) bulunabilir.

## Çalışma Alanı

Markdown Preview Enhanced uzantısını her çalışma alanı için de yapılandırabilirsiniz. Açmak için `Markdown Preview Enhanced: Open Config Script (Workspace)` komutunu çalıştırabilirsiniz. Dosya, çalışma alanının klasöründeki `.crossnote/config.js` dosyasıdır. Değerleri, global betiğinkilerden sonra gelir.

Çalışma alanının diğer dosyaları aynı `.crossnote` klasöründedir. Her biri bir `Global` ve bir `Workspace` komutuyla açılır:

| Dosya        | Ne yapar                                   | Sayfa                                                 |
| ------------ | ------------------------------------------ | ----------------------------------------------------- |
| `style.less` | Önizlemenin stili.                         | [CSS Özelleştirme](customize-css.md)                  |
| `parser.js`  | Önizleme işlenmeden önce ve sonra çalışır. | [Markdown Ayrıştırıcıyı Genişletme](extend-parser.md) |
| `head.html`  | Önizlemenin `<head>` bölümüne yazılır.     | Bu sayfa                                              |

`head.html`, `<style>`, `<link>` ve `<meta>` etiketlerini alır. Bir `<script>` etiketi yalnızca `enablePreviewScripts` ayarı açıkken ve betik, çalışma alanının içindeki ya da global `config.js`'in yanındaki bir dosya olduğunda çalışır.

## Bir `config.js`'in ayarlayamadıkları

Bir çalışma alanının `config.js` dosyası depoya aittir, bu yüzden bilgisayarınızda çalışacak şeyler için güvenilmez kabul edilir. Bu anahtarlar yalnızca VS Code'un [ayarlarından](settings.md) okunur. Bunları ayarlayan bir `config.js` — global olan da dahil — yok sayılır:

```text
enableScriptExecution, chromePath, pandocPath, imageMagickPath, markdownYoBinaryPath,
pandocArguments, latexEngine, d2Path, plantumlJarPath, puppeteerArgs, mathjaxScriptSrc,
jsdelivrCdnHost
```

- `mathjaxConfig` içinden yalnızca matematiğin nasıl çizileceğini seçen girdiler okunur. MathJax'ın nereden yükleneceği `mathjaxScriptSrc` ayarından gelir.
- Önizlemenin teması `previewTheme` ayarından gelir.
- `enableScriptExecution` ayarı, bir notun program çalıştırmasına izin veren tek şeydir: bir [code chunk](code-chunk.md), bir notun `pandoc_args` değeri, içe aktardığı JavaScript dosyaları. Yalnızca güvendiğiniz dosyalar için açın.

[➔ CSS Özelleştirme](customize-css.md)
