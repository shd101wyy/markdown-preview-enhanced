# Kullanım

**Komut Paleti**'ni açın (<kbd>ctrl-shift-p</kbd>, macOS'ta <kbd>cmd-shift-p</kbd>) ve uzantının komutlarını listelemek için `Markdown Preview Enhanced` yazın. Başka bir dilde çalışan bir VS Code'da komutların adları çevrilidir ve `MPE:` ile başlar.

> Bu sayfa VS Code uzantısı hakkındadır. Atom paketi [artık bakım görmüyor](installation.md).

> _Windows_ ve _Linux_ için <kbd>cmd</kbd> tuşu <kbd>ctrl</kbd>'dir.

## Komutlar

### Önizleme açma

- **Markdown Preview Enhanced: Open Preview**  
  <kbd>ctrl-shift-v</kbd>  
  Önizlemeyi geçerli editör grubunda açar ve odağı önizlemeye verir.

- **Markdown Preview Enhanced: Open Preview to the Side**  
  <kbd>ctrl-k v</kbd>  
  Önizlemeyi editörün yanında açar ve odak editörde kalır.

- **Markdown Preview Enhanced: Open Locked Preview to the Side**  
  <kbd>ctrl-k shift-l</kbd>  
  Aynı şeyi yapar ve önizlemeyi bu dosyaya kilitler.

- **Markdown Preview Enhanced: Toggle Preview Lock**  
  <kbd>ctrl-k ctrl-shift-l</kbd>  
  Önizlemeyi kilitler veya kilidini açar. Kilitli bir önizleme sizi başka bir dosyaya takip etmez; sekmesinin başlığında `[Locked]` bulunur.

- **Markdown Preview Enhanced: Open Preview in Side Panel**  
  Önizlemeyi İkincil Yan Çubuk'ta (Secondary Side Bar) gösterir; dosyalar arasında geçiş yaparken orada kalır. Panelin başlık çubuğunda, önizlemeyi kilitleme, yenileme, kaynak dosyayı açma ve önizlemeyi bir editör sekmesine taşıma düğmeleri vardır. `automaticallyShowPreviewInSidePanel` ayarı, orada açtığınız her Markdown dosyasının önizlemesini gösterir.

Bir dosyayı açtığınızda hangi önizlemeyi elde edeceğinizi `previewMode` ayarı belirler:

- **Single Preview** (varsayılan): tek bir önizleme sekmesi tüm editörler tarafından paylaşılır. Etkin editörün dosyasını gösterir; bu yüzden başka bir dosya açmak gösterdiği şeyi değiştirir — kilitli olmadıkça.
- **Multiple Previews**: her dosyanın kendine ait bir önizleme sekmesi vardır.
- **Previews Only**: bir Markdown dosyası, metin editörü yerine önizleme olarak açılır. Dosyayı önizlemenin içinde düzenleyin: değiştirmek istediğiniz bloğun üzerine gelin ve düzenleme düğmesini seçin, ya da önizlemeye sağ tıklayın ve `Edit Markdown` → `Open In-preview Editor` seçin.

Ayarı değiştirdikten sonra VS Code'u yeniden başlatın.

### Notlarla çalışma

- **Markdown Preview Enhanced: Open Graph View**  
  Çalışma alanının notlarını bir graf olarak gösterir. [Geri bağlantılar (backlink) ve graf görünümü](backlinks-and-graph.md) sayfasına bakın.

- **Markdown Preview Enhanced: Copy Block Reference**  
  İmlecin bulunduğu paragrafa, yoksa bir `^block-id` ekler ve ona giden bir bağlantı kopyalar. [Blok referansları](markdown-basics.md?id=blok-referansları-block-id) sayfasına bakın. Komut yalnızca `enableWikiLinkSyntax` açıkken listelenir.

- **Markdown Preview Enhanced: Copy Current Source Path**  
  **Markdown Preview Enhanced: Copy Current Source Relative Path**  
  Önizlemede gösterilen dosyanın yolunu kopyalar.

- **Markdown Preview Enhanced: Open Current Source in Editor**  
  **Markdown Preview Enhanced: Open Current Source in Editor and Close Preview**  
  Önizlemede gösterilen dosyayı bir metin editöründe açar.

- **Markdown Preview Enhanced: Sync Preview**  
  <kbd>ctrl-shift-s</kbd>  
  Önizlemeyi, editördeki imlecin bulunduğu satıra kaydırır.

### Editöre ekleme

