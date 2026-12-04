# Crossnote Sunucusu ve Bağımsız Wiki

Her iki özellik de çalışma alanının klasörlerindeki Markdown dosyaları üzerinde çalışır. İkisi de VS Code for the Web'de kullanılamaz.

## Crossnote Sunucusu

Çalışma alanının notlarına bir tarayıcı sekmesinde göz atmak ve onları düzenlemek için `Markdown Preview Enhanced: Start Crossnote Server` komutunu çalıştırın. VS Code, `Open in browser` düğmesiyle birlikte `crossnote server is running at http://127.0.0.1:3000` mesajını gösterir.

Sayfa, uzantınınkiyle aynı önizlemedir; çalışma alanının [yapılandırmasıyla](config.md) birlikte kendine ait bir editörde çalışır:

- Bir dosyayı <kbd>ctrl-p</kbd> (macOS'ta <kbd>cmd-p</kbd>) ile seçin, sekmelerde açın, sayfayı bölmelere ayırın ve zen moduna (Zen Mode) geçin.
- Önizleme dosyayı takip eder: dosya diskte değiştiğinde, onu hangi program değiştirmiş olursa olsun, yeniden işlenir.
- Notu önizlemenin içindeki editörde düzenleyin; dosya hemen yazılır. Bir görev listesindeki kutucuğa tıklamak da dosyayı yazar.
- [Code chunk](code-chunk.md)'lar çalıştırılabilir, bağlam menüsünün [dışa aktarmaları](html.md) çalışır ve tüm çalışma alanının bir [graf görünümü](backlinks-and-graph.md) vardır.

Sunucu yalnızca `127.0.0.1` adresini dinler, bu yüzden başka bir bilgisayardan erişilemez ve parola sormaz. Bağlantı noktası `crossnoteServePort` ayarından gelir (varsayılanı `3000`). Varsayılan bağlantı noktası kullanımdayken bir sonraki boş olan kullanılır; kendinizin seçtiği bir bağlantı noktası boş olmak zorundadır.

Durdurmak için `Markdown Preview Enhanced: Stop Crossnote Server` komutunu çalıştırın. VS Code kapandığında da durur.

## Bağımsız Wiki

Çalışma alanının notlarını **tek bir HTML dosyasında** paketlemek için `Markdown Preview Enhanced: Build standalone Wiki (HTML)` komutunu çalıştırın ya da önizlemenin bağlam menüsünden `Export` → `Wiki` seçin. Dosya herhangi bir tarayıcıda açılır: sunucu yok, uzantı yok.

- Çalışma alanının klasörlerindeki her Markdown dosyasını (`.md`, `.markdown`, `.mdx`) içerir; her biri önceden işlenmiştir. `node_modules`, `.git` ve nokta ile başlayan klasörler dışarıda bırakılır; `.gitignore`'un dışladıkları da öyle.
- Crossnote sunucusuyla aynı editörle açılır: sekmeler, bölünmüş bölmeler, <kbd>ctrl-p</kbd> (<kbd>cmd-p</kbd>) dosya seçici, zen modu.
- Notlar arası bağlantılar, [wikilink'ler](markdown-basics.md?id=wiki-bağlantıları-wikilinks), diyagramlar, matematik, yandaki içindekiler tablosu, yakınlaştırma, graf görünümü ve geri bağlantılar çalışır. Önizlemenin, kod bloklarının ve sunumların temaları bağlam menüsünden değiştirilebilir.
- Yerel görseller dosyaya gömülür. Web'den gelen görseller de bir kez indirilip gömülür (her biri 8 MB'a kadar); indirilemeyen bir görsel adresini korur.
- Wiki salt okunurdur: notlar düzenlenemez, code chunk'lar çalıştırılamaz ve dışa aktarma yoktur.

İşlenemeyen bir not dışarıda bırakılır. Çok sayıda not olduğunda dosya büyür; çünkü her not ve her görsel içindedir. MathJax'ın çizdiği matematik bir CDN'den yüklenir, bu yüzden okuyucunun çevrimiçi olması gerekir; KaTeX dosyanın parçasıdır.

[➔ Yapılandırma](config.md)
