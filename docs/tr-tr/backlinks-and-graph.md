# Geri Bağlantılar ve Graf Görünümü

Her iki özellik de bir çalışma alanının notları arasındaki bağlantılar üzerinde çalışır: `[[Note]]` gibi [wikilink'ler](markdown-basics.md?id=wiki-bağlantıları-wikilinks), başka bir Markdown dosyasına giden bağlantılar ve gömmeler. Okuduğunuz nota bağlanan bir not, onun bir _geri bağlantısıdır_ (backlink).

## Geri Bağlantılar

Bir notun geri bağlantıları, önizlemesinin sonunda gösterilir:

- Önizlemenin altındaki çubukta, zincir halkası biçimli `Toggle backlinks` düğmesine tıklayın.
- Ya da her önizlemede gösterilmeleri için `alwaysShowBacklinksInPreview` ayarını açın. Geri bağlantıların tepesindeki sabitleme düğmesi bu ayarı açar veya kapatır.
- Geri bağlantıların yenile düğmesi bunları yeniden hesaplar.

Geçerli nota bağlanan her not için, o notun başlığı bir bağlantı olarak gösterilir; her bağlanma yerinin metni ve notu o satırda açan bir düğmeyle birlikte. Notlar, son değişiklik zamanlarına göre sıralanır, en yenisi önce. Geri bağlantılar bir [sunumda](presentation.md) gösterilmez.

## Graf Görünümü

`Markdown Preview Enhanced: Open Graph View` komutunu çalıştırın, önizlemenin ya da editörün bağlam menüsünden `Open Graph View` seçin ya da önizlemenin altındaki çubuktaki düğmeye tıklayın. Graf, editörün yanındaki bir panelde açılır.

Çalışma alanının her notu bir düğümdür ve iki not arasındaki her bağlantı bir çizgidir. Bir notun bağlantısı ne kadar çoksa düğümü o kadar büyüktür. Etkin dosyanın düğümü işaretlenir ve bir Markdown dosyası kaydedildiğinde graf yeniden oluşturulur.

- **Search notes**: bir notu adıyla bulun.
- **Global**: tüm çalışma alanı. **Local**: yalnızca geçerli dosyaya bağlı notlar. Kaydırıcı, bir notun kaç bağlantı uzakta olabileceğini ayarlar: 1 ile 5 arasında.
- Bağlantıların yönü: hepsi, yalnızca geçerli dosyanın bağlantıları, geçerli dosyadan diğerlerine giden bağlantılar ya da diğer dosyalardan geçerli dosyaya gelen bağlantılar.
- **Color nodes by folder**.
- Tuvali sürükleyerek taşıyın; yakınlaşıp uzaklaşmak için fare tekerleğini çevirin. Bağlantılarını vurgulamak için bir düğümün üzerine gelin; notu açmak için bir düğüme tıklayın — henüz var olmayan bir not oluşturulur.

[➔ Matematik](math.md)
