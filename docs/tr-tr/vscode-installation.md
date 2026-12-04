# VS Code'a Kurulum

Bu paketi kurmanın birkaç yolu vardır.

## VS Code'dan kurulum (Önerilen)

**vscode** editörünü açın, ardından `Extensions` bölümünde `markdown-preview-enhanced` arayın ve `Install` düğmesine tıklayın. Uzantı, VS Code `1.82` veya üstünü gerektirir.

Bu uzantıyı VS Code for the Web'e de kurabilirsiniz. Sadece [VS Code for the Web](https://vscode.dev/)'i açın, ardından `Extensions` bölümünde `markdown-preview-enhanced` arayın ve `Install` düğmesine tıklayın.

![screen shot 2017-07-14 at 12 23 32 am](https://user-images.githubusercontent.com/1908863/28199365-bb03a570-682a-11e7-8f65-d7d2b258d583.png)

## VS Code for the Web

[VS Code for the Web](https://vscode.dev/)'de önizleme, diyagramlar, matematik, wikilink'ler, geri bağlantılar ve graf görünümü, masaüstündeki VS Code'daki gibi çalışır. Bir web uzantısı bilgisayarınızda program çalıştıramaz, bu yüzden orada bazı şeyler eksiktir:

- her [dışa aktarma](html.md) ve `Open in Browser`;
- `pandoc` ayrıştırıcısı ve [D2](diagrams.md?id=d2) diyagramları;
- [Görsel Yardımcısı](image-helper.md), [crossnote sunucusu ve bağımsız wiki](serve-and-wiki.md);
- `Create TOC`, `Show Uploaded Images` komutları ve bir yapılandırma dosyası açanlar: `Customize CSS`, `Open Config Script`, `Extend Parser`, `Customize Preview Html Head`. Çalışma alanının `.crossnote` klasörünün dosyaları, kendiniz oluşturduğunuzda etkili olur.

## GitHub'dan kurulum

- [Releases](https://github.com/shd101wyy/vscode-markdown-preview-enhanced/releases) sayfasından `markdown-preview-enhanced-*.vsix` dosyasını indirin.
- **vscode**'u açın, `Extension: Install from VSIX` komutunu çalıştırın, ardından yeni indirdiğiniz `*.vsix` dosyasını seçin.

## DevContainer Kurulumu

[DocuKit](https://github.com/logwolvy/docukit), MPE ve gerekli bağımlılıkların manuel kurulumu olmadan sorunsuz/hazır kullanım deneyimi sağlar.

[➔ Kullanım](usages.md)
