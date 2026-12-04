# Matematik

**Markdown Preview Enhanced**, matematik ifadelerini işlemek için [KaTeX](https://github.com/Khan/KaTeX) veya [MathJax](https://github.com/mathjax/MathJax) kullanır.

KaTeX, MathJax'tan daha hızlıdır; ancak MathJax'ın sahip olduğu birçok özellikten yoksundur. [KaTeX desteklenen fonksiyonlar/semboller](https://khan.github.io/KaTeX/function-support.html) listesine bakabilirsiniz.

Varsayılan olarak:

- `$...$` veya `\(...\)` içindeki ifadeler satır içi olarak işlenecektir.
- `$$...$$` veya `\[...\]` veya <code>```math</code> içindeki ifadeler blok olarak işlenecektir.

![](https://cloud.githubusercontent.com/assets/1908863/14398210/0e408954-fda8-11e5-9eb4-562d7c0ca431.gif)

Matematik işleme yönteminizi seçebilir ve matematik sınırlayıcılarını [paket ayarları panelinden](usages.md?id=paket-ayarları) değiştirebilirsiniz.

MathJax'ın ve KaTeX'ın seçenekleri [config.js](config.md) betiğinde değiştirilir: `mathjaxConfig` MathJax'a, `katexConfig` ise KaTeX'a verilir. MathJax, `mathjaxScriptSrc` ayarının adresinden yüklenir.

[➔ Diyagramlar](diagrams.md)