- **Markdown Preview Enhanced: Create TOC**  
  Dosya kaydedildiğinde güncellenen bir içindekiler tablosu (TOC) ekler. [Belge burada](toc.md).

- **Markdown Preview Enhanced: Insert New Slide**  
  `<!-- slide -->` ekler ve [sunum modunu](presentation.md) başlatır.

- **Markdown Preview Enhanced: Insert Table**  
  Bir Markdown tablosu ekler.

- **Markdown Preview Enhanced: Insert Page Break**  
  `<!-- pagebreak -->` ekler.

### Özelleştirme

Bunların her biri bir dosya açar; her dosyanın bir global ve bir çalışma alanı sürümü vardır. [Yapılandırma](config.md) sayfasına bakın.

- **Markdown Preview Enhanced: Customize CSS (Global)**, **(Workspace)**  
  Önizlemenin stili. Kısa bir [eğitim](customize-css.md) burada bulunabilir.

- **Markdown Preview Enhanced: Open Config Script (Global)**, **(Workspace)**  
  `config.js` betiği.

- **Markdown Preview Enhanced: Extend Parser (Global)**, **(Workspace)**  
  `parser.js` betiği. [Belge burada](extend-parser.md).

- **Markdown Preview Enhanced: Customize Preview Html Head (Global)**, **(Workspace)**  
  `head.html` dosyası.

### Görseller

