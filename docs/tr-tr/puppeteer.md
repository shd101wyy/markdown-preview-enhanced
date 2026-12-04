# Chrome (Puppeteer) Dışa Aktarma

## Kurulum

[Chrome tarayıcısının](https://www.google.com/chrome/) kurulu olması gerekir.

> `chromePath` adlı bir uzantı ayarı, chrome çalıştırılabilir dosyasının yolunu belirtmenize olanak tanır. Varsayılan olarak değiştirmeniz gerekmez. MPE uzantısı yolu otomatik olarak bulacaktır.

Dışa aktarma, VS Code for the Web'de kullanılamaz.

## Kullanım

Önizlemede sağ tıklayın, ardından `Chrome (Puppeteer)` seçeneğini seçin. Sonra `PDF`, `PNG` veya `JPEG` seçin. `<name>.pdf`, `<name>.png` veya `<name>.jpeg` dosyası, Markdown dosyasının yanına yazılır.

Bir sunum, slayt başına bir sayfa olacak şekilde yazdırılır. [Sunum](presentation.md) sayfasına bakın.

## Puppeteer'ı yapılandırma

[PDF](https://pptr.dev/api/puppeteer.pdfoptions) ve [Ekran Görüntüsü](https://pptr.dev/api/puppeteer.screenshotoptions) dışa aktarma yapılandırmasını front-matter içinde yazabilirsiniz. Örneğin:

```yaml
---
puppeteer:
  landscape: true
  format: "A4"
  timeout: 3000 # <= Özel yapılandırma, 3000 ms bekle anlamına gelir
---

```

Varsayılan olarak bir PDF'in her tarafında `1cm` kenar boşluğu vardır ve sayfanın tamamı bir PNG veya JPEG dosyasına yazılır.

`chromePath`, `puppeteerArgs` ve `puppeteerWaitForTimeout` ayarları [Ayarlar](settings.md) sayfasında açıklanmıştır. Bir PDF, arka planını yalnızca `printBackground` açıkken yazdırır.

## Kayıtta dışa aktar

```yaml
---
export_on_save:
  puppeteer: true # kayıtta bir PDF dışa aktarır
  # puppeteer: "png" # kayıtta bir PNG dosyası dışa aktarır
  # puppeteer: ["pdf", "png"] # ikisini de kayıtta dışa aktarır
---

```

## CSS Özelleştirme

<kbd>cmd-shift-p</kbd> tuşlarına basın ve `Markdown Preview Enhanced: Customize CSS (Global)` komutunu çalıştırarak `style.less` dosyasını açın, ardından aşağıdaki satırları ekleyin ve değiştirin:

```less
.markdown-preview.markdown-preview {
  @media print {
    // kodunuz buraya
  }
}
```
