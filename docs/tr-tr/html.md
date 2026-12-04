# HTML Dışa Aktarma

## Kullanım

Önizlemede sağ tıklayın, `HTML` sekmesine tıklayın.  
Ardından seçin:

- `HTML (offline)`
  Bu HTML dosyasını yalnızca yerel olarak kullanacaksanız bu seçeneği tercih edin.
- `HTML (cdn hosted)`
  HTML dosyanızı uzaktan dağıtmak istiyorsanız bu seçeneği tercih edin.

![screen shot 2017-07-14 at 1 14 28 am](https://user-images.githubusercontent.com/1908863/28200455-d5a12d60-6831-11e7-8572-91d3845ce8cf.png)

`<name>.html` dosyası, Markdown dosyasının yanına yazılır. `HTML (offline)`, betikleri ve stilleri dosyanın içine koyar; o zaman bile MathJax bir CDN'den yüklenir.

## Yapılandırma

Varsayılan değerler:

```yaml
---
html:
  embed_local_images: false
  embed_svg: true
  offline: false
  toc: undefined
  export_color_scheme: theme

print_background: false
---

```

`embed_local_images` `true` olarak ayarlanırsa, tüm yerel görseller `base64` biçiminde gömülecektir.

Kenar çubuğu TOC oluşturmak için uzantının ayarlarında [enableScriptExecution](settings.md) ayarını etkinleştirmeniz gerekir.

`toc` `false` olarak ayarlanırsa, kenar çubuğu TOC devre dışı bırakılacaktır. `toc` `true` olarak ayarlanırsa, kenar çubuğu TOC etkinleştirilecek ve görüntülenecektir. `toc` belirtilmezse, kenar çubuğu TOC etkinleştirilecek ancak görüntülenmeyecektir.

`export_color_scheme`, [exportColorScheme](settings.md) ayarı gibi `theme` veya `auto` değeridir. `auto`, dosyanın okuyucunun sisteminin renk şemasını izlemesini sağlar.

Dışa aktarma, VS Code for the Web'de kullanılamaz.

## Kayıtta dışa aktar

Aşağıdaki gibi front-matter ekleyin:

```yaml
---
export_on_save:
  html: true
---

```

Böylece markdown dosyanızı her kaydettiğinizde html dosyası oluşturulacaktır.