- **Markdown Preview Enhanced: Image Helper**  
  Bir görselin bağlantısını ekler, bir görsel dosyasını çalışma alanına kopyalar veya bir görsel yükler. [Belge burada](image-helper.md).
  ![screen shot 2017-06-06 at 3 42 31 pm](https://user-images.githubusercontent.com/1908863/26850896-c43be8e2-4ace-11e7-802d-6a7b51bf3130.png)

- **Markdown Preview Enhanced: Show Uploaded Images**  
  [Global yapılandırma klasörünün](config.md) `image_history.md` dosyasını açar.

### Kod çalıştırma

- **Markdown Preview Enhanced: Run Code Chunk**  
  <kbd>shift-enter</kbd>  
  İmlecin içinde bulunduğu [Code Chunk](code-chunk.md)'u çalıştırır.

- **Markdown Preview Enhanced: Run All Code Chunks**  
  <kbd>ctrl-shift-enter</kbd>  
  Tüm [Code Chunk](code-chunk.md)'ları çalıştırır.

Code chunk'lar yalnızca `enableScriptExecution` ayarı açıkken çalışır.

### Bir ayarı değiştirme

- **Markdown Preview Enhanced: Toggle Scroll Sync**  
  Otomatik kaydırma eşitlemesini açar veya kapatır.

- **Markdown Preview Enhanced: Toggle Live Update**  
  Canlı güncellemeyi açar veya kapatır. Kapalıyken önizleme yalnızca dosya kaydedildiğinde işlenir.

- **Markdown Preview Enhanced: Toggle Break On Single New Line**  
  Tek bir satır sonunda satır kırmayı açar veya kapatır.

### Çeviri

- **Markdown Preview Enhanced: Set AI Translation API Key**
- **Markdown Preview Enhanced: Translate Current Preview**
- **Markdown Preview Enhanced: Show Original Translation**  
  Önizlemeyi seçtiğiniz bir yapay zekâ (AI) sağlayıcısıyla Çince'ye çevirir. [Belge burada](ai-translation.md).

### Wiki sunma ve dışa aktarma

- **Markdown Preview Enhanced: Start Crossnote Server**, **Stop Crossnote Server**  
  Çalışma alanının notlarını bir tarayıcıda gezmenizi sağlar.

- **Markdown Preview Enhanced: Build standalone Wiki (HTML)**  
  Çalışma alanının notlarını tek bir HTML dosyasında paketler. [Belge burada](serve-and-wiki.md).

## Önizlemede

Bağlam menüsünü açmak için önizlemede **sağ tıklayın**:

![context menu](https://user-images.githubusercontent.com/1908863/28199502-b9ba39c6-682b-11e7-8bb9-89661100389e.png)

- `Copy` (metin seçiliyken), `Open Graph View`, `Open in Browser`, `Translate` / `Show Original`.
- `Export`: `HTML`, `Chrome (Puppeteer)`, `PDF (Prince)`, `eBook`, `Pandoc`, `Save as Markdown` ve `Wiki`. [Belge Dışa Aktarma](html.md) sayfasına bakın.
- `Edit Markdown`: dosyayı editörde ya da önizlemenin içindeki editörde açar.
- `Zen Mode`: blokların düğmelerini, önizlemenin içindeki editörü ve okuma süresini gizler.
- `Image Helper`, `Sync Source`, `Zoom`.
- `Preview Theme`, `Code Block Theme`, `Reveal.js Theme`: kullanıcı ayarlarında aynı adlı ayarı değiştirir.

Önizlemenin çevresinde:

- Fare önizlemenin üzerindeyken gösterilen sağ üstteki düğmeler başa döner, önizlemeyi yeniler (önbellekleri temizlenir ve dosya yeniden işlenir) ve içindekiler tablosunu açar/kapatır.
- Alttaki çubuk okuma süresini gösterir ve graf görünümü, [geri bağlantılar](backlinks-and-graph.md), yakınlaştırma ve menü için düğmeler içerir.
- <kbd>esc</kbd>, önizlemenin kenarındaki içindekiler tablosunu açar/kapatır. Bir sunumda genel görünümü açar/kapatır.
- Önizleme odaktayken <kbd>ctrl-shift-s</kbd>, editörü okuduğunuz metne kaydırır — menünün `Sync Source` öğesi.
- Önizlemeyi yakınlaştırmak için <kbd>ctrl</kbd>'yi (veya <kbd>cmd</kbd>'yi) basılı tutun ve fare tekerleğini çevirin. Yakınlaştırma %20 ile %500 arasındadır; menüde ve alttaki çubukta da bunun düğmeleri vardır. `mouseWheelZoom` ayarı tekerleği kapatır.
- Bir görselin üzerine tıklayın; görsel tüm pencere üzerinde gösterilir. <kbd>esc</kbd> veya arka plana bir tıklama kapatır.
- Markdown'ını kopyalamak, önizlemede düzenlemek veya panoya görsel olarak kopyalamak için bir bloğun üzerine gelin.

Kaydırma eşitlemesi varsayılan olarak açıktır: önizleme editördeki imleci takip eder, önizlemeyi kaydırmak da editörü kaydırır. `scrollSync`, `clickPreviewToRevealSource` ve `highlightEditorSelectionInPreview` ayarları neyin eşitleneceğini belirler.

## Klavye Kısayolları

| Kısayollar                                | İşlev                                                      |
| ----------------------------------------- | ---------------------------------------------------------- |
| <kbd>ctrl-shift-v</kbd>                   | Önizlemeyi aç                                              |
| <kbd>ctrl-k v</kbd>                       | Önizlemeyi yanda aç                                        |
| <kbd>ctrl-k shift-l</kbd>                 | Kilitli önizlemeyi yanda aç                                |
| <kbd>ctrl-k ctrl-shift-l</kbd>            | Önizleme kilidini aç/kapat                                 |
| <kbd>ctrl-shift-s</kbd>                   | Önizlemeyi eşitle (editörde) / kaynağı eşitle (önizlemede) |
| <kbd>shift-enter</kbd>                    | Code chunk çalıştır                                        |
| <kbd>ctrl-shift-enter</kbd>               | Tüm code chunk'ları çalıştır                               |
| <kbd>esc</kbd> (önizlemede)               | İçindekiler tablosunu aç/kapat                             |
| <kbd>ctrl</kbd>/<kbd>cmd</kbd> + tekerlek | Önizlemeyi yakınlaştır                                     |

## Paket Ayarları

### VS Code

Uzantının tüm ayarlarını görmek için `Preferences: Open Settings` komutunu çalıştırın ve `@ext:shd101wyy.markdown-preview-enhanced` arayın. `settings.json` dosyasında ayarlar `markdown-preview-enhanced.` ile başlar.

![package settings](https://user-images.githubusercontent.com/1908863/28199551-2719acb8-682c-11e7-8163-e064ad8fe41c.png)

Tüm ayarlar [Ayarlar](settings.md) sayfasında açıklanmıştır.

### Atom

Paket ayarlarını açmak için <kbd>cmd-shift-p</kbd> tuşlarına basın, ardından `Settings View: Open` seçeneğini seçin ve `Packages` sekmesine tıklayın.

`Installed Packages` altında `markdown-preview-enhanced` arayın:  
![screen shot 2017-06-06 at 3 57 22 pm](https://user-images.githubusercontent.com/1908863/26851561-d6b1ca30-4ad0-11e7-96fd-6e436b5de45b.png)

`Settings` düğmesine tıklayın:

![screen shot 2017-07-14 at 12 35 13 am](https://user-images.githubusercontent.com/1908863/28199574-50595dbc-682c-11e7-9d94-264e46387da8.png)

[➔ Markdown Temelleri](markdown-basics.md)
