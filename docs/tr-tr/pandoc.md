# Pandoc

**Markdown Preview Enhanced**, `RStudio Markdown`'a benzer şekilde çalışan `pandoc document export` özelliğini destekler.  
Bu özelliği kullanmak için [pandoc](https://pandoc.org/)'un kurulu olması gerekir.  
Pandoc'un kurulum talimatları [burada](https://pandoc.org/installing.html) bulunabilir.  
Önizlemede sağ tıklayarak `pandoc document export` özelliğini kullanabilirsiniz; bunu bağlam menüsünde göreceksiniz.

---

## Pandoc Ayrıştırıcısı

Varsayılan olarak **Markdown Preview Enhanced**, markdown'ı ayrıştırmak için [markdown-it](https://github.com/markdown-it/markdown-it) kullanır.  
`markdownParser` ayarından `pandoc` ayrıştırıcısına da geçebilirsiniz. `pandoc` ayrıştırıcısı, VS Code for the Web'de kullanılamaz.

![Screen Shot 2017-03-07 at 10:05.25 PM](https://i.imgur.com/NdCJBgR.png)

Front-matter yazarak bireysel dosyalar için pandoc argümanları da ayarlayabilirsiniz:

```markdown
---
pandoc_args: ["--toc", "--toc-depth=2"]
---
```

Bir notun `pandoc_args` değeri yalnızca `enableScriptExecution` ayarı açıkken kullanılır, çünkü notun pandoc'un hangi programları çalıştıracağını seçmesine izin verir. `pandocArguments` ayarı ise her zaman kullanılır.

Front-matter'da `references` veya `bibliography` varsa `--citeproc` otomatik olarak eklenecektir.

**Dikkat**: Bu özellik hâlâ deneyseldir. Sorun veya öneri bildirmekten çekinmeyin.  
**Bilinen Sorunlar ve Sınırlamalar**:

1. `ebook` dışa aktarımında sorun var.
2. `Code Chunk` zaman zaman hatalı davranıyor.

## Front-Matter

`pandoc document export`, `front-matter` yazılmasını gerektirir.  
`front-matter` yazımı hakkında daha fazla bilgi ve eğitim [burada](https://jekyllrb.com/docs/frontmatter/) bulunabilir.

## Dışa Aktarma

Dosyaları dışa aktarmak için yukarıda bahsettiğim `Pandoc Parser`'ı kullanmak zorunda değilsiniz.

Aşağıdaki biçimler şu anda desteklenmektedir; **gelecekte daha fazla biçim desteklenecektir.**  
(Bazı örnekler [RStudio Markdown](https://rmarkdown.rstudio.com/formats.html)'dan alınmıştır)  
Dışa aktarmak istediğiniz belge biçimini görmek için aşağıdaki bağlantıya tıklayın.

- [PDF](pandoc-pdf.md)
- [Word](pandoc-word.md)
- [RTF](pandoc-rtf.md)
- [Beamer](pandoc-beamer.md)

Kendi özel belgenizi de tanımlayabilirsiniz:

- [özel](pandoc-custom.md)

## Kayıtta dışa aktar

Aşağıdaki gibi front-matter ekleyin:

```yaml
---
export_on_save:
  pandoc: true
---

```

Böylece markdown kaynak dosyanızı her kaydettiğinizde pandoc çalışacaktır. Bu, `enableScriptExecution` ayarına bağlıdır: bu ayar olmadan bir kayıt pandoc dışa aktarmasını başlatmaz.

## Makaleler

- [Kaynakça ve Atıflar](pandoc-bibliographies-and-citations.md)

## Dikkat

Önizlemede bir betiğin çizdiği diyagramlar — `mermaid`, `pele`, `wavedrom`, `Vega` ve `Vega-lite` — `PlantUML` ve `GraphViz` gibi PNG görsel olarak dışa aktarılır. `d2`, `tikz` ve diğerleri kod bloğu olarak kalır. [Diyagramlar](diagrams.md) sayfasına bakın.  
[code chunk](code-chunk.md), `pandoc document export` ile kısmen uyumludur: chunk'lar dışa aktarma tarafından yeniden çalıştırılmaz; önizlemedeki son çıktıları dosyaya yazılır.  
Bir [sunumun](presentation.md) `<!-- slide -->` işaretçileri dışarıda bırakılır.
